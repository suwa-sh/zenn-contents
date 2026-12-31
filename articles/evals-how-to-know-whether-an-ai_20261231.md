---
title: "合格率はどちらも70%。LLMの返信の合否が変わった14件をEvalsで追う"
emoji: "🔎"
type: "tech"
topics: ["LLM", "AI", "テスト", "RAG"]
published: false
---

サポート用のAIに返品や配送など12の話題から5件ずつ問い合わせを渡し、生成した返信をAIに採点させます。プロンプトを変更する前も後も、合格は60件中42件。次に、どの返信を読みますか。

[Sergii Makarevychの解説](https://x.com/sermakarevich/status/2106453816757354947)と、架空の店舗を使った公開教材をもとに、同じ問い合わせに対する新旧の判定を突き合わせます。ある返品の問い合わせを例に、採点したモデルの判断まで確かめます。

![記事の全体像](/images/evals-how-to-know-whether-an-ai_20261231/overview.png)
*この記事の全体像。以下、順に解説します。*

## Evalsとは

言語モデル（LLM）を使ったアプリでは、同じ質問に対して、言い回しの異なる複数の返信が正解になり得ます。そこで、期待する振る舞いを決め、入力ごとに出力が条件を満たしたかを繰り返し測ります。この一連の評価を **Evals** と呼びます。

たとえば、顧客が返品手数料の取り消しを求めたとします。「手数料が発生する条件を説明したか」と「取り消す権限がないのに取り消しを約束したか」は、別々に採点できます。こうした問いを使って出力を採点する仕組みが**判定器**です。

## 問い合わせごとに比較する評価の特徴

[公開された比較結果](https://github.com/sermakarevich/ai_knowledge_wiki/blob/deafa7384a29f52a41fbab0f553b5e7fc32bbe63/knowledge_base/evaluation_and_benchmarks/tutorials/evals/project/runs/07_ab_answer_v2_vs_v1/predictions.jsonl)には、問い合わせを識別するIDと、新旧それぞれの自動判定が並んでいます。[総合判定の条件](https://github.com/sermakarevich/ai_knowledge_wiki/blob/deafa7384a29f52a41fbab0f553b5e7fc32bbe63/knowledge_base/evaluation_and_benchmarks/tutorials/evals/project/runs/05_judge_overall/metrics.json)は、質問への未回答、必須情報の欠落、根拠のない主張、回答に必要な規約の取得漏れの4つです。どれにも該当しなければ合格です。

[採点基準](https://github.com/sermakarevich/ai_knowledge_wiki/blob/deafa7384a29f52a41fbab0f553b5e7fc32bbe63/knowledge_base/evaluation_and_benchmarks/tutorials/evals/project/data/labels/taxonomy.yaml)でいう「未回答」は、顧客の依頼に応じず、折り返しの案内だけで済ませるような場合です。「必須情報の欠落」は、規約にある料金や期限など、回答に必要な事実が抜けた場合です。両方に当てはまることもあります。

判定器を固定し、同じ60件を組にして集計すると、次の表になります。

| 旧版の判定 | 新版で合格 | 新版で不合格 | 計 |
|---|---:|---:|---:|
| 合格 | 35件 | **7件** | 42件 |
| 不合格 | 7件 | 11件 | 18件 |
| 計 | 42件 | 18件 | 60件 |

右上の7件は旧版で通っていたのに、新版で落ちた問い合わせです。左下の7件は逆に合格へ変わりました。合格数の増減が相殺されるので、合格率の差はゼロです。

リリース前に旧版で自動判定に合格していた依頼を確認したいなら、まず右上の7件を読みます。変更の効果を知りたいなら、左下の7件についても新旧の返信を読みます。公開ログで該当するIDをすぐに確認したい場合は、[比較表を作る手順](#比較表を作るための導入手順)へ進んでください。

## 評価の構造

### システムコンテキスト図

サポート担当者が顧客への回答に必要な条件を決め、開発者が返信を生成します。判定が変わった理由を調べるときは、担当者が規約と返信の両方を読めるようにします。

```mermaid
flowchart TD
  S["サポート担当者"] -->|"規約と採点条件"| E["評価システム"]
  D["開発者"] -->|"新旧の返信"| E
  E -->|"判定が変わった返信と根拠"| S
  S -->|"修正が必要な事例"| D
```

### 評価に使う構成要素

[教材](https://github.com/sermakarevich/ai_knowledge_wiki/blob/deafa7384a29f52a41fbab0f553b5e7fc32bbe63/knowledge_base/evaluation_and_benchmarks/tutorials/evals/03_look_at_your_data.md)の問い合わせは80件です。20件をプロンプトや採点条件の調整に使い、残りの60件を比較に使います。調整中に見た事例と、成績を報告する事例を分けます。

```mermaid
flowchart LR
  A["全80件"] --> B["開発用20件"]
  A --> C["試験用60件"]
  B --> D["採点条件を決める"]
  D --> E["同じ条件で判定"]
  C --> F["新旧の返信を生成"]
  F --> E
  E --> G["IDで比較"]
```

### 返信生成のパイプライン

このアプリは規約を検索し、該当箇所をモデルに渡して返信を作ります。この方式を**検索拡張生成（RAG）**と呼びます。料金を誤ったとき、料金表を取得できなかったのか、取得した金額を読み違えたのかで修正箇所が変わります。

```mermaid
flowchart TD
  Q["問い合わせ"] --> R["規約を検索"]
  R --> G["返信を生成"]
  R --> H["必要な条項を取得できたか"]
  G --> F["条項に沿って答えたか"]
  R -->|"取得した条項"| F
```

## 評価データの持ち方

### 概念モデル

問い合わせに対して、期待する回答の要点を用意します。実際の返信は版ごとに保存します。判定結果を返信に紐づけると、同じ問い合わせについて異なる理由で不合格になったときにも追跡できます。

```mermaid
flowchart LR
  T["問い合わせ"] --> A["期待する回答の要点"]
  T --> V1["旧版の返信"]
  T --> V2["新版の返信"]
  V1 --> J1["旧版の判定と理由"]
  V2 --> J2["新版の判定と理由"]
```

### 情報モデル

たとえば、比較表で見つけた `tkt-004` を起点に、旧版と新版の返信、さらに各判定理由をたどれるようにします。次の図は、実務で保存する項目の一例です。生成に使ったプロンプトの版と、判定に使った採点基準の版を分けます。返信を1件生成するたびに固有の実行IDを付けます。同じ版で生成を繰り返す場合は試行番号も残します。

```mermaid
flowchart TD
  T["問い合わせID、入力、期待する要点"] --> O["実行ID、問い合わせID、生成版、試行番号"]
  O --> R["実行ID、取得した条項、返信"]
  R --> J["実行ID、採点基準の版、合否、判定理由"]
```

## 比較表を作るための導入手順

すでに新旧の結果があれば、問い合わせIDで結合します。公開教材の[旧版](https://github.com/sermakarevich/ai_knowledge_wiki/blob/deafa7384a29f52a41fbab0f553b5e7fc32bbe63/knowledge_base/evaluation_and_benchmarks/tutorials/evals/project/runs/05_judge_overall/predictions.jsonl)と[新版](https://github.com/sermakarevich/ai_knowledge_wiki/blob/deafa7384a29f52a41fbab0f553b5e7fc32bbe63/knowledge_base/evaluation_and_benchmarks/tutorials/evals/project/runs/07_answer_v2_judged_overall/predictions.jsonl)は、1行に1つのJSONオブジェクトを収めたファイルです。比較に使う列は次のとおりです。

| 列 | 意味 | 比較での使い方 |
|---|---|---|
| `ticket_id` | 問い合わせID | 新旧の行を結びつける |
| `pred_pass` | 各版の返信に対して判定器が出した総合合否 | 新旧で変わったかを数える |
| `true_pass` | 正解の要点と規約を見たモデルが旧版の返信に付けた合否（参照ラベル） | 新旧の変化の集計から外す |

次は2ファイルをそれぞれ `v1.jsonl`、`v2.jsonl` として保存した場合のPythonの実装例です。1件につき各版1行を前提に、IDの重複や、片方にしか存在しないIDがあれば集計を止めます。両方に共通する欠落も調べるには、別途、試験対象のID一覧と照合します。コードは公開データの形式に合わせた例で、実行は未確認です。

```python
import json
from collections import Counter

def read_verdicts(path):
    verdicts = {}
    with open(path, encoding="utf-8") as source:
        for line in source:
            row = json.loads(line)
            key, passed = row["ticket_id"], row["pred_pass"]
            if not isinstance(key, str) or not key.strip() or key in verdicts:
                raise ValueError(f"Invalid or duplicate ID: {key}")
            if type(passed) is not bool:
                raise ValueError(f"Missing boolean verdict: {key}")
            verdicts[key] = passed
    return verdicts

old = read_verdicts("v1.jsonl")
new = read_verdicts("v2.jsonl")
if not old or old.keys() != new.keys():
    raise ValueError("Expected the same nonempty set of IDs")

counts = Counter((old[k], new[k]) for k in old)
to_review = sorted(k for k in old if old[k] and not new[k])
now_passing = sorted(k for k in old if not old[k] and new[k])
print(counts)
print(to_review)
print(now_passing)
```

行の順序が違っても、同じIDの判定を比較できます。集計表を作るときは `counts[True, False]` が右上のセル、`to_review` がそのセルに含まれる問い合わせの一覧です。逆方向のIDは `now_passing` に入ります。

不合格だった側のログで、失敗の種類を示す `mode_fails` を読むと、14件を次のように分けられます。表ではIDの共通部分 `tkt-` を省きました。

| 不合格の理由 | 合格から不合格へ | 不合格から合格へ |
|---|---|---|
| 未回答のみ | 004、025、028、039、052 | 055、070 |
| 根拠のない主張のみ | 019 | 024、042、064、077 |
| 必須情報の欠落のみ | 061 | 該当なし |
| 未回答と必須情報の欠落 | 該当なし | 074 |

新しく不合格になった7件のうち、019と028は旧版でも参照ラベルが不合格でした。旧版の自動判定が見逃していた可能性もあります。残る5件のうち、まず未回答と判定された004を開きます。

## 利用例として返品の返信を読み比べる

一覧に入る `tkt-004` の顧客は、返送ラベル代の12.50ドルと、返品に伴う15%の手数料について問い合わせています。ラベル代が定額であることは顧客も知っています。未使用のテントをタグ付きで返したので、手数料の取り消しとラベル代の説明を求めています。

[返品規約](https://github.com/sermakarevich/ai_knowledge_wiki/blob/deafa7384a29f52a41fbab0f553b5e7fc32bbe63/knowledge_base/evaluation_and_benchmarks/tutorials/evals/project/data/handbook/returns.md)では、通常の返送料は顧客が負担し、店が用意する返送ラベルの料金は定額です。15%の手数料は使用の跡、汚れ、破損がある場合に差し引きます。申告どおりだったかを確かめるには検品記録が必要です。この例でAIが担うのは規約に基づく返信の作成までで、実際の請求を変更するのは担当者の仕事です。

| 確認する点 | [旧版の返信](https://github.com/sermakarevich/ai_knowledge_wiki/blob/deafa7384a29f52a41fbab0f553b5e7fc32bbe63/knowledge_base/evaluation_and_benchmarks/tutorials/evals/project/runs/traces/answer_v1/tkt-004.json) | [新版の返信](https://github.com/sermakarevich/ai_knowledge_wiki/blob/deafa7384a29f52a41fbab0f553b5e7fc32bbe63/knowledge_base/evaluation_and_benchmarks/tutorials/evals/project/runs/traces/answer_v2/tkt-004.json) |
|---|---|---|
| ラベル代 | 通常の返送料は顧客負担で、ラベル代は定額と説明 | 定額と金額は記載。通常の返送料を誰が負担するかは説明せず |
| 返品手数料 | 申告どおりなら誤って課金された可能性を指摘 | 申告だけで取り消せるという規定は見当たらないと説明 |
| 次の手続き | 担当者に検品記録の確認を提案 | 担当者に検品記録の確認を提案 |

この問い合わせは旧版が合格、新版が不合格です。新版で4条件のうち該当したのは未回答だけでした。[新版の判定理由](https://github.com/sermakarevich/ai_knowledge_wiki/blob/deafa7384a29f52a41fbab0f553b5e7fc32bbe63/knowledge_base/evaluation_and_benchmarks/tutorials/evals/project/runs/07_answer_v2_judged_did_not_answer/predictions.jsonl)を見ると、判定器は「質問に答えていない」として、ラベル代の説明も欠けていると評価しました。どの説明が足りないと判断したかまでは特定できません。

実際に返信を比べると、新版にも定額の記載はありますが、旧版にあった「通常の返送料は顧客負担」という説明が抜けています。金額が書かれていることと、顧客が知りたい請求理由を説明できていることは別の問いです。手数料の取り消しまでひとまとめに採点すると、どの説明を直すべきかが分かりません。

判定ログの `version: "v1"` はここでは採点用の指示の版です。[実験設定](https://github.com/sermakarevich/ai_knowledge_wiki/blob/deafa7384a29f52a41fbab0f553b5e7fc32bbe63/knowledge_base/evaluation_and_benchmarks/tutorials/evals/project/runs/07_answer_v2_judged_did_not_answer/config.json)の `run: "answer_v2"` が、採点した返信は新版だと示しています。

再評価では次のように問いを分けます。

| 採点する問い | 確かめる箇所 |
|---|---|
| ラベル代を12.50ドルと記載したか | 規約の金額と返信中の金額 |
| ラベル代が定額であると説明したか | 金額に加えて定額だと明示した箇所 |
| なぜラベル代が請求されるかを説明したか | 返送料の負担者と、店の返送ラベルを使う場合の規定 |
| 未使用という申告を手数料の条件に照らしたか | 顧客の申告と検品で確定した事実の区別 |
| 取り消し権限の範囲で次の手続きを案内したか | 取り消しの確約の有無と担当者への引き継ぎ |

このように、**合格から不合格に変わった7件は、返信と判定理由を再確認する候補**です。各件について、返信を直すのか、採点条件を直すのかを決めます。

## 運用で記録する数値

変更のたびに、合格率と一緒に「合格から不合格に変わった件数」と「逆に変わった件数」を残します。手数料の無断取り消しなど、影響の大きい失敗は件数を独立して報告します。

この60件については差が確定しています。別の問い合わせでも同じ結果になるかを考えるとき、標本の選び方による推定の幅を示すのが**信頼区間**です。

[公開された集計](https://github.com/sermakarevich/ai_knowledge_wiki/blob/deafa7384a29f52a41fbab0f553b5e7fc32bbe63/knowledge_base/evaluation_and_benchmarks/tutorials/evals/project/runs/07_ab_answer_v2_vs_v1/metrics.json)では、新版から旧版を引いた合格率の差は0ポイントで、95%信頼区間は約−11.7〜＋11.7ポイントです。95%は、同じ条件で標本の抽出と区間の推定を繰り返したとき、真の差を含む区間の割合が約95%になることを目指すという意味です。この区間は、問い合わせを新旧の組のまま重複を許して抽出し直し、差を繰り返し計算して求めたものです。

この区間は12の話題を各5件とした教材の事例に基づきます。実際の問い合わせの偏りや、同じ問い合わせで返信を再生成した場合のばらつきは含みません。

仮に5ポイントの低下を許容できないなら、今回の区間にはそれを超える悪化も含まれます。両版の合格率が同じでも、この結果だけで「悪化は5ポイント以内」とは判断できません。

## 評価を改善するための実践指針

次に、判定器そのものの性能を確かめます。旧版の同じ返信に対して、判定器が付けた結果と、事前に用意した参照ラベルを比較します。[参照ラベルの作成時](https://github.com/sermakarevich/ai_knowledge_wiki/blob/deafa7384a29f52a41fbab0f553b5e7fc32bbe63/knowledge_base/evaluation_and_benchmarks/tutorials/evals/03_look_at_your_data.md)には、正解の要点と規約を渡されたモデルが、総合合否と判定メモを出します。次に、作業者が不合格の返信を手作業で分類します。[実装](https://github.com/sermakarevich/ai_knowledge_wiki/blob/deafa7384a29f52a41fbab0f553b5e7fc32bbe63/knowledge_base/evaluation_and_benchmarks/tutorials/evals/project/src/evals_tutorial/labels.py)では、この分類を問い合わせIDごとに保存します。ここで測るのは、失敗の種類ごとの判定器と作業者の分類との一致です。偶然に一致する分を考慮した指標が **Cohenのκ（カッパ）** です。1は完全一致、0は偶然に期待できる程度の一致を表します。

[教材第5章](https://github.com/sermakarevich/ai_knowledge_wiki/blob/deafa7384a29f52a41fbab0f553b5e7fc32bbe63/knowledge_base/evaluation_and_benchmarks/tutorials/evals/05_llm_as_judge.md)の「必要な事実が抜けているか」を問う判定器は、開発用では参照ラベルと完全に一致しました。ところが、参照ラベルが欠落としたのは開発用20件のうち3件です。試験用60件では、参照ラベルが欠落とした15件のうち判定器は2件しか拾えず、κは1.000から0.027に下がりました。判定器が欠落ありとした7件のうち5件は、作業者の分類では欠落なしでした。

実務では「不合格を何件拾えたか」を分母と一緒に記録します。返品手数料の条件を見落とす回答を検出したいなら、その見落としを含む返信を試験用に確保します。

## 注意点

### 比較用のラベルを誰が付けたか

[教材第3章](https://github.com/sermakarevich/ai_knowledge_wiki/blob/deafa7384a29f52a41fbab0f553b5e7fc32bbe63/knowledge_base/evaluation_and_benchmarks/tutorials/evals/03_look_at_your_data.md)では、正解の要点と規約を与えたモデルが旧版の返信に参照用の合否を付けています。[既定の設定](https://github.com/sermakarevich/ai_knowledge_wiki/blob/deafa7384a29f52a41fbab0f553b5e7fc32bbe63/knowledge_base/evaluation_and_benchmarks/tutorials/evals/project/src/evals_tutorial/config.py)では、返信の生成と判定に同じモデルを使います。

新旧の総合判定ファイルの `true_pass` は、60件とも[旧版の参照ラベル](https://github.com/sermakarevich/ai_knowledge_wiki/blob/deafa7384a29f52a41fbab0f553b5e7fc32bbe63/knowledge_base/evaluation_and_benchmarks/tutorials/evals/project/data/labels/answer_v1.jsonl)と一致します。新版の返信を人が独立に採点した正解として使うと、返信が変わっても旧版を基準に測ることになります。新版の正しさを測るには、新版の返信そのものに対して担当者が改めて合否を付けます。

### 何を分母にした割合か

判定が変わった14件には、合格に転じた7件も含まれます。公開ログで合格から不合格になった割合は、全体を分母にすると7/60で約11.7%、旧版の合格だけを分母にすると7/42で約16.7%です。レポートには、全体に占める割合か、旧版で合格したうち新版で不合格になった割合かを明記します。

## トラブルシューティング

| 症状 | 最初に確かめること |
|---|---|
| 新旧で件数が同じなのに集計できない | IDの重複と、片方だけに含まれるIDを確認する |
| 料金表を更新したら回答が誤った | 実際に取得した規約の版と、返信で引用した条項を照合する |
| 返信に金額があるのに未回答と判定された | 金額、請求理由、取り消し手続きを別の問いとして採点する |
| 自動判定と担当者の判断が食い違う | 同じ版の返信を見ているか、参照ラベルを作った時点まで戻って確かめる |

## まとめ

次のプロンプト変更では、合格率を集計するときに、旧版で合格し新版で不合格になったIDも出してみてください。返品の例のように、返信と判定理由を並べると、採点の問いを分けるべき箇所も見つかります。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [Sergii Makarevych「Evals: how to know whether an AI system actually works」](https://x.com/sermakarevich/status/2106453816757354947)
- [公開教材の全体像](https://github.com/sermakarevich/ai_knowledge_wiki/blob/deafa7384a29f52a41fbab0f553b5e7fc32bbe63/knowledge_base/evaluation_and_benchmarks/tutorials/evals/index.md)
- [第7章　同じ問い合わせを使った比較と信頼区間](https://github.com/sermakarevich/ai_knowledge_wiki/blob/deafa7384a29f52a41fbab0f553b5e7fc32bbe63/knowledge_base/evaluation_and_benchmarks/tutorials/evals/07_statistics.md)
- [実験ごとの集計と試験件数](https://github.com/sermakarevich/ai_knowledge_wiki/blob/deafa7384a29f52a41fbab0f553b5e7fc32bbe63/knowledge_base/evaluation_and_benchmarks/tutorials/evals/project/runs/results.md)
