# GitHubが内部DNSを系統ごとに組み直した構成

元記事: [GitHubが内部DNSを系統ごとに組み直した構成](../../../../../articles/github-dns-github-engineering-p10_20261229.md)

## ひとことで言うと

GitHubの内部DNSは、問い合わせと名前データの届け方を分けました。

## 核心ポイント

- 各ホストは、権威サーバと、ゾーンとレコードのコピーを持ちます。
- 再帰リゾルバは、転送先の設定に従い、同じホストの権威サーバへ聞きます。
- 同期は、そのコピーのスナップショットを共有ストレージ経由で配ります。
- 共有ストレージは、問い合わせの経路には入りません。
- ゾーンの増減に合わせ、転送先の設定を書き換える処理があります。

## メンタルモデル

![問い合わせと同期の分離](images/structure.png)

上の枠のローカル権威は同じホストの権威サーバ、ローカル正本はそのコピーです。下の枠の更新役は転送先を書き換える処理で、破線は共有ストレージへの接続です。

## 具体例

名前が解決しないときは、そのホストのコピーと転送先の順に見ます。転送先が向いているのに応答が失敗するかを、その次に見ます。レコードが無いか他ホストと違うときだけ、スナップショットを見ます。

## 適用と判断

向く場面:

- 内部の名前が解決しない原因を切り分けるときです。
- 解決できていても、コピーの遅れを失敗にしないときです。

確認項目:

- コピーがあるとき、ストレージ障害を第一候補から外していますか。
- インターネット向けの名前を、この切り分けの外に置いていますか。

## 限界・注意点

- 障害件数や復旧時間は、公開記事の本文にありません。
- 空のコピーの新しいホストは、スナップショットが無いとゾーンを得られません。
- 転送先を書き換える処理の間隔と失敗時の動きは、公開記事からは決まりません。
- インターネット向けの名前は、Route 53 と NS1（公開用のDNS）のままです。
- スナップショットが全ホストへ届くまで、ホスト間でデータが違い得ます。

## 参考

- [元記事: GitHubが内部DNSを系統ごとに組み直した構成](../../../../../articles/github-dns-github-engineering-p10_20261229.md)
- [Re-architecting GitHub’s DNS](https://blog.github.com/engineering/architecture-optimization/re-architecting-githubs-dns-building-a-simpler-more-resilient-stack/)
- [DNS Infrastructure at GitHub](https://blog.github.com/engineering/infrastructure/dns-infrastructure-at-github/)
- [PowerDNS/lightningstream の README](https://github.com/PowerDNS/lightningstream/blob/main/README.md)
