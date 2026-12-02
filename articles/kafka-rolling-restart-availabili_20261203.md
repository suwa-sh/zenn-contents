---
title: "Kafkaのローリング再起動で書き込みが止まる理由をRedditのDNS調査から読み解く"
emoji: "🔎"
type: "tech"
topics: ["Kafka", "Kubernetes", "DNS", "Strimzi"]
published: false
---

Reddit では、Kafka のサーバーを1台ずつ再起動する間に、接続エラーや読み取りの遅れが報告されていました。複製が3個あっても、なぜ書き込みに必要な同期数を割るのでしょうか。交換前の IP に向かった通信と、同期数が不足した時間を突き合わせた事例をたどります。[Reddit Engineering の事例](https://www.reddit.com/r/RedditEng/comments/1xnu8t4/)

![Kafka の複製に必要な同期数、古い IP に向かう二つの通信経路と観測方法](/images/kafka-rolling-restart-availabili_20261203/overview.png)

## Kafka のローリング再起動中の可用性とは

Kafka は、メッセージの送り先であるトピックを、パーティションという単位に分けます。データを保存するサーバーをブローカーと呼びます。各パーティションには書き込みを受けるリーダーが1台あり、別のブローカーにあるフォロワーがリーダーからデータを取得して複製します。リーダーを含め、同期していると判定された複製の集合が ISR（in-sync replicas）です。

Reddit の代表的な設定では複製は3個です。書き込み側は `acks=all` で ISR 全体の確認を待ち、Kafka 側は `min.insync.replicas=2` で書き込みに必要な同期数を2と定めます。1台を止めても、リーダーが利用できて残る2台が同期していれば書けます。ここでさらに1台が同期から外れると、ISR が必要数を下回る **Under-Min-ISR** になり、そのパーティションへの書き込みが失敗し得ます。[Kafka のプロデューサー設定](https://kafka.apache.org/40/configuration/producer-configs/)

## 障害の特徴は交換するサーバーによって変わる

Reddit は Kubernetes 上で Kafka を運用するためのソフトウェア Strimzi を使っています。交換した Pod（Kubernetes が配置する実行単位）は同じ DNS 名で起動しても IP が変わります。Reddit が通信を観測すると、新しい Pod が立ち上がった後も古い IP への接続が続いていました。

| 交換対象 | 古い IP に向かう通信 | 同期数が減るまで |
| --- | --- | --- |
| ブローカー | 交換後の Pod が再びリーダーを担当した際に、フォロワーが同じ DNS 名の古い IP へ送った複製要求 | リーダーからデータを取得して追いつけず、フォロワーが ISR から外れる |
| コントローラー（クラスタの状態を管理するサーバー） | ブローカーが、生存を知らせるために送るハートビート | 担当コントローラーで生存期限を更新できず、ブローカーが稼働対象から外される。複数パーティションの ISR が一度に縮み得る |

## 再起動と名前解決の構造

### システムコンテキスト図

運用者がPod を動かすマシン（ノード）の週次交換を実施する際、Kafka の利用者は読み書きを続けます。Reddit はネットワーク観測ツール Hubble で、名前解決が返した IP と実際に通信が向かった IP を追いました。

```mermaid
flowchart LR
  P["書き込み側"] --> B["Kafka ブローカー"]
  C["読み取り側"] --> B
  O["運用者"] --> S["Strimzi"]
  S -->|"順に交換"| B
  B -->|"名前解決"| D["ノード上の DNS キャッシュ"]
  O --> H["Hubble で通信先を観測"]
```

### コンテナ図

この構成で使う headless Service は、接続先の Pod の IP を DNS で返します。名前解決の結果は Java の実行環境（JVM）と、ノード上の DNS サービス（NodeLocal DNSCache）の両方に残ります。コントローラーへ届くハートビートとブローカー同士の複製は通信経路が異なるため、それぞれの宛先を確認します。

```mermaid
flowchart LR
  F["フォロワーの JVM"] -->|"名前解決"| N["NodeLocal DNSCache"]
  N --> K["クラスタ DNS"]
  F -->|"複製要求"| L["リーダー Pod"]
  F -->|"ハートビート"| A["担当コントローラー Pod"]
```

### コンポーネント図

古い IP は主因でしたが、別の遅延も見つかりました。ブローカーがログの末尾を切り詰める際、各送信元からどこまで書き込みを受け付けたかをディスク上のログファイルから復元することがあります。Reddit のログには約25秒、長い例では約3分の復旧が記録されました。この復旧が同じパーティションの複製をフォロワーに切り替える処理と重なると、別のパーティションにも影響が及びます。

```mermaid
flowchart TD
  T["ログを切り詰める"] -->|"読み取りロックを保持"| R["送信元ごとの状態を復元"]
  R -->|"ロック解放"| M["待機していた役割変更が進む"]
  M --> B["同じ処理単位の全パーティションで役割変更が完了"]
  B --> F["フォロワーが複製を開始"]
```

切り詰めとフォロワーへの役割変更は同じロックを使い、後者は書き込みロックを必要とします。役割変更をまとめて処理した後で複製を開始するため、1件の待ちが同じ組にいるフォロワーの複製開始も遅らせます。[Kafka の Partition 実装](https://github.com/apache/kafka/blob/f745dfdcee2b9851204ddbbcd423626ab87294bc/core/src/main/scala/kafka/cluster/Partition.scala)

## 可用性を計算するデータ

### 概念モデル

Kafka のクラスタ状態を複製・管理する仕組みを KRaft と呼びます。そのメタデータログにはパーティションごとの ISR の変化が残ります。どの通信が失敗したかはネットワークで、どのパーティションが何秒間同期数を割ったかはこのログで追えます。

```mermaid
flowchart LR
  T["トピック"] --> P["パーティション"]
  P --> R["複製 3 個"]
  R --> I["その時点の ISR"]
  I -->|"要素数が 2 未満"| U["不足区間"]
```

### 情報モデル

観測開始以前のスナップショット（ある時点のクラスタ状態）を読み、その後の変更記録を順に適用して開始時点の ISR を復元します。開始時点ですでに不足していれば開始時刻から数え、終了時点でも回復していなければ終了時刻までを加算します。ISR の更新がない記録では直前の集合を引き継ぎます。台数が2を下回った時刻から2以上に戻るまでを、パーティションごとに足します。

```mermaid
flowchart LR
  E["変更時刻・対象・新しい ISR"] --> S["各パーティションの不足秒数"]
  S --> U["不足秒数の合計"]
  W["パーティション数 × 観測秒数"] --> A["可用性 = 1 − 不足の割合"]
  U --> A
```

例えば48パーティションを60秒間観測し、うち1個だけが5秒間不足した場合、可用性は 1 − 5 ÷ (48 × 60) ≒ 99.826% です。これは同期数を満たした時間の割合です。送信要求の成功率を知るにはクライアント側の計測も必要です。

## 検証環境の構築方法

Reddit の試験環境は Kafka 4.0.0、Strimzi 0.49.1、Kubernetes 1.32 とネットワークを担う Cilium で、ブローカー9台とコントローラー3台を使いました。各16パーティションのトピックを3個用意し、複製数3、最小 ISR 2で試験用のトラフィックを流しています。

Reddit が採用した対策は、JVM が成功した名前解決の結果を保持する時間（TTL）を0にすることです。これにより、JVM は次の名前解決時にノードの DNS へ再び問い合わせます。以下はクラスタ全体に設定する例です。対象プールの設定（`KafkaNodePool.spec.jvmOptions`）がある場合はそちらが優先されるため、そのプールの既存の `javaSystemProperties` に追記します。[Strimzi のノードプール設定](https://strimzi.io/docs/operators/0.49.1/deploying)

OpenJDK ではセキュリティプロパティ `networkaddress.cache.ttl` の明示値が優先されるので、稼働環境の設定も確認します。[Strimzi の設定](https://strimzi.io/docs/operators/0.49.1/configuring)・[OpenJDK 21 の実装](https://raw.githubusercontent.com/openjdk/jdk21u/master/src/java.base/share/classes/sun/net/InetAddressCachePolicy.java)

```yaml
spec:
  kafka:
    jvmOptions:
      javaSystemProperties:
        - name: sun.net.inetaddr.ttl
          value: "0"
```

## メタデータログの利用方法と試験結果

Reddit はブローカーだけを順に交換する試験と、コントローラーだけを順に交換する試験を分け、それぞれ20回繰り返しました。試験トピックごとに `min.insync.replicas=2` を明示し、試験環境で `kubectl get strimzipodset` から対象プールの実名を確認します。手動ロールは `kubectl annotate strimzipodset "$pool" strimzi.io/manual-rolling-update=true` で開始できます（`pool` は対象名）。自環境で繰り返す際は、各ロールの完了と同期の回復を確認してから次の回に進みます。

KRaft のメタデータログを読むには、観測期間を含むファイルを Kafka のツールに渡します。[Kafka の KRaft 運用ガイド](https://kafka.apache.org/40/operations/kraft/)

```bash
bin/kafka-dump-log.sh --cluster-metadata-decoder --files "$metadata_log_segment"
```

`metadata_log_segment` には対象のログセグメントのパスを設定します。期間が複数ファイルにまたがる場合は、期間全体をログの順に追います。スナップショットかトピックの作成記録（TopicRecord）で試験用3トピックの ID を特定し、その48パーティションだけを分子と分母に含めます。

| 交換対象 | 条件 | 同期数を満たした時間の割合 | パーティション別の不足区間数（延べ） | 平均 / 最長 |
| --- | --- | ---: | ---: | --- |
| ブローカー | 変更前 | 99.992% | 28 | 5秒 / 15秒 |
| ブローカー | JVM の成功応答の TTL を0に変更 | 100% | 0 | 該当なし |
| コントローラー | 変更前 | 99.2% | 21 | 40秒 / 75秒 |
| コントローラー | JVM の成功応答の TTL を0に変更 | 99.996% | 7 | 14秒 / 19秒 |
| コントローラー | 接続先ごとに固定の仮想 IP を持たせた試作 | 100% | 0 | 該当なし |

表は Reddit の公表値です。[JVM 設定変更の実測表](https://i.redd.it/455e6e11wmzh1.png)・[ClusterIP 試作の実測表](https://i.redd.it/tkh8uzo4wmzh1.png)

コントローラー交換では同期不足が延べ21件から7件に、1件あたり平均40秒から14秒に減りました。条件ごとの総観測時間は明らかにされていません。自環境で比較する場合は、ロール回数とともに、観測した総パーティション秒、不足区間の延べ件数、各区間の長さを残すと比較できます。表の専用 ClusterIP は各 Pod の前段に専用の Kubernetes Service を置き、その仮想 IP（ClusterIP）経由で接続する Strimzi 改変版の結果です。[Reddit の試験結果](https://www.reddit.com/r/RedditEng/comments/1xnu8t4/)

## 運用で見る三つの記録

| 記録 | 確認すること |
| --- | --- |
| Kafka の監視指標 | `UnderMinIsrPartitionCount` は最小 ISR を割ったパーティション数。複製が3個から2個に減った段階は `UnderReplicatedPartitions` で捉える |
| KRaft メタデータログ | 指標を定期取得する合間に始まり、終わった不足区間も数える |
| Hubble の通信記録 | 交換前後の Pod IP を控え、複製要求とハートビートが向かった実際の宛先と突き合わせる |

Reddit は監視対象を Service 経由で見つける ServiceMonitor から、Pod を直接選ぶ PodMonitor に変更しました。メトリクスを返すエンドポイントが応答すれば、Pod が通信受付可能（Ready）になる前でも指標を取得できます。[Reddit の監視構成](https://www.reddit.com/r/RedditEng/comments/1xnu8t4/)・[Kafka の監視指標](https://kafka.apache.org/40/operations/monitoring/)

## 同じ症状を調べるときの実践指針

最初にトピックの複製数と最小 ISR を対にして確認します。複製が3個あっても最小 ISR が3なら、計画どおりに1台を止めただけで必要数を割ります。設定上は1台の停止に耐えられる場合、次に交換対象と不足区間を時刻で結びます。

古い IP への通信が残っていれば、JVM とノードのキャッシュを順に確認できます。古い IP 宛ての通信時間を、複製の遅れを許容する時間（`replica.lag.time.max.ms`）や、生存通知が途絶えてから期限切れとする時間（`broker.session.timeout.ms`）の実効値と照合します。これらを延ばすと、同期遅れや生存期限切れを認定する時刻も後ろへずれます。その間も古い IP への通信は続き得ます。ブローカーの生存期限を延ばせば、本当の停止を検知する時刻も遅れます。Reddit はまず名前解決の保持時間を見直しました。

## 注意点

Reddit の NodeLocal DNSCache には、期限切れの DNS 応答を最長3分返せる `serve_stale 3m` が設定されていました。JVM 側の TTL を0にしてもこの層は残ります。3分は Reddit の設定値であり、毎回の遅延時間を表す値ではありません。[Reddit の DNS 設定](https://www.reddit.com/r/RedditEng/comments/1xnu8t4/)・[Kubernetes の NodeLocal DNSCache 設定例](https://raw.githubusercontent.com/kubernetes/kubernetes/master/cluster/addons/dns/nodelocaldns/nodelocaldns.yaml)

専用 ClusterIP の試験では、Pod IP が変わっても名前解決で得る仮想 IP は維持されます。この方式でも、転送先に新 Pod が反映される時間はクラスタのネットワーク実装に依存します。試験時の Strimzi 0.49.1 ではこの構成に改変を要しました。[Reddit による機能提案](https://github.com/strimzi/strimzi-kafka-operator/issues/13176)・[先行するブローカー向け提案](https://github.com/strimzi/strimzi-kafka-operator/issues/9551)

## トラブルシューティング

| 症状 | 次に突き合わせる記録 |
| --- | --- |
| ロール中に書き込みが失敗するが監視グラフは平常 | 該当トピックの ISR が最小値を割った区間と、クライアントのエラー時刻 |
| コントローラー交換時に多数のパーティションが同時に影響を受ける | ブローカーのハートビートの宛先 IP、コントローラーが生存期限切れを記録した時刻 |
| 宛先は新 IP だが、複数のフォロワーで複製開始が遅れる | ブローカーの状態復旧に要した時間と、同じ処理単位で待たされた役割変更 |

## まとめ

Reddit が原因を絞れたのは、交換前の IP に向かう通信と、パーティションが必要な同期数を割った時間を、それぞれ記録できたためです。自分のクラスタでも、まずどの Pod を交換したときに、どの通信が止まって何秒間同期数を割ったかを集計し、その間の送信成否をクライアントの記録と照合すると、変更前後を同じ基準で比べられます。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [Reddit Engineering によるローリング再起動試験](https://www.reddit.com/r/RedditEng/comments/1xnu8t4/)
- [Apache Kafka 4.0 のブローカー設定](https://kafka.apache.org/40/configuration/broker-configs/)
- [Apache Kafka 4.0 の KRaft メタデータ調査ツール](https://kafka.apache.org/40/operations/kraft/)
- [Strimzi 0.49.1 の設定リファレンス](https://strimzi.io/docs/operators/0.49.1/configuring)
