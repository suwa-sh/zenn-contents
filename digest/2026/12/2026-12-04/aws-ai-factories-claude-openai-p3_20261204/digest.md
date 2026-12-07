# AWS AI FactoriesでClaudeとOpenAIを施設内推論する仕組みと発注前の確認事項

元記事: [本文を読む](../../../../../articles/aws-ai-factories-claude-openai-p3_20261204.md)

## ひとことで言うと

AWS AI Factoriesは施設内で推論し、管理の入口は親リージョン（顧客が選ぶリージョン）に残します。

## 核心ポイント

- 顧客が建屋と電力を出し、AWSがその施設の工場を構築して運用します。
- プロンプトと入出力を処理する場所は、顧客の施設内です。
- 工場でも、リージョンのBedrockと同じ形式でモデルを呼び出します。
- ChatGPT Enterpriseは、AWS Marketplaceで購入する別の製品です。
- AWSもモデル提供者も、顧客データを学習には使いません。

## メンタルモデル

![工場で推論し、管理は親リージョン](images/structure.png)

左から顧客、施設、工場の順です。右の2本は、管理の画面と回線です。

## 具体例

リージョンのBedrock、工場、ChatGPT Enterpriseの違いです。

| 基準 | リージョンのBedrock | 工場のBedrock | ChatGPT Enterprise |
|---|---|---|---|
| 推論の場所 | 選んだAWSリージョン | 顧客施設の中 | 工場の文書に記載なし |
| 顧客が出すもの | リージョンのアカウント | 建屋と電力 | 工場の設備は不要 |
| 向く条件 | データをリージョンへ出せる | プロンプト処理が施設内で足りる | チャット製品を購入したい |

## 適用と判断

向く場面:

- 施設の中でClaudeやOpenAIのモデルを推論する場面です。
- プロンプト処理が施設内で足りる場面です。

確認項目:

- モデルを置ける地域は、自社が許す地域と一致しますか。
- 親リージョンと切れたあとの推論継続は要件と一致しますか。
- 終了時の消去主体と証明は契約にありますか。
- モデルの版を上げる主体は工場向け仕様に書かれていますか。

## 限界・注意点

- ログと管理通信の保管場所は、施設の外である可能性を残します。
- 親リージョンと切れたあとの推論は、公開資料の範囲外です。
- 終了時の消去主体と証明は、公開資料にはありません。
- データの保存期間は、工場向け文書だけで判断します。
- モデルを終える規則は、工場向け文書だけで判断します。

## 参考

- [元記事: AWS AI FactoriesでClaudeとOpenAIを施設内推論する仕組みと発注前の確認事項](../../../../../articles/aws-ai-factories-claude-openai-p3_20261204.md)
- [AWS What's New: AI Factories で Claude と OpenAI を施設内提供 (2026-12-02)](https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/)
- [AWS AI Factories FAQ](https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/faqs/)
- [Anthropic: Run Claude on-premises via AWS AI Factories](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories)
- [OpenAI: ChatGPT Enterprise on AWS Marketplace](https://openai.com/index/chatgpt-enterprise-aws-marketplace/)
