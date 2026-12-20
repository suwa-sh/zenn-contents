# 答えたモデル名を評価ログに残す

元記事: [次のOpusではLLM事前学習の研究が別モデルへ落ちる](../../../../../articles/anthropic-opus-llm-anthropic-p1_20261220.md)

## ひとことで言うと

依頼が断られたかだけでなく、頼んだモデルと答えたモデルを残します。

## 核心ポイント

- 次のOpusから、LLMを作る最初の段階の研究依頼は止められます。
- アプリでは、止められたあと以前のClaudeが続けます。
- APIでは、別モデルで続ける選択をしたときだけ、そのモデルが答えます。
- Fable 5.2以降は、断られなくても同じモデルIDで知る内容が制限されます。
- HTTP 200は成功とだけ数えません。

## メンタルモデル

![答えたモデルをログに残す](images/behavior.png)

止められないときは左へ進みます。止められたときは、枠の中の場所ごとに続きが分かれます。

## 具体例

断られた応答では、終わった理由は拒否です。種類は先端のAI開発を速め得る作業のことも、空のこともあります。

## 適用と判断

向く場面:

- 評価のためにClaudeの応答を数えるときです。
- 研究用エージェントのログを残すときです。

確認項目:

- 頼んだモデル名と応答のモデル名を両方残しましたか。
- 終わった理由を残しましたか。
- APIで別モデルの継続を選んだか記録しましたか。
- まとめて送った依頼のうち、断られた応答を分けましたか。
- 発売されたら、代わりに答えるモデル名を確認し直しますか。

## 限界・注意点

- 次のOpusの名称と発売日は、元記事にありません。
- 大部分の強化学習とアクセラレータ向け計算コードは、次のOpusでは止めません。
- 遮断する残りの範囲は列挙されていません。
- 理由の説明文が必ず付くとは限りません。
- 誤って止める割合は、9月時点で低いという自己評価以外がありません。

## 参考

- [元記事: 次のOpusではLLM事前学習の研究が別モデルへ落ちる](../../../../../articles/anthropic-opus-llm-anthropic-p1_20261220.md)
- [Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research)
- [Introducing Claude Fable 5.2 and Claude Mythos 5.2](https://www.anthropic.com/claude-fable-and-mythos-5-2)
- [Why Claude switched models in your conversation with Opus 5 or Opus 5.5](https://support.claude.com/en/articles/16049681-why-claude-switched-models-in-your-conversation-with-opus-5-or-opus-5-5)
- [Refusals and fallback](https://platform.claude.com/docs/en/build-with-claude/refusals-and-fallback)
