---
title: "dbt Chartsでエージェントが作った図表をレビュー済みコードにする"
emoji: "📊"
type: "tech"
topics: ["dbt", "AI", "DataEngineering", "AnalyticsEngineering", "Governance"]
published: false
---

dbt Charts は、dbt Labs が 2026年9月16日の dbt Summit 2026 で発表した可視化ツールです。ダッシュボードを宣言的な YAML と SQL で書き、dbt モデルと同じ Git リポジトリ、ブランチ、プルリクエスト、CI に置きます。AI エージェントがチャットに出した図表を、その場限りの出力で終わらせず、人のレビューと自動検証を経た版として残せます。

**ボード** は、1枚のダッシュボード定義です。この記事では、その定義が dbt プロジェクトのどこに置かれるか、静的検証がどこまで守るか、チームに見せる経路をどれにするかを整理します。想定読者は、dbt を基盤にするアナリティクスエンジニア、データエンジニア、そしてエージェントの分析をガバナンス付きで運用したいデータ基盤の担当者です。2026年12月22日時点では、正式版 1.0 の前のプレビュー（pre-1.0）です。

![記事の全体像](/images/dbt-charts-getdbt-dbt-charts-p5_20261223/overview.png)
*この記事の全体像。以下、順に解説します。*

## dbt Chartsとは

**dbt Charts** は、オープンソース（Apache-2.0）のコードファーストな可視化ツールです。パッケージ名は `dbt-charts`、コマンド名は **dct** です。リポジトリは `dbt-labs/dbt-charts` です。Python 製で、リリースにより Python 3.10 または 3.11 以降を使い、3.13 から 3.14 にも対応しています。

クエリ、チャート、レイアウトを dbt プロジェクト内の `charts/*.yml` にテキストで書きます。接続情報と実行制限は、ルートの `dbt_charts.yml` に分けます。チャート定義は 29 種です。

dbt プロジェクトとは次の点で同じ作業単位になります。

| 項目 | 内容 |
|---|---|
| 定義ファイル | `charts/*.yml` にクエリ、チャート、レイアウト。接続と実行制限は `dbt_charts.yml` |
| モデル参照 | ボード内 SQL で `{{ ref('model_name') }}` と `{{ source(...) }}` を使える |
| 接続の再利用 | 既存の `profiles.yml` と、`dbt parse` が作る `target/manifest.json` を使う |
| 静的検証 | `dct validate` はウェアハウスに繋がずに、YAML スキーマとカラムの実在を検査する |
| 影響の逆引き | `dct impact` にカラム名を渡すと、その変更がどのボードに届くかを静的に出す |
| DAG への戻し | `dct exposures` が `models/dbt_charts/exposures.yml` を作り、dbt の Exposure として載せる |
| エージェント配線 | `dct init mcp`、`dct mcp serve`、`dct init skills`、`dct init ci` |
| 出力 | `dct render`、ローカルの `dct serve`、Streamlit 埋め込み、dbt Charts Platform |
| ウェアハウス | Snowflake、BigQuery、DuckDB、Databricks、PostgreSQL、Redshift など |

**Exposure** は、dbt のモデルを下流のダッシュボードやアプリケーションが使っている、と DAG 上に宣言する仕組みです。`dct exposures` はボード定義からその YAML を生成します。生成先は `models/dbt_charts/exposures.yml` です。

**MCP**（Model Context Protocol）は、エージェントが外部のツールを呼び出す接続方式です。`dct init mcp` と `dct mcp serve` は、そのサーバーを dbt Charts 向けに用意します。`dct init skills` は、Claude Code、Cursor、GitHub Copilot、Codex などが読む `.agents/skills/` を配置します。`dct init ci` は、GitHub Actions のワークフローを生成します。

クエリの実行時間には上限を置けます。`dbt_charts.yml` の `execution.max_query_duration_seconds` は、ネットワーク越しのウェアハウス向けです。DuckDB のようなローカルファイルのデータベースでは効きません。`dct` 自身は呼び出し回数を制限しません。クエリを止めるのは、ウェアハウス側と、この実行時間の設定です。

出力と配布は用途で分かれます。`dct render` は `html`、`svg`、`png`、`pdf`、`md`、`terminal`、`text`、`text-data`、`json`、`yaml` を出せます。開発中の確認は `dct serve` です。アプリに埋め込む場合は、Streamlit の埋め込み関数 `st_board()` と `st_project()` です。どちらを呼ぶかの使い分けは、共有経路の選択には使いません。認証付きでホストする経路は、マネージドの **dbt Charts Platform**（`dbtCharts.com`）です。

ボード定義は、`dbt parse` が書いた `target/manifest.json` と突き合わせて静的に検証されます。マージした後の配布先は、ホスト、埋め込み、静的ファイルに分かれます。

```mermaid
flowchart TD
    subgraph dev["開発"]
        Agent["AI エージェント"]
        Human["レビューする人"]
    end
    subgraph repo["dbt プロジェクト"]
        Models["dbt モデル"]
        Manifest["manifest.json"]
        Charts["charts YAML"]
        Exposures["dbt Exposure"]
    end
    subgraph ci["CI"]
        Validate["dct validate"]
        Impact["dct impact"]
    end
    subgraph delivery["配布"]
        Cloud["dbtCharts.com"]
        Streamlit["Streamlit"]
        Static["静的ファイル"]
        Local["dct serve"]
    end
    Agent -->|"YAML と SQL を書く"| Charts
    Models -->|"dbt parse"| Manifest
    Charts -->|"dct exposures"| Exposures
    Manifest --> Validate
    Charts --> Validate
    Charts --> Impact
    Validate --> Human
    Impact --> Human
    Human --> Cloud
    Human --> Streamlit
    Human --> Static
    Charts -.->|"開発時だけ"| Local
```

上の図で `dct serve` へ向かう点線は、開発中のプレビューに限った経路です。`dct validate` がカラムの削除やリネームを見つけるときのコードは `ERR-DBT-MODEL-COLUMN-MISSING` です。モデル変更とボード更新を同じプルリクエストに載せると、図が静かに壊れたまま残る経路を、この検査で切れます。

## 注意点

公式ブログの「AI エージェント向けに構築された分析」「レビュー・テスト・版管理されたコード」は、ツールの狙いを述べています。2026年12月22日時点の仕様には、次の4つの境界があります。

### Semantic Layer は直接クエリできない

**dbt Semantic Layer** は、売上やコンバージョン率のような全社指標を一箇所で定義する層です。計算を担う仕組みの名前が **MetricFlow** です。dbt Charts はモデル変換とこの指標定義の上に視覚化を置く、という位置づけです。ただし 2026年12月時点では、ボードから Semantic Layer を直接クエリする経路は繋がっていません。追跡課題は [dbt-labs/dbt-charts#1](https://github.com/dbt-labs/dbt-charts/issues/1) で、open のまま「Planned, but not yet scheduled」です。

過去には `type: metricflow` や `dbt-charts[metricflow]` による直接クエリがありました。これは初期の整理（v0.6.0、PR #7732）で削除されています。今のボード YAML は、`{{ ref('...') }}` を含む生の SQL でウェアハウスを読みます。

Issue #1 自体が、指標をボード SQL に書き直すとロジックが重複し、定義がずれる、と認めています。Semantic Layer 側の `conversion_rate` を変えても、ボードに書いた `SELECT` には自動では反映されません。画面は古い数字を出し続けます。

`dct validate` が止めるのは、YAML の形と、参照先カラムが存在するかです。フィルタ漏れ、JOIN の重複、Semantic Layer との式の差は、CI では検知できません。`SELECT *` や、マクロでカラムが決まらないクエリは静的検証が効かず、`WARN-DBT-QUERY-COLUMNS-INDETERMINATE` になります。

### dct serve はローカル開発専用

公式ドキュメントは、`dct serve` をローカル開発専用とし、チームや公開向けのホスティングを強く非推奨にしています。認証も、役割に応じたアクセス制御（RBAC）もありません。デバッグページは既定で有効で、トレースやファイルパスが見えます。起動した人のローカル `profiles.yml` にある認証情報が、見た人全員のクエリに使われます。

組織に安全に見せる経路は3つです。有償ホストの dbt Charts Platform、認証を外のアプリに任せる Streamlit 埋め込み、動的なフィルタを諦める `dct render` の静的出力です。共有機能のこの部分は、OSS の CLI だけでは閉じません。

### トークン量の主張に数値はなく、版は pre-1.0 である

公式ブログと公式ドキュメントは、エージェントが扱うトークンが大幅に少ない（significantly fewer tokens）と述べています。削減率や、他方式との比較ベンチマークは、一次資料には見当たりません。

2026年12月22日時点の PyPI 安定版は `0.13.0`、開発プレリリースは `0.13.1.dev` 系です。公開は 2026年9月で、正式版 1.0 の前です。CHANGELOG では、YAML スキーマと CLI サブコマンドの破壊的変更が繰り返されています。`dct validate` を通過したあと、描画時に `ERR-JINJA-ERROR` や、それ以外の描画失敗で落ちる例も、GitHub Issues と CHANGELOG にあります。Jinja は、`{{ ref() }}` のように dbt が SQL を組み立てるテンプレートです。

### 自由なドリルダウン画面ではない

`variables` と `link:` で、あらかじめ宣言したフィルタと画面遷移はできます。非エンジニアが GUI 上でディメンションを切り替え、その場で掘る用途は、設計の対象外です。この境界は、日本語の利用記（TVer Tech Blog、Zenn の michy 氏）でも同様に報告されています。

2026年12月時点で、`dbt-charts` 固有の公開 CVE とセキュリティアドバイザリは確認されていません。これは「脆弱性が今後出ない」という意味ではありません。ホストする経路の認証は、上の共有経路の選択とは別問題です。

## 指標の計算をマートに閉じ込める

Issue #1 が実装されるまで、指標の式をボード SQL に書かせると定義が二重化します。回避はリポジトリの規則で行います。

ビジネス指標の計算は、dbt のマートモデルに置きます。`charts/*.yml` の SQL は、そのマートを `ref` で読み、表示用の列選択、並び替え、フィルタまでにします。集計式、比率、条件付きの件数をボード側へ書き始めたら、Semantic Layer やマートを変えてもボードは追従しません。

CI では `dct validate --strict` を必須にします。`--strict` では警告も失敗です。`SELECT *` は禁止します。カラムが SQL から静的に決まらないと、`WARN-DBT-QUERY-COLUMNS-INDETERMINATE` になり、カラム削除を CI が拾えなくなります。

この規則は、エージェントへの指示とプルリクエストのレビュー基準の両方に置きます。レビューで見るのは、図の見た目より先に、式がマートの外へ出ていないかです。

## 検証が落ちたときに誰が直すか

発表文は、エージェントの図表をレビュー、テスト、版管理されたコードにすると述べます。CI が失敗したときに誰が直すかは、発表の範囲に含まれていません。YAML と SQL と Git でボードを持つ以上、ビジネス側の依頼者が CI のログと YAML を直接は直せません。プルリクエストのレビュー、`dct validate` の失敗修正、上流モデル変更への追従は、アナリティクスエンジニアとデータエンジニアに集まります。

同じプルリクエストでモデルとボードを揃える設計は、少数の重要なボードでは有効です。探索のたびに `charts/` へマージすると、上流のリファクタのたびに多数のボードが `ERR-DBT-MODEL-COLUMN-MISSING` で落ち、ボードを直すまでモデル変更もマージできなくなります。公開から約 3 ヶ月の pre-1.0 であり、数十本を超える規模で 1 年以上運用した保守コストは、公開事例からは確認できません。

運用は次の3点に固定します。

| 規則 | 内容 |
|---|---|
| 昇格の門 | チャットの探索出力と、リポジトリに残す採用済み図表を分ける。再利用する定型ボードと監視ボードだけをプルリクエストにする |
| 持ち主と棚卸し | 各 `charts/*.yml` に、修正の持ち主、有効期限、廃止条件を書く。参照されないボードは定期的に消す |
| 修正の委譲 | CI の失敗を人が手で直し続けない。エージェントに検査結果を渡して修正のプルリクエストを作らせ、人はレビューに限る |

エージェントへ渡す検査結果は、`dct validate --json` です。描画時の失敗まで見るときは `dct render --diagnostics-json` を足します。どのボードが壊れるかの範囲は `dct impact` です。人が先に YAML を編集する運用にすると、修正責任がレビューから実装へ戻ります。

検証コマンドの終了コードは、CI の分岐に使えます。`0` は成功、`1` は検証かコンパイルの失敗（`--strict` の警告を含む）、`2` は CLI 引数が不正です。描画のときは別です。1枚のチャートの失敗がそのチャートだけに分かれ、他のチャートは描画を続けます。ウェアハウスの結果が切り捨てられたなどの警告は、`ERR-WAREHOUSE-RESULT-WARNING` で失敗として明示されます。

## 共有経路の選び方

チームに見せる手段は、導入前に1つ決めます。`dct serve` は開発者の手元に限る、が前提です。

| 見る人の条件 | 経路 |
|---|---|
| 定例のスナップショットで足り、操作は不要 | `dct render` の HTML、PDF、PNG |
| 操作とログインが必要で、すでに Streamlit がある | Streamlit への埋め込み（`st_board()` または `st_project()`）。Streamlit in Snowflake を含む |
| 認証、役割、複数人の作成をホスト側に寄せる | dbt Charts Platform（`dbtCharts.com`） |

Platform のクラウド認証は、`dct cloud login`（ブラウザで認可するログイン）か、環境変数 `DCT_CLOUD_TOKEN` です。2026年12月22日時点の料金は正式提供の前の暫定で、最初の 3 Create seats が無料、Viewer は人数制限なし、とされています。**Create seat** はボードを作る席、**Viewer** は閲覧の席です。この席数は変わる可能性があります。Enterprise 契約では、稼働率の SLA、企業ログイン（SSO）、利用者の自動同期（SCIM）、監査ログ出力が対象です。Fivetran との合併や dbt 側の製品移行に伴い、dbt Charts の製品としての置き場所は流動的です。

行ごとの閲覧制限を、OSS を自分でホストするだけで完結させたい場合は、この3経路の前提を満たしません。その要件が先にあるなら、既存の BI 側の権限モデルを残します。

見た目は、組み込みテーマ5つとカスタムテーマで決まります。組み込みは `clarity`、`paper`、`vivid`、`neon`、`stark` です。利用記（Qiita の 2026-12-05 の記事、TVer Tech Blog、Exture）では、既定テーマだと日本語のラベルや数値、日付が折り返しや見切れを起こしやすく、フォントとレイアウトをカスタムテーマで調整した、と報告されています。

試す入口は3つです。手順は [Quickstart](https://docs.getdbt.com/docs/dbt-charts/quickstart)、仕様は [公式ドキュメント](https://docs.dbtcharts.com/)、ブラウザだけで構文を見るなら [Playground](https://play.dbtcharts.com) です。

## 既存の可視化ツールとの違い

選定で見る差は、定義の置き場所、dbt との距離、指標の単一性、共有の仕方、探索の自由度、エージェントがファイルを編集しやすいか、の6点です。

| 基準 | dbt Charts | Evidence | Lightdash | Rill | Looker (LookML) | Metabase / Superset |
|---|---|---|---|---|---|---|
| 定義 | YAML と SQL（`charts/*.yml`） | Markdown と SQL | dbt の `schema.yml` 拡張と Web UI | YAML と SQL（独自の Metrics View） | LookML と Git | GUI が中心 |
| dbt との距離 | 同一リポジトリ、同一プルリクエスト、`ref()`、`profiles.yml` | 出力テーブルを参照する程度 | dbt の YAML から指標を読む | 出力データの取り込み | LookML で定義し直しやすい | ウェアハウスへ別接続 |
| 指標の単一性 | Semantic Layer は未対応（Issue #1） | SQL ベース | dbt YAML 上の独自メトリクス | Rill の Metrics View | LookML 自体が指標層 | ツール内の定義が残りやすい |
| 共有 | Platform、Streamlit、静的出力。`dct serve` は開発専用 | 静的サイト | 常駐する Web アプリ | ローカル DuckDB または Rill Cloud | エンタープライズの SaaS | 常駐する Web サーバー |
| 非エンジニアの探索 | 宣言済みのフィルタと遷移 | 読み物に近い | セルフサービス向き | 高速なスライス | 権限付きの Explore | セルフサービス向き |
| エージェント | YAML、MCP、`.agents/skills` が公式の導線 | Markdown だが Svelte が混ざる | 主戦場は人向け GUI | 中程度 | LookML の記述コストが高い | GUI の状態は Git で追いづらい |

一次資料は dbt Labs のブログ、`dbtcharts.com`、GitHub の `dbt-labs/dbt-charts` です。探索性の評価は、TVer Tech Blog と Zenn の michy 氏の利用記にも沿っています。日本語圏では、Claude Code と組み合わせた BigQuery、Snowflake、Athena での動作が、クラスメソッド DevelopersIO とエクスチュアの記事で報告されています。

dbt Charts を選ぶ条件は次のとおりです。

- エージェントに図表を作らせ、採用したものだけをプルリクエストと CI で固定したい。
- モデルのカラム変更とボード更新を同じプルリクエストに揃え、`dct validate` と `dct impact` で破損を見つけたい。
- チーム共通の固定 KPI や、データ品質の監視ボードを軽く配りたい。

次の条件では、Lightdash や Looker など既存の BI、または Semantic Layer を先に残します。

- ビジネス側が GUI でディメンションを切り替え、その場で原因を探したい。
- 全社の指標定義を、Issue #1 の解決を待たずに Semantic Layer へ強制したい。
- 複雑な RBAC や行単位の閲覧制限を、OSS のセルフホストだけで完結させたい。

## 固定ボードから始める

最初の導入は、本番の BI を置き換える範囲にしません。データ品質の監視か、エンジニアチーム内の定型 KPI を 1 本か 2 本に限ります。構文の確認は Playground から始められます。

着手前に、次の4つをリポジトリの規則として書きます。

1. 自然言語のアドホック集計は、チャットか既存のセルフサービス BI に残します。繰り返し参照する採用済みの図表だけを `charts/*.yml` にします。
2. 指標の式はマートに置きます。ボード SQL は薄い `SELECT`、表示用のソート、フィルタまでにし、`SELECT *` を禁止し、`dct validate --strict` を必須にします。
3. `dct init ci` でプルリクエスト検証を入れ、`dct exposures --check` で dbt の DAG との差を見ます。各ボードに持ち主と、残すか捨てるかの基準を書きます。
4. 共有経路を先に決めます。定例レポートは `dct render`、操作と認証が必要なら dbt Charts Platform か既存の Streamlit です。

Semantic Layer を既に運用している場合は、どの指標をマートへ実体化するか、どの探索を Lightdash や Looker に残すかを、表にしてからパイロットに入ります。

推奨を見直すタイミングは2つです。Issue #1 が閉じ、ボード YAML から Semantic Layer の指標を直接クエリできるようになれば、マートへ事前集計する規則は緩められます。`dbt-charts` が v1.0 になり、`dbtCharts.com` の正式な価格と SLA が決まれば、共有経路と適用範囲を再評価します。

## まとめ

dbt Charts は、エージェントが作った図表を YAML と SQL として dbt プロジェクトに置き、プルリクエストと `dct validate` に載せるツールです。2026年12月時点では Semantic Layer へは直接繋がらず、`dct serve` はチーム共有に使えません。

繰り返し見る固定ボードに限り、集計はマートへ閉じ、CI と共有経路を先に決めて始めるのが、今の仕様に対する使い方です。本番 BI の置換や、指標定義の自動的な単一化は、この範囲に含まれません。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [dbt Charts: Analytics built for AI agents](https://www.getdbt.com/blog/dbt-charts-analytics-built-for-ai-agents)（dbt Labs、2026-09-16）
- [dbt-labs/dbt-charts](https://github.com/dbt-labs/dbt-charts)
- [Support the dbt Semantic Layer as a query source（Issue #1）](https://github.com/dbt-labs/dbt-charts/issues/1)
- [CHANGELOG.md](https://github.com/dbt-labs/dbt-charts/blob/main/CHANGELOG.md)
- [dbt Charts Documentation](https://docs.dbtcharts.com/)
- [Quickstart for dbt Charts](https://docs.getdbt.com/docs/dbt-charts/quickstart)
- [dbt Charts Platform](https://dbtcharts.com)
- [dbt Charts Playground](https://play.dbtcharts.com)
- [dbt-charts on PyPI](https://pypi.org/project/dbt-charts/)
- [dbt Charts で Snowflake 上の dbt モデルを YAML だけでダッシュボード化してみた](https://dev.classmethod.jp/articles/dbt-charts-snowflake-dbt-model-yaml-dashboard/)（クラスメソッド DevelopersIO、かわばた氏、2026-09-20）
- [dbt Charts で Athena の dbt モデルからダッシュボードを作ってみた](https://dev.classmethod.jp/articles/dbt-charts-athena-dbt-model-yaml-dashboard/)（クラスメソッド DevelopersIO、kasama 氏、2026-10-12）
- [dbt ChartsでダッシュボードまでAIに作ってもらう](https://www.ex-ture.com/blog/2026-09-25-0401)（エクスチュア、大石氏、2026-09-25）
- [【dbt Charts】dbtモデルをそのまま可視化できるdbt Chartsの使用感と使い所](https://zenn.dev/michy/articles/0fb8d5a5d7661425)（Zenn、michy 氏）
- 三浦氏『dbt-charts を触ってみた 〜 導入手順と所感、Lightdash とのすみ分け 〜』（TVer Tech Blog、2026-09-29。個別記事の URL は未確認）
- 『dbt Chartsの図表、日本語だとちょっと微妙…？をなんとかしてみた』（Qiita、2026-12-05。個別記事の URL は未確認）
