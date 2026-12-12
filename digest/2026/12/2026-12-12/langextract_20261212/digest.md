# LangExtractで抽出語句を原文の位置へ戻す

元記事: [本文を読む](../../../../../articles/langextract_20261212.md)

## ひとことで言うと

LangExtractは、モデルが選んだ語句を原文の文字位置へ対応付けます。

## 核心ポイント

- モデルが選ぶのは語句と、その種類です。文字位置は、Python が原文の語と照合して付けます。
- 原文に置けなかった結果も残ります。抽出した件数と、位置を確認できる件数は別です。
- 長文は、小さなまとまりに分けて処理します。
- 同じ文書を繰り返すときは、先の処理の文字位置を優先します。重ならない候補だけを後から足します。
- 完全一致は、小文字にした語の列が一致した状態です。

## メンタルモデル

![抽出語句を原文の位置へ戻す](images/behavior.png)

図の整列は、原文の語と照合する処理です。図の区間は、付いた文字の範囲です。

## 具体例

「田中さんが大阪に出張した」の「大阪」は、先頭を 0 として 5 から 7 の手前です。切り出すと「大阪」になります。モデルの応答例には、この位置は入りません。

## 適用と判断

向く場面:

- 人名や地名を、原文の位置と一緒に残すときです。
- 短い文書で位置を確かめてから、長文へ広げるときです。

確認項目:

- 見本の語句は、実在の文からそのまま切り出しましたか。
- 日本語は、空白で切らずに照合していますか。
- 文字の大小まで要るとき、区間から切り出した値とモデルの語句を比べましたか。

## 限界・注意点

- 対象は LangExtract 1.7.2 です。
- 文字位置が付かない候補は、重複の判定から外れます。同じ語句が、文書を繰り返すたびに残ることがあります。
- ブラウザの強調表示は、位置の開始と終了がそろった結果だけです。
- 1行1件の JSON のパスを表示に渡すと、出るのは先頭の文書だけです。
- 応答の解析に失敗しても、止める指定が無ければ処理は続きます。

## 参考

- [元記事](../../../../../articles/langextract_20261212.md)
- [langextract README](https://github.com/google/langextract/blob/main/README.md)
- [langextract/extraction.py](https://github.com/google/langextract/blob/main/langextract/extraction.py)
- [langextract/core/data.py](https://github.com/google/langextract/blob/main/langextract/core/data.py)
- [Release v1.7.2](https://github.com/google/langextract/releases/tag/v1.7.2)
