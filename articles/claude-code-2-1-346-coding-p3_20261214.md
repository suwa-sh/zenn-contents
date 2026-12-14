---
title: "Claude Code 2.1.346のOpenTelemetry変更と設定・エラー集計の判断基準"
emoji: "🔭"
type: "tech"
topics: ["ClaudeCode", "OpenTelemetry", "Observability", "AIAgent"]
published: false
---

Claude Code 2.1.346 では、システムプロンプトを OpenTelemetry のトレースへ記録する環境変数 `OTEL_LOG_SYSTEM_PROMPTS` が追加され、失敗したターンのステータス判定や span 属性も変更されました。本記事は、2026 年 12 月 14 日時点の公式リリースノート、公式ドキュメント、OpenTelemetry GenAI の span 規約に基づき、変更点の全体像、ドキュメントとの差分や未確認事項、そして自分の OpenTelemetry collector にトレースを送っている運用者が設定とアラートをどう扱うべきかを整理します。

![記事の全体像](/images/claude-code-2-1-346-coding-p3_20261214/overview.png)
*この記事の全体像。以下、順に解説します。*

## Claude Code 2.1.346のOpenTelemetry変更とは

[Claude Code v2.1.346](https://github.com/anthropics/claude-code/releases/tag/v2.1.346)（公開時刻 2026-12-11T19:54:56Z、draft でも prerelease でもない通常リリース）は、terminal（対話・CLI 実行）と SDK（プログラムから Claude Code を呼び出す Agent SDK）のセッションを対象に、次の OpenTelemetry 関連の変更を行いました。同じ 3 文は [CHANGELOG.md](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) にも記載されています。

1. **システムプロンプト記録フラグの追加**: 利用者が渡した custom（置き換え指定）および appended（末尾追記）のシステムプロンプトを OpenTelemetry の trace span に載せる環境変数 `OTEL_LOG_SYSTEM_PROMPTS` を追加しました。既定はオフです。
2. **span 属性の拡充と失敗ターンのステータス変更**: trace span に `error.type`、request settings（リクエスト設定）、ツール名を追加し、失敗したターンのステータスを `error` に変更しました。リリースノートは、このステータスを数えているダッシュボードとアラートの確認を求めています。
3. **`OTEL_LOG_TOOL_DETAILS` の記録対象拡大**: ツールの引数や入力を記録する既定オフの環境変数 `OTEL_LOG_TOOL_DETAILS` に、v2.1.346 からはモデルへ提示したツール名も trace span に載せる変更が入りました。

### トレースの前提と span の階層構造

Claude Code の OpenTelemetry トレースは既定ではオフであり、beta 機能として提供されています。2026 年 12 月 14 日時点の公式ドキュメント [Monitoring](https://code.claude.com/docs/en/monitoring-usage.md) では、`CLAUDE_CODE_ENABLE_TELEMETRY=1`（テレメトリ全体の有効化）と `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1`（拡張トレース beta の有効化）の両方を設定し、`OTEL_TRACES_EXPORTER`（トレースの出力先エクスポーター指定）を選ぶ手順が示されています。

セッション中の 1 回のユーザー発話（ターン）に対して、Claude Code は次のような親子関係の span を生成します。

- `claude_code.interaction`: ユーザーの発話単位で開く親 span です。
- `claude_code.llm_request`: モデルへのリクエストを表す子 span です。
- `claude_code.tool`: ツール呼び出し全体を表す子 span です。その配下に、ユーザー承認待ちを表す `claude_code.tool.blocked_on_user` と、実際のツール実行を表す `claude_code.tool.execution` がぶら下がります。
- `claude_code.hook`: 公式ドキュメントで「detailed beta tracing」と表記される詳細トレース有効時に現れるフック実行の子 span です（トレース機能自体は上記の `CLAUDE_CODE_ENABLE_TELEMETRY=1` と `CLAUDE_CODE_ENHANCED_TELEMETRY_BETA=1` で有効化し、詳細モードの細かな条件は公式の Monitoring ドキュメントに準拠します）。

```mermaid
flowchart TD
  subgraph sess ["terminal と SDK のセッション"]
    turn["ユーザーの発話"] --> interaction["claude_code.interaction"]
    interaction --> llm["claude_code.llm_request"]
    interaction --> tool["claude_code.tool"]
    interaction --> hook["claude_code.hook"]
    tool --> blocked["claude_code.tool.blocked_on_user"]
    tool --> execn["claude_code.tool.execution"]
  end
  telemetry["CLAUDE_CODE_ENABLE_TELEMETRY<br/>+ CLAUDE_CODE_ENHANCED_TELEMETRY_BETA"] --> interaction
  sysflag["OTEL_LOG_SYSTEM_PROMPTS<br/>既定オフ"] --> traces["trace spans"]
  tooldetail["OTEL_LOG_TOOL_DETAILS<br/>既定オフ"] --> tool
  userflag["OTEL_LOG_USER_PROMPTS<br/>ユーザープロンプト記録<br/>+ detailed beta"] --> preview["system_prompt_preview 等<br/>既存のシステムプロンプト属性"]
  preview --> llm
```

### 公式ドキュメント上の既存仕様との対応

2026 年 12 月 14 日時点で取得した公式ドキュメント [Monitoring](https://code.claude.com/docs/en/monitoring-usage.md) には、v2.1.346 以前からの既存の記録経路とフィールドが次のように定義されています。

- **既存のシステムプロンプト記録経路**: detailed beta tracing と `OTEL_LOG_USER_PROMPTS`（ユーザープロンプト本文を記録する環境変数）を組み合わせた経路では、span 属性とイベント `claude_code.system_prompt` にシステムプロンプト本文が載ります。
  - `system_prompt_preview`: リクエストに送った完全なシステムプロンプトの先頭 500 文字です。
  - `user_system_prompt`: SDK の `systemPrompt`、または CLI の `--system-prompt` と `--append-system-prompt` で渡された内容で、セッションにつき 1 回記録されます。
  - `claude_code.system_prompt` イベント: 完全なシステムプロンプトを内容上限で切り詰めて記録するイベントで、そのプロンプトを初めて送ったときと compaction（会話履歴が長くなった際のコンテキスト圧縮）のあとに発火します。
- **内容上限**: `CLAUDE_CODE_OTEL_CONTENT_MAX_LENGTH` はイベントや属性に載せる本文の最大長を制御する環境変数で、既定は 61,440 UTF-16 コードユニット（ドキュメント表記では 60 KB）です。対象例にはシステムプロンプトが含まれます。
- **ツール名の既存属性**: `claude_code.tool` には、ゲート（有効化条件）列が空の `tool_name` と、利用者が付けた名前を伏せる `tool_name_safe`（v2.1.268 以降）があります。
- **失敗ステータスとエラー属性**: 2026 年 12 月 14 日時点のドキュメントでは、失敗時に OpenTelemetry のステータス `ERROR` を付ける span は `llm_request`、`tool.execution`、`hook` であり、その他の span は `UNSET` で終わると記されています。`claude_code.llm_request` の失敗フィールドは `status_code`、`error`、`error_class`（例: `api_timeout`、`server_overload`、v2.1.268 以降）です。
- **過去の GenAI 規約属性追加**: [Claude Code v2.1.300](https://github.com/anthropics/claude-code/releases/tag/v2.1.300)（公開 2026-10-14T18:24:25Z）では、span に OpenTelemetry GenAI 規約の属性を追加したと記載され、例（such as）として `gen_ai.provider.name`、`gen_ai.conversation.id`、`gen_ai.tool.name`、`error.type` が挙げられていました。
- **分散トレースの伝播（`TRACEPARENT`）**: W3C Trace Context の伝播ヘッダに対応する環境変数 `TRACEPARENT` は、Agent SDK と `claude -p`（非対話のワンショット実行モード）で読み取られ、`claude_code.interaction` を呼び出し元の子 span にします。対話セッションでは入ってくる `TRACEPARENT` を無視します。Anthropic API へ直接送るモデルリクエストには `traceparent` ヘッダが付与されます（ヘッダはプロンプト本文ではありません）。第三者プロバイダ経由のリクエストにはこのヘッダを送らないとドキュメントに明記されています。

## 注意点

v2.1.346 のリリースノートと 2026 年 12 月 14 日時点の公式ドキュメントの間には、まだ仕様の記述差や未確認の項目が残っています。設定変更やアラート閾値の調整を行う前に、以下の点を確認する必要があります。

### 公式ドキュメントに新フラグと新属性がまだ反映されていない

2026 年 12 月 14 日時点で [Monitoring](https://code.claude.com/docs/en/monitoring-usage.md) と [Environment variables](https://code.claude.com/docs/en/env-vars.md) を検索した範囲では、`OTEL_LOG_SYSTEM_PROMPTS` の記載は 0 件でした。同じく span 属性表には、`OTEL_LOG_SYSTEM_PROMPTS` によって追加される属性名も、`error.type` の行もまだ載っていません。

### 失敗ターンで `ERROR` が付く span 名が特定されていない

リリースノートは「Failed turns now have the status error」と書き、ダッシュボードの確認を求めています。一方で 2026 年 12 月 14 日時点の公式ドキュメントは、`ERROR` が付くのは `llm_request`、`tool.execution`、`hook` であり、その他の span（`claude_code.interaction` を含む）は `UNSET` で終わると記したままです。

新しい `ERROR` がどの span 名に付くのかはリリースノートに書かれていません。更新前のエラー率集計は、ドキュメントの `UNSET` 前提で組まれている可能性があります。

なお、混同しやすい関連事項として次の 3 点があります。

- **プロセス終了コードとの区別**: v2.1.346 には、skill や custom command がプロンプトを組めなかったときに `claude -p` の text / JSON 出力が終了コード 1 を返す変更も含まれますが、これはプロセス終了コードの話であり span のステータスとは別の変更です。
- **過去 Issue との区別**: [anthropics/claude-code#79854](https://github.com/anthropics/claude-code/issues/79854)（v2.1.211 観測、2026-09-06 に `NOT_PLANNED` でクローズ）はストリーム途中の API エラーで `claude_code.llm_request` と `claude_code.interaction` の両方が `UNSET` のまま出力された報告ですが、v2.1.346 の修正範囲を証明するものではありません。
- **VS Code 拡張の Issue との区別**: [anthropics/claude-code#115668](https://github.com/anthropics/claude-code/issues/115668)（2026 年 12 月 14 日時点で open）は、VS Code 拡張が server-managed settings（管理者がサーバー側で配布する設定）由来の OTel イベントとメトリクスを多くのセッションで出力しない報告であり、terminal と SDK のトレースフラグとは別の事象です。

### span の `error.type` を別イベントの列挙値で読まない

`error.type` は v2.1.300 のリリースノートにも例示（such as）として登場しており、v2.1.346 での初出ではありません。

2026 年 12 月 14 日時点の公式ドキュメントで `error.type` の値が列挙されているのは、管理設定の適用結果を記録する `claude_code.managed_settings_resolved` イベント（v2.1.274 以降）で、適用判定のトリガー（`managed_settings.trigger`）が `refused`（拒否）になったときだけです。その列挙値は `helper_failed`、`policy_invalid`、`provider_not_allowed`（v2.1.285 以降）、`consent_rejected`、`force_refresh_failed`、`gateway_rejected`、`version_below_minimum`、`_OTHER` です。これらは管理設定の拒否理由であり、trace span 上の `error.type` の値一覧は公式ドキュメントにまだ記載がありません。

### ツール名記録の 2 文の関係とゲート条件が未確定

リリースノートではツール名が 2 つの文に分けて記されています。1 文目は `error.type` や request settings と並べて tool names の追加を述べるものの記録条件を書いておらず、もう 1 文は `OTEL_LOG_TOOL_DETAILS` の変更としてモデルへ提示したツール名の追加を述べています。

この 2 文の包含関係、新しい属性名なのか既存の `tool_name` への追加なのか、どのゲートが必要なのかは、公式 span 表に属性名が載っていないため未確認です。なお、モデルへ提示するツール定義を表す OpenTelemetry 規約の属性 `gen_ai.tool.definitions` は Claude の span 表にはありません。

### `gen_ai.system_instructions` に関する二次情報と規約の位置づけ

二次情報の検証記事（[クラスメソッド「Claude Code v2.1.346」](https://dev.classmethod.jp/articles/20261212-cc-updates-v2-1-346/)）では、標準出力へトレースを出す console exporter を使い、`claude -p --max-turns 1` に `--append-system-prompt` を付けて実行したところ、OpenTelemetry GenAI 規約でモデルへのシステム指示を表す属性と同名の `gen_ai.system_instructions` の出現回数がオフ時 0 件、オン時 1 件だったと報告されています。属性が付いたのは名前が `claude_code.llm_request`（span 種別を示す属性 `span.type` が `llm_request`）の span で、値は追記した文字列を `content` に持つ JSON 配列の 1 要素のように見えています。

ただし、この検証は失敗ターンのステータス、`--system-prompt` による置換、`CLAUDE.md`、組み込みプロンプト全文、`error.type` の値を測っていません。また、記事中の「2.1.345 まで失敗ターンは ERROR に数えられていなかった」という記述は CHANGELOG の読みであり、更新前後の実測ではありません。

一方、[OpenTelemetry GenAI span 規約](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-spans.md)（2026 年 12 月 14 日取得）には、Development・Opt-In 属性として同名の `gen_ai.system_instructions` があります。規約では、チャット履歴とは別にモデルへ渡す system message または instructions を表し、`type` と `content` を持つオブジェクト配列の例を示しています。規約上、指示・入力・出力は既定で記録せず opt-in を用意すること、そして `gen_ai.system_instructions` は構造化データ型の `AnyValue` で記録することが MUST、JSON 文字列へのシリアライズは SHOULD NOT とされています。console 出力が JSON 文字列に見えたのがエクスポーターの表示によるものか実装上の文字列出力かは未確認であり、規約と同名であることは Claude 公式 span 表に載った証明にはなりません。

### 環境変数の有効値・設定スコープ・別経路・送信先

- **有効値と切り詰め上限**: [Environment variables](https://code.claude.com/docs/en/env-vars.md) の NOTE では、一般の on/off 変数は大文字小文字を問わず `1` / `true` / `yes` / `on` と `0` / `false` / `no` / `off` を受け付けるとされていますが、`OTEL_LOG_SYSTEM_PROMPTS` はまだ変数表にも別リストにも記載がなく、二次情報で試されたのは `=1` と未設定だけです。また、新属性が `CLAUDE_CODE_OTEL_CONTENT_MAX_LENGTH`（既定 61,440）で切られるかも未確認です。
- **リポジトリ設定での無視対象**: [Settings reference](https://code.claude.com/docs/en/settings-reference.md) の「Variables Claude Code ignores in env」（v2.1.282 以降）では、project および local の settings でプロンプトや応答などの本文を記録する content 変数を設定できないとし、`OTEL_LOG_USER_PROMPTS`、`OTEL_LOG_ASSISTANT_RESPONSES`、`OTEL_LOG_TOOL_CONTENT`、`OTEL_LOG_TOOL_DETAILS` を挙げています。ただし導入句が「They include」であり完全な列挙とは限らないため、`OTEL_LOG_SYSTEM_PROMPTS` がリポジトリの settings で有効になるかは未確認です。
- **別変数 `OTEL_LOG_RAW_API_BODIES` による本文記録**: `OTEL_LOG_SYSTEM_PROMPTS` を未設定にしても、`OTEL_LOG_RAW_API_BODIES`（既定オフ、project / local settings では無視）がオンなら、Messages API のリクエスト本文はイベント `claude_code.api_request_body` に残ります。`=1`（inline mode）では `body` にシステムプロンプト・messages・tools などが内容上限まで入り、`file:<dir>` 指定時は切り詰めない本文がファイルに保存され、イベントには `body` ではなくファイル参照の `body_ref` が載ります。
- **送信先の分離**: [Monitoring](https://code.claude.com/docs/en/monitoring-usage.md) は、Claude Code の OpenTelemetry データは利用者が設定した OTel endpoint にのみ送られ Anthropic には送られないと記しています。一方、[Data usage](https://code.claude.com/docs/en/data-usage.md) は、運用 Metrics は Anthropic と第三者のログ基盤へ TLS で送られるが code・prompts・file paths は含まれず、LLM と対話するためのユーザープロンプトとモデル出力がネットワークへ送られると記しています。システムプロンプト本文はモデルリクエストの中に既に含まれているため、`OTEL_LOG_SYSTEM_PROMPTS` が増やすのは「自分の trace span へのコピー」です。

### 運用判断に関わる主な未確認事項

| 確認すべき項目 | 運用判断への影響 |
|---|---|
| 失敗ターンの `ERROR` が付く span 名 | 高。アラート閾値を変える前に実環境で 1 件測る必要がある |
| span 上の `error.type` の値一覧と対象 span | 高。managed settings イベントの列挙値を流用できない |
| `--system-prompt`、append、組み込み全文のどれが同じ属性に入るか | 高。フラグ有効化前に短い印を付けて中身を確認する必要がある |
| project / local settings で `OTEL_LOG_SYSTEM_PROMPTS` が有効になるか | 高。無視リストに名前が無いため `/status` と実出力で確認する |
| request settings の属性名、ツール名 2 文の属性名とゲート有無 | 中。公式ドキュメント更新または実測で確認する |
| 有効値が `1` 以外（`true` / `yes` / `on`）でも通るか、terminal / SDK 以外の対象有無 | 中。実運用で使う値とセッション種別を検証する |
| 新属性が内容上限 61,440 で切り詰められるか | 低。長大なプロンプトを扱う場合に影響する |

## 運用方針の3つの選択肢と採用判断

v2.1.346 への更新に際して、運用者が取り得る方針は次の 3 つに整理できます。

| 基準 | A. フラグは付けず、失敗を 1 件測ってから閾値を触る | B. フラグを有効にして指示を trace から追う | C. リリースノートの 1 文で ERROR 集計をすぐ緩める |
|---|---|---|---|
| プロンプト本文の保存 | 既定オフのまま。span へのコピーは増えない | custom / append が span に載る | フラグ設定とは独立 |
| エラー率の読み | span 名で分け、2.1.346 で失敗 1 件を見てから閾値を決める | A と同じ確認が先 | 対象 span 名が不明なまま閾値を動かす |
| 閲覧範囲 | 現行の collector 権限のまま | 保存先・保持期間・閲覧者を先に決める必要がある | 集計の意味が変わる |
| 公式ドキュメントとの一致 | `UNSET` 記述を更新後の実測で確かめる | 属性名は span 表に未掲載 | ドキュメントの status 記述と衝突したまま運用する |

現時点での推奨は **A（フラグは付けず、失敗を 1 件測ってから閾値を触る）** です。

- **A を推す根拠**: `OTEL_LOG_SYSTEM_PROMPTS` は既定オフであり、有効化は利用者の任意です（二次情報のオフ実行でも `gen_ai.system_instructions` は 0 件でした）。OpenTelemetry GenAI 規約も指示本文を既定で記録せず opt-in とする方針を示しており、保存先と閲覧範囲を決める前にオンにしない運用と整合します。また、失敗ターンのステータス変更はフラグとは独立して効くため、フラグを付けない場合でもエラー集計の挙動確認は必須です。
- **A が合う条件**: collector に顧客指示や秘密情報が混ざり得るシステムプロンプトを、保存方針なしでまだ出したくない環境。
- **B が合う条件**: 保存先・保持期間・閲覧者を先に決定し、短い印付きの `--append-system-prompt` で属性の中身を確認してから本番の指示を載せる環境。
- **C を避ける理由**: 失敗ターンで `ERROR` が付く span 名がリリースノートに明記されておらず、対象 span を特定せずに閾値だけ緩めると監視の意味が崩れます。

## v2.1.346 更新後の実務手順と方針切替の条件

A を採用して安全に移行するための具体的な手順と、方針を切り替える条件は次のとおりです。なお、2026 年 12 月 14 日時点でこの変更に固有のレート制限・課金・専用サンプルの記載はなく、認証は既存の `OTEL_EXPORTER_OTLP_HEADERS` をそのまま使います。

### 1. `OTEL_LOG_SYSTEM_PROMPTS` は未設定のままにし、別経路も点検する

保持期間、閲覧者、custom および append のプロンプトに秘密情報や顧客指示が入り得るかを決めるまで、`OTEL_LOG_SYSTEM_PROMPTS` は未設定のままにします。ただし、`OTEL_LOG_RAW_API_BODIES` や `OTEL_LOG_USER_PROMPTS` が既にオンの環境では、`OTEL_LOG_SYSTEM_PROMPTS` を未設定にしても本文のコピーは止まらないため、既存設定も併せて確認します。

将来的に設定を置く場所の候補は、他の content 変数と同じくシェル環境変数、user settings、managed settings です。project / local settings に書いたときに有効になるかは未確認のため、v2.1.346 へ上げたあとに `/status` と実際のトレース出力で確認します。

### 2. エラー集計を span 名（および `span.type` 等の種別属性）で分割し、失敗を 1 件実測する

v2.1.346 への更新直後に、ダッシュボードとアラートの `ERROR` 集計を span 名ごと（自環境のトレースに `span.type` のような span 種別属性が付いている場合はそれも併せて）分割しておきます。そのうえで意図的に失敗ターンを 1 件発生させ、どの span のステータスが `ERROR` になったかを実測してから閾値を調整します。

あわせて、ダッシュボードやログ解析の凡例として `claude_code.managed_settings_resolved` イベントの `error.type` 列挙値（`helper_failed` 等）を span の `error.type` に流用しないようにします。

### 3. フラグを試す場合は短い印付き append で確認する

`OTEL_LOG_SYSTEM_PROMPTS` の挙動を検証するときは、本番のシステムプロンプトを流す前に、識別しやすい短い印を付けた `--append-system-prompt` で実行し、`claude_code.llm_request` の出力内容を確認します。二次情報の検証では `gen_ai.system_instructions` に印が入りましたが、`--system-prompt` による置換や組み込みプロンプト全文の挙動は未検証のため、自環境での確認対象に含めます。

### 4. 方針を切り替える条件（逆転条件）

- **B（フラグ有効化）へ進む条件**: 公式ドキュメントの span 表に `OTEL_LOG_SYSTEM_PROMPTS` の属性名、対象 span、値の形、内容上限が明記され、かつトレースの保存先と閲覧権限が既に承認済みであれば、B へ進んで問題ありません。
- **エラー閾値を更新する条件**: 失敗ターンで `ERROR` が付く対象 span 名が公式ドキュメントに反映され、自分の環境での 1 件実測とも一致したら、その span 名に限定して閾値を更新します。

## まとめ

Claude Code 2.1.346 では、既定オフの `OTEL_LOG_SYSTEM_PROMPTS` が追加されたほか、`OTEL_LOG_TOOL_DETAILS` の提示ツール名記録、span への属性追加、失敗ターンの `ERROR` ステータス化が行われました。一方で、2026 年 12 月 14 日時点の公式ドキュメントには新フラグ名や対象 span 名がまだ反映されておらず、仕様の細部には未確認事項が残っています。

実務では、`OTEL_LOG_SYSTEM_PROMPTS` は保存方針と閲覧範囲を決めるまで未設定を維持しつつ、更新後に `ERROR` 集計を span 名ごと（種別属性がある場合はそれも併用）に分けて失敗ターンを 1 件実測してから閾値を見直す進め方が安全です。フラグを試す場合も、本番指示ではなく短い印付きの `--append-system-prompt` から確認してください。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [Claude Code v2.1.346 Release Notes](https://github.com/anthropics/claude-code/releases/tag/v2.1.346)
- [Claude Code CHANGELOG.md](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
- [Claude Code v2.1.300 Release Notes](https://github.com/anthropics/claude-code/releases/tag/v2.1.300)
- [Claude Code Docs: Monitoring](https://code.claude.com/docs/en/monitoring-usage.md)（2026-12-14 取得）
- [Claude Code Docs: Environment variables](https://code.claude.com/docs/en/env-vars.md)（2026-12-14 取得）
- [Claude Code Docs: Settings reference](https://code.claude.com/docs/en/settings-reference.md)（2026-12-14 取得）
- [Claude Code Docs: Data usage](https://code.claude.com/docs/en/data-usage.md)（2026-12-14 取得）
- [OpenTelemetry Semantic Conventions: GenAI Spans](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-spans.md)（2026-12-14 取得）
- [クラスメソッド「Claude Code v2.1.346」](https://dev.classmethod.jp/articles/20261212-cc-updates-v2-1-346/)（二次情報）
- [anthropics/claude-code#79854](https://github.com/anthropics/claude-code/issues/79854)
- [anthropics/claude-code#115668](https://github.com/anthropics/claude-code/issues/115668)
