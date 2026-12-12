# Open Factory Spec の担当と承認

元記事: [本文を読む](../../../../../articles/open-factory-spec-warp.md)

## ひとことで言うと

Open Factory Spec は、開発エージェントの担当と人の承認の置き場所を分ける仕様です。

## 核心ポイント

- 仕事の始まり、担当、進む順序、結果の評価は、確認する場所がそれぞれ違います。
- 仕様作成と実装に同じ担当を割り当て、承認は仕様作成だけに置けます。
- 最小構成は、全体の定義と、進める担当の指示の 2 つです。
- 進める担当は、全体で 1 人だけです。
- 個別の担当に秘密情報や接続設定を書くと、その定義は丸ごと置き換わります。書かなければ全体の既定を引き継ぎます。

## メンタルモデル

![承認は工程に残る](images/structure.png)

枠の中は、人の承認と仕様作成です。承認後は実装へ進み、図の担当ワーカーは担当のことです。

## 具体例

| 状況 | 進み方 |
|---|---|
| データベースのスキーマか公開 API の契約を変えるとき | 人の承認を待ってから実装へ進みます。 |
| 修正依頼が返る | 仕様作成に戻ります。 |
| 仕様が要らず、明確な単一サービスの変更 | 実装へ進みます。 |

## 適用と判断

向く場面:
- 担当と承認を別々に見直したいときです。
- 仕事の始まりと結果の評価も、同じ変更で見直したいときです。
- Warp の作例を移す前に照合したいときです。

確認項目:
- 使う側が版 0.1 を読むか確認しましたか。
- 各工程の担当は、定義にある名前ですか。
- 承認条件は工程側に残していますか。
- 秘密情報は置き換えか引き継ぎかを決めましたか。

## 限界・注意点

- 公開仕様の版は 0.1、作例の版は v1alpha1 です。作例の IMPLEMENT に対応する役割名は implement です。
- 条件付きの遷移は、書いた順に評価されます。
- 必須キーはスキーマで検査できます。進める担当が 1 人かは、定義全体を読んで確認します。
- 秘密情報を消すときは空の一覧、接続設定を消すときは空のマップを書きます。

## 参考

- [元記事: Open Factory Specで読み解く開発エージェントの役割分担と承認フロー](../../../../../articles/open-factory-spec-warp.md)
- [SPEC.md v0.1](https://github.com/warpdotdev/open-factory-spec/blob/a2e08ab586c0c962b19a74cec89781c8bd6f88fa/SPEC.md)
- [schemas/factory.schema.json](https://github.com/warpdotdev/open-factory-spec/blob/a2e08ab586c0c962b19a74cec89781c8bd6f88fa/schemas/factory.schema.json)
- [Factory definition as code](https://docs.warp.dev/factories/factory-as-code/)
- [warp-factory-examples](https://github.com/warpdotdev/warp-factory-examples)
