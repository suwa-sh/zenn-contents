---
title: "Warp Factory Blueprintsでエージェントの開発フローをfactory.yamlに宣言する方法"
emoji: "🏭"
type: "tech"
topics: ["Warp", "AIAgent", "YAML", "Workflow", "DevOps"]
published: false
---

Warp Factory Blueprint は、AI エージェントの仕事が進む段階、各段階の担当、次へ進む条件、人に確認する箇所を、`factory.yaml` というファイルに宣言する仕組みです。この記事では、課題を受けて計画の承認後に実装し、レビューで変更が必要なら同じプルリクエストを直す流れを主な例にします。2026-12-01 に Warp の Zach Lloyd 氏が[投稿](https://x.com/zachlloydtweets/status/2127823010287563127)で紹介し、同じ時期に公式ドキュメントが公開されました。

この記事では、2026-12-02 時点の公式ドキュメント、`factory.schema.json`、公式の例リポジトリをもとに、Blueprint の構成要素、データ構造、作り方と使い方、運用と計測、そして資料どうしで食い違う点をまとめます。読み終えると、自分のチームの「計画 → 承認 → 実装 → レビュー」の流れを Blueprint として書き、検証して適用するまでの手順と、つまずきやすい箇所がわかります。

![ソフトウェア工場ループの公式図。triage、spec、implement、review、verify、ship、monitor と、spec・code・product の人の確認点を環状に示す。](/images/warp-factory-blueprints_20261202/01_factories-concept-loop.webp)

![記事の全体像](/images/warp-factory-blueprints_20261202/overview.png)
*この記事の全体像。以下、順に解説します。*

## Warp Factory Blueprint とは

Factory Blueprint は、Warp Factories の中で、仕事がどの段階をどの順で進むかを `factory.yaml` に宣言するワークフロー定義です。公式ドキュメントは次のように説明しています。

- **ステージ**（stage）: 仕事の 1 段階です。手順と、担当するワーカーを持ちます。
- **遷移**（transition）: ステージの完了後にどこへ進むかの条件です。
- **ゲート**（gate）: 人の回答を待つ確認点です。

前提となる Warp Factories は、リポジトリ、ワーカー、自動化を定義ファイルでつなぐ開発ワークフローの基盤です。用語を先に定義しておきます。

| 用語 | 意味 |
|---|---|
| ワーカー | モデル、ハーネス、実行マシン、共有の指示をまとめたエージェントの定義 |
| フォーマン | 工場の窓口になる最上位のワーカー。Slack や Linear などの依頼元と会話し、Blueprint の遷移に沿って仕事を進める |
| ハーネス | エージェントを動かす実行ランタイム。Warp Agent、Claude Code、Codex、Pi から選ぶ |
| ラン | 1 つのワーカーの 1 回の実行 |
| ワークアイテム | 1 件の依頼。取り込みから引き渡しまで同じ識別子を保つ |
| スコープ | Blueprint の最上位、または 1 つのグループ（入れ子のステージのまとまり）の範囲。最上位は `blueprint.worker`（通常はフォーマン）、グループはそのグループの `worker` が担当する |
| 調整役 | そのスコープを担当するワーカー。遷移の条件を読んで次のステージを選び、別ワーカーのステージを子ランとして委譲する |

Blueprint の手順は、ワーカーのプロンプトに書いたステージ一覧より優先されます。課題、サポート依頼、プルリクエスト、Factory MCP のタスクが入口になり、実行そのものは Warp ホストまたは管理されたセルフホスト上のクラウドエージェントランです。

公式は Blueprint を、プロンプトとスキルだけに流れを散らす方式と、Zapier 型の機械的なトリガーのあいだに置く「宣言できる流れ」と位置づけています。遷移の条件は、ルールエンジンが評価する論理式ではありません。調整役のワーカーが散文の条件を読み、先に一致したものを選びます。

関連する公式資産は次のとおりです。

| 資産 | 役割 |
|---|---|
| `docs.warp.dev` の Factories ドキュメント | ステージ、遷移、ゲート、適用、計測の手順 |
| `factory.schema.json` `v1alpha1` | `factory.yaml` の機械可読な制約 |
| `warpdotdev/warp-factory-examples` | 定義ファイルの例。手順が固定するコミットと `main` は世代が違う |
| `warpdotdev/docs` | ドキュメントの MDX 正本。ライセンスは MIT |

## 特徴

- 流れの単位はステージです。ステージ名は仕事の名前（`implement`、`review`）であり、モデル名ではありません。
- 実行単位はワーカーです。モデル、ハーネス、ランナー、ツール、ステージ横断の指示はワーカー定義に置きます。
- ステージの `worker` がそのスコープのワーカーと一致すると、同じ会話で続きます。一致しないステージは子ランとして委譲されます。
- 遷移の `to` は、無条件のステージ名か、`stage` と `when` を持つ順序付きリストです。先に一致した条件が選ばれます。
- ゲートはステージを一時停止し、人の回答が `outputs` を満たすまで次へ進みません。
- ステージの `inputs` と `outputs` は型付きスキーマではなく、散文の契約です。
- リーフステージ（入れ子を持たない末端のステージ）は `prompt` を持ちます。関連する仕事は、`start` と `stages` を持つグループとして入れ子にできます。
- アドホックなサブエージェントは `spawnableBy` で別に許可します。ステージ割り当てとは独立で、Blueprint の進行、ゲート操作、ワークアイテムの完了はできません。
- 定義の変更は、適用後に始まる新しいランに効きます。進行中のランは開始時の Blueprint を保持します。
- 計測は Dashboard（活動とコストの画面）、Scorer（ランの結果を合否で採点する定義）、ベンチマーク（同じタスクで設定を比べる機能）、Self-improvement（採点の失敗から修正を提案する仕組み）に分かれます。ベンチマークはエージェント、ステージ、タスク全体の 3 対象を選べます。

似た流れの置き方と比べると次のとおりです。

| 比較項目 | Factory Blueprint | ワーカープロンプトだけの流れ | 機械的な自動化 |
|---|---|---|---|
| 実行方式 | フォーマンが宣言されたステージへ仕事を渡す | フォーマンの手順文が委譲先を選ぶ | イベントが決まったアクションを起動する |
| 遷移の判定 | 散文条件を先着順に評価する | プロンプトの節に分散する | フィルタとアクションの対応 |
| 人の関与 | 名前付きゲートで質問と回答の語彙を固定する | プロンプト中の確認文に依存する | 承認ステップを別アクションとして置く |
| 測定 | 指定したステージだけを対象にしたベンチマーク | プロンプト全体のランとして見える | ジョブの成功失敗として見える |

向いている場面は次のとおりです。

| 場面 | 向く理由 |
|---|---|
| 課題からプルリクエストまでの定常手順 | 計画の要否、独立レビュー、差し戻しを遷移として残せる |
| データベース変更など条件付きの人の確認 | 変更作業をするリーフステージにゲートを置けば、`when` を作業中と完了時に評価できる |
| 手順の見直しをチームでレビューしたい | `factory.yaml` がバージョン管理の対象になる |
| 小さい修正を計画ステージから外したい | 入口の条件リストで、定義済みの依頼を実装へ直接入れられる |
| ハーネスやモデルの比較 | ベンチマークの対象を 1 ステージに絞れる |

## 構造

### システムコンテキスト図

工場の外側にいる人とシステムの関係です。

```mermaid
flowchart LR
  requester["依頼者"]
  source["取り込み元"]
  factory["Factory"]
  forge["コードホスト"]
  infer["推論プロバイダ"]
  requester --> source
  source --> factory
  factory --> forge
  factory --> infer
  factory --> requester
```

| 要素名 | 説明 |
|---|---|
| 依頼者 | ゲートへの回答、仕様の承認、マージの判断を行う人 |
| 取り込み元 | Slack、Linear、Jira、GitHub、GitLab、Azure DevOps、Webhook、Factory MCP、Web アプリの New Chat |
| Factory | 製品としての Warp Factories。Blueprint、ワーカー、自動化、ラン、ダッシュボードをホストする |
| コードホスト | リポジトリ、課題、プルリクエスト、定義ファイル用リポジトリ |
| 推論プロバイダ | ハーネスが使うモデルの課金先。Warp ホストモデルは共有残高 |

### コンテナ図

工場の中の主要な部品です。

```mermaid
flowchart TB
  intake["Automation"]
  foreman["Worker FOREMAN"]
  blueprint["Blueprint"]
  workers["Run"]
  define["定義ファイル"]
  measure["計測"]
  intake --> foreman
  foreman --> blueprint
  blueprint --> workers
  define --> blueprint
  define --> workers
  workers --> measure
  measure --> define
```

| 要素名 | 説明 |
|---|---|
| Automation | 自動化のフィルタ、直接依頼、`stage` 指定の自動化 |
| Worker FOREMAN | 最上位スコープのワーカー。会話の窓口であり、自分に割り当てたステージを実行する |
| Blueprint | `factory.yaml` の `blueprint`。ステージ、遷移、ゲート |
| Run | 1 ワーカーの 1 実行。同じワーカーのステージは同じ会話、別ワーカーは子ラン |
| 定義ファイル | `factory.yaml` と、ワーカー、自動化、ランナー、スキル、Scorer |
| 計測 | Dashboard、Scorer、ベンチマーク、Self-improvement の提案プルリクエスト |

計測の結果が定義ファイルへ戻る矢印が、工場を改善するループです。公式図ではワークアイテムの流れを次のように示しています。

![ワークアイテムの流れ。取り込み、フォーマンとステージワーカー、人への引き渡し、定義、実行基盤、ダッシュボード、計測ループをつなぐ公式図。](/images/warp-factory-blueprints_20261202/02_factories-work-item-flow.webp)

### コンポーネント図

`factory.yaml` の中身を部品に分けると次のようになります。

```mermaid
flowchart TB
  yaml["factory.yaml"]
  start["blueprint.start"]
  stages["blueprint.stages"]
  leaf["Stage leaf"]
  group["Stage group"]
  gate["Gate"]
  edge["Transition"]
  wfile["WorkerDef"]
  harness["harness または model"]
  runner["runner"]
  yaml --> start
  yaml --> stages
  stages --> leaf
  stages --> group
  leaf --> gate
  group --> gate
  leaf --> edge
  group --> edge
  leaf --> wfile
  group --> wfile
  wfile --> harness
  wfile --> runner
```

| 要素名 | 説明 |
|---|---|
| factory.yaml | スキーマ版、工場名、Blueprint、リポジトリ、既定ワーカー設定 |
| blueprint.start | 入口。`to` は単一ステージか、条件付きリスト。入口の行き先に `end` は使えない |
| blueprint.stages | ステージ名から定義への写像。名前は Blueprint 全体で一意 |
| Stage leaf | `prompt`、`worker`、`to` を持つ仕事。`gates` は任意 |
| Stage group | `start`、`stages`、`worker`、`to` が必須。`prompt` と `params` は置かない。`gates` は任意 |
| Gate | 人への質問。`prompt` と `outputs` が必須。`when` は任意。リーフとグループの両方に置ける |
| Transition | 兄弟ステージまたは `end` へのエッジ。無条件ならスカラー、条件付きなら `stage` と `when` のリスト |
| WorkerDef | ワーカーの共有指示と実行設定。複数ステージが同じディレクトリ名を指せる。1 定義内で `workers/` と `agents/` は共存しない |
| インライン実行 | ステージの `worker` がそのスコープのワーカーと一致すると、同じ会話で続く |
| 子ラン | 一致しないとき、スコープのワーカーが子ランとして委譲する。`spawnableBy` のアドホック起動とは別 |
| harness または model | 実行ランタイム。ステージではなく WorkerDef にある。`model` は Warp Agent ハーネスの短縮形で、`harness` と排他 |
| runner | 実行マシン。Linux ランナーは `platform.linux.dockerImage` を持つ |

公式ドキュメントが示す、課題からプルリクエストまでの典型的な通り道です。ステージ名の必須リストではなく、説明用のラベルです。

```mermaid
flowchart LR
  intake["Intake"] --> foreman["Foreman"]
  foreman --> triage["Triage"]
  triage --> decision{"Plan needed"}
  decision -->|Yes| planning["plan"]
  decision -->|No| building["implement"]
  planning --> approval["Human review"]
  approval --> building
  building --> reviewing["review"]
  reviewing --> revision{"Revision needed"}
  revision -->|Yes| building
  revision -->|No| handoff["Human handoff"]
  handoff --> complete["Complete"]
```

| 要素名 | 説明 |
|---|---|
| Intake | 接続済み連携、自動化、直接ラン、Factory MCP |
| Triage | 原因、再現、範囲を調べる段階。依頼が既に範囲を示していれば遷移で省略できる |
| plan | 公式図の Planning に対応する説明用ラベル。後述の最小例ではキー名を `plan` にしている |
| implement | 公式図の Building に対応する説明用ラベル。演習用の例にも `implement` がある |
| review | 公式図の Reviewing に対応する説明用ラベル。演習用の例にも `review` がある |
| Human handoff | 結果と証拠の提示。マージするかはチームの判断 |
| Complete | 既定では、マージ通知か着地した旨の確認のあと、フォーマンが完了にする |

## データ

図の名前と情報モデルの対応です。

| 図の名前 | 情報モデル |
|---|---|
| Factory | `Factory`。コンテキスト図のノード名 |
| Worker FOREMAN | `WorkerDef`。`workerRole` は `FOREMAN` |
| 定義ファイル | `factory.yaml` を根とする定義ツリー。独立したクラスは置かない |
| 計測 | Dashboard、Scorer、ベンチマーク、Self-improvement。クラスにはしない |
| Run | `Run`。`run_id` を持つ |
| Automation | `Automation` |
| Stage leaf / Stage group | `Stage` の形。最小例のキーは `plan`。演習用の例のキーは `intake`、`triage`、`spec`、`implement`、`review`、`handoff`、`completion` |
| Gate | `Gate` |
| Transition | `Transition`。スカラーの `to` か、`stage` と `when` のリスト |
| WorkerDef | `workers/<name>/worker.md` または既存の `agents/<name>/agent.md` |
| WorkItem | 概念モデルと情報モデルの両方に現れる。`factory.yaml` に型付きのフィールドは無い |

### 概念モデル

```mermaid
flowchart TB
  subgraph factoryBox["Factory"]
    blueprintNode["Blueprint"]
    workerNode["WorkerDef"]
    automationNode["Automation"]
  end
  subgraph blueprintBox["Blueprint"]
    stageNode["Stage"]
  end
  subgraph stageBox["Stage"]
    gateNode["Gate"]
    transitionNode["Transition"]
  end
  workItem["WorkItem"]
  runNode["Run"]
  factoryBox --> blueprintBox
  workerNode --> runNode
  stageNode --> runNode
  automationNode --> workItem
  workItem --> stageNode
  gateNode --> workItem
  transitionNode --> stageNode
```

| 要素名 | 説明 |
|---|---|
| Factory | 1 つの製品境界に対する工場。リポジトリ群と定義ツリーを持つ |
| Blueprint | その工場の宣言された流れ。省略するとフォーマンプロンプトの流れが残る |
| WorkerDef | ディレクトリ名で識別するエージェント。複数ステージに割り当てできる |
| Automation | イベントやスケジュールから仕事を始める定義 |
| Stage | いま行う仕事。リーフ、グループ、`extends` のいずれか 1 つ |
| Gate | ステージにぶら下がる人への質問 |
| Transition | ステージ完了後の行き先 |
| WorkItem | 依頼の同一性。複数ランにまたがる |
| Run | 1 ワーカーの 1 実行。子ランを持ち得る |

### 情報モデル

```mermaid
classDiagram
  class Factory {
    string schemaVersion
    string name
    string alias
    string description
    string credentialStrategy
  }
  class Blueprint {
    string worker
    string extendsRef
  }
  class Stage {
    string name
    string displayName
    string worker
    string inputs
    string outputs
    string prompt
  }
  class Gate {
    string name
    string when
    string prompt
    string outputs
  }
  class Transition {
    string stage
    string when
  }
  class WorkerDef {
    string directoryName
    string workerRole
    string model
    string harnessType
    string harnessModel
    string runner
    list spawnableBy
  }
  class Automation {
    string directoryName
    string worker
    string stage
    bool enabled
  }
  class WorkItem {
    string identity
  }
  class Run {
    string runId
  }
  Factory "1" --> "0..1" Blueprint
  Factory "1" --> "many" WorkerDef
  Factory "1" --> "many" Automation
  Blueprint "1" --> "many" Stage
  Stage "1" --> "0..*" Gate
  Stage "1" --> "many" Transition
  Stage "0..*" --> "0..1" WorkerDef
  WorkItem "1" --> "many" Run
  Automation "1" --> "many" WorkItem
```

| 要素名 | 説明 |
|---|---|
| Factory.schemaVersion | 新規ファイルは `v1alpha1` を書く。`v1alpha2` は既存定義のための互換エイリアスとしてスキーマ一覧に残っているもの |
| Factory.alias | メンション用ハンドル。作成後は変更できない。最大 60 文字 |
| Factory.credentialStrategy | `EXECUTOR` または `CREATOR`。`CREATOR` は有料プラン。未設定の初期値は `EXECUTOR`。キーを省略すると保存済みの値を残す |
| Blueprint.worker | ルートスコープを駆動するワーカー。`workerRole` が `FOREMAN` のワーカー |
| Blueprint.extendsRef | スキーマ上の `extends`。利用者向けのフィールド表には手順が無い。`worker` と同時には置けない（注意点を参照） |
| Stage.name | 写像のキー。`/` を含まない。`start`、`end`、`foreman` は予約語 |
| Stage.prompt | リーフの手順。非空文字列か、定義ルート相対の `prompt.file` だけを持つオブジェクト。`promptFile` というキーは無い |
| Stage.worker | リーフとグループで必須。`extends` のステージでは禁止なので、WorkerDef への関連は 0 または 1 |
| Gate.when | 省略するとステージの作業完了時に開く。指定すると、リーフでは作業中と完了時に評価する。委譲したグループでは、結果が戻ったあとに委譲元が確認する |
| Gate.outputs | 受け入れ可能な回答の集合。満たさない返信ではゲートは開いたまま |
| Transition | `to` は非空文字列か、`stage` と `when` を両方必須とするオブジェクトの配列。リストの要素にスカラーは混ぜない |
| WorkItem.identity | 依頼の同一性。`factory.yaml` の型付きフィールドではない |
| Run.runId | `GET /agent/runs` が返す `run_id` |
| WorkerDef.workerRole | 現行名。既存ファイルの `agentType` はエイリアス。同一オブジェクトで両方は置かない |
| WorkerDef.model | Warp Agent ハーネスの短縮形。`harness` と同時に置かない |
| WorkerDef.harnessType | 利用ガイドが案内するのは `oz`、`claude`、`codex`、`pi`。`claude-code` は Claude Code のエイリアス。公開スキーマは `gemini` も列挙するが、実行できるかは未確認 |
| Automation.stage | 名前付きステージへフォーマン経由で入る。`worker` や `agent` と同時に置かない |

スキーマはステージに 3 つの形のどれか 1 つを求めます。3 つ目の「継承参照」（`extends`。別の Blueprint 定義を参照して使う形）は作者向けの制約で、利用者向けの手順はまだありません。

| 形 | 必須 | 同時に置けないもの |
|---|---|---|
| リーフ | `prompt` と `worker` と `to` | `stages`、`start`、`extends` |
| グループ | `start` と `stages` と `worker` と `to` | `prompt`、`extends`、`params` |
| 継承参照 | `extends` と `to` | `worker`、`prompt`、`start`、`stages` |

ゲートのフィールドです。

| フィールド | 必須 | 説明 |
|---|---|---|
| prompt | はい | 何を決めさせ、判断材料を何として渡すか |
| outputs | はい | 遷移が参照する回答の語彙 |
| when | いいえ | 散文の条件。コード式ではない |

`loopIn` は `gates` の旧名です。スキーマは読み取り用エイリアスとして受け付けますが、新しいファイルでは `gates` を書きます。書き換え時には `gates` が出力されます。

## 構築方法

### 前提

- Warp アカウントと Warp チームへの所属が必要です。
- 工場を作れるのは、チームまたはワークスペースの管理者か、チームレベルの Factories Editor です。
- 既存工場の設定を変えられるのは、その工場の Editor または Admin です。
- ランはチームの共有使用量を消費します。個人枠ではありません。
- 対象リポジトリへのコードホスト接続が必要です。セットアップ画面の選択肢は GitHub、GitLab、Azure DevOps です。
- 定義を手元で検証するマシンには、Python 3 と Warp の検証サービスへのネットワーク接続が必要です。

### ウィザードでファクトリを作る

Web アプリは `https://platform.warp.dev` です。

- サイドバーの Factories 横の **+** から作成します。
- コードホストと組織、リポジトリを選び、工場名を入れます。工場名がフォーマンのハンドルの初期値になります。
- セットアップ中に既定の Blueprint を確認します。モデルとツールはワーカー設定で変えます。
- Slack と課題トラッカーは、その場でも、あとから Connect your factory でも接続できます。
- GitHub と GitLab では、Factory MCP に接続したエージェントがセットアップを実行することもできます。Azure DevOps は Web アプリの手順で作ります。
- エージェントが作成を終えても、既に開いているセットアップ画面は自動では切り替わりません。ページを再読み込みします。

クイックスタートが示す最初の依頼の例です。1 ファイルの変更に収まる依頼にしています。

```text
Add a "Local development" section to README.md that summarizes the setup
steps from CONTRIBUTING.md. Keep the change to that one file, run the
repo's lint check, and open a pull request.
```

### 定義ファイルの置き場所

定義は `factory.yaml` を根とする YAML と Markdown のツリーです。Warp 管理のストレージか、有料プランならチームが持つ GitHub リポジトリに置きます。

新規の Blueprint 工場は `workers/<name>/worker.md` を使います。既存の定義は `agents/<name>/agent.md` のままで構いません。ただし 1 つの定義で `agents/` と `workers/` は併用できません。

```text
factory.yaml
workers/foreman/worker.md
workers/implementer/worker.md
automations/labeled-issue/automation.md
runners/linux-build.yaml
skills/repository-conventions/SKILL.md
```

既存ツリーを維持する場合の形です。

```text
factory.yaml
agents/foreman/agent.md
agents/implementer/agent.md
```

リソース名はパスで決まります。ワーカー名はディレクトリ名、ランナー名はファイル名です。

### スキーマをエディタに紐づける

スキーマ一覧の `current_version` は、2026-12-02 時点で `v1alpha1` です。同じ応答に `v1alpha2` も含まれています。`factory.yaml` の先頭に次の行を書くと、YAML 言語サーバが補完と検証を行います。

```yaml
# yaml-language-server: $schema=https://app.warp.dev/api/v1/factory-files/schemas/v1alpha1/factory.schema.json
schemaVersion: v1alpha1
name: payments-factory
```

この設定が効くのは `factory.yaml` だけです。ワーカーや自動化の Markdown のフロントマターは検証されないので、次の検証コマンドを使います。

### ローカル検証

`warp-factory-examples` の検証スクリプトは、定義ルートを Warp の検証サービスへ送ります。ログインは不要です。ドキュメントは「ルーター、ベンチマーク、Webhook、スキルは送らない」と説明していますが、固定コミット `484a8b4` のスクリプトの実装では、`benchmarks/` の `suite.yaml` とタスク、`webhooks/*.yaml`、スキル参照用の YAML も送ります。送らないのは `SKILL.md` などのスキル本文と、`routers/` です。

また、この固定コミットのスクリプトはワーカー定義として `agents/` だけを走査し、`workers/` を集めません。`workers/` で新規作成した定義をこのスクリプトで検証すると、存在するフォーマンが未定義として扱われます。`workers/` の定義は、`workers/` に対応した後続のコミット（[`e37a1a9`](https://github.com/warpdotdev/warp-factory-examples/commit/e37a1a93b5717666e5e4b6c45020698237320627) 以降）のスクリプトで検証します。以降の演習は `agents/` ツリーなので、固定コミットのスクリプトで検証できます。

同じ理由で、固定コミットのスクリプトは `prompts/` などに置いた `prompt.file` の参照先も送りません。参照先を正しく置いた定義でも、ファイルが存在しないという参照エラーになります。このスクリプトで検証する定義では `prompt` をインラインで書き、外部ファイルを使う定義は定義リポジトリのプルリクエストチェック（`warp/factory-config`）で検証します。

```bash
python3 scripts/validate_factory_files.py FACTORY_ROOT
```

課題からプルリクエストまでの演習ガイドでは、送信先のサーバを明示しています。

```bash
python3 blueprint-source/scripts/validate_factory_files.py blueprint-definition --server-root https://app.warp.dev
```

終了コードの意味はガイドで固定されています。

| 終了コード | 意味 |
|---|---|
| 0 | 検証を通過した。適用へ進める |
| 1 | 診断が返った。指摘されたファイルと行を直す |
| 2 | 検証が走っていない。Python、ネットワーク、サービスへの到達を戻して再実行する |

終了コード 0 で確認できるのは、構造と、送ったファイルどうしの参照です。ランナー参照、チームのシークレット、権限は見ないため、それらは適用時のチェックで確認されます。散文の条件がすべての結果を覆っているかも見ません。

GitHub 上の定義は、本番ブランチ向けプルリクエストで `warp/factory-config` チェックが走ります。`github.factoryConfigChecks` を `main` にすると本番ブランチ向けだけ、`all` にすると任意のブランチ向けで走ります。検証に失敗すると、直前の有効な定義が残ります。

### 演習用リポジトリのピン

公式ガイド「Running an issue-to-PR blueprint」は、例のコピー元をコミット `484a8b431d79407a4623b57503be1dd983080cf5`（2026-11-19）に固定しています。作業用フォークの開始コミットは `76f0f06f59a3c3d5fc29eb7699fe281073fa58c1` です。

```bash
git clone \
  https://github.com/YOUR_GITHUB_USER/warp-factory-examples.git \
  blueprint-work
cd blueprint-work
git switch -c blueprint-demo 76f0f06f59a3c3d5fc29eb7699fe281073fa58c1
git push -u origin blueprint-demo
```

定義側は作業フォークの外で、ガイドと同じコマンドで用意します。`DEFINITION_REPO_URL` は空の定義リポジトリです。Warp の GitHub App は、作業用フォーク（課題の読み取り、ラベルとコメントの更新、ブランチの push、PR の作成に使う）と定義リポジトリ（設定を読み込んで工場へ同期するのに使う）の両方にアクセスできるようにしておきます。

```bash
git clone https://github.com/warpdotdev/warp-factory-examples.git blueprint-source
git -C blueprint-source checkout --detach 484a8b431d79407a4623b57503be1dd983080cf5
git clone DEFINITION_REPO_URL blueprint-definition
cp -R blueprint-source/examples/sdlc-issue-to-pr/. blueprint-definition/
```

コピー元の例は iOS ビルドや Slack・Linear 連携まで含むため、GitHub だけの最小構成に削ります。コピーの直後、検証より前に定義を編集します。

- 演習用の工場を新しく作る場合は、`factory.yaml` の `alias` を `blueprint-demo` にします。既存の工場を再利用する場合、エイリアスは作成後に変えられないので、既存のエイリアスを定義、次の 2 つの自動化のフィルタ、課題に付けるラベルにそろえて使います。どちらの場合も、作業リポジトリをフォークに替えます。
- `automations/github-mention-assign/` と `automations/github-pr-closed-or-merged/` のリポジトリフィルタも同じフォークにし、`factory:Acme` を `factory:<使う工場のエイリアス>`（新規作成なら `factory:blueprint-demo`）にします。作業ブランチ名と PR の base は、既存工場を使う場合も `blueprint-demo` のままです。
- iOS 拡張はまとめて外します。対象はリポジトリ、`agents/mobile-build/`、`runners/macos-build.yaml`、`mobile-build` ステージです。intake、triage、spec、review、handoff の mobile 専用の遷移も外し、残る入力、出力、プロンプト、実装ワーカー、クローズ自動化から mobile の記述を消します。`implement.to` は `review` にします。mobile 以外の承認、差し戻し、完了の遷移は残します。
- 連携は GitHub だけにします。Slack と Linear の integration 宣言と、`automations/slack-app-mentions/`、`automations/slack-dms/`、`automations/linear-agent-sessions/` を外します。工場の説明とフォーマンの連絡文は、元の GitHub 課題への返信に合わせます。
- `runners/linux-build.yaml` と `runners/linux-standard.yaml` の `platform.linux.dockerImage` は `python:3.12-bookworm` にします。Go の `setupCommands` は `runners/linux-build.yaml` から外します。
- `skills/repository-conventions/SKILL.md` に、フォーク名、PR の base を `blueprint-demo` にすること、handoff まで下書きのままにすることを書きます。`agents/implementer/skills/testing-standards/SKILL.md` には `python3 scripts/check_conventions.py` と、検証結果を正直に報告する指示を書きます。モデル、ワーカー割り当て、Scorer は変えません。

編集のあとで検証します。

```bash
python3 blueprint-source/scripts/validate_factory_files.py blueprint-definition --server-root https://app.warp.dev
```

- 終了コード 0 のあとだけ commit して push します。終了コード 2 は未実行であり、成功ではありません。
- 使い捨ての工場を GitHub バックで接続します。既にある工場なら定義を更新し、工場を重複して作りません。
- 同期が成功したら、適用された定義とその commit を比べます。定義リポジトリへの commit だけでは適用になりません。
- フォークでは Issues を有効にし、既定ブランチを `blueprint-demo` にします。

次の 2 つのメッセージは、利用方法の「課題から PR までの演習」で最初の依頼を送ったあと、改訂が必要なときだけ使う任意の操作です。セットアップの直後に送るものではありません。

承認前に仕様を改訂させるときは、元の課題の会話で次を送ります。文自体が `@warp` で始まります。実装は止まったまま、改訂した仕様が新しい `spec-review` を求めます。

```text
@warp Add the exact validator command to the spec acceptance criteria.
```

実装後に同じプルリクエストを改訂させるときは、元の課題に戻り、`@warp` に続けて次を送ります。既存のプルリクエストが改訂され、独立レビューがもう一度付きます。

```text
Revise the same pull request to explain that validation needs network
access. Keep implementation in README.md, retain only the committed spec
as the other file, and rerun the convention check. Do not merge.
```

`main` ブランチの同名ディレクトリは内容が違います。詳しくは注意点で説明します。

## 利用方法

### ステージを宣言する

Blueprint を足すときは、既存の `schemaVersion` と工場設定を残します。次の公式の断片は、計画の承認後に実装へ進む最小形です。

```yaml
schemaVersion: v1alpha1
blueprint:
  worker: foreman
  start:
    to: plan
  stages:
    plan:
      worker: foreman
      inputs: The request and repository context.
      outputs: A plan and the plan-review answer.
      prompt: Propose a short plan. Do not edit code.
      gates:
        plan-review:
          prompt: Approve this plan or request changes.
          outputs: Approval, or requested changes to the plan.
      to:
        - stage: plan
          when: The plan-review answer requests changes.
        - stage: implement
          when: The plan-review answer approves the plan.
    implement:
      worker: implementer
      inputs: The approved plan.
      outputs: A draft PR and verification results.
      prompt: Implement the plan, run checks, and return a draft PR. Do not merge.
      to: end
```

`plan` ステージはフォーマン自身が担当するので同じ会話で続き、`implement` は別のワーカー `implementer` の子ランとして委譲されます。

リーフステージのフィールドです。

| フィールド | 要否 | 役割 |
|---|---|---|
| worker | 必須 | 宣言済みワーカーのディレクトリ名 |
| prompt | リーフで必須 | そのステージの手順 |
| to | 必須 | 次ステージまたは `end` |
| inputs | 任意 | 調整役が文脈から束ねる材料の散文 |
| outputs | 任意 | 次の条件が読む結果の散文 |
| gates | 任意 | 名前からゲートへの写像 |

実装と独立レビューを分けるときのステージです。

```yaml
implement:
  worker: implementer
  inputs: The approved plan and repository context.
  prompt: |
    Implement the approved plan on the existing branch and PR, if any.
    Run the repository checks and report failures honestly. Do not merge.
  outputs: The PR URL, head commit, changed files, and check results.
  to: review
review:
  worker: reviewer
  inputs: The PR URL, head commit, approved plan, and check results.
  prompt: |
    Review the diff against the plan and repository conventions.
    Check the reported evidence. Return findings; do not edit or merge.
  outputs: Findings with locations, or acceptance of the reviewed head.
  to: end
```

同じワーカーを複数のステージに使えます。ステージ自身は次に何をするかを決めず、次の行き先は `to` が決めます。

### 入口と遷移を書く

入口が 1 つならスカラーで書きます。

```yaml
start:
  to: plan
```

入口が複数あるときは、具体的な条件を先に置きます。

```yaml
start:
  to:
    - stage: docs
      when: The request is fully defined and changes only documentation.
    - stage: triage
      when: The cause or scope of the reported problem needs investigation.
    - stage: implement
      when: The request is fully defined and needs a code change.
```

レビューから実装へ差し戻す条件です。

```yaml
to:
  - stage: implement
    when: Review found actionable changes for implementation.
  - stage: end
    when: Review accepted the current PR head with no changes required.
```

- 条件は、依頼の内容、ステージの出力、名前付きゲートの回答を参照できます。
- リストの各要素には `when` が必要です。無条件の 1 本は `to: review` のようにスカラーにします。
- `blueprint.start.to` の行き先は、そのスコープのステージだけです。入口に `end` は指定できません。エディタの JSON Schema 検証は通る場合がありますが、Warp の検証サービスは参照エラー（`FF_INVALID_REFERENCE`）を返します。`end` を使えるのはステージの `to` です。
- ステージの行き先は、同じスコープの兄弟ステージか `end` です。グループ内の `end` は包む側へ出力を返すだけで、ワークアイテム全体は終わらせません。
- 宣言の順番は実行の順番ではありません。
- どの条件にも合わないとき、調整役は足りない決定を人に尋ねます。
- 既存の仕事へのフォローアップは、関係するステージを再開します。入口から最初にやり直すわけではありません。
- 差し戻しは新しいプルリクエストを開く意味ではありません。実装ステージの入力とプロンプトに、既存のブランチとプルリクエストを残します。

ピンされたコミットの `examples/blueprint-linear` は、同じフォーマンが `extract` のあと `handoff` へ進み、`end` で終わる 2 ステージの例です。リポジトリ一覧は空です。

### ゲートを置く

計画承認のゲートは、計画を作るステージに置きます。

```yaml
gates:
  plan-review:
    prompt: Review the plan. Approve it or describe the changes you want.
    outputs: Approval of this plan, or requested changes to it.
```

作業の内容によって必要になる質問には `when` を足します。

```yaml
migration-review:
  when: The proposed change adds or alters a database migration.
  prompt: Ask the service owner to review the migration and its rollout plan.
  outputs: Approval, requested changes, or a decision not to proceed.
```

- `when` が無いゲートは、ステージの作業が終わったあとに開きます。
- リーフでは、仕事をしているワーカーが条件を見ます。委譲したグループのゲートは、グループの結果が戻ったあとに委譲元が確認します。
- 複数のゲートが同時に開いたら、まとめて尋ねます。開いている質問がすべて回答されるまで、ステージは終わりません。
- 回答はフォーマンとの元の会話で行います。
- 「変更してほしい」という回答はゲートを満たしますが、実装を承認する遷移には乗りません。
- 関係のない返信や問い返しは、計画の承認になりません。改訂した計画には新しい回答が必要です。
- ゲートはマージ権限を与えません。承認とマージを決めるのは、ブランチ保護とリポジトリ権限です。

### ワーカーとハーネスを分ける

ステージに書くのは手順です。モデルとハーネスはワーカーファイルに書きます。

次の YAML は、ピンされたコミットの `examples/multi-harness/agents/implementer/agent.md` のフロントマターから、`runner` と `harness` を抜粋したものです（`description` と `agentType` は省略しています）。Claude Code ハーネスで Opus を使い、API キーをマネージドシークレットから読む設定です。演習の SDLC 定義には混ぜません。

```yaml
runner: linux-arm64
harness:
  type: claude
  model: opus
  auth:
    source: managedSecret
    secretName: ANTHROPIC_API_KEY
```

- 利用ガイドが案内する `harness.type` は `oz`、`claude`、`codex`、`pi` です。`oz` が Warp Agent です。定義ファイルでは `claude-code` も Claude Code のエイリアスとして受け付けます。公開スキーマは `gemini` も列挙していますが、実行できるプランや環境は確認できていません。
- ハーネス内の `model` は、そのハーネスでのモデル名です。Warp Agent のモデル ID とは別物です。
- `workerDefaults` は `model` か `harness` のどちらか一方を持ちます。既存ファイルの `agentDefaults` は別名で、両方は置けません。
- 第三者ハーネスは Scale と Enterprise プランに含まれます。既存の有料プランでの扱いはプランとチーム設定によります。チーム管理者はハーネスを無効にできます。
- Claude Code、Codex、Pi でチームが持つ認証情報はマネージドシークレットに置きます。セルフホストでは `auth.source: workerEnvironment` も使えます。`oz` には `auth` を置きません。ChatGPT、Claude.ai、ローカルの Codex のサブスクリプションログインは、工場のハーネスの資格情報には使えません。
- 推論プロバイダの請求は、そのプロバイダのアカウントに行きます。Warp はホスト計算とプラットフォーム使用量を別に課金します。外部推論のコストは、Warp のコスト要約にすべてが載るわけではありません。

アドホックな調査役を呼べるワーカーの許可は、ステージ割り当てとは別に書きます。

```markdown
---
spawnableBy:
  - implementer
---

Research the assigned question and return findings to your parent.
```

Blueprint がある定義で、デプロイがアドホックサブエージェントを有効にしていない場合、検証は `spawnableBy` を拒否します。有効なデプロイでは、フィールドを省略するか `[]` にすると、フォーマンを含む誰にもアドホック起動を許可しません。空リストにしても、Blueprint のステージ委譲は止まりません。

### 自動化からステージへ入れる

イベントを通常の入口ではなく名前付きステージへ入れるときは、自動化に `stage` を書きます。`worker`、`agent`、実行の上書きとは併用しません。

公式が示す、フォーマンへ渡す自動化です。

```markdown
---
agent: foreman
triggers:
  - provider: github
    event: issue_labeled
    filter:
      repos: [acme/payments-service]
      labels: [factory-ready]
---

Review the labeled issue and decide the next required stage. Return
unresolved product questions to a human.
```

フィールド表が定義するステージ入口の形は、`agent` を `stage` に置き換えます。フィルタは残します。`repos` や `labels` を省くと制限が無くなり、対象範囲が広がっても検証エラーにはなりません。

```markdown
---
stage: triage
triggers:
  - provider: github
    event: issue_labeled
    filter:
      repos: [acme/payments-service]
      labels: [factory-ready]
---
```

ドキュメントによると、自動化の本文はイベントの文脈だけに限り、手順とワーカー設定はステージ側に置きます。既存の仕事へのフォローアップは、そのタスクが選んだ Blueprint を使い続けます。

### 課題から PR までの演習

演習でコピーした定義のステージキーは、`mobile-build` を外したあと `intake`、`triage`、`spec`、`implement`、`review`、`handoff`、`completion` の 7 つです。`handoff` でマージまたはクローズの報告を受けると `completion` へ進み、マージされずに閉じた場合は `handoff` へ戻ります。ゲートは 3 つあり、通常の演習で人が回答するのは次の 2 つです。

| ゲート | 置かれる段階 | 人が答えること |
|---|---|---|
| `spec-review` | `spec`（仕様をコミットする段階） | 現在の仕様リビジョンを承認するか、改訂を求めるか、作業をキャンセルするか |
| `handoff-decision` | `handoff`（結果を引き渡す段階） | 改訂、マージまたはクローズの報告、キャンセルのいずれか |

残る 1 つの `human-decision` は `review` ステージにあり、契約や修正方針に人の判断が必要なときだけ開きます。演習の途中で想定外に止まったときは、このゲートが開いていないかを確認します。

依頼文の「計画を提案して承認を待つ」は、この演習では `spec` ステージが仕様をコミットし、`spec-review` ゲートで承認を待つ形で進みます。

ガイドの依頼は、README に検証コマンドの説明を書く課題です。課題にラベル `factory:<使う工場のエイリアス>`（新規作成なら `factory:blueprint-demo`）を付けたあと、新しいコメントで `@warp` に送り、計画の承認を待たせます。Warp はこのラベルで GitHub のメンションを工場へ振り分け、構築方法で書き換えた自動化のフィルタもこのラベルを照合します。

```text
In the root README, document how to validate only the SDLC example with
python3 scripts/validate_factory_files.py examples/*sdlc-issue-to-pr
Explain that exit code 2 means validation did not run and is not a pass.
Keep implementation changes in README.md; the committed specification is
the only other allowed file. Propose a short plan and wait for my approval
before implementation. Run the repository's convention check and report the
validator result honestly. Open a draft pull request. Do not merge.
```

承認も同じ課題の会話で、新しい `@warp` のあとに、プルリクエストのリンクとコミット済みの改訂を名指しして送ります。

```text
Approve this committed spec revision. Keep implementation in README.md; the
spec is the only other allowed file. Run the convention check and keep the
same pull request draft. Do not merge.
```

実装は同じブランチと下書きプルリクエストを再利用します。レビューワーカーの判定は助言にとどまります。最後の `handoff-decision` ゲートで、改訂、マージまたはクローズの報告、キャンセルのいずれかを選びます。演習ではマージせず、確認したら明示的にキャンセルします。

## 運用

### 定義の適用と既存ラン

- Warp 管理の工場は、保存時に検証します。有料プランの GitHub バックの工場は、既定で本番ブランチ向けプルリクエストで検証します。
- 適用は定義全体を 1 単位で行い、失敗したら直前の有効な定義を残します。
- 新しいランは、開始時に選ばれた適用済みの Blueprint を使います。
- 定義を編集しても、進行中のランの経路は変わりません。フォローアップも開始時の Blueprint を使います。
- 変更の確認は、適用後に始める別の仕事で行います。
- 本番ブランチへマージしたあとは、定義の同期が成功するのを待ち、適用結果をコミットと比べます。
- エイリアスは作成後に変更できません。変更 API は `factory alias cannot be changed after creation` を返します。表示名の `name` は変更できます。

### ランの状態を見る

- Runs ページでフォーマンと子ランを追います。
- 人の入力待ちは、Home の **Waiting on you** に表示されます。
- 停止は Runs ページの **Stop run** で行います。確認プロンプトは無く、すぐに効きます。
- 停止、失敗、完了したランは、開いた会話のように新しい仕事を受け続けることはしません。フォローアップか New Chat で同じ工場を選び、新しい依頼にします。
- サンドボックスが生きているあいだは、ランページの **View worker** から共有セッションを操作できます。停止後に終わったランをその場で再開することはできないので、新しいフォローアップにします。

### ダッシュボードの指標

Dashboard は、活動、コスト、サイクルタイムの変化に気づくための画面です。原因を決める前に、元のランを読みます。

| 指標 | 示すもの |
|---|---|
| Total runs | すべてのエージェントラン。評価、ベンチマーク、Self-improvement を含む |
| PRs opened | 工場の仕事から作られたプルリクエスト。初めて観測した期間に 1 回数える |
| PRs merged | 選択期間に開いたプルリクエストのうち、その後マージされたもの |
| Autonomy | マージされたプルリクエストのうち、マージ前に人のコード push が不要だった割合 |
| PR cycle time | 工場のマージ済みプルリクエストについて、ラン開始からマージまでの所要時間の中央値。PR 作成・初回レビューで区切った各区間も独立に中央値を計算するので、区間の和は全体値と一致するとは限らない |
| Cost per PR | 期間内に開いたプルリクエストのコスト中央値。子ランを含み、複数 PR へ均等に割る |
| Most expensive PRs | コスト上位のプルリクエスト |
| Scorer cards | 定義した Scorer の結果 |
| Self-improvement PRs | 日付範囲に関係なく、新しい Self-improvement プルリクエスト 3 件 |

PRs merged、Autonomy、PR cycle time、Most expensive PRs の詳細に出るのは、コードホストを接続したあとの活動だけです。条件は、GitHub App のインストールか、GitLab 接続時に Warp が入れる Webhook です。プルリクエストのコスト、作成者、ソース、要求モデルはラン自身から取れるので、その接続が無くても表示されます。

- Cost per PR は比較用の値で、請求書の金額ではありません。過去の見積もりと、外部推論が含まれないことが値に影響します。
- 開いた件数とマージ件数はデータ源が違うため、同じ期間でマージ件数が開いた件数を超えることがあります。
- Autonomy では、プルリクエストを開いたこと自体を push に数えます。人が書いたプルリクエストを工場のランがあとから直した場合は、自律には数えません。
- コストのサイズ区分は、変更行数 100、500、1,000 を境に S/M/L/XL です。

### Scorer とベンチマーク

Scorer は、ランの結果を基準に照らして合否を付ける採点役です。工場のランは利用者定義の Scorer が採点し、ベンチマークでは組み込みの Correctness が各試行を評価し、利用者定義の Scorer も追加できます。

| 採点 | 対象 | 採用との関係 |
|---|---|---|
| 利用者定義の Scorer | 工場の完了したラン。基準は `scorers/<name>/scorer.md` に書く | Dashboard の Scorer cards に出る。繰り返す失敗が Self-improvement の材料になる |
| Correctness | ベンチマークの各試行。スイート（比べるタスクの集合）に常に含まれる | 設定比較の品質軸。`correctnessScorer` は、正しさを判定するモデル（判定役）の `model` と `runner` だけを上書きする |

ベンチマークの試行は、実行が Blocked の状態で止まっていても、それまでに出した証拠をもとに各 Scorer が評価できます。過去の試行は起動時の入力を保持し、スイートを変えても変わりません。

利用者定義の Scorer の例は「プルリクエストを開く前にテストを実行したか」です。

Self-improvement は、Scorer の不合格をエージェントごとにまとめ、1 つのフォローアップランが修正を提案する仕組みです。対象の Scorer で有効にすると、定期チェックがエージェントごとに判定し、既定では未レビューの失敗が 25 件になるか、最も古い未レビューの失敗から 7 日たつと動きます。GitHub バックの工場では、定義ファイルの `selfImprovement.failedRunThreshold` で件数を 1 から 50 に変えられます。工場の定義への提案は適用前にベンチマークし、アプリケーションコードへの提案は通常のコードレビューで確認します。どちらもレビューなしでは採用されません。

ベンチマークは、同じ固定タスクで設定を比べる機能です。

| 対象 | 動き |
|---|---|
| Agent | 選んだ工場エージェントとして各タスクを実行する |
| Stage | Blueprint の選んだステージに入り、そのステージが終わったらワークフローの続きへは進まない |
| Task | `suite.yaml` の `scope_mode: task`。通常の入口から論理タスク木全体を評価する。判定役と Self-improvement のランは除く |

試行は 1 タスクと 1 設定の組で、繰り返し回数を増やすと試行が増えます。Correctness は、追加の Scorer を選んでも常に含まれます。

起動時の Factory branch を空にすると、本番の定義に、その場で選んだハーネス、モデル（または許可したカスタムルーター）、ランナーを重ねて比べます。定義ブランチを指定すると、そのブランチの定義全体を使い、手動の上書きとは併用できません。

### ネットワーク診断

ランの詳細は、既定では `diagnostics` を含みません。専用のエンドポイントで取得します。`RUN_ID` は `GET /agent/runs` の応答の `runs[].run_id` で、工場 ID やワークアイテム ID ではありません。どちらのエンドポイントも Bearer 認証が必要で、対象のランを閲覧できる API キーを使います。認証ヘッダーが無いと HTTP 401 が返ります。

```http
GET https://app.warp.dev/api/v1/agent/runs/RUN_ID/diagnostics
Authorization: Bearer <WARP_API_KEY>
```

ランの詳細に同じ配列を含めるときは、次のクエリを使います。

```http
GET https://app.warp.dev/api/v1/agent/runs/RUN_ID?include_diagnostics=true
Authorization: Bearer <WARP_API_KEY>
```

通信の遮断を示すコードは `network/egress_blocked` です。ドキュメントが示す応答の形は次のとおりです。

```json
{
  "diagnostics": [
    {
      "code": "network/egress_blocked",
      "message": "Network access to packages.example.com blocked",
      "data": {
        "blocked_host": "packages.example.com"
      },
      "timestamp": "2026-10-28T15:00:00Z",
      "created_at": "2026-10-28T15:00:02Z"
    }
  ]
}
```

`data.blocked_host` が遮断されたホスト名または IP です。診断は警告であり、ランの成否はラン詳細の `state` で判断します。`diagnostics` が空でも、すべてのホストへ到達できた証明にはなりません。

必要なホストは、工場またはワーカーの `allowedHosts` に追加します。`deniedHosts` は許可より優先され、組み込みポリシーの許可も上書きします。

### 改善の一周

ドキュメントが示す改善の順番は、Scorer を作って点検する、基準値を記録する、失敗を調べる、1 つの変更をベンチマークする、証拠があるときだけ適用する、その後も監視する、です。

- 1 回の変更は 1 つの設定に限ります。
- 誤解を招く Scorer の基準は、設定を比べる前に直して再確認します。
- 工場の設定への提案は、適用前にベンチマークします。
- アプリケーションコードの修正は、通常のコードレビューで確認します。
- 基準が要件と合わなくなった Scorer は、直すか、サンプル率を 0 にします。

## ベストプラクティス

### ステージとワーカーを分ける

- ステージの `prompt` には手順だけを置きます。入力は `inputs`、出力は `outputs`、人への質問は `gates` に書きます。ゲートの方針を `prompt` に再掲しません。
- ワーカーファイルには、失敗したチェックを正直に報告するといった、ステージ横断の振る舞いを置きます。
- リポジトリのテストコマンドのように再利用する手順は、スキルに置きます。
- Blueprint の遷移手順を、各ワーカーの指示に複製しません。
- 独立した目が必要なレビューは、実装とは別のワーカーに割り当てます。既定のライフサイクルワーカーは、自分の変更をレビューできてしまいます。

### 条件は具体的なものを先に書く

- 入口のリストは、狭い条件を先に置きます。ドキュメントだけの変更が、広い実装の条件より先に一致するようにします。
- 「計画が必要」と「定義が完了している」が両方真になる依頼では、先に書いた方が選ばれます。
- レビューの出力は、指摘と、特定のヘッドの受理を区別できる文にします。
- 条件に合わない結果が黙って完了扱いになる前提では書きません。調整役が決定を尋ねる動きを、テスト項目に含めます。

### 入出力は証拠にする

- 「チェックが通った」ではなく、コマンド、終了コード、検証したコミットを出力に書かせます。
- レビューの入力には、同じプルリクエストの URL とテストしたヘッドを渡します。差分の無い要約だけを渡す手順にはしません。
- リポジトリを調べればわかる事実と、依頼者が選ぶ振る舞いを、ステージのプロンプトで分けます。
- 1 つの依頼は 1 つのワークアイテムにそろえます。複数リポジトリにまたがる大きな計画は、複数のワークアイテムに分けます。

### 1 変更ずつ測る

- 最初のプルリクエストで見えた隙間を見て、Blueprint の段か承認か、ワーカーの指示かモデルかを、1 つずつ変えます。
- ステージだけの改善は、ベンチマークの対象を Stage にします。ワークフロー全体の比較は Task にします。
- 基準値には、設定、Scorer、タスクの標本、日付範囲、コストを残します。
- 定義ブランチでの比較と、本番への手動上書きを、同じ起動に混ぜません。

### マージはリポジトリ権限に残す

- 工場はプルリクエストを開き、証拠を返します。マージするかはチームの手続きで決めます。
- 人だけがマージできる状態は、ブランチ保護とリポジトリ権限で保ちます。
- ゲートの回答はワークフロー上の決定であり、リポジトリの承認権限にはなりません。
- フォローアップを開始者だけに限るときは `restrictFollowupsToStarter: true` を置きます。サービスアカウントの API キーを例外にするときは、`allowServiceAccountFollowups: true` も同時に置きます。

### 定義の世代を混ぜない

- 手順がコミットの SHA を指定している場合は、その SHA のツリーを使います。
- 同じリポジトリの `main` は、ステージ定義を持たない形に変わっていることがあります。
- ワーカーのモデル ID は、例の README の日付付きの文ではなく、そのファイルのフロントマターで確認します。
- スキーマにはあるが利用者向けのフィールド表に手順が無いキーは、本番の手順に使わず、予約として扱います。

## 注意点

投稿、ブログ、ドキュメント、スキーマ、例リポジトリのあいだには、2026-12-02 時点で次の食い違いがあります。

| 対象 | 資料の記載 | 実態 | 読者への影響 |
|---|---|---|---|
| 流れの外へ出る判断 | 2026-12-01 の投稿は、Blueprint の外が最善ならフォーマンがそれを選んでよい、と書く | 2026-12-02 の遷移ドキュメントは、一致する条件が無いとき調整役が足りない決定を尋ね、黙って完了しない、と書く。スキーマの説明は、Blueprint があるときフォーマンはそのグラフを実行する、と書く | 投稿の「外へ出る自由」を、現行の遷移規則として手順に書かない |
| 空の Blueprint | 投稿は、空の Blueprint が純粋な動的オーケストレータになる、と書く | スキーマは `extends` が無い `blueprint` に `worker`、`start`、`stages` を必須にし、`stages` は 1 件以上を求める。ドキュメントでいう「任意」は、キー自体を省略してプロンプト駆動を残すこと | 空オブジェクト `blueprint: {}` を動的オーケストレータの設定として書かない |
| 条件の呼び方 | 投稿は jev 型の分類ルールと書く | 公式ドキュメントの Markdown に jev の語は無い。遷移のページは、ルールエンジンが評価する論理式ではない、と書く | 条件の実装を jev と決めつけない。散文の条件として書く |
| 共有テンプレート | 投稿は、基盤となる Blueprint の共有は今後の利点と書く。ブログは、共通の Blueprint から始めて適応できる、と現在形で書く | `factory.schema.json` は `blueprint.extends`、`params`、`staffing`、`workers`（`warp/<roster>/<name>` からローカルワーカーへの置換）を持つ。`factory-as-code` のフィールド表は `worker`、`start.to`、`stages`、ゲート、`to` までで、`extends` の利用者向け手順は無い。スキーマは `extends` の値を `warp/<name>@<constraint>` 形式のカタログ参照として定義している | 公開パーサーが検証するのは参照の形式までとみなす。自分のチームで使えるテンプレートと適用手順は未確認なので、継承の YAML をドキュメントの手順として配布しない |
| 提供範囲 | クイックスタートは、セットアップで既定の Blueprint を確認する、と書く | スキーマの `blueprint` の説明は "Not yet available on every deployment." と書く | 全チームで使えるとは考えない。提供の有無は、対象工場のセットアップ画面か、その工場への適用結果で確認する。ローカル検証の終了コード 0 は提供の有無を判定しない |
| 例リポジトリの世代 | 演習ガイドは `484a8b431d79407a4623b57503be1dd983080cf5` の `examples/sdlc-issue-to-pr` をコピー元にし、同じコミットの `examples/blueprint-linear` を小さな参考例として示す | 2026-12-02 時点の `main`（コミット [`e37a1a9`](https://github.com/warpdotdev/warp-factory-examples/tree/e37a1a93b5717666e5e4b6c45020698237320627)）は固定コミットから分岐しており、`examples/blueprint-linear` が無く、`examples/sdlc-issue-to-pr/factory.yaml` に `blueprint` キーが無い | ガイドのコマンドはピンしたコミットで使う。`main` をコピーすると演習のステージが欠ける |
| 既定ワーカーの数 | ワーカーのドキュメントは、新規工場が Foreman、Lifecycle worker、Researcher の 3 つで始まり、トリアージからレビューはステージの責務だと書く | `examples/warp-default-agents` は `foreman`、`triage`、`spec`、`implement`、`review` の 5 ディレクトリを持つ | 新規工場の画面と、例リポジトリの 5 ファイルを同じ世代として扱わない |
| 例のモデルと日付 | 同じ README が "as of August 20, 2026" と書く | 同じ README のリストは `claude-5-5-opus-high`、`grok-4-7-high`、`gpt-6-1-sol-high`、`auto-genius`、`gpt-6-1-terra-high` で、フロントマターも同じ文字列。README は "defaults change over time" とも書く | August 20 を、これらのモデル ID の公開日と決めつけない |
| ステージとサブエージェント | 投稿は、ステージはサブエージェントとしてモデル化しない、と書く | スキーマは、スコープのワーカーと一致するステージを同じ会話で実行し、別のワーカーのステージを子ランとして渡す、と書く。子ランはステージの実行であり、`spawnableBy` のアドホックサブエージェントとは別 | 「ステージは子ランにならない」とは考えない。別のワーカーに割り当てたステージは子ランになる |
| マルチハーネス例 | フロントマターはピンしたコミットと 2026-12-02 時点の `main` で一致する | 固定コミットの本文末尾には、指定ステージだけを実行し、既存のブランチとプルリクエストで改訂するよう求める段落があり、`main`（`e37a1a9`）の同じファイルには無い | SDLC 演習のワーカーに、マルチハーネスの断片を混ぜない |
| 検証スクリプトの対象 | ドキュメントは、ルーター、ベンチマーク、Webhook、スキルを送信しない、と書く | 固定コミットのスクリプトは、ベンチマークの `suite.yaml` とタスク、`webhooks/*.yaml`、スキル参照 YAML を送り、スキル本文と `routers/` を送らない。ワーカーは `agents/` だけを走査し、`workers/` を集めない | 送らないファイルの正しさを終了コード 0 で判断しない。`workers/` の定義は対応済みのコミットのスクリプトで検証する |
| スター数 | 検索結果のスニペットでは `warp-factory-examples` が 123 スターと表示される | 2026-12-02 の GitHub API ではスター 124、フォーク 21、ライセンス MIT。`warpdotdev/docs` はスター 47、フォーク 34、MIT | どちらも固定値ではない。取得時刻付きのライブな値として扱う |

スキーマの `blueprint` の説明にはあるものの、利用者向けの手順には書かれていない制約は次のとおりです。

- `extends` がある Blueprint では、`worker`、`start`、`stages` を置けない。
- ステージ名は入れ子を含めて一意で、`end` は `start` から到達できる必要がある。
- ステージは非連結でもよく、ステージを指定した自動化から明示的に入れる。
- ワーカーの包含関係は循環させない。ルートのワーカーを入れ子スコープの中に配置しない。
- ゲートの `when`、`prompt`、`outputs` は、そのゲートを確認するエージェントにステージ定義とともに渡される。

## トラブルシューティング

利用者が出会う症状と対処の一覧です。表のあとに、症状ごとの手順を置きます。

| 症状 | 原因 | 対処 |
|---|---|---|
| ワーカーのプロンプトを変えても流れが変わらない | Blueprint のステージ手順と遷移が、ワーカープロンプトのステージ一覧より優先される | `prompt`、`to`、`gates` を Blueprint で変え、検証して適用する。新しい仕事で確認する |
| 仕事が止まったように見える | 仕様承認、質問、プルリクエストで人を待っている | Home の Waiting on you を開き、元の会話で回答する |
| プルリクエストが無い | 実装へ遷移していない、ゲートが未回答、push 権限が無い | ランのステージ、ゲート、リポジトリへの書き込み権限、ブランチ保護を確認する |
| ランが有用な変更なしで終わる | 権限、使用量、遮断されたホスト、待機中のゲート、変更を開かずに終わる指示 | Runs のタイムライン、共有使用量、ハーネスの認証、Waiting on you を順に見る |
| 検証コマンドが失敗する | 診断が返った、または検証サービスへ到達していない | 終了コード 1 は診断を直す。終了コード 2 は未実行なので成功扱いしない |
| イベントが仕事を始めない | 自動化が無効、接続範囲、アカウント連携、フィルタの AND 条件 | Automations で有効化を確認し、新しい一致イベントを送る |
| npm などへ到達できない | イメージにツールチェーンが無い、またはネットワークポリシーが遮断している | ランナーのイメージ、環境の導入コマンド、`allowedHosts` を確認する |
| セットアップ画面が残る | Factory MCP での作成完了が、開いたままのブラウザを更新しない | ページを再読み込みする |
| 1 つの操作でランが 2 つ始まる | メンションとチャンネルメッセージなど、2 つの自動化が同じイベントに一致する | 片方のトリガーを狭める |
| 定義を直したのに今のランが古いまま | 進行中のランは開始時の Blueprint を保持する | 適用後に別のテスト用の仕事を始める |
| 工場を作成できない | チームの Editor または管理者ではない | チームレベルの Factories ロールを Editor にしてもらう |
| ワーカー数の上限でセットアップが止まる | プランのワーカー数の上限 | 管理者に容量を確認し、必要なら販売窓口へ連絡する |

### プロンプトを変えても流れが変わらない

- 共有の振る舞いだけをワーカーファイルで変えた場合、ステージの手順は Blueprint 側に残っています。
- レビューから実装へ戻す変更は、レビューステージの `to` に条件付きリストを書きます。
- 適用前の検証が通っても、散文の条件が意図した分岐をすべて覆っている証明にはなりません。使い捨てのリポジトリで、計画が必要な依頼と、定義済みの依頼を別々に送って確かめます。

### 作業が止まって見える

- 既定の停止点は、仕様の承認、曖昧な点の質問、プルリクエストです。
- ゲートの回答は、フォーマンとの元の会話に書きます。問い返しは承認になりません。
- 改訂した仕様には新しい回答が必要です。閉じた仕様プルリクエストへの古い承認は、現在の改訂の承認になりません。
- ランがまだ動いていれば、共有セッションから直接指示できます。

### PR が開かない

- Blueprint が実装ステージへ到達できるかを見ます。
- 必要なゲートに回答があるかを見ます。
- ワーカーが対象リポジトリへ push し、プルリクエストを開けるかを見ます。
- ブランチ保護は、工場が push する内容にも適用されます。
- GitHub App のインストール範囲が、工場に登録した全リポジトリを覆っているかを見ます。

### ランがすぐ終わる

- タイムラインで、認証エラー、使用量不足、`network/egress_blocked`、計画から出ていないステージを確認します。
- 工場のランは個人枠を使いません。チームの共有使用量を確認します。
- Warp ホストモデルは共有残高、第三者ハーネスはチームのシークレットを使います。
- 元のランが終わったあとに続きを頼むときは、新しい依頼を出します。

### 検証が走らない

- `validate_factory_files.py` の終了コード 2 は、検証が走っていない状態です。
- Python 3、ネットワーク、`--server-root https://app.warp.dev` への到達を戻して再実行します。
- 終了コード 1 は、ファイルと行の診断を直してから再実行します。
- 定義リポジトリへのコミットだけでは、工場に適用されたことになりません。同期の成功と、適用された定義とコミットの一致を確認します。

### イベントがランを始めない

- ダッシュボードの Automations で、そのイベントの自動化が有効かを見ます。保存後に、一致する新しいイベントを送ります。
- ワークスペースを接続しただけでは、その工場にプロバイダが付いたことにはなりません。
- フィルタは AND 条件です。リポジトリ、ラベル、作成者、状態のどれか 1 つが違うと始まりません。
- GitHub のボットによるイベントは、既定でスキップされます。
- 同じソースのスレッド、課題、プルリクエストに既存の仕事があると、フォローアップになり、新しいワークアイテムは作られません。

取り込み元ごとに、先に確認するものは次のとおりです。

| 取り込み元 | 先に見るもの |
|---|---|
| Slack | アプリがチャンネルにいるか、管理者の承認、Slack アカウントと Warp メンバーの連携 |
| Microsoft Teams | チームへのアプリ追加、チャンネル設定、送信者が導入先の Microsoft 365 組織にいるか |
| GitHub | インストール範囲、ラベル、ボット |
| GitLab | 編集ではなく新しいコメントか、グループ Webhook がプランに含まれるか |
| Linear | エージェントセッションの Warp アカウント連携、チームとフィルタ |
| Jira | ワークスペース接続、開始者の連携、プロジェクトとキーワード |
| Webhook | Recent deliveries の拒否や重複、自動化が Webhook を選んでいるか |

### パッケージ取得に失敗する

- 導入コマンドはワーカーの環境かリポジトリのセットアップに置き、毎回同じパッケージで始まるようにします。
- Linux ランナーは `platform.linux.dockerImage` でツールチェーンを用意します。`setupCommands` で毎回言語を入れる前提にはしません。
- `registry.npmjs.org` のようなレジストリのホストを `allowedHosts` に入れ、競合する `deniedHosts` を外します。
- 許可リストに足すホストは、診断の `blocked_host` で確認します。

## まとめ

- Factory Blueprint は、エージェントによる開発の流れを、ステージ、遷移、ゲートとして `factory.yaml` に宣言する仕組みです。
- ステージには手順を、ワーカーにはモデルとハーネスを書き分けます。同じワーカーのステージは同じ会話で続き、別のワーカーのステージは子ランになります。
- 遷移の条件は散文で、先に一致したものが選ばれます。狭い条件を先に書き、どれにも合わない場合は調整役が人に尋ねます。
- ゲートはワークフロー上の決定であり、マージ権限ではありません。マージはブランチ保護とリポジトリ権限に残します。
- 定義の変更は新しいランから効きます。検証スクリプトの終了コード 2 は「未実行」で、成功ではありません。
- Dashboard、Scorer、ベンチマーク、Self-improvement を使い、1 回に 1 つの設定だけを変えて測ります。
- 投稿とドキュメント、スキーマ、例リポジトリの `main` には食い違いがあります。手順はピンされたコミットと現行ドキュメントに合わせます。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

### 公式ドキュメント

- [Factory Blueprints](https://docs.warp.dev/factories/blueprints/)
- [Defining blueprint stages](https://docs.warp.dev/factories/blueprints/stages/)
- [Configuring blueprint transitions](https://docs.warp.dev/factories/blueprints/routes/)
- [Adding gates to a blueprint](https://docs.warp.dev/factories/blueprints/gates/)
- [How Warp Factories work](https://docs.warp.dev/factories/how-factories-work/)
- [Factory definition as code](https://docs.warp.dev/factories/factory-as-code/)
- [Factory workers](https://docs.warp.dev/factories/factory-agents/)
- [Configuring factory workers](https://docs.warp.dev/factories/factory-agents/configuration/)
- [Agent harnesses](https://docs.warp.dev/factories/harnesses/)
- [Warp Factories quickstart](https://docs.warp.dev/factories/quickstart/)
- [Running an issue-to-PR blueprint](https://docs.warp.dev/guides/agent-workflows/running-an-issue-to-pr-blueprint/)
- [Measure and improve a factory](https://docs.warp.dev/factories/measure-and-improve/)
- [Benchmarking agent configurations](https://docs.warp.dev/factories/benchmarks/)
- [Troubleshooting Warp Factories](https://docs.warp.dev/factories/troubleshooting/)
- [Factories overview](https://docs.warp.dev/factories/)

### スキーマと API

- [Schema index](https://app.warp.dev/api/v1/factory-files/schemas)
- [factory.schema.json v1alpha1](https://app.warp.dev/api/v1/factory-files/schemas/v1alpha1/factory.schema.json)
- [Run diagnostics](https://docs.warp.dev/factories/troubleshooting/#network-requests-fail-during-a-run)

### 例と一次発表

- [warp-factory-examples](https://github.com/warpdotdev/warp-factory-examples)
- [Pinned blueprint-linear factory.yaml](https://github.com/warpdotdev/warp-factory-examples/blob/484a8b431d79407a4623b57503be1dd983080cf5/examples/blueprint-linear/factory.yaml)
- [Pinned sdlc-issue-to-pr factory.yaml](https://github.com/warpdotdev/warp-factory-examples/blob/484a8b431d79407a4623b57503be1dd983080cf5/examples/sdlc-issue-to-pr/factory.yaml)
- [Default agents on main](https://github.com/warpdotdev/warp-factory-examples/tree/main/examples/warp-default-agents)
- [Factory Blueprints announcement](https://www.warp.dev/blog/factory-blueprints-a-new-format-for-defining-software-factories-as-code)
- [Zach Lloyd on Factory Blueprints](https://x.com/zachlloydtweets/status/2127823010287563127)
- [Warp docs repository](https://github.com/warpdotdev/docs)
