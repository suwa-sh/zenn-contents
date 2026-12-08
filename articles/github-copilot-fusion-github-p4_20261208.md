---
title: "GitHub Copilot Fusionがターンごとにモデルと手順と推論量を選ぶ仕組み"
emoji: "🔀"
type: "tech"
topics: ["GitHubCopilot", "AIAgent", "CodingAgent", "LLM"]
published: false
---

GitHub Copilot Fusion は、コーディング作業の各ターンで、使うモデル、モデル同士の手順、各モデルの推論の強さを選ぶ実行系です。利用者はモデル名の代わりに、努力レベルを選びます。ここでのターンは、利用者の 1 回の依頼に対して応答を返す単位です。努力レベルは、そのターンにどれだけ手を掛けるかの指定で、名前は Standard、High、Max です。推論の強さは、実行系が各モデルについて選ぶ指定です。利用者が選ぶ努力レベルとは別です。その段の名前は、参照した文書には書かれていません。

2026-12-07 の GitHub Blog「[Copilot Fusion: #1 among coding agents, at one-third the cost](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)」は、独立評価の Coding Agent Index において Fusion Max が首位であり、Claude Code で Claude Opus 5.5 (max) を使った場合のタスクあたり費用の約 3 分の 1 だと書いています。Fusion Max は、努力レベルを Max にした Copilot Fusion です。Claude Code は、この比較で Opus 5.5 (max) を動かしている側の名前です。(max) は、その比較相手に付いた設定名であり、Copilot の努力レベル Max とは別の表記です。Coding Agent Index は、Artificial Analysis が公開しているコーディングエージェントの評価です。ブログが転記した表は、Artificial Analysis の 2026-12-04 時点のものです。日本時間では、このブログは 12 月 8 日に当たります。

この記事では、1 ターンの中で何が選ばれるか、費用がどの呼び出しの合計になるか、公開された費用比をどの比較として読むかを整理します。対応する画面と契約プランの対応表は、2026-12-08 に取得した英語ドキュメントに沿っています。

![記事の全体像](/images/github-copilot-fusion-github-p4_20261208/overview.png)
*この記事の全体像。以下、順に解説します。*

## Copilot Fusionとは

GitHub Copilot Fusion は、1 つの課題の途中で、呼ぶモデルと推論量を変えます。ここでの推論量は、選ばれる推論の強さが変わることです。会話の本体は 1 つのルートモデルが持ちます。ルートモデルは、その会話の本文を保持するモデルです。判定と批評は、この本文を持ち替えません。

### 努力レベル

利用者が選ぶ努力レベルは Standard、High、Max の 3 つです。Fast は利用者が選べません。Fast があるのは、Visual Studio Code のインラインチャットだけです。インラインチャットは、編集中のファイルに対する短い対話です。Fast が努力レベルと何を変えるかは、参照した文書には書かれていません。

レベルの中では、そのターンの要件を採点し、決定表の順に実行プランを選びます。この採点は、どの実行プランを選ぶかのためのものです。後述する Cascade が草案を 1 から 5 点で採点するのとは別です。決定表の中身と、何点でどの手順になるかは、参照した文書には書かれていません。実行プランは、どのモデルをどの手順で呼ぶかの組み合わせです。GitHub の文書は、この組み合わせをプランと呼びます。契約の種類を指すプランとは別です。2026-12-07 の開発ブログでは、Fusion Max は 150 を超える実行プランを許し、Standard は少数の効率的な実行プランに限る、と書かれています。High が実行プランの範囲をどう変えるかは、参照した文書には書かれていません。

同じ会話の続きでは、いまのルートモデルと手順の形に近い実行プランを優先します。

2026-12-08 の英語ドキュメントでは、努力レベルと契約の対応は次のとおりです。

| 努力レベル | Free / Student / Pro | Pro+ / Copilot Max / Business / Enterprise |
|---|---|---|
| Standard | 含まれる | 含まれる |
| High | 含まれない | 含まれる |
| Max | 含まれない | 含まれる |

表の Copilot Max は、契約の名前です。努力レベルの Max とも、Fusion Max という構成名とも別です。

### 1 ターンの 3 つの手順

ターンの手順は 3 種類です。2026-12-07 の開発ブログは、ほとんどのターンは Single だと書いています。

Single は、1 つのモデルが応答する手順です。

Cascade は、効率的なモデルが草案を作り、読み取り専用の判定がそれを採点する手順です。同じブログでは、採点は 1 から 5 点で、3 点以上ならその草案を採用し、3 点未満なら強いモデルが直します。判定は読み取り専用なので、会話の本文はルートモデルのままです。

Critique は、草案のあと、別のモデルファミリーから批評を受け、元のモデルが改稿する手順です。モデルファミリーは、草案を書いたモデルとは別の系統です。同じブログでは、批評は最大 3 つです。批評も、会話の本文は持ち替えません。

### 実行プランを出す前の確認

2026-12-07 のブログは、実行プランを出す前に、そのプランの中の各モデルを、利用者のアクセス権、エンドポイントの可用性、エラー率や容量で確認する、と書いています。エンドポイントは、そのモデルを呼び出す先です。ブログが書いているのは、実行プランを出す前に確認することまでです。その確認が決定表の評価より前かは、書かれていません。Cascade や Critique に不健康なモデルが含まれるときは、単一の健全なモデルへ落ちます。

### 1 ターンの流れ

利用者の 1 ターンは、選んだ努力レベルから実行プランへ進み、最終応答だけが返ります。

```mermaid
flowchart TD
    turn["利用者の1ターン"] --> level["選んだ努力レベル"]
    level --> table["要件の採点と<br/>そのレベルの決定表"]
    table --> single["Single"]
    table --> cascade["Cascade"]
    table --> critique["Critique"]
    single --> root["ルートモデルが<br/>会話を保持"]
    cascade --> root
    critique --> root
    root --> out["最終応答だけを返す"]
```

Cascade では、判定者が草案を採点し、閾値未満なら別の強いモデルが修理します。Critique では、批評者が草案を読み、ルートモデルが改稿します。どちらの補助役も、会話の本体は持ち替えません。Cascade で草案を書いたモデルとルートモデルが同じか、修理したあとの最終応答を誰が書くかは、参照した文書には書かれていません。図の 3 本の矢印は、毎ターン 3 つの手順が全部走るという意味ではありません。決定表が、Single、Cascade、Critique のどれか 1 つを選ぶ候補です。

### 使える場所

提供されている面は、Visual Studio Code、Visual Studio、Copilot CLI、GitHub Copilot app、JetBrains、github.com 上のクラウド、GitHub Mobile です。github.com 上のクラウドは、この一覧にある提供面の名前です。どの画面かは、参照した一覧には書かれていません。

### 請求

請求は、使った各モデルの標準料金です。Fusion という名前の追加料金はありません。有料プランでは、2026-12-31 まで、そのモデル費用が 30% 引きになります。価格ドキュメントでは、1 AI credit = $0.01 USD です。AI credit は、Copilot の利用量を数える単位です。

応答の下に表示される努力レベルへホバーすると、その応答で使ったモデルが見えます。

2026-12-02 以降、課金の利用 API は、モデル別に入力、出力、キャッシュ読み、キャッシュ書きなどの生トークン数を返します。キャッシュ読みとキャッシュ書きは、その内訳の名前です。それぞれの定義は、参照した記述には書かれていません。このトークン数には、価格も割引も掛けていません。対象は、個人向け Copilot の利用者と、Business / Enterprise の管理者です。トークンは、原則として 2026-12-01 以降の利用から入ります。

同じ応答項目には、grossAmount、discountAmount、netAmount もあります。grossAmount は割引前、discountAmount は割引額、netAmount は割引後の金額です。トークン数に自分で単価を掛ける場合は、netAmount と二重に数えません。この API は、年、月、日、利用者、モデル、製品で絞れます。チケットやセッションでは絞れません。セッションがどの単位かは、参照した API の記述には書かれていません。

## 注意点

ブログの見出しは、外部ベンチマーク上の 1 つの比較です。自社の削減率として読む前に、分母と比較相手と時点を分けます。

### 公表された言い方

| 公表の言い方 | 数値の中身 | 比較相手 | 時点 |
|---|---|---|---|
| 約 3 分の 1、67% 低い | Index の cost per task。$4.13 対 $12.61。4.13 / 12.61 = 0.328 | Claude Code + Opus 5.5 (max) | Artificial Analysis、2026-12-04。GitHub Blog が 2026-12-07 に転記 |
| トークン約半分、時間は半分未満 | 7.7M 対 15.9M、30 分対 66 分 | Claude Code + Opus 5.5 (max) | 同じ表 |
| 57% 低い、88% 低い | Terminal-Bench 4.1 の評価総費用。$2.0k 対 $4.7k、対 $16.5k | Opus 5.5 (max) と Fable 5.2 (max) | tbench.ai。GitHub は 2026-12-04 時点と注記。2026-12-08 のボードでも同じ総額 |
| 約半額 | changelog は Index の点数 60 を平均 API 費用の約半分と書く。ドル額は書かない。Artificial Analysis の v2.0 記事は $5.59 対 $11.42 | Claude Code + Opus 5.5 (max) | Changelog 2026-10-28。AA 記事は Index v2.0、Terminal-Bench 4.0 |

cost per task は、Index が示すタスクあたり費用です。トークン 7.7M と 30 分の比較相手は、Claude Code + Opus 5.5 (max) です。7.7M と 30 分が 1 タスクあたりか、評価全体の合計かは、その欄には書かれていません。Terminal-Bench は、ターミナル作業のベンチマークです。changelog は GitHub の変更履歴で、2026-10-28 の「[Route and orchestrate models with GitHub Copilot Fusion](https://blog.github.com/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/)」が約半額の記述の出典です。

Index の上位 5 行は次のとおりです。

| 行 | 点数 | cost per task |
|---|---|---|
| Fusion Max | 60 | $4.13 |
| Gemini 4 Neon (xhigh) | 59 | $6.86 |
| Fable 5.2 (xhigh) | 58 | $15.47 |
| Devin Fusion | 58 | $8.75 |
| Opus 5.5 (max) | 58 | $12.61 |

次点の Gemini 4 Neon (xhigh) との費用比は 4.13 / 6.86 = 0.60 です。約 3 分の 1 ではありません。約 3 分の 1 は、Opus 5.5 (max) の $12.61 との比です。(xhigh) や (high) や、他製品の (max) は、各行に付いた設定名です。Copilot の努力レベル High や Max と同じ段だとは書かれていません。Devin Fusion は、この Index の別の行の名前です。GitHub Copilot Fusion ではありません。

2026-12-07 の約 3 分の 1 は、Index v2.1 の $4.13 対 $12.61 です。2026-10-28 の changelog が約半額と書いた Index の点数 60 は、Artificial Analysis の当時の記事では Index v2.0 で、Terminal-Bench 4.0 を含み、$5.59 対 $11.42 です。丸めた点数が同じでも、評価版と費用の算定は違います。比の変化を、製品だけの改善として読みません。

2026-12-08 に取得した Coding Agents のページに埋め込まれた Fusion Max は、indexScore が 0.601、costUsd が 4.133 で、ブログの 60 点と $4.13 に丸まります。materializedAt は、その埋め込みレコードの日時の項目名です。値は 2026-12-07 です。ブログが注記する 12 月 4 日の表と、同じデータを取り出した結果だとは限りません。

### Index の費用が指すもの

Artificial Analysis は、cost per task を、コンシューマ向けプランの請求額ではなく、従量 API のリスト価格だと定義しています。リスト価格は、公開された従量課金の単価です。各ベンチマークでは、試行を平均してから課題を平均します。失敗、時間切れ、安全拒否の試行は 0 点で、そのトークンは費用の平均に残ります。

Index の公表値は、そのあと 3 つのベンチマークを等しい重みで平均します。課題数は、FrontierCode-AA 2.0 が 132、Terminal-Bench 4.1 が 66、SWE-Atlas-QnA-AA が 124 です。FrontierCode-AA 2.0 と SWE-Atlas-QnA-AA が何の課題かは、参照した記述では課題数以外は書かれていません。この 3 本が、後述のターミナル作業、複数ターンの会話、リポジトリの質問のどれに当たるかも、参照した記述では確認できません。$4.13 は、3 つのベンチマークそれぞれの課題平均を等しい重みでまとめた cost per task です。322 課題を 1 つにまとめた単純平均とは限りません。成功した課題の件数だけで割った単価でもありません。GitHub の脚注も、この費用からプロモーション割引とサブスクリプションを除く、と書いています。

### Terminal-Bench 4.1 の区間と総費用

Terminal-Bench 4.1 の公式ボードは、解決率のひげを 95% 信頼区間だと書いています。Fusion Max は 71.2% ± 2.9、Opus 5.5 (max) は 65.8% ± 3.1、Fable 5.2 (max) は 65.8% ± 2.8 です。表示値から作った区間は、68.3 から 74.1 と、62.7 から 68.9 です。Terminal-Bench の Fable 5.2 は (max)、Index の表の Fable 5.2 は (xhigh) です。同じ設定だとは書かれていません。重なるのは、各行の解決率の区間です。5.4 ポイントという差に付いた区間ではありません。差の区間はボードにありません。区間が重なることは、差の検定結果そのものではありません。

同じボードでは、品質が下の行のほうが、評価総費用は小さい行があります。Gemini 4 Carbon (high) は 64.5% ± 3.2 で $1.4k です。Codex は、GPT-6.2 Sol (max) を載せた別の行の名前です。モデルの別名か、別の実行環境かは、この行名以外には書かれていません。その行は 61.5% ± 2.8 で $0.3k です。品質の 1 位と、評価総費用の最小は、別の行です。

2026-12-08 に取得したボードの埋め込みデータでは、上に挙げた 5 行の試行数はいずれも 330 です。丸め前の評価総額と成功試行数は、Fusion が $1,987.33 と 235、Opus が $4,718.65 と 217、Fable が $16,492.76 と 217、Carbon が $1,358.25 と 213、GPT-6.2 Sol が $349.16 と 203 です。成功した試行 1 回あたりに割ると、$8.46、$21.74、$76.00、$6.38、$1.72 になります。これはボードの公表指標ではありません。成功数は試行の成功であり、課題が 1 回でも解けた件数ではありません。

330 は 5 行で揃っています。一方、Index の方法ページは、Terminal-Bench 4.1 を課題あたり 3 試行と書いています。ボードの 330 と Index の 3 を、同じ試行設計としては扱いません。この割り算でも、Fusion はそのボードの最安にはなりません。

GitHub が書く 57% と 88% は、表示額 $2.0k 対 $4.7k、対 $16.5k と整合します。丸め前の総額では、Opus 比が約 58% 減、Fable 比が約 88% 減です。

### 課題の種類

GitHub は、長い検証可能なターミナル作業では、測った費用対品質の最適がどれも複数モデルだった、と書いています。複数ターンの会話作業では、どのワークフローも最良の単一モデルに勝てなかった、とも書いています。首位の条件は、課題の種類に寄っています。

### 別世代の数字と、件数の無い引用

研究プレビュー HydraFusion の TerminalBench 2.1 は、84.7% で $0.30、Opus 5 が 79.8% で $0.90、推論は medium です。medium は、その研究プレビューが書いた推論設定の名前です。Copilot の努力レベルとの対応は書かれていません。$0.30 と $0.90 が 1 タスクあたりか、評価の総額かは、この文には書かれていません。これは別のベンチマーク世代です。12 月の Index や Terminal-Bench 4.1 のドル額と足しません。HydraFusion は、複数モデルの編成を調べた GitHub の研究プレビューです。

AT&T の引用は、Fusion Standard がトークン効率を上げたという一文です。件数も削減率もありません。

### 選べる構成と、戻らない変更

Copilot Pro では Fusion Max を選べません。ブログが首位とした構成は Max です。ドキュメントは、Max がピッカーで使えないとき、必要なモデルのどれかが無効になっている可能性がある、と書いています。ピッカーは、努力レベルを選ぶ画面です。Fusion 全体がピッカーから消えるのは、Fusion が使うモデルが 1 つも使えない場合です。

GitHub Community の [discussion 211017](https://github.com/orgs/community/discussions/211017) は、2026-10-22 に作られ、2026-12-08 時点で open です。2026-11-05 の投稿には、Business で Max が Unavailable と表示された、という報告があります。その投稿にある単価倍率は、価格表では未確認です。倍率はここには書きません。

Fusion はサブエージェントを起動しません。サブエージェントは、親の作業から分かれて動く別のエージェントです。破棄した草案が作業フォルダへすでに書いた変更は、自動では戻りません。

### 文書間で揃っていない記述

概念ドキュメントは、手順の名前と採否を説明します。採点の刻みと、批評の数は書いていません。1 から 5 点、3 点以上で採用、批評は最大 3 つ、という刻みは、2026-12-07 の開発ブログの記述です。

ブログは、不健康なモデルを含む Cascade や Critique が単一の健全なモデルへ落ちる、と書いています。決定表の評価より前に候補を落とす順序は、書いていません。書かれているのは、実行プランを出す前の確認です。

Fusion 推論の RPM、エラーコード一覧、SLA は、概念ページと、参照した料金ページでは確認できませんでした。RPM は 1 分あたりの要求数、SLA は可用性などの合意水準です。

## 費用を完了件数あたりに移す

移せる単位は、モデル呼び出しの単価から、完了条件を満たした件数あたりの総費用へ移ります。移せないのは、公開の 0.328 という比そのものです。0.328 は、$4.13 を $12.61 で割った、Index 上で費用が残る割合です。

```mermaid
flowchart LR
    call["呼び出し単価"] --> perTask["課題1件あたりの<br/>リストAPI費用"]
    perTask --> perDone["完了件数あたりの総費用"]
```

Index の cost per task は、中央の段に近い値です。失敗した試行のトークンも平均に入ります。分母は成功件数ではありません。各ベンチマークの課題平均を、等しい重みでまとめた「評価した課題」です。

右の段は、分子に再試行と失敗を入れ、分母を、受け入れ条件を満たした件数だけにします。課題の構成と重みが Index と同じときに限って、成功率が下がると、右の単価は中央の単価より高くなります。

自社で右の段を作るときの記録は、次で足ります。

1. 代表チケットを、ターミナルで検証できる作業と、複数ターンの会話と、リポジトリの質問に分けて固定します。GitHub が複数モデルの優位を主張したのは、このうち検証できる長い作業です。
2. 比較相手を、ハーネス、モデル、努力レベル、日付まで書いて固定します。ハーネスは、エージェントを動かす実行環境です。Fusion Max と、自社が普段使う単一モデルを、同じチケットで並べます。
3. 完了条件を、テスト通過やレビュー承認など、チケットごとに先に書きます。
4. 分子は、そのチケットの全試行のモデル費用です。失敗、再試行、批評、修理を含みます。30% 引きの期間中かどうかも残します。利用 API のトークン数は、価格も割引も掛けていません。トークンから自分で単価を掛ける場合は、netAmount と二重に数えません。チケット別に割るなら、実行の記録と費用を自分で対応付けます。この API はチケットでは絞れないためです。構成ごとの平均で足りるなら、その構成の利用だけが残る期間の netAmount を、その期間の完了件数で割ります。
5. 分母は、完了条件を満たした件数です。所要時間も、同じ分母で残します。
6. 努力レベルは、契約プランで実際に選べるものにします。Pro の利用者に、Max の比率を当てはめません。

この記録が、運用予算に結び付く単位になります。公開ベンチマークの比は、課題構成と比較相手を揃えたときの、外部の一点として残します。

## 約3分の1を自社の見積もりに残すか

単位は、完了件数へ移します。約 3 分の 1 は、自社の見積もりには使いません。

見出しの比は、表の 2 行から再計算して 0.328 になり、本文の 67% と整合します。比の計算自体は、表と一致しています。それを自社の削減率にしない理由は、比が比較相手と評価版に束縛されているためです。

呼び出し単価の一覧では、ターンの合計が見えません。Fusion は 1 ターンで複数モデルを呼べます。GitHub は研究プレビューの時点で、費用に草案、批評、改稿、エスカレーション、再試行、フォールバックを含める、と書いています。エスカレーションは、より強いモデルへ上げることです。フォールバックは、不健康なモデルを避けて別のモデルへ落とすことです。2026-12-02 の利用 API は、モデル別の生トークンを返します。完了件数は返さないので、分母は自社の台帳になります。

同じ表の中で、相手を Gemini 4 Neon や Fable 5.2 に変えると、比は変わります。次点との比は 0.60 です。10 月の約半額は Index v2.0 の $5.59 対 $11.42 であり、12 月の約 3 分の 1 とは別の算定です。

会話作業では、複数モデルの手順が最良の単一モデルに勝てなかった、と GitHub が書いています。代表チケットが会話中心なら、Max の Index 比は予算の根拠になりません。

Terminal-Bench では、より安い総費用の行があります。完了割合で割る派生値でも、その向きは残ります。各行の解決率に付いた 95% 区間は一部重なります。差そのものの区間はボードにありません。

同一タスクで Fusion Max の請求が、単一の最高モデルを上回った、という計測は、参照した公式文と discussion 211017 の範囲では見つかっていません。見つからないことは、上回らないことの証明ではありません。

## 最初の計測で残すもの

コーディングエージェントの費用は、モデル呼び出しの単価表から、完了条件を満たした件数あたりの総費用へ移します。分子には、失敗と再試行を入れます。

公開の約 3 分の 1 は、2026-12-04 の Coding Agent Index で、Fusion Max を Claude Code の Opus 5.5 (max) と比べた、リスト API のタスクあたり費用の比として扱います。自社の削減率、Terminal-Bench の 57% や 88%、10 月の約半額、研究プレビューの TerminalBench 2.1 とは、別の数として置きます。

最初の計測は、自社の代表チケットを少数固定し、選べる努力レベルだけで、完了件数、再試行込みの費用、所要時間を残します。割引期限の 2026-12-31 の前と後は、分けておきます。

完了件数あたりの総費用で比べる方針は、その結果がどちらに振れても維持します。代表チケットのほとんどが複数ターンの会話であり、単一の強いモデルのほうが完了単価で安いと出たときは、その用途で Fusion Max を選ぶ根拠が弱くなります。そのときは、努力レベルを Standard にした応答のうち、ホバーで見えたモデルが 1 つだけだった記録と、その同じモデルだけの実行を、同じ完了定義で比べ直します。ここでの 1 つのモデルは、利用者がモデル名を選ぶ操作ではありません。Standard の説明は、少数の効率的な実行プランに限る、であり、すべてのターンが 1 モデルだとは書かれていません。

## まだ閉じていない点

次は、2026-12-08 時点でまだ閉じていない点です。

- 埋め込みレコードの materializedAt は 2026-12-07 です。ブログが注記する 12 月 4 日の表と、同じデータを取り出した結果かは、未確認です。
- Terminal-Bench ボードで比較した 5 行は、いずれも試行数 330 です。Index 側が Terminal-Bench 4.1 を課題あたり 3 試行と書いていることとの対応は、未確認です。
- Fusion 推論の RPM と SLA は、未確認です。
- 自社チケットでの完了単価は、まだ測っていません。

## まとめ

GitHub Copilot Fusion は、ターンごとにモデルと手順と推論の強さを選び、使った各モデルの標準料金を請求します。有料プランのモデル費用は、2026-12-31 まで 30% 引きです。Fusion という名前の追加料金はありません。

公開の約 3 分の 1 は、2026-12-04 の Coding Agent Index で、Fusion Max の cost per task $4.13 を、Claude Code 上の Opus 5.5 (max) の $12.61 と比べたときに残る割合です。次点との比、Terminal-Bench の総費用、10 月の約半額、研究プレビューの別ベンチマークとは、別の数です。

自社の予算に結び付ける単位は、完了条件を満たした件数あたりの総費用です。分子には失敗と再試行を入れ、努力レベルは契約で実際に選べるものだけを使います。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- GitHub Blog, "Copilot Fusion: #1 among coding agents, at one-third the cost", 2026-12-07. https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/
- GitHub Docs, "About GitHub Copilot Fusion", 2026-12-08 取得. https://docs.github.com/en/copilot/concepts/models/copilot-fusion
- GitHub Docs, "Models and pricing for GitHub Copilot", 2026-12-08 取得. https://docs.github.com/en/copilot/reference/copilot-billing/models-and-pricing
- GitHub Changelog, "Route and orchestrate models with GitHub Copilot Fusion", 2026-10-28. https://blog.github.com/changelog/2026-10-28-route-and-orchestrate-models-with-github-copilot-fusion/
- GitHub Changelog, "Per-model token breakdown in the AI usage REST API", 2026-12-02. https://blog.github.com/changelog/2026-12-02-per-model-token-breakdown-in-the-ai-usage-rest-api/
- GitHub Blog, "Project HydraFusion: Frontier quality via multi-model orchestration". https://blog.github.com/ai-and-ml/github-copilot/project-hydrafusion-frontier-quality-via-multi-model-orchestration/
- Artificial Analysis, "Coding Agent Index Methodology" v2.1. https://artificialanalysis.ai/methodology/coding-agents-benchmarking
- Artificial Analysis, "GitHub Copilot Fusion orchestrates Anthropic and OpenAI models". https://artificialanalysis.ai/articles/github-copilot-fusion-orchestrates-anthropic-and-openai-models-to-balance-performance-and-cost
- Artificial Analysis, Coding Agents page, 2026-12-08 取得. https://artificialanalysis.ai/agents/coding-agents
- Terminal-Bench, leaderboard 4.1, 2026-12-08 取得. https://www.tbench.ai/leaderboard
- GitHub Community discussion 211017, 2026-10-22 作成. https://github.com/orgs/community/discussions/211017
