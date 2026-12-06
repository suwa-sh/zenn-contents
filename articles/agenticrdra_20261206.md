---
title: "RDRAで要件を組み立てるブラウザツールAgenticRDRAの構造と使い方"
emoji: "🧱"
type: "tech"
topics: ["RDRA", "Requirements", "LLM", "AI", "SoftwareDesign"]
published: false
---

AgenticRDRA は、要件定義の手法 RDRA に沿って要求を組み立てるブラウザ上のツールです。この記事では、2026-12-06 時点の公開版 `v1128` を対象に、画面とデータの構造、Standalone での使い方、AI チャットと差分適用の流れ、検証ルールを整理します。読み終えると、ブラウザだけで RDRA の定義を作り始める手順と、どこで詰まりやすいかが分かります。

![記事の全体像](/images/agenticrdra_20261206/overview.png)
*この記事の全体像。以下、順に解説します。*

## AgenticRDRAとは

AgenticRDRA は、**RDRA（Relationship Driven Requirement Analysis）** に沿って要求を組み立てるブラウザツールです。RDRA は、要求・アクター・業務・ユースケース・情報・状態などの要素と、その間の関係をつなげて要件を定義する手法です。作者は株式会社バリューソースの神崎善司氏で、公式の案内は [RDRA サイトの AgenticRDRA](https://www.rdra.jp/rdraツール/agenticrdra) にあります。

利用者は専用の表と図で要素を編集し、AI チャットで不足を埋めていきます。空の定義や完成済みのサンプルから始めるほか、「初期要望」と呼ぶ短い文章を AI に渡して、定義のたたき台を作らせることもできます。できあがった定義は、次の 4 つのレイヤーで 3D 表示されます。

| レイヤー | 置かれる主な要素（操作マニュアルの 3D 表示） |
|---|---|
| システム価値 | 要求、アクター、外部システム |
| システム外部環境 | 業務、BUC、アクティビティ |
| システム境界 | UC、画面、イベント、タイマー |
| システム | 情報、状態モデル、条件など |

表中の **BUC（ビジネスユースケース）** は業務を構成する一連の作業のまとまり、**UC（ユースケース）** はシステムを使って行う 1 つの操作です。

公開の入口は **Standalone** と呼ぶモードで、URL に `?client` を付けて開きます。このモードでは定義をブラウザの localStorage に置き、AI を使うときだけブラウザから各社の API を直接呼びます。AI を設定しなくても、表と図の編集はできます。同じ配信物には、サーバー側に状態を置く**サーバーモード**の呼び出しも含まれています。

RDRA という名前を持つものは複数あり、対象を混同しやすいので区別しておきます。

| 名前 | 何か |
|---|---|
| RDRA | 要件定義の手法そのもの |
| RDRA シート | 表計算で RDRA の定義を書くテンプレート |
| RDRA Graph | 定義を参照専用で可視化するツール |
| RDRAAgent | Claude Code や Cursor などのコーディングエージェント上で、初期要望から段階的に RDRA モデルを生成する仕組み |
| AgenticRDRA | この記事の対象。ブラウザで表・図・AI チャットを使って定義を作るツール |

## 主な特徴

- **3 種類の 3D 表示**: 4 レイヤーを Layers、Cylinder、Domain の 3 つの見せ方で表示します。描画には three.js が同梱されています。
- **4 分割の画面**: 左に定義ツリーと属性、中央に 3D と下パネル、右に Chat と Issue、画面上部に差分バーが並びます。
- **表と図の使い分け**: 操作マニュアルでは、要求、アクター、外部システム、業務と BUC、タイマーを表で編集します。コンテキスト、アクティビティと UC、状態モデルは図で編集します。図エディタには diagram-js が使われています。
- **抜けと矛盾の検出**: 定義の抜けと矛盾はエラー一覧に出ます。重大度は error と warn の 2 段です。
- **差分の適用と取り消し**: AI が出した変更は差分バーで適用または取り消せます。自動適用をオフにすると、適用するまで定義は確定しません。
- **Issue による問い返し**: **Issue** は、AI が定義を直すときに利用者へ投げる確認質問です。Standalone で空のシステムを作ると、概要・要求・アクター・外部システム・業務を尋ねる固定の質問が 5 件入ります。その後に AI が新しい Issue を作るのは、定義を書き換えた Chat の実行と、Issue への回答または出し直し（Reconsider）のときです。定義を変えない問い合わせでは作られません。
- **Chat 送信で Issue が消える**: Chat を送ると、変更の有無にかかわらず Issue タブの質問は一度消えます。
- **Markdown の書き出しと関連データの取り込み**: Standalone の入出力は、Markdown のダウンロードとコピー（出力のみ）、関連データの取り込みです。RDRA 形式の書き出しと読み込みはサーバーモードのメニューにだけ出ます。
- **AI の編集ツール**: AI は、要素の追加・更新・削除、関係の付け外し、要素の一覧という 6 つの専用ツールで定義を編集します。

## 構造

### システムコンテキスト図

利用者はブラウザだけで AgenticRDRA を開きます。定義の保存先は、Standalone ではそのブラウザ、サーバーモードではサーバー側です。AI を使うときだけ、選んだ AI プロバイダへ要求が送られます。

```mermaid
flowchart LR
  user["利用者"] --> browser["ブラウザ"]
  browser --> app["AgenticRDRA"]
  app --> store["定義の保存先"]
  app --> provider["AIプロバイダ"]
```

| 要素名 | 説明 |
|---|---|
| 利用者 | 要求を書き、表と図を直し、差分を適用する人 |
| ブラウザ | `?client` 付きで開くと Standalone になる |
| AgenticRDRA | 公開版 v1128 の単一ページアプリケーション |
| 定義の保存先 | Standalone は localStorage。サーバーモードはサーバー側の API |
| AIプロバイダ | モデル設定に書いたベース URL の API。未設定でも表と図は編集できる |

AI を使う操作（Chat の問い合わせ、変更依頼、Issue への回答、Reconsider）の送信先は、Config で選んだプロバイダです。送られるのは入力文だけではありません。AI 向けの指示には定義の状況をまとめた情報が添えられ、「変更しない」で問い合わせるときに表や図の子ウィンドウを開いていれば、未保存の編集中の内容も AI に見せられます。「変更しない」が止めるのは定義の書き換えで、送信そのものではありません。業務の要件を入力する前に、定義の内容がプロバイダへ送られてよいかを判断します。API キーの送り先はモードで異なります。Standalone では、ブラウザが Config のベース URL へキーを付けて直接呼び出します。サーバーモードでは、Config の保存や疎通チェックのときに AgenticRDRA のサーバーにもキーが送られます。

### コンテナ図

`index.html` は React、three.js、Markdown 表示のライブラリを先に読み込み、本体スクリプトを読みます。URL に `?client` があると、本体はローカル起動用のスクリプト（以下 ClientBoot）を追加で読み、保存先を localStorage に切り替えます。`?client` が無いときは、同じ画面からサーバーの `/api/` へ問い合わせます。

```mermaid
flowchart TB
  page["index.html"] --> spa["本体スクリプト"]
  spa --> boot["ClientBoot"]
  spa --> api["/api"]
  boot --> local["localStorage"]
  spa --> settings["model-settings.json"]
  spa --> llm["外部のAI API"]
```

| 要素名 | 説明 |
|---|---|
| index.html | 静的ファイルとして配信される入口 |
| 本体スクリプト | 画面、検証、AI プロバイダ定義、サーバー API の呼び出しを含む |
| ClientBoot | `?client` のときだけ読むローカル起動用スクリプト |
| localStorage | システム一覧、定義、API キー、表示設定 |
| model-settings.json | 同じディレクトリに公開されたモデル設定の JSON。ブラウザはキャッシュを使わずに取得する |
| /api | サーバーモードの状態、チャット、差分、システム操作 |
| 外部のAI API | 生成は `/chat/completions` か `/responses` のどちらかの形式で呼ぶ |

### コンポーネント図

画面上部のヘッダーが、システムの選択と各メニューを持ちます。中央は 3D 表示で、その下に Layers / Cylinder ではエラー一覧、Domain では UC と情報の CRUD 表が出ます。左は定義ツリー（TreeView）と属性、右は Chat と Issue です。検証器は保存時と Check ボタンを押したときにモデルを走査します。差分バーは、AI の実行結果を人が採るまで保持します。

```mermaid
flowchart TB
  header["ヘッダー"] --> editor["表エディタ"]
  header --> diagram["図エディタ"]
  header --> chat["Chat"]
  tree["TreeView"] --> model["RDRAモデル"]
  editor --> model
  diagram --> model
  model --> checker["検証器"]
  checker --> errors["エラー一覧"]
  chat --> diff["差分バー"]
  diff --> model
  chat --> issue["Issue"]
```

| 要素名 | 説明 |
|---|---|
| ヘッダー | System、Editor、In/Out、etc、Sample、Help のメニュー。Help は操作マニュアルを開く |
| TreeView | 定義の階層。エラー一覧の場所を押すと該当行へ移る |
| 表エディタ | 要求、アクター、外部システム、業務と BUC、タイマー |
| 図エディタ | コンテキスト図、アクティビティと UC の図、状態モデル図 |
| RDRAモデル | 1 システム分の定義 |
| 検証器 | error と warn をエラー一覧へ出す |
| Chat | 問い合わせと定義の変更依頼。送信すると Issue を空にする |
| 差分バー | 適用で取り込み、取り消しで実行前へ戻す |
| Issue | 定義を変えた実行で AI が残した質問。Reconsider で出し直せる |

## データ

### 概念モデル

作者は、RDRA の依存を「システムからシステム価値レイヤーへ一方向」と説明しています。下の層ほど上の層の要素に依存して定義される、という向きです。3D 表示の層名は「システム価値」「システム外部環境」「システム境界」「システム」です。

```mermaid
flowchart BT
  system["システム"] --> boundary["システム境界"]
  boundary --> env["システム外部環境"]
  env --> value["システム価値"]
```

層の中の要素は次のようにつながります。

- 業務は BUC を持ち、BUC はアクティビティと、BUC の中で閉じる流れを持ちます。
- アクティビティは、システムを使わない作業ならアクターに、使う作業なら UC につながります。
- UC は情報を CRUD（作成・参照・更新・削除）で操作し、画面、イベント、条件、タイマー、状態遷移につながります。
- 状態と UC の相互の矢印は、層の依存とは別の関係として定義されています。

| 要素名 | 説明 |
|---|---|
| システム価値 | 要求、アクター、外部システム |
| システム外部環境 | 業務、BUC、アクティビティ |
| システム境界 | UC、画面、イベント、タイマー |
| システム | 情報、状態モデル、条件など |
| 依存の矢印 | 下のシステムから上のシステム価値へ向かう |
| 要求 | アクターが出し、画面・イベント・UC・条件・バリエーションなどで実現する |
| BUC | 複数のアクティビティと、BUC 内で閉じる流れを持つ |
| 状態モデル | 複数の状態と、モデル内で閉じる遷移。開始と終了は start と stop で表す |

表の**バリエーション**は、区分や種別のように値の種類で振る舞いが変わる要素、**条件**は業務上のルールです。各要素がどの層に属するかは、作者の投稿、操作マニュアル、AI 向けの案内文で少しずつ異なります。上の表は操作マニュアルの 3D 表示に合わせました。違いは後述の「注意点」にまとめます。

### 情報モデル

1 システム分の定義（読み込み時に組み立てられるモデル）の骨格は、`systemName`、`actorGroups`、`esGroups`、`contexts`、`businesses`、`timers`、`requirements`、`explanation` です。業務の配下は `bucs`、BUC の配下は `activities` と `flows`、アクティビティの配下は `ucs` で、流れは `source` と `target` を持ちます。UC と情報の接続は `access` を持ち、値は Create、Read、Update、Delete のどれかです。

```mermaid
classDiagram
  class RDRASystem {
    systemName
    explanation
  }
  class ActorGroup {
    name
  }
  class Actor {
    name
    explanation
  }
  class EsGroup {
    name
  }
  class ExternalSystem {
    name
  }
  class Context {
    id
    explanation
  }
  class Information {
    name
    explanation
  }
  class Uc {
    name
  }
  class UcInformation {
    access
  }
  class Business {
    name
  }
  class Buc {
    name
  }
  class Activity {
    name
  }
  class Flow {
    source
    target
  }
  class StateModel {
    name
  }
  class StateNode {
    name
    stereotype
  }
  class Requirement {
    request
  }
  class TimerNode {
    name
  }
  RDRASystem --> ActorGroup : actorGroups
  ActorGroup --> Actor : members
  RDRASystem --> EsGroup : esGroups
  EsGroup --> ExternalSystem : members
  RDRASystem --> Context : contexts
  Context --> Information : informations
  Context --> StateModel : stateModels
  StateModel --> StateNode : states
  RDRASystem --> Business : businesses
  Business --> Buc : bucs
  Buc --> Activity : activities
  Buc --> Flow : flows
  Activity --> Uc : ucs
  Uc --> UcInformation : informations
  UcInformation --> Information : information
  RDRASystem --> Requirement : requirements
  RDRASystem --> TimerNode : timers
```

| 要素名 | 説明 |
|---|---|
| RDRASystem | 1 つのシステムのルート |
| ActorGroup / EsGroup | 似た役割のアクター、または似た関係の外部システムをまとめるグループ |
| Context | 情報や状態をまとめる区分け（例: 貸出返却）。情報、状態モデル、条件、バリエーションを入れる。どの BUC からも届かないと検証で error になる |
| UcInformation.access | Create、Read、Update、Delete 以外は検証で error になる |
| Flow | BUC 内のアクティビティの前後関係 |
| StateNode.stereotype | 開始と終了を start と stop で表す |
| timers / requirements | ルート直下に置かれるタイマーと要求。要求の本文は `request` に入る |

Standalone では、定義と設定を次のキーで localStorage に保存します。「名前」の部分にはシステム名が入ります。

| キー | 内容 |
|---|---|
| rdraai.settings | `current`（選択中のシステム）、`autoApply`（自動適用）、`lang`（表示言語）。既定は空文字、false、`ja` |
| rdraai.systems | システム名の配列 |
| rdraai.sys.名前.object | そのシステムの定義本文 |
| rdraai.sys.名前.runlog | AI の実行ログ。最大 500 件 |
| rdraai.sys.名前.extra | 追加情報 |
| rdraai.sys.名前.layout | 図のレイアウト |
| rdraai.sys.名前.questions | Issue の質問 |
| rdraai.apiKeys | AI プロバイダごとの API キー |
| rdraai.modelSettings | ブラウザ内で上書きしたモデル設定 |
| rdraai.viewControl | 3D のラベル、線、層の間隔、視点 |

システム名には次の制約があります。

- 空にできず、64 文字以内
- 前後に空白を含まない（New の入力欄では、前後の空白を取り除いた名前で作られる）
- `.` で始まらず、`..` を含まない
- `/ \ : * ? " < > |` と改行、復帰、タブを含まない

内部の関係定義は 35 件あり、`business.bucs` や `requirement.targets` のように「どの要素のどのフィールドか」を表す名前が付いています。

関連データの取り込みでは、関係を次の 6 種類のタグで書きます。例は公式の関連データ作成ガイドにあるものです。内部の関係定義とタグは 1 対 1 には対応しません（たとえば内部では BUC の配下にあるアクティビティから UC への関係も、取り込みでは `#edge` で書きます）。

| タグ | 意味 | 例 |
|---|---|---|
| `#child` | 親子 | アクター群からアクター、業務から BUC、BUC からアクティビティ、コンテキストから情報・状態モデル・条件 |
| `#arrow` | 向きのある矢印 | アクティビティ間、状態間、UC から状態 |
| `#edge` | つながり | アクティビティと UC・アクター・画面、情報と情報・状態モデル・バリエーション、条件とバリエーション |
| `#attribute` | 属性 | 情報から属性 |
| `#comment` | 説明 | アクター、アクティビティ、情報、条件の説明 |
| `#stereotype` | 種別 | 状態の start |

## 導入方法

### 公開URLを開く

インストールは不要です。2026-12-06 時点の入口は次の URL です。末尾の `?client` を外すと Standalone の起動処理を通りません。

```text
https://vsa.co.jp/rdratool/agenticrdra/v1128/index.html?client
```

同じディレクトリには次のファイルがあります。

- 操作マニュアル: `operation-manual.html`（Help メニューから開ける）
- モデル設定の初期値: `model-settings.json`

### Standaloneとサーバーの分岐

Standalone かどうかは、URL の検索パラメータに `client` があるかだけで決まります。次は公開スクリプトの判定を要約した擬似コードです。

```javascript
// 公開スクリプトの挙動を要約した擬似コード
const standalone = new URLSearchParams(location.search).has("client");
```

起動時に出る主なメッセージは次のとおりです。

| 状況 | 画面のメッセージ |
|---|---|
| `?client` 付きなのに ClientBoot が読めていない | 「?client なのに ClientBoot が読み込まれていません」 |
| システムが選ばれていない | 「システムが選ばれていません。System メニューの New、または システムを選択してください。」 |

サーバーモードを起動する手順は、公開ディレクトリには含まれていません。画面の文言からは、サーバーモードでは API キーを `.env` に保存し、`model-settings.json` には書かない設計だと読み取れます。

### メニューの出し分け

In/Out メニューは、Standalone では Markdown のダウンロード、Markdown のコピー、関連データの取り込みだけを残し、RDRA 形式の書き出し（`rdra-export`）と読み込み（`rdra-import`）を隠します。次は公開スクリプトの挙動を要約した擬似コードです。

```javascript
// 公開スクリプトの挙動を要約した擬似コード
function inOutItems(standalone, labels) {
  return [
    ["md-download", labels.mdDownload],
    ["md-copy", labels.mdCopy],
    ["rdra-export", labels.rdraExport],
    ["rdra-import", labels.rdraImport],
    ["relation-import", labels.relationImport],
  ].filter(([id]) => (standalone ? id !== "rdra-export" && id !== "rdra-import" : true));
}
```

etc メニューは、Standalone では履歴、ロードマップ、Config だけです。日本語と英語の切り替えは、サーバーモードのときだけメニューに加わります。

### モデル設定を読む

起動時は、まずブラウザ内に保存した設定（`rdraai.modelSettings`）を読みます。それが無ければ、同じディレクトリの `model-settings.json` をキャッシュなし（`cache: "no-store"`）で取得し、形式が合えばそれを使います。取得できなければ、本体に埋め込まれた AI プロバイダの一覧へ戻ります。Config で保存した設定と API キーは、静的配信でもこのブラウザに保存され、次回から優先されます。配信されている `model-settings.json` そのものは書き換わりません。

Config での設定手順は、操作マニュアルの STEP 6-1 にあります。

1. ヘッダーの etc から Config を開く
2. モデルプロバイダーで使う AI を選ぶ（ベース URL とモデルは自動で入る）
3. API キーを入力する
4. 疎通チェックでつながるか確かめる
5. 保存を押して閉じる

公開されている JSON の `api` 節は次のとおりです。

```json
{
  "api": {
    "provider": "claude",
    "baseUrl": "https://api.anthropic.com/v1",
    "model": "claude-sonnet-5-5",
    "allowedTools": "Read,Write,Edit,Bash,Glob,Grep",
    "label": "Claude API",
    "maxTokens": 28192
  }
}
```

API キーの保存先について、画面には次の説明があります。

| モード | 説明文 |
|---|---|
| Standalone | 「このブラウザに保存します。model-settings.json には書きません。」 |
| サーバー | 「.env に保存します。model-settings.json には書きません。」 |
| ブラウザから直接呼ぶ場合 | 「Browser から直接 API を呼びます。CORS を許していないプロバイダは疎通に失敗します。」 |

### プロバイダの初期値

本体に埋め込まれた AI プロバイダは 4 件です。公開 JSON の `providers` は、これに LM Studio を足した 5 件です。

| id | 初期値 |
|---|---|
| gemini | ベース URL `https://generativelanguage.googleapis.com/v1beta/openai`、モデル `gemini-2.5-flash`、Chat 形式 |
| openai | ベース URL `https://api.openai.com/v1`、モデル `gpt-4o`、Responses 形式。gpt-6、gpt-5、o1、o3、o4 系は reasoning effort を low にする |
| claude | ベース URL `https://api.anthropic.com/v1`、モデル `claude-sonnet-4-6`、Chat 形式。モデル一覧の取得にだけ、ブラウザから直接呼ぶためのヘッダ `anthropic-dangerous-direct-browser-access: true` を付ける |
| openrouter | ベース URL `https://openrouter.ai/api/v1`、モデル `openai/gpt-4o`、Chat 形式 |
| lmstudio | 公開 JSON のみ。ベース URL `http://localhost:1234/v1`、モデル `openai/gpt-oss-20b` |

ベース URL からプロバイダを推定するときは、各定義の照合文字列（`match`）を URL が含むかで判定します。一致が無ければ openai の定義、それも無ければ一覧の先頭を使います。

## 利用方法

### 新しいシステムを作る

System メニューの New でシステムを作ります。New ダイアログには初期要望のサンプルが 2 つあり、図書館システム（`library`）と訪問看護システム（`homeCare`）を選べます。選ぶと、初期要望の欄へ短い文章が入ります。完成済みのモデルを開くヘッダーの Sample メニューとは別の機能です。

図書館システムの初期要望は次の形です。見出しごとに要求、アクター、外部システム、業務を箇条で書き、最後に作成を依頼します。

```text
# 要求
図書館の担当者の作業を軽減し、運営を省力化する
利用者が出来ることは極力利用者がシステムの画面を直接操作する

# アクター
窓口担当者
図書館管理者
司書
図書館利用者

# 外部システム
Amazon

# 業務
【主な業務】
貸出・返却業務：図書の貸出と返却を行う
蔵書管理：蔵書の在庫を確認し、蔵書をAmazonから補充する
Web予約：貸出図書の予約ができる
図書館管理：市内の図書館の効率的な人の配置

# 以上の定義をもとにRDRA定義を作成してください
```

New ダイアログでの操作は、AI を使うかどうかで分かれます。

- AI を使わない: システム名を入力して「作成」を押すと、空のシステムができます。表と図で要素を手で追加していきます。要求は TreeView から表で開けます。
- AI を使う: システム名を入力し、「初期要望からAIで定義する」を開いて要望を書き、「Run」を押します。システムが作られて Chat タブが開き、AI が定義を始めます。AI が一から定義するので、トークンを多く使います。

サンプルを選んだ時点では例文が入るだけで、まだ実行されません。

作成と削除の挙動は次のとおりです。

- システム名が制約を外れると作成できません。同じ名前が既にあると「すでに存在します」と出ます。
- 未保存の変更があると、保存してから新しいシステムを作るか確認されます。
- 削除にはシステム名の再入力が必要で、「元に戻せません。」と表示されます。

### 表と図で編集する

Editor メニューからは、アクター、外部システム、業務と BUC、タイマーの表と、コンテキスト図を直接開きます。アクティビティ図、UC 図、状態モデル図は、Editor メニューで種類を選ぶと TreeView のその見出しが開くので、そこから個々の図を開きます。要求の表は TreeView から開きます。

図の上での編集には次の約束があります。

- UC、画面、イベントは図の上から新しい名前で置けます。
- つながりの先に候補に無い名前を書くと赤枠になり、その場では確定できません。
- 名前を変えると、それを参照している箇所も追従します。
- 開始状態から出る線と、1 つの UC から出る遷移先は 1 本までです。
- UC と情報を結ぶ線の CRUD の既定値は Update です。
- アクティビティと UC の図では、主役のアクティビティ自体は削除できません。つながっている線は削除できます。

3D 表示は 3 種類です。Layers は 4 層を重ね、Cylinder はシステム層を円筒で表し、Domain はコンテキストを箱にして並べます。描画上、情報は底面、状態モデルは上面に置かれます。Domain の下に出る CRUD 表は、どの UC がどの情報を操作するかを横断で確かめるのに使います。

AI の実行中と差分の承認待ちのあいだは「LLM の実行中と差分の承認待ちの間は編集できません」と出て、編集が止まります。差分バーが出ているときは、先に適用か取り消しを済ませます。

### 関連データを取り込む

関連データの取り込みは Standalone でも使えます。1 行目にシステム名を書き、2 行目以降は、要素の種類の組み合わせごとに 1 行で、関係の種類、左の要素の種類（モデル 1）、右の要素の種類（モデル 2）、左右の要素名の組をタブ区切りで並べます。同じ組み合わせの関係は `//` で区切って 1 行にまとめ、各組の左右は `@@` で分けます。下の例では、1 行目の「業務」「BUC」が要素の種類、「貸出・返却@@貸出」が要素名の組です。名前が同じでも別の種類の要素は自動では結び付かないため、業務から情報までたどるには、BUC、アクティビティ、UC の関係を別々の行で書きます。

```text
図書館システム
#child	業務	BUC	貸出・返却@@貸出
#child	BUC	アクティビティ	貸出@@蔵書を貸出す
#edge	アクティビティ	UC	蔵書を貸出す@@蔵書の貸出を登録する
#edge	UC	情報	蔵書の貸出を登録する@@貸出
```

取り込まれるのは、1 列目が `#` で始まり、2 列目と 3 列目が空でない行だけです。状態を含む場合、状態どうしの行には状態モデルの名前が入らないため、状態名はすべての状態モデルを通じて一意にします。公式の関連データ作成方法では、状態モデルに出現順の番号を振り、`1.受注状態` の `1.受付済`、`2.出荷状態` の `2.受付済` のように状態にも同じ番号を付け、付け替えた名前をすべての行で使います。取り込みは既存の定義を書き換えず、1 行目の名前で新しいシステムを作って開きます。上の例で「図書館システム」が既にあれば、「図書館システム2」のように番号付きの名前で作られます。

New で作られる空の定義は、次のフィールドを持ちます。`systemName` には作るシステムの名前が入ります。

```javascript
const model = {
  systemName: "",
  actorGroups: [],
  esGroups: [],
  contexts: [],
  businesses: [],
  timers: [],
  requirements: [],
  explanation: "",
};
```

業務の中の作業の流れは `flows` の `source` と `target` で表します。

### Markdownで書き出す

Standalone の In/Out では、定義を Markdown にしてダウンロードするか、クリップボードへコピーします。Markdown はブラウザ内で組み立てられます。Standalone で取り込めるのは関連データだけで、Markdown を読み戻して作業を再開する操作はありません。サーバーモードでは、同じメニューに RDRA 形式の書き出しと読み込みが加わります。

### Chatと差分を使う

Chat は、定義を変えない問い合わせにも、定義の変更依頼にも使います。切り替えは入力欄の上の「変更しない」チェックで行います。

- 問い合わせ: 「変更しない」にチェックを入れて送ります（例:「予約の流れを説明して」）。AI は定義を読むだけで書き換えません。
- 変更依頼: 「変更しない」と「自動適用」のチェックを外して送ります（例:「取り置き期限を過ぎた予約を、毎朝自動で取り消せるようにして」）。

配信物から読める呼び出しでは、サーバーモードの Chat は `/api/chat` に次の JSON を送ります。「変更しない」がオンで、直近の子ウィンドウの内容を取得できた場合は、そのタイトルと内容（`subWindow`）も加わります。変更依頼では加わりません。Standalone では同じ引数をローカル起動用スクリプトの `sendChat` に渡します。

```json
{
  "text": "予約の流れを説明して",
  "readOnly": true,
  "model": ""
}
```

図の AI Advice は別の呼び出し（`/api/llm/ask`）で、`systemPrompt`、`prompt`、`model`、`stream` の 4 項目を送ります。

定義を変えない問い合わせでは、利用者の入力とは別に、ツールが内部で AI に「定義は変更しないでください。AddObject / UpdateObject / Link / Unlink / RemoveObject / Write / Edit は使わないでください。」という指示を加えます。

差分の扱いは次のとおりです。

- 自動適用がオフなら、AI が変更した定義は差分バーで承認待ちになります。「適用」で確定し、「取り消し」で実行前の定義に戻ります。承認待ちのあいだは手で編集できません。
- 自動適用がオンだと、差分バーを出さずに反映されます。
- AI Advice は図の子ウィンドウにあるボタンで、いまの図に足りないものを AI に提案させ、図に仮に足します。採用するなら図の「保存」で定義に反映し、要らなければ「キャンセル」で消します。Chat の差分バーとは別の流れです。
- 使用トークン量は表示されますが、金額は表示されません。
- Chat を送ると Issue は空になります。Issue に答えたいときは、送る前に処理します。

### Issueに答える

Standalone で空のシステムを作った直後には、概要・要求・アクター・外部システム・業務を尋ねる固定の質問が 5 件入っています。その後に新しい Issue ができるのは、定義を書き換えた Chat の実行と、Issue タブからの回答または Reconsider のときだけです。Issue に対しては次の 4 つの操作ができます。

| 操作 | 内容 |
|---|---|
| 回答を送る | 1 件ずつ答える |
| まとめて答える | 複数の Issue に一度に答える |
| 閉じる | 答えずに閉じる |
| Reconsider | 未回答の質問を閉じ、いま聞くべき質問を AI に出し直させる |

「なければ『なし』と答えてください」という形の質問は、TreeView の吹き出しから「なし」で即答できます。

### AIのツール名

AI が RDRA モデルを編集するときに使うツールは次の 6 つです。公開 JSON の `allowedTools`（`Read,Write,Edit,Bash,Glob,Grep`）とは別の一覧です。

```javascript
const rdraTools = [
  "AddObject",
  "UpdateObject",
  "Link",
  "Unlink",
  "RemoveObject",
  "ListObjects",
];
```

各要素の定義状況は 4 段階で表示されます。

| 表示 | 内部値 |
|---|---|
| 未定義 | `Undefained` |
| 問題あり | `Error` |
| 定義途中 | `Define` |
| 定義済み | `DefineDone` |

## 運用

### ブラウザに残る設定

Standalone では、選択中のシステムや自動適用の設定が `rdraai.settings` に残ります。

```json
{
  "current": "図書館システム",
  "autoApply": false,
  "lang": "ja"
}
```

- `current` が空のときは、System メニューの New でシステムを作ります。
- `autoApply` が false なら、AI の変更は差分バーで承認待ちになり、適用で確定します。
- `lang` の既定は `ja` です。

定義本体のキーは、`rdraai.sys.` にシステム名と種別をつないだものです。次は公開スクリプトの挙動を要約した擬似コードです。

```javascript
// 公開スクリプトの挙動を要約した擬似コード
function systemKey(systemName, suffix) {
  return "rdraai.sys." + systemName + "." + suffix;
}
```

種別は `object`、`runlog`、`extra`、`layout`、`questions` の 5 つです。システムを削除すると、この 5 つがすべて消えます。定義はそのブラウザの localStorage にしか無いため、ブラウザのデータを消すと失われます。In/Out の Markdown 出力は閲覧用の控えで、Standalone ではそこから定義を復元できません。

### サーバーAPI

`?client` が無いときに画面が呼ぶ主なパスは次のとおりです。公開ドキュメントのある API ではなく、配信物から読み取れる呼び出し先です。

```text
/api/state
/api/settings
/api/heartbeat
/api/events?main=1
/api/chat
/api/llm/ask
/api/diff/apply
/api/diff/revert
/api/run/cancel
/api/session/clear
/api/samples/open
/api/systems/new
/api/systems/rename
/api/systems/select
/api/systems/delete
/api/model/import
/api/model-settings
/api/model-settings/models
/api/model-settings/test
/api/report/markdown
/api/questions/answer
/api/questions/answer-batch
/api/questions/close
/api/questions/rethink
```

状態の変化は、Server-Sent Events（`EventSource("/api/events?main=1")`）で購読します。Standalone では、これらの操作を ClientBoot がブラウザ内で代行します。

### 検証を回す

エラー一覧の右上の Check を押すと、定義を読み直して検証し直します。一覧は error、warn、未定義の順に並びます。代表的な error は次のとおりです（メッセージは要約）。

| 検証 | 内容 |
|---|---|
| event-partner-multiple | 1 つのイベントに外部システムとアクターが合わせて 2 つ以上つながっている。相手ごとにイベントを分ける |
| screen-system-multiple | 1 つの画面に外部システムが 2 つ以上つながっている |
| event-unrelated | イベントが UC、外部システム、アクターのどれにもつながっていない |
| screen-unrelated | 画面が UC と外部システムのどちらにもつながっていない |
| transition-not-closed | 遷移の両端が同じ状態モデルに無い |
| state-transition-no-uc | 通常の状態どうしの遷移に、それを起こす UC が無い。開始・終了状態に接する遷移は対象外 |
| buc-context-unrelated | BUC からコンテキストへのつながりが無い |
| context-buc-unrelated | コンテキストへ届く BUC が無い |
| uc-access-invalid | access が Create、Read、Update、Delete のどれでもない |
| information-uc-unrelated | 情報を操作する UC が無い |
| uc-isolated | アクティビティ以外の何にもつながっていない UC がある |

warn には次のものがあります。

| 検証 | 内容 |
|---|---|
| state-model-few-states | 開始と終了を除く状態が 3 つ未満。「3 つ以上に分かれないなら状態モデルにしないでください」 |
| duplicate-mismatch | 同じ名前で中身が違う要素がある |
| naming-variant | 表記ゆれがある |
| uc-information-unrelated | UC が情報を操作していない |

etc メニューのロードマップは、定義を 5 段階で進める道筋を示します。

```mermaid
flowchart LR
  s1["1 名前<br/>要求 アクター 外部システム<br/>業務 BUC 情報 状態モデル"] --> s2["2 名前<br/>アクティビティ UC 画面<br/>イベント タイマー 状態"]
  s2 --> s3["3 説明 群<br/>コンテキスト 条件<br/>バリエーション 項目"]
  s3 --> s4["4 つながり"]
  s4 --> s5["5 矛盾の除去"]
```

外部システムとイベントは、無ければ「なし」と確認する対象です。完成の条件は、すべての要求に実現先があり、参照の誤りが 0 件で、問題ありが 0 件であることです。ここでの「問題あり」は、要素の定義状況の表示が問題あり（内部値 `Error`）になっているものを指します。画面では、要素が揃って違反が残る状態を「揃った・違反あり」、違反が無い状態を「揃った・違反なし」と表示します。ローカル起動用スクリプトの判定メモでは、warn の `state-model-few-states` だけが残っていても「揃った・違反なし」に入ります。Check の error が 0 件であることと、この完成の条件がすべて一致するかは公開資料からは読み取れないため、作業の終わりにはこの表示も確かめます。

### 実行ログとロック

AI の実行ログはシステムごとの `runlog` に JSON で追記され、500 件を超えると古いものから切り捨てられます。

作業中は、次の条件で操作がロックされます。

| 状況 | ロックされる操作 |
|---|---|
| 子ウィンドウ（各エディタ）を開いている | ヘッダーのシステム切り替え、System、Sample、RDRA Import |
| AI の実行中、または差分の承認待ち | Editor と属性パネルからの編集、Sample |
| システムが未選択 | Editor メニュー |

アクティビティ図を保存するときは、次の場合に確認が出ます。

- UC がアクティビティにつながっていない
- イベントが UC につながっていない
- 画面が UC、外部システム、担当アクターのどれにもつながっていない

同じ状態モデルに同じ名前の状態があると、保存の前に止まります。状態モデルが未保存のまま状態モデル図を開こうとすると、先に保存するよう求められます。

### サンプルの開き方

ヘッダーの Sample は、完成済みのモデルを開きます。同じサンプルをもう一度開くと、名前の末尾に番号が付いた別のシステムになります。サンプルの一覧は言語ごとに公開されています。

```text
https://vsa.co.jp/rdratool/agenticrdra/v1128/samples/japanese/index.json
https://vsa.co.jp/rdratool/agenticrdra/v1128/samples/english/index.json
```

| 言語 | サンプル |
|---|---|
| 日本語 | `cloud-service`、`library-system` |
| 英語 | `library-system` |

各サンプルの定義は `samples/<言語>/<名前>/RDRAObject.js` にあります。New ダイアログの `library` と `homeCare` は初期要望の文章だけで、この Sample とは別物です。

## ベストプラクティス

### レイヤーの順で埋める

要求、アクター、外部システム、業務を先に置き、そのあと BUC とアクティビティ、UC、画面、イベント、情報、状態の順につなぎます。ロードマップの 5 段階と同じ順にすると、検証の「名前が無い」「つながっていない」を先に潰せます。ロードマップでは、情報と状態モデルも含めて先に名前だけを置き、つながりは第 4 段階でまとめて付けます。

- 要求には実現先を必ず 1 つ以上付けます。
- システムを使わない作業の担当アクターと、UC の画面やイベントで既につながっているアクターを、同じアクティビティへ重ねて付けません。
- 定時に動くアクティビティと UC には、タイマーを 1 つだけ付けます。
- 状態が 3 つ以上に分かれない対象は、状態モデルにしません。開始と終了の start と stop は数に含めません。

### 検証器のメッセージを正にする

要素どうしの関係に付いた説明文と、検証メッセージが食い違う項目があります。エラー一覧に error を出すのは検証器なので、迷ったら検証器のメッセージに合わせます。編集した内容は保存し、エラー一覧で違反を確かめて直します。保存するとエラー一覧にすぐ違反が出ます。保存の操作そのものが止まるのは、同じ状態モデル内の同名の状態など一部の条件だけです。

- イベントの相手は、外部システムとアクターを合わせて 1 つにします。
- 画面につなぐ外部システムは最大 1 つにします。UC につながる画面なら、外部システムは無くてもかまいません。画面に複数のアクターがつながるのは問題ありません。
- 状態遷移の両端は同じ状態モデルの中に置きます。通常の状態どうしの遷移には、それを起こす UC を付けます。開始・終了状態に接する遷移には不要です。
- access は Create、Read、Update、Delete のどれか 1 語にします。

### 差分は人が適用する

Chat 入力欄の上の「自動適用」はチェックを外したまま（設定値 `autoApply` が false）にします。AI の結果は、差分バーの件数と内訳を読んでから適用します。取り消すと実行前の定義へ戻ります。図の AI Advice の提案は、図の「保存」を押すまで定義に入りません。

- 定義を変えない質問を送る前に、残っている Issue に答えるか閉じます。Chat を送ると Issue が空になるためです。
- 金額は画面に出ません。トークン量の表示だけで費用を判断しません。
- 編集がロックされたら、子ウィンドウを閉じ、AI の完了を待ち、差分を適用または取り消してから次の操作へ移ります。

### キーはブラウザと.envを分ける

Standalone の API キーは `rdraai.apiKeys` に残り、`model-settings.json` には書き込まれません。サーバーモードのキーは `.env` に置きます。

- ブラウザからの直接呼び出しが失敗したら、別のプロバイダに切り替えます。
- モデル名は、画面の `api` 節と、各プロバイダ定義の `model` の両方を確認します。
- LM Studio は公開 JSON にだけ載っています。JSON を読めなかったブラウザでは選択肢に出ません。

## 注意点

2026-12-06 時点で、資料のあいだに次の食い違いがあります。

| 対象 | 資料の記載 | 実際の配信物 | 読者への影響 |
|---|---|---|---|
| 使える AI | 公式ページは、使えるのは openai と openrouter だけで、Claude と Gemini は CORS を許可していないため使えない、と書く | 操作マニュアルは Anthropic、OpenAI、Google を API キーの例に挙げ、CORS を許可しないプロバイダは疎通チェックで失敗すると書く。公開 JSON と本体は gemini、openai、claude、openrouter を持つ | メニューにプロバイダ名があっても、ブラウザから生成を呼べるかは別問題。Config の疎通チェックで確かめる |
| Claude のモデル名 | 公開 JSON の `api.model` は `claude-sonnet-5-5` | 同じファイルの `providers` 内の claude の `model` と、本体に埋め込まれた値は `claude-sonnet-4-6` | 公開 JSON をそのまま読んだ場合、Config の初期値には `api.model` の `claude-sonnet-5-5` が入る。`claude-sonnet-4-6` はプロバイダごとの初期値。Chat のモデル欄で別のモデルを選べば、その実行ではそちらが使われる |
| サンプル名 | 操作マニュアルの Sample は library-system と cloud-service。AI 向けの案内文は新図書館システムとクラウドサービスを例にする | New 用のキーは `library` と `homeCare`。完成モデルの一覧は言語別の `index.json` にある | New の初期要望サンプルと、ヘッダーの完成モデルを混同しない |
| イベントの相手の数 | 関係の説明文は「1 つのイベントに複数のアクターが関われる」 | 検証 `event-partner-multiple` は、外部システムとアクターの合計が 2 以上で error にする | 説明文どおりに複数のアクターを付けると、エラー一覧に error が出る。相手ごとにイベントを分ける |
| 条件の説明文 | 条件からバリエーションへの関係と、条件から状態モデルへの関係に、同じ一文の説明が付いている | 説明はどちらも「条件はバリエーションと状態モデルの組合せで出来ている」 | 2 つの関係の違いは説明文からは読めない |
| 表示言語 | AI 向けの案内文は英語が既定のように読める | `rdraai.settings` の既定 `lang` は `ja`。言語メニューはサーバーモードにだけある | Standalone では言語を切り替えられない。既定のままなら日本語で表示される |
| サーバー実装 | 画面には `/api/*` や `.env` などサーバーモードの文言がある | 公開ディレクトリに `package.json`、`server.js`、`README` は無く（404）、ディレクトリ一覧も取得できない（403）。動かせるのは `?client` の静的配信 | 公開 URL だけではサーバーモードを起動できない。定義の保存先が localStorage かサーバーかを混同しない |
| 内部の状態名 | 英語の文言は Undefined、Error、In progress、Done | 内部値は `Undefained`、`Error`、`Define`、`DefineDone`。未定義の綴りは Undefained のまま | 内部値を Undefined で検索しても未定義に一致しない |
| 4 層の中身 | 作者の投稿は、アクティビティと UC が外部環境、境界、システムにまたがると書く | 操作マニュアルの 3D は、外部環境に業務・BUC・アクティビティ、境界に UC・画面・イベント・タイマーを置く。AI 向けの案内文は、境界にアクティビティを含める | 3D の層は操作マニュアルの分け方で見る。要素の所属は資料によって異なる |
| Editor と要求 | 作者の投稿は Editor から要求を開く、と書く | v1128 の Editor メニューに要求の項目は無く、コンテキストの項目がある | 要求は TreeView の表から開く |
| 画面のつながり | アクティビティ図の保存確認は、画面が UC、外部システム、担当アクターのどれにもつながっていない場合に出る | 検証 `screen-unrelated` は、画面が UC と外部システムのどちらにもつながっていない場合に error にする | 担当アクターだけにつないだ画面は、図の保存確認を通っても検証で error になる。画面は UC か外部システムにつなぐ |
| 要求の実現先 | 関係の説明文は、実現先を画面、イベント、UC、条件、バリエーションに限る | 検証が受け付ける型は、アクティビティ、アクター、BUC、業務、条件、コンテキスト、イベント、外部システム、情報、画面、状態モデル、タイマー、UC、バリエーション | 説明文に無い型でも、検証の型エラーにはならない |
| イベントの相手の型 | 関係の説明文は、1 イベントに複数のアクターが付けられると読める | 内部の型コメントは、アクターを配列にしつつ「相手は外部システムと合わせて 1 つ」と書く。検証は合計 2 以上を error にする | 配列に見えるフィールドでも、正しさの判断は検証メッセージに従う |

## トラブルシューティング

| 症状 | 原因 | 対処 |
|---|---|---|
| ページが真っ白、または定義が読み込まれない | URL に `?client` が無い、または ClientBoot が読めていない | `index.html?client` を開き直す。「?client なのに ClientBoot が読み込まれていません」と出たら、スクリプトの取得を確認する |
| 「システムが選ばれていません。System メニューの New、または システムを選択してください。」と出る | 選択中のシステム（`current`）が空 | System メニューの New で作るか、既存のシステムを選ぶ |
| システムを作成できない | 前後の空白を除くと空になる、64 文字超、`.` で始まる、`..` や禁止文字を含む、または同名がある | 禁止文字を除いた 64 文字以内の名前にする。同名なら別名にする |
| 候補に無い名前が赤枠のまま確定できない | つながりの先として、まだ存在しない要素名を入力している | 先にその要素を表で作り、候補から選ぶ |
| アクティビティ図の保存で確認が出る | UC がアクティビティに、イベントが UC につながっていない。または画面がどこにもつながっていない | 確認の対象ごとに相手を 1 つ付けてから保存する |
| 同名の状態を保存できない | 同じ状態モデルの中に同じ名前の状態がある | 名前を分ける |
| 状態モデル図が開かない | コンテキスト図の状態モデルが未保存 | 先にコンテキスト図を保存する |
| イベントや画面に error が出る | イベントの相手が複数、または画面の外部システムが複数 | 相手ごとにイベントを分ける。画面の外部システムは最大 1 つにする |
| AI の疎通チェックが失敗する | 入力欄の空欄、HTTP エラー（キーの誤りなど）、応答形式の不一致、またはプロバイダが CORS でブラウザからの呼び出しを許可していない | 表示された理由を先に読む。HTTP 401 などならキーを確かめ、CORS が原因なら別のプロバイダを選ぶ |
| Config の保存で「model-settings.json に書けませんでした」と出る | Standalone では、配信ファイルへの書き込みに加えて、ブラウザへの保存にも失敗している | この回の変更は保存されていない。ブラウザがこのサイトのデータ保存を許可しているか、保存容量に空きがあるかを確かめて、もう一度保存する |
| 属性を編集できない | AI の実行中、または差分の承認待ち | 実行の終了を待つか、差分を適用または取り消す |
| Editor メニューが開かない | システム未選択、AI の実行中、または差分の承認待ち | システムを選び、実行と差分が終わるまで待つ |
| Sample が開かない | 子ウィンドウが開いている、AI の実行中、または差分の承認待ち | 子ウィンドウを閉じ、実行と差分を終える |
| 差分バーが出ずに AI の変更が入った | Chat 入力欄の上の「自動適用」がオン、または差分バーで「以後は自動適用」を押した | Chat 入力欄の上の「自動適用」のチェックを外す |
| Chat のあと Issue が空になった | 送信のたびに Issue を消す仕様 | Issue に答えたいときは Chat を送る前に答える。質問が欲しくなったら Reconsider で出し直す |
| 英語に切り替えられない | Standalone の etc には言語の項目が無い | 言語の切り替えはサーバーモードでのみ使える。既定は日本語 |

詰まったときは、次の順に確かめます。

1. URL の末尾が `?client` になっているか
2. ヘッダーにシステム名があるか。無ければ New か Sample を使う
3. エラー一覧を error から読む。状態数の warn だけなら完成の妨げにはならない
4. ロック中なら、差分バーと子ウィンドウを先に片付ける
5. AI を使う前に、Config のプロバイダと API キーの保存先を確認する
6. Issue を残したいときは、その前に Chat を送らない

## まとめ

- AgenticRDRA は、RDRA の要素を表・図・AI チャットで組み立て、4 レイヤーの 3D で確かめるブラウザツールです。
- 公開版は `index.html?client` で開く Standalone で、定義と API キーはブラウザの localStorage に残ります。AI を設定しなくても編集できます。
- AI の変更は差分バーで人が適用し、Issue の質問に答えながら定義を埋めていきます。Chat を送ると Issue が消える点に気をつけます。
- 関係の説明文と検証器が食い違う箇所があります。編集したら保存してエラー一覧で違反を直し、error を 0 件にしたうえで、最後にロードマップの「揃った・違反なし」を確かめます。
- 使える AI プロバイダとモデル名は資料ごとに異なります。Config の疎通チェックで実際に確かめてから使います。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

公式

- [RDRA サイトの AgenticRDRA](https://www.rdra.jp/rdraツール/agenticrdra)
- [AgenticRDRA v1128](https://vsa.co.jp/rdratool/agenticrdra/v1128/index.html?client)
- [操作マニュアル](https://vsa.co.jp/rdratool/agenticrdra/v1128/operation-manual.html)
- [関連データ作成方法](https://vsa.co.jp/rdratool/agenticrdra/v1128/relation-data-guide.html)
- [公開 model-settings.json](https://vsa.co.jp/rdratool/agenticrdra/v1128/model-settings.json)
- [日本語サンプル一覧](https://vsa.co.jp/rdratool/agenticrdra/v1128/samples/japanese/index.json)
- [英語サンプル一覧](https://vsa.co.jp/rdratool/agenticrdra/v1128/samples/english/index.json)
- [RDRA ホーム](https://www.rdra.jp/)
- [バリューソース](http://www.vsa.co.jp/)

作者の告知

- [AgenticRDRAを使った要件定義](https://x.com/zenzengood/status/2129430949985394990)
- [公開アナウンス](https://x.com/zenzengood/status/2127213799262527798)
- [定義はブラウザ内に留まるという返信](https://x.com/zenzengood/status/2127672472598372574)

同梱ライブラリ

- [diagram-js](https://github.com/bpmn-io/diagram-js)
- [three.js](https://github.com/mrdoob/three.js)
