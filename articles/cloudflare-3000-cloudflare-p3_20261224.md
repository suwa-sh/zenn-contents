---
title: "Cloudflareの対応件数3000%増と非本番とAPIトークンの守り方"
emoji: "🛡️"
type: "tech"
topics: ["Cloudflare", "Security", "WAF", "API"]
published: false
---

Cloudflare は 2026年12月22日、脅威インテリジェンスとインシデント対応の組織 Cloudforce One と、その対応部隊 REACT の記録として、エージェント型の攻撃と、それに対する防御手順を公開しました。数字は同社の対応呼び出しの増え方です。この記事では、報告が指す攻撃の経路と、同日に発表された Autonomous WAF を含む 4 層の防御がどこを受け持つかを整理し、非本番環境と API トークンをどの順で止めるかをまとめます。

![記事の全体像](/images/cloudflare-3000-cloudflare-p3_20261224/overview.png)
*この記事の全体像。以下、順に解説します。*

## Cloudflare が報告したエージェント型攻撃とは

**REACT**（REACT Incident Response Unit）は、Cloudflare の Cloudforce One が持つインシデント対応の部隊です。同部隊へのインシデント対応の呼び出しが、2026年12月1日以降に 3,000% 増えた、と [防御の現場報告](https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/) は書いています。観察は同チームが複数の環境、業種、地域で追った記録に基づく、としています。

この加速に使われている枠組みを、Cloudflare は **Agentic Offensive Frameworks（AOF）** と呼んでいます。人が依頼した侵入作業を、偵察、エラーの解釈、次のリクエストの書き換え、認証情報の利用まで、ツール呼び出しの列として回す枠組みです。報告が名指しするのは **ARTEX** です。ARTEX は、AOF として挙げられた攻撃側の侵入テスト用オーケストレータで、Cloudflare の防御機能ではありません。Cloudflare が別記事で扱っており、攻撃者はそのクローンや改造版を使った、としています。国家支援型のアクターが政府機関の侵害に使った例もある、と同社は述べています。

公開された観察は、次の 4 点にまとまっています。

| 観察 | 報告が示していること |
|---|---|
| 呼び出しの増加 | 2026年12月1日以降、REACT へのインシデント対応の呼び出しが 3,000% 増えた |
| 非本番への集中 | staging、development、test、QA、UAT、公開された PR プレビュー、忘れられたリージョン API が優先して探される |
| エラーの再利用 | 通常のエラーメッセージやステータスコードが、次のリクエストを直す材料になる |
| 盗難トークン | 読み取り専用トークン 1 件で、約 10 時間に 28 GB 超が抜かれた。既存のレート制限は速度を落とした、と書かれている |

非本番が狙われる理由は、本番と同じコード、認証情報、複製データがある一方で、監視、パッチ、入口の制御が本番より薄いことが多い、という指摘です。カスタムドメインの手前にだけ防御があり、プラットフォーム既定のホスト名からは同じバックエンドに届いた、という事例も報告されています。既定のホスト名とは、カスタムドメインとは別に基盤が最初から持っている到達用の名前です。棚卸しの対象には、その名前も含まれます。

アプリケーション攻撃の重心は、単発の SQL インジェクションから、業務ロジックの悪用へ移っている、とも書いています。挙げられているのは、クロスサイトリクエストフォージェリ（CSRF）、**BOLA**（Broken Object Level Authorization、オブジェクトごとの認可漏れ）、トークン検証の不備、多要素認証の迂回です。BOLA は、識別子を変えるだけで他人の対象に届いてしまう不備を指します。

同じ日に、Enterprise 契約者向けの申し込み制の試験提供（closed beta）として **Autonomous WAF** が [別記事](https://blog.cloudflare.com/autonomous-waf/) で発表されています。ここでいうゾーンは、Cloudflare に登録したドメイン 1 件です。登録したゾーンの直近トラフィックを約 10 分ごとにまとめ、そのゾーン自身の平常時と比べて、単発の署名では見えない探査、複数リクエストにまたがるパターン、異常を探す機能です。現行の beta は通知と、遮断用カスタムルールの提案までで、既定ではリクエストを遮断もチャレンジもしません。

Cloudflare が同時に示した防御は、役割の違う 4 層です。番号は着手の順番ではありません。先にやることは、後の手順に書きます。

```mermaid
flowchart LR
    subgraph Attack["エージェント型の攻撃"]
        A1["連続した探査と<br/>エラーの解釈"]
        A2["出口IPの分散"]
        A3["盗難トークンによる<br/>まとまった取得"]
    end
    subgraph Surface["報告された攻撃面"]
        S1["非本番と<br/>プレビューURL"]
        S2["既定ホスト名と<br/>業務ロジック"]
        S3["データ取得のAPI"]
    end
    subgraph Defense["示した4層"]
        D1["棚卸しと<br/>AccessとTunnel"]
        D2["トークン単位の<br/>回数制限と失効"]
        D3["Managed Rulesの<br/>遮断と入力検証"]
        D4["Autonomous WAF<br/>約10分周期"]
    end
    A1 --> S1
    A1 --> S2
    A2 --> S2
    A2 --> S3
    A3 --> S3
    D1 --> S1
    D1 --> S2
    D3 --> S2
    D4 --> S2
    D2 --> S3
```

第 1 層は、公開ホストの棚卸しと、**Identity-gated edge** です。Identity-gated edge は、[参照アーキテクチャ](https://developers.cloudflare.com/reference-architecture/architectures/identity-gated-edge/) の呼び方で、Cloudflare Access がホスト名の手前で呼び出し元を確認し、Cloudflare Tunnel などでオリジンに公開の入口を残さない構成です。Access は、利用者の ID でホスト名ごとに許可する機能です。Tunnel は、オリジン側から Cloudflare へ接続し、インターネットにオリジンの待受口を開かない仕組みです。匿名、無権限、失効済みの呼び出しは、アプリのログイン処理に届く前に止まります。

第 2 層は、IP ではなく認証の単位で数えるレート制限です。ブログの例は、`Authorization` ヘッダを特性にし、短い窓と長い窓を組み合わせ、同じトークンでルールが繰り返したら Workers などへ通知して失効させる、という流れです。Workers は、Cloudflare 上でその通知を受けて処理を書く実行環境の一例です。特性にはデータセンター ID（`cf.colo.id`）が並びます。

第 3 層は、Managed Ruleset を記録のみから推奨既定の遮断へ切り替えること、API の入力検証、セッションとトークンの検証、エラー文からデバッグ情報を除くことです。記録のみのルールは、進行中の悪用を止めません。

第 4 層が Autonomous WAF です。解析は 3 段で、統計的な候補抽出、軽量な機械学習による足切り、スコアの高い候補に対する大規模言語モデルの確認と説明です。推論は Cloudflare のインフラ上で、リクエスト本文ではなく要約とメタデータを見ます。通知は Suspected Attack としてメール、PagerDuty、Webhook へ出せます。提案ルールは、攻撃者が一度に替えにくい属性（TLS の指紋、ネットワーク、User-Agent、メソッド、パス）から作り、過去 7 日のトラフィックへ当ててから人が配備します。IP そのものはルールの対象にしません。

## 注意点

3,000% は、被害顧客の数でも、インターネット全体の攻撃件数でもありません。ブログが示している単位は、REACT へのインシデント対応の呼び出し件数です。2026年12月1日より前のどの長さと比べたのか、何件から何件になったのか、同一顧客の再呼び出しや相談が含まれるのかは、公開記事には出ていません。件数が小さいところからの相対増は、数千パーセントに届きます。攻撃そのものの増加と、検知や報道を受けた問い合わせの増加も、この数字だけでは分かれません。倍率を、人員や製品採用の規模の根拠にはしないでください。見るべきは、呼び出しが増えたという同社の現場感と、後述の個別事例です。

主記事と Autonomous WAF の発表は、どちらも 2026年12月22日です。主記事の更新日時は 2026年12月23日です。二次情報の KBY Technologies は、ベースラインのない相対増を、脅威の透明な計測値というより製品のポジショニングとしても機能する、と指摘しています。同日発表であること自体は、2 本のブログから確認できます。

報告が挙げた「非本番と忘れられた API」と「読み取り専用トークンによる長時間の大量取得」は、AI が無くても成立する不備です。[OWASP API Security Top 10:2023](https://owasp.org/API-Security/) の API9:2023（資産の棚卸し漏れ）と API4:2023（リソース消費の無制限）にそのまま重なります。OpenAI の [悪用対策の公開報告](https://openai.com/global-affairs/disrupting-malicious-uses-of-ai/)、Google Threat Intelligence Group の [生成 AI の敵対的悪用](https://cloud.google.com/blog/topics/threat-intelligence/adversarial-misuse-generative-ai)、英国 NCSC の [AI がサイバー脅威に与える短期影響](https://www.ncsc.gov.uk/report/impact-of-ai-on-cyber-threat) も、現時点の AI 悪用を、新しい攻撃能力の出現ではなく、既存の手順を速く多くする増幅として扱っています。AOF は探査と抜取りの速度を上げます。塞ぐ対象は、非本番の放置と、トークンごとの取得量です。

Autonomous WAF の内部ベンチマークでは、高重大度と重大のアラートのうち約 96% が実際の攻撃で、ラベル付き攻撃のうち捉えたのは約半分です。誤報を先に避ける調整の結果です。静かな平常トラフィックでは、約 10 分の解析を 1 窓として 180 窓以上で誤報がありませんでした。見逃す半分が残る前提で使います。加えて、2026年12月時点の提供形態は次のとおりです。

| 条件 | 公開されている内容 |
|---|---|
| 契約 | Enterprise の closed beta。ゾーンは個別に登録する |
| 周期 | 約 10 分ごと。短縮して約 2 分にする計画はある |
| 動作 | 通知とルール提案のみ。beta 中は遮断もチャレンジもしない |
| 初期実績 | 最初の 65 時間、17 ゾーン。30 件の通知が 15 件の検知にまとまり、検知のあったゾーンは 4。精度の本番値を出すには早い、と Cloudflare 自身が書いている |

28 GB を 10 時間で割ると、10 分あたり 0.5 GB 弱です。約 10 分周期で、しかも自動遮断のない監視は、この速度のトークン悪用をその場で止める層ではありません。自動で一時ルールを入れる閉ループは、beta で検知品質を確認したあとの計画です。

エッジだけを経路にすると、Cloudflare 側の障害のあいだに迂回する入口がありません。Cloudflare は過去に、WAF のボディバッファ変更とプロキシの killswitch による 2025年12月5日の障害（約 25 分、HTTP トラフィックの約 28% が HTTP 500）、2025年11月18日の Bot Management の設定ファイル上限、2019年7月2日の log-only ルールにおける正規表現のバックトラック、を公開しています。オリジンの IP が DNS やメールの経路から既に知られている場合、エッジを迂回する余地も残ります。

次の点は、2026年12月24日時点で公開情報から確定できません。3,000% のベースライン期間、絶対件数、顧客の重複、攻撃の増加と問い合わせの増加の内訳です。他社の SOC や CERT が同じ 2026年12月の急増を独立に集計した公開テレメトリも、発表直後のため見当たりません。Autonomous WAF が自動遮断へ移ったあとの誤遮断率も未公開です。トークン自動失効の誤停止率を示す公開のポストモーテムも、見つかっていません。これらは倍率の解釈と、Autonomous WAF を主防御に置く判断を保留する理由です。非本番の棚卸し、トークンの有効期限、取得量の上限、停止してよい人の事前決定は、OWASP の API4 と API9 と重なるため、この未知待ちにはしません。

## トークン盗用と非本番を受け持つ層

4 層は、同じ脅威に同じ強さでは効きません。盗難トークン、非本番の露出、連続した探査で分けると、先に手を付ける層が決まります。

| 層 | 盗難トークン | 非本番の露出 | 連続した探査 | 誤って掛けると壊れる条件 |
|---|---|---|---|---|
| トークン単位の回数制限と失効 | 同じトークンを途中で切れる | 未認証の探査は対象外 | 認証後の列挙を遅くする | ヘッダをキーにできるのは Advanced Rate Limiting。データセンター ID が違うと別カウンタ |
| 棚卸しと Identity-gated edge | 正当なトークンの API 取得は、この層だけでは止まらない | 無防備な非本番とオリジン直叩きを塞ぐ | 未認証の探査を入口で止める | 正当な Webhook が届かなくなる |
| Managed Rules の遮断、入力検証、エラー抑制 | 形式の正しい読み取り専用トークンの通常取得は残りやすい | 既知の悪用パターンを弱める | エラー文を次の手に使うループを細くする | 記録のみからの一括遮断は、正規の JSON やログインを巻き込む |
| Autonomous WAF | 約 10 分周期の事後通知 | 登録ゾーンに非本番が含まれていれば探査を通知できる | 単発署名に掛からない列を候補にできる | 約半分は見逃す。beta は通知のみ |

トークン盗用の 28 GB / 10 時間型を止めるのは、トークン単位の短いバーストと長い累計、その失効、そしてアプリ側の取得量上限です。署名の追加や Autonomous WAF だけでは、形式の正しい読み取り専用トークンが、出口 IP を替えながら取得する動きは残り続けます。ブログも、既存のレート制限は速度を落としたが、キーはトークン、API キー、セッション Cookie に置く、と書いています。

現行の [レート制限ルール](https://developers.cloudflare.com/waf/rate-limiting-rules/) では、カウントの特性がプランで分かれます。

| プラン | カウントのキー | 期間 |
|---|---|---|
| Free | IP | 10 秒 |
| Pro | IP | 1 分まで |
| Business | IP、NAT 対応の IP（`cf.unique_visitor_id`。IP とは同時に選べない） | 10 分まで |
| Enterprise（アプリセキュリティ） | IP、NAT 対応の IP（同上） | 65,535 秒まで |
| Enterprise（Advanced Rate Limiting） | 上記に加えヘッダ、Cookie、パス、国、TLS 指紋（JA3/JA4）など | プラン別の表は 65,535 秒まで。選択肢一覧には 1 日（86,400 秒）もある |

ヘッダや Cookie をキーにできるのは、Enterprise のうち Advanced Rate Limiting がある契約です。表のアプリセキュリティは、アプリケーションセキュリティを含む Enterprise 契約の区分です。その区分でも、カウントのキーは IP 系のままです。条件式にヘッダを書けることと、カウンタの単位にヘッダを使えることは別です。NAT 対応の IP は、ドキュメントの特性名 IP with NAT support で、API では `cf.unique_visitor_id` です。IP 特性とは同時に選べません。何を 1 件と数えるかは、この記事の判断には使いません。トークンを数えるキーはヘッダです。

[リクエストレートの計算](https://developers.cloudflare.com/waf/rate-limiting-rules/request-rate/) は、カウンタはデータセンター間で共有されず、同じ geographical location に属するデータセンターだけが例外、と書いています。その範囲は、このページでは定義されていません。パラメータ文書では、データセンター ID は特性として暗黙に含まれ、API では必須です。ID が違うデータセンターは別カウンタです。同じ地理の例外があっても、出口を散らした同じトークンを 1 本の WAF カウンタとは数えません。データセンターをまたいだ合計は、期間を長くしてもこのカウンタには乗りません。Workers、Durable Objects、またはアプリの API ゲートウェイ側で持ちます。Durable Objects は、Workers の中でリクエストをまたいで数を保持する仕組みです。自前のゲートウェイで累計するなら使いません。JA3/JA4 は、TLS のハンドシェイクから作るクライアントの指紋です。

プラン別の表は、Enterprise のカウント期間を 65,535 秒までとしています。同じページの選択肢一覧には 1 日（86,400 秒）も含まれますが、すべての値がすべてのプランで使えるとは書かれていません。その契約の画面で期間にできる長さだけを、WAF のルールで測ります。1 本のルールの期間にできるか確認できない累計は、アクセスログかアプリ側で測ります。ブログのルール例を、しきい値ごとコピーして遮断モードから始めると、正規のバッチまで止まります。しきい値は自社の分布から取ります。

非本番を塞ぐ本命は、棚卸し、Identity-gated edge、オリジンに公開入口を残さないことです。人がブラウザで見る経路は Access の SSO に載せ、GitHub や Stripe のような Webhook は署名検証と専用のホスト名かパスに分けます。Webhook をブラウザ向けのログインと同じホストに置くと、ログインへの転送や拒否で届かなくなります。エッジの手前を固めても、既に知られているオリジン IP へ直接届く経路が残っていれば迂回されます。

Managed Rules の遮断とエラー文の抑制は、エージェントが応答を読んで次のリクエストを直すループを細くします。形式まで正しい盗難トークンの GET は、この層の主対象ではありません。記録のみから推奨既定の遮断へ一度に切り替えると、正規のリクエストを巻き込みます。ゾーンごとに、正規トラフィックで見てから切り替えます。

## 非本番と API トークンを誰が止めるか

検知の通知が来たときに止まるのは、所有者と停止手順が先に決まっている資産だけです。エッジ製品の一括適用より先に、次の 4 点を固定します。

非本番は、作った人の一時的な所有物にします。staging、development、QA、PR プレビューには、チームまたはリポジトリの所有者と、廃棄予定日を、IaC、DNS、エッジ設定のメタデータとして付けます。所有者の無い公開サブドメインと API は、定期的な棚卸しで遮断対象に回します。PR をマージまたはクローズしたとき、プレビュー環境と、そこで発行したトークンを CI が消します。人手の閲覧と、Webhook や CI の呼び出しは、ホスト名かパスで分け、公開パスの例外を場当たりで増やしません。

API トークンは、本番と非本番で同じ台帳、失効、監査に載せます。非本番から本番のデータベースや本番の API キーを参照しないでください。複製データを使うときも、マスキングと別の鍵にします。読み取り専用は低リスクではありません。28 GB の事例は読み取り専用トークンです。ページングの上限が無く、有効期限が長いと、漏えいの経路になります。読み取り専用にも、短い有効期限、対象リソースを絞ったスコープ、トークン単位の累計取得量を付けます。

停止してよい人も先に決めます。異常な累計を検知したトークンを、セキュリティ運用がアプリ担当のその場の承認なしで一時停止できる、という境界をランブックに書きます。検知製品を足しても、停止権限が無いと 10 分後の通知で終わります。

トークン単位の制限は 3 段で入れ、正規のバッチを巻き込む停止を避けます。

| 段 | すること | まだしないこと |
|---|---|---|
| 1. 観測 | `Authorization` や API キーごとに、バッチ、ETL、監視、一般利用者の短いバーストを測る。ルールで測るのは、その契約の画面で期間にできる長さだけにする。1 本のルールにできない累計は、アクセスログかアプリ側で測る | 遮断、自動失効 |
| 2. ソフト制限 | 超過時は `429` と `Retry-After`、即時アラートにする。正規クライアントが減速できるかを見る | 長時間の累計だけでトークンを消す |
| 3. 隔離 | 長時間の累計超過、または 429 の反復と異常な列挙が重なったときに失効するか、権限を落とす。重要バッチには専用の通り道と人手の確認を残す | 短いバースト 1 回での失効 |

インシデントの件数も、1 本の合計で評価しないでください。外部からの試行（遮断数、異常パターン数）、棚卸しや新しいルールで新たに見えた数、実際にデータ抽出へ至った数、の 3 系列に分けます。3,000% のような相対増を、この 3 系列なしで自社の悪化とは読みません。

すでに本番と同じ API ゲートウェイと、数分から数十分で切れるトークンが、非本番を含む全資産に乗っている組織だけは、残る課題が未知の探査パターンの検知に寄ります。その場合に限り、Autonomous WAF の beta を検知の補助として早く試す理由があります。外部 Webhook や CI が非本番に密結合で、WAF の調整担当がいないチームは、逆です。遮断の一括切り替えと Access の全面適用を先にせず、不要な非本番の削除、有効期限、ページング上限、エラー詳細の削除、トークンの棚卸しから始めます。

直近では、次の順が扱えます。

1. 公開中のドメイン、サブドメイン、PR プレビュー、プラットフォーム既定のホスト名、忘れられた API に、所有者と廃棄予定日を付ける。所有者不明で用途が終わった非本番は止める。
2. 非本番と本番で共有している API キー、トークン、データベース接続を分ける。読み取り専用を含むトークンの有効期限と取得量上限を点検する。
3. 主要 API に、トークン単位のレート制限を観測モードで入れる。非本番を、人のアクセスと Webhook や CI の経路に分けてから、順にゲートを掛ける。

## まとめ

Cloudflare が 2026年12月22日に出した報告は、REACT への対応呼び出しが 2026年12月1日以降に 3,000% 増えたことと、非本番、エラー応答、読み取り専用トークンへ攻撃が寄っていることを述べています。倍率の絶対件数は非公開で、Autonomous WAF は約 10 分周期、通知のみ、内部ベンチマークでは攻撃の約半分を捉える closed beta です。先に固定するのは、非本番の所有者と廃棄、トークンの短命化と取得量上限、停止してよい人、観測から始めるトークン単位のレート制限です。エッジの一括遮断と Autonomous WAF は、その後の層です。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- Blake Darché、Grant Bourzikas ほか、Cloudflare、[Lessons from the front lines: Defending against AI-powered cyber attacks](https://blog.cloudflare.com/defending-against-ai-powered-cyber-attacks/)（2026-12-22 公開）
- Cloudflare、[Introducing Autonomous WAF: the attack is in the pattern](https://blog.cloudflare.com/autonomous-waf/)（2026-12-22）
- Cloudflare、[Adapting to AI penetration testing orchestrators](https://blog.cloudflare.com/adapting-to-ai-penetration-testing-orchestrators/)（ARTEX の説明）
- Cloudflare Developers、[Rate limiting rules](https://developers.cloudflare.com/waf/rate-limiting-rules/) と [Rate limiting parameters](https://developers.cloudflare.com/waf/rate-limiting-rules/parameters/) と [Request rate calculation](https://developers.cloudflare.com/waf/rate-limiting-rules/request-rate/)
- Cloudflare Developers、[Identity-gated edge](https://developers.cloudflare.com/reference-architecture/architectures/identity-gated-edge/) と [Protect your origin server](https://developers.cloudflare.com/fundamentals/security/protect-your-origin-server/)
- Cloudflare、[2025年12月5日の障害](https://blog.cloudflare.com/5-december-2025-outage/)、[2025年11月18日の障害](https://blog.cloudflare.com/18-november-2025-outage/)、[2019年7月2日の障害](https://blog.cloudflare.com/details-of-the-cloudflare-outage-on-july-2-2019/)
- OWASP、[OWASP API Security Top 10](https://owasp.org/API-Security/)（API4:2023、API9:2023）
- OpenAI、[Disrupting malicious uses of AI](https://openai.com/global-affairs/disrupting-malicious-uses-of-ai/)
- Google Cloud Blog、[Adversarial Misuse of Generative AI](https://cloud.google.com/blog/topics/threat-intelligence/adversarial-misuse-generative-ai)
- UK NCSC、[The near-term impact of AI on the cyber threat](https://www.ncsc.gov.uk/report/impact-of-ai-on-cyber-threat)
- 二次情報（URL は付けていません）: KBY Technologies（2026年12月、3,000% のベースライン欠落と製品文脈）
