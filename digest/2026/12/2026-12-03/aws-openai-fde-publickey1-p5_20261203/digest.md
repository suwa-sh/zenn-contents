# AWSとOpenAIの共同FDEで発注側が確認すべき4つの契約と境界

元記事: [AWSとOpenAIの共同FDEで発注側が確認すべき4つの契約と境界](../../../../../articles/aws-openai-fde-publickey1-p5_20261203.md)

## ひとことで言うと

AWSとOpenAIの共同FDE（顧客環境に入る導入支援）は4契約に分かれます。署名前に境界確認が必要です。

## 核心ポイント

- 費用・権限・利用停止・成果物帰属は4つの契約文書に分かれます。
- AWSアカウント契約とBedrock（AWSのモデル利用基盤）契約は別です。滞納や規約違反時はOpenAIがAWSへ停止を求められます。
- AWS人員の個別合意書でAWSのFDE公開規約を使う場合、顧客専用成果物は顧客に帰属します。AWS既存ツールの利用は契約期間中だけです。
- AWS人員の個別合意書とOpenAI側人員の契約は発表文に未添付です。OpenAI側の成果物帰属や権限解除は未確定です。
- 発表にあるAWSクレジットはモデル利用の補助であり、4契約や人員費用の代わりにはなりません。

## メンタルモデル

![AWS×OpenAI共同FDEで発注側が確認する4つの契約](images/structure.png)

左の発注側から右の4契約へ伸びる矢印で、確認すべき責任の境界を示します。上の枠は公開規約がある2契約、下の枠は発表文に未添付の2契約です。

## 具体例

単一事業者なら1枚の見積書で閉じる確認が、共同FDEでは文書ごとに分かれます。終了後の運用では、置き場の権限はAWSアカウント契約、出力の帰属はBedrock契約を見ます。モデルの利用もBedrock契約が続く間だけです。

## 適用と判断

向く場面:

- AWSとOpenAIの共同FDEを検討するときに向きます。
- 複数社が入るAI本番導入の契約を整理するときに向きます。
- 見積依頼や法務確認の項目を作るときに向きます。

確認項目:

- 4つの契約文書の有無と適用関係を書面で確認しましたか。
- 発表文の稼働継続とは別に数値の終了基準を決めましたか。
- AWS人員とOpenAI側人員の権限解除手順を分けましたか。
- Bedrock契約で書面承認が要る第三者向け用途か確認しましたか。
- 提示された期間が共同案件か一般のAWS FDEの条件か確認しましたか。

## 限界・注意点

- 2026年12月3日時点の公開資料に基づくため、非公開契約で条件が統合される可能性があります。
- 一般のAWS FDEにある45日定額の条件が共同案件にも付くかは未記載です。
- Bedrock契約は終了後に残る条項の参照番号と本文見出しがずれており、書面確認が必要です。
- 共同案件の期間・人数・料金・常駐日数・SLAは公開資料にありません。

## 参考

- [元記事: AWSとOpenAIの共同FDEで発注側が確認すべき4つの契約と境界](../../../../../articles/aws-openai-fde-publickey1-p5_20261203.md)
- [OpenAI “OpenAI and AWS expand partnership at re:Invent”（2026-12-01）](https://openai.com/index/openai-aws-reinvent-2026)
- [Amazon News “AWS and OpenAI partner to help enterprises secure, build, and scale AI”（2026-12-01）](https://www.aboutamazon.com/news/aws/aws-openai-partnership-enterprise-ai)
- [AWS FDE Preview Terms](https://aws.amazon.com/legal/fde_terms/)
- [OpenAI Services Agreement - Amazon Bedrock（2026年6月版）](https://aws.amazon.com/legal/bedrock/third-party-models/)
