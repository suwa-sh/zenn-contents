---
title: "Open Factory Specで読み解く開発エージェントの役割分担と承認フロー"
emoji: "🏭"
type: "tech"
topics: ["Warp", "AI", "Git", "YAML"]
published: true
published_at: 2026-12-12
---

Open Factory Spec（OFS）v0.1 は、開発エージェントの仕事を複数の実行基盤で扱えるよう、定義ファイルの形式を定めた仕様です。GitHub の Issue を受け付け、仕様変更を承認してから実装する例で、担当や承認条件を変えるとどのファイルに差分が出るかを追います。

![定義ファイル・役割分担・承認条件・導入判断の全体像](/images/open-factory-spec-warp/overview.png)

## Open Factory Specとは

OFS は、複数の開発エージェントが仕事を受け取り、分担し、結果を評価する仕組みをリポジトリ上で定義する仕様です。この仕組みを「ファクトリー」と呼びます。定義の入口は `factory.yaml` です。これを読み、作業環境を用意してエージェントを起動するソフトウェアがランタイムです。Warp Factories はその実行基盤の一例です。

![Factories as Code を土台に、Compute and Context、Inference、Improvement、Orchestration、Access が積み上がる公式のスタック図](/images/open-factory-spec-warp/01_factory-stack.png)

## 特徴

変更の種類によって、見るべき差分が決まります。

| レビューしたい変更 | 確認する場所 |
|---|---|
| 誰に実装を割り当てるか | `factory.yaml` の `blueprint.stages.implement.worker` |
| 担当者に何を指示するか | ワーカー（仕事を担当するエージェント）の定義 `workers/<名前>/worker.md` |
| どの順序で作業するか | ブループリント（工程と遷移の定義）を記述する `factory.yaml` |
| 何をきっかけに始めるか | オートメーション（イベントを仕事に結び付ける設定）の `automation.md` |
| 結果をどう採点するか | スコアラー（評価基準と採点用の分類ラベルの定義）の `scorer.md` |

## 構造

### システムコンテキスト図

定義の作者はファイルをコミットします。ランタイムが Git ホスティング、課題管理、推論の実行系に接続します。ハーネスはモデルを使ってエージェントを動かすソフトウェアです。秘密情報は名前で参照し、値は実行時に解決します。

```mermaid
flowchart LR
  author["定義の作者"]
  factory["Open Factory Spec<br/>ファクトリーツリー"]
  runtime["ファクトリーランタイム"]
  forge["Git ホスティング"]
  tracker["課題と会話のシステム"]
  model["モデルとハーネス"]
  secretStore["秘密情報ストア"]
  author -->|"YAML と Markdown<br/>をコミット"| factory
  runtime -->|"ツリーを読む"| factory
  runtime -->|"リポジトリを準備"| forge
  runtime -->|"イベントを受ける"| tracker
  runtime -->|"推論を依頼"| model
  runtime -->|"秘密の名前を解決"| secretStore
```

### コンテナ図

下図の箱はリポジトリに置くファイル群を表します。ステージは工程の一段階、ランナーは作業環境の定義です。スキルには再利用する手順をまとめます。ベンチマークには同じ条件で結果を比べる課題を置きます。

```mermaid
flowchart TB
  subgraph tree["ファクトリーツリー"]
    factoryYaml["factory.yaml<br/>必須の根"]
    stages["stages<br/>ステージ手順"]
    workers["workers<br/>ワーカー"]
    skills["skills<br/>共有スキル"]
    automations["automations<br/>起動条件"]
    runners["runners<br/>サンドボックス"]
    webhooks["webhooks<br/>受信口"]
    scorers["scorers<br/>採点"]
    benchmarks["benchmarks<br/>比較実験"]
  end
  factoryYaml --> stages
  factoryYaml --> workers
  factoryYaml --> automations
  workers --> skills
  automations --> webhooks
  workers --> runners
  scorers --> workers
  benchmarks --> workers
```

### コンポーネント図

Issue のラベルを入口にした例です。図の `lead` と `task-worker` はワーカーのディレクトリ名です。`foreman` は全体の進行を担うワーカーの役割です。ゲートは人の応答を待つ工程内の設定です。この例は、仕様作成が必要な経路で、データベーススキーマや公開 API の変更に人の承認を求めます。矢印には自然言語で書く遷移条件を示しています。

```mermaid
flowchart TB
  event["GitHub issue_labeled<br/>factory-ready"]
  automation["automations/ready-issue<br/>automation.md"]
  foreman["workers/lead<br/>workerRole foreman"]
  triage["stage triage<br/>worker task-worker"]
  spec["stage spec / worker task-worker<br/>人が仕様変更を承認"]
  implement["stage implement<br/>worker task-worker"]
  handoff["stage handoff<br/>worker lead"]
  runner["runners/linux-standard.yaml<br/>node 22 bookworm"]
  scorer["scorers/code-quality<br/>stages implement"]
  event --> automation
  automation -->|"この例の進行役へ"| foreman
  foreman --> triage
  triage -->|"仕様が要る"| spec
  triage -->|"仕様不要で明確な<br/>単一サービスの変更"| implement
  spec -->|"人が承認"| implement
  spec -->|"人が修正を依頼"| spec
  implement --> handoff
  triage --> runner
  implement --> runner
  implement --> scorer
```

この例では、まず仕様作成の要否を判断します。条件付き遷移は記述順に評価されます。

## データ

### 概念モデル

工程と実行担当は別々に名前を持ちます。たとえば仕様作成と実装に同じワーカーを割り当て、仕様作成だけに人の承認を求められます。同じ名前のスキルがワーカー専用とファクトリー共有の両方にあるときは、ワーカー専用の手順を使います。図の枠は定義のまとまりです。矢印は起動先や評価対象などの関係を示します。

```mermaid
flowchart TB
  subgraph factory["ファクトリー"]
    subgraph stage["ステージ"]
      gate["人の承認条件"]
    end
    worker["担当ワーカー"]
    automation["オートメーション"]
    runner["作業環境"]
    scorer["スコアラー"]
    task["タスクの実行ツリー"]
  end
  automation -->|"ワーカーを起動"| worker
  automation -->|"工程を直接開始"| stage
  stage -->|"担当を指定"| worker
  worker -->|"環境を選択"| runner
  scorer -->|"評価対象"| worker
  scorer -->|"評価対象"| stage
  scorer -->|"タスク単位で評価"| task
```

### 情報モデル

ワーカーの識別子はディレクトリ名です。ルートの `blueprint.worker` は全体を進める foreman を指し、各ステージの `worker` はその工程を担当するワーカーを指します。どちらにもディレクトリ名を書きます。ワーカーを改名するときには、参照する工程やオートメーションも一緒に変更します。

```mermaid
classDiagram
  class Factory {
    string schemaVersion
    map workerDefaults
  }
  class Blueprint {
    string worker
  }
  class Stage {
    string worker
    map gates
  }
  class Worker {
    list requiredRepos
  }
  class Automation {
    list requiredRepos
  }
  Factory "1" --> "0..1" Blueprint : 工程の定義
  Blueprint --> Stage : 複数の工程
  Stage --> Worker : 実行担当
  Automation --> Worker : ワーカーを起動
  Automation --> Stage : 工程を直接開始
```

## 構築方法

最小構成は次の2ファイルです。ファクトリーには進行役のワーカーがちょうど1人必要です。

```text
factory.yaml
workers/lead/worker.md
```

まず `factory.yaml` に仕様の版、名前、リポジトリ一覧、既定モデルを書きます。ここでは構造を確認するため、対象リポジトリを空にしています。

```yaml
schemaVersion: "0.1"
name: issue-workshop
repositories: []
workerDefaults:
  model: claude-sonnet-4-6
```

次が `workers/lead/worker.md` です。先頭の YAML に役割を書き、その下の本文に指示を書きます。ほかのファイルからこのワーカーを指す名前は `lead` です。

```markdown
---
workerRole: foreman
---
依頼内容を整理し、完了時に成果物へのリンクを返してください。
```

## 利用方法

Issue のラベルを起点にする場合、オートメーションにイベントと対象を指定します。ブループリントには入口のステージ、各ステージの担当ワーカー、次のステージに移る条件を書きます。入口は `blueprint.start.to`、各ステージからの行き先は `to` で指定します。条件分岐では各候補の `when` に自然言語で条件を書きます。

![Start、Triage、Spec の human gate、Implement、Handoff、End を示す公式のブループリント図](/images/open-factory-spec-warp/02_blueprint-workflow.png)

承認条件の置き場所は `factory.yaml` の `blueprint.stages.<ステージ名>.gates` です。`stages/spec.md` は、ステージから参照できる作業指示の本文です。たとえば仕様作成のステージに、人が承認または修正依頼を返すゲートを置きます。承認を受けて実装へ進む経路を定義すれば、担当ワーカーを変更しても、承認を求める工程は定義に残ります。
次は `factory.yaml` の `blueprint.stages.spec` に置く抜粋です。ゲートの `prompt` で人への質問、`outputs` で期待する返答を定義します。その返答で次に進む工程は、ステージの `to` に書きます。

```yaml
worker: task-worker
prompt: 仕様案と検証計画をまとめてください。
gates:
  schema_signoff:
    when: データベーススキーマまたは公開 API の契約を変更するとき
    prompt: 仕様案を確認し、承認するか修正を依頼してください。
    outputs: 承認、またはフィードバックを添えた修正依頼
to:
  - stage: implement
    when: 仕様が承認され、実装を始められるとき
  - stage: spec
    when: 仕様案に修正依頼が返ったとき
```

評価基準も管理したい場合は、スコアラーに分類ラベルと合格点を定義します。

![会話の確認、品質採点、失敗の切り分け、改善案へと戻る公式のスコアリングループ図](/images/open-factory-spec-warp/03_scoring-loop.png)

## 運用

ワーカーの設定はファクトリーの既定値を継承します。`secrets`（利用できる秘密情報の名前）や `mcpServers`（外部ツールへの接続設定）を下位で宣言すると、そのリストやマップを丸ごと置換します。たとえば既定値に2個の秘密情報があり、ワーカー側に1個だけ書けば、そのワーカーが継承経由で使えるのは指定した1個です。キーを省略すれば継承します。継承値を消す場合は `secrets: []` または `mcpServers: {}` と書きます。

`requiredRepos` はワーカーの `worker.md` とオートメーションの `automation.md` の両方に書けます。対象リポジトリの準備には別の規則があります。どちらの `requiredRepos` にも、ファクトリーの `repositories` に登録したリポジトリを指定します。ワーカーを起動するオートメーションでは、その指定がワーカーの分に加算されます。ステージを直接起動する場合、オートメーション側に `requiredRepos` は指定できません。

## ベストプラクティス

定義をレビューする際は、ファイル単位の型とファイル間の参照を別々に点検します。JSON Schema は必須キーや列挙値を検証できます。進行役が全体で1人か、各ステージの担当が実在するかは、ツリー全体を読んで確認します。

モデル変更の前後で結果を比べる場合は、ベンチマークの課題と開始時点をそろえます。`startingRepoRefs` で開始リポジトリを固定する場合、`ref` には40桁のコミット SHA を指定します。

## 注意点

公開仕様と Warp Factories の製品向け設定では、受け付ける値が異なります。たとえば公開仕様の `schemaVersion` は文字列 `"0.1"` で、Warp の製品向け定義には `v1alpha1` が使われます。製品のサンプルを転用するときは、版だけでなく、ワーカーの役割を示す `workerRole` も照合します。製品例の `workerRole: IMPLEMENT` に対応する OFS の値は `workerRole: implement` です。`blueprint.stages` のキーは作者が付ける工程名です。

## トラブルシューティング

| 症状 | 確認する場所 |
|---|---|
| モデル設定が検証で落ちる | `workerDefaults` では `model` と `harness` のどちらか一方を指定します。 |
| 工程の担当が見つからない | ステージの `worker` と `workers/` 以下のディレクトリ名を照合します。 |
| ブループリントを追加すると別のワーカーから呼び出される担当の設定が通らない | ブループリントを使う場合はステージで担当を指定し、誰から起動できるかを指定する `spawnableBy` を外します。 |

## まとめ

OFS を使うと、Issue を仕事に変える条件、担当ワーカー、人の承認を待つ工程を、同じ変更としてレビューできます。導入時は、使いたい実行基盤がどの版を読み、ファイル間の参照と承認条件をどのように検証するかを確認すると、最初に試す工程を選べます。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [SPEC.md v0.1](https://github.com/warpdotdev/open-factory-spec/blob/a2e08ab586c0c962b19a74cec89781c8bd6f88fa/SPEC.md)
- [schemas/factory.schema.json](https://github.com/warpdotdev/open-factory-spec/blob/a2e08ab586c0c962b19a74cec89781c8bd6f88fa/schemas/factory.schema.json)
- [schemas/worker.schema.json](https://github.com/warpdotdev/open-factory-spec/blob/a2e08ab586c0c962b19a74cec89781c8bd6f88fa/schemas/worker.schema.json)
- [Factory definition as code](https://docs.warp.dev/factories/factory-as-code/)
- [warp-factory-examples](https://github.com/warpdotdev/warp-factory-examples)
- [examples README の v1alpha1 宣言](https://github.com/warpdotdev/warp-factory-examples/blob/main/README.md)
- [Warp 製品向けの定義をサーバーに送信して検証するスクリプト](https://github.com/warpdotdev/warp-factory-examples/blob/main/scripts/validate_factory_files.py)
- [公開ポスト](https://x.com/warpdotdev/status/2131089309084029166)
