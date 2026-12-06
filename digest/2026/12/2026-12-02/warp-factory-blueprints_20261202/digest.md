# Warp Factory Blueprint の仕組みと判断

元記事: [本文へ](../../../../../articles/warp-factory-blueprints_20261202.md)

## ひとことで言うと

Warp が公開した、AI 開発の手順・遷移・人の確認点を factory.yaml に宣言する仕組みです。

## 核心ポイント

- 段階の手順は Blueprint に書き、モデルや実行基盤（Claude Code 等）はワーカーに分けます。
- 同じワーカー（担当エージェント）の段階は同じ会話で続き、別ワーカーの段階は子実行として委譲されます。
- 次の段階への遷移は散文で書き、進行役ワーカーが上から最初に一致した条件を選びます。一致が無ければ人に尋ねます。
- ゲート（人の確認点）は所定の回答が返るまで段階を止めます。承認は手順上の決定で、マージ権限にはなりません。
- 定義の変更は適用後の新しい実行から効きます。進行中の実行は開始時の定義を保ちます。

## メンタルモデル

![Warp Factory Blueprint の実行フロー](images/behavior.png)

入口条件で選んだ段階から、計画承認とレビュー差し戻しを経て引き渡します。枠内の各段階と承認ゲートを factory.yaml に宣言し、進行役ワーカーが流れを進めます。

## 具体例

| 段階 | 課題から PR までの公式例 |
|---|---|
| 仕様と承認 | 仕様をコミットし、承認ゲートで人の回答を待ちます。 |
| 実装と検証 | 実装ワーカーが同じ下書き PR を更新し、独立レビューへ渡します。 |
| 引き渡し | 証拠を人へ提示し、改訂・マージ等の報告・キャンセルを人が選びます。 |

## 適用と判断

向く場面:
- 課題から PR までの定常手順をコード管理したいときです。
- DB 変更など条件付きで人の確認を挟みたいときです。
- 1 段階だけを対象にモデルや実行基盤を比べたいときです。

確認項目:
- 対象チームの画面で Blueprint が使えるか確認しましたか。
- マージ権限をブランチ保護で人に残す設定がありますか。
- 実装と独立レビューで別のワーカーを割り当てる設計ですか。

## 限界・注意点

- 全チーム向けには未提供です。定義の事前検証に通っても、導入先で使えるとは限りません。
- 散文条件の網羅性や権限・シークレットの有効性は、定義の事前検証では確認できません。
- 公式資料と例リポジトリの main に食い違いがあります。手順は現行ドキュメントに合わせます。
- 外部基盤は上位プラン向けです。推論費は別請求で、Warp の集計にすべては載りません。
- スキーマにある設定継承（extends）の適用手順と、gemini 基盤の実行条件は未確認です。

## 参考

- [元記事: Warp Factory Blueprintsでエージェントの開発フローをfactory.yamlに宣言する方法](../../../../../articles/warp-factory-blueprints_20261202.md)
- [Factory Blueprints (Warp Docs)](https://docs.warp.dev/factories/blueprints/)
- [Factory Blueprints announcement (Warp Blog)](https://www.warp.dev/blog/factory-blueprints-a-new-format-for-defining-software-factories-as-code)
- [factory.schema.json v1alpha1](https://app.warp.dev/api/v1/factory-files/schemas/v1alpha1/factory.schema.json)
- [warpdotdev/warp-factory-examples](https://github.com/warpdotdev/warp-factory-examples)
