# 文章だけの経営指標をOKFとApache Ossieでモデル化する

元記事: [本文を読む](../../../../../articles/google-cloud-okf-apache-ossie-p5_20261210.md)

## ひとことで言うと

OKF概念は、Ossieのモデルファイルを指します。財務とずれうる指標にだけ、切り口の一覧を足します。

## 核心ポイント

- 計算に渡すのは、式のある指標だけです。
- 文章だけの指標は、Ossieの式へ書いてから渡します。
- 段階1のOKF概念は、モデルファイルのパスとハッシュだけを持ちます。
- 段階2で一覧に無い切り口は、その一覧を読む側では使いません。
- クエリの組み立てと実行は、既存の実行系が行います。

## メンタルモデル

![指標を渡すときの置き場所](images/structure.png)

業務文脈は、数を計算させない文章です。その箱から右へ出る矢印はありません。

## 具体例

同じ時間の軸でも、月末の年間経常収益は月次が意味を持ちます。継続率は四半期か年で、月次の平均はその継続率になりません。

## 適用と判断

向く場面:

- 式の無い指標を、計算の入力にする前です。
- 継続率の切り口から個人名を外すときです。

確認項目:

- レビューしたハッシュを残しましたか。
- 財務とずれうる指標に、切り口の一覧がありますか。
- コピーする定義を、0.1.1 のピンに固定しましたか。
- 複数表の指標を、書いただけでは同じ数になるとは扱わないと決めましたか。

## 限界・注意点

- 大多数の指標は一覧が無く、個人名で切っても受理されます。
- 切り口の一覧は、データ倉庫の権限ではありません。
- ハッシュが違う概念を計算しない扱いは、守らなければならない決まりではありません。
- 例のピンは 0.1.1 の faf581054dcf7964d5fe0ceae7d6f415c8ce32a5 です。未リリースの版とは形が違います。
- どの製品が、SQLで問い合わせる接口の意味を実装するかは、一次資料では未定です。

## 参考

- [元記事](../../../../../articles/google-cloud-okf-apache-ossie-p5_20261210.md)
- [Accurate, trustworthy agents via OKF concepts and Apache Ossie models](https://cloud.google.com/blog/products/data-analytics/using-okf-with-apache-ossie-to-model-business-metrics/)
- [Open Knowledge Format specification, Version 0.3](https://github.com/open-knowledge-format/open-knowledge-format/blob/dfef2d1/SPEC.md)
- [OKF use case usecases/ossie/README.md](https://github.com/open-knowledge-format/open-knowledge-format/blob/dfef2d1/usecases/ossie/README.md)
- [Apache Ossie 0.1.1 pin](https://github.com/apache/ossie/commit/faf581054dcf7964d5fe0ceae7d6f415c8ce32a5)
