# Amazon Ergo-1.0の仕様と注意点、推論先3パターンの選び方

元記事: [Amazon Ergo-1.0の仕様と注意点、推論先3パターンの選び方](../../../../../articles/aws-amazon-ergo-publickey1-p1_20261202.md)

## ひとことで言うと

AWSの開発向けモデルErgo-1.0の仕様と、推論先3経路の選び方を整理します。

## 核心ポイント

- 総1.1T・活性55Bのオープンウェイトモデルです。最小の公開重みも626GBあり、大型GPUが要ります。
- 推論モードをオフにできません。簡単な作業でも出力トークンが増え、総費用を押し上げます。
- Bedrockは単一リージョン固定に非対応です。東京から呼んでも、グローバル経路では国外へ処理が回ります。
- ツール呼び出しの拒否は、規則を作るAWS Greenlightと外部層が担います。推論先とは独立して設計します。

## メンタルモデル

![Amazon Ergo-1.0の推論先3経路と制御層の分離](images/structure.png)

左側が公開重みからの推論先3経路、右側がAWS Greenlightによる独立したツール制御層です。外部の実行制御層はゲートウェイ等を指します。

## 具体例

| 推論先 | 検査と保管 | 処理場所と費用 |
|---|---|---|
| Bedrock API | 公開ファイルのみ検査・AWS側管理 | 国外経由あり・トークン従量 |
| クラウド自前サーブ | 重み実体を検査・顧客管理 | 選択リージョン固定・GPU常駐 |
| 閉域での自前実行 | 重み実体を検査・顧客管理 | 閉域環境・GPUと設備費 |

## 適用と判断

向く場面:
- 開発エージェントにオープンウェイト導入を検討する場面です。
- Bedrock従量課金と自前GPU常駐の採算を比べる場面です。
- 重み検査やデータ保管の要件から配置先を決める場面です。

確認項目:
- 監査要件に合わせて呼び出しログの保存有無を決めましたか。
- 自前実行のGPU常駐費を賄えますか。
- 実環境のルーティング宛先をAPIで確認しましたか。
- 自アカウントのクォータ割り当てを管理画面で確認しましたか。

## 限界・注意点

- テキスト専用のため、画面や図を読み取る用途には単体で使えません。
- 初回正答率は最上位クローズドモデルに及ばず、指標ごとに順位が分かれます。
- 独自ライセンスで、関係会社込みの連続12か月総売上2,000万ドル超の第三者API事業には別契約が要ります。
- Bedrock一般提供のIP補償は告知上対象ですが、AWS規約の補償一覧には未掲載です。
- 固有クォータやSLA、Bedrockと公開重みの一致は未公表です。

## 参考

- [Amazon Ergo-1.0の仕様と注意点、推論先3パターンの選び方](../../../../../articles/aws-amazon-ergo-publickey1-p1_20261202.md)
- [AWS What's New: Amazon Ergo on Amazon Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/)
- [Amazon Bedrock モデルカード: Amazon Ergo 1.0](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html)
- [Hugging Face: Amazon-FMR/Ergo](https://huggingface.co/Amazon-FMR/Ergo)
- [Amazon Ergo Open-Weights License](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html)
