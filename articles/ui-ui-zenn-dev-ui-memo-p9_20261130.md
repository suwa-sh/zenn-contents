---
title: "AG-UI・A2UI・MCP Appsで整理する生成UIの3層と設計判断"
emoji: "🧩"
type: "tech"
topics: ["AI", "MCP", "GenerativeUI", "Agent", "Frontend"]
published: false
---

AIエージェントがテキストの応答だけでなく、フォームやボタンなどの画面（生成UI）を利用者へ提示するための公開仕様として、2026年11月30日時点で **AG-UI**・**A2UI**・**MCP Apps** の3つが並んでいます。本記事では、2026年11月30日時点の一次仕様と公開リポジトリに基づき、3つの仕様の構造・バージョンの実態・実装上の注意点を整理したうえで、ツール実行主体・認可の置き場所・デザインシステムとの境界から実務での使い分けを解説します。

![記事の全体像](/images/ui-ui-zenn-dev-ui-memo-p9_20261130/overview.png)
*この記事の全体像。以下、順に解説します。*

## 生成UIの3層（AG-UI・A2UI・MCP Apps）とは

ここで扱う「生成UI（Generative UI）」は、AIエージェントとの対話の中で、固定テキストだけでなく操作可能な画面要素を動的に提示・更新する仕組みを指します。3つの公開仕様は、画面の中身と通信経路を誰が持つかで役割が分かれています。

- **AG-UI**: AIエージェントの実行と利用者向けアプリのあいだを、イベントの列でつなぐ公開プロトコルです。アプリが入力（`RunAgentInput`）を送ってからエージェントがイベント列を返し終えるまでの1回の実行単位を **run** と呼びます。
- **A2UI**: 画面の部品（コンポーネント）とデータを宣言的な JSON 形式で記述する公開仕様です。通信経路（トランスポート）は特定せず、描画を担うソフトウェア（レンダラ）へ JSON を渡す前提で設計されています。
- **MCP Apps**: AIモデルと外部ツールをつなぐプロトコルである MCP（Model Context Protocol）の拡張仕様（拡張識別子 `io.modelcontextprotocol/ui`）です。MCP サーバ上のツールが `ui://` スキームの HTML 画面を同梱し、チャットクライアントなどのホストがその画面を開きます。

Zenn の記事「[生成UIの3つの型](https://zenn.dev/ui_memo/articles/5cd27a6d83249f)」（ui_memo、二次情報）では、同じ「経費を申請したい」というシナリオをこれら3つの仕様で再生し、役割の違いを比較しています。

### 各仕様の基本構造と特徴

3つの仕様が単体で持つデータと制御の流れは次のとおりです。

```mermaid
flowchart TB
  subgraph agui ["AG-UI"]
    appNode["アプリ"]
    agentNode["エージェント"]
    appNode -->|"RunAgentInput"| agentNode
    agentNode -->|"イベント列"| appNode
  end
  subgraph a2ui ["A2UI"]
    jsonNode["部品とデータの JSON"]
    rendererNode["レンダラ"]
    jsonNode --> rendererNode
  end
  subgraph mcpapps ["MCP Apps"]
    serverNode["MCP サーバ"]
    htmlNode["HTML の View"]
    serverNode --> htmlNode
  end
```

それぞれの一次仕様における主な特徴は以下のとおりです。

- **AG-UI（現行仕様 1.0）**
  - 現行仕様は 1.0 であり、1.1 は draft（作業版）です。1.1 の draft ページは SDK 未実装かつ現行は 1.0 であると明記しており、changelog の major changes は `None yet` で、追加項目は任意フィールド2件（ツール実行結果を返す `TOOL_CALL_RESULT` イベントの `error` など）にとどまります。
  - ツールの実行主体によって **frontend tool** と **backend tool** が分かれます。frontend tool はアプリが run 入力の `tools` として宣言し、エージェントが呼び出しを提案する仕組みで、エージェント側（プロデューサ）は `TOOL_CALL_RESULT` を返さず、run は成功（success）または終了結果（outcome）なしのまま終えます。一方の backend tool はエージェント側で実行し、同一 run 内の `TOOL_CALL_RESULT` で結果を返します。
- **A2UI（現行仕様 v1.0）**
  - v1.0 仕様ページでは Status が Current（Created Nov 20, 2025 / Last Updated Jun 8, 2026）とされています。
  - 画面の描画領域となる単位を **Surface（サーフェス）** と呼び、UI 更新メッセージは `createSurface`・`updateComponents`・`updateDataModel`・`deleteSurface` の4種類です。メッセージ全体を包む最上位の JSON 構造（封筒 / エンベロープ）は、これら4種に関数呼び出しと応答用の2種（`callRendererFunction` と `agentFunctionResponse`）を加えた6種のうちいずれか1つと、共通の `version` フィールドを持ちます。
  - 通信経路を選ばない設計であり、標準バインディングの筆頭に AG-UI を挙げています。MCP についても、ツール呼び出し・ツール出力・リソース購読で A2UI を運ぶバインディングとして位置づけています。
  - v1.0 では `createSurface` に `theme` を付けると invalid（不正）になります。レンダラが描画できる部品の集合を **カタログ（catalog）** と呼び、Web 向けの標準部品セット（basic catalog）では `--a2ui-color-primary` のような CSS 変数で見た目を渡します。
- **MCP Apps（安定版 2026-01-26）**
  - 安定仕様は 2026-01-26 版で、UI リソースの URI スキームは `ui://`、HTML の MIME タイプは `text/html;profile=mcp-app` です。ホストはツールに紐づく `ui://` リソースを `resources/read` で取得し、HTML 画面（**View**）として表示します。
  - Web のホストは、View を安全に隔離するため、ホスト本体とは別オリジンに配置した中継ページ（**sandbox proxy**）を iframe に載せます。この sandbox proxy の iframe には `allow-scripts` と `allow-same-origin` の両方が必須です。
  - ツールを誰から呼び出せるかを制御する `visibility` の既定値は `["model", "app"]` です。`"app"` を含まないツールに対して View から `tools/call` が送られた場合、ホストが拒否します。

### 仕様バージョンと npm パッケージの対応

2026年11月30日時点で確認できる仕様のバージョンと、npm レジストリ上の `latest` タグは別の番号体系で動いています。

| 名前 | 仕様の現行版 | npm の `latest` | 公開日時（npm レジストリの time） |
|---|---|---|---|
| AG-UI | 1.0（1.1 は draft） | `@ag-ui/core` 1.0.5 | 1.0.5 は 2026-11-17（1.0.0 は 2026-09-17） |
| A2UI | v1.0（Current） | `@a2ui/react` 0.16.1 | 2026-11-23 |
| MCP Apps | 安定版 2026-01-26 | `@modelcontextprotocol/ext-apps` 2.0.4 | SDK 1.0.0 は 2026-01-26（2.1.0 は 2026-10-27 公開済みだが `latest` ではない） |

A2UI の [Renderer SDK 一覧](https://a2ui.org/reference/renderers/)（2026年11月30日確認）では、React の対応仕様版として v0.8・v0.9.1・v1.0 が挙げられています。

## 注意点

3つの仕様を組み合わせて採用・設計する前には、二次情報の整理と一次仕様のあいだにある境界や、仕様・実装間のずれを把握しておく必要があります。

### 3層を一体で規定する共同仕様は存在しない

「[生成UIの3つの型](https://zenn.dev/ui_memo/articles/5cd27a6d83249f)」では、静的を AG-UI（形も見た目もアプリ、エージェントはツール名と引数）、宣言を A2UI（形はエージェント、見た目はアプリの部品、JSON）、自由を MCP Apps（形も見た目もサーバ、`ui://` の HTML）と整理し、層が異なるため組み合わせられると説明しています。

ただし、3者の一次資料に「この3層で合成せよ」と規定する共同仕様は見当たりません。一次仕様から確認できる組み合わせの根拠は、以下の範囲にとどまります。

- 組み合わせを禁止する条文がないこと
- A2UI が AG-UI を標準の運び方の筆頭に記載していること
- AG-UI の導入ページが MCP Apps を Supported に挙げていること
- A2UI に MCP App へ埋め込む公式ガイドが存在すること

また、AG-UI 自身は生成UIの記述仕様そのものではなく、イベントでエージェントとアプリをつなぎ生成UI仕様を載せるランタイムであると [導入ページ](https://docs.ag-ui.com/introduction) および [生成UI仕様ページ](https://docs.ag-ui.com/concepts/generative-ui-specs) で説明しています。「AG-UI は静的な型だけ」という見方は特定のデモでの使い方であり、AG-UI 公式のビルディングブロックには、アプリ配下の型付き部品（static）だけでなく、エージェントが木構造を提案しアプリが検証する宣言的UI（declarative）の両方が含まれています。

### 仕様・ドキュメント間の呼称のずれと周辺仕様の区別

AG-UI のドキュメント内でも名称とリンク先にずれがあります。

- **MCP Apps と MCP-UI**: AG-UI の生成UI仕様ページが名指しする3仕様は A2UI、Open-JSON-UI（JSON 形式の生成UI仕様名）、MCP-UI（MCP 関連のUI仕様名）の3つであり、導入ページの Supported 表にある MCP Apps と3つ目の名前が揃っていません。また導入ページの MCP Apps リンク先は拡張提案時の記事（`posts/2025-11-21-mcp-apps/`）であり、正式提供を発表した2026年1月26日の[MCP 公式ブログ](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/)とは日付が異なります。なお、同ブログは MCP Apps 正式提供後も MCP-UI を使い続けるよう記しており、安定版 MCP Apps でツール結果に埋め込みリソースを返す方式を MVP から外し HTML を `text/html;profile=mcp-app` に絞ったものの、MCP-UI の廃止宣言ではありません。
- **Open-JSON-UI の一次仕様**: `openai.com`、`platform.openai.com`、`developers.openai.com` 上に Open-JSON-UI の仕様本文は確認できておらず、確認できるのは外部（CopilotKit）の解説や AG-UI ページの帰属文といった二次情報に限られます。OpenAI の Structured Outputs や JSON mode とは別物であり、Thesys の OpenUI とも異なります。

### A2UI を MCP Apps に埋め込むときの挙動差とサンプル版の古さ

単体の A2UI では、ボタン押下などのユーザー操作を表す `action.event` は新しい会話ターンを開始する仕組みであり、プロトコル自身はツールを呼びません。しかし、[A2UI を MCP App に埋め込む公式ガイド](https://a2ui.org/guides/a2ui-in-mcp-apps/)のカウンタ例では、A2UI のメッセージ処理コールバック（`MessageProcessor`）で操作名と文脈（`action.name` と `action.context`）を `tools/call` に渡し、カウンタ加算ツール（`increase_counter`）の実装が新しいエージェントターンを始めずに `updateDataModel` を返しています。

つまり、MCP App に同梱しただけで自動的にすべての `action.event` が `tools/call` に変わるわけではありません。どのイベントをツールへ送り、どの応答で画面を更新するかは埋め込みアプリ側の実装が選択します（安定版 MCP Apps には View がホストの会話へ文を送る `ui/message` も用意されています）。

さらに同ガイドは、リポジトリのコミュニティサンプルが A2UI v0.8（`surfaceUpdate` など）と `@a2ui/angular` 0.10.x のままであると明記しています。v1.0 のメッセージ名では、そのサンプルをそのまま動かしても再現しません。

### sandbox 属性の層の違いとメタデータキーの互換性問題

Web 環境での隔離設計とメタデータ形式には、実装時の落とし穴があります。

- **sandbox 属性の2つの層**: MCP Apps 安定版が外側の sandbox proxy iframe に必須とする `allow-scripts` と `allow-same-origin` は、内側の View の iframe に付ける属性とは別の層です。安定版は内側の View の sandbox 属性を別に指定でき、A2UI の埋め込みガイドでも外側に proxy を置いたうえで内側の `srcdoc` には `allow-scripts` のみを付けています。なお、「[生成UIの3つの型](https://zenn.dev/ui_memo/articles/5cd27a6d83249f)」で MCP Apps を扱う「自由」タブは AI を呼ばず仕様の形のメッセージを再生する簡略デモであり、内側の iframe に `sandbox="allow-scripts"` のみを付けています（本稿ではデモの実操作は行っていません）。
- **フラットキーとネストキーのずれ**: MCP ツールの UI リソース指定について、安定版仕様はフラットキー `_meta["ui/resourceUri"]` を非推奨とし「GA 前に削除」と記載したまま Status を Stable としています（draft にも同じ記述が残ります）。このずれに起因する描画失敗が複数の実装で発生しました。
  - [`ag-ui-protocol/ag-ui#1648`](https://github.com/ag-ui-protocol/ag-ui/issues/1648)（2026-09-30 COMPLETED でクローズ）: AG-UI 側のミドルウェア（`mcp-apps-middleware`）が標準のネスト形式 `_meta.ui.resourceUri` を認識しない問題
  - [`aaif-goose/goose#6364`](https://github.com/aaif-goose/goose/issues/6364)（2026-01-07 COMPLETED でクローズ）: メタデータ形式の不一致で MCP Apps の UI が描画されない問題
  - [`anthropics/claude-ai-mcp#71`](https://github.com/anthropics/claude-ai-mcp/issues/71)（2026-05-12 COMPLETED でクローズ）: Claude.ai が非推奨のフラットキーがないと MCP App として扱わない問題（クローズコメントでネスト・フラット両対応へ修正したと記載されていますが、2026-02-27 開設の issue に対し「late January 2025」と年が噛み合わない記述があり、正確な修正月は要再検証です）

### 既知の脆弱性（CVE-2026-118273）と未確認事項

宣言的 JSON を採用しても、レンダラ実装の不具合によるリスクはゼロになりません。

- **CVE-2026-118273**: [NVD のレコード](https://nvd.nist.gov/vuln/detail/CVE-2026-118273)（公開日 2026-10-28、vulnStatus Deferred、CNA は VulDB）によれば、a2ui の `DataModel.set` が巨大な配列インデックスによって資源を消費する不具合が報告されています。説明上の対象版は `up to 0.10.6` で、CNA は 0.10.0〜0.10.6 を1版ずつ affected と記載しています（それ以前の版の状態や NIST 独自の解析スコア・configurations は応答に含まれていません）。CVSS は Secondary のみで 4.0 が baseScore 2.1、3.1 が baseScore 4.3 であり、影響は可用性であって承認のバイパスではありません。パッチ（`82789191ce551f4d7a095d273773fb24bd764c9d`）は [`a2ui-project/a2ui#2386`](https://github.com/a2ui-project/a2ui/issues/2386)（2026-09-14 COMPLETED でクローズ）に対応します。埋め込みガイドが参照する `@a2ui/angular` 0.10.x がこの影響を受けるビルドかは未確認です。
- **リポジトリ活動と仕様更新の時計の違い**: 2026年11月30日時点の GitHub リポジトリ状況は、`ag-ui-protocol/ag-ui` が約 22k スター（default ブランチ先端 2026-11-27）、`a2ui-project/a2ui`（`google/A2UI` からのリダイレクト先）が約 19k スター（先端 2026-11-30）、`modelcontextprotocol/ext-apps` が約 3.2k スター（先端 2026-11-25、`87bcdc8`）で、いずれもアーカイブされていません。仕様ページの Last Updated 日付とリポジトリ先端の更新日は別の時計として読む必要があります。
- **未確認事項と保留すべき判断**: `@modelcontextprotocol/ext-apps` 2.1.0（2026-10-27 公開）が `latest` になっていない理由、および `@a2ui/react` 0.16.1 の changelog が仕様 1.0 実装を直接明記しているかは2026年11月30日時点で未確認です。これらが解消されるまで、2.1.0 の本番採用や 0.10 系 Angular サンプルのそのままの配布は保留するのが安全です。

## フォーム送信後に誰がツールを呼ぶのか

画面上のボタンを押したあと、どの主体がツールを実行し、どこへ結果が戻るかは仕様ごとに異なります。A2UI v1.0 には、ボタン押下を新しい会話ターンとしてエージェントへ渡す `action.event` と、会話ターンを始めずにレンダラ上のローカル実装またはエージェント側関数を呼び出す `action.functionCall` の2種類があります。単体の仕様そのままに整理すると、送信後の経路は次の6つに分かれます。

| 経路 | 誰がツールを呼ぶか | 結果はどこへ戻るか |
|---|---|---|
| AG-UI の frontend tool | アプリ。run 終了後に自身の同意規則で実行するか辞退する | スレッドを続けるときだけ、次の run の tool message。放棄しても違反ではない。描画や遷移で終わる場合は次の run を始めないことがある |
| AG-UI の backend tool | エージェント側 | 同一 run 内の `TOOL_CALL_RESULT` |
| A2UI の `action.event` | プロトコルはツールを呼ばない | 新しい会話ターン。次に何をするかはエージェントが決める |
| A2UI v1.0 の `action.functionCall` | ローカル実装があり `allowedCallers`（許可呼び出し元）と `requiresUserActivation`（ユーザー操作必須条件）を満たせばレンダラが実行。無ければ、レンダラが受理し呼び出し元と引数の条件を満たすときだけエージェント側へ転送（`callAgentFunction`） | 会話ターンは始めない。`agentOnly`（エージェント専用関数）はローカル実行も転送も禁止。引数スキーマ不一致はエラー（`EXPRESSION_ERROR`）となり送られない |
| MCP Apps の最初の UI 付き呼び出し | ホストからサーバ | ホストが `_meta.ui.resourceUri` を `resources/read` で取得。ツールの実行結果はホスト経由で View に届く |
| MCP Apps の対話中 | View がホストへ `tools/call` を送り、ホストがサーバへ転送する | `visibility` に `"app"` を含まないツールへの呼び出しはホストが拒否する |

なお、A2UI v1.0 の `action.functionCall` でレンダラ側が読み込んだカタログ（解決済みカタログ）に未宣言の関数名が渡された場合、未宣言名を受理するレンダラでは綴り間違いを含めエージェント側へ転送され、入口で未宣言名を拒むレンダラでは転送されません。

実装時に見落としやすい境界条件が4つあります。

1. **AG-UI の `TOOL_CALL_END` 境界**: ツール呼び出しの完了を示す `TOOL_CALL_END` イベントを受け取る前に、届いた引数だけで処理を進めてはなりません。AG-UI の[概念ガイド（ツール）](https://docs.ag-ui.com/concepts/tools)には「ツール呼び出しが完了したらフロントエンドはツールを実行できる」と簡略化した表現がありますが、run の境界を定めた[仕様 1.0（ツール呼び出し）](https://docs.ag-ui.com/spec/1.0/events/tool-calls)を優先します（1.1 draft もこの往復を変更していません）。
2. **埋め込み構成での経路の書き換え**: 前述のとおり、A2UI を MCP App へ埋め込む公式ガイドのカウンタ例では、`action.event` を埋め込みアプリが `tools/call` へ変換し、`updateDataModel` を返すことで会話ターンを挟まず画面を更新しています。
3. **`connectDomains` による直接通信**: MCP Apps の View が `connectDomains`（外部接続先ドメインの宣言）で許可された先へ通信する場合、`tools/call` を通さず直接 `fetch` できます。副作用の経路はホスト経由のツール呼び出しだけに限りません。
4. **View が提供するツール（`McpUiAppCapabilities.tools`）**: MCP Apps 安定版の初期化ハンドシェイク（`ui/initialize`）には、View がホストから呼べるツールを公開する能力 `McpUiAppCapabilities.tools` が定義されています。draft ではその登録手順・エージェントへの公開・承認方針に加え、ブラウザ上のページがツールを公開する WebMCP との相互運用を具体化しており、WebMCP と Apps の `tools/list` の両方で同じ View のツールを発見できるホストは View ごとに一方だけを使うとしています（ただし draft は作業版であり、安定版の呼び手を上書きしません）。

## 承認と認可はどこに置くべきか

生成UIに「確定」「承認」などのボタンを置くとき、仕様がどこまでを義務づけているかを正確に切り分ける必要があります。結論から言えば、3つの仕様のいずれも「承認ボタンをアプリやホストの外枠UI（クロム）へ固定せよ」とは規定しておらず、公式例はむしろ生成面の中に確定ボタンを置いています。

### 各仕様が定める承認・同意の条文

- **A2UI**: [A2UI の概要・アクション仕様](https://a2ui.org/concepts/actions-and-functions/)にある航空券の例では、生成面の中に Button「Confirm booking」（`action.event.name` は `confirm_booking`）を配置しています。また `requiresUserActivation: true` は、レンダラ側だけで実行する関数（`rendererOnly`）をコンポーネントの Action のジェスチャがあるときだけ実行する条件であり、ホストのクロムボタンを指すものではありません。送信文のテンプレート（`userMessage`）もエージェントが事前に記述でき、クロムで再表示してから送る義務はありません。
- **AG-UI**: 特定の対話モデルは義務づけていません。副作用のある呼び出しの前に利用者の同意を得るのは **SHOULD**（推奨）、一方で同意していない呼び出しを利用者が承認したかのように表示することは **MUST NOT**（禁止）です。実際の実行可否はアプリが自身の同意規則に従って決定または拒否します。
- **MCP Apps**: [安定版仕様](https://github.com/modelcontextprotocol/ext-apps/blob/87bcdc8/specification/2026-01-26/apps.mdx)は、ホストが `ui/` 以外の View メッセージを遮断するか、追加の利用者承認にかけてよいと規定しています（**MAY**）。`ui/message` を会話へ載せることは **SHOULD**、その際に同意を求めることは **MAY** です。2026年1月26日の[MCP 公式ブログ](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/)にある「ホストは UI 起点のツール呼び出しに明示承認を要求できる」という記述は能力の列挙です。なお、[draft 仕様](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/draft/apps.mdx)の Host Protections が **SHOULD** で明示承認を求めているのは、読み取り専用ではない注釈（`readOnlyHint: false`）を指定したアプリ提供ツール（エージェントが View を呼ぶ経路）であり、その注釈がない場合の明示承認は推奨表の値であって SHOULD の条文そのものではありません。いずれも **MUST** ではなく、サーバ単位の一括承認も例として残っています。

### 実務での認可設計の切り方

以下は仕様上の MUST ではなく、上記の条文とリスクを踏まえた設計上の切り方です。

- **生成面の文言を承認の証拠にしない**: 不可逆な権限付与や決済などの操作では、生成面のボタン文言だけで承認済みと扱わず、AG-UI の MUST NOT（偽の同意表示の禁止）と SHOULD（副作用前の同意）に沿った設計にします。
- **面内ボタンは「意図の通知」にとどめる**: A2UI の面内「Confirm booking」は公式例であるため、面内ボタン自体を禁じる必要はありません。ただし「面内の押下」と「副作用の実行許可」を分離します。自社アプリでは実行してよいかをアプリ側が持ち（AG-UI）、他社ホスト内ではホストが利用者の同意と転送可否を判断し、MCP サーバが呼び出し元の権限を検証してから実行します。
- **`connectDomains` への `fetch` を別枠で審査する**: View からの直接 `fetch` はツール承認の外側にあります。ホスト側は宣言された接続先をさらに制限できるため、ツール認可とは別に審査対象として管理します。

なお、2026年11月30日時点で承認の偽装を示す CVE は確認できていません（前述の CVE-2026-118273 は可用性の問題です）。

## デザインシステムとの境界から選ぶ3層の使い分け

実務でどの仕様を採るかは、「自社のUI部品（デザインシステム）と実行環境をどこまでエージェントや外部サーバに渡すか」という境界で判断すると迷いません。

### 1. 自社アプリの既知フォームは AG-UI 1.0 の frontend tool に置く

経費申請フォームのように形が事前に決まっている画面は、AG-UI 1.0 の frontend tool として実装します。

- UI 部品は自社アプリのデザインシステムに残し、エージェントが渡すのはツール名と引数だけです。
- 実行と同意の制御はアプリ側が持ちます。
- 対話スレッドを続ける場合だけ、実行結果を次の run の tool message として返します。描画だけ・画面遷移だけで終わる終端操作では、次の run を始めなくて構いません。

### 2. 形が事前に決まらず自社部品で描きたい画面は A2UI v1.0 を使う

画面の構成をエージェントに決めさせつつ、見た目と部品は自社のカタログに限定したい場合は A2UI v1.0 を採用します。

- v1.0 の `createSurface` に `theme` を載せないでください（invalid になります）。
- Web の basic catalog を使う場合は、`--a2ui-color-primary` などの `--a2ui-*` CSS 変数でホスト側から見た目を上書きします。自社カタログやネイティブレンダラでは、そのカタログのテーマ手順に従います。
- 単体の A2UI では `action.event` は新しい会話ターンの開始でありツール呼び出しではないことを、呼び出し側の設計書に明記します。

### 3. 他社ホストの中で画面を開くときは MCP Apps 安定版を使う

自社アプリの外側、つまり他社のチャットクライアントやエージェントホストの中で専用画面を開く場合は、MCP Apps 安定版（2026-01-26）を選びます。

- HTML は MCP サーバが渡すため、自社アプリのデザインシステムはサーバ側がその変数や部品を使わない限り View の内側には届きません。
- Web ホストでは外側の sandbox proxy に `allow-scripts` と `allow-same-origin` を付与し、内側の View の sandbox 属性は別途設計します。
- ツールのメタデータには標準のネスト形式 `_meta.ui.resourceUri` を記述し、非推奨のフラットキーだけに依存しないようにします。HTML は `resources/read` で読み込みます。

### 4. A2UI を MCP Apps に埋め込むときの契約とパッケージ選定

他社ホスト内で A2UI レンダラを同梱する構成を採る場合は、次の2点を守ります。

- 公式ガイドの転送処理を採るなら、「どのイベントを `tools/call` へ送り、どの応答で画面を更新するか」を呼び出し側の契約として明文化します。
- コミュニティサンプルが v0.8 の封筒（`surfaceUpdate` など）のままであれば、v1.0 の再現ベースには使わず、0.10 系 Angular サンプルのそのままの配布も避けます。

パッケージ選定としては、2026年11月30日時点で `@ag-ui/core` 1.0.5（2026-11-17 公開）と `@modelcontextprotocol/ext-apps` 2.0.4 が `latest` であり、それぞれ仕様 1.0 と安定版 2026-01-26 に対応するパッケージとして扱えます。`@modelcontextprotocol/ext-apps` 2.1.0 へ上げる場合は `latest` でない理由を確認してから判断し、`@a2ui/react` 0.16.1 は仕様版 1.0 とは番号体系が異なる点に留意します。

### 判断を見直すべき条件

この使い分けは2026年11月30日時点の一次仕様を前提としています。次の仕様変更が入った場合は設計判断を見直してください。

- A2UI の公式埋め込み手順が、イベントをツールへ送らず単体 A2UI と同様に新しい会話ターンだけにすると再定義された場合（転送処理の契約記述は不要になります）
- MCP Apps 安定版が、View 発の `tools/call` に対する利用者承認を **MUST** に引き上げた場合（ホストの承認設計をその条文に合わせます）
- AG-UI で frontend tool の戻り値が、スレッド継続時の次 run 以外でも必須になる改訂が入った場合（終端操作の扱いを新仕様に合わせます。なお 1.1 draft の changelog には2026年11月30日時点でこの項目はありません）

## まとめ

AG-UI・A2UI・MCP Apps は公式の単一3層スタックではありませんが、通信経路（AG-UI）・宣言的UI記述（A2UI）・ツール同梱 HTML（MCP Apps）という役割の違いから実務上の使い分けが成り立ちます。

- **既知フォーム（自社アプリ）**: AG-UI 1.0 の frontend tool に置き、部品と実行制御をアプリ側に残す
- **未知レイアウト（自社部品に限定）**: A2UI v1.0 のカタログを使い、`createSurface` への `theme` 付与を避けて CSS 変数やカタログ手順でテーマを適用する
- **他社ホスト内の画面**: MCP Apps 安定版（2026-01-26）を使い、ネスト形式 `_meta.ui.resourceUri` と二重層の sandbox 設計を守る
- **認可の原則**: 生成面のボタン文言を承認済みと扱わず、自社アプリではアプリが実行可否を持ち、他社ホストではホストの同意判断と MCP サーバの権限検証を分離して実装する

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [AG-UI Introduction](https://docs.ag-ui.com/introduction)
- [AG-UI Generative UI Specifications](https://docs.ag-ui.com/concepts/generative-ui-specs)
- [AG-UI Specification 1.0: Tool Calls](https://docs.ag-ui.com/spec/1.0/events/tool-calls)
- [AG-UI Concepts: Tools](https://docs.ag-ui.com/concepts/tools)
- [AG-UI 1.1 Draft Changelog](https://docs.ag-ui.com/spec/draft/changelog)
- [A2UI v1.0 Specification](https://a2ui.org/specification/v1.0-a2ui/)
- [A2UI Concepts: Actions and Functions](https://a2ui.org/concepts/actions-and-functions/)
- [A2UI Guides: Theming](https://a2ui.org/guides/theming/)
- [A2UI Guides: A2UI in MCP Apps](https://a2ui.org/guides/a2ui-in-mcp-apps/)
- [A2UI Reference: Renderers](https://a2ui.org/reference/renderers/)
- [MCP Apps 安定版仕様（`87bcdc8` の `specification/2026-01-26/apps.mdx`）](https://github.com/modelcontextprotocol/ext-apps/blob/87bcdc8/specification/2026-01-26/apps.mdx)
- [MCP Apps Draft 仕様（`specification/draft/apps.mdx`）](https://github.com/modelcontextprotocol/ext-apps/blob/main/specification/draft/apps.mdx)
- [MCP 公式ブログ（2026-01-26）: MCP Apps](https://blog.modelcontextprotocol.io/posts/2026-01-26-mcp-apps/)
- [生成UIの3つの型（Zenn、ui_memo）](https://zenn.dev/ui_memo/articles/5cd27a6d83249f)
- [NVD: CVE-2026-118273](https://nvd.nist.gov/vuln/detail/CVE-2026-118273)
- [GitHub Issue: ag-ui-protocol/ag-ui#1648](https://github.com/ag-ui-protocol/ag-ui/issues/1648)
- [GitHub Issue: aaif-goose/goose#6364](https://github.com/aaif-goose/goose/issues/6364)
- [GitHub Issue: anthropics/claude-ai-mcp#71](https://github.com/anthropics/claude-ai-mcp/issues/71)
- [GitHub Issue: a2ui-project/a2ui#2386](https://github.com/a2ui-project/a2ui/issues/2386)
