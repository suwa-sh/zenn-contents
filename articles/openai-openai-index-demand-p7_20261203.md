---
title: "OpenAIが示したフロンティア推論需要の3つの測り方"
emoji: "📐"
type: "tech"
topics: ["OpenAI", "ChatGPT", "LLM", "Enterprise"]
published: false
---

2026年12月2日、Elliott Mokski と Suproteem Sarkar は、OpenAI Economic Research の投稿 [The demand for frontier intelligence](https://openai.com/index/the-demand-for-frontier-intelligence/) を公開しました。対象は ChatGPT Business（セルフサービス）と ChatGPT Enterprise（契約）の利用者です。投稿はこの集団を business users と呼びます。

この記事は、その投稿が置いている3つの測り方を、定義、チャートの数値、指数に残り得る製品側の変更、自社の上限を役割で分けるときに使える境界、の順で整理します。週次のリクエスト指数、部門と業界のメッセージ比率、GDPval（専門業務の課題でモデルを評価するベンチマーク）との対応は、同じ「需要」という言葉の中の別の量です。

数値は、OpenAI が自社の business users の利用から集計して公開した投稿に載っているものです。

![記事の全体像](/images/openai-openai-index-demand-p7_20261203/overview.png)
*この記事の全体像。以下、順に解説します。*

## フロンティア推論の需要とは

投稿が frontier と呼ぶのは、large reasoning model です。この投稿の脚注1は、数える範囲をモデル名で切っています。例として GPT-5.5-Thinking と GPT-6-Astra を含め、モデル名の GPT-5.5-Instant と GPT-6-Luna を除きます。Sol 級と Astra 級は、どちらも large、つまりこの large reasoning model だと書きます。設定の名前は、この範囲とは別にリリースノートへ出ます。

リード（投稿の書き出し）は、business users が7か月前の3倍のリクエストを large reasoning models へ送っている、と書きます。本文が結果として挙げるのは、次の3点です。

1. business users は、frontier model へのリクエストを増やしている。
2. 技術系の役割と部門は、frontier model をより頻繁に使う。
3. ベンチマーク性能の伸びが大きい部門ほど、frontier model の利用の伸びが速い。

観測したモデルの節目として、本文は4月の GPT-5.5、7月の GPT-5.6、9月上旬の GPT-6 を挙げます。本文のこの文は GPT-6 とだけ書きます。日付が9月上旬に当たる公開は、9月3日の GPT-6 Astra です。GPT-6 Sol と Luna の紹介は9月22日です。

### 週次のリクエスト指数

1つ目の測り方は、活動利用者あたりの週次リクエスト指数です。活動利用者は、投稿が active business user、または active user と書く分母です。誰を活動利用者と数えるかの定義と人数は、本文と3つの脚注に書かれていません。指数は、2026年4月20日の週を1とします。

本文は、4月20日から11月22日までに、活動利用者あたりの frontier リクエストが3.5倍、全リクエストが1.4倍になった、と書きます。

チャートの最終点は、週の開始日である2026年11月16日です。11月16日は月曜、11月22日は日曜なので、本文の終端はその週の週末と一致します。その点の全リクエストは1.43、frontier は3.50です。

### 部門と業界のメッセージ比率

2つ目の測り方は、投稿がメッセージと呼ぶ割合です。ある週のメッセージのうち frontier へ向いた割合を、平均の business user と比べた倍率です。1つ目のリクエスト件数とは、投稿が別の呼び方で置いています。平均の business user を1とします。本文の例は、Research の平均利用者が frontier へ送るメッセージの割合が、平均の business user の1.18倍だ、というものです。チャートの Research は1.182です。部門は20、業界は20です。本文は、この図を、業界または部門へマッチした企業と利用者の部分集合だと書きます。

本文は、技術系の部門（engineering と IT を含む）が、administration や sales より frontier model を頻繁に使う、と書きます。チャートの部門倍率では、高い側が Engineering 1.305、IT 1.240、Research 1.182 です。低い側は Human Resources 0.846、Administrative 0.866、Sales 0.902 です。

業界も同じ種類の断面です。高い側は Technology, Information and Media が1.168、Holding Companies が1.064です。低い側は Oil, Gas, and Mining が0.750、Consumer Services が0.505です。

### GDPval との対応

3つ目の測り方は、部門別のベンチマーク差と、frontier 比率の伸びを並べた19部門の散布図です。横軸は、GPT-5.5 から GPT-5.6 への GDPval の伸びを0から1に縮尺したものです。GDPval は、この投稿の脚注3が self-contained professional tasks（自己完結した専門業務の課題）でモデルを評価する、と書くベンチマークです。縦軸は、GPT-5.5 期の frontier メッセージ比率を基準にした倍率です。本文は、19部門で能力の伸びと利用の伸びの相関を0.34とします。

本文は、GPT-5.6 は GPT-5.5 を全体としては上回る一方、能力の改善は作業の分類ごとに違う、と書きます。GDPval の課題を engineering や marketing のような部門へ寄せ、部門別スコアの改善と、各部門の frontier メッセージ比率の変化を比べた、とも書きます。

### 3つの測り方は別の量

```mermaid
flowchart TD
  post["2026-12-02<br/>の投稿"] --> sample["ChatGPT Business<br/>と Enterprise"]
  post --> count["測り方1<br/>週次リクエスト指数"]
  post --> share["測り方2<br/>メッセージ比率"]
  post --> bench["測り方3<br/>GDPvalとの対応"]
  count --> base["2026-04-20<br/>の週を 1"]
  base --> fr["frontier<br/>最終点 3.50"]
  base --> allreq["全リクエスト<br/>最終点 1.43"]
  share --> dept["部門 20"]
  share --> ind["業界 20"]
  bench --> scatter["部門 19 の<br/>散布図"]
  scatter --> corr["本文の相関<br/>0.34"]
```

指数は、活動利用者あたりの件数の動きです。比率は、ある週のメッセージのうち frontier へ向いた割合を、平均利用者と比べた断面です。散布図は、GPT-5.5 の時期と比べた比率の伸びと、ベンチマーク上の部門差を並べたものです。

3.50 と 1.43 は、別々の指数です。期末に frontier が全リクエストの何割かを出すには、4月20日の週の構成比が要ります。その構成比は、この投稿に書かれていません。

## 注意点

リードの「3倍」、本文の「3.5倍」、チャートの最終点、製品の既定変更は、利用者の選択という一つの理由としては読めません。定義、分母、週の切り方、投稿が分けていない製品変更を、ここで固定します。

### リードの3倍と、本文の3.5倍

リードは件数について「3倍」と書き、分母が活動利用者あたりだとは書いていません。本文の3.5倍は、4月20日から11月22日までの、活動利用者あたりの週次 frontier リクエストです。投稿は、この2つが同じ系列を丸めたものだと明示していません。チャートの最終点は3.50です。

全リクエストの本文「1.4倍」は、チャート最終点1.43の丸めと読めます。frontier の3.50は、本文の3.5倍と小数1桁で一致し、リードの3倍とは一致しません。

### 週の開始日と、近くの製品発表

チャートの日付は週の開始日（月曜）です。その週は、翌日曜までを含みます。指数の位置と製品発表を隣に置いても、投稿は因果をリリースごとに分解していません。

| 週の開始 | 全リクエスト | frontier | 近くの製品発表 |
|---|---:|---:|---|
| 2026-04-20 | 1.00 | 1.00 | GPT-5.5 は 2026-04-23 |
| 2026-07-06 | 1.00 | 1.71 | GPT-5.6 は 2026-07-09 |
| 2026-08-31 | 1.21 | 2.33 | GPT-6 Astra は 2026-09-03 |
| 2026-09-07 | 1.24 | 2.49 | Astra の翌週 |
| 2026-11-16 | 1.43 | 3.50 | 本文の終端は 2026-11-22 |

4月20日の週は、GPT-5.5 の発表（4月23日）より前に始まります。その週自体は4月26日までで、発表日を含みます。

7月9日の GPT-5.6 より前に週が終わる最後の点は2026年6月29日です。frontier は1.67、全リクエストは0.97です。7月6日週の1.71は、7月9日を含む週の値です。

Astra（9月3日）より前に週が終わる最後の点は2026年8月24日です。frontier は2.27、全リクエストは1.19です。8月31日週の2.33は、9月3日を含みます。2.27から最終点3.50までの増分を見ても、上昇のかなりの部分は Astra の週より前にあります。投稿は、この内訳をリリースごとに分けていません。

### 指数に残り得る製品側の変更

ここでの長い推論は、脚注1の frontier、つまり large reasoning model へのリクエストを指します。件数を、利用者が長い推論を選んだ結果とだけ読むと、期間中の製品変更が残ります。次の各項は、需要の投稿が切り分けていない変更です。切替先や既定が脚注1の frontier に入るかは、公開された資料の範囲では確認できないものが残ります。

- 2026年6月26日の [ChatGPT Business リリースノート](https://help.openai.com/en/articles/11391654-chatgpt-business-release-notes)は、設定名の Instant が追加の推論に有用と判断すると Medium へ自動で切り替わる、と書きます。この Instant は、脚注1が除くモデル名 GPT-5.5-Instant とは別です。ノートは、Medium が Thinking Standard という設定の置き換えで、underlying models（背後のモデル）と usage limits（利用上限）は変えない、とも書きます。Medium が脚注1の frontier に入るかは、確認できません。
- 2026年7月9日の製品ブログ [ChatGPT is now a partner for your most ambitious work](https://openai.com/index/chatgpt-for-your-most-ambitious-work/) は、ChatGPT Work を、アプリとファイルをまたいで作業を進めるエージェントだと書き、当時の frontier モデル GPT-5.6 で動く、と書きます。Web とモバイルでは、プラン名の Pro、Enterprise、Edu が先で、Plus と Business は数日後です。Business リリースノートの同じ日には、適用先を Enterprise と Edu に限った文があります。その文は、Work のプレビュー中はオフで、プレビュー終了時に自動でオンになる、と書きます。Business 自体の Work 既定は、その文からは確認できません。Scheduled Tasks は、利用者がその場にいないときも Work の作業を続けられる機能です。Chat は質問に答える面、Codex は開発者向けに始まったコーディングエージェントで、同じブログが Work と並べます。需要の投稿は、Chat、Work、Codex のどれを数えるかを書いていません。
- [GPT-5.6](https://openai.com/index/gpt-5-6/) の製品投稿は、Chat では Plus、Pro、Business、Enterprise が medium 以上の effort で GPT-5.6 Sol を使う、と書きます。effort は、その投稿が medium 以上、と書く設定の名前です。6月26日の Medium と、この effort の medium が同じ設定かは、需要の投稿が書いていません。需要の投稿の標本は Business と Enterprise です。脚注1は Sol 級を large reasoning model とします。medium 以上が Sol になる前の medium が frontier の外だったかは、確認できません。
- 2026年10月7日の Business ノートは、GPT-6 Sol が対象の Business の Chat に入り、設定の Instant から Extra High まで使える、と書きます。Extra High は、そのノートが Instant の反対側に置く設定名です。同じ日の [Enterprise and Edu リリースノート](https://help.openai.com/en/articles/10128477-chatgpt-enterprise-and-edu-release-notes)は、既存の GPT-6 Sol のアクセス設定を同じ範囲で使い、管理者がオフにできる、と書きます。Sol 級は frontier なので、Instant 側の速い設定でも frontier に数えられ得ます。これは、モデル名の GPT-5.5-Instant を frontier から除く脚注1と、別の話です。全ワークスペースの既定が GPT-6 Sol になった日は、確認できません。
- 2026年8月24日の Business ノートは、Premium 席が Standard の5倍の利用枠で、Chat、Work、Codex を覆い、同一ワークスペースで席を混ぜられる、と書きます。活動利用者あたりの指数は、枠の大きい席が増えても上がり得ます。席種がこの標本に入るかは、確認できません。年払いの表記は、Premium が1人あたり月100ドル、Standard が月20ドルです。これは2026年8月24日のノートの金額であり、需要の投稿の指標ではありません。
- 2026年10月28日の Enterprise and Edu ノートは、設定の Instant から、それより上位の thinking への自動切替を廃止した、と書きます。thinking は、そのノートが上位の設定として書く名前です。脚注1が含めるモデル名 GPT-5.5-Thinking と、この設定名が同じものだとは、ノートが書いていません。それ以前に自動切替があった、という記録です。医療向けの特別なルーティングは対象外です。Legacy models（残している古いモデル）は、安全または個人の財務のために自動ルートが残ることがあります。切替先が脚注1の frontier だったかは、確認できません。
- [GPT-6 Astra](https://openai.com/index/gpt-6-astra/) の Enterprise アクセスは、公開時点で既定がオフです。3.50を、Astra が既定でオンだったことから説明する読みは取れません。Business の Astra 既定は、確認できません。Astra のページは、利用が既存の subscription allowances（契約に含まれる利用枠）に入り、枠を超える追加分は credits だと書きます。リクエスト指数は、請求額ではありません。

### 断面の高さと、伸びの高さは別の並び

部門の断面（平均利用者を1とした倍率）と、GPT-5.5 期からの伸びは、別の並びです。伸びの列は、その部門の GPT-5.5 期の比率を基準にした倍率です。scaled GDPval gain は、GPT-5.5 から GPT-5.6 への部門別スコア差を0から1に縮尺した横軸の値です。

列ごとに、その図が使うラベルのまま置きます。略称が同じ部門だとは、投稿が明示していません。

| 見方 | 高い例 | 低い例 |
|---|---|---|
| 部門の frontier 比率（平均利用者 = 1） | Engineering 1.305、IT 1.240、Research 1.182 | Human Resources 0.846、Administrative 0.866、Sales 0.902 |
| GPT-5.5 期比の比率 | Marketing 1.285、Admin 1.285、HR 1.282、Sales 1.282 | Engineering 1.180、IT 1.197、Research 1.202 |
| scaled GDPval gain | Marketing 1.000、Finance 0.861 | IT 0.000、Admin 0.072 |

Engineering は断面では最も高く、伸びの図では19点中いちばん低いです。Marketing は scaled gain が最大で、伸びも1.285です。断面の比率は0.951で、平均を下回ります。

部門と業界のメッセージ比率の図は20ラベルで、Product と Education Professional があります。散布図は19ラベルで、Admin のように短い名前を使います。20ラベルの図と19ラベルの散布図が同一の分類だと、投稿は明示していません。

### 相関 0.34 の幅

19点の縦軸は1.180から1.285までで、幅は0.105です。どの部門も、GPT-5.5 期と比べて比率がおよそ2割前後増えています。

チャートの注記は Pearson 0.34、Spearman 0.28 です。どちらも同じ19点の相関係数で、Spearman は順位の相関です。同じ点で Pearson を計算し直すと0.341で、本文の0.34と小数1桁で一致します。Spearman は同順位の扱いで値が変わるため、注記の0.28は本文の0.34と別の計算です。本文は0.34だけを書きます。

相関の弱さと、縦軸が全員2割前後の伸びに寄っていることは、同じ図表から読めます。著者は、ベンチマークは利用の予測に使える一方、利用を左右する要因をすべて説明するわけではない、と本文で続けます。

### GDPval が測っている作業

脚注3は、GDPval を self-contained professional tasks のベンチマークだと書き、実務の知識労働はしばしばこれより開いた作業だと続けます。2025年9月25日の紹介 [Introducing GDPval](https://openai.com/index/gdpval/) と、論文 [GDPval](https://arxiv.org/abs/2510.04374) の Limitations は、課題が one-shot（プロンプトに文脈が揃った1回の指示）だと書きます。脚注3と衝突しません。

需要の投稿は、GPT-5.5 から GPT-5.6 への部門別スコアの作り方を書いていません。勝率や順位は、この投稿の公開物ではありません。

### 本文と3つの脚注に無いもの

サンプルサイズ、活動利用者の定義と人数、Business と Enterprise の内訳、リクエストの絶対数、金額、生産性、工程時間は、本文と3つの脚注にありません。業界と部門へのマッチ方法とマッチ率もありません。

この投稿の HTML には、PDF へのリンクがありません。2026年7月と9月の “work at the frontier” と題した PDF は別の文書なので、ここの数値に混ぜません。

公開された資料の範囲で、まだ確認できない項目は次のとおりです。

- 活動利用者の定義と人数
- 業界、部門へのマッチ方法とマッチ率
- リクエストに Chat、Work、Codex、Slack 上で ChatGPT を呼ぶ操作が入るか
- Business と Enterprise の内訳
- 2026年4月20日時点の frontier 構成比
- 6月26日の Medium、10月28日以前の自動切替先が、脚注1の frontier か
- Premium 席の混合が標本に入るか
- Business の Astra 既定
- 部門別 GDPval の作り方と、シェア図とのラベル対応

## 役割で上限を分けるときに見る量

導入判断の単位を、全社で一つのモデルから、役割ごとの作業へ移すとき、使える公開事実は部門の断面です。Engineering 1.305 と Human Resources 0.846 は、平均利用者に対する frontier メッセージ比率の差です。費用の差としては測られていません。

伸びの側は、19部門が1.180から1.285に寄ります。能力差の順位で frontier の上限を配ると、断面で平均未満の Marketing に厚い枠が向きます。観測された伸びは、断面で最も高い Engineering が19点中最小です。著者は、ベンチマークは利用を説明し切らない、と書いています。この幅はその記述と整合します。

工程に AI を足しても、全体が速くなった実感が薄い、という観察の需要側の内訳としては、次までがこの投稿から言えます。frontier へのリクエスト指数は、全リクエストより大きく増えました。その増加は、役割ごとにばらついた爆発ではなく、測られた部門のあいだでは近い伸びです。役割で違うのは、もともと frontier へ向くメッセージの割合の断面です。サイクルタイムは、測定項目に入っていません。

## この投稿が支える読み

いまの読みは、次のとおりです。自社のログで長い推論が一部の役割に寄っているなら、その作業と定型作業で上限を分ける材料になります。この投稿だけから、全社一律のモデルライセンスを廃し、GDPval の部門順位で予算を切る結論にはしません。

支えになる事実は4つです。

- 部門のシェアは、平均利用者比で1.305から0.846まで開きます。一律の frontier 利用量で全員を同じように評価すると、この断面差が一つの数字に混ざります。
- 著者は比率の定義を、平均の business user との比較として書いています。Research の1.18は、チャートの1.182と一致します。
- 相関0.34と、縦軸1.180から1.285は、能力の順位を配分の鍵にする読みを弱める材料として、同じ図表にあります。
- Astra のページは、利用が既存の利用枠に入り、追加は credits だと書きます。席の料金の中に frontier の追加費用が収まるとまでは書いていません。

この投稿の外に残る読みは4つです。

- 3.5倍は、利用者の選択、自動切替、新しい Work、Sol が Instant でも frontier に入り得ること、5倍枠の席の混在と、切り分けられていません。
- 役割名での上限は、投稿の結論ではありません。2026年7月9日の Work のブログは、Enterprise と Edu の管理者が、全体の上限を上げずにグループ上限と個人の例外を置ける、と書きます。2026年8月24日の Business は、役割名ではなく Standard と Premium の席で枠を分けます。
- シェアは、マッチした部分集合です。マッチ率とサンプルサイズは、投稿にありません。
- 散布図の19ラベルと、シェア図の20ラベルは、同一分類だと確認できていません。

## 自社のログで先に見る3点

先に見るのは、自社の利用ログです。長い推論の件数が、役割または作業種別ごとに寄っているかを見ます。寄っているなら、その作業の上限と、定型作業の上限を分けます。全員を一つの frontier 利用量で評価する指標は、この投稿の部門断面と相性が悪いです。

GDPval の部門順位、相関0.34、リクエスト指数の3.5倍は、その配分の鍵にしません。3.5倍は、工程が速くなったことの測定でもありません。

ログで見る点は3つです。

1. 役割ごとの frontier 比率の断面。
2. その比率が、モデル更新のあと、全員同じだけ動いたか。
3. 上限が、すでに席種、グループ、個人の例外で分かれているか。

この読みが弱まるのは、次のときです。自社ログで役割間の frontier 比率がほぼ平らなとき。3.5倍の大半が、モデルの振り分けや既定モデルの付け替えだとログ上わかるとき。追加の credits が、すでに役割別に計量されているとき。

## まとめ

2026年12月2日の投稿は、ChatGPT Business と Enterprise の business users について、frontier（large reasoning model）への需要を3つの量で公開しています。活動利用者あたりの週次リクエスト指数、平均利用者を1としたメッセージ比率、GPT-5.5 期と比べた比率の伸びと GDPval の部門差の対応です。指数の最終点は frontier 3.50、全リクエスト1.43で、この2つだけでは期末の構成比は作れません。

部門の断面は Engineering 1.305 から Human Resources 0.846 まで開きます。伸びは19部門が1.180から1.285に寄ります。能力の順位と、いま frontier へ向いている割合は、別の並びです。3.5倍には、自動切替、Work、Sol の設定、席の利用枠が切り分けられずに残ります。

自社ログで役割ごとに寄っているかを見てから、その作業と定型作業の上限を分けます。GDPval の順位、相関0.34、3.5倍は、配分の鍵にしません。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- Mokski, Elliott, and Suproteem Sarkar. “The demand for frontier intelligence.” OpenAI. 2026-12-02. https://openai.com/index/the-demand-for-frontier-intelligence/
- OpenAI. “Introducing GPT-5.5.” 2026-04-23. https://openai.com/index/introducing-gpt-5-5/
- OpenAI. “GPT-5.6.” 2026-07-09. https://openai.com/index/gpt-5-6/
- OpenAI. “GPT-6 Astra.” 2026-09-03. https://openai.com/index/gpt-6-astra/
- OpenAI. “Introducing GPT-6 Sol and Luna.” 2026-09-22. https://openai.com/index/introducing-gpt-6-sol-and-luna/
- OpenAI. “ChatGPT is now a partner for your most ambitious work.” 2026-07-09. https://openai.com/index/chatgpt-for-your-most-ambitious-work/
- OpenAI Help Center. “ChatGPT Business release notes.” https://help.openai.com/en/articles/11391654-chatgpt-business-release-notes
- OpenAI Help Center. “ChatGPT Enterprise and Edu release notes.” https://help.openai.com/en/articles/10128477-chatgpt-enterprise-and-edu-release-notes
- OpenAI. “GDPval.” 2025-09-25. https://openai.com/index/gdpval/
- Patwardhan, Tejal, et al. “GDPval: Evaluating AI Model Performance on Real-World Economically Valuable Tasks.” arXiv:2510.04374. 2025-10-05. https://arxiv.org/abs/2510.04374
