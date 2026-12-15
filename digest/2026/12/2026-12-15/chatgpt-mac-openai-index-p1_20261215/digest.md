# ChatGPT MacのSkydiveの仕組みと承認フローの設計ポイント

元記事: [ChatGPT MacのSkydiveの仕組みと承認フローの設計ポイント](../../../../../articles/chatgpt-mac-openai-index-p1_20261215.md)

## ひとことで言うと

OpenAIのMac画面操作機能Skydiveは、在席時の共同操作に限定し、既存承認フローの外に分離して運用します。

## 核心ポイント

- Macの画面収録と操作許可をSkydiveへ渡し、音声や文字の指示で画面操作モデルがライブ映像を見て操作します。
- 従来のツール承認やComputer Use（既存の画面操作機能）と違い、アプリ別許可やロック後継続は未確認です。
- マウス移動は一時介入で、手を止めると再開し得ます。確実な終了はStop、1秒以内のEsc 2回、開始ショートカットです。
- 音声待機中もChatGPTやCodexと共通の利用枠を消費します。最上位プランの高速設定は通常設定の10倍の従量単価です。

## メンタルモデル

![承認フローにおける3つの層とSkydiveの分離](images/structure.png)

左の枠に既存の2層、右の枠にSkydiveの共同操作層を置き、計3層を分離して示しています。図のGPT-6.1 Terraが画面操作モデル、同期セーフガードが操作前の安全検査です。

## 具体例

入力欄に点滅カーソルがある場面でEscを押すと下書きが消え得るため、Stopでタスクを終了します。

## 適用と判断

向く場面:
- 在席中のMac画面操作を補助したい場面です。
- 既存の自動実行と画面操作の権限境界を整理したい場面です。
- 対象の上位プランをMacで契約している場面です。

確認項目:
- 許可を渡すMacアカウントを決めましたか。
- 送信や削除の前は必ず目視する運用にしましたか。
- 確実な終了操作3つを利用者に徹底しましたか。
- 離席前に必ずタスクを止める運用にしましたか。
- Usage画面で共通利用枠の消費量を実測しましたか。

## 限界・注意点

- 公表された処理速度の倍率は比較条件が揃わず、成功率も非公開です。導入の性能根拠には使えません。
- 安全検査で懸念が立つと、文字起こし・画面要約・操作記録をOpenAI側が保持し得ます。利用者向けの監査ログは未確認です。
- 送信や完全削除の直前に数秒待つ挙動は例示にとどまり、承認ゲートとして頼れません。
- 操作前の安全検査は実画面データで従来水準を下回る分野があり、本番の模擬評価も未実施です。
- ターミナルやOS許可画面の操作可否、専用API、Enterprise管理の対象かは未確認です。

## 参考

- [元記事: ChatGPT MacのSkydiveの仕組みと承認フローの設計ポイント](../../../../../articles/chatgpt-mac-openai-index-p1_20261215.md)
- [Meet Skydive（OpenAI公式ブログ）](https://openai.com/index/meet-skydive)
- [Using Skydive on your Mac（OpenAI Help）](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac)
- [Skydive（ChatGPT Learn）](https://learn.chatgpt.com/docs/features/skydive.md)
- [GPT-6.1 Terra System Card Appendix A（OpenAI）](https://deploymentsafety.openai.com/gpt-6-1-terra/gpt-6-1-terra.pdf)
