---
title: "コーディングエージェントを信頼する順序を手順にしたCursorプラグインpstackの構造と使い方"
emoji: "🔺"
type: "tech"
topics: ["AIAgent", "Cursor", "ClaudeCode", "FormalVerification", "CodeQuality"]
published: true
published_at: 2026-12-08
---

pstack は、コーディングエージェントの作業順を固定するプラグインです。Cursor 公式のプラグイン集 `cursor/plugins` にあり、Claude Code にも入れられます。作者の Lauren Tan は、AI Engineer CODE 2026 の講演 "All Code Is Slop (Except Mine)" で、エージェント環境を信頼できる状態にする考え方を話しました。slop は、雑に量産された質の低い出力を指す俗語です。pstack はその考え方を公開した実装です。

この記事では、講演の要点と、pstack の構造、データ、導入、使い方、運用を整理します。講演で示された 5 つの層が、公開版 pstack のどのスキルに対応し、どこからが利用者側の仕事になるかを、版を固定したソースで確かめます。読み終えると、エージェントのミスをどの層で塞ぐかの判断基準と、pstack を Cursor / Claude Code に入れて使い始める手順が分かります。対象は 2026-12-04 の commit `aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb`（plugin.json の version `0.15.51`）で、確認日は 2026-12-06 です。

![記事の全体像](/images/all-code-is-slop_20261206/overview.png)
*この記事の全体像。以下、順に解説します。*

## All Code Is Slop と pstack とは

Lauren Tan（GitHub [poteto](https://github.com/poteto)、X [@poteto](https://x.com/poteto)）は、2026-11-11 の AI Engineer CODE 2026 で "All Code Is Slop (Except Mine)" を話しました。公式クリップは 2026-11-14 公開の 17 分 31 秒で、題名は "All Code Is Slop (Except Mine) — Lauren Tan, SpaceXSI" です（[YouTube クリップ](https://www.youtube.com/watch?v=O_zcc6Xl12g)）。同じセッションは [CODE Summit のライブ配信](https://www.youtube.com/watch?v=ZZ19zhYnDKY)のおよそ 1:01:02 から 1:18:38 にあり、大会側の機械文字起こしは [lauren-tan.md](https://ai.engineer/api/code/reading-download/transcripts/lauren-tan.md) です。大会公式の[講演ページ](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine)には、スライドごとの説明文が載っています。

講演は、仕事を「品質を維持または上げながら生産性を上げること」と定義します。他人が software factory と呼ぶものを、Tan はエージェント環境への信頼と呼びます。根拠を積み上げたうえでの信頼です。そこに至るまで自分は 6 か月かかり、他の人はもっと短くできる、と話しています。

![CODE 2026 の登壇スライド。見出しは how do i trust my agents more、副題は the poteto pyramid。広い側から codebase、static analysis、verification、prose、human review の 5 帯。左に cost の下向き矢印](/images/all-code-is-slop_20261206/lauren-tan-3835.jpg)
*講演スライド。出典: [ai.engineer の reading ページの画像](https://ai.engineer/reading/code-2026/images/lauren-tan-3835.jpg)*

スライドの逆三角形（the poteto pyramid）は、広い側から codebase、static analysis、verification、prose、human review の 5 帯です。逆三角形なので、広い側（codebase）が上、先端（human review）が下です。左軸には cost のラベルと、先端へ向かう下向きの矢印があります。講演ページの説明は「コストは先端の人間のレビューへ向かって上がる」です。費用の安い広い側の帯でできるだけ多くを受け止め、費用の高い先端（人が読む量）は狭くする、という図です。

読者が導入できる実体は `cursor/plugins` の `pstack/` です。plugin.json は name `pstack`、version `0.15.51`、author Lauren Tan、license `MIT` です。説明文は "if you want to go fast, go deep first. pstack helps you write less, but higher quality code. rigorous agent workflows you can parallelize with confidence." で、速さの前に深さを取る、という趣旨です。

講演では Grok Bot の開発が事例として繰り返し出ます。Dune は Grok Bot のクライアントのフレームワークです。Dune のソースは公開されていません。

### 講演で語られた数値

数値は、発話と、大会公式の講演ページにあるスライドの説明文で、粒度が違います。

| 指標 | 発話 | スライドの集計値 |
|---|---|---|
| 本人の月間 PR | 先月 3,000 を本番へ出荷 | 2026-10 月に 3,127（3 月の 68 から増加） |
| チームの月間 PR | 先月 11,000 | Grok Bot チームのマージ済み PR が 2026-10 月に 10,926（6 月の 809 から増加） |
| revert rate | about half a percent。以前より低い水準で安定 | なし |
| 10 月に少なくとも 1 件 PR を出した人数 | about 227 | 6 月の 15 人から 10 月の 227 人へ増加 |
| 安定版クライアントのリリース間隔 | about once a day | なし |
| 到達までの期間 | 6 か月 | なし |

発話の 3,000 と 11,000 は、スライドの集計値と整合する概数です。発話の「本番へ出荷した PR」とスライドの「マージ済み PR」が同じ数え方かは確認できていません。

性能は、スライド「Velocity without compromise」に 5 月との比較が載っています。改善と悪化の両方があります。

| 項目 | 5 月 | 比較時点 |
|---|---|---|
| コールド起動 | 2,304 ms | 1,395 ms（39% 短縮） |
| 長いチャットでの入力遅延の中央値 | 基準 | 65% 低下 |
| ウィンドウのリサイズ | 3.0 ms | 6.9 ms（悪化） |
| アイドル時のメモリ | 488 MiB | 545 MiB（増加） |

発話では、Electron のままなので天井はある、とも話しています。

トークンの内訳では、Cindy Sridharan（X @copyconstruct）の「1 日のトークンの約 70% がパッチの検証に行く」を引き、自分の利用も大半が検証だと述べています。検証の技法自体は新しくなく、以前は理解・作成・保守の費用が高すぎた、エージェントがその費用を下げたので今はテストの黄金期だ、という趣旨も話しています。

## 特徴

pstack は、Markdown のスキル、プレイブック、エージェント定義、小さな TypeScript の作図コマンドで、エージェントの作業順を固定します。入口のルーター（`poteto-mode`）が依頼に合う手順書を選び、その手順をエージェントの作業リストの先頭に入れます。プレイブックは「バグ修正」「リファクタ」のような仕事の型ごとの手順書です。この版のスキルディレクトリは 60 で、そのうち原則（`principle-*`）が 24、`poteto-mode` のプレイブックが 22、エージェント定義が 2（`poteto-agent`、`comment-sicko`）です。

講演の 5 帯は、次の考え方に対応します。

- **コードベース**: API、構造、リファクタがエージェントの最大の入力です。ワークアラウンドや非推奨のコードは、次の変更にコピーされます。
- **静的解析**: lint、型、コンパイラ、テストです。講演はテストをこの帯に含めます。Grok Bot と Dune では、原因を塞がず回避するエージェントへ、根本原因を直すよう伝える lint メッセージを置いていると話しています。
- **実行時検証**: エージェントがアプリを動かし、人と同じ道具で観察します。Chrome DevTools Protocol、機能ごとの feature map、再利用するドライバ CLI が発話に出ます。
- **形式検証とプロパティベーステスト**: 講演ページの説明では、形式検証と実行時検証は、静的解析を土台にする中段の帯です。形式検証は実験的で銀の弾丸ではないと前置きしたうえで、不具合を見つけていると話しています。デバイスをまたぐ通知のような流れには TLA+、自作の仮想化ライブラリのちらつきには Lean を挙げています。TLA+ は状態遷移のモデル検査、Lean は定理証明の道具です。これとは別に、生成した操作列で UI の性質の違反を探すプロパティベーステストとして、Antithesis の [Bombadil](https://github.com/antithesishq/bombadil)（Web と端末 UI 向け、MIT）を挙げています。
- **散文**: rules、skills、AGENTS.md は、判断が残るところだけに置きます。Grok Bot ではコメントを約 99% 禁止しています。理由は、古くなる、人が読まない、逃げ道になる、強制できない、の 4 つです。
- **人間のレビュー**: 先端の帯です。レビュー対象は、コード全文より、動画、スクリーンショット、図、形式検証の結果へ縮みます。

pstack はこれを手順に落とします。修正の順序は `/correct` スキルが固定します。アーキテクチャで消す、型で書けなくする、それでもコンパイルできるなら直し方を名指しする lint、その次が振る舞いのテスト、文書は最後です。

講演は作業を二重のループで捉えます。内側のループは、1 件の変更をエージェントが作り、検証して PR にする工程です。外側のループは、大量のエージェントを起動して修正 PR を出す仕組みです。外側のループは、内側の PR が既定で良いこと、つまり製品コードの多くが深い人のレビューを要しない状態にあることが前提です。講演は、そこへ到達したと判定する数値基準は示していません。講演では、Grok Bot 側の仕組み（connector と routine）から Cursor のクラウドエージェントを起動し、リリースごとにビルドをファズして修正 PR を出してマージする例を話しています。

### 近傍との違い

| 要素名 | 説明 |
|---|---|
| pstack | 作業のルーター、原則、検証スキル、決定ログ、TLA+ / Lean の作図までを一つのプラグインに置く |
| AGENTS.md だけの運用 | 散文が判断を超えて禁止事項まで担う。`/correct` は、強制されない規則の再掲を再発とみなす |
| 場当たりの lint | エラー文が代替のファイル、型、関数を名指ししないと、エージェントは最短の回避をコピーする |
| TLA+ / Lean 単体 | 性質の検査には強い。pstack は道具の選択と、結果を人が読める図にする `/statechart` を手順に挟む |
| Bombadil | Web と端末 UI のプロパティベーステスト。講演の実験枠で、pstack の依存パッケージではない |
| Grok Bot の外側ループ | 何百、何千のエージェントを起動する側。pstack はその前段の内側ループを公開した側 |

### スライドの帯とスキル

講演の締めは、広い側の帯で再発を構造に変えてから、先端で人が読む量を減らす、という順序です。verification はスライドでは 1 帯ですが、発話の中で実行時と形式に分かれます。

| スライドの帯 | 講演での説明 | pstack 0.15.51 |
|---|---|---|
| codebase | コピーされる API と構造が最大の入力 | `/correct` の段 1。原則 Encode Lessons in Structure |
| static analysis | 型、コンパイラ、テスト、直し方を名指しする lint | `/correct` の段 2 と段 3（振る舞いテスト） |
| verification | 実行時に人と同じ道具で見る。UI のプロパティベーステストに Bombadil。形式検証は実験で、TLA+（モデル検査）と Lean（定理証明） | アプリを動かして観察する手順を作る `/create-verification-skill`。確認したい性質に合う検証方法を選ぶ `/create-formal-verification-skill`。検証結果を図とレポートにする `/statechart` |
| prose | rules、skills、AGENTS.md は判断だけ。コメントは約 99% 禁止 | `/correct` の段 4、`/no-comments`、`/no-prose` |
| human review | 動画、画面、図、形式検証の結果 | 証拠ディレクトリと `/show-me-your-work` |

`/no-prose` は、エージェント向け Markdown を棚卸しし、強制できる主張をコードと検査へ移し、盲検で効果が見えなかった散文を削るスキルです。

### 使う場面

| 場面 | 使うもの |
|---|---|
| 同じ指摘が二度出る | `/correct` で同種のミスを一つのクラスにまとめ、できるだけ根本の段（アーキテクチャ、次に型と lint）で再発不能にする |
| 欠陥の再現から直す | `/poteto-mode` が bug-fix プレイブックを選ぶ。README の例は、アイドル時に 750ms ごとにスクロールがずれる PR |
| UI やアルゴリズムの壊れ方を先に見せたい | 実行時検証スキル、または TLA+ / Lean と `/statechart` |
| 長い無人の作業 | autonomous-run、autopilot 系プレイブック、`/show-me-your-work` の TSV。可逆な作業と外部への操作（チームチャットへの投稿、チケット更新、評価の開始）は確認なしで進め、取り消せない書き込み（共有ブランチへの force-push、デプロイ、データ削除、顧客向けメッセージ）は止める。無人で動かす前に、MCP ツールで触れる範囲を確認しておく |
| どのスキルか分からない | `/poteto-help` は答えと次に打つプロンプトを返し、作業自体は始めない |

## 構造

読者が導入するシステムを「エージェント環境」と呼びます。pstack が提供するのは手順（スキル）です。図には、既存のコードと検査、導入後にリポジトリ内に作る検証スキルまで含めています。コンテキスト図とコンテナ図では製品名を出さず、コンポーネント図で公開プラグインと、講演が名指しした外部の道具を分けます。

### システムコンテキスト図

```mermaid
flowchart LR
  engineer["開発者"] --> env["エージェント環境"]
  agent["エージェント"] --> env
  reviewer["レビュアー"] --> env
  env --> code["コードベース"]
  env --> checks["静的な検査"]
  env --> runtime["実行時の検証"]
  env --> formal["形式の検証"]
  env --> prose["判断用の短い散文"]
  reviewer --> artifacts["検証の成果物"]
  runtime --> artifacts
  formal --> artifacts
```

| 要素名 | 説明 |
|---|---|
| 開発者 | 目標と、完了の判定を渡す。可逆な作業と外部への操作の途中確認は原則として挟まず、取り消せない書き込みだけ確認する |
| エージェント | 開いたファイルと近い例をコピーし、コンパイルする最短路を取る、という前提で環境を設計する |
| レビュアー | 先端の帯。見るものは検証成果物と、まだ判断が残る差分 |
| エージェント環境 | コードベース、静的検査、実行時検証、形式検証、薄い散文の束 |
| 検証の成果物 | スクリーンショット、動画、チャート、反例の手順、決定ログ |

### コンテナ図

```mermaid
flowchart TB
  subgraph host["開発者の作業環境"]
    router["作業ルーター"]
    skills["手順スキル"]
    rules["モデル割当ルール"]
    repo["対象リポジトリ"]
  end
  router --> skills
  rules --> router
  skills --> repo
  repo --> local["リポジトリ内の検証スキル"]
  local --> evidence["証拠ディレクトリ"]
  skills --> log["決定ログ TSV"]
```

| 要素名 | 説明 |
|---|---|
| 作業ルーター | 依頼をプレイブックへ合わせ、手順をそのまま todo の先頭へコピーする |
| 手順スキル | 原則、検証の作り方、コメント削除、作図、決定ログ |
| モデル割当ルール | 役割ごとのモデルと予算。ルーターと委譲の既定を上書きする |
| 対象リポジトリ | エージェントがコピーする実例そのもの。ここが弱いと外側の自動化はスロップを増やす |
| リポジトリ内の検証スキル | アプリごとの launch、doctor、drive、evidence、cleanup |
| 証拠ディレクトリ | cleanup のあとにも残す |
| 決定ログ | 既定ではコミットしない。置き場所は `decisions.tsv` または `.audit/<task-slug>.tsv` |

### コンポーネント図

```mermaid
flowchart TB
  subgraph plugin["公開プラグイン"]
    mode["poteto-mode"]
    books["22 playbooks"]
    worker["poteto-agent"]
    sicko["comment-sicko"]
    correct["correct"]
    ver["create-verification-skill"]
    formal["create-formal-verification-skill"]
    chart["statechart"]
    setup["setup-pstack"]
  end
  mode --> books
  mode --> worker
  mode --> sicko
  mode --> correct
  mode --> ver
  mode --> formal
  formal --> chart
  chart --> tlc["TLA+ TLC"]
  chart --> lean["Lean 4"]
  setup --> cursorRule["Cursor のルールファイル"]
  setup --> claudeRule["Claude Code のルールファイル"]
  ver --> fmap["feature map"]
  talkCdp["Chrome DevTools Protocol"] --> ver
  talkBomb["Bombadil"] --> ver
  talkOuter["Grok Bot の routine"] --> cloud["クラウド上のエージェント"]
```

図の下段 3 つ（Chrome DevTools Protocol、Bombadil、Grok Bot の routine）は、講演が挙げた外部の道具と外側ループです。pstack の package 依存ではありません。Bombadil から検証スキルへの矢印は「UI をプロパティで試すことも実行時検証の一種」という対応を示すもので、スキルが Bombadil を同梱するという意味ではありません。

| 要素名 | 説明 |
|---|---|
| poteto-mode | 入口。受け取ったチャットがプレイブックと todo と委譲を持つ |
| poteto-agent | プレイブック手順の中で直接起動するサブエージェントの既定の型。プレイブック自体はこの型に任せない |
| comment-sicko | `/no-comments` が差分または対象ファイルへ掛ける検査役のエージェント |
| statechart | TLA+ または Lean 4 を選び、Mermaid の図と report を書く |
| setup-pstack | 予算と役割モデルを書き、毎回同じファイルを上書きする |
| Chrome DevTools Protocol | 講演で、エージェントが人と同じくアプリを観察する例 |
| Bombadil | 講演で挙げた UI のプロパティテスト。リポジトリは MIT |
| Grok Bot の routine | 内側が安定したあとの起動側。公開 API は示されていない |

## データ

pstack が扱うデータを、概念モデルと情報モデルで示します。属性は README と各 SKILL.md にあるものだけです。

### 概念モデル

```mermaid
flowchart TB
  manifest["PluginManifest"] --> skill["Skill"]
  skill --> playbook["Playbook"]
  skill --> principle["Principle"]
  assignment["ModelAssignment"] --> skill
  skill --> generated["VerificationSkill"]
  generated --> feature["FeatureMapEntry"]
  skill --> formal["FormalCheck"]
  formal --> chartOut["ChartReport"]
  skill --> decision["DecisionRow"]
  skill --> rule["LintRule"]
```

| 要素名 | 説明 |
|---|---|
| PluginManifest | plugin.json。名前、版、著者、ライセンス、スキーマ |
| Skill | `pstack/skills/<name>/SKILL.md`。frontmatter が無いと登録されない |
| Playbook | `poteto-mode/playbooks/<kebab>.md`。手順は todo の先頭へそのままコピーする |
| Principle | `principle-*` の 24 ディレクトリ。ルーターは短い索引をタスク開始時に読む |
| ModelAssignment | 役割、モデルのスラグ（識別子）、予算ラベル、世代の目印 `# defaults: 3` |
| VerificationSkill | 対象アプリ用に生成するスキル。節は Launch、Doctor、Drive、Evidence、Cleanup、Helpers |
| FeatureMapEntry | 機能ごとに 4 つの見出しを持つ |
| FormalCheck | 道具、対象ファイル、同期した commit、性質の平文 |
| ChartReport | TLA+ または Lean の出力一式 |
| DecisionRow | 決定ログの 1 行。証拠はポインタで持つ |
| LintRule | 規則と、それを強制する仕組みの対 |

### 情報モデル

```mermaid
classDiagram
  class PluginManifest {
    name
    version
    license
    schema
    homepage
  }
  class Skill {
    directoryName
    description
    disableModelInvocation
  }
  class Playbook {
    kebabTitle
    purpose
    steps
  }
  class Principle {
    shortName
    oneRule
  }
  class ModelAssignment {
    role
    slug
    budgetLabel
    defaultsGeneration
  }
  class VerificationSkill {
    launch
    doctor
    drive
    evidence
    cleanup
    helpers
  }
  class FeatureMapEntry {
    subFeatures
    userPath
    harnessDrive
    gotchas
  }
  class FormalCheck {
    tool
    coverageFiles
    syncCommit
    propertySentence
  }
  class ChartReport {
    chartMmd
    reportMd
    factsFormat
    exitCode
  }
  class DecisionRow {
    ts
    phase
    decision
    why
    evidence
    result
  }
  class LintRule {
    mistakeClass
    enforcement
    exceptionReason
    expiryDate
    humanApproval
  }
  PluginManifest "1" --> "*" Skill : bundles
  Skill "1" --> "*" Playbook : routes
  Skill "1" --> "*" Principle : indexes
  ModelAssignment --> Skill : overrides
  VerificationSkill "1" --> "*" FeatureMapEntry : seeds
  FormalCheck --> ChartReport : renders
  Skill --> DecisionRow : appends
  LintRule --> Skill : pairs
```

クラス図の属性名は手順の要約です。次の表は、属性ごとに、ファイル上の実際のキー、値、列名、出力ファイル名のうち該当するものを示します。

| 要素名 | 説明 |
|---|---|
| PluginManifest.version | この版では `0.15.51` |
| PluginManifest.schema と著者 | JSON のキーは `$schema`（`https://agent-plugins.org/schemas/1.0.0/plugin.schema.json`）。著者は入れ子の `author.name` |
| ModelAssignment.budgetLabel | `large — xhigh reasoning`、`medium — high reasoning`、`small — medium reasoning` |
| ModelAssignment.defaultsGeneration | 現行の目印は `# defaults: 3`。無いファイルは古いセットアップ |
| FeatureMapEntry の 4 見出し | `Sub-features`、`How to get to it (user POV)`、`Driving it with <harness>`、`Gotchas` |
| DecisionRow の列 | ts、phase、decision、why、evidence、result。ts は ISO8601 |
| ChartReport の中身 | TLA+ は `chart.mmd`、`report.md`、`tlc.out`。ルール違反の経路がチャートから落ちたときは `tlc-RULE.out`。Lean は `chart.mmd` を書かず、`lemmas.mmd`（最大 60 ノード）、`report.md`、`facts.json`（`format` フィールドは数値の `1`）。`proof.mmd`（最大 40 ブロック）は定理に tactic があるときだけ |
| Principle.oneRule と Playbook.purpose | ディレクトリと本文の要約で、frontmatter のキーではない |
| Skill.disableModelInvocation | ファイル上のキーは `disable-model-invocation`。付くスキルと付かないスキルがあり、`setup-pstack` には無い |
| LintRule.expiryDate | 例外は違反行に理由、期限、人の承認を書く |
| FormalCheck.syncCommit | 検証がコードと一致すると確認した commit。覆われたコードが変わったら再確認する |

プレイブック 22 件のファイル名は、authoring-a-skill、autonomous-run、autopilot-full、autopilot-stack、babysit、bug-fix、eval、feature、hillclimb、investigation、multi-phase-plan、opening-a-pr、pause-safely、perf-issue、prototype、refactoring、runtime-forensics、session-pickup、shipping、trace-forensics、visual-parity、worktree-cleanup です。

## 導入

導入は、プラグインの追加と、役割モデルのルールファイルの作成です。対象アプリ用の検証スキルは、導入のあと `/create-verification-skill` がリポジトリ内に書きます。

### 前提

- Cursor では `/add-plugin` が使えること。
- Claude Code では marketplace を追加したあと、プラグイン ID `pstack@cursor-plugins` を入れます。
- Claude Code では、第三者 marketplace の自動更新は初期状態でオフです。
- pstack 自体を編集する人だけが、リポジトリルートでハーネス生成スクリプトを再実行します。利用者の導入では不要です。

### Cursor への導入

README の導入は次の 1 行です。

```text
/add-plugin pstack
```

`/poteto-mode` は、タスクを打つ前に `/` メニューから選ぶと、そのメッセージへ付きます。ターンをまたいで常時有効にするには、メニューで選んだあと Option+Enter（macOS）または Alt+Enter（Windows）でカスタムモードにします。通常の Enter はその 1 メッセージだけです。README は [skill をカスタムモードにする節](https://cursor.com/docs/skills#using-a-skill-as-a-custom-mode) を指し、Agents ウィンドウと CLI の両方で使えると書いています。

### Claude Code への導入

```text
/plugin marketplace add cursor/plugins
/plugin install pstack@cursor-plugins
```

コマンドとエージェントには接頭辞が付きます。`/poteto-mode` は `/pstack:poteto-mode` です。モデルルールの出力先は `~/.claude/rules/pstack-models.md` で、frontmatter は書きません。`CLAUDE.md` や `AGENTS.md` に役割行を置かない、と [Claude Code adapter](https://github.com/cursor/plugins/blob/aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb/pstack/docs/harness/claude-code.md) が指定しています。

自動更新をオンにするには、`/plugin` の marketplaces タブで `cursor-plugins` を選び、enable auto-update を選びます。一度だけ更新するコマンドは次です。

```text
claude plugin update pstack@cursor-plugins
```

Cursor 専用の手順（Automations、クラウドエージェント自体が要る段）は、Claude Code では `Skipped in Claude Code: <step>. <reason>.` の 1 行を残して次へ進みます。スキップした段の出力（URL やキー）を後の段が使うときは、プレースホルダを置き、その 1 行で名前を挙げます。Bugbot は扱いが分かれます。PR に付いた既存の Bugbot コメントは通常のレビューとして処理し、Bugbot の起動・待機・設定の段だけを、PR に Bugbot のチェックもコメントも無いときにスキップします。`gh pr create` はスキップ対象ではありません。

### モデル予算の初期設定

`/setup-pstack`（Claude Code では `/pstack:setup-pstack`）が、検出できたモデルに合わせてルールを書きます。予算の選択肢のラベルは次の 3 つです。

```text
large — xhigh reasoning
medium — high reasoning
small — medium reasoning
```

ルールが無いときの既定は large です。Cursor では `~/.cursor/rules/pstack-models.mdc` を `alwaysApply: true` で書き、全体の既定を上書きします。先頭は frontmatter で、続けてコメントと役割行です。

```text
---
description: pstack per-role model choices (overrides skill defaults)
alwaysApply: true
---
# pstack model configuration. One line per role. Delete a line to fall back to the skill default.
# `inherit-parent` or `auto` as a value: the role runs on the parent chat model (omit Task `model` and spawn `generalPurpose`). Alias entries in a panel list still count toward its fan-out.
# defaults: 3
# budget: large (xhigh)
feature, refactoring: claude-opus-5-5-xhigh-fast
bug-fix: claude-opus-5-5-xhigh-fast
perf-issue: claude-opus-5-5-xhigh-fast
hillclimb: claude-opus-5-5-xhigh-fast
judgment and prose: claude-opus-5-5-xhigh-fast
arena runners: claude-fable-5-2-high, claude-opus-5-5-high-fast, gemini-4-neon-xhigh
arena cross-judge pool: claude-opus-5-5-high-fast, gemini-4-neon-xhigh
swarm workers: claude-opus-5-5-high-fast
interrogate reviewers: claude-fable-5-2-high, claude-opus-5-5-high-fast, gemini-4-neon-xhigh
```

コード、散文、判断の既定スラグは `claude-opus-5-5-xhigh-fast` です。機械的な編集と検証は `claude-opus-5-5-high-fast` です。複数モデルでのレビューは `claude-fable-5-2-high`、`claude-opus-5-5-high-fast`、`gemini-4-neon-xhigh` です。どの役割も xhigh を超えません。Opus 5.5 は常に `-fast` で終わり、Fable と Gemini に fast スラグは書きません。Fable 5.2 をパネルの外で使うのは、利用者の指名があったときか、同じ依頼で Opus 5.5 xhigh が 2 回検査に失敗したあとだけです。難しさだけでは使いません。日常の作業に効くのは、feature、bug-fix などプレイブック名と同じ役割行です。ほかの行は役割ごとに意味が違います。arena runners と interrogate reviewers はリストの 1 項目ごとにサブエージェントが 1 つ走ります。arena cross-judge pool は審査役の候補リストで、審査役は 1 つだけ選ばれます。swarm workers は全ワーカー共通の既定モデルです。

Claude Code への読み替えは、`claude-opus-5-5-xhigh-fast` が `opus xhigh`、`claude-opus-5-5-high-fast` が `opus high`、`claude-fable-5-2-high` が `fable high`、`gemini-4-neon-xhigh` が `inherit-parent`（親チャットのモデルで動かす）です。

古いルールの読み替えも setup にあります。パネル役に限って、`gemini-4-neon-high` と、`gemini-4-neon-*` 以外の `gemini-4-*` は `gemini-4-neon-xhigh` にします。`# budget: unlimited` は `large` にします。

### ハーネス生成物の更新

生成先はリポジトリルートの `harness/pstack/` で、Claude Code が入れる実体はその配下の `harness/pstack/claude-code/` です（marketplace.json の `source`）。pstack を変更したあとは、ルートで次を実行して結果をコミットします。生成物が古いと CI が失敗します。

```text
node scripts/generate-pstack-harness-trees.mjs
```

### 導入時に決める値

| パラメータ | 要否 | 説明 |
|---|---|---|
| プラグイン名 | 必須 | `pstack` |
| Claude marketplace | Claude Code で必須 | `cursor/plugins` |
| プラグイン ID | Claude Code で必須 | `pstack@cursor-plugins` |
| 予算ラベル | 初回の setup | large がスキル既定。medium は推論の強さを 1 段、small は 2 段下げる |
| ルールファイル | setup が書く | Cursor は `~/.cursor/rules/pstack-models.mdc`。Claude Code は `~/.claude/rules/pstack-models.md` |
| statechart の `--out` | 任意 | 新規または空のディレクトリ。省略時の Lean は `FILE.lean` の隣の `<short-theorem>-proof` |
| Lean の版の固定 | Lean モードで必須 | 解決した `lean` と `lake` がすべて `v4.34.1`。`lean-toolchain` の無い単体ファイルも、解決したバイナリが同じ版なら対象 |

兄弟プラグイン `cursor-team-kit` の `/deslop`、`control-ui`、`control-cli` は pstack に同梱されません。README は、一式が欲しい人は並べて入れるよう書いています。

## 使い方

入口はルーター `/poteto-mode` です。個別スキルは、手順がそれを要求したときにルーターが読みます。直接呼びたいときだけ名前を打ちます。

- 欠陥の再現は、`/poteto-mode` に現象と、再現してほしいことだけを渡します。
- 就寝中にスタック（積み上げた PR 群）をマージさせたいときも、同じルーターに完了条件を渡します。ルーターは、大きい作業、複数の領域にまたがる作業、無人の作業を、既存のプレイブックではなく `/figure-it-out` へ回します。この例は無人の作業なので、`/figure-it-out` がこのタスク用の手順を設計します。
- Claude Code ではコマンド名の前に `pstack:` を付けます。

### ルーターの起動

README にある依頼の形です。

```text
/poteto-mode this pr has a subtle bug where the scroll drifts every 750ms even when idle. repro first, then fix and verify.
```

```text
/poteto-mode i'm going to bed. land the stack even if ci flakes. i want everything merged by morning.
```

Claude Code では接頭辞を付けます。

```text
/pstack:poteto-mode
```

ルーターはプレイブックを選び、その手順を todo の先頭へそのままコピーします。プレイブック手順の中で直接起動するサブエージェントの既定の型は `poteto-agent` です。例外が二つあります。一つ目は、モデル設定の interrogate reviewers / swarm workers の役割を使うスキル `interrogate` と `swarm` で、自分で型を指定します。二つ目は、モデル設定の行が `inherit-parent` か `auto` の役割で、親のモデルで動かすため汎用の型（Cursor では `generalPurpose`、Claude Code では `general-purpose`）を使います。Claude Code では `pstack:poteto-agent` と `pstack:comment-sicko` です。`/poteto-help` は相談専用で、作業を開始しません。

ガイドの入口は `pstack/docs/guide/README.md` で、`01-setup.md` から `10-recipes-and-pitfalls.md` までの 10 ページです。

### プレイブックの選び方

| プレイブック | 説明 |
|---|---|
| investigation | 読み取り専用の質問 |
| bug-fix | 再現、原因、実行時の証拠つきの修正 |
| perf-issue | 測った遅さを基準と比較して改善 |
| hillclimb | 一つの指標を仮説と前後測定で上げ、採用ごとに 1 commit |
| runtime-forensics | リーク、アイドル時の CPU、グリッチを計装から見る |
| trace-forensics | cpuprofile、trace、spindump、heap snapshot |
| feature | 名前の付いたデータの形から振る舞いを足す |
| refactoring | 振る舞いを保った構造変更 |
| prototype | 捨てる試作で設計判断を安くする。観察で決着する分岐も含む |
| visual-parity | 二つの実装のピクセル一致 |
| authoring-a-skill | SKILL.md の作成と編集 |
| eval | スキルやプロンプト変更の影響を盲検で見る |
| babysit | PR やスタックをマージ可能へ運ぶ。Cursor 組込の babysit は使わない |
| shipping | 緑のスタックを独立に確認し、連続した確認済み区間を下の PR から順に載せる |
| autonomous-run | 長いタスクを止めずに完了まで運ぶ |
| autopilot-full | 独立 PR を、PR ごとに担当を置いてマージまで運ぶ |
| autopilot-stack | マージせず、確認済み PR を積んで人がレビューする |
| session-pickup | 先行エージェントの作業を引き取る |
| pause-safely | 再開できる形で止める |
| multi-phase-plan | フェーズや積んだ PR にまたがる仕事 |
| worktree-cleanup | マージ済みや放棄された worktree と、古くなった iOS シミュレータを、安全確認のうえで消す |
| opening-a-pr | 他のプレイブックの終わりで、変更を小さく個別に取り込める commit に整理してから PR を開く。題は conventional commits |

通常は 22 のプレイブックから選びます。大きい作業、複数の領域にまたがる作業、無人の作業、どれにも合わない作業は、`/figure-it-out` がそのタスク用の監査できるプレイブックを設計します。

### 繰り返しミスを構造へ戻す

`/correct` は、直近の commit、revert、レビュー、エージェント向け指示、ワークアラウンドのコメントからミスのクラスを作ります。クラスは二度起きたら数えます。直しの順は次です。

1. アーキテクチャで消す。状態の所有者を一つにし、古いやり方を消す。
2. 型で悪い状態を書けなくする。まだコンパイルできるなら、代わりのファイル、型、関数を名指しする lint または CI を置く。そのパターンが既に多いときは、変更が増やしたときだけ失敗させる。
3. 振る舞いをテストする。内部だけ変えて落ちるテストや、振る舞いが壊れても通るテストは直すか消す。
4. 文書とエージェント規則は最後で、判断だけに使う。飛ばしても何も失敗しない規則は、禁止の強制にならない。

新しい検査は、過去の実際のミスで失敗することを示します。ローカルと CI で同じコマンドを走らせます。返答には、クラス、証拠、選んだ段、それより根本の段で塞げなかった理由を含めます。

### コメントを残さない

`/no-comments` は `comment-sicko` を、対象ファイルまたは `main` との差分（作業ツリーを含む）へ掛けます。呼び出し側は comment-sicko の報告と差分を確かめ、アプリケーションコードの編集、範囲外の変更、例外として残すと決めたコメントの削除、削除理由の取り違えを差し戻します。残してよいのは、自分たちが変えられないもの（外部の仕様など）についてのコメントだけです。制約コメント（消すな、文言を変えるな、誰々に相談、など）は、制約を最も安く表せる型、実行時チェック、テスト、CI lint への置き換えを提案し、承認を待ちます。承認されれば、その仕組みに置き換えてからコメントを削除します。承認されなければ、コメントを削除し、制約が未解決だと報告します。無人実行や eval では、対話の承認の代わりに呼び出し側の事前承認が要ります。

### 実行時検証スキルを作る

`/create-verification-skill` は、アプリの表面、起動、操作、観察、隔離の方法をリポジトリから調べ、`.cursor/skills/verify-<app>/SKILL.md` を書きます。Claude Code では同じ役割のパスが `.claude/skills/` です。frontmatter の形は次です。

```yaml
name: verify-app
description: Names the app, the surface, and when to reach for the skill.
```

`verify-app` は形の見本で、実際の name は `verify-` にアプリ名を続けます。本文の節は Launch、Doctor、Drive、Evidence、Cleanup、Helpers です。feature map（機能ごとの操作地図）は `.cursor/skills/verify-<app>/features/README.md` と、機能ごとのファイルです。最初は 3 から 5 機能です。各ファイルの見出しは次の 4 つだけです。

```text
Sub-features
How to get to it (user POV)
Driving it with <harness>
Gotchas
```

スキル内の例ディレクトリは架空の Notes アプリです。作ったスキル自体が動くかは、引き渡し前に一巡させて確かめます。Doctor は「このインスタンスを操作する価値があるか」を答える読み取り専用の点検で、プロセスが動いているか、版やビルドが正しいか、ポートを自分が持っているか、認証が有効かを見ます。launch、doctor、地図にある機能を一つ drive（一つで足ります。地図は後の実行で残りを通すためにあります）、証拠の保存、cleanup を一度実行し、cleanup のあとも証拠が残っていることを確認します。一方、製品の変更を検証するときは、変更が触る地図上の経路をすべて通します（トラブルシューティングの「検証の証拠が消える」を参照）。維持は `/maintain-verification-skill` です。

### 形式検証と状態図

`/create-formal-verification-skill` は、コードから最も強い検証対象を選びます。悪いイベント順はモデル検査が向き、その既定は TLA+ です。メモリ安全性、オーバーフロー、データ構造の不変条件は、コード上の検証器を使います。その言語に検証器が無ければ、手で書いた関数モデルではなく生成入力で実コードを試します。条件は、性質を弱めて通さない、頼まれるまで製品コードを変えない、壊した変種で失敗できる、の 3 つです。TLA+ のときは次のエージェントに `/statechart` を名前で読ませ、コマンド、オプション、パスは生成スキルへコピーしません。これらはリリースと機械で変わるためです。

作図コマンドのランタイムは、Node 22.18 以降の 22 系、Node 23.6 以降、Bun 1.1.5 以降、Deno 2.0 以降です。Windows ネイティブの案内は Node だけです。

```text
node --disable-warning=ExperimentalWarning <skill dir>/scripts/statechart.ts
```

TLA+ の起動形は次です。初回は mise で TLC と Java を入れるため、ネットワークが要ります。

```text
<skill dir>/scripts/statechart SPEC.tla [--config FILE] [--view FILE] [--out DIR]
```

Lean 4 の起動形は次です。定理名は完全名か、ファイル内で一意なドット付き接尾辞です。

```text
<skill dir>/scripts/statechart FILE.lean THEOREM [--view FILE] [--tactics] [--out DIR]
```

TLA+ の状態数の予算は、TLC が数えた 500 です。500 を超えるとバグ経路だけを描き、ルールが壊れていなければ `chart.mmd` を書きません。最初の違反のあとの再実行は、異なる状態 100,000 で止まります。モデルがコードを表すときは、各バグ経路を実コードで再生します。起きなければ、モデルの方が間違っています。

Lean の終了コードは次のとおりです。

| 終了コード | 意味 | 次にすること |
|---|---|---|
| 0 | 証明が閉じており、Lean 標準の公理（`propext`、`Classical.choice`、`Quot.sound`）以外に依存していない | 作図コマンドの監査条件は満たした。図は独立したビルドや公理検査の代わりにならないので、それは別に行う |
| 1 | 証明に未完了や信頼できない近道が残っている（`sorry` による仮置き、失敗ステップ、開いたゴール、`native_decide` や `Lean.ofReduceBool` によるネイティブ計算、独自公理） | 監査の発見として証明を見直す |
| 2 | 入力や環境の問題（不正な引数、壊れた `--view`、証明の隙間を隠そうとするビュー、非対応の版、`module` ヘッダ、見つからないか一意でない定理、`checkAxioms` または `checkTree` の失敗） | 引数、ビュー、版を直して再実行する |
| 130 / 143 | SIGINT / SIGTERM で中断し、何も書かない | 再実行する |

Lake パッケージでは、先に一時ディレクトリへコピーします。checkout のまま `lake setup-file` すると、gitignore される `.lake/` と、無いときは `lake-manifest.json` が書かれます。

### 判断の記録

`/show-me-your-work` は、長い作業の判断を TSV に残します。列は ts、phase、decision、why、evidence、result で、テンプレートは `references/decision-log-template.tsv` です。ヘルパーの引数は次の並びです。

```text
scripts/log.sh <logfile> <phase> <decision> <why> <evidence> <result>
```

既定の置き場所は作業ディレクトリの `decisions.tsv`、並行するときは `.audit/<task-slug>.tsv` です。既定ではコミットせず、レビュアーが軌跡を必要とするときだけコミットします。追記専用で、既存ログへ足す実行の最初の行の phase は `start` です。

## 運用

運用は、プラグインの版を追うこと、生成ツリーを古くしないこと、検証地図と形式検証をコードの変更に追従させること、長い実行の記録を残すことの 4 つです。

- 入れた版を維持する更新と、開発者が pstack 自体を直したあとの生成を分けます。
- 検証地図と形式検証は、覆っているコードが変わった commit を目印に再実行します。
- 長い実行の記録は TSV に残し、既定ではリポジトリへ入れません。

### プラグインの更新

Claude Code は第三者 marketplace を自動更新せず、入れた版のまま残ります。一度更新するときは `claude plugin update pstack@cursor-plugins` です。常に追うなら marketplaces タブで auto-update を有効にします。

Cursor 側は `/add-plugin` で入れたプラグインの更新操作に従います。手順の正は、利用者が入れた版のツリーです。この記事のコマンド例は 0.15.51 の README です。それより新しい main の断片を、0.15.51 の手順へ混ぜないでください。

### 検証マップの維持

`/maintain-verification-skill` は、アプリの変化に地図を合わせる役です。利用者の経路で証明する、dry-run という名前を信じずファイルとネットワークと git ref を見る、起動したものだけを止める、証拠を teardown の外に残す、という規則は、作成スキルの Evidence と Cleanup の節に書かれています。

### 形式検証の維持

`/maintain-formal-verification-skill` は、前回確認した commit から覆っているコードが変わったときに、モデル、ハーネス、性質を合わせて再実行し、失敗が検証側のずれか製品のバグかを判定します。同期 commit は、新しい commit で検証がコードを表すと確認したあとだけ進めます。TLA+ の結果読解は `/statechart` の名前に依存させ、フラグの写しを生成物へ残しません。

### 長い作業の見守り

無人実行や複数フェーズの作業では `/show-me-your-work` を足します。書く行は、分岐、単位の完了、撤回、blocker、ゲートの修正に限り、すべての操作は書きません。ループは反復ごとに 1 行です。

実行の終わりの監査は 3 段です。まず実行者が、その実行のトランスクリプトと行を照合します。誤った行は消さず、正しい内容の行を追記して置き換えます。次に、作業したモデルとは別ベンダーのモデルのサブエージェントに、ログとトランスクリプトを読ませ、根拠の弱い判断、証拠の無い検証、後から見て危うい選択を挙げさせます。自己レビューでは代わりになりません。最後に、返答の末尾に `Attention` 節を置き、`reviewed by <model>` の行と指摘を並べます。トランスクリプトを別ベンダーのモデルが読むので、機密を含むリポジトリでは送り先を確認してください。Claude Code のトランスクリプトは `~/.claude/projects/<slug>/<session>.jsonl` で、slug はワークスペースパスの `/` と `.` を `-` にしたものです。他のワークスペースは読みません。

PR の状態確認は babysit、確認済み区間を下から載せるのは shipping、PR を積むのは autopilot-stack が担当します。Cursor 組込の autopilot は、pstack の中では PR 状態の担当にしません。

### 生成ツリーの鮮度

`pstack/` を編集する開発者は、`node scripts/generate-pstack-harness-trees.mjs` の結果を同じ変更に含めます。CI は `harness/pstack/` が古いと失敗します。利用者は生成物を手でコピーしません。

## ベストプラクティス

### 修正の順序

- 同じ指摘の二度目は、文書ではなく lint、メタデータ、実行時チェック、スクリプトへ移します。
- 新しい禁止は、新しい出現だけを落とす検査から始めます。
- 内側のループが安定する前に、外側の自動マージを足しません。

同じ指摘が二度目に文書へ書かれそうになったら、lint、メタデータ、実行時チェック、スクリプトのいずれかに移します。これは原則 "Encode Lessons in Structure" と `/correct` に共通する考え方です。文書の再掲で終わらせると、次のエージェントは強制の無い規則を飛ばせます。

新しい禁止は、まず新しい出現だけを落とす lint から始め、古い出現の掃除はそのあとにします。講演の締めも、検証を強くしてから自動化する、内側のループがスロップを出すなら自動化はスロップとトークンを増やすだけ、という順序です。

### 内側のループを先に固める

外側のファズ、修正、自動マージは、PR が既定で良く、製品コードの多くが深い人のレビューを要しない、という前提のうえで話されています。前提の無いリポジトリで外側だけを真似ると、講演が警告した状態になります。

コードベース側のガードは、エージェントがコピーする新しいコードの型になります。講演では Dune の制約が二つ紹介されました。

- 製品コードでの useEffect の禁止。一部の Dune API の中では許可する。
- トップレベルを `electron-renderer` と `electron-main` の二つに分け、その間の import を依存グラフの解析と lint で禁じる。

後者は、Cursor で main スレッドのコードを renderer へ import して、長いタスクと操作の引っかかりが出た事例への対応です。

### 散文は最後

判断が残る指示だけを rules と skills に残します。コメントで「なぜこの回避が正しいか」を書くと、次のエージェントはその回避をコピーします。

講演ではこの例として Cursor のタイマーの事例を挙げています。setTimeout、requestAnimationFrame、requestIdleCallback が、VS Code の命令的な API と React の宣言的な描画の衝突を塞ぐ近道として使われ、タイマーの生成と破棄がメジャー GC と操作の引っかかりにつながりました。コメントがその近道を正当化したため、タイマーが広がったと話しています。Grok Bot でこの教訓として明示したのが、コメントの約 99% 禁止です。

測定値を出す変更には pstack の benchmark-checklist を使います。UI、IDE、ブラウザ、Electron、web の操作確認は control-ui、CLI と TUI は control-cli です。この二つは `cursor-team-kit` にあり、pstack には同梱されません。

## 注意点

講演の数値と公開実装を読むときに、取り違えやすい点をまとめます。

### 資料の記載と実態

| 対象 | 記載 | 実態 | 読み方 |
|---|---|---|---|
| 本人の月間 PR | 発話は先月 3,000（機械文字起こしでは "3,000 ploy crust" と認識される）。2,000 とする紹介記事もある | 講演ページのスライドでは 2026-10 月に 3,127 | 2,000 ではなく、スライドの 3,127 と発話の概数 3,000 を使う |
| チームの月間 PR | 発話は 11,000。クリップ説明文も 11,000 と revert around 0.5% | スライドでは 2026-10 月のマージ済み PR が 10,926。発話の「本番へ出荷」と同じ数え方かは未確認 | 11,000 は 10,926 を丸めた概数として読む |
| revert rate | about half a percent | 分母となる PR の範囲は公開されていない | 監査済みの値として引用しない |
| トークンの 70% | 検証に 70% という数字が引用される | 発言者は Cindy Sridharan。Tan は自分の利用の大半が検証だと述べた | Tan の計測値として引用しない |
| 性能の比較 | 他のエージェント UI よりずっと速い | 他製品との比較表は公開されていない。公開されているのは同じ製品の 5 月との比較で、改善と悪化の両方がある | 他製品との比較は本人の評価として読む |
| 所属 | クリップ題とスケジュールは SpaceXSI。スライドフッターは Principal Engineer と SpaceX の表記 | 2026-12-06 時点で雇用を示す一次文書は確認していない | 肩書は資料名を添えて書く |
| 文字起こし | 機械認識は Grabbot、TA plus、agents.mmd、ploy crust のように崩れる | 文脈上、Grok Bot、TLA+、AGENTS.md、pull requests に対応する | 認識文字列を正式名称として検索しない |
| プラグインの時点 | 講演は 2026-11-11。ツリーは動き続ける | この記事の手順は 2026-12-04 の 0.15.51。`/no-prose` と `/reframe` のレシピはこの commit で入った | 講演スライドに無いスキルを当日の実演機能として扱わない |
| ライセンス | plugin.json と `pstack/LICENSE` は MIT | 2026-12-06 の GitHub API では `cursor/plugins` の license フィールドが null | モノレポ全体が MIT とは書かない |
| 星の数 | 記事ごとに異なる星数が書かれる | 2026-12-06 時点で stars 21,999、forks 2,769 | 記事の星数を現在値として扱わない |
| Dune | 発話にあるのは useEffect 禁止と、renderer / main 間の import 禁止 | ソースも API 一覧も公開されていない | 発話にないインターフェースを補完しない |
| feature map の例 | スキルが Notes アプリの地図を同梱する | テンプレートであり、Grok Bot の機能一覧ではない | 例のポート番号や CLI 名を製品仕様として扱わない |
| statechart のフラグ | 解説記事がコマンドを生成スキルへ写すことがある | create-formal-verification-skill は、フラグとパスをコピーするなと書く | 生成スキルには `/statechart` という名前だけを残す |
| 同梱範囲 | `/deslop` や control-ui を pstack のコマンドとして案内する記事がある | README は `cursor-team-kit` の所属だと書く | 未導入だとコマンドは無い |
| 外側ループ | ファズして直し、マージまで自動と読める | 発話は内側が良いことが前提で、Grok Bot の製品紹介も兼ねる | 前提の無いリポジトリへそのまま移さない |
| 他の PR 件数 | 2026-10 月を 19,260 PR とする要約動画がある | スライドはチームのマージ済み PR を 10,926 とする | スライドの 10,926 を使う |
| 検査の個数 | スライドの階段グラフは、7 月の 7 から 11 月 1 日の 167 へ増える | 講演ページは、エージェントへの修正指示を lint ルールか設計変更に変えた結果として説明している。何を 1 件と数えるかの定義は示されていない | 増加の傾向として読み、件数の定義は確認してから引用する |
| ドキュメント検索 | DeepWiki の `cursor/plugins` はモノレポ全体を指す | pstack 単体の説明ではない | pstack の手順は GitHub の README と SKILL.md を正にする |

## トラブルシューティング

pstack を入れた開発者が作業中に見る症状と対処です。

### コマンドが見つからない

- Claude Code では接頭辞が付きます。`/poteto-mode` のままだと解決しないので、`/pstack:poteto-mode` を使います。
- `/deslop`、`control-ui`、`control-cli` は pstack の外です。`cursor-team-kit` を追加します。
- `/poteto-help` は作業を開始しません。開始は `/poteto-mode` です。
- Claude Code で、読んだ README にあるコマンドが手元に無いときは、入れた版が main より古いことが多いです。自動更新が初期オフのためです。一度なら `claude plugin update pstack@cursor-plugins` で更新します。

### 1 メッセージでスキルが外れる

- `/` メニューから選んで Enter すると、そのメッセージだけに付きます。
- ターンをまたぐときは Option+Enter または Alt+Enter でカスタムモードにします。
- README は `/loop` と組み合わせる使い方も書いています。

### 生成コピーが古く CI が落ちる

- `pstack/` だけを変更し、`harness/pstack/` を再生成していないと CI が失敗します。
- リポジトリルートで `node scripts/generate-pstack-harness-trees.mjs` を実行し、生成物を同じ変更に含めます。
- プラグイン利用者は、このスクリプトを導入手順に含めません。

### モデルルールがセッションに乗らない

- Cursor のパスは `~/.cursor/rules/pstack-models.mdc` で、`alwaysApply: true` です。
- Claude Code のパスは `~/.claude/rules/pstack-models.md` で、frontmatter はありません。
- `# defaults: 3` が無いファイルは古いセットアップです。既存の行は尊重され、`/setup-pstack` の再実行が一度案内されます。
- Claude Code で Cursor 専用の段が来たら、スキップの 1 行を残して次の段へ進みます。そこで止めません。

### 状態図コマンドが拒否する

| 症状 | 原因 | 対処 |
|---|---|---|
| `.tla` で exit 2 | `--tactics` は Lean 専用 | TLA+ では `--tactics` を外す |
| `.lean` で exit 2（引数や版） | `--config` は TLA+ 専用。版が `v4.34.1` でない | フラグをモードに合わせ、解決した `lean` と `lake` を `v4.34.1` に揃える |
| `.lean` で exit 2（定理やファイル） | 定理名が見つからないか一意でない。unsafe や定理でない。ファイルが `module` ヘッダ | 定理を完全名で指定する。`module` ヘッダの無いファイルを対象にする |
| `.lean` で exit 2（検査） | `checkAxioms` または `checkTree` の不変条件が失敗 | 抽出結果の整合が取れていない。ビューを外して再実行し、残るならコマンド側の問題として扱う |
| ビューで exit 2 | ビューが対象定理、sorry、失敗ステップ、独自公理、ネイティブ計算、未証明に依存する補題を隠そうとした | そのノードは隠さない。隠してよいのは、隙間の無い補助補題だけ |
| `--out` で exit 2 | 出力先が新規でも空でもない | 空のディレクトリを指定する |
| チャートが無い | TLA+ の状態が 500 を超え、ルール違反も無い | モデルを縮める。`report.md` に状態数は残る |
| ルールが未検査と出る | 最初の違反のあとの再実行が 100,000 状態の上限に達したか、エラーで止まった。未検査のルールは成り立つとも破れるとも決まっていない | 壊れたルールを外すかモデルを縮めて、残りを検査する |
| TLA+ で exit 1 | ルールが破れた（バグ経路が見つかった） | 図のバグ経路を実コードで再生する。性質を弱めて 0 にしない |
| Lean で exit 1 | sorry、失敗ステップ、開いたゴール、ネイティブ計算、独自公理 | 監査の発見として扱う。性質を弱めて 0 にしない |
| exit 130 または 143 | SIGINT または SIGTERM | 出力は書かれていない。再実行する |
| 図のバグが実コードで起きない | モデルがコードを表していない | コードを直す前にモデルを直す |
| 初回の TLA+ が道具不足で止まる | TLC と Java の mise 導入にはネットワークが要る | ネットワークを許可して再実行する |

### 検証の証拠が消える

- cleanup が証拠ディレクトリまで消すと、引き渡し条件を満たしません。証拠のパスを teardown の外に書きます。
- プロセス名で kill すると、関係ないプロセスを止めます。起動したものだけを止めます。
- 製品の変更を検証するとき、地図がその機能に別の入口も挙げているのに、便利な入口一つだけで証明すると、その証明は未完了です。
- 代役の環境で証明したセットアップ段は、実ターゲットで走るまで未検証です。スキルにその段を列挙します。

### ルール表があるのに同じミスが繰り返す

- AGENTS.md や rules に書いた禁止事項の各行に、対応する lint や CI が無いと、`/correct` はその行を再発とみなします。たとえば「useEffect を使わない」と書くだけで lint が無ければ、同じ変更の中で lint や型など、より根本の段へ移します。
- 例外に理由、期限、人の承認が無いと、例外が新しいコピー元になります。
- コメントで回避を正当化すると、`/no-comments` の対象になり、次のエージェントのコピー元にもなります。

## まとめ

- 講演 "All Code Is Slop (Except Mine)" は、エージェント環境への信頼を、コードベース、静的解析、検証、散文、人間のレビューの 5 帯で積み上げる考え方を示しました。
- pstack はその内側のループを公開した Cursor / Claude Code 向けプラグインで、ルーター `/poteto-mode` が 22 のプレイブックから手順を選び、todo に固定します。
- 繰り返すミスは `/correct` で、アーキテクチャ、型と lint、振る舞いテスト、文書の順に、できるだけ根本の段で塞ぎます。
- 実行時検証と形式検証（TLA+ / Lean）の結果は、人が読める証拠と図にして、レビューの量を減らします。
- 外側の自動化は、内側の PR が既定で良くなってから足します。講演の数値は出典と母数を添えて読みます。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

### 講演

- [All Code Is Slop (Except Mine) 公式クリップ](https://www.youtube.com/watch?v=O_zcc6Xl12g)
- [CODE Summit ライブ配信](https://www.youtube.com/watch?v=ZZ19zhYnDKY)
- [大会公式の講演ページ（スライドの説明文つき）](https://ai.engineer/talks/O_zcc6Xl12g-all-code-is-slop-except-mine)
- [大会側の機械文字起こし lauren-tan.md](https://ai.engineer/api/code/reading-download/transcripts/lauren-tan.md)
- [スライド画像 lauren-tan-3835.jpg](https://ai.engineer/reading/code-2026/images/lauren-tan-3835.jpg)

### 公開実装

- [cursor/plugins の pstack ディレクトリ（0.15.51 のコミット）](https://github.com/cursor/plugins/tree/aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb/pstack)
- [pstack README（0.15.51）](https://github.com/cursor/plugins/blob/aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb/pstack/README.md)
- [plugin.json](https://github.com/cursor/plugins/blob/aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb/pstack/plugin.json)
- [Claude Code adapter](https://github.com/cursor/plugins/blob/aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb/pstack/docs/harness/claude-code.md)
- [no-comments](https://github.com/cursor/plugins/blob/aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb/pstack/skills/no-comments/SKILL.md)
- [setup-pstack](https://github.com/cursor/plugins/blob/aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb/pstack/skills/setup-pstack/SKILL.md)
- [create-verification-skill](https://github.com/cursor/plugins/blob/aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb/pstack/skills/create-verification-skill/SKILL.md)
- [poteto-mode](https://github.com/cursor/plugins/blob/aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb/pstack/skills/poteto-mode/SKILL.md)
- [statechart](https://github.com/cursor/plugins/blob/aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb/pstack/skills/statechart/SKILL.md)
- [pstack LICENSE](https://github.com/cursor/plugins/blob/aa9d1dfec8a1e0a24e6cd71fb4f85d8ce66e75cb/pstack/LICENSE)
- [プラグインスキーマ](https://agent-plugins.org/schemas/1.0.0/plugin.schema.json)
- [Cursor の skill をカスタムモードにする節](https://cursor.com/docs/skills#using-a-skill-as-a-custom-mode)

### 関連ツールと人物

- [Lauren Tan の GitHub](https://github.com/poteto)
- [Lauren Tan の X](https://x.com/poteto)
- [Bombadil](https://github.com/antithesishq/bombadil)
- [Bombadil のドキュメント](https://antithesishq.github.io/bombadil/)
- [cursor/plugins](https://github.com/cursor/plugins)
