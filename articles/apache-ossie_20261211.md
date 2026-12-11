---
title: "Apache Ossieで注文数を定義し、Python SDKと検証器で確かめる"
emoji: "🦘"
type: "tech"
topics: ["Apache", "SQL", "YAML", "Python", "BI"]
published: false
---

BI ダッシュボードと AI アシスタントで注文数をそろえるには、どの表のどの列を、どの単位で数えるかを共有する必要があります。Apache Ossie で注文数を YAML に定義し、Python で読み戻し、検証器で定義を確かめます。次に、複数の表を扱う問い合わせで、交換先のエンジンに何が求められるかを見ていきます。

![注文数をモデル化し、検証器とPythonで確かめる流れ](/images/apache-ossie_20261211/overview.png)

## Apache Ossieとは

Apache Ossie（旧 Open Semantic Interchange）は、データの業務上の意味をツール間で交換するための仕様です。この意味を記した文書をセマンティックモデルと呼びます。注文の例なら、データセットは注文表、フィールドは注文 ID、指標は注文数です。次元は地域や注文日のような集計の切り口です。

仕様を共通化すると、各ツールは Ossie 形式との読み書きを実装して、別のツールに同じ指標の定義を渡せます。本稿は 2026年12月11日時点の開発版 `0.3.0.dev0` を対象とします。

## 特徴

| 層 | 共有するもの | 注文分析での使い道 |
|---|---|---|
| Layer 1 | モデルと式言語 | 注文表の粒度（1 行が何を表すか）と注文数の式を定義する |
| Layer 2（Relational） | リレーショナルクエリの意味 | 明細との結合で注文行が増えても、指標を本来の粒度で評価する |
| Layer 3（Wide Table） | 次元・指標・フィルタによる問い合わせの意味 | エンジンに地域と注文数を渡し、モデル上の関係から一意にたどれる結合経路を使う |
| Layer 4 | オントロジー（業務上の概念とその関係） | 「注文」という概念とモデル上のデータを対応付ける |

Layer 2 と Layer 3 はドラフトです。Layer 3 は、同じ意味の Layer 2 クエリと結果が一致するよう定めています。各ツールがどの層を実装しているかで、共有できる範囲が決まります。

## 構造

以下の図では、import と export はモデルの読み込みと書き出し、SDK はモデルをプログラムから扱うためのライブラリを指します。適合試験は、実装の結果を仕様の期待値と照合するテストです。

仕様の文書、モデルの検証器、問い合わせを実行するエンジンはそれぞれ役割が異なります。実データを持つのはデータウェアハウスで、Ossie のモデルはその表やビューを参照します。

式言語の公式文書には、物理データ、その意味を定義する論理層、業務概念を表すオントロジーを積み上げた図があります。先ほどの Layer 1〜4 は仕様の採用範囲を示し、下図はデータをどの抽象度で捉えるかを示します。[式言語の公式文書](https://github.com/apache/ossie/blob/b8040d4b194741254c2f63b0ecdd2f744862acf7/core-spec/expression_language.md)

![下から物理層、論理層、オントロジーを積み上げた公式図](/images/apache-ossie_20261211/ossie_layers.png)

### システムコンテキスト図

```mermaid
flowchart LR
  author["モデル作成者"]
  agent["AI エージェント"]
  bi["BI ツール"]
  ossie["Apache Ossie<br/>交換仕様"]
  warehouse["データウェアハウス"]
  catalog["データカタログ"]
  author -->|"YAML または JSON"| ossie
  bi -->|"import と export"| ossie
  engine["Ossie 対応エンジン"]
  agent -->|"次元 指標 フィルタ"| engine
  ossie -->|"モデルとクエリの意味"| engine
  engine -->|"source が指す表"| warehouse
  catalog -->|"モデル文書の配布"| ossie
```

| 要素名 | 説明 |
|---|---|
| モデル作成者 | セマンティックモデルを YAML または JSON で書く人 |
| AI エージェント | ビジネス用語で指標を選び、Layer 3 の問い合わせを渡す側 |
| BI ツール | 自前のモデル形式を持ち、変換器を介して Ossie と交換する側 |
| Apache Ossie | モデル文書、式、クエリ意味論の仕様 |
| データウェアハウス | `dataset.source` が指す物理表やビューを持つ実行先 |
| データカタログ | モデル文書を配布し、発見の対象にする外部システム |

### コンテナ図

```mermaid
flowchart TB
  subgraph spec["仕様リポジトリ apache/ossie"]
    core["core-spec<br/>モデルと式"]
    query["クエリ仕様<br/>Relational と Wide Table"]
    onto["ontology<br/>概念と写像"]
    sdk["python<br/>Pydantic モデル"]
    validator["validation<br/>validate.py"]
    compliance["compliance と ost（Ossie SQL Test）<br/>適合試験"]
  end
  subgraph spokes["apache/ossie-converters"]
    converters["ベンダー変換器"]
  end
  core --> query
  core --> sdk
  core --> validator
  query --> compliance
  converters --> sdk
  onto --> validator
```

| 要素名 | 説明 |
|---|---|
| core-spec | `spec.md`、式言語、JSON Schema、`spec.yaml` |
| クエリ仕様 | `relational_semantics.md` と `wide_table_semantics.md`。どちらもドラフト |
| ontology | `ontology.md`、`ontology.json`、`mapping.json` |
| python | 文書の読み書きと検証に使う Pydantic v2 モデル |
| validation | スキーマ、参照、式の検査とポータビリティ報告 |
| compliance と ost | 式・ポータビリティ・問い合わせのケースと `.ost` ランナー |
| ベンダー変換器 | Ossie と各ツール形式の import / export。別リポジトリ |

### コンポーネント図

ポータビリティは式や設定を別のツールへ移して使える度合いです。

Layer 1 のモデル文書を、検証器と Python SDK がどう読むかの分解です。

```mermaid
flowchart TB
  document["モデル文書<br/>YAML または JSON"]
  schema["ossie-schema.json"]
  loader["共有 YAML ローダ"]
  semantic["意味検査<br/>名前 参照 式"]
  report["ポータビリティ報告"]
  model["OssieSemanticModel"]
  document --> loader
  loader --> schema
  schema --> semantic
  semantic --> report
  loader --> model
```

| 要素名 | 説明 |
|---|---|
| モデル文書 | ルートに `version`、`name`、空でない `datasets` を持つ 1 モデル |
| ossie-schema.json | 構造の機械可読スキーマ。検証器の既定スキーマ |
| 共有 YAML ローダ | 重複キーを拒否する。JSON は `.json` だけを JSON として読む |
| 意味検査 | スキーマ通過後に、名前の一意性、参照、SQL 式を見る |
| ポータビリティ報告 | `--report` のとき、フィールドと指標を「トップレベルの `sql`」「`sql` が無く `ANSI_SQL` を含む」「それ以外」の件数で出す。拡張は件数、置き場所、ベンダー別件数、文書のキーと値の文字数に占める割合 |
| OssieSemanticModel | Python SDK のセマンティックモデル型。旧 `OssieDocument(...)` の役割 |

## データ

### 概念モデル

図の入れ子は、どの要素をどこに記述するかを表します。AGG は、指標を問い合わせの集計単位で評価する演算です。オントロジー文書はセマンティックモデルとは別ファイルです。新規の写像文書は `ontology_ref` と `semantic_model_ref` で両文書を参照します。非推奨の `ontology_mappings[].semantic_model` だけが、埋め込むモデルを完全なコア文書にします。

```mermaid
flowchart TB
  subgraph model["SemanticModel"]
    subgraph dataset["Dataset"]
      field["Field"]
      dmetric["DatasetMetric"]
    end
    relationship["Relationship"]
    mmetric["ModelMetric"]
  end
  expression["Expression"]
  extension["NonportableExtension"]
  aicontext["AiContext"]
  field --> expression
  dmetric --> expression
  mmetric --> expression
  model --> extension
  dataset --> extension
  field --> aicontext
  mmetric --> aicontext
  relationship --> dataset
  mmetric -->|"AGG dataset.metric"| dmetric
```

| 要素名 | 説明 |
|---|---|
| SemanticModel | 1 ファイルに 1 つ。識別子は `name` |
| Dataset | 事実表または次元表に相当する論理データセット |
| Field | 行レベルの属性。集計の入力、グループ、フィルタに使う |
| DatasetMetric | そのデータセットの行、または `source` のメジャーから作る指標 |
| ModelMetric | `dataset.field` で書く指標。複数データセットを組み合わせてよい。単一データセットの修飾参照も置ける |
| Relationship | 2 つのデータセットのフィールド等価。多対多は無い |
| Expression | 移植可能な `sql` と、任意の方言バリアント |
| NonportableExtension | `vendor_name` とオブジェクト `data` |
| AiContext | 指示、同義語、例示質問 |

### 情報モデル

属性はコア仕様のスキーマ表に載るものです。Python では関係の YAML キー `from` だけがコンストラクタ引数 `from_dataset` になります。相手側は YAML も Python も `to` です。

```mermaid
classDiagram
  class SemanticModel {
    string version
    string name
    string description
    string_or_object ai_context
    list datasets
    list relationships
    list metrics
    list nonportable_extensions
  }
  class Dataset {
    string name
    string source
    list primary_key
    list unique_keys
    string description
    string_or_object ai_context
    list fields
    list metrics
    list nonportable_extensions
  }
  class Field {
    string name
    Expression expression
    string datatype
    string display_name
    string label
    string description
    string_or_object ai_context
    object dimension
    object extended_metadata
    list nonportable_extensions
  }
  class Metric {
    string name
    Expression expression
    string datatype
    string display_name
    string description
    string_or_object ai_context
    object extended_metadata
    list nonportable_extensions
  }
  class Relationship {
    string name
    string from_dataset
    string to
    list from_columns
    list to_columns
    string cardinality
    string_or_object ai_context
    list nonportable_extensions
  }
  class Expression {
    string sql
    list nonportable_dialects
  }
  class DialectEntry {
    string dialect
    string expression
  }
  class Extension {
    string vendor_name
    object data
  }
  SemanticModel "1" --> "many" Dataset : datasets
  SemanticModel "1" --> "many" Relationship : relationships
  SemanticModel "1" --> "many" Metric : model_metrics
  Dataset "1" --> "many" Field : fields
  Dataset "1" --> "many" Metric : dataset_metrics
  Field "1" --> "1" Expression : expression
  Metric "1" --> "1" Expression : expression
  Expression "1" --> "many" DialectEntry : nonportable_dialects
  SemanticModel "1" --> "many" Extension : nonportable_extensions
```

図の `model_metrics` と `dataset_metrics` は、置き場所を分けるための名前です。スキーマのキーはどちらも `metrics` です。

| 要素名 | 説明 |
|---|---|
| SemanticModel.version | 必須。現行ドラフトの値は `0.3.0.dev0` |
| SemanticModel.datasets | 必須かつ空でない配列 |
| Dataset.source | 必須。`database.schema.table` のような物理参照、またはクエリ |
| Dataset.primary_key | 任意。データセットのフィールド名。同じフィールドの重複は不可 |
| Field.expression | 必須。`sql` か `nonportable_dialects` の少なくとも一方 |
| Field.datatype | 任意。不明なら省略。仕様で定めた型名に該当しない場合は `Opaque` |
| Field.dimension | 任意。`is_time` が時間ディメンションのロール |
| Metric | データセット配下とモデルルートで同じ構造。参照できる名前が違う |
| Relationship.cardinality | 任意。既定は `ManyToOne`。Layer 3 でたどれる方向は ManyToOne が from → to、OneToMany が逆向き、OneToOne が双方向。複数経路はエラー |
| Expression.sql | 唯一のポータブル形。`OSSIE_SQL_2026` |
| DialectEntry | 方言ラベルは自由文字列。Ossie は中身を不透明として扱う |
| Extension.data | オブジェクト。JSON 文字列ではない。非有限浮動小数や日付型の混入はスキーマエラー |

式の中でどの名前を使えるかは、式を書く場所で決まります。以下の source 列は元の表の列、source メジャーは参照元が提供する指標です。

| 書く場所 | フィールドの書き方 | source 列 | source メジャー | 他指標 |
|---|---|---|---|---|
| フィールド式 | source 列。他フィールドは不可 | 識別子そのもの。メジャー列は不可 | 参照できない | 参照できない |
| データセット指標 | 無修飾のフィールド名 | `source.column` | `AGG(source.measure)`。参照元が指標を列として公開する場合だけ。FILTER 句は不可 | 参照できない |
| モデル指標 | `dataset.field` | 参照できない | 参照できない | `AGG(dataset.metric)` だけ。FILTER 句は不可 |
| 関係の列 | 宣言済みフィールド名 | source 列ではない | 使わない | 使わない |

`source` というフィールドを宣言したデータセットでは、データセット指標の `source.column` で参照元の列を指定できません。この書き方で列を使う場合は、フィールドに別名を付けます。

仕様では、`is_time` を省略したときの既定は、`datatype` が `Date`、`Time`、`DateTime`、`DateTimeTz` なら true、それ以外は false です。明示した値は常に優先します。SDK の `is_time_dimension()` は、`dimension` オブジェクト自体が無いフィールドを false にします。


## 構築方法

### リポジトリを取得する

- 仕様、例、検証器、Python SDK、適合試験は `apache/ossie` です。
- 変換器は `apache/ossie-converters` です。サブモジュールに仕様リポジトリをピンします。
- 公式の Python パッケージは PyPI にありません。チェックアウトから使います。

```bash
git clone https://github.com/apache/ossie.git
cd ossie
git checkout --detach b8040d4b194741254c2f63b0ecdd2f744862acf7
```

```bash
git clone --recurse-submodules https://github.com/apache/ossie-converters.git
```

### 開発環境を作る

- 必須コマンドは `uv` と `git` です。Makefile の `UV_REQUIRED_VERSION` は `python/pyproject.toml` の `required-version` を読み、現行は `>=0.9.0` です。
- Python は 3.11 以降です。
- ライセンスヘッダ検査 `make license` と文法テスト `make test-grammar` は Java を使います。通常の検証には不要です。
- `make setup` は `uv sync --directory python` です。

```bash
make version
make setup
```

### 文書を検証する

- リポジトリルートで `validation/validate.py` を実行します。
- 既定スキーマはスクリプトからの相対パスで `core-spec/ossie-schema.json` です。
- `.json` は JSON、それ以外は YAML です。どちらも重複キーを拒否します。
- 終了コードは、全ファイル成功が 0、検証失敗または引数不正が 1 です。警告は終了コードを変えません。
- オントロジーと写像は `--schema` でスキーマを切り替えます。

```bash
uv run --no-project validation/validate.py examples/minimal.yaml
uv run --no-project validation/validate.py examples/tpcds_semantic_model.yaml --report
uv run --no-project validation/validate.py examples/flights.ontology.yaml --schema ontology/ontology.json
uv run --no-project validation/validate.py examples/flights.mapping.yaml --schema ontology/mapping.json
```

写像の検証が通ったら、交換先の変換器が独立した写像文書を読み込めるかも確認します。

すべての文書が検証を通れば終了コードは 0 です。

## 利用方法

読む文書と書く文書で、必須の指定が違います。

| 対象 | 必須 |
|---|---|
| セマンティックモデル | `version`、`name`、空でない `datasets`。各データセットの `name` と `source` |
| フィールド | `name` と `expression`。式は `sql` か `nonportable_dialects` の少なくとも一方 |
| 指標 | `name` と `expression`。同じ条件 |
| 関係 | `name`、`from`、`to`、`from_columns`、`to_columns`。配列の長さと順序は対応する |
| 検証器 | ファイル引数。スキーマはリポジトリ内なら省略できる |
| Wide Table の例示 JSON | `dimensions` か `metrics` の少なくとも一方。両方空は `E_EMPTY_AGGREGATION_QUERY`。`filter` は任意。各項目は文字列か、別名を持つオブジェクト |

### 最小のモデルを書く

- `examples/minimal.yaml` が最小例です。
- この公式例はモデル直下に置く書き方を示します。指標 `order_count` は `COUNT(orders.order_id)` と、データセット名で修飾します。
- データセット指標にするなら、式は `COUNT(order_id)` のように無修飾です。

```yaml
version: "0.3.0.dev0"
name: minimal
description: The smallest useful Ossie semantic model
datasets:
  - name: orders
    description: One row per order
    source: sales.public.orders
    primary_key: [order_id]
    fields:
      - name: order_id
        description: Unique order identifier
        expression:
          sql: order_id
        datatype: Integer
metrics:
  - name: order_count
    description: Number of orders
    expression:
      sql: COUNT(orders.order_id)
```

このモデルの注文数は Layer 3 で `{"metrics":["order_count"]}` と指定できます。Layer 2 で注文表のメジャー列として公開するには、注文数を orders データセット配下の metrics に移し、式を `COUNT(order_id)` にします。この配置なら `FROM model.orders AS o` に対して `AGG(o.order_count)` で評価できます。

### Python で注文数の定義を読み戻す

次の例は、SDK を導入した Python 環境で、仕様リポジトリのルートから実行します。

- 型は `OssieSemanticModel` です。
- `from_ossie_yaml` と `from_ossie_json` が重複キーを拒否します。
- 旧 API の `OssieDocument(...)` と `OssieDocument.from_ossie_yaml(...)` は、セマンティックモデルでは `OssieSemanticModel` に置き換えます。
- オントロジーファイルは `OssieOntologyModel.from_ossie_yaml` です。
- 関係の YAML キーは `from` です。コンストラクタでは `from_dataset` も使えます。

```python
from pathlib import Path

from ossie import OssieSemanticModel

model_text = Path("examples/minimal.yaml").read_text(encoding="utf-8")
model = OssieSemanticModel.from_ossie_yaml(model_text)
order_count = next(metric for metric in model.metrics if metric.name == "order_count")
print(order_count.expression.sql)  # COUNT(orders.order_id)
```

`datasets` は 1 件以上です。空配列はコンストラクタでも拒否します。コンストラクタは `version` を省略でき、既定は `0.3.0.dev0` です。`from_ossie_yaml` が読む文書では `version` が必須です。


### ワイドテーブルで問い合わせる

- Layer 3 は、利用者が結合を書きません。意味は Layer 2 の等価クエリです。実装は、その SQL テキストを生成しなくてよく、同じ結果を返せば足ります。
- 仕様はクエリ構文そのものは定義せず、問い合わせを JSON で表す例を示します。相互運用の JSON はこの形に寄る、と書きます。次元と指標は文字列でも、`field` または `metric` と `alias` を持つオブジェクトでも書けます。
- フィルタは集計前の 1 つの真偽式です。フィールド参照は 1 データセットに限られます。集計、指標参照、ウィンドウは置けません。
- 結果の行順は定義されません。同じ対象が複数の地域に現れると、地域別のユニーク件数の合計は全体のユニーク件数を上回ります。
- 次元も指標も無い問い合わせは `E_EMPTY_AGGREGATION_QUERY` です。指標だけのときは 1 行、次元だけのときは重複を除いた組を返します。

公式の小売モデルでは、orders と returns がそれぞれ customers を多対一で参照します。次は同梱の Ossie SQL Test（OST）が使う入力です。注文と返品の金額を地域別に求め、東部を除きます。

```json
{
  "dimensions": ["customers.region"],
  "metrics": ["orders.total_revenue", "returns.total_returns"],
  "filter": "customers.region <> 'EAST'"
}
```

次のコマンドは、この入力を登録済みの小売モデルに適用し、結果を期待値と照合します。

```bash
uv run --project ost ost -d compliance compliance/wide_table/a04_filter_on_dimension.ost
```

| 地域 | 注文金額 | 返品金額 |
|---|---:|---:|
| NORTH | NULL | 10 |
| WEST | 300 | NULL |

## 運用

モデルを変更したら、まず検証器で文書の構造と参照先を確認します。クエリエンジンの対応を評価する場合には、同じ入力と期待結果を使って仕様への適合を調べます。リポジトリのルートでは、次のコマンドで同梱ツールを検査できます。交換先の BI 製品については、その製品で同じモデルとデータに問い合わせ、列・値・エラーを公式ケースの期待結果と照合します。

```bash
make compliance             # 採点器と試験用モデルを検証
make compliance-query       # 付属 OST で Layer 2 のケースを実行
make compliance-wide-table  # 付属 OST で Layer 3 のケースを実行
```

## ベストプラクティス

注文表だけで定義できる注文数は、データセット内の指標にすると参照範囲が明確になります。複数表のフィールドを組み合わせる指標は、モデル直下に置いて `dataset.field` と修飾します。Layer 3 では各集計の対象表が一つに決まる必要があります。たとえば `SUM(orders.amount) / COUNT(DISTINCT customers.customer_id)` は表ごとの集計を組み合わせます。一方、`SUM(order_lines.quantity * products.price)` は一つの集計の中で複数表の行を参照するため、集計単位が定まらずエラーになります。

交換先でも同じ意味で評価したい計算式は、Ossie の共通 SQL 構文である `OSSIE_SQL_2026` を使い、式の `sql` に書きます。

## 注意点

旧形式のモデルを移す際は、文書の外側にある `semantic_model` を外し、モデルのプロパティをルートに置きます。複数モデルは 1 件ずつファイルに分け、各文書に `version: "0.3.0.dev0"` を指定します。旧 `dialects` 内の式は、共通構文で表せるものを `expression.sql` に、ベンダー固有の式を `expression.nonportable_dialects` に移します。旧 `custom_extensions` は `nonportable_extensions` に改名し、`data` に JSON 文字列を入れていた場合はオブジェクトに展開します。交換先のツールが開発版の形式と必要な層を読み取れるかも確かめてください。とくに時間型の列は、仕様上の既定と Python SDK の判定が異なる場合があります。時間の切り口として使う列には `dimension.is_time` を明示できます。

## トラブルシューティング

| 症状 | 確認する箇所 |
|---|---|
| 主キーの列が見つからない | `primary_key` にはデータセット内で宣言したフィールドの名前を指定する |
| データセット内の指標から別の表を参照できない | モデル直下でフィールドを修飾する。Layer 3 の各集計は対象表を一つに絞る。数量と単価の積なら、明細ごとの値をまとめたビューを一つのデータセットとして集計する |
| Wide Table クエリが `E_CROSS_DATASET_FILTER` を返す | フィルタ内の列を一つのデータセットにそろえる。表をまたぐ条件には Layer 2 のクエリを使う |
| 地域別のユニーク件数の合計が全体と異なる | 同じ対象が複数地域に現れる場合は、全体の粒度で再集計する |

## まとめ

注文数を共有するには、まずモデル文書に注文表の粒度、フィールド、計算式を記述します。導入時は、交換先で文書を往復できるかを確かめ、次に実データに近い注文と明細を使って、結合後も期待する注文数になるかを確認すると、定義と実行結果の両方を評価できます。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [Apache Ossie 公式サイト](https://ossie.apache.org/)
- [コア仕様 spec.md](https://github.com/apache/ossie/blob/main/core-spec/spec.md)
- [層の概要 spec_layers.md](https://github.com/apache/ossie/blob/main/core-spec/spec_layers.md)
- [式言語 expression_language.md](https://github.com/apache/ossie/blob/main/core-spec/expression_language.md)
- [Relational Query Interface](https://github.com/apache/ossie/blob/main/core-spec/relational_semantics.md)
- [Wide Table Query Interface](https://github.com/apache/ossie/blob/main/core-spec/wide_table_semantics.md)
- [JSON Schema ossie-schema.json](https://github.com/apache/ossie/blob/main/core-spec/ossie-schema.json)
- [apache/ossie](https://github.com/apache/ossie)
- [検証器 validation/README.md](https://github.com/apache/ossie/blob/main/validation/README.md)
- [Python SDK python/README.md](https://github.com/apache/ossie/blob/main/python/README.md)
- [最小例 examples/minimal.yaml](https://github.com/apache/ossie/blob/main/examples/minimal.yaml)
- [TPC-DS 例](https://github.com/apache/ossie/blob/main/examples/tpcds_semantic_model.yaml)
- [ost ランナー](https://github.com/apache/ossie/blob/main/ost/README.md)
