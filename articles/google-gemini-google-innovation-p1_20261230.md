---
title: "試験環境から複製された Gemini 4 Hydrogen と Carbon のコード"
emoji: "🔐"
type: "tech"
topics: ["Gemini", "GoogleCloud", "Security", "LLM"]
published: false
---

2026年12月24日と25日、Google は Gemini のモデルを置いた独立したクラウドの試験環境への侵入を受けました。攻撃者は従業員の認証情報に絡む脆弱性を使い、広く提供されている Gemini 4 Hydrogen と Gemini 4 Carbon の、それぞれの版からコードの複製を取得しました。この記事は、2026年12月29日の公式ブログと、Alphabet が米証券取引委員会へ出した届出（Form 8-K）が書いた事実、その文言から広げるとずれる読み、自社の試験環境に置いたモデルのコードを、複製されたときに外へ出る単位で分ける台帳の切り方を、この順で書きます。

![記事の全体像](/images/google-gemini-google-innovation-p1_20261230/overview.png)
*この記事の全体像。以下、順に解説します。*

## 試験環境から出たコードの複製とは

公式が分けているのは、侵入した場所、そこにあったモデルのコード、取得された複製、そして届いていないと書いたデータです。「広く提供されている」はモデルの配信面の話であり、侵入したと書かれた場所は試験環境のままです。

Heather Adkins（セキュリティエンジニアリング担当バイスプレジデント）と Chris Betz（Google Cloud の CISO）は、2026年12月29日のブログで次のように公表しています。

> On December 24 and 25, 2026, Google experienced a cyber intrusion into a standalone cloud testing environment hosting Gemini models. The attacker exploited a vulnerability involving an employee credential to obtain copies of code from versions of two widely available AI models — Gemini 4 Hydrogen and Gemini 4 Carbon.

同日、親会社 Alphabet は米証券取引委員会へ Form 8-K を出しました。項目は Item 1.05 Material Cybersecurity Incidents（登録者が重要と判断したサイバーセキュリティ事案の届出）です。報告対象日は 2026年12月24日、署名は Kent Walker（Corporate Secretary）で 2026年12月29日です。8-K の本文は上の侵入の記述と同じ骨格で、金額の記載はありません。ブログの第3段落以降は 8-K にはありません。

公式の呼び方は、次の表に揃います。

| 公式の呼び方 | 書かれている内容 |
|---|---|
| standalone cloud testing environment | Gemini のモデルを置いた、独立したクラウドの試験環境 |
| widely available | Gemini 4 Hydrogen と Gemini 4 Carbon。どちらも広く提供されている、と書かれている |
| copies of code from versions of | その二つの、それぞれの版から取得したコードの複製。どの版かは指定がない |
| a vulnerability involving an employee credential | 従業員の認証情報に絡む脆弱性。それ以上の分類は書いていない |
| signs が無い、と書いたもの | モデルの改ざん、内部者の関与、顧客データ、利用者データ、学習データへの不正アクセス |
| indication が無い、と書いたもの | 他のモデルへのアクセス。未公開の次世代モデルを含む |
| 対応として書いたもの | 試験環境へのアクセス遮断、法執行機関（law enforcement）との調査。機関名はブログにも 8-K にも無い |
| 運用 | 製品と運用は通常どおり |

signs は「兆候」、indication は「アクセスしたことを示す徴候」として、公式は別の語を使っています。

```mermaid
flowchart TD
  attacker["攻撃者"] --> weakness["従業員の認証情報に絡む弱点"]
  weakness --> testenv["独立したクラウド試験環境"]
  testenv --> hydrogen["Hydrogen の版のコード"]
  testenv --> carbon["Carbon の版のコード"]
  hydrogen --> copies["取得されたコードの複製"]
  carbon --> copies
  serving["広く提供されている配信面"] -.-> hydrogen
  serving -.-> carbon
```

配信面から Hydrogen と Carbon の箱への点線は、公式が二つのモデルを widely available と呼んでいる、という意味です。配信面そのものに入った、とは公式は書いていません。顧客データ、利用者データ、学習データ、他のモデルは、取得物の箱に入っていません。

事件より前の提供範囲は、モデルごとに公式記事が分かれています。

| モデル | 事件より前の公式の提供 |
|---|---|
| Gemini 4 Hydrogen | 2026年11月12日（ページ注記は Last updated November 16, 2026）。Google AI Studio（モデルを試す公式の画面）のすべての提供段階、Gemini API、Gemini for business（業務利用向けの提供）、Gemini アプリ、Google 検索。有料の Google AI Pro と Ultra では Google Antigravity（エージェント向けの開発環境）でも使える |
| Gemini 4 Carbon | 2026年11月10日の記事は、その2週間前に Fairwind Program（防御側へ先に出す公式の経路）経由で防御側の一部へ出した、と書く。11月10日以降は、支払いのある開発者と企業向け API、および Google AI Ultra の加入者へ展開 |
| Gemini Helium | 2026年12月18日に公開。Hydrogen と比べて速く安くする、と書く。事件ブログが複製を得たと名指ししたモデルには無い |

事件の日付は、Hydrogen の11月12日と Carbon の11月10日より後です。Carbon の10月28日の発表は限定公開の側であり、11月10日の記事が提供範囲を更新しています。

## 注意点

短い公式文に、見出しが足しやすい読みがあります。公式の文言に戻すと、次の表になります。

| 広がりやすい読み | 公式文が置いている範囲 |
|---|---|
| モデルの重み（weights。台帳の重要度ではない）が盗まれた、または盗まれていない | ブログと 8-K に weights という語は無い。コードの複製に含むとも含まないとも書いていない |
| 一般提供の配信面が破られた | 侵入の文は試験環境。製品と運用は通常、と書く |
| Carbon は事件時点も一般には出ていない | 11月10日の公式は提供開始を書いている。Reuters 英語版の「一般非公開」は、その記事および事件ブログの widely available と衝突する。10月28日の限定公開とは一致する |
| Hydrogen も Carbon も同じ条件で誰でも使える | 上の表のとおり提供面は違う。どちらも「誰でも同じ条件」とは定義していない |
| Helium も複製された、または Hydrogen は Helium に置き換わって引退した | 名指しは Hydrogen と Carbon。Helium は12月18日公開の別モデルで、事件ブログに名前が無い。試験環境にあったかも書いていない |
| 入口は盗まれた正規の認証情報、実装欠陥、過剰な権限のどれかだと特定できる | 公開文は「従業員の認証情報に絡む脆弱性」までで、種類を選んでいない |
| この侵入の手口は蒸留だった | ブログ第3段落は More broadly で始まる、Google と他社への複数の試みであり、この侵入の手口としては書かれていない。8-K にはこの段落が無い |
| FBI が捜査している | 公式ブログと 8-K は law enforcement とのみ書く。機関名はどちらにも無い |
| 8-K が出たので金額や、試験環境の認可が本番より弱かったことが確定した | Item 1.05 は、投資家向けに重要だと会社が判断した届出。本文に金額も、認可の強弱も無い |

モデルの重み（weights）は、後の台帳で使う「行の重要度」ではありません。公式文は、取得物をコードの複製と書いており、weights という語は置いていません。チェックポイントは、そのコードの複製とは別に、公式が複製へ含むと追記したときだけ行を上げる対象です。公開の見出しに “weights have been stolen” という読み方があります。公式が複製に重みまたはチェックポイントを含むと追記すれば、被害の質はコードの複製より重くなります。含まれない場合、推論の振る舞いは配信 API からも観測できる範囲と重なる可能性があります。どちらも、いまの公式文では未確定です。

この侵入の CVE 番号は、ブログと 8-K にありません。NVD（米国の脆弱性データベース）のキーワード検索（“Gemini testing environment employee credential”、応答時刻 2026-12-29T23:48:29.190）の totalResults は 0 でした。これはその語での検索結果であり、別の説明文の CVE が別番号で存在する可能性まで閉じるものではありません。

日本経済新聞の 2026年12月30日 1:36（日本時間）の見出しは「FBIは捜査」で、見えるリードは英フィナンシャル・タイムズがそう報じたと書いています。捜査の有無は、公式ブログと 8-K では確定していません。

## 自社の試験環境にモデルのコードを置くとき

公式が認めた実害は、独立した試験環境に置いてあった、既に広く提供されている二モデルの版のコードが複製されたことです。止まったのではなく、複製された、という出来事です。環境の名前が試験であることは、その複製を実害の外へ出す理由にはなりません。

一方で、公開事実は「試験の例外アカウントと認証情報を本番同等にせよ」の原因証明には届きません。公式は、試験側の認証情報が本番より弱かった、例外アカウントがあった、持出ログが粗かった、とは書いていません。

台帳は、環境の名前ではなく、複製されたときに外へ出る行で分けます。この事件について公式文が支える行は、次の1行です。

既に広く提供しているモデルのコードが、試験環境から複製された。

重み、学習データ、未公開モデルは、公式が同じ行に入れていないので、台帳でも同じ行に潰しません。顧客データ、利用者データ、学習データについては、公式が不正アクセスの signs は無いと書いています。他のモデルについては、アクセスした indication は無いと書いています。未公開モデルと同じ認可単位だった、とまでは書いていません。分けるのは、ラベルが守らなかったもの（その環境に置いたコード）と、守ったと公式が書くものです。

認証情報は、その行とは一段分けます。公開事実が示すのは、従業員の認証情報に絡む弱点が、試験環境のモデルコードへ届いたことです。届いた先の認可と、認証情報そのものの保護は、別の制御です。弱点の種類が分からないうちに、「試験の例外アカウントを本番と同じ強さにせよ」とこの事件の教訓として断定すると、原因の証明を超えます。言えるのは、試験環境にコードを置くなら、そのコードへ届く認証情報を、環境が試験だからという理由では弱く扱わない、という方針の候補です。原因がそれだったとは、公式は言っていません。

公式が追記した場合に、台帳のどこを上げるかは次のとおりです。

| 公式が追記した内容 | 台帳で変えるところ |
|---|---|
| 複製に重みまたはチェックポイントを含む | 行の重要度を、コードの複製より上にする |
| 入口は試験環境に限った例外アカウントだった | 例外アカウントを本番と同じ強さにする処方は、この事件の原因に合う |
| 一般提供の配信面にも入った | 試験環境の話では終わらない |

## まとめ

2026年12月24日と25日の侵入で、公式が認めたのは、独立したクラウド試験環境に置いてあった Gemini 4 Hydrogen と Gemini 4 Carbon の版のコードが複製されたことです。顧客データ、利用者データ、学習データ、他のモデルへの到達は、signs または indication が無いと書かれています。製品と運用は通常、と公式が書いています。

自社で同じ形の台帳を切るなら、環境の名前ではなく、複製されたときに外へ出るものの行で分けます。認証情報の弱点の種類は、この公式文からは特定できません。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [Unauthorized exfiltration from a testing environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)（Heather Adkins、Chris Betz、2026年12月29日）
- [Alphabet Inc. Form 8-K（Item 1.05、報告対象日 2026年12月24日）](https://www.sec.gov/Archives/edgar/data/1652044/000165204426000091/goog-20261224.htm)
- [Introducing Gemini 4 Hydrogen](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/)（2026年11月12日）
- [Introducing Gemini 4 Carbon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-carbon/)（2026年10月28日）
- [Gemini 4 Carbon is now available](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/)（2026年11月10日）
- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)（2026年12月18日）
- [Reuters: Google says attacker stole code of two Gemini AI models](https://www.reuters.com/technology/google-says-attacker-stole-code-two-gemini-ai-models-testing-environment-breach-2026-12-29/)
- [日本経済新聞（見出しとリード）](https://www.nikkei.com/article/DGXZQOGN293JW0Z21C26A2000000/)
- [NVD CVE API 2.0 の当該キーワード検索](https://services.nvd.nist.gov/rest/json/cves/2.0?keywordSearch=Gemini%20testing%20environment%20employee%20credential&resultsPerPage=1)
