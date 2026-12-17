---
title: "チャット許可とCLI型エージェント禁止の差をデータ経路・実行権限・監査記録で審査する"
emoji: "🔒"
type: "tech"
topics: ["Security", "Governance", "AIAgent", "ClaudeCode", "GitHubCopilot"]
published: false
---

社内では GitHub Copilot や Gemini のチャット利用を許可している一方で、Claude Code のような CLI 型コーディングエージェントは機密規程で一律に禁止している組織が少なくありません。本記事では、OpenSecurity（ラピスラズリ合同会社）が 2026 年 12 月 16 日に公開した設計ノートおよび公式ガイド #E1 / #E2 を題材に、Anthropic・GitHub・Google・DeepSeek の公開文書（2026 年 12 月 17 日時点）と突き合わせながら、ガバナンス担当者が審査票の行と列を設計するための判断材料を整理します。

なお、OpenSecurity の設計ノートおよびガイドに記載された数値や構成は事業者自身による公開情報であり、本記事の後半で各社公式文書との比較や検証上の注意点を整理します。

![記事の全体像](/images/cli-zenn-dev-opensecurity-p9_20261217/overview.png)
*この記事の全体像。以下、順に解説します。*

## 経路・権限・監査による解禁審査の枠組みとは

OpenSecurity が 2026 年 12 月 16 日に公開した Zenn ノート「[AIコーディングエージェントが規程で止まる理由](https://zenn.dev/opensecurity/articles/osec-ai-coding-agent-governance)」と、同日に最終確認された公式ガイド #E1「[Claude CodeなどのAIエージェントが社内で禁止されている場合の導入審査](https://opensecurity.jp/guides/ai-coding-agent-enterprise-governance.html)」は、チャット許可と CLI 型禁止の非対称を題材に、情報システム部門・CTO・VPoE 向けの導入審査の考え方を提示しています。解禁の単位を製品名ではなく、「データが通る経路」「実行できる権限」「残る監査記録」の 3 点へ移す構成です。

ガイド #E1 は、社内規程が AI コーディングエージェントを禁止する対象を次の 4 つに切り分けています。

- 国外へのデータ送信
- 第三者事業者への処理委託
- 端末外へのコード送信そのもの
- AI によるローカルファイルの変更とコマンド実行

そのうえで、導入審査の 5 条件として「処理委託と送信先」「端末から出る情報の範囲」「エージェントの実行権限」「保存範囲と監査記録」「法人運用と業務適合性」を置いています。禁止対象と審査 5 条件の対応は次のとおりです。

```mermaid
flowchart TD
  ban["社内規程が禁じる対象"]
  b1["国外へのデータ送信"]
  b2["第三者への処理委託"]
  b3["端末外へのコード送信"]
  b4["ローカルのファイル変更と<br/>コマンド実行"]
  ban --> b1
  ban --> b2
  ban --> b3
  ban --> b4
  c1["処理委託と送信先"]
  c2["端末から出る情報の範囲"]
  c3["実行権限"]
  c4["保存範囲と監査記録"]
  c5["法人運用と業務適合性"]
  b1 --> c1
  b2 --> c1
  b3 --> c2
  b4 --> c3
  c1 --> c4
  c2 --> c4
  c3 --> c4
  c4 --> c5
```

ガイド #E1 には 2 つの比較表があります。第 1 の表は、チャット版 AI、クラウド型エージェント、自社管理環境の LLM、OpenSecurity が提供する製品である OpenSecurity Code の 4 方式を、「推論先と転送範囲」「送信前の秘匿処理」「実行権限の確認」「保存・監査」「適合する条件」の 5 列で比較します。第 2 の表は、OpenSecurity Code の利用経路を専用 CLI である `osec` と、外部ツールから OpenAI 互換 API へ直接接続する経路の 2 つに分け、変換・読取・ファイル変更・監査の違いを並べています。

関連ガイドである #E2「[ZDR・ソースコード暗号化ゲートウェイ](https://opensecurity.jp/guides/zdr-source-code-encryption-gateway.html)」は、学習オプトアウト、ZDR 契約（Zero Data Retention：推論プロバイダ側で入出力データを保持しない契約形態）、汎用 DLP（Data Loss Prevention：機密情報の外部流出を検知・遮断する仕組み）、OpenSecurity Code の 4 つを、学習利用・データ保持・推論側が扱う情報・処理単位の確認・残る確認事項で比較しています。

OpenSecurity Code の公開上の構成は、専用 CLI `osec` と OpenAI 互換エンドポイント `/code/v1/chat/completions` です。対応言語群は Python、TypeScript / JavaScript（TSX を含む）、Go、PHP で、ソースコード中の識別子の仮名化（元の名前を別の記号に置き換える処理）は端末側で Tree-sitter（ソースコードの構文木を解析するパーサ）を用いて行い、元の名前との対応表は端末に残すとガイドは記載しています。

ガイドが OpenSecurity Code について描くデータの通り道は次のとおりです。

```mermaid
flowchart LR
  term["利用者端末"]
  gw["国内自社拠点の推論基盤"]
  ext["外部クラウド AI API"]
  term -->|"TLS 1.3 で<br/>変換後コード"| gw
  gw -->|"業務データの転送はしない<br/>（ガイド記載）"| ext
```

端末から国内の推論基盤への通信は残ります。ガイドが「0 バイト」と表現しているのは、国内推論基盤から外部クラウド AI API への業務データ転送の側です。

## ガイドの記載を読むうえでの注意点

OpenSecurity のガイドにある数値や到達の記載は、2026 年 12 月 17 日に取得したガイド HTML 上の事業者自身の説明であり、独立した第三者による測定報告書は確認されていません。審査票の根拠として参照する前に、次の限界と未確認事項を押さえる必要があります。

- **「0 バイト」は端末からの無通信ではない**: 端末から国内拠点の推論基盤へは TLS 1.3 で変換後のコードが送信されます。ガイドが 0 バイトとするのは、国内推論基盤から外部クラウド AI API への業務データ転送です。
- **仮名化は暗号化ではない**: ガイド #E2 が明記しているとおり、Tree-sitter による処理は識別子とコメントの置換であり暗号化ではありません。予約語、制御構造、標準 API の形は残ります。また、画像・PDF・バイナリは変換対象外です。
- **HMAC-SHA256 は第三者公開鍵検証ではない**: HMAC-SHA256 はサーバーが持つ共有秘密鍵で生成するメッセージ認証コードであり、公開鍵で第三者が検証できる Ed25519 とは検証の形が異なると #E2 は説明しています。また、記録が示すのはシステムが残した一時バッファの処理結果であり、GPU メモリや推論時の KV キャッシュ全域を第三者が検査できることを意味しません。
- **本文非保存は事後調査の制約にもなる**: ガイドは実行記録のフィールド例として、外部転送量やディスク書込量を示す `externalBytes: 0`・`diskBytes: 0` や、署名方式を示す `signatureAlgorithm: "HMAC-SHA256"` などを挙げ、プロンプト本文と生成応答は記録しないとしています。裏返すと、インシデント発生後に「どのプロンプトが送られたか」を全文で追う監査には使えません。
- **モデル構成・料金・権限設定はベンダー自己申告**: OpenSecurity のガイドは国内専有基盤上で DeepSeek 系モデルを動かす構成としていますが、圧縮していない公式フルウェイトモデルでの国内専有配置、MoE（Mixture of Experts：複数の専門サブネットワークを切り替えるモデル構造）のエキスパート数 384、最大コンテキスト 1,048,576 トークン、ディレクトリ権限 `0700`、設定ファイル権限 `0600`、許可外モデルの `400 MODEL_NOT_ALLOWED` はいずれもガイド HTML 上の自己申告です。DeepSeek 側の公開ニュース（2026 年 9 月 10 日）は DeepSeek-V4.1-Flash を 552B パラメータの MoE と記載し、changelog は 1214 更新（2026 年 12 月 14 日、API 名 `deepseek-flash`）を記載していますが、384 エキスパートや OpenSecurity の国内専有配置は DeepSeek の一次資料では確認できていません。料金（税抜月額で Standard 約 5 千円、Pro 5 倍 約 1.5 万円、Pro 20 倍 約 3 万円、Free Trial 0 円、Enterprise は 5 名以上・6 ヶ月から、2026 年 12 月 17 日時点）もガイド上の自己申告です。
- **別文書や社内規程との突合は別途必要**: ガイドが案内する公開セキュリティ仕様書および委託先チェックシート 22 問の本文はガイド HTML 外の資料であり、実文の確認が別途必要です。また、3 列による審査方式が誤承認や過剰禁止をどの程度抑えるかを計測した公開一次資料も確認されていません。各社の公開文書と自社規程の条文との突合は、組織ごとに行う必要があります。

## ガイドの3点・5条件・比較表の列にあるずれをどう整理するか

ガイド #E1 をそのまま社内の審査票へ写そうとすると、タイトルの 3 点、本文の 5 条件、比較表の列で名前と粒度が揃っていないことに気づきます。

| 社内で欲しい列 | ガイドの 5 条件の該当箇所 | 比較表の該当列 | 構造上のずれ |
|---|---|---|---|
| データ経路 | 処理委託と送信先、端末から出る情報の範囲 | 推論先と転送範囲、送信前の秘匿処理 | 5 条件も比較表も「送信先」と「送信前変換」を 2 つに分けるが、題は 1 語に束ねている |
| 実行権限 | エージェントの実行権限 | 実行権限の確認 | チャット行の中身は「連携機能・ブラウザ拡張の権限範囲」であり、端末副作用の有無とは別の文になっている |
| 監査記録 | 保存範囲と監査記録 | 保存・監査 | 「保持の有無」と「誰が検証できるか」が 1 列に混在している |
| （判定結果） | 法人運用と業務適合性 | 適合する条件 | 統制の項目ではなく、その行を採用する条件（判定側）である |

また、4 つの禁止分類のうち「国外送信」「第三者委託」「端末外送信」の 3 つはデータ経路側に、「ローカル変更とコマンド実行」は実行権限側に落ちます。監査記録は禁止分類の第 5 項ではなく、確認条件の側に置かれています。そのため、ガイドの比較表は方式を横に見る下書きとしては有用ですが、社内の不合格条件の列名に転用するには、このずれを先に埋める必要があります。

さらに、ガイド #E1 の第 2 表が OpenSecurity Code という 1 つの製品を `osec` と「OpenAI 互換 API 直結」の 2 行に割っている点は重要です。互換 API へ直結する場合、変換ラッパーを経由しない限り入力テキストが変換されないまま TLS で送信されると #E1 自身が記載しています。同じ製品名でも起動経路が変わればデータ経路が変わるという、製品名単位の審査の限界を示す実例です。

## 主要ツールの経路別比較（公式文書ベース）

同じ製品ブランドであっても、IDE チャット、CLI、クラウドエージェント、個人契約、組織契約でデータ経路・実行権限・監査の残り方は大きく異なります。各社の公開文書（2026 年 12 月 17 日取得時点）に基づき、経路ごとの仕様を整理します。保持日数と学習利用の扱いは契約とプランによって変わります。

なお、GitHub Copilot の学習ポリシーについては、2026 年 3 月 25 日の [GitHub Blog](https://github.blog/news-insights/company-news/updates-to-github-copilot-interaction-data-usage-policy/) が、2026 年 4 月 24 日から Free / Pro / Pro+ の操作データをモデル学習に利用すると告知しています。Business と Enterprise は対象外であり、プライベートリポジトリに保存されているデータそのものは学習に使わない一方、利用中の操作に含まれる断片は別扱いとする切り分けが示されています。

| 経路 | データ経路（何が出て、どこへ） | 実行権限 | 監査の残り方 |
|---|---|---|---|
| Copilot IDE チャット（Visual Studio の節） | 既定で開いているファイルまたは選択したコードを参照する | チャット手順文書では、MCP（Model Context Protocol：外部ツール連携の標準規格）でツールを追加できると記載 | 企業の標準監査ログはローカルから送ったプロンプトを含まない（保持 180 日）。ローカルプロンプトを取得する例として custom hooks（操作時に外部処理を呼び出すフック機能）を挙げる |
| Copilot CLI / アプリ | 完全記録は `~/.copilot/session-state/` に保存。SQLite の `~/.copilot/session-store.db` は履歴検索用のサブセット。既定で GitHub アカウントへ同期する（Business / Enterprise はクラウド保存ポリシーが無いと同期されない） | `--allow-tool` / `--deny-tool` で制御。コンテンツ除外機能（指定パスの参照を抑止する設定）は間接アクセスを検出できない場合があると制限文に記載 | 同期を有効にしても管理者はセッションの中身を見られないと文書に記載。別系統のストリーミング利用記録（EMU：Enterprise Managed Users 等の公開プレビュー）は本文を含み 1 MB で切り捨てられる |
| Copilot cloud agent | CLI ではなくクラウド上でリポジトリに対して動作する | 既存 PR から起動すると該当ブランチへの書き込み権限を持つ。ファイアウォールが掛かる対象は Bash ツール起動プロセスとクラウドサンドボックス上の組み込み Playwright MCP およびそのブラウザ。宛先は既定の推奨許可リストと組織・リポジトリのルールで決まり、無効化も可能。Playwright への適用はクラウドサンドボックスの記述であり、Actions 実行環境一般には書かれていない | Actions 上のセッションはリポジトリ閲覧者へ既定で共有される。`actor:Copilot` の操作監査は 180 日保持で、列は `action`、`actor_is_agent`、`agent_session_id`、`user` |
| Gemini Code Assist（IDE） | Customer Data にプロンプト、応答、履歴、開いているファイルの断片、隣接ファイルの断片、カーソル位置を含む。処理地域は最寄りが典型だが保証は無い。LLM インスタンスは API を有効にした顧客間で共有 | IDE 上の操作が主対象。ログページのサンプルにはツール呼び出し `read_file` と `replace` が含まれる | プロンプトと応答の Cloud Logging（Google Cloud のログ基盤）記録は管理者が有効化したときのみ（既定の収集単位はプロジェクト）。制限節では IDE 内の操作に限ると記載。モデル学習に使わない旨はログページではなく FAQ に記載され、同 FAQ では Trusted Tester（先行テスト参加者向けプログラム）で製品改善のため一部データを共有しうるとも記載 |
| Gemini Code Assist on GitHub | 同じ製品名でも Cloud Logging には載らないとログ設定文書に記載 | IDE 版と権限モードの詳細を同一とは置けない | プロンプト保存の設定が IDE 側と別系統 |
| Gemini CLI | 認証方式（Google アカウント、無償 API キー、Vertex AI（Google Cloud の AI 基盤））で適用規約が変わる（ToS 最終更新 2026-04-10）。無償枠は 2026 年 6 月 18 日に Antigravity CLI へ置き換わったと Plan Mode ページ冒頭に記載 | Plan Mode（計画専用モード）で計画ディレクトリの Markdown に限られるのは `write_file` と `replace`。読み取り・検索・Web 取得・読取専用 MCP・スキル（エージェントに手順や指示を与える拡張定義）の読み込みは利用可能。利用者はモード切替でき、承認で実装へ移行。非対話で計画から抜けると YOLO（自動承認モード）になる。サンドボックスは通常設定で既定無効だが、`--yolo` または `--approval-mode=yolo` では既定有効（Configuration 最終更新 2026-12-08） | 利用統計は既定でオン。環境変数はシステム設定ファイルより優先される。セッションと計画ファイルの保持は既定 30 日 |
| Claude Code（利用者のマシン） | 消費者プランの学習設定は Claude Code にも適用。商用プランはオプトインが無い限り学習に使わない。通信は TLS 1.2 以降 | 権限モードは計画用の `plan`、通常確認の `default`、編集を自動承認する `acceptEdits`、確認を省く `dontAsk` / `bypassPermissions`、自動判定の `auto` まで複数段階に分かれる。サンドボックスは権限モードとは別機能。作業ディレクトリ外への書き込みを抑止する設定（`blockWritesOutsideWorkingDirectories`）はシェル・MCP・hooks（特定の操作を契機に外部処理を実行するフック機能）を制限しない | ローカルの平文トランスクリプトは `~/.claude/projects/` に保存（cleanup 既定 30 日。Desktop や Cowork など別クライアントのセッションは既定で対象外）。`/feedback` 等の一部は 5 年保持。任意のトランスクリプト共有はアップロード時点のソースを含み最大 6 ヶ月保持 |
| Claude Code（組織の ZDR） | ZDR は標準 Enterprise に含まれず組織ごとに有効化。対象は Anthropic 直接の Claude Code 推論のみ。claude.ai チャット、Chrome 拡張、MCP、Cowork や Artifacts などの周辺機能、分析メタデータ、席の管理データは対象外。Bedrock 等も対象外。ログイン方法を組織が固定しない限り個人ログインや他組織 API キーが ZDR を迂回しうる | ZDR 有効時はクラウドセッションと Remote Control（遠隔操作機能）が無効になる | ポリシー違反と判定された記録は ZDR 下でも最大 2 年残りうる。Covered Models（追加保護のため保持が必要なモデル群）は ZDR 下では使えない場合がある |
| Claude Code（クラウドセッション） | 新しいクローン上で動作し、端末の設定ファイルは届かない | 届く管理設定は server-managed settings（サーバー側で集中管理する設定）のみ。端末の `managed-settings.json` や MDM（Mobile Device Management）は届かない。複数リポジトリの Anthropic ホスト環境では、各リポジトリの共有設定から読むのはプラグイン関連キーのみで、permission rules と hooks は読まない | トランスクリプトはサーバー側に残る（ZDR 文書がクラウドセッションを無効化する理由として言及） |
| Claude の Enterprise 監査ログ | チャット本体の出力経路とは別系統 | Owners が 30 / 90 / 180 日、または過去 180 日以内の任意期間を出力可能 | ページ冒頭ではチャットとプロジェクトの題名・本文を出さず識別子のみと記載。一方、同ページの `conversation_renamed` イベントは event info に `new_name` を持つ。本文が必要な場合は Primary Owner のデータエクスポートが別手続き |
| OpenSecurity Code（`osec`） | 対応 4 言語は端末で仮名化後に TLS 1.3 で国内拠点へ送信。外部 API への業務データ転送はしない（ガイド記載） | CLI と接続ツールの許可範囲は導入時に確認と #E1 に記載。設定ファイルは `~/.opensecurity-code/config.json`（権限 `0600`） | 本文はディスクに残さない（ガイド記載）。残るのは HMAC 付きの処理メタデータで、検証者は同システムが発行した記録を見る顧客 |
| OpenSecurity Code（互換 API 直結） | ラッパーが無いと変換前テキストがそのまま TLS 送信される。推論先は同じ国内基盤（第 2 表記載） | ツール側のワークスペース参照、ignore 設定、人間の承認はツールごとに確認と記載 | ゲートウェイ側の記録は `osec` と同じ。ツール独自の外部テレメトリを切る確認が別途必要 |

※ Gemini Code Assist（IDE）の公式ログサンプルには `client_name: cloudcode_cli` という値が記載されていますが、ログ設定の制限節にある「IDE 内」と同一対象かどうかは公開文書上では確定していません。また、VS Code のテレメトリを切ると Gemini のログが止まるといった記述も、取得したログ設定ページの制限節には存在しませんでした。

## 審査票の設計で踏みやすい落とし穴

3 列（経路・権限・監査）へ切り替えても、項目名だけを埋めて合格判定にすると実効性のない審査票になります。各社の公式文書から見えてくる落とし穴は次の 6 点です。

### 1. 監査の合格基準が両極端に振れる

監査列の合格条件を「プロンプト本文を後から特定できること」にすると、Visual Studio の Copilot Chat と、ローカルプロンプトを含まない企業標準監査ログの組み合わせが不合格になり、現在許可しているチャットまで落ちてしまいます。反対に、合格条件を「監査ログがあること」だけにすると、中身を一切調査できない構成が通ります。監査列は本文の有無を必須条件にするのではなく、「何が残らず、誰が読め、その欠落によってどの調査が止まるか」を明記する設計が現実的です。

### 2. 本文保存が「第二の保管場所」を増やす

Gemini Code Assist でプロンプトと応答の Cloud Logging を有効にすると、事後監査の材料は増えますが、同時にプロンプトの複製が Google Cloud プロジェクトのログバケットに蓄積されます。閲覧ロールと保存期間を同じ行に書かずに監査を有効化すると、機密コードの保管面を増やすだけになります。本文を残す選択をするなら、そのログ保管先を経路の一部として同じ行に載せる必要があります。

### 3. モード名や設定ファイルだけでは権限・挙動を固定できない

Gemini CLI を Plan Mode で開始する運用にしていても、計画フェーズ中の読み取り・Web 取得・読取専用 MCP・スキル読み込みは利用でき、利用者によるモード切替や承認後の実装、非対話時の YOLO 移行が残ります（なお、設定文書上は YOLO 時にサンドボックスが既定で有効になります）。さらに Gemini CLI では環境変数がシステム設定ファイルより優先されるため、配布した設定ファイルだけを根拠に実行時のテレメトリ挙動を確定できません。

### 4. 端末向けの管理設定はクラウド実行環境に届かない

Claude Code で端末に配布した `managed-settings.json` や MDM の設定は、クラウドセッションには届きません。クラウド側に届くのは server-managed settings です。端末で検証した権限を「Claude Code 全体の権限」として承認すると、設定が届かない別環境までまとめて許可することになります。

### 5. コンテンツ除外と監査ログの例外を見落とす

Copilot のコンテンツ除外設定は除外パスを指定できても、コマンドやスクリプト経由の間接アクセスを検出できない場合があり、OS のアクセス制御の代わりにはならないと公式制限文に明記されています。また、Claude Enterprise 監査ログのページ冒頭は「題名と本文を出さず識別子のみ」と記載していますが、同じページの `conversation_renamed` イベントは `new_name` を保持します。冒頭の要約文だけを根拠に、すべてのイベントで題名が出ないと断定しない確認が必要です。

### 6. 製品名ベースの規程は名称変更で空になる

Gemini CLI の無償枠が 2026 年 6 月 18 日に Antigravity CLI へ置き換わったように、製品名やプラン名は変わります。製品名で許可・禁止を固定した規程は、改称や経路追加のたびに穴が空きます。また、OpenSecurity の「0 バイト」「本文非保存」「HMAC」のように、ガイドの自己申告フィールドが埋まっていることと、独立した第三者による確認済みであることを同義に扱わない区別も欠かせません。

## 製品名ではなく「経路」を1行にした審査票の作り方

解禁と禁止を判定する審査票の 1 行は、製品名でも「チャット / CLI」という大分類でもなく、**クライアント・契約（プラン）・起動方法が揃った経路**にします。具体的には次のような粒度で行を分けます。

- Gemini Code Assist（IDE チャット）
- Gemini Code Assist on GitHub
- Copilot CLI（アカウント同期オン／オフを別行）
- Copilot cloud agent
- Claude Code（ローカル実行＋組織 ZDR）
- Claude Code（個人ログイン）
- Claude Code（クラウドセッション）
- OpenSecurity Code（`osec`）
- OpenSecurity Code（OpenAI 互換 API 直結）

各行について、経路・権限・監査の 3 列を「列挙でき、確認できる状態」まで記入します。1 つでも書けない経路は禁止を維持します。さらに、欄が空であることに加え、**列挙した内容を組織が技術的に固定できないこと、迂回経路が文書化されていること、検証者が記録の発行者だけであること**も、不合格の理由として同じ行に残します。

### 審査票の不合格条件（3 列のチェック基準）

1. **データ経路**: 処理者、所在、再委託、フォールバック、端末から出る範囲、変換後に残る範囲を、その経路について書けない。
2. **実行権限**: 読取範囲、書き込み、シェル、ネットワーク、承認モード、組織がそのモードを固定できるか、承認後に広がる権限を書けない。
3. **監査記録**: 残る記録、残らない記録、読める人、検証の限界を書けない。本文が無いことを隠して「監査あり」とだけ書く。本文を残す場合に、そのログの閲覧権限と保存期間が同じ行に無い。

なお、社内の MCP 所有者台帳やスキルの検疫リストは、すでに導入・登録されたものを運用管理する側の仕組みです。ここで扱う 3 列の審査票は、登録前にチャットも CLI も同じ基準の表へ載せるための入口審査であり、台帳の行を増やす作業とは順序が異なります。

### 直近で着手する 3 つの確認

審査票を立ち上げる最初のステップは、次の 3 つで足ります。

1. いま許可している「チャット」が、IDE の隣接ファイル送信やクラウドエージェントの起動を含んでいないかを、製品名ではなく経路の名前で書き出す。
2. 禁止している CLI について、`plan` や読取専用で権限が狭い経路と、クラウド側で権限が広い経路を別行に分ける。
3. 監査列について、「本文の有無」「誰が読めるか」「検証が自己記録か独立検証か」の 3 項目が空欄のまま合格になっていないか点検する。

## まとめ

「チャットは許可、CLI 型エージェントは禁止」という非対称を解消するには、製品名での一律判断をやめ、クライアント・契約・起動方法が揃った「経路」を審査票の 1 行に置くことが出発点になります。各行でデータ経路・実行権限・監査記録の 3 列を埋め、欄の欠落だけでなく、組織による固定可否・文書化された迂回経路・検証者の独立性まで含めて不合格条件を明示することで、既存チャットの見落としと CLI 型の過剰禁止を同じ土台で見直せます。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [AIコーディングエージェントが規程で止まる理由（OpenSecurity / Zenn, 2026-12-16）](https://zenn.dev/opensecurity/articles/osec-ai-coding-agent-governance)
- [OpenSecurity Guide #E1（2026-12-16）](https://opensecurity.jp/guides/ai-coding-agent-enterprise-governance.html)
- [OpenSecurity Guide #E2（2026-12-16）](https://opensecurity.jp/guides/zdr-source-code-encryption-gateway.html)
- [Anthropic: Claude Code data usage](https://code.claude.com/docs/en/data-usage)
- [Anthropic: Zero data retention](https://code.claude.com/docs/en/zero-data-retention)
- [Anthropic: Permission modes](https://code.claude.com/docs/en/permission-modes)
- [Anthropic: Settings files and precedence](https://code.claude.com/docs/en/settings)
- [Anthropic: Access audit logs](https://support.claude.com/en/articles/9970975-access-audit-logs)
- [GitHub: Asking GitHub Copilot questions in your IDE](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/chat-with-copilot/chat-in-ide)
- [GitHub: Reviewing audit logs for GitHub Copilot](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-for-enterprise/review-audit-logs)
- [GitHub: Session data](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/session-data)
- [GitHub: Audit log events for agents](https://docs.github.com/en/copilot/reference/agentic-audit-log-events)
- [GitHub: Excluding content from GitHub Copilot](https://docs.github.com/en/copilot/how-tos/configure-content-exclusion/exclude-content-from-copilot)
- [GitHub: Risks and mitigations for the cloud agent](https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/risks-and-mitigations)
- [GitHub: Customizing or disabling the firewall for Copilot coding agent](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-firewall)
- [GitHub Blog: Updates to GitHub Copilot interaction data usage policy（2026-03-25）](https://github.blog/news-insights/company-news/updates-to-github-copilot-interaction-data-usage-policy/)
- [Google Cloud: Gemini Code Assist security, privacy, and compliance](https://docs.cloud.google.com/gemini/docs/codeassist/security-privacy-compliance)
- [Google Cloud: Configure logging](https://docs.cloud.google.com/gemini/docs/configure-logging)
- [Google Cloud: View Gemini Code Assist logs](https://docs.cloud.google.com/gemini/docs/log-gemini)
- [Google Cloud: Gemini Code Assist FAQ](https://docs.cloud.google.com/gemini/docs/codeassist/faqs)
- [Gemini CLI: Plan Mode（Last updated 2026-10-20）](https://geminicli.com/docs/cli/plan-mode/)
- [Gemini CLI: Configuration（Last updated 2026-12-08）](https://geminicli.com/docs/reference/configuration/)
- [Gemini CLI: Terms and privacy（Last updated 2026-04-10）](https://geminicli.com/docs/resources/tos-privacy/)
- [DeepSeek: API updates](https://api-docs.deepseek.com/updates/)
- [DeepSeek: DeepSeek-V4.1-Flash（2026-09-10）](https://www.deepseek.com/en/news/deepseek-v4-1-flash)
