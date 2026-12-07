---
title: "Claude Code 2.1.339のセルフホストランナー互換性変更と移行手順"
emoji: "🔧"
type: "tech"
topics: ["ClaudeCode", "Kubernetes", "DevOps", "AI"]
published: false
---

2026年12月7日（UTC。日本時間 2026年12月8日 06:23）に公開された Claude Code 2.1.339（GitHub リリースタグ `v2.1.339`）では、セルフホストランナーにおける許可（`allow`）ルールの置き場所と、Kubernetes の読み取り専用マウントによる設定の読み方に互換性変更（breaking change）が入りました。

この記事では、Claude Code の [changelog](https://code.claude.com/docs/en/changelog) および関連する公式ドキュメントに基づき、2.1.339 で何が変わったのか、どの構成が影響を受けるのか、そして更新前に取るべき確認・移行手順を整理します。

![記事の全体像](/images/claude-code-2-1-339-github-p2_20261208/overview.png)
*この記事の全体像。以下、順に解説します。*

## Claude Code 2.1.339のセルフホストランナー変更とは

Claude Code の**セルフホストランナー**（`claude self-hosted-runner`）は、Team および Enterprise プラン向けの公開ベータ機能です。組織の Owner が管理画面で `Allow self-hosted environments` を有効にしたうえで、Linux または macOS のホストにランナーを配置し、Claude Code のクラウドセッションを自社のホスト環境で実行する仕組みを指します。

ランナーおよび任意のオートスケール用オーケストレータは、どちらも Linux または macOS を前提としており、既定のパスは作業領域が `/workspace`、設定ディレクトリが `~/.claude` です。各セッションは、ランナー起動時に一度だけ取得したホストの `~/.claude/` のスナップショットから、自分専用の設定ディレクトリを受け取ります。

### 設定がセッションへ届く構造

セッションが読み込む設定は、大きく分けて「ホストのスナップショット（`~/.claude/settings.json` と、`hooks`＝スクリプトや HTTP 通信を行うフック、`skills`＝拡張手順）」「チェックアウト側のリポジトリファイル（リポジトリ固有の指示ファイル `CLAUDE.md` や `.claude/settings.json` など）」「コントロールプレーン（クラウドセッションの作業をランナーへ送る管理側）の作業ペイロード」の3系統から来ます。

なお、Claude Code の権限ルールは `allow`（承認なしで許可）、`ask`（承認待ちのプロンプトを出す）、`deny`（どのモードでも拒否）の3種で構成され、セッション全体の承認挙動は `permission mode`（実行時の権限モード）で決まります。その一例が auto mode で、分類器が操作を審査し、拒否したものだけを止めます。

図の「条件を満たす」は、このあとの読み込み分岐（プロジェクトのスレッドかどうか、リポジトリの数、`--capacity`、checkout hook の有無）を指します。

```mermaid
flowchart TD
  subgraph hostBox["ランナーホスト"]
    hostSettings["~/.claude/settings.json"]
    hostHooks["hooks と skills"]
  end
  hostSettings --> snapshot["起動時に一度取るスナップショット"]
  hostHooks --> snapshot
  snapshot --> sessionDir["セッションごとの設定ディレクトリ"]
  sessionDir --> session["Claude Code セッション"]
  repoClaude["条件を満たす CLAUDE.md"] --> session
  repoSkills["条件を満たす skills"] --> session
  repoSettings["条件を満たす1リポジトリの<br/>.claude/settings.json"] --> session
  payload["コントロールプレーンの<br/>作業ペイロード"] --> session
```

スナップショットはランナー起動のたびに取り直されるため、稼働中のホスト上で `settings.json` を書き換えても、ランナーを再起動するまで次のセッションには反映されません。また、セッション専用の設定ディレクトリへコピーされるのはホスト側のスナップショットであり、リポジトリ側の設定ファイルがそのディレクトリへコピーされるわけではありません。

### 2.1.339 で入った主な変更点

2.1.339 では、セルフホストランナーを中心に次の変更・修正が記録されています。

- **`--trust-workspace false` の互換性変更**: リポジトリ側の権限付与を信頼しない設定である `--trust-workspace false` を使う場合、更新前にセッションが必要とする `allow` ルール、フルパスのフォルダ、Bash sandbox（Bash 実行時のネットワーク接続先などを制限する機能）の接続先（sandbox hosts）、モデルをホスト側の `settings.json` に配置する必要がある。
- **読み取り専用マウントの互換性変更**: Kubernetes の ConfigMap（設定ファイルを Pod へマウントするリソース）や Secret（機密情報をマウントするリソース）から読み取り専用で設定をマウントしている場合、その設定の読み方が変わりました。changelog が更新前の見直し対象として名指ししているのは、マウントした設定の `settings`、`rules`、`hooks`、`env` の4つです。それぞれがファイルなのか設定キーなのか、中身の何が変わるのかは、この箇条には書かれていません。隣接する箇条が具体的に挙げているのは、hook スクリプトの実行権限と、セッションディレクトリへ無いファイルだけを link または copy する配置方法です。
- **Kubernetes マウントの hook スクリプトとファイル配置**: マウントした hook スクリプトには `defaultMode: 0755`（ボリューム内のファイルに実行権限を付与する設定）が求められる。また、セッションディレクトリへ link または copy する処理は、存在しないファイルだけを追加する方式とするよう記されている。
- **ホスト設定コピー失敗時の起動警告**: 起動時にホスト設定をコピーできない場合、警告を出力するようになった。changelog には「fix the cause before you next update（次の更新の前に原因を解消すること）」と記載されている。
- **HTTP hook と Bash sandbox の併用**: `--proxy-authorization-*`（プロキシ認証オプション）と Bash sandbox を併用する HTTP hook（HTTP 通信を行うフック）では、各 hook の接続先ホストを `sandbox.network.allowedDomains` に記載する必要がある。なお、ランナー限定ではない変更として、会社プロキシ越しの HTTP hook も Bash sandbox 有効時は同じキーに各ホストを書く。
- **wrapper の環境変数転送**: ランナーの起動を包んで環境変数を渡す wrapper（ラッパー）について、固定リストで環境変数を渡している場合、`SESSION_INGRESS_URL`、`CLAUDE_RUNNER_API_BASE_URL`、`CLAUDE_CODE_RUNNER_FORWARDER_ORIGIN` の3つの名前を、子プロセスへの転送に含める必要が出ました。新しい値を作る作業ではありません。
- **バグ修正**: トークンを数分間更新できなかった際に実行中セッションが終了してしまう問題と、オブジェクトハッシュに SHA-256 を使う git リポジトリでセッションを開始できない問題が修正された。
- **バイナリ形式と実行環境の要件**: 全プラットフォームのバイナリが事前コンパイル形式になり、Linux と macOS ではスタックサイズ下限として 540 KB 以上が求められる。また、Linux では `vm.overcommit_memory=2`、7 GB 未満にある一部の `ulimit -d` の値、またはキャッシュを有効にした Rosetta 上の x64 環境で起動に失敗し得る。当たる `ulimit -d` の値の範囲は changelog に書かれていません。

### 現行のランナー設定・スナップショット・owner ロックの仕様

2.1.339 の変更点を正確に把握するうえで前提となる、現行の[リファレンス](https://code.claude.com/docs/en/self-hosted-environments-reference)および[カスタマイズガイド](https://code.claude.com/docs/en/self-hosted-environments-configuration)の仕様は次のとおりです。

- **`--trust-workspace` の既定値と挙動**: 既定は `on` です。`on` のときはリポジトリ内の `permissions.allow` と追加ディレクトリの指定（`additionalDirectories`）が尊重されます。`false` にするとリポジトリの権限付与（permission grant）を破棄し、`allow` はホスト設定の `settings.json` に置く設計になります。また、`false` ではリポジトリのプラグイン有効化（`enabledPlugins`、v2.1.323 以降）と追加マーケットプレイス指定（`extraKnownMarketplaces`）を読まず、`.mcp.json`（外部ツール連携用の MCP サーバー定義ファイル）のサーバーもホスト側の `~/.claude/settings.json` の `enabledMcpjsonServers` などリポジトリ以外の設定で承認しない限り読み込みません（v2.1.319 以降）。
- **リポジトリ設定と `CLAUDE.md`・`skills` の読み込み分岐**:
  - **プロジェクトのスレッド（project thread）**: 公式の設定ページが「a thread in a project」と書くセッションです。通常の単一リポジトリや複数リポジトリのセッションとは別で、開始位置にかかわらず、どのリポジトリの `.claude/settings.json`、`.mcp.json`、`skills` もプロジェクト設定として読み込みません。画面名や起動フラグでの識別は、公式の設定ページには書かれていません。このスレッドへ skill を渡す公式の置き場はランナーイメージですが、イメージ内のディレクトリ名も同じページには書かれていません。
  - **プロジェクトスレッド以外の単一リポジトリ**: そのリポジトリの `.claude/settings.json` がユーザー基準の上に重なります。
  - **プロジェクトスレッド以外の複数リポジトリ**: 開始ディレクトリの1ファイルだけがプロジェクト設定になります。既定の `--capacity 1`（同時実行セッション数1）かつ組み込みチェックアウトの場合は、一覧の先頭リポジトリで開始します。一方、`--capacity` が 1 より大きい場合、または checkout hook（組み込み以外のチェックアウト処理を行うフック）がある場合は、チェックアウトを含むセッション用ディレクトリで開始するため、どのリポジトリの `.claude/settings.json` と `.mcp.json` もプロジェクト設定として読み込みません。
  - **`CLAUDE.md` と `skills`**: 各リポジトリの `CLAUDE.md` は、PR Steward（ランナーイメージやチェックアウトの `CLAUDE.md` と rules を読まず、リポジトリの既定ブランチの指示を読む仕組み）を除き、開始位置にかかわらず読み込みます。ここの `rules` は、そのイメージとチェックアウトが持つ指示用の rules です。読み取り専用マウントの見直しで changelog が名指しする `rules` と同一だとは、公式の設定ページは書いていません。プロジェクトスレッドの外では `skills` も読み込みます。
- **ホスト設定のパス記法**: ホスト側の設定で、ファイルの読み取り（`Read`）と編集（`Edit`）の権限ルールにパスを指定する場合は、`//` で始まる絶対パスまたは `~/` で始まるホーム相対パスで記述します。それ以外のパターンは、設定ファイルの位置またはカレントディレクトリを基準に解決されます。
- **スナップショットの保存方式（`--host-config-snapshot`）**: v2.1.271 以降の既定は `disk` です。コピーを `--base-dir`（ランナーの基準ディレクトリ指定フラグ）配下に置き、セッション開始時にメモリ上のダイジェストと照合します。コピーが改変されていた場合はセッションが失敗し、ランナーを再起動するまで後続セッションを拒否します。`memory` 方式はヒープ上に全体を保持し、上限は 64 MiB です。上限を超えるとホスト設定なしでセッションを開始し、その旨を表示します。`disk` に書き込めない場合、その実行は `memory` を使います。
- **owner ロックの仕組み**: ランナーは一度に1つの owner のセッションだけを実行します（`A runner serves one owner at a time`）。`--lock-to-account`（起動時に特定のユーザーアカウントへ固定するフラグ）が未指定の既定状態では、最初に拾ったセッションの owner にロックされます。人が自分で始めるセッションの owner はその人のアカウントです。一方、Slack などのチャネルからセッションを開始する Claude Tag のチャネルセッションにはユーザーアカウントが付かず、開始した Claude Tag エージェントが owner になります。そのため、Slack の送信者が別々の人であっても同じ owner とみなされ、`--capacity` が 1 より大きい場合や `--drain-grace-sec`（終了前猶予秒数）が正の場合は、同じエージェントにロックされたランナーが別の人のセッションも処理します。`--lock-to-account` を指定すると、起動時にそのアカウントへ固定され、アカウントを持たない Claude Tag のチャネルセッションは受け取りません。

## 注意点

2.1.339 の変更点は影響範囲が広そうに見えますが、公式の一次資料を突き合わせると、適用条件や未確定事項の境界を分けて読む必要があります。

### 既定の `--trust-workspace on` フリートまで移設必須ではない

`allow`・フォルダ・sandbox 接続先・モデルをホストの `settings.json` へ置くよう求める breaking の記述は、`--trust-workspace false` に付いています。フラグの既定は `on` であり、現行のリファレンスも「`on` のランナーはリポジトリの `permissions.allow` と `additionalDirectories` を尊重する」と明記しています。既定のまま運用しているランナー群にまで、更新前にリポジトリ側の `allow` を捨てる対応を広げる必要はありません。

### `sandbox.*` に関する一次資料間の記載の並び

sandbox については、2つの記述が併存しています。changelog は `--trust-workspace false` の更新前に sandbox hosts をホストの `settings.json` へ置くよう書いています。一方、フラグのリファレンスには「repository-committed `sandbox.*` settings still apply either way（リポジトリにコミットされた `sandbox.*` 設定はどちらでも適用される）」という文が残っています。

したがって、「sandbox の接続先をホストへ移さないと無効になる」とまでは一次資料が揃っていません。また、changelog の `sandbox hosts` が `sandbox.network.allowedDomains` だけを指すのか `sandbox.*` 全体を指すのかも、2.1.339 の文面だけでは一意に決まりません。リリース（2026年12月7日 21:23 UTC）以降にリファレンス側の文言が書き換わる可能性も残っているため、後述する検証ランナーで実挙動を確認するのが安全です。

### 起動警告と `memory` フォールバックの関係

「host config can't be copied」は起動時の警告です。同じリファレンスには、`disk` スナップショットを書けない実行では `memory` を使うという v2.1.271 以降の説明が残っています。ただし、この警告文と `memory` フォールバックが同一の処理経路であるか、また警告の実際のログ全文がどのような文面かは未確認です。なお、`memory` 方式で 64 MiB を超えた場合はホスト設定なしでセッションが始まる点に注意が必要です。

### Kubernetes の `defaultMode: 0755` と「無いファイルだけ link/copy」の扱い

Kubernetes の [Pod API 仕様](https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/)では、ConfigMap と Secret の `defaultMode` の既定値は `0644` であり、`items` によるファイル単位の `mode` が指定されていない場合にだけボリューム全体の `defaultMode` が使われます。ボリューム全体を `0755` にすると、ファイル単位の `mode` を持たないほかの設定ファイルまで実行可能になります。changelog が名指ししているのは `defaultMode: 0755` ですが、ファイル単位の `mode` を禁止する記述はありません。

また、「無いファイルだけを link または copy する」という記述は changelog の指示そのものです。更新済み hook が古いコピーのまま残るといった記載は公式ドキュメントにはないため、推測で指示を無視せず、実機で配置動作を確認したうえで運用に組み込みます。

### 複数リポジトリ・プロジェクトスレッドでの設定非読み込みは 2.1.339 固有ではない

プロジェクトスレッドでリポジトリ設定を読まない挙動や、複数リポジトリで `--capacity` が 1 より大きい場合・checkout hook がある場合にリポジトリの `.claude/settings.json` を読まない挙動は、現行のカスタマイズガイドに版番号なしで記載されており、2.1.339 の変更項目には挙がっていません。なお、単一リポジトリで `--capacity` を 1 より大きくした場合に `.claude/settings.json` が読まれるかどうかは、同じ節に記載がなく未確認です。

### wrapper の3環境変数と公開ドキュメントの記載範囲

wrapper について changelog は「固定リストに今はこれらが必要（`SESSION_INGRESS_URL`、`CLAUDE_RUNNER_API_BASE_URL`、`CLAUDE_CODE_RUNNER_FORWARDER_ORIGIN`）」と書いており、必要な環境変数の全体がこの3つだけとは述べていません。カスタマイズガイドでは、環境を作り直す wrapper について full environment（環境全体）を渡すよう案内しています。

3変数のうち、`CLAUDE_RUNNER_API_BASE_URL` は checkout hook の変数として「Anthropic API base URL for session-scoped calls」と定義されていますが、残り2変数の定義は公開されている設定ページ・リファレンスページには見当たりません。

### CVE・アドバイザリの確認状況と適用範囲外・未確認事項

2026年12月8日時点の確認では、今回の変更を指す CVE 番号や公開アドバイザリは確認されていません（NVD API のキーワード `Claude Code trust-workspace` および `claude code self-hosted runner` はいずれも 0 件、GitHub の `anthropics/claude-code` 公開 Security Advisories 直近 20 件にも一致なし）。ただし、検索範囲外に割り当てがある可能性を完全に閉じるものではありません。

また、次の環境は今回の対象外です。

- セルフホスト環境を有効にしていない組織（既定は `off`）
- クラウドセッションを使わないローカル端末や IDE 単体利用
- Windows（セルフホストランナーのサポート対象外）

そのほか、現時点で公式ドキュメントから確定できない未確認事項として次が挙げられます。

- ホスト `settings.json` の `model` が、コントロールプレーンから送られるモデル指定を上書きするかどうか
- デスクトップ側（trust ダイアログ、VS Code、CLI の `claude -p`、SDK）の[権限ドキュメント](https://code.claude.com/docs/en/permissions)には「trust が無くても `deny` と `ask` は制限として効く」とあるが、セルフホストランナーの `--trust-workspace false` でも同様かどうか
- `additionalDirectories` の各値にフルパスが必須かどうか（changelog の `folders (full paths)` と、リファレンスページの相対パス例 `["../docs/"]` は別の記述として残っている）
- ポーリング（poll）の数値 RPM 上限、数値 SLA、設定移設に伴う課金条件（リファレンスには失敗種別としての `429` と、最後に成功した poll からの経過秒数メトリクス `claude_code_self_hosted_runner_last_poll_age_seconds` を 60 秒超でアラートする推奨例、およびオーケストレータ側の 90 秒例が記載されている）

## バージョン履歴と条件別の設定読込整理

2.1.339 の変更は単発ではなく、2.1.319 から段階的に進んできた `--trust-workspace false` の厳格化の延長線上にあります。

### `--trust-workspace false` に関する公式変更の変遷

| バージョン（日付） | 公式 changelog の主な内容 |
|---|---|
| 2.1.319（2026-11-06） | リポジトリの設定ファイルと `skills` の中の hook も動かさない（`.mcp.json` の未承認サーバー skip も同版以降） |
| 2.1.323（2026-11-12） | リポジトリの設定はホスト側の hook を無効化できず、プラグインのオンオフ（`enabledPlugins`）もできない（VS Code の未信頼フォルダも同文） |
| 2.1.326（2026-11-16） | 無視するリポジトリ設定を拡大。値はユーザー設定または管理設定（managed settings）に置く（キー一覧の明記なし） |
| 2.1.339（2026-12-07） | 更新前に `allow`、フルパスのフォルダ、sandbox hosts、`model` をホスト `settings.json` に置く。読み取り専用 ConfigMap/Secret の読み方、hook の `defaultMode: 0755`、無いファイルだけの link/copy、wrapper の3変数、HTTP hook の許可ドメインも同じ版 |

### 実行条件ごとの設定読み込みマトリクス

自分のランナーでどのファイルが効くかを判断するため、実行トポロジと `--trust-workspace` の組み合わせを整理します。

| 実行条件 | リポジトリの `allow` / `.claude/settings.json` | ホスト `settings.json` | リポジトリの `CLAUDE.md` と `skills` |
|---|---|---|---|
| プロジェクトのスレッド | どのリポジトリの `.claude/settings.json` もプロジェクト設定にならない | 全セッション共通の基準としてスナップショットされる | PR Steward を除き、各リポジトリの `CLAUDE.md` を開始位置にかかわらず読む。`skills` は読まない（ランナーイメージに配置） |
| フラグ既定 `on`、プロジェクトスレッド以外、単一リポジトリ、`--capacity 1`、組み込み checkout | `permissions.allow` と `additionalDirectories` が尊重される | 全セッション共通の基準としてスナップショットされる | PR Steward を除き、開始位置にかかわらず `CLAUDE.md` を読む。`skills` も読む |
| フラグ `false`、上記と同じトポロジ | permission grant を破棄。`allow` はホスト側へ書く | changelog は `allow`、フォルダ、sandbox hosts、`model` を更新前に置くよう記載 | `CLAUDE.md` と `skills` の読み込みは上の行と同じ。2.1.319 以降、`false` ではリポジトリの設定ファイルと `skills` の中の hook は動かさない。2.1.339 はこの読み込み自体は変更項目にしていない |
| プロジェクトスレッド以外の複数リポジトリで、`--capacity > 1` または checkout hook あり | 現行設定ページでは、どのリポジトリのファイルもプロジェクト設定として読まない（2.1.339 の変更項目外） | 全セッションで効かせる許可と hook の置き場 | PR Steward を除き、各リポジトリの `CLAUDE.md` を開始位置にかかわらず読む。プロジェクトスレッドの外では `skills` も読む |

### モデル指定の優先順位と判断の目安

Amazon Bedrock や、設定ページが Bedrock と並べるモデルの送信先である Agent Platform などのプロバイダ環境では、コントロールプレーンがセッションのモデルを送り、指定がないときはプロバイダの既定が使われます。同じ節では `ANTHROPIC_MODEL` と `ANTHROPIC_DEFAULT_MODEL` をセッション環境から外す仕様も記されています。

一方、[設定リファレンス](https://code.claude.com/docs/en/settings-reference)では、1 セッション内での優先順位は `--model` が `ANTHROPIC_MODEL` より優先し、どちらも settings の `model` キー（managed 設定の `model` を含む）より優先するとされています。ホスト `settings.json` の `model` がコントロールプレーンの値を上書きするかは未確認のため、モデル固定が必要な環境では更新前後に実効モデルを確認しておくのが確実です。

## 2.1.339への更新前チェックと移行手順

更新作業は、影響範囲の切り分けから始め、検証ランナーで挙動を確認したうえで本番へ反映します。

### 1. 影響範囲の切り分け

まず、ランナーの起動引数 `--trust-workspace` と環境変数 `SELF_HOSTED_RUNNER_TRUST_WORKSPACE` を確認し、`false` かどうかを切り分けます。既定の `on` であれば、`allow` 移設の breaking 対象外として扱えます。

ただし、次の項目は `--trust-workspace` の値にかかわらず確認が必要です。

- Kubernetes の ConfigMap / Secret による読み取り専用マウントの有無
- 子プロセスの環境を作り直す wrapper の有無
- `--proxy-authorization-*`（または会社プロキシ）と Bash sandbox を併用する HTTP hook の有無
- Linux / macOS のスタックサイズ下限（540 KB 以上）と、Linux の起動条件（`vm.overcommit_memory=2`、7 GB 未満の一部の `ulimit -d`、キャッシュ有効の Rosetta 上の x64）

あわせて環境変数 `SELF_HOSTED_RUNNER_HOST_CONFIG_DIR` も確認します。未指定ならスナップショット元は `~/.claude`、指定されていればそのディレクトリです。空ディレクトリを指している場合、ホスト設定の取り込み自体が無効になります。

### 2. `--trust-workspace false` ランナーのホスト `settings.json` 移設

`--trust-workspace false` のランナーでは、更新前にスナップショット元の `settings.json`（未指定時は `~/.claude/settings.json`）へ、セッションが必要な `allow` と、使用している `model` を記述します。フルパスのフォルダと sandbox の接続先も、changelog は同じファイルへ置くよう書いています。ただし、フォルダの設定キーが `additionalDirectories` なのか、sandbox の接続先が `sandbox.network.allowedDomains` だけなのか `sandbox.*` 全体なのかは、注意点のとおり一次資料では一意に決まっていません。キー名を断定して書かず、検証ランナーで実効を確認します。

このとき、ランナーイメージ内の `managed-settings.json`（管理設定ファイル）に次のキーが入っていないか確認します。

- **`allowManagedPermissionRulesOnly: true`**: ユーザー設定・プロジェクト設定・ローカル設定（`local`）・CLI の `--settings` 指定にある `allow` / `ask` / `deny` が評価されなくなります。ホストの `settings.json` はユーザー設定として配布されるため、このキーが有効だとホスト側へ書いた `allow` は権限を付与しません（既定は未指定で、ユーザー設定も評価されます）。
- **`sandbox.network.allowManagedDomainsOnly: true`**: 管理設定の `allowedDomains` とドメイン許可ルール `WebFetch(domain:...)` だけが有効になり、ユーザー設定とプロジェクト設定の接続先は無視され、許可外はプロンプトではなくブロックになります。

リポジトリ側の `sandbox.*` が残って効くかを検証する場合は、同じ接続先をホストとリポジトリの両方に書かず、「ホストだけ」「リポジトリだけ」「どちらにも書かない」の3パターンに分けます。実効の permission mode は、wrapper がコマンドラインの最後に付ける `--permission-mode` か、その後にクライアントがセッションへ付けたモードです（設定ページの例は auto）。取りうる名前の一覧は、同じページが permission modes の説明へ委譲しているため、ここでは列挙しません。3パターンで揃えて記録するのは、そのモードと、同じ操作が事前許可・プロンプト・拒否のどれになったかです。

### 3. パス記法・MCP サーバー・プラグインの配置

ホスト設定へ移す際の個別ルールは次のとおりです。

- **`Read` / `Edit` のパス記法**: ホスト設定では `//` 絶対パスまたは `~/` ホーム相対パスで記述します。
- **プラグインの有効化**: v2.1.323 以降、`--trust-workspace false` ではリポジトリの `enabledPlugins` を読まないため、必要なプラグイン有効化はホスト側に置きます。
- **MCP サーバー（`.mcp.json`）の扱い**: リポジトリの `.mcp.json` は、そのセッションがファイルを読む構成（単一リポジトリ、または `--capacity 1` かつ組み込み checkout の複数リポジトリの先頭）でのみ利用できます。読む構成で `--trust-workspace false` の場合は、ホスト設定の `enabledMcpjsonServers` で承認します。
- **`.mcp.json` を読まない構成での MCP サーバー配置**: プロジェクトスレッドや、`--capacity > 1`・checkout hook ありの複数リポジトリでは承認キーを足してもサーバー定義が増えません。`settings.json` 自体にはサーバー定義のフィールドがないため、目的に応じて次の置き場を使い分けます。
  - コントロールプレーンが配る既存の claude.ai コネクタを残したまま HTTP または SSE サーバーを追加したい場合: 管理側設定キーの `managedMcpServers`（v2.1.259 以降。エントリは `http` または `sse` で、`url` は `https://`）、ホストでの `claude mcp add --scope user`（ホスト側の `.claude.json` の `mcpServers` に記録。`SELF_HOSTED_RUNNER_HOST_CONFIG_DIR` が空ディレクトリを指すと配布されない。未指定とは別）、または wrapper の `--mcp-config` を使う。
  - stdio サーバーを使う場合: `managedMcpServers` の対象外のため、user scope または `--mcp-config` に置く。
  - サーバー集合を管理側で固定したい場合: `managed-mcp.json` を使う（ただし、ホストにこのファイルがあると、一部の例外を除きコントロールプレーンが配るコネクタは読まれなくなる）。

### 4. 読み取り専用 ConfigMap / Secret の見直し

Kubernetes で ConfigMap または Secret を読み取り専用マウントしている場合、changelog が名指しする `settings`、`rules`、`hooks`、`env` は、マウント内でその名前に当たるものを洗い出す対象です。4つそれぞれについて、何をどう変えるかは changelog のその箇条に書かれていません。更新前に手順として具体化できるのは、次に書く hook の実行権限と、無いファイルだけの link / copy です。それ以外は、実マウントを見て差分があるかを確認するにとどめます。

hook スクリプトには実行権限が必要です。changelog はボリュームの `defaultMode: 0755` を挙げていますが、ほかの設定ファイルまで実行可能にしたくない場合は、Kubernetes のファイル単位 `mode` で hook だけを `0755` にできるか検証ランナーで確認します。また、セッションディレクトリへの link または copy 処理は、存在しないファイルだけを追加するように揃えます。

### 5. wrapper と HTTP hook の設定更新

子プロセスの環境を作り直す wrapper を使っている場合は、`SESSION_INGRESS_URL`、`CLAUDE_RUNNER_API_BASE_URL`、`CLAUDE_CODE_RUNNER_FORWARDER_ORIGIN` の3変数を含め、カスタマイズガイドの案内どおり full environment を転送する形に合わせます。

また、`--proxy-authorization-*`（または会社プロキシ）と Bash sandbox を併用する HTTP hook がある場合は、各 hook のホストを `sandbox.network.allowedDomains` に記載します。

### 6. 再起動と検証ランナーでの確認観点

ホスト設定を変更したあとは、起動時スナップショットを取り直すため**必ずランナーを再起動**します。

本番と同じマウント構成の検証ランナーを用意し、更新前後で次の点を確認します（検証手順の番号付きテスト計画は公式リリースノートにはないため、現場での確認観点として整理しています）。

1. **前提状態の記録**: 実効の permission mode（見方は手順2）と `allowManagedPermissionRulesOnly` の値を先に記録する。管理ルールのみ有効な環境では「ホストのユーザー設定にだけ置いた `allow` は効かない」ことを期待結果とする。
2. **`allow`・`ask`・`deny` の切り分け確認**: `allowManagedPermissionRulesOnly` が未指定の環境で、移設した `allow` にだけ載る操作が承認なしで通ることを確認する。UI の承認待ちを確かめたい操作は明示の `ask` に一致するものを使う。wrapper が auto mode（分類器が操作を審査して拒否したものだけ止めるモード）を付けていると、承認画面が出なかっただけでは `allow` が効いたのか分類器が通したのか判別できない。また、コントロールプレーンは既定で `Bash` を含む通常のツール呼び出しを事前承認するため、「`allow` に書いていないから止まるはず」という前提だけで合格判定にしない。なお、明示の `ask` はプロンプトになり（セルフホストセッションには端末が付かないため未回答プロンプトはターンを止める）、`deny` はどのモードでもブロックされる。
3. **複数リポジトリ横断での権限拡大チェック**: ホストの `settings.json` はそのランナーの全セッションに配布される。ランナーが複数リポジトリを扱う場合、移設前は特定リポジトリ内だけで許可されていた操作が、別のリポジトリのセッションでも承認なしで通るようになっていないか確認する。なお、[デプロイドキュメント](https://code.claude.com/docs/en/self-hosted-environments-deploy)には、環境への投入に環境単位のアクセス制御はなく、組織のメンバーはどの環境へもセッションを送れると記されている。
4. **付随項目の確認**: hook スクリプトが正常に実行されること、利用している場合は SHA-256 の git リポジトリやトークン更新が数分止まるケースが通ることも合わせて確認する。2.1.339 で「host config can't be copied」の起動警告が出た場合は、原因を特定して次の更新前に解消する。

### 7. 共有ホストにおける権限と手順の分離設計

複数チームや複数リポジトリでランナーホストの設定・マウントを共有する場合、各 `allow` ルールをホスト側へ移す前に「その設定を受け取る全セッションに付与してよいか」で仕分けます。

実務上の役割分担は次の形が明確です。

- **基盤側が持つもの**: スナップショット元の `settings.json`（およびイメージ内の `managed-settings.json`）、プロジェクトスレッド向けの `skills`（ランナーイメージへ同梱）。
- **プロジェクト側が持つもの**: 各リポジトリの `CLAUDE.md`（手順の記述）。PR Steward に効かせる指示はチェックアウト側ではなくリポジトリの既定ブランチに置く。プロジェクトスレッドの外であれば `skills` もリポジトリに置ける。

`--trust-workspace false` の下では、リポジトリ側の `allow`、追加ディレクトリ、プラグイン有効化、リポジトリ hook、未承認の `.mcp.json` を手順の前提にしない設計へ揃えます。

なお、今後の公式ドキュメント更新で次の変化が起きた場合は、運用判断を切り替える必要があります。

- リファレンスページから `sandbox.*` の `either way` 記述が消え、リポジトリ側の sandbox 設定は無効と明記された場合: sandbox 接続先のホスト移設を必須へ引き上げる。
- 後続の changelog でホスト設定コピー失敗時の挙動が警告からセッション拒否へ変わった場合: 起動前の確認条件をその版の仕様に合わせて見直す。

## まとめ

Claude Code 2.1.339 のセルフホストランナーにおける互換性変更は、主に `--trust-workspace false` で運用しているランナーと、Kubernetes の ConfigMap / Secret を読み取り専用マウントしている環境に影響します。

- `--trust-workspace false` のランナーは、更新前に `allow`、フルパスのフォルダ、sandbox 接続先、`model` をホストのスナップショット元 `settings.json` へ配置し、ランナーを再起動してスナップショットを取り直す。
- 既定の `--trust-workspace on` フリートは `allow` 移設の対象外だが、読み取り専用マウント、wrapper の3環境変数、HTTP hook の `sandbox.network.allowedDomains`、スタック下限 540 KB や Linux の起動条件はフラグと別に確認する。
- 読み取り専用マウントでは `settings` / `rules` / `hooks` / `env` を見直し、hook スクリプトの実行権限（`defaultMode: 0755` またはファイル単位 `mode` の検証）と、無いファイルだけの link / copy を整える。
- 検証ランナーでは実効の permission mode と管理設定キー（`allowManagedPermissionRulesOnly` / `sandbox.network.allowManagedDomainsOnly`）を記録したうえで、複数リポジトリ横断での権限拡大がないかまで確認する。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [Claude Code changelog（2.1.339 / 2.1.326 / 2.1.323 / 2.1.319）](https://code.claude.com/docs/en/changelog)
- [Claude Code CHANGELOG.md（GitHub）](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
- [Claude Code リリースタグ v2.1.339](https://github.com/anthropics/claude-code/releases/tag/v2.1.339)
- [Self-hosted environments overview](https://code.claude.com/docs/en/self-hosted-environments)
- [Self-hosted environments reference](https://code.claude.com/docs/en/self-hosted-environments-reference)
- [Customize self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments-configuration)
- [Deploy self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments-deploy)
- [Settings reference](https://code.claude.com/docs/en/settings-reference)
- [Settings example](https://code.claude.com/docs/en/settings-example)
- [Permissions](https://code.claude.com/docs/en/permissions)
- [Kubernetes Pod API（ConfigMapVolumeSource / SecretVolumeSource）](https://kubernetes.io/docs/reference/kubernetes-api/core/pod-v1/)
