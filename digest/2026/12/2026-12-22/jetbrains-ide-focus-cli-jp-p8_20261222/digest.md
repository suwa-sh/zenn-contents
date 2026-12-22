# JetBrains Focus と IDE CLI の提供範囲を公式から読む

元記事: [JetBrains Focus と IDE CLI の提供範囲を公式から読む](../../../../../articles/jetbrains-ide-focus-cli-jp-p8_20261222.md)

## ひとことで言うと

JetBrainsのFocusとIDE CLIは、一般提供前の製品として分けて読みます。

## 核心ポイント

- Focusの無料部分は、Air（人がエージェントを扱う面）とバージョン管理の入った軽いエディターです。プラグインは、その上に足します。
- IDE CLIは、使用箇所や診断をウィンドウなしで扱う仕組みです。最初に扱う言語はJavaとKotlinです。
- いま一般提供なのは、2026.3のIDEのAirとほかのエディタ拡張です。
- トークンと時間の効率20%から30%は、Netflixの顧客事例です。
- 購入と移行は、早期アクセス案内、コマンド一覧、プラグイン移行ガイドを待ってからにします。

## メンタルモデル

![コード理解の配分と提供状態](images/structure.png)

左はコードの理解、右はAirです。枠は説明の有無で製品を分け、配るは渡すこと、含むはAirを持つことです。

## 具体例

| ほかの記事の読み | 公式の範囲 |
|---|---|
| 基本無料ですべての言語 | 無料はAirとバージョン管理の軽いエディターです。言語理解はプラグインです。対象はJetBrainsがサポートする技術です。 |
| ヘッドレスでIDEを動かす | 使用箇所や診断などの仕組みです。 |
| 効率20%から30% | 顧客事例です。IDE CLIの測定ではありません。 |

## 適用と判断

向く場面:

- JetBrainsの購入や移行を決めるときです。
- エージェント向けのコード理解を確認するときです。
- ほかの記事の見出しを判断に使うときです。

確認項目:

- 無料の軽いエディターだけで、コードの理解までできるか確認しましたか。
- 効率の数字をIDE CLIの製品測定として使っていませんか。
- IDE CLIとAir CLI（認証を足す口）を分けていますか。
- 一般提供日が公式本文にあるか確認しましたか。
- 初期言語を公式本文のJavaとKotlinにしていますか。

## 限界・注意点

- FocusとIDE CLIの一般提供日は、公式本文にありません。
- 人もエージェントも、同じ契約で使います。契約がIDE向けかAI向けかは特定できません。
- C#とC++がFocusの早期アクセスに入るかは、公式本文が決めていません。
- 現行IDEの廃止日は、公式本文にありません。
- IDE CLIの認証、保管地域、SLAは、公式本文にありません。

## 参考

- [元記事: JetBrains Focus と IDE CLI の提供範囲を公式から読む](../../../../../articles/jetbrains-ide-focus-cli-jp-p8_20261222.md)
- [JetBrains, Redefining the IDE](https://blog.jetbrains.com/blog/2026/12/15/redefining-the-ide-intelligence-delivered-everywhere/)
- [JetBrains Focus: plugin developers](https://blog.jetbrains.com/platform/2026/12/jetbrains-focus-what-changes-for-intellij-platform-plugin-developers/)
- [Netflix and JetBrains IDE Intelligence](https://blog.jetbrains.com/ai/2026/10/how-netflix-made-ai-coding-agents-more-efficient/)
- [Publickey（2026年12月22日）](https://www.publickey1.jp/blog/26/jetbrainsidejetbrains_focusai.html)
