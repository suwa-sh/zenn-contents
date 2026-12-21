# AXAのCEOが語った中国製モデルの利用とデータ保管

元記事: [AXAのCEOが語った中国製モデルの利用とデータ保管](../../../../../articles/axa-ft-content-2427-d882-p7_20261221.md)

## ひとことで言うと

AXAのCEOは、中国製モデルを今は使わず、利用とデータ保管を分けて語りました。

## 核心ポイント

- AXAのCEOは、中国で開発されたモデルを今は使っていないと答えました。
- アルゴリズムと保管を分けられるとき、その道を開くことは避けられなくなる、とも述べました。根拠は、Microsoftの画面にDeepSeekが載ることです。
- 本人は、どのアルゴリズムを使うかと、データをどこに置くかを分けました。
- 同じモデルでも、公式API、Azureが売る一覧、欧州での自己ホストは、許可を別々に書きます。
- 許可の一行には、どの国の法か、どのデータか、何の処理か、誰が動かすか、どこに置くか、学習に使うかを書きます。

## メンタルモデル

![利用と保管を分け、経路ごとに一行にする](images/structure.png)

左上は二つの問い、左下は届く経路、右は許可の一行です。図の右にある「規則の一行」は、許可を書く一行です。

## 具体例

英国の請求では、示談の経路と法的手続の費用を比べる処理を、機械学習70%で行うと述べました。

## 適用と判断

向く場面:

- 保険の顧客データでモデルを選ぶときです。
- Microsoftの画面に載るモデルの許可を決めるときです。
- 届く経路が複数あるモデルを許可するときです。

確認項目:

- アルゴリズムと置き場所を、別の欄に書いていますか。
- 公式APIとAzureと自己ホストを分けていますか。
- 書いていない許可を、未許可にしていますか。
- 置き場所と学習の扱いを、同じ一行に書いていますか。

## 限界・注意点

- Microsoftの画面がFoundryかCopilotかは不明です。
- 英国の70%は口頭の例です。対象はAXAのAI全般で、母数は不明です。
- AI利益の5億から7億ユーロは期待値です。
- 健康データは国の外に出せない、は本人の要約です。条文は条件付きの移転を書いています。

## 参考

- [元記事: AXAのCEOが語った中国製モデルの利用とデータ保管](../../../../../articles/axa-ft-content-2427-d882-p7_20261221.md)
- [Financial Times, Axa chief says using Chinese AI is ‘unavoidable’](https://www.ft.com/content/c95a7bdb-4f0d-4bc4-a3bb-4d0b9cf41b2e)
- [Microsoft Learn, Foundry Models sold by Azure](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/models-sold-directly-by-azure)
- [DeepSeek プライバシーポリシー](https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html)
- [AXA, Being a shareholder](https://www.axa.com/en/investor/being-a-shareholder)
