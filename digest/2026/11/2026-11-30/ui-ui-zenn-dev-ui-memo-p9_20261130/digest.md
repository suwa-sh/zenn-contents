# AG-UI・A2UI・MCP Appsで整理する生成UIの3層と設計判断

元記事: [AG-UI・A2UI・MCP Appsで整理する生成UIの3層と設計判断](../../../../articles/ui-ui-zenn-dev-ui-memo-p9_20261130.md)

## ひとことで言うと

AG-UI・A2UI・MCP Appsの3仕様を、部品の所有と実行環境の境界で使い分ける設計指針です。

## 核心ポイント

- 3つを一体で規定する共同仕様はありません。
- AG-UIはアプリとエージェントの往復です。A2UIは宣言的JSON、MCP AppsはHTML画面の提供です。
- AG-UIでアプリが実行するのは、アプリ側の処理のときだけです。エージェント側の処理は、エージェントが実行します。
- MCP Appsでは、他社ホストが押下を外部のサーバへ転送します。
- 単体のA2UIで新しい会話になるのは、ボタン押下を会話の開始とする指定だけです。

## メンタルモデル

![生成UI 3仕様の役割と境界](images/structure.png)

上の枠から順に、AG-UI、A2UI、MCP Appsです。AG-UIの矢印は左右の両方で、ほかの矢印は左から右、下の左は表の外部のサーバです。

## 具体例

経費申請のような業務画面では、誰が形と部品を持つかが分かれます。

| 仕様 | 誰が形を決めるか | 誰が部品を持つか |
|---|---|---|
| AG-UI | 自社アプリが事前に決める | 自社アプリが持つ |
| A2UI | エージェントがJSONで提案する | 自社の部品一覧が持つ |
| MCP Apps | 外部のサーバがHTMLで作る | 外部のサーバが持つ |

## 適用と判断

向く場面:

- 形が決まった業務画面を自社アプリに置くときです。
- 構成を動的に変え、見た目は自社部品で揃えるときです。
- 他社のチャット画面の中で専用画面を開くときです。

確認項目:

- アプリ側の処理の実行を、アプリに残しますか。
- ボタンを押しただけでは実行しないようにしましたか。

## 限界・注意点

- A2UIの現行版では、画面作成の指定にテーマを付けると不正です。Webの標準部品では、見た目をCSS変数で渡します。
- 埋め込む公式例は、選んだ操作だけを外部のサーバ呼び出しへ変えます。
- コミュニティのサンプルは、現行仕様より古いです。
- MCP Appsの新しいSDKが最新扱いでない理由は未確認です。A2UIのReactパッケージの更新履歴が、仕様1.0の実装を直接書いているかも未確認です。

## 参考

- [AG-UI・A2UI・MCP Appsで整理する生成UIの3層と設計判断](../../../../articles/ui-ui-zenn-dev-ui-memo-p9_20261130.md)
- [AG-UI Introduction](https://docs.ag-ui.com/introduction)
- [A2UI v1.0 Specification](https://a2ui.org/specification/v1.0-a2ui/)
- [MCP Apps 安定版仕様 (2026-01-26)](https://github.com/modelcontextprotocol/ext-apps/blob/87bcdc8/specification/2026-01-26/apps.mdx)
- [生成UIの3つの型 (Zenn, ui_memo)](https://zenn.dev/ui_memo/articles/5cd27a6d83249f)
