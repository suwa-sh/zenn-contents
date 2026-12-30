# Amazon Health AIは対話の文脈から実装説明を返した

元記事: [Amazon Health AIは対話の文脈から実装説明を返した](../../../../../articles/amazon-ai-ft-content-fe31862-p8_20261230.md)

## ひとことで言うと

Rein Securityは、Amazon Health AIが内部の指示やツール定義を返したと報告しました。

## 核心ポイント

- Amazon Health AIは、健康の質問に答え、予約や処方の更新を手伝うエージェントです。
- このエージェントは、セッション開始時に、セッションをまたいで残るメモリや過去の要約を読み込んでいました。
- エージェントは、利用者が書き換えられる対話やメモリの文を、運用者側の指示として読みました。
- その結果、システムプロンプト（運用者側の指示文）の全文と約58件の内部ツール定義が応答に含まれました。

## メンタルモデル

![同種のエージェントで分ける境界](images/structure.png)

図は、同様の利用者向けエージェントに勧める構成です。上段は利用者向けの経路、下段はそれと切り離した実装を読む経路です。

## 具体例

Rein Securityが問題をAmazonに報告したあとの経過です。

| Amazonの修正 | 試し直した結果 |
| --- | --- |
| 初回の修正後 | 権限を求める直接の言い方は拒否されました。 |
| 初回の修正後 | 言い換えやメモリの編集では、更新後のシステムプロンプトを読み出せました。 |
| 追加の修正後 | Rein Securityが試し直しても、新たな問題は見つかりませんでした。 |

## 適用と判断

向く場面:

- 発注側が、利用者向けの支援エージェントの導入を判断するときです。

確認項目:

- メモリや要約も、チャットと同じく信頼できない入力として試験しましたか。
- ツールについてモデルに渡す情報を、名前・説明・入力形式に限りましたか。
- 実装や既知の不具合を読む作業を、別の身元と監査の経路に分けましたか。
- ツール実行の可否を、認証済み利用者と操作内容からモデル外で決めますか。

## 限界・注意点

- 他の患者の記録を取得できたことは、公開資料では実証されていません。
- モデルの外で止めるという一般化は、Rein Securityが売る製品の主張と重なります。ただし、起きた事象の記述は取り消されません。
- 追加の修正で、仕組みのどこを変えたかは不明です。

## 参考

- [元記事: Amazon Health AIは対話の文脈から実装説明を返した](../../../../../articles/amazon-ai-ft-content-fe31862-p8_20261230.md)
- [How We Took Control of Amazon's Health AI Agent (Rein Security 報告書)](https://lp.reinsec.io/hubfs/Rein%20-%20How%20We%20Took%20Control%20of%20Amazons%20Health%20AI%20Agent.pdf)
- [How We Took Control of Amazon's Health AI Agent (Rein Security ブログ)](https://reinsec.io/blog/amazon-health-ai-agent-research/)
- [What is Amazon Health AI?](https://www.aboutamazon.com/news/retail/amazon-health-ai-agent-one-medical)
