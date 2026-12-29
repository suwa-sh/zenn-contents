---
title: "GitHubが内部DNSを系統ごとに組み直した構成"
emoji: "🌐"
type: "tech"
topics: ["GitHub", "DNS", "Infrastructure", "PowerDNS"]
published: false
---

2026年12月28日、GitHub は内部の名前解決を組み直した構成を公開しました。ブログの署名は Edge Foundation、執筆は Fabian Aguilar Gomez、公開時刻は 2026-12-28T16:00:00Z です。この文章は公開ブログの構成説明であり、障害件数や復旧時間の報告ではありません。

この記事では、その構成が問い合わせの経路と、状態を届ける経路をどう分けたかを説明します。読み終えると、名前が解決しないときに、そのホストのデータベース、再帰リゾルバの転送先、スナップショットの遅れのどれを先に見るかが決まります。

![記事の全体像](/images/github-dns-github-engineering-p10_20261229/overview.png)
*この記事の全体像。以下、順に解説します。*

## GitHubの内部DNSとは

GitHub が Excelsior と呼ぶ構成は、社内の名前を解決するための DNS です。権威サーバは、その名前の正本に基づいて応答を返すサーバです。再帰リゾルバは、クライアントの問い合わせを受け、設定された権威へ聞きにいきます。

旧構成では、内部名の解決が Unbound と NSD に依存していました。Unbound は再帰リゾルバ、NSD は正本の手前に立つ中間の権威サーバです。PowerDNS は、DNS サーバのソフトウェアです。NSD が持っていた内容は、PowerDNS の hidden primary からのゾーン転送に依存し得ました。公開ブログは、クライアントの各問い合わせがそのたびに hidden primary まで届く、とは述べていません。hidden primary は、クライアントから直接問われない正本です。ゾーンは、ある範囲の名前とレコードのまとまりです。ゾーン転送のうち AXFR は全件、IXFR は差分をコピーします。

新構成では、PowerDNS Recursor が Unbound を置き換えます。PowerDNS Authoritative が、NSD と以前の権威 PowerDNS の両方を置き換えます。以前の権威 PowerDNS は、上の hidden primary です。各ホストが持つのは、同じ権威スタック（権威側のソフトウェア一式）と、複製された状態です。ゾーン転送で hidden primary を探してから答え始める、という手順はやめています。

LMDB は、PowerDNS Authoritative がレコードを置くローカルのデータベースです。Lightning Stream は、その LMDB を共有ストレージ上のスナップショットとして読み書きし、ホスト間で揃えます。Zone Updater は、権威の REST API をポーリングし、ゾーンの増減に合わせて Recursor の設定を書き換えてリロードします。`forward-zones` は、「このゾーンはこの権威へ聞く」という Recursor の設定です。

| 役割 | 旧構成 | 新構成 |
|---|---|---|
| 再帰リゾルバ | Unbound | PowerDNS Recursor |
| 中間の権威 | NSD | 各ホストの PowerDNS Authoritative |
| 正本の置き場 | PowerDNS の hidden primary | 各ホストの LMDB |
| データの届け方 | AXFR / IXFR | Lightning Stream のスナップショット |
| 問い合わせ先の更新 | ゾーン転送が兼ねていた | Zone Updater が `forward-zones` を書く |

Lightning Stream では複数ホストが書けます。収束は eventually consistent で、書いた直後から全ホストが同じとは限らず、時間とともに揃います。

Azure Blob Storage は、このスナップショットの調整点です。名前解決の経路には入りません。ローカルの LMDB があるホストは、ストレージが一時的に止まっても、その LMDB から答え続けられます。

DNSSEC の鍵を含む権威の状態は、データベースの複製に乗せて運ぶ、と公開ブログは書いています。DNSSEC は、応答の署名を検証するための仕組みです。

カットオーバーの前には、実クエリのコピーを新しいスタックへ流し、クライアントへの応答は旧スタックが返す、という検証をした、と公開ブログは書いています。

公開ゾーンの外部権威は、Amazon Route 53 と NS1 のままです。Excelsior の締めくくりが扱うのは、内部スタックです。

問い合わせの経路と、状態を届ける経路は別です。Blob は、問い合わせの矢印の上にはありません。

```mermaid
flowchart TD
  client["クライアント"] --> rec["PowerDNS Recursor"]
  rec -->|"forward-zones"| auth["ローカルの Authoritative"]
  auth --> lmdb["ローカル LMDB"]
  updater["Zone Updater"] -->|"権威 REST をポーリング"| auth
  updater -->|"forward-zones を書き換え"| rec
  stream["Lightning Stream"] -->|"LMDB を読み書き"| lmdb
  stream -.-> blob["Azure Blob Storage"]
```

2017年5月31日の構成は、データセンタ内の Unbound、利用者に近い拠点（PoP）の NSD、リージョンの PowerDNS に分かれていました。リージョンの PowerDNS は、上の hidden primary にあたります。当時のレコードは MySQL にありました。NSD は権威からゾーン転送を受け、ディスクに保持します。2026年の図は、その転送の段を、ホスト内の LMDB と `forward-zones` に置き換えたものです。2017年の記事の著者は Joe Williams で、更新日は 2019年3月8日です。

## 注意点

公開ブログの「より回復しやすい」は、受け渡しが減り、更新経路が分かれ、各ホストがローカルの状態から答えられる、という構成の記述です。本文に平均復旧時間、インシデント件数、失敗率の前後はありません。平均の伝播速度は画像 `propagation-speed.png` だけで、秒数は本文から読めません。

届くまでの秒数は、公開資料からは決まりません。測れるのは、届いたかと、経路が向いているかです。伝播図の目盛りを、公開されている Lightning Stream の Generation ID で再現することはできません。Generation ID は世代を表す識別子です。公開コードの `generationID()` は定数 `"GX"` を返します。commit `55587d1`（2025年4月24日）の説明は、このフィールドを実際には使っていない、と書いています。2026年12月29日の `main` も同じ実装です。一方、GitHub の Peter Tasker は、lightningstream の pull request 96（2026年3月16日のコメント）で、Generation ID をフリート（サーバ群）の伝播時間に使っていると書いています。その pull request は未マージのまま閉じられ、マージされた pull request 121（2026年6月4日）は GenerationID とメトリクスの変更を意図的に外しています。本番がどちらの記述なのかは、これらの公開資料からは決まりません。

前に書いた、実クエリのコピーを新しいスタックへ流し、クライアントへの応答は旧スタックが返す、という検証を、公開ブログは “dnstap の shadowing capability” と呼びます。この名前だけでは、クエリの複製なのか、ログ形式なのかは決まりません。dnstap は、DNS ソフトの内部イベントを Protocol Buffers（構造化データの形式）で書くログ形式です。クエリを別サーバへ複製して応答統計を残す公式機能は、dnsdist の TeeAction です。dnsdist は、同じ PowerDNS ファミリーのトラフィック制御です。公開ブログは、この検証が TeeAction だとは書いていません。この検証は移行前の比較であり、運用中に最初に開く画面としては置かれていません。応答差、遅延、リソースの比較も、後述する運用時の信号とは別です。

dnsdist は、Unbound、NSD、hidden primary の置換先としては書かれていません。全クエリが dnsdist を経由する、という経路図にもなっていません。公開ブログが「単一のプラットフォーム」と呼ぶ範囲は、製品ファミリーです。上の図に dnsdist を足すと、公開ブログが描いていない経由点を作ることになります。

公開ブログの “one machine per deployment” は、デプロイあたりの必須台数を 1 にした、という記述です。deployment がサイトなのかクラスタなのかは、公開ブログでは特定されていません。本番の台数は、この記述だけでは決まりません。再帰、権威、同期を 1 台に同居させた場合に限って、その台の停止は 3 つを同時に巻き込みます。2017年の記事は、キャッシュ障害のときに anycast で次のキャッシュへ寄る、と書いています。anycast は、同じ宛先を複数拠点で受け、近い拠点へ寄せる方式です。2026年の記事は、このフェイルオーバーを再掲していません。現行の拠点冗長は、2026年の記事からは決まりません。

Lightning Stream の README は、収束するまでホスト間でデータが違い得ること、マージはレコード単位の last-modified で新しい方が勝つこと、削除は削除印として残ることを書いています。削除印は、行を消さずに「消した」という印を残す記録です。README の “in seconds” は製品の説明であり、GitHub の計測値ではありません。

次の秒数は、PowerDNS Authoritative の既定です。`lmdb-lightning-stream` は、LMDB を Lightning Stream と一緒に使う設定で、既定は no です。有効にすると、2 ノードが同時にドメインを追加したときの重複を扱います。shards（LMDB へ保存するこの方式が、データベースを分割する数）が 1 でなければ起動を止めます。公開ブログは、本番がキャッシュの既定やこの設定を変えているかどうかを書いていません。変えていない場合に限り、古い応答を返しうる窓は次のとおりです。変えている場合は、本番の設定がこの窓を上書きします。

パケットキャッシュは、古い応答パケットを返しうる窓です。Query Cache は、回答があったときと無かったときで秒数が分かれる別の既定で、公開ブログには出てきません。DNSSEC 鍵、ゾーンメタデータ（ゾーンに付く付帯情報）、既知ゾーン一覧は、レコードそのものの古さとは別の窓です。

| 既定のキャッシュ | 秒数 | 古くなりうるもの |
|---|---|---|
| パケットキャッシュ | 20 | 古い応答パケット |
| DNSSEC 鍵キャッシュ | 30 | 鍵の見え方 |
| ゾーンメタデータ | 60 | ゾーンに付く付帯情報 |
| 既知ゾーン一覧 | 300 | ゾーン一覧 |
| Query Cache（回答あり） | 20 | 回答があった結果 |
| Query Cache（回答なし） | 60 | 回答が無かった結果 |

削除印を掃く sweeper は、既定で無効です。有効にした場合、保持期間より長く落ちていたインスタンスが戻ると、削除済みレコードが復活しうる、と PowerDNS/lightningstream の issue 90（2025年5月20日起票、オープン）が警告しています。再接続を拒む防御は、この issue の時点では未実装です。

Azure Blob を調整点にすることは、2017年の記事の「外部依存を持たない」とは別の判断です。2026年の記事が外したのは、問い合わせ経路からの依存です。空の LMDB を持つ新しいホストは、スナップショットが無いとゾーンを得られません。

公開ブログの見出しの 3 語は、resolver、authoritative DNS server、record synchronization です。公開ブログ本文が古い構成について挙げる失敗の起点は、cache（Unbound 側のキャッシュ。後の既定キャッシュの表とは別です）、中間権威（NSD）、authoritative source（hidden primary）、synchronization path（ゾーン転送）の 4 つです。中間権威（NSD）と hidden primary を、その見出しは authoritative DNS server にまとめています。新しい構成は、同期をさらに「データが届いたか」と「クエリ経路に載ったか」に割ります。同期を 1 つの値へ戻すと、公開ブログが分けた境界が閉じます。

Zone Updater の実装は、2026年12月29日時点で、GitHub を owner とする公開コード検索とリポジトリ検索では見つかりませんでした。ポーリングの間隔と、失敗したときの挙動は、公開ブログの記述だけでは決まりません。外部から読めるのは、権威のゾーン増減に合わせて `forward-zones` を書き換える、という公開ブログの責務までです。

Route 53 と NS1 の二重管理は、公開ブログが自分で問題に挙げた同期です。締めくくりでは扱っていません。内部の信号は、この外側の二重の正本を分解しません。

## 障害時にどの信号を見るか

公開ブログの冒頭は、リゾルバ、権威、レコード同期のどれが悪くても、クライアントから見える症状が似る、と書いています。同じ記事は、Lightning Stream がデータを配り、Zone Updater がそのデータをクエリ経路に載せる、と責務を分けています。Blob を問い合わせ経路の外に置いたので、ストレージの健康と、名前解決の成否は、別の信号になります。

この構成から読める設計は、名前解決の成否と、同期の成否を、同じ 1 ビットにしないことです。解決が成功し、同期が遅れている状態を、設計は許しています。ストレージが止まってもローカルから答える、が機能要件だからです。3 つを同時に成功させないと呼び出しを成功にしない、という規則は、この要件と逆になります。

2017年の記事は、それ以前の 2 台構成にはメトリクスが無く、tcpdump に頼った、と書いています。3 層（データセンタの Unbound、PoP の NSD、リージョンの PowerDNS）を選んだ理由の一つは、メトリクスの幅です。2026年の記事が「見えなかった」と書く箇所は、3 層以前の話と、ゾーン転送ではどのゾーンが最新か見えなかった話を、分けて読む必要があります。

公開ブログは、「最初にこのメトリクスを見よ」とは書いていません。明示しているのは、冒頭の 3 つと、Lightning Stream と Zone Updater の分離までです。次の 4 行は、その分離から読んだ観測です。ブログが 4 つのメトリクスを定義した、という意味ではありません。公開ブログは、クライアントの DNS 応答を 3 フィールドに分解してもいません。分けたのは、運用者から見た内部経路です。

| 観測 | 旧構成で症状が似る理由 | 新構成で分かれるもの | 失敗時の意味 |
|---|---|---|---|
| 解決 | Unbound の失敗もその先の失敗も、クライアントには解決失敗に見える | 同一ホストの Recursor が、`forward-zones` の先のローカル権威へ問い合わせる | ローカルの正本と経路が揃っているのに応答が失敗するなら、クエリ経路 |
| 正本 | 正本は hidden primary、利用者に近い側は転送コピー。コピーの新旧がクライアント応答から分からない | 各ホストの LMDB。Blob が止まっても、既にある LMDB から答えられる | レコードがこのホストの LMDB にあるか。あるなら、ストレージ断は解決失敗の原因ではない |
| 同期（到着） | AXFR / IXFR。どのゾーンが最新か見えなかった、と公開ブログが書く | Lightning Stream のスナップショット。収束は eventually consistent | レコードが無い、またはホスト間で違うなら、スナップショットの遅れ |
| 同期（経路） | 転送が「データの移動」と「どのサーバがゾーンを持つか」を兼ねていた | Zone Updater が権威 REST と `forward-zones` の差を見る | LMDB にゾーンがあるのに Recursor がそこへ送らないなら、Zone Updater |

どの画面を最初に開くかは、公開ブログからは決まりません。問い合わせ経路から Blob を外した、という文から読むと、見る順は次になります。

1. このホストの LMDB に、ゾーンとレコードがあるか。
2. Recursor の `forward-zones` が、その権威を向いているか。
3. 向いているのに、応答が失敗するか。
4. レコードが無いか、他ホストと違うか。そのときだけ、スナップショットと Blob を見る。

eventually consistent、last-modified（レコードごとに新しい方が勝つ更新時刻）、削除印、権威キャッシュの既定の窓があるので、LMDB に届いたあとも、クライアントが古い応答を見ることがあります。共有ストアの障害は、解決失敗の第一候補にしません。先にローカルの正本と、参照がそこを向いているかを見ます。

1 台への同居は、切り分けの対象を減らす代わりに、その台の停止範囲を広げます。サーバ台数の話を、あとで別の記録へ移すときは、この差を残します。

## ツール呼び出しの記録へ移す4フィールド

次の 4 フィールドは、GitHub の処方ではありません。ここでいうエージェントは、人の代わりに道具を呼び出して作業するソフトウェアです。ツール呼び出しは、その 1 回の実行です。公開ブログが分けた内部経路を、その実行記録へ移したものです。呼び出しの成否は「解決」だけにします。他の 3 つが失敗でも、解決の成功と併記できます。

| フィールド | DNS での対応 | ツール呼び出しでの対応 |
|---|---|---|
| 解決 | Recursor が応答を返したか | その呼び出しが実行され、応答が返ったか |
| 正本 | このホストの LMDB にレコードがあるか | この実行が読むローカル状態に、対象があるか |
| 同期（到着） | スナップショットがこの LMDB にマージされたか | 共有ストアから、この実行の状態へ届いたか |
| 同期（経路） | `forward-zones` がその権威を向くか | 呼び出し元の参照が、その正本を実際に見ているか |

呼び出し元の参照には、子スパン、差し戻し先、設定が含まれます。この 3 つは 4 欄の外ではなく、「同期（経路）」の例です。DNS 側の `forward-zones` に当たるのは、その参照が正本を向いているかどうかです。子スパンは、1 回の処理から呼び出した下位の区間です。差し戻しは、処理を別の担当へ戻すことです。

権威サーバを、認可（権限）とは呼びません。公開ブログが分けたのは、データの置き場です。呼び出しが許可されているかではありません。権限の拒否を残すなら、上の 4 つとは別のフィールドにします。拒否を「実行していない」や「状態が古い」と同じビットに置くと、旧構成と同じく症状が似ます。

子スパンが成功で終わっても、4 フィールドは残します。差し戻しが成功した、という 1 ビットは、どの系統を見ていないかを消します。

公開コードの Generation ID や、伝播図の目盛りは、このフィールドの実装に使いません。届くまでの秒数は、公開資料からは決まりません。

この対応づけを使わない条件は、次の 3 つです。

- 1 台に役割を同居させると切り分けの対象は減り、停止範囲は広がる、という台数の話を、子スパンへそのまま当てるとき。子スパンには「その台が生きている」というまとまりがありません。
- 4 フィールドをすべて成功条件にするとき。同期の遅れと解決の成功が同時に起きる設計を、記録の規則が拒否してしまいます。
- 公開 DNS の二重の正本のように、記録の外側に別の正本が残っているとき。内部の 4 フィールドだけでは、Route 53 と NS1 のような外側のずれは見えません。

## まとめ

GitHub の新しい内部 DNS は、再帰を PowerDNS Recursor、権威を各ホストの PowerDNS Authoritative に置き、ゾーン転送の段をやめました。データは Lightning Stream が LMDB のスナップショットとして配り、問い合わせ先は Zone Updater が `forward-zones` に載せます。Azure Blob は調整点であり、名前解決の矢印の上にはありません。

回復しやすさは、この分離の記述です。障害件数や伝播の秒数は、公開ブログの本文からは読めません。障害時は、そのホストの LMDB、`forward-zones`、応答失敗、スナップショットの遅れの順に見ます。ツール記録へ移すときも、呼び出しの成否は解決だけにし、正本、到着、経路は別フィールドのまま残します。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [Re-architecting GitHub’s DNS: Building a simpler, more resilient stack](https://blog.github.com/engineering/architecture-optimization/re-architecting-githubs-dns-building-a-simpler-more-resilient-stack/)（Fabian Aguilar Gomez, The GitHub Blog, 2026-12-28）
- [DNS Infrastructure at GitHub](https://blog.github.com/engineering/infrastructure/dns-infrastructure-at-github/)（Joe Williams, The GitHub Blog, 2017-05-31、更新 2019-03-08）
- [dnstap](https://dnstap.info/)
- [dnsdist TeeAction](https://dnsdist.org/advanced/teeaction.html)
- [dnsdist Rule Actions](https://www.dnsdist.org/reference/actions.html)
- [PowerDNS Recursor の forward-zones](https://doc.powerdns.com/recursor/settings.html#forward-zones)
- [PowerDNS Authoritative の設定](https://doc.powerdns.com/authoritative/settings.html)
- [PowerDNS Authoritative の LMDB backend](https://doc.powerdns.com/authoritative/backends/lmdb.html)
- [PowerDNS/lightningstream の README](https://github.com/PowerDNS/lightningstream/blob/main/README.md)
- [generationID() の実装](https://github.com/PowerDNS/lightningstream/blob/main/syncer/utils.go)
- [commit 55587d1](https://github.com/PowerDNS/lightningstream/commit/55587d1ba4057f0073ed86d412dea8f119bfb842)（2025-04-24）
- [PowerDNS/lightningstream#96](https://github.com/PowerDNS/lightningstream/pull/96)（未マージのままクローズ、2026-03-24）
- [PowerDNS/lightningstream#121](https://github.com/PowerDNS/lightningstream/pull/121)（マージ 2026-06-04）
- [PowerDNS/lightningstream#90](https://github.com/PowerDNS/lightningstream/issues/90)（オープン、2025-05-20）
