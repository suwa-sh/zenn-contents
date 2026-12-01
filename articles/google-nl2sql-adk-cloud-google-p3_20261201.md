---
title: "NL2SQLデータエージェントをADKの3つの指標で採点する"
emoji: "📐"
type: "tech"
topics: ["GoogleCloud", "LLM", "Python", "BigQuery", "AIAgent"]
published: false
---

自然言語の問いを SQL に変換する処理（NL2SQL）を、社内のデータエージェントとして採点する設定を整理します。題材は Google Cloud Blog の [Designing Custom Evaluation Metrics in ADK for NL2SQL Data Agents](https://cloud.google.com/blog/topics/developers-practitioners/designing-custom-evaluation-metrics-in-adk-for-nl2sql-data-agents/)（Rupjit Chakraborty、AI Engineer、公開表記は December 1, 2026）です。実装基盤は Agent Development Kit（ADK。Python パッケージ名は `google-adk`）です。

この記事を読むと、ブログが組み合わせる3つの指標、結果表を比べる関数、`eval_config.json`、`adk eval` のコマンドが分かります。照合した実装は `google/adk-python` の `main` で、`version.py` の `__version__` は `2.15.1` です（2026年12月1日に取得）。同日時点でリポジトリは archived ではなく、default branch は `main`、star は約2.2万です。`pushedAt` の 2026-11-30T23:38:08Z は任意のブランチへの push 日時です。`main` の先端コミットは `6700fc9`（2026-11-30T18:07:36Z）で、メッセージは artifacts の表示名であり、評価コードの更新日ではありません。

![記事の全体像](/images/google-nl2sql-adk-cloud-google-p3_20261201/overview.png)
*この記事の全体像。以下、順に解説します。*

## ADKのNL2SQL評価とは

ブログが置く前提は、企業の NL2SQL が一発のクエリ生成から、ツールを順に呼ぶデータエージェントへ移った、というものです。エージェントはスキーマを見てクエリを検証し、BigQuery のようなウェアハウス上のデータから答えを組み立てます。

合格の見方として、ブログは二つを外します。SQL 文字列が gold SQL（期待する SQL 文）と一致することと、結果表を列名と行の位置で比べる素朴な差分です。代わりに、同じ実行の中で次の3つを組み合わせます。

1. 組み込みの `tool_trajectory_avg_score`。ツール呼び出しの列（trajectory。応答までに呼んだツールの並び）を見ます。ブログの設定は、閾値 1.0、`match_type` は `IN_ORDER`、`ignore_args` は true です。
2. カスタム関数 `semantic_sql_result_match`。ADK の組み込みではありません。最後の `execute_sql_query` が返した `rows` を、gold の行（期待する結果表）と比べます。
3. 組み込みの `rubric_based_final_response_quality_v1`。LLM-as-a-judge（別のモデルに、人が書いた採点文を満たすかを答えさせる方式）です。ブログの閾値は 0.8、judge は `gemini-2.5-flash` です。

`IN_ORDER` は、期待したツール呼び出しが同じ順で現れればよく、その間の別の呼び出しを許します。既定の `EXACT` は、余分な呼び出しも欠けも許さず、公開 criteria はツール名、引数、順序のずれを失敗と書きます。`ANY_ORDER` は順を問わず、間の別の呼び出しを許します。区分の説明は [Evaluation Criteria](https://adk.dev/evaluate/criteria/) にあります。invocation（ユーザーの1回の発話に対するエージェントの実行）ごとに、一致なら 1.0、不一致なら 0.0 で、ケースの点数はその平均です。

`ignore_args` は `ToolTrajectoryCriterion` のフィールドです。2026年12月1日の main の説明は “If True, only tool names are compared; arguments are ignored.” です。既定は False です。ブログが true にするのは、SQL の書き方の差を引数の不一致として落とさないためです。

### 同じ実行に並ぶ指標

ブログが名指しする指標と、ADK が同じ実行で足すものを分けます。`EvalStatus` は指標ごとの状態です。`PASSED` と `FAILED` が合否、`NOT_EVALUATED` は未採点、`INFORMATIONAL` は参考値です。

| 名前 | 出所 | ブログの設定 | 見ているもの |
|---|---|---|---|
| `tool_trajectory_avg_score` | 組み込み | 1.0、`IN_ORDER`、`ignore_args` true | ツール名の列。`ignore_args` が true のとき引数は比べない |
| `semantic_sql_result_match` | ブログのカスタム関数 | criteria の値は 1.0。平均が 1.0 のときだけ overall は `PASSED` | 最後の `execute_sql_query` の `rows` |
| `rubric_based_final_response_quality_v1` | 組み込みの LLM-as-a-judge | 0.8、`gemini-2.5-flash`。例に `num_samples` は無い | ユーザー定義の rubric。公式の Reference-Based（参照回答との一致を根拠にするか）は No |
| `response_match_score` | 組み込み。ROUGE-1（参照文と出力の語の重なり） | 推奨構成には入れない | 最終応答の語の重なり |
| `tool_parameter_match` | main のソースと eval config ガイド。公開 criteria の表には行が無い | ブログは使わない | 期待した引数の部分点 |
| `tool_call_count_v1`、`inference_call_count_v1`、`token_usage_v1`、`invocation_duration_v1` | 効率指標。常時オン | 書かなくてよい。閾値を書くと拒否される | 回数、トークン、所要時間。status は `INFORMATIONAL` |

`semantic_sql_result_match` の JSON の 1.0 は、関数が読みません。関数は `eval_metric` を削除し、各 invocation の平均がちょうど 1.0 のときだけ overall を `PASSED` にします。

効率指標は [Evaluation Criteria](https://adk.dev/evaluate/criteria/) が、`EvalConfig` に書かなくても毎回報告され、合否には使わず、消せないと書いています。閾値を書くと無視されず拒否されます。2026年12月1日の main では、その拒否は `ValueError` です。

設定ファイルが無いときの既定は、`tool_trajectory_avg_score` 1.0 と `response_match_score` 0.8 です。[Why evaluate agents](https://adk.dev/evaluate/) と、main の `eval_config.py` の `_DEFAULT_EVAL_CONFIG` が一致します。criteria を明示したファイルは、その内容が使われます。

### 文字列一致が落とす5つの形

ブログは、Exact String Match（SQL 文字列の一致）と Naive Table Diff（列名と行位置で表を比べること）が、次の5つを不合格にすると書きます。

| 形 | ブログの例 | 文字列一致や素朴な表差分 |
|---|---|---|
| 列の別名 | `prod_sale_rev_fy25` を `Revenue FY2025` と表示する | 不合格 |
| 列の順 | `user_id, email, last_login` と、列を入れ替えた SELECT | 不合格 |
| 順位を要求しない行順 | 同じ `ticket_id` が、実行計画で別の順になる | 不合格 |
| 精度 | `DECIMAL(10, 2)` の `99.50` と、生の `99.5` | 不合格 |
| 余分な列 | `project_name` だけが gold で、予測は担当と期限も返す | 不合格 |

行順について、ブログは SQL 標準が `ORDER BY` の無い結果順を保証しない、と書きます。[BigQuery の標準 SQL](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax) も、`ORDER BY` が無いとき結果順は定義されない、と書きます。順位を明示した問い（ブログの例は top 5）では、そのケースだけ行順を強制せよ、とも書きます。

### 1件の評価が通る経路

1件の評価ケースは、期待の会話と、実際の invocation を、3つの関数へ渡します。

```mermaid
flowchart TD
  caseNode["評価ケース"] --> expected["期待の会話"]
  caseNode --> actual["実際の呼び出し"]
  actual --> traj["tool_trajectory<br/>avg_score"]
  expected --> traj
  actual --> extract["最後の execute_sql<br/>query の rows"]
  expected --> goldRows["期待側の rows"]
  extract --> sem["semantic_sql<br/>result_match"]
  goldRows --> sem
  actual --> rubricNode["rubric_based<br/>final_response<br/>quality_v1"]
  expected --> rubricNode
  traj --> verdict["各指標の<br/>EvalStatus"]
  sem --> verdict
  rubricNode --> verdict
```

カスタム指標の経路では、ADK は関数を呼ぶ前に `eval_metric` を deep copy し、`eval_metric.threshold = None` を代入します（`custom_metric_evaluator.py`）。ブログも、呼ぶ前に閾値を None にし、返した `EvalStatus` を使う、と書きます。このファイルの中では、戻り値を閾値と再比較しません。`local_eval_service.py` は `overall_eval_status` を `EvalMetricResult` へコピーします。

status が `NOT_EVALUATED` でも `INFORMATIONAL` でもないとき、`per_invocation_results` の件数は invocation 件数と一致する必要があります。違うと `ValueError` です。メッセージは “Eval metric should return results for each invocation...” で始まります。

指標の中の例外は、その指標だけ `NOT_EVALUATED` にして、ほかの指標は続けます。推論が例外になると `InferenceStatus.FAILURE` で、指標は走らず、ケースは `FAILED` です。`adk eval` は crashed run を再実行しません。`max_crashed_runs` は、指標の結果を出さずに失敗した run を、ケース失敗の前に何件まで許すかです。既定の 0 は、1件でも crash したらそのケースを失敗にします。crash した run に判定は無く、合格数の集計からは外れます。モデル呼び出しの HTTP 再試行は別設定です。未指定時の `HttpRetryOptions`（再試行回数と待ち時間）は `attempts=7`、`initial_delay=5.0`、`max_delay=120`、`exp_base=2.0`、対象コードは 408、429、500、502、503、504 です。

### 結果表を比べる関数

モジュール名は `nl2sql_custom_metric.py`、登録名は `nl2sql_custom_metric.semantic_sql_result_match` です。`code_config.name` はドット区切りで、最後のドットがモジュールと関数の境です。2026年12月1日の main では `CodeConfig` は `extra=forbid` で、フィールドは `name` だけです。

掲載の `evaluate` は6段です。ブログはコードを節ごとに分けています。ここでは一つのモジュールに繋いでいます。分岐と戻り値の文字列は掲載どおりです。

1. 値の正規化。数値は `precision`（既定 4）で丸めた float です。日付は ISO-8601 です。文字列は strip し、数値に見える文字列も float になります。bool と None はそのままです。
2. 列は値の `collections.Counter` で候補を作ります。列名は見ません。
3. `allow_superset` の既定は True です。予測の列数は gold 以上でよく、余分な列は無視します。掲載の呼び出しは `evaluate(...)` だけで、この引数を渡しません。
4. gold の列と予測の列を、一対一に対応させます。
5. 対応後の行を `collections.Counter` で数えます。行順は見ません。
6. 真偽と、対応した予測列名を返します。ラッパは真なら 1.0 / `PASSED`、偽なら 0.0 / `FAILED` です。全 invocation の平均が 1.0 のときだけ overall は `PASSED` です。

行の取り出しは `get_all_tool_responses` を逆順に歩き、名前が `execute_sql_query` で `response` が真の、最後の呼び出しの `rows` を使います。`rows` が無ければ `[]` です。該当ツールが無ければ `[]` です。同じツールを二回呼ぶと、最後の応答が勝ちます。`results` が空のとき関数は空の `EvaluationResult()` を返し、status の既定は `NOT_EVALUATED` です。

```python
import collections
from datetime import date, datetime
from decimal import Decimal
import itertools
from typing import Any

from google.adk.evaluation.eval_case import ConversationScenario, Invocation, get_all_tool_responses
from google.adk.evaluation.eval_metrics import EvalMetric
from google.adk.evaluation.evaluator import EvalStatus, EvaluationResult, PerInvocationResult

class SemanticSQLEvaluator:
  """Evaluates semantic equivalence between gold and predicted SQL result sets."""

  def __init__(self, precision: int = 4):
    self.precision = precision

  def _norm(self, val: Any) -> Any:
    if val is None or isinstance(val, bool):
      return val
    if isinstance(val, (float, Decimal, int)):
      return round(float(val), self.precision)
    if isinstance(val, (datetime, date)):
      return val.isoformat()
    if isinstance(val, str):
      try:
        return round(float(val.strip()), self.precision)
      except ValueError:
        return val.strip()
    return str(val).strip()

  def evaluate(
      self, gold: list[dict[str, Any]], pred: list[dict[str, Any]], allow_superset: bool = True
  ) -> tuple[bool, str]:
    if not gold and not pred:
      return True, "Both result sets are empty."
    if not gold or not pred or len(gold) != len(pred):
      return False, f"Row count mismatch: expected {len(gold)}, got {len(pred)}."

    gold_cols, pred_cols = list(gold[0].keys()), list(pred[0].keys())
    k, m = len(gold_cols), len(pred_cols)
    if (not allow_superset and m != k) or (allow_superset and m < k):
      return False, f"Column count mismatch: required {k}, got {m}."

    g_mat = [[self._norm(row.get(c)) for c in gold_cols] for row in gold]
    p_mat = [[self._norm(row.get(c)) for c in pred_cols] for row in pred]
    g_cnts = [collections.Counter(r[c] for r in g_mat) for c in range(k)]
    p_cnts = [collections.Counter(r[c] for r in p_mat) for c in range(m)]

    candidates = [[p for p, pc in enumerate(p_cnts) if pc == gc] for gc in g_cnts]
    if not all(candidates):
      return False, "Column value distributions do not match."
    gold_counter = collections.Counter(tuple(r) for r in g_mat)
    for mapping in itertools.product(*candidates):
      if len(set(mapping)) == k:
        if collections.Counter(tuple(r[i] for i in mapping) for r in p_mat) == gold_counter:
          return True, f"Matches via {[pred_cols[i] for i in mapping]}"
    return False, "Row tuples do not align across any column mapping."

def _extract_rows(inv: Invocation) -> list[dict[str, Any]]:
  for resp in reversed(get_all_tool_responses(inv.intermediate_data)):
    if resp.name == "execute_sql_query" and resp.response:
      return resp.response.get("rows", [])
  return []

def semantic_sql_result_match(
    eval_metric: EvalMetric,
    actual_invocations: list[Invocation],
    expected_invocations: list[Invocation] | None = None,
    conversation_scenario: ConversationScenario | None = None,
) -> EvaluationResult:
  """ADK custom metric entry point registered via custom_metrics in eval_config.json."""
  del eval_metric, conversation_scenario
  evaluator = SemanticSQLEvaluator(precision=4)
  results = []
  for actual, expected in zip(actual_invocations, expected_invocations or []):
    matched, _ = evaluator.evaluate(_extract_rows(expected), _extract_rows(actual))
    score = 1.0 if matched else 0.0
    status = EvalStatus.PASSED if score == 1.0 else EvalStatus.FAILED
    results.append(PerInvocationResult(actual_invocation=actual, expected_invocation=expected, score=score, eval_status=status))
  if not results:
    return EvaluationResult()
  overall = sum(r.score for r in results) / len(results)
  return EvaluationResult(overall_score=overall, overall_eval_status=EvalStatus.PASSED if overall == 1.0 else EvalStatus.FAILED, per_invocation_results=results)
```

同梱サンプル `contributing/samples/evaluation/custom_metric/` の `temperature_safety.py` も、合否を `score == 1.0` のときの `PASSED` に置きます。サンプル README は、合否は status から取り、score だけだと `NOT_EVALUATED` のまま不合格扱いになり得る、と書きます。ローカルの `adk eval` の実行には `google-adk[eval]` が要ります。extra が無いと `AgentEvaluator` は読み込めません。その警告は、Vertex の評価を使わないなら無視できる、と初期化が書きます。追加依存には `google-cloud-aiplatform[evaluation]>=2.2,<3` と `rouge-score` などが含まれます。

### 設定ファイルと実行コマンド

`eval_config.json` は次のとおりです。`semantic_sql_result_match` の criteria 値は数値の 1.0 で、関数の登録は `custom_metrics` にあります。rubric 文は `rubric_content.text_property` です。

```json
{
  "criteria": {
    "tool_trajectory_avg_score": {
      "threshold": 1.0,
      "match_type": "IN_ORDER",
      "ignore_args": true
    },
    "semantic_sql_result_match": 1.0,
    "rubric_based_final_response_quality_v1": {
      "threshold": 0.8,
      "judge_model_options": {
        "judge_model": "gemini-2.5-flash"
      },
      "rubrics": [
        {
          "rubric_id": "accurate_and_helpful_summary",
          "rubric_content": {
            "text_property": "The response accurately summarizes the returned SQL rows, and any extra columns provide relevant user context."
          }
        }
      ]
    }
  },
  "custom_metrics": {
    "semantic_sql_result_match": {
      "code_config": {
        "name": "nl2sql_custom_metric.semantic_sql_result_match"
      },
      "description": "Evaluates semantic equivalence between gold and predicted SQL result sets."
    }
  }
}
```

rubric 文は “The response accurately summarizes the returned SQL rows, and any extra columns provide relevant user context.” です。公式の説明は、単純な正しさや参照回答との意味的同値を超えた応答品質の側面、です。Reference-Based は No です。

評価セットの1件は、ユーザーの問い、期待する `execute_sql_query`、gold の `rows`、参照する自然言語の答えを持ちます。ブログの例は列の別名のケースです。結果表の比較が見るのは `tool_responses` の `rows` です。rubric が採点するのは、実行して出た最終回答です。ケースに書いた `final_response` は参照文で、この指標はそれとの一致では採点しません。

```json
{
  "eval_set_id": "nl2sql_eval_suite",
  "eval_cases": [
    {
      "eval_id": "sales_revenue_na_alias_case",
      "conversation": [
        {
          "invocation_id": "turn-1",
          "user_content": {
            "parts": [{"text": "Show product sales revenue for FY25 in the NA region."}],
            "role": "user"
          },
          "final_response": {
            "parts": [{"text": "In NA for FY25, Photon Blaster generated $150,000 and Gravity Boots generated $220,000."}],
            "role": "model"
          },
          "intermediate_data": {
            "tool_uses": [
              {
                "id": "call-1",
                "name": "execute_sql_query",
                "args": {"sql": "SELECT prod_name, prod_sale_rev_fy25 FROM sales WHERE region = 'NA';"}
              }
            ],
            "tool_responses": [
              {
                "id": "call-1",
                "name": "execute_sql_query",
                "response": {
                  "rows": [
                    {"prod_name": "Photon Blaster", "prod_sale_rev_fy25": 150000},
                    {"prod_name": "Gravity Boots", "prod_sale_rev_fy25": 220000}
                  ]
                }
              }
            ]
          }
        }
      ]
    }
  ]
}
```

ブログが示す実行コマンドは次です。エージェント側は `execute_sql_query(sql: str) -> dict` が `{"rows": [...]}` を返す、という前提です。

```bash
PYTHONPATH=. adk eval my_nl2sql_agent nl2sql.evalset.json \
  --config_file_path eval_config.json \
  --print_detailed_results
```

公開ページ [Why evaluate agents](https://adk.dev/evaluate/) が書くフラグは `--config_file_path` と `--print_detailed_results` です。`AGENT_MODULE_FILE_PATH` はファイルではなく、`__init__.py` が `root_agent` を持つ `agent` モジュールを公開するディレクトリです。

## 注意点

ここからは、ブログの文言、公開ページ、2026年12月1日の main が、同じ語で別のものを指す箇所です。定義、分母、計測条件が無い数値は、金額や RPM として読みません。

### トークンコストの範囲

ブログの “zero LLM token cost” は、カスタムの結果比較が決定的である、という範囲の話です。同じ推奨スイートの rubric は judge を呼びます。eval config ガイドは、`tool_trajectory_avg_score` と `response_match_score` の組について “no model involved” と書きます。カスタム関数に ADK が judge を自動では付けません。作者が関数の中で API を呼べば、その呼び出しは作者のものです。ADK 評価の価格表は、evaluate、criteria、custom_metrics にはありません。金額は書きません。

### 公開ページに出ない ignore_args

公開の [Evaluation Criteria](https://adk.dev/evaluate/criteria/) を 2026年12月1日に全文検索すると、`ignore_args` は 0 件です。main の [eval config ガイド](https://github.com/google/adk-python/blob/main/docs/guides/evaluation/eval_config/index.md) も 0 件で、軌跡の要約は “Exact match of tool name and arguments” です。ブログの設定はソースのフィールドには届きます。公開 criteria だけを読むと、そのキーは見えません。

### 閾値の読み先

公式の [Custom metrics](https://adk.dev/evaluate/custom_metrics/) は、例の中で `eval_metric.criterion.threshold` を読み、返した score が 0.8 以上なら pass、と書きます。main の評価器が None にするのは `eval_metric.threshold` です。`EvalMetric.threshold` の説明は、このフィールドは非推奨で `criterion` を使え、です。同じ行では `criterion.threshold` を消しません。数値だけの criteria が `criterion.threshold` を埋めるかは未確認です。掲載関数は `del eval_metric` するので、JSON の 1.0 は合否に使われません。合否は、平均がちょうど 1.0 かどうかです。対応表記 “Supported in ADK Python v1.18.0” は導入の下限であり、現行の `2.15.1` ではありません。他言語の同等ページは、この照合の範囲では未確認です。

空の criteria オブジェクトが、ファイル無しの既定へ戻る、とは `get_evaluation_criteria_or_default` は書いていません。

### judge のモデル名とサンプル数

judge のソース既定は `gemini-2.5-flash` です。`num_samples` の既定は 5 で、ソースは “From experimentation, we have found 5 to be a good default.” と書きます。実験の母数はソースにありません。公開 criteria の JSON 例は `gemini-flash-latest` で、ページ内に `gemini-2.5-flash` は 0 件です。ブログが `num_samples` を書かないとき、ソースの既定 5 が使われます。各 rubric は yes が 1.0、no が 0.0 で、複数回の多数決のあと、rubric 間の平均が invocation の点数になります。[User simulation](https://adk.dev/evaluate/user-sim/) が default として示す JSON も `gemini-flash-latest` で、ソースと eval config ガイドの既定 `gemini-2.5-flash` と違います。

### rubric が証拠にするもの

判定プロンプト（`rubric_based_final_response_quality_v1.py`）は、rubric 文の前に固定の原則を付けます。信頼できる証拠は user_prompt、手続き的に妥当なツール応答、grounding metadata だけです。grounding metadata は、プロンプトが証拠に挙げる三つのうちの一つで、フィールドの中身はこの照合では展開していません。この記事の採否は、その中身を条件にしません。欠陥の例に、必要なツールを呼ばないこと、誤ったまたは欠けたパラメータ、存在しないツールやパラメータ、ツール列の論理エラー、誤ったファイル、誤った論理を含みます。欠陥のある呼び出しの出力は証拠にしません。必要な証拠が欠けると、その rubric の一文は no です。採点の対象は最終回答で、yes はその一文を満たす判定です。最終回答の要約文そのものは証拠にしません。rubric の採点文が、そのケースに当てはまらないときでも yes になり得ます。したがって第3層は、参照回答との業務上の正しさを確定する層ではありません。ツール手続きを LLM がどう見るかには依存します。

### 先頭ゼロと 64-bit の ID

ブログは、先頭ゼロの符号（例は `"02134"`）と 64-bit 整数の ID を文字列のままにするよう注意します。掲載 `_norm` には、その例外がありません。数値に見える文字列は `float` になります。注意の文だけでは実装されません。

### 期待会話が短いとき

掲載関数の `zip` は `strict` がありません。期待側が実際より短いと、返る件数は invocation 件数より少なくなります。status が `NOT_EVALUATED` でも `INFORMATIONAL` でもないため、上の件数検査は `FAILED` ではなく `ValueError` になります。期待が None のときは `expected_invocations or []` が空になり、結果は空の `EvaluationResult()` です。`NOT_EVALUATED` なので、件数検査の対象外です。

`_extract_rows` は `error` キーを見ません。`response` が真で `rows` が無ければ `[]` です。gold も空なら、エラー応答と空の結果がどちらも空同士になり得ます。

### レート、クォータ、保証

`adk eval` 自体の RPM は、評価ページと eval config ガイドには数値がありません。ガイドは `parallelism` を 1 にすると “tight rate limit” に対して直列にできる、と書きます。数値は書きません。main の `cli_tools_click.py` には、公開ページの2フラグのほかに `--num_runs`、`--parallelism`（config も CLI も無ければ 4）、`--eval_storage_uri`、`--log_level`（既定 INFO）があります。[Gemini の rate limits](https://aistudio.google.com/docs/rate-limits) に、`gemini-2.5-flash` の対話 RPM 表はありませんでした。別モデルの RPM や支出上限は、ADK judge の RPM や単価として使いません。

[Vertex のクォータ](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/quotas) が書く Gen AI evaluation service の既定 judge は “Gemini 2.5 Flash” です。1 リクエストが複数の下位リクエストになり得ます。表の値は、評価サービスが 1,000 requests per minute per project per region、同時実行が 20 per project per region、リクエストタイムアウトが 60 秒です。新規プロジェクトの初回は最大 2 分のセットアップ遅延があり得ます。これは評価サービスであり、`adk eval` CLI の RPM ではありません。主に facade 経路、つまり Vertex の評価サービスへ出す指標（`safety_v1`、`response_evaluation_score`、`multi_turn_*_v1`）の話です。今回のツール名の軌跡と、カスタムの結果比較は、この経路の話ではありません。ネイティブの rubric は `LLMRegistry.resolve(judge_model)`（judge のモデル名から、呼び出す実装を決める関数）を使い、ソースは「必ず Vertex が要る」とは書いていません。公開の評価ページは、一部の criteria に Vertex Gen AI Evaluation Service API が要ると書き、`GOOGLE_API_KEY`、または `GOOGLE_CLOUD_PROJECT` と `GOOGLE_CLOUD_LOCATION` に Application Default Credentials、で認証する、と書きます。

ADK OSS の SLA 数値は未確認です。Apache 2.0 第7項の “AS IS” は保証の否定であり、SLA の数値ではありません。judge プロンプトのデータレジデンシー約束は、evaluate、criteria、custom_metrics と facade の docstring の範囲では未確認です。eval 専用の IAM ロール名も未確認です。“Agent Platform User” は [Google Cloud での開始手順](https://adk.dev/get-started/google-cloud/) にある、エージェント実行一般の記述です。評価用 Colab は、評価三ページと `criteria.md` の Colab / notebook が 0 件、`adk-python` main の `.ipynb` が GEPA の 2 件だけ、という検索の範囲では見つかりませんでした。

### 隣の指標からコピーした 0.8

`response_evaluation_score` の値域は 1 から 5 です。隣からコピーした 0.8 は、取り得るスコアがすべて通過する閾値になります。

## 指標が固定する単位

失敗を返す層は、指標ごとに一つへ固定します。汎用ベンチマークの点数は、この単位の代わりにしません。下表はブログの設定を指標ごとに読み分けたもので、Google がこの表を公開しているわけではありません。

| 採点したい単位 | 3層のどれが固定するか | 固定しないもの |
|---|---|---|
| 期待したツール名が、その順で現れたか | `tool_trajectory_avg_score`（`IN_ORDER` かつ `ignore_args` true）。間の余分な呼び出しは許す | 実行の成否、参照した表、スキーマ、結果の意味。誤った SQL でも `execute_sql_query` を呼べば軌跡は通り得る |
| 最後の `execute_sql_query` の行が、正規化後に gold の行の多重集合と一致するか | `semantic_sql_result_match` | SQL テキスト、参照した表の名前、`GROUP BY` の式。値が変わったときだけ粒度の違いは落ちる |
| 両方の `rows` が空か | 同関数が合格にする | 実行エラー。`error` は見ない。gold も空で `rows` が無ければ `[]` 同士で合格し得る |
| 自然言語が、返った行の要約として rubric 文を満たすか | `rubric_based_final_response_quality_v1` のブログの一文 | ユーザーの問いが業務上正しい結果を要求したか。judge は手続きの妥当さを別に見得る |
| 参照した表 | どの層もフィールドとして持たない | `ignore_args` は SQL 文字列ごと捨てる |
| 集計の粒度 | 行の値か行数が変わるとき、第2層が不合格 | 別の `GROUP BY` でもキーと数値が偶然一致すれば第2層は合格し得る。2026年12月1日の実行では、キー文字列が違う一行は `Column value distributions do not match` で不合格 |
| 順位が必要な問いの行順 | ブログ本文は top 5 なら強制せよと書く | 掲載 `evaluate()` に順を見る引数は無い。入替 `(C,3),(A,5),(B,4)` は 2026年12月1日の実行で True |
| 実行成功と空結果の区別 | ツール未呼び出しは第1層が 0 | 呼ばれたあとのエラー応答と、gold が空であることは、第2層では区別しない |

2026年12月1日に掲載アルゴリズムを実行した結果は次のとおりです。

- gold の `revenue` が 10 と 20、予測が `revenue` 999/888 と `note` 10/20。戻り値は True（`Matches via ['note']`）。余分な `revenue` は `allow_superset` の既定で残ります。
- `"02134"` と数値 `2134`、列 `id` の `"100"` と列 `amount` の `100` は True です。`_norm` が数値に見える文字列を float にします。
- 両方空は True です。
- gold が非空で予測が `[]` のときは、行数不一致で False です。

`tool_parameter_match` は、引数を全部捨てる代わりに、引数ごとの部分点と `args_matcher`（一つの引数を `ignore` するか、数値の許容を付ける照合）を使えます。`match_type` の既定は `IN_ORDER` で、軌跡の既定 `EXACT` とは違います。ブログはこの指標を使いません。

## 結果の一致を正しさの代わりにすると何が入れ替わるか

NL2SQL データエージェントの合格は、SQL が返ったことや ROUGE-1 では決めません。ブログの3層は、ツール名の順序、最後の SQL 実行結果の行の多重集合、返った行に対する要約、の三つを別々に採点します。実行成功、参照した表、集計の粒度、空の結果の扱いは、そのどれかの点数から読み取りません。

### その切り分けを支えるもの

- ブログは、有効な SQL の言い換えを `response_match_score` が罰する、として推奨構成から外します。
- `ignore_args` のソース説明は、ツール名だけを比べる、です。[Issue 3434](https://github.com/google/adk-python/issues/3434) は closed（2026-03-06、stale bot。修正としてマージされたとは確認できません）。メンテナ ankursharmas は 2025-11-07 に、当時の実装は関数名と引数の完全一致で、呼び出し id は見ない、と書いています。
- [Discussion 3809](https://github.com/google/adk-python/discussions/3809) は 2026年12月1日時点で open です。見た目は id 以外同じなのに軌跡が 0、という報告です。実験的な自動回答は、引数の完全一致が既定だと述べ、ページは自動回答が誤り得るとも書きます。
- [Issue 4794](https://github.com/google/adk-python/issues/4794) は closed（2026-09-02）です。`EXACT`、`IN_ORDER`、`ANY_ORDER` のすべてが引数一致を要求するため、引数を無視したい、という要望です。クローズ理由が実装であるかは未確認です。現在の main は `ignore_args` を読みます。
- BigQuery が `ORDER BY` 無しの結果順を定義しない、という記述は、順位を要求していない行順が偽陰性になり得る、というブログの文と両立します。掲載コードが順位を採点できることとは別です。
- カスタム指標の合否を status に置く、というブログの文は、`custom_metric_evaluator.py` とサンプル README と一致します。

### 結果一致が入れ替える例

結果の一致を正しさの代わりにすると、次の二つで合格と不合格が入れ替わります。

Tengjun Jin, Yoojin Choi, Yuxuan Zhu, Daniel Kang. “Pervasive Annotation Errors Break Text-to-SQL Benchmarks and Leaderboards.” Proceedings of the VLDB Endowment. DOI [10.14778/3796195.3796206](https://dl.acm.org/doi/abs/10.14778/3796195.3796206)。本文は [ar5iv の HTML](https://ar5iv.labs.arxiv.org/html/2601.08778) を 2026年12月1日に読みました。EX は、予測 SQL と gold SQL の実行結果を比べる精度です。BIRD Dev から無作為に取った 100 例について、16 エージェント全体では、注釈の訂正が平均 16.4 例を False から True へ、平均 8.0 例を True から False へ変えました。SFT CodeS-15B では、gold SQL だけを直したあとに True から False へ落ちた 3 例のうち 2 例（1286、1302）は、エージェントが注釈者と同じ誤り（`COUNT` に必要な `DISTINCT` の欠落）をしていました。EX は訂正前、その共有の誤りを正解にしていました。CHESS では、gold SQL だけの訂正で False から True になった 12 例の 91.7% が、訂正後の gold と一致しました。著者は訂正前の False を偽陰性と書きます。うち 5/12（41.7%。例 310、416、605、1286、1302）は、注釈者が `COUNT` の `DISTINCT` を落としていました。同じ論文の注釈誤差率は、BIRD Mini-Dev が 498 例中 263 例で 52.8%、Spider 2.0-Snow が公開 gold 121 例中 76 例で著者計算 62.8% です。相対 EX の変化は −7% から 31%、順位は −9 から +9 です。CHESS の EX は 62% から 81%（相対 30.6%）です。SFT CodeS-15B は 56% から 52%（相対 7.1% 減）です。この EX の変化は 100 例の部分集合であり、BIRD Dev 全体の確定値ではありません。BIRD 公式リーダーボードが、誤った gold でも EX が正解になると注記しているかは未確認です。

Ruiqi Zhong, Tao Yu, Dan Klein. “Semantic Evaluation for Text-to-SQL with Distilled Test Suites.” EMNLP 2020, pp. 396-411. DOI [10.18653/v1/2020.emnlp-main.29](https://aclanthology.org/2020.emnlp-main.29/)。HTML は [ar5iv](https://ar5iv.labs.arxiv.org/html/2010.02840) を 2026年12月1日に読みました。単一データベースの denotation（SQL を実行したときの結果表）の比較は、意味の違う SQL が同じ結果になる偽陽性を作ります（Figure 1 の prediction 1）。6.1 では、公開された単一データベースの denotation 確認が、neighbor query（gold を一箇所だけ変えた、通常は意味の違うクエリ）の 5% を区別できません。Table 2 は、21 件の dev 提出について、単一 denotation の偽陽性率が mean 6.5%、std 1.0、max 9.0% です。ここでの偽陽性は、一つのデータベースでは gold と同じで、別のデータベースでは違う、というもので、gold が正しい前提です。Jin らの「gold 自体が間違い」とは別です。

ブログは “pair this evaluator with realistic, multi-row test fixtures” と書き、欠陥クエリが偶然通ることを避けよとします。掲載 `evaluate()` が比べるのは、一つの結果表の多重集合です。複数行にしても、データベース状態は一つです。

3層を捨てる反証ではありません。第2層を「業務上正しい」と読むことを弱める反証です。gold の行の正しさと、一つのデータベース状態で足りるかは、指標の外側で決めます。

## まだ決まっていない承認

次は、ブログにも ADK の評価文書にも、担当の割り当てがありません。

- 指標を改訂する人を、モデル担当とデータ所有者のどちらに置くかは書かれていません。ブログは “your own data agent” とカスタム関数の登録を読者に求めます。custom metrics のページは、開発者が Python 関数を書く、と書きます。gold の改訂責任をデータ所有者へ割り当てる文は、この範囲にはありませんでした。
- 数値だけの criteria が `criterion.threshold` を埋めるかは未確認です。
- Issue 4794 のクローズ理由、BIRD 公式リーダーボードの注記、ADK OSS の SLA 数値、judge プロンプトのデータレジデンシー、eval 専用 IAM ロール名、他言語の custom metric ページは未確認です。

解釈として分けると、承認者が違います。これはブログの指定ではありません。

- gold の行、丸め桁、`allow_superset`、空を合格にするか。何が同じ答えかを決めます。データ所有者が承認する対象です。
- 必須のツール順と、`execute_sql_query` という名前。エージェントの契約です。モデル担当が実装する対象です。
- rubric の「有用な追加列」。製品とデータの判断です。`judge_model` の選択はモデル担当です。

## 採用するときの切り分け

1. 合格条件を指標ごとに一つにします。軌跡はツール名の順序です。`semantic_sql_result_match` は、最後の `execute_sql_query` の行の多重集合（正規化後、行順なし、数値文字列は float）です。rubric は、返った行に対する要約と、余分な列の有用さです。判定プロンプトがツール手続きを LLM に見させることは、決定的なスキーマ検査として数えません。
2. 参照した表、集計の粒度、実行成功と空結果の区別が要るなら、別の指標か別の gold を足します。`semantic_sql_result_match` の 1.0 から読み取りません。
3. 順位を問うケースは、掲載 `evaluate()` のままにしません。行順を見る分岐をそのケースだけに足すか、順位用の gold を別に持ちます。
4. 先頭ゼロの符号と 64-bit の ID を文字列のままにするなら、掲載 `_norm` に例外を足してから使います。ブログの注意だけでは実装されません。
5. `response_match_score` と SQL 文字列の完全一致を、主たる合格条件に戻しません。設定ファイルを付け忘れると、ADK 既定で ROUGE-1 の 0.8 が入ります。
6. BIRD や Spider の EX、単一データベースの denotation 点数を、この三つの単位の代わりにしません。gold の誤りと、一つのデータベースでの偶然一致が、その点数に入っています。

逆転条件は二つです。ツール契約が「SQL 文字列そのもの」で、言い換えを不合格にしたい場合は、`ignore_args` true を外すか、`tool_parameter_match` で SQL 引数だけを比べます。順位が業務上の答えそのものである場合は、行順を無視する第2層を、そのケースの合格条件にしません。

## まとめ

NL2SQL データエージェントの `adk eval` は、ツール名の順序、最後の SQL 実行結果の行の多重集合、返った行に対する要約を、別々の指標で採点できます。SQL 文字列の一致と ROUGE-1 は、ブログの推奨構成には入れません。

各点数から読めるものは一つです。軌跡の 1.0 はツール名の順序であり、参照した表でも実行成功でもありません。結果表の 1.0 は、正規化後の行の多重集合であり、gold が業務上正しいことでも、別のデータベースでも同じであることでもありません。rubric の点数は、指定した一文と、judge が手続きをどう見るかであり、参照回答との一致ではありません。

足りない単位は、別の指標か別の gold で足します。順位、先頭ゼロ、64-bit の ID は、掲載関数のままでは採点されません。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- Rupjit Chakraborty. “Designing Custom Evaluation Metrics in ADK for NL2SQL Data Agents.” Google Cloud Blog. December 1, 2026. https://cloud.google.com/blog/topics/developers-practitioners/designing-custom-evaluation-metrics-in-adk-for-nl2sql-data-agents/
- ADK Evaluate. https://adk.dev/evaluate/
- Evaluation criteria. https://adk.dev/evaluate/criteria/
- Custom metrics. https://adk.dev/evaluate/custom_metrics/
- User simulation. https://adk.dev/evaluate/user-sim/
- Google Cloud での開始手順. https://adk.dev/get-started/google-cloud/
- Eval config guide（`google/adk-python` main）. https://github.com/google/adk-python/blob/main/docs/guides/evaluation/eval_config/index.md
- Custom metric sample. https://github.com/google/adk-python/blob/main/contributing/samples/evaluation/custom_metric/README.md
- Vertex generative AI quotas. https://docs.cloud.google.com/vertex-ai/generative-ai/docs/quotas
- Gemini API rate limits. https://aistudio.google.com/docs/rate-limits
- BigQuery Standard SQL query syntax. https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax
- Tengjun Jin, Yoojin Choi, Yuxuan Zhu, Daniel Kang. “Pervasive Annotation Errors Break Text-to-SQL Benchmarks and Leaderboards.” PVLDB. https://dl.acm.org/doi/abs/10.14778/3796195.3796206
- 同論文の HTML. https://ar5iv.labs.arxiv.org/html/2601.08778
- Ruiqi Zhong, Tao Yu, Dan Klein. “Semantic Evaluation for Text-to-SQL with Distilled Test Suites.” EMNLP 2020. https://aclanthology.org/2020.emnlp-main.29/
- 同論文の HTML. https://ar5iv.labs.arxiv.org/html/2010.02840
- `google/adk-python` Issue 3434. https://github.com/google/adk-python/issues/3434
- `google/adk-python` Discussion 3809. https://github.com/google/adk-python/discussions/3809
- `google/adk-python` Issue 4794. https://github.com/google/adk-python/issues/4794
