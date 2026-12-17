---
title: "エージェント時代の詰まりは検証にあるとするAddy Osmaniの野心の倍率を読む"
emoji: "🪜"
type: "tech"
topics: ["AIAgent", "Productivity", "ProductManagement", "Experimentation"]
published: true
published_at: 2026-12-17
---

Addy Osmani は 2026-12-02 に X Article「[Your Ambition is your Agent's Bottleneck](https://x.com/addyosmani/status/2128026328871952420)」を公開しました。Osmani の X のプロフィールには、取得時点で「Claude Code @anthropicai」とあります。記事は、コーディングエージェントを使う個人や小さなプロダクトチームに向けて書かれています。

記事の倍率は、作るコストが下がる度合いを指します。「作るコストが 2倍、5倍、10倍、100倍安くなったら、何を狙うか」を段ごとに問い、狙いの大きさ（野心）を決めていきます。原題を直訳すると「野心がエージェントのボトルネックになる」です。作るコストが下がっても狙いが同じままなら、利得は「同じことを速くする」2倍の段にとどまります。狙いを広げると、次に詰まるのは検証と意思決定です。

この記事では次の順で説明します。

1. 枠組みの中身（段、検証の層、信号、演習）
2. 記事が引く数字や歴史の事例を一次資料と照らしたときの注意点
3. 小さなチームが取り入れる範囲と、取り入れない範囲

記事は著者の考えを述べたエッセイで、測定結果の報告ではありません。この点を先に押さえておくと、後の節が読みやすくなります。

![記事の全体像](/images/your-ambition-is-agents-bottlene_20261216/overview.png)
*この記事の全体像。以下、順に解説します。*

## 「Your Ambition is your Agent's Bottleneck」とは

### 概要

Osmani の主張は「エージェントが仕事そのものをこなすようになると、詰まるのは検証と意思決定である」というものです。ここでいう検証は 3 つの仕事を指します。

- 正しいか確かめる
- 出すと決める
- 出さない（殺す）と決める

段が上がるごとに作り変える対象は、ツール、プロセス、検証、意思決定の順です。記事は工場の電化、実験文化、プロダクトの事例、見積もりを 30 で割る演習、リポジトリに置く `IMPOSSIBLE.md` を一つの流れにまとめています。著者は締めくくりで、自分は AI ラボの立場から書いており、多くの読者はトークン（AI の利用量）の予算を気にする必要がある、と断っています。そのうえで、トークンを使い切ることは勧めず「既存の計画から野心的な課題を一つ選べ」と書いています。

公開から 2 週間後の 2026-12-16 時点で、投稿のいいねは約 2.0 万（19,611）、表示は約 880 万（8,789,852）でした。

### 倍率は「問い」として使う

倍率は生産性の宣言ではありません。本文には "Not as a productivity statement, but as a question" とあります。問いの形は「これを作るコストがこの倍率だけ下がったら、何をするか」です。

次の表の「作り変えるもの」は、その段に進むために作り変える必要がある仕組みです。たとえば 10倍の段では、作るものと計画が変わります。そのとき、手で差分を確かめるやり方のままでは検証が追いつかないので、検証の仕組みを作り変えます。

| 段 | していること | 段ごとの問い | 作り変えるもの |
|---|---|---|---|
| 2倍 | 同じことを速くする | 何を任せられるか | ツール |
| 5倍 | 複数の作業（エージェントのブランチ 3〜5 本など）を同時に進める | 自分は何を待っているか | プロセス |
| 10倍 | 次の十機能や四半期のロードマップを週単位で扱う | 作るコストが 10 分の 1 なら何を作るか | 検証 |
| 100倍 | 20 の実験、確信の持てなかった製品、次の製品を試す | 試すことがほぼ無料なら何を試すか | 意思決定と中止 |

段は飛ばしてもかまいませんが、検査（次節で説明する検証の仕組み）は飛ばせません。本文には "You can skip rungs, but you can't skip the checks." とあります。倍率を上げてよいのは、検査が追いつく速さまでです。段を上げた後に revert rate（取り込んだ変更を戻した割合）が上がり続けるなら、段を戻して検査を足す、と記事は書いています。

```mermaid
flowchart TD
  q["問い: 作るコストがこの倍率だけ下がったら何をするか"] --> r2["2x: 同じことを速くする"]
  r2 --> r5["5x: 複数の作業を同時に進める"]
  r5 --> r10["10x: 次の十機能や<br/>ロードマップを週単位で扱う"]
  r10 --> r100["100x: 20 の実験や<br/>次の製品を試す"]
  r2 --> c2["変える対象: ツール"]
  r5 --> c5["変える対象: プロセス"]
  r10 --> c10["変える対象: 検証"]
  r100 --> c100["変える対象: 意思決定と中止"]
```

Anthropic のエンジニアリングマネージャーである Felix Rieseberg は、[野心を 4 つの型に分けています](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)。

- Speed: 同じ仕事を短い時間で行う
- Altitude: 個々のタスクより、次に起きてほしい成果へ視点を上げる
- Depth: その分野の第一人者のように、生データや道具まで一段深く触る
- Range: 自分の分野の外の知識と道具を使う

Osmani はこのうち 2倍を Speed に当て、100倍を Range に近いと対応させています。

### 検証の 4 層と 3 つの信号

検証は次の 4 層で組み立てます。

| 層 | 例 |
|---|---|
| 自動で落とす | tests、evals（AI の出力を採点するテスト）、types、visual diffs、perf budgets |
| 安全に出す | previews、feature flags、staged rollouts、kill switch |
| 実ユーザーの短い信号 | 少人数での利用、ドッグフード |
| 作る前に合意した良さの定義 | 残す基準と kill date（基準に届かなければ打ち切る期日） |

検証が回っているかは、次の 3 つの信号で見ます。

- revert rate（取り込んだ変更を戻した割合）
- 証拠が出てから決定するまでの時間
- 基準に届かなかったものを、期日どおりに殺した割合

本文はこれらの計算式を示していません。

```mermaid
flowchart TD
  v["検証: 正しいか、出すか、殺すか"] --> l1["自動で落とす"]
  v --> l2["安全に出す"]
  v --> l3["実ユーザーの信号"]
  v --> l4["作る前に合意した良さの定義"]
  v --> s1["revert rate"]
  v --> s2["証拠から決定までの時間"]
  v --> s3["未達を期日どおり殺した割合"]
```

### 見積もりを 30 で割る演習

本文は、見積もりを 30 で割る作業を約束ではなく演習だとしています。30 は演習用の定数で、測定から出した係数ではありません。割った工期では終わらない理由を挙げ、それを 3 つの山に分けるのが目的です。

| 山 | 中身 | 扱い |
|---|---|---|
| 本当の制約 | 生成が速くなっても縮まらないもの | 今日から並行して着手する |
| 引き継いだ制約 | 人が手で作っていた頃の速度に合わせた手続き（例: 二往復する設計文書） | プロトタイプが無かった時代の手続きでないかを見直す |
| 検証の制約 | 出してよいかを確かめる仕組みの不足 | 投資する。本文はここを本当の上限と書く |

本文は SSO（シングルサインオン）対応をシナリオとして挙げています。テスト用の認証基盤との結合はエージェントが 1 日で出せます。それでも、セキュリティレビューと顧客側 IT 部門の手続きが本当の制約として残ります。かかる期間は 2 週間になり得ても、四半期にはならない、という例です。

```mermaid
flowchart TD
  est["見積もりを 30 で割る"] --> real["本当の制約: 今日から並行して着手する"]
  est --> inherited["引き継いだ制約: 人が手で作っていた頃の速度に合わせた手続き"]
  est --> verify["検証の制約: ここに投資する"]
```

バックログは優先度に加えて、リスクと検証のしやすさでも分けます。価格、中核の体験、信頼のように、リスクが高く検証しにくいものに人の時間を残します。

### 会議の代わりに実験の漏斗を使う

記事は、会議で一案に決める代わりに、次の漏斗で候補を絞ることを勧めています。

1. 動くプロトタイプを 10 個作る
2. 一日ドッグフード（自分たちで使ってみる）して、半分ほどの約 5 個を捨てる
3. 5 人でユーザーテストする
4. 2〜3 個を fake-door（まだ無い機能の入口だけを置いて反応を見る方法）か小さなコホートで試す
5. 最後の 1 つを現行版と A/B テストする

学ぶために作ることと、維持するために残すことは分けて考えます。例文は「依頼者の 15% が 30 日後も毎週使っていたら残す」です。kill date を先に書き、殺したことを祝います。本文は「作るのが安くても、維持するのが安いとは限らない」として、"Code is cheap. Promises aren't." とも書いています。

記事は、プロダクトの野心の 4 つ目として次の例を挙げます。Intel の Andy Grove が 1985 年に Gordon Moore に聞いたとされる「新しい CEO なら何をするか」という問いと、Slack や Basecamp のように別の目的で作った道具が製品になった話です。記事はほかに、工場の電化（動力を替えても配置を変えるまで利得が薄かった）と、エンパイア・ステート・ビルディングの工期（速さは計画の性質だった）も引いています。これらの事例の正確さは後の注意点で扱います。

### IMPOSSIBLE.md

`IMPOSSIBLE.md` は、エージェントでできなかった課題を記録しておくファイルです。失敗した task、prompt、context、落ちた check の 4 つを残し、モデルが新しくなったら再実行します。モデルは数か月で変わるので、今日できなかったことが次のモデルではできる、という前提です。

## 注意点

この記事は到達報告ではなく枠組みです。ただし倍率、歴史の事例、実験の割合をそのまま社内の KPI にすると、過大な期待になります。記事中の言い方と、公開されている一次資料の記述を並べると次のようになります。

| 記事の言い方 | 一次資料の記述 | どこまで信じてよいか |
|---|---|---|
| 2倍、5倍、10倍、100倍 | 本文が "Not as a productivity statement" と書く | 診断の名前。工数がその倍率になるという測定ではない |
| 話した相手の多くは、実際は 2倍なのに 10倍だと思っている | 著者が会話から得た印象。母数は示されていない | 自己申告。組織の現在地を調べた結果ではない |
| スロップ（質の低い生成物）は 2 年前より 1000 倍安く作れる | 出典が本文に無い | 出典なしの修辞。倍率の根拠に使わない |
| 見積もりを 30 で割る | 本文が「約束ではなく演習」と書く | 障害の仕分けに使う。納期の係数にしない |
| 15% が 30 日後も毎週使う | 説明のための例文 | 残す基準は自社で決める |
| 1900 年頃に蒸気機関を電動機へ替えたがラインシャフト（工場全体に動力を伝える長い回転軸）を残し、生産性はほぼ変わらなかった | [David 1990](http://www.dklevine.com/archive/refs4115.pdf) によると、1899 年の米国で電動機は工場の機械駆動の 5% 未満。半分強に達したのは 1920 年代初頭。移行期の主流は group drive（モーターが軸の区間ごとに回す方式） | 配置を変えるまで利得が薄いという方向は合う。年と方式は記事のほうが粗い |
| 工場主は愚かではなかった。利得を得たのは配置を変える勇気を持った側 | David は、まだ使える工場を建て替える採算が合わなかったと書く。p.360 で "Computers are not dynamos." と警告している | 採算の話への言い換えは公平。勇気という教訓は Osmani の解釈 |
| 10倍の改善は 10% の改善より易しいことが多い | [Teller 2019](https://blog.x.company/we-choose-to-go-to-the-moon-89596ef81e98) は "It's easier to get people to work on making something 10X better than to get them to help make it 10% better." と書く | 人を動かす話。工数がどう決まるかの話ではない |
| Amazon で試した変更の半分超は、狙った指標を動かさなかった。優先順位の選別を通過した後でもそうだった | [Kohavi のインタビュー](https://experimentationjobs.com/interviews/ronny-kohavi-my-experimentation-career-journey/)は、2003 年の Weblab（Amazon 社内の実験基盤）を振り返って "more than 50% of our ideas failed to move the metrics they were designed to improve." と語る | 半分超という点は本人の回想と合う。対象は ideas で、changes ではない。「選別を通過した後」はインタビューに無い |
| Booking.com は常時 1000 本超のテストを回している | 2017 年の[著者プレプリント](https://arxiv.org/html/1710.08217v1)は "more than a thousand concurrent experiments" と書く。2024 年と 2026 年の自社記事は約 1000 本 | 規模の記述としては合う。2026 年の記事にある「80% に検出力計算（効果を見つけるのに必要な標本数の見積もり）が無かった」は初期ダッシュボードの例で、現行の欠測率ではない |
| 5 人のテストでユーザビリティの問題の多くが見つかる | [Nielsen 2000](https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/) は、小さいテストを繰り返せと書く。全問題を見つけるには少なくとも 15 人。定量調査は[別記事](https://www.nngroup.com/articles/quantitative-studies-how-many-users/)で 20 人 | 問題発見の段には使える。15% のような割合の判定には使わない |
| 2倍は Felix の Speed、100倍は Range に近い | Speed の定義は "The same work in less time"。Range は複数分野の知識と道具 | 2倍と Speed は一致する。100倍と Range は Osmani 自身も "close to" と留保している |
| Slack は失敗したゲームスタジオのチャット、Basecamp はウェブデザイン会社のプロジェクトツール | Basecamp は[受託デザイン会社が自分たちのために作った](https://medium.com/@jasonfried/basecamp-the-origin-story-f509fdd725f8)もの。Slack は[閉じたゲーム会社がメッセージ技術を持っていた](https://web.archive.org/web/20121119062458/http://www.glitch.com/closing/)こと、[当初は社内ツールだった](https://www.sec.gov/Archives/edgar/data/1764925/000162828019008125/slack424.htm)ことまでが一次資料に書かれている | Basecamp は失敗した会社の事例ではない。Slack を「ゲームのチャットそのもの」とする記述は一次資料に無い |
| エンパイア・ステート・ビルディングは約 13 か月で建ち、鉄骨は週に数フロア進んだ。速さは計画の性質だった | [公式の History](https://www.esbnyc.com/about/history) は、骨組みが週 4.5 階、完了まで "one year and 45 days" と書く | 工期は記事の「約 13 か月」より長い。「速さは計画の性質」は著者の解釈 |
| Grove が 1985 年に Moore へ「新しい CEO なら何をするか」と聞いた | 回想録の該当ページを確認できていない | 意思決定の問いの型として読む。Intel の因果の証拠にはしない |

自己申告の速さと実測が食い違う例として、METR の無作為化比較試験があります（[論文](https://arxiv.org/html/2507.09089)、[解説ブログ](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)）。

- 対象: 経験のあるオープンソース開発者 16 人、246 タスク
- 条件: 2025 年 2〜6 月時点の AI ツールを使ってよいとした
- 結果: 完了時間は 19% 増えた
- 開発者の認識: 事前は 24% 短縮すると予想し、事後も 20% 短縮したと信じていた

論文の著者（METR の研究者）は、経験の浅い人、見慣れないコード、将来のモデルにこの結果を一般化しないよう書いています。2026-02-24 の[続報](https://metr.org/blog/2026-02-24-uplift-update/)は、後期の実験は選択バイアスで信頼できないと書いています。そのうえで参考値として、後期の実験での完了時間の変化を次のように報告しています。マイナスは時間が短くなったことを表します。

- 元の参加者の一部: -18%（区間 -38%〜+9%）
- 新規の開発者: -4%（区間 -15%〜+9%）

METR の研究者は、2026 年初めのほうが速くなっているだろうと書く一方で、その大きさの証拠は弱いとも書いています。

2025 年の 19% 増を、今の一般的な速度として使うことはできません。この試験から読み取れるのは、自己申告の倍率と実測がずれうることです。これは Osmani の「2倍なのに 10倍だと思っている」という注意と同じ方向を指しています。

## 工場の電化の話から何を読み取るか

David 1990 から読み取れるのは「新しい動力を古い配置のまま使うと、利得は薄い」という点までです。David によると、配置を変えるには学習と補完的な投資が必要で、採算が合うまで数十年かかりました。論文は「コンピュータは発電機より慣性が強い」とも書いています。エージェントで生成が安くなったから今期中に同じ変化が起きる、という主張をこの論文は支えていません。

## 小さなチームはどこまで取り入れるか

記事は「検証が追いついているかを見る診断」として使えます。倍率を工数や売上の目標として使うのは避けます。

### 取り入れる

| やること | 具体的な進め方 |
|---|---|
| 頼み方を段で言い表す | 課題ごとに 2倍・5倍・10倍・100倍のどれとして頼んでいるかを一言書く。言葉は診断に使い、目標にはしない |
| 検査を先に一つ足す | ローカルのテスト、プレビュー、フラグ、戻す手順のどれかを入れる。revert rate を見るなら、分母（取り込んだ変更の数）、分子（戻した数）、期間を自分たちで先に決める |
| 30 で割る演習を一度だけやる | 障害を 3 つの山に分ける。本当の制約は今日から着手し、検証の不足は生成より先に埋める。セキュリティレビューや顧客側の手続きは、生成が一日で終わっても残る |
| 会議の前に実験の漏斗を通す | プロトタイプを少数作り、一日触って半分近く捨て、残りを 5 人で問題発見に回す。A/B テストはトラフィックが足りるときだけ最後の 1 つに使う |
| 残す基準と kill date を先に書く | 公開前に一行で書く。15% と 30 日は例文なので、自社の数字に置き換える。殺したことも記録する |
| `IMPOSSIBLE.md` を置く | task、prompt、context、落ちた check の 4 つを残し、新しいモデルが出たら再実行する |
| 野心的な課題を一つ選ぶ | 既存の計画から一つ選ぶ。トークン予算を使い切る必要はない |

### 取り入れない

- 2倍、10倍、100倍を、四半期の工数目標や評価指標にする
- 「スロップは 1000 倍安い」を、レビューを減らす理由にする
- Booking.com の同時 1000 本を、トラフィックの小さい製品の実験本数の目標にする
- 5 人のテストで、残すか殺すかの割合を決める
- 工場の話を「勇気があれば今期中に配置を変えられる」という日程の根拠にする

### 方針を見直すきっかけ

- 段を上げた後、自分たちで決めた期間の revert rate が上がり続けている。記事の指示どおり段を下げ、検査を足す
- 速くなったという自己申告と、戻した回数や障害の件数が逆の方向を向いている。倍率の自己評価をいったん捨てる

記事自身も、顧客の注意、意思決定の周期、テイストのように人の側に残るものは、エージェントでは直らないと書いています。10倍や 100倍の段で残る障害は、生成の外にあります。

## まとめ

- Osmani の倍率は生産性の宣言ではなく「作るコストがこれだけ下がったら何をするか」という問いです。段を飛ばしてもよいが、検査は飛ばせません。
- 詰まりは検証にあります。正しいか確かめる、出すと決める、殺すと決める、の 3 つを、4 層の検証と 3 つの信号で回します。
- 記事が引く工場の電化、Amazon、Booking.com、Nielsen、Slack、エンパイア・ステート・ビルディングの事例は、一次資料と比べると粗かったり、著者の解釈が入っていたりします。方向を示す例として読み、数字は目標にしません。
- 小さなチームは、検査を一つ足す、30 で割る演習で障害を仕分ける、kill date を先に書く、`IMPOSSIBLE.md` を置く、の 4 つから始められます。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [Addy Osmani「Your Ambition is your Agent's Bottleneck」(X, 2026-12-02)](https://x.com/addyosmani/status/2128026328871952420)
- [Felix Rieseberg「How to be more ambitious: A tutorial for humans with models」](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/)
- [Paul A. David「The Dynamo and the Computer」American Economic Review 80(2), 1990](http://www.dklevine.com/archive/refs4115.pdf)
- [Astro Teller「We choose to go to the moon」(2019-07-23)](https://blog.x.company/we-choose-to-go-to-the-moon-89596ef81e98)
- [Ronny Kohavi インタビュー (Experimentation Jobs)](https://experimentationjobs.com/interviews/ronny-kohavi-my-experimentation-career-journey/)
- [Kaufman, Pitchforth, Vermeer「Democratizing online controlled experiments at Booking.com」arXiv:1710.08217](https://arxiv.org/html/1710.08217v1)
- [Booking.com「Meta-experiments」(2024-06-25)](https://booking.ai/meta-experiments-improving-experimentation-through-experimentation-6bdee314c512)
- [Booking.com「Scaling Experimentation Quality at Booking.com」(2026-03-24)](https://booking.ai/scaling-experimentation-quality-at-booking-com-726152ee4ef0)
- [Jakob Nielsen「Why You Only Need to Test with 5 Users」(NN/g, 2000)](https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/)
- [Jakob Nielsen「Quantitative Studies: How Many Users to Test?」(NN/g, 2006)](https://www.nngroup.com/articles/quantitative-studies-how-many-users/)
- [Jason Fried「Basecamp: The origin story」(2015-10-07)](https://medium.com/@jasonfried/basecamp-the-origin-story-f509fdd725f8)
- [Tiny Speck「A Sad Announcement from Tiny Speck」(2012, Wayback Machine)](https://web.archive.org/web/20121119062458/http://www.glitch.com/closing/)
- [Slack Technologies, Inc. Form 424 (SEC, 2019-06-20)](https://www.sec.gov/Archives/edgar/data/1764925/000162828019008125/slack424.htm)
- [Empire State Building「History」](https://www.esbnyc.com/about/history)
- [Becker et al.「Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity」arXiv:2507.09089](https://arxiv.org/html/2507.09089)
- [METR 研究ブログ (2025-07-10)](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)
- [METR「We are Changing our Developer Productivity Experiment Design」(2026-02-24)](https://metr.org/blog/2026-02-24-uplift-update/)
