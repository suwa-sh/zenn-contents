# Apache Ossieで注文数を定義し、Pythonと検証器で確かめる

元記事: [本文を読む](../../../../../articles/apache-ossie_20261211.md)

## ひとことで言うと

Apache Ossieは、指標の粒度と式を文書に書き、検証器とPythonで確かめます。

## 核心ポイント

- 表をつなぐ問い合わせも、集計の軸と指標だけの問い合わせも、仕様は確定前です。
- 渡せる定義の範囲は、相手が実装したところまでです。
- 一つの表だけで定義できる注文数は、その表の指標にすると参照範囲が明確です。複数の表を組む指標は、文書の直下に置きます。
- 利用者は結合を書かず、集計の軸と指標を渡します。実行側は、表をつないだときと同じ結果を返せば足ります。
- 時間型の列は、仕様では時間軸になる既定でも、Python は時間軸にしない場合があります。

## メンタルモデル

![注文数を確かめてから問い合わせる](images/structure.png)

左のモデル文書から、検証器と Python へ矢印が出ます。図の切り口は集計の軸、対応エンジンは表を読む実行側です。

## 具体例

軸と指標の問い合わせでは、一つの集計が複数の表の列を使うとエラーになります。注文の金額を顧客の人数で割る式は、表ごとに集計してから割るので書けます。

## 適用と判断

向く場面:

- ダッシュボードと AI の対話で、注文数をそろえるときです。
- 明細と結合しても、注文の粒度で数えるときです。
- 地域別の売上と返品を、一つの問い合わせで出すときです。

確認項目:

- 検証器の終了コードは 0 ですか。
- 時間軸の列に、is_time（時間軸の印）を書きましたか。
- 注文数の式を、Python で読み戻せましたか。
- 期待する列と値を、結果と照合しましたか。

## 限界・注意点

- 対象は 2026年12月11日時点の開発版 0.3.0.dev0 です。
- 絞り込みの列が複数の表にまたがるときは、表をつなぐ問い合わせを使います。
- 同じ対象が複数の地域に現れると、地域別のユニーク件数の合計は全体を上回ります。
- 軸と指標で問い合わせた結果の、行の並びは定義されません。
- 公式の Python パッケージは、PyPI にありません。

## 参考

- [元記事](../../../../../articles/apache-ossie_20261211.md)
- [Apache Ossie](https://ossie.apache.org/)
- [式言語 expression_language.md（commit b8040d4）](https://github.com/apache/ossie/blob/b8040d4b194741254c2f63b0ecdd2f744862acf7/core-spec/expression_language.md)
- [Wide Table Query Interface（commit b8040d4）](https://github.com/apache/ossie/blob/b8040d4b194741254c2f63b0ecdd2f744862acf7/core-spec/wide_table_semantics.md)
- [最小例 examples/minimal.yaml（commit b8040d4）](https://github.com/apache/ossie/blob/b8040d4b194741254c2f63b0ecdd2f744862acf7/examples/minimal.yaml)
