# ChatGPTの常時稼働エージェントdotsのPlus拡大と権限・操作記録の設計

元記事: [ChatGPTの常時稼働エージェントdotsのPlus拡大と権限・操作記録の設計](../../../../../articles/chatgpt-dots-plus-openai-p6_20261204.md)

## ひとことで言うと

OpenAIのdotsは、人が許可した種類の作業だけを不在中に進めます。

## 核心ポイント

- OpenAIは2026年12月2日、会話の合間も作業を続けるdotsをChatGPT Plusへ広げました。
- 続けるのは、委任した作業、スケジュールした作業、読んで知らせるだけの先回り調査です。
- 送金とパスワード変更は、本人が実行します。購入の毎回承認は、米国の対象Plus・Proがdotの会話で使うときだけです。
- 事後に見える中心は、Activityの進行、完了、実行予定、結果です。
- Plusの1日の上限では、別スレッドの新しい作業は始まりません。進行中の背景調査と監視を止めるには、一時停止が必要です。

## メンタルモデル

![不在時間の作業は操作の種類で分かれる](images/behavior.png)

委任とスケジュールした作業は、操作の種類で実行か人への戻りかに分かれます。人へ返す矢印の購入は毎回の承認、ほかは本人の実行です。

## 具体例

メールは、読めても送れない設定にできます。

## 適用と判断

向く場面:
- 不在中の作業を任せる前です。
- 資格情報を接続する前です。
- 業務記録を更新させる前です。

確認項目:
- 操作の種類ごとの許可を表にしましたか。
- 業務記録の更新を、参照と分けましたか。
- 端末上の作業と、クラウドの作業を分けましたか。

## 限界・注意点

- Activityは作業の見え方です。全操作の台帳ではありません。
- 高い重大度の不適切操作は、敵対的な評価試行の0.41%です。本番の事故率ではありません。
- 時短の引用は自己申告です。金額の引用は、dots利用開始の文とは別の既存パイプラインの可視化で、自己申告です。
- 1Passwordの承認は、クラウドブラウザでの、個人用か非公開の保管庫のログイン自動入力だけで、30日で切れます。
- Plusの展開率と、1日の利用上限の具体値は、一次資料に明示がありません。

## 参考

- [元記事: ChatGPTの常時稼働エージェントdotsのPlus拡大と権限・操作記録の設計](../../../../../articles/chatgpt-dots-plus-openai-p6_20261204.md)
- [OpenAI - Bringing dots to more people in ChatGPT (2026-12-02)](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt)
- [OpenAI Help - Getting started with your dot](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot)
- [OpenAI - System card: Expanding Dots to ChatGPT Plus](https://deploymentsafety.openai.com/expanding-dots-to-chatgpt-plus)
- [OpenAI - Privacy Center: dots](https://openai.com/security-and-privacy/dots-privacy/)
