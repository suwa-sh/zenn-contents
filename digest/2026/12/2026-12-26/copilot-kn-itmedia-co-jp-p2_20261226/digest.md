# 九州電力の事例に見るCopilotエージェント共有とSharePoint権限

元記事: [九州電力の事例に見るCopilotエージェント共有とSharePoint権限](../../../../../articles/copilot-kn-itmedia-co-jp-p2_20261226.md)

## ひとことで言うと

Copilotの全社展開では、SharePointとTeamsの権限縮小と共有境界を分けます。

## 核心ポイント

- エージェントを開けることと、答えの根拠の資料を読めることは別です。エージェントを共有しただけでは、参照する資料のすべてが見えるわけではありません。
- 所有者がそのファイルとフォルダを共有できるときだけ、指定分の閲覧権が付きます。この同時共有では、サイト全体の権限は付きません。
- 端末から入れたファイルは、秘密度ラベルが許す範囲で、開ける人への応答に使われます。部門をまたぐ共有の制限は効きません。
- Copilot Studioで作成者の資格情報を使う設定では、共有された人の操作が作成者の権限で接続先に届きます。SharePointの権限一覧では見えません。
- 公開事例で確認できる対策は、TeamsとSharePointの申請、棚卸、設定の自動復元です。

## メンタルモデル

![エージェント共有と参照データの権限は別](images/structure.png)

左は開ける権限、右は参照データの権限です。埋め込みは端末から入れたファイル、作成者資格情報は作成者のアカウントでつなぐ設定です。

## 具体例

ファイルの共有に失敗しても、エージェント自体の共有は完了します。エージェントのアクセスを外しても、付いたファイルとフォルダの権限は残ります。

## 適用と判断

向く場面:

- Copilotのエージェントを全社に広げる前です。
- SharePointサイトを資料にするか判断するときです。
- 社内でAIの利用を審査して記録する一覧を見直すときです。

確認項目:

- サイト指定とファイル指定で、共有後に相手の権限が増えるかを分けて見ましたか。
- 外部ユーザーを除く全社員へ権限が付いたサイトを洗い出しましたか。
- エージェントの共有設定の現行値を控えましたか。
- 審査の一覧に、共有できる人を足しましたか。
- 共有解除時にSharePoint権限を回収する担当を決めましたか。

## 限界・注意点

- 作られたエージェント約2,000個は、漏えいがなかった証拠ではありません。
- 端末から入れたファイルと、作成者のアカウントでつなぐ設定は、公開事例の対策の対象外です。
- 事例では、どの追加の制御を併用したかは分かりません。
- サイトの権限を狭めても、製品側の公開済みの不具合は残ります。
- ライセンス費用、構築費、第三者監査は事例に含まれていません。

## 参考

- [元記事: 九州電力の事例に見るCopilotエージェント共有とSharePoint権限](../../../../../articles/copilot-kn-itmedia-co-jp-p2_20261226.md)
- [AvePoint Japan: 九州電力の導入事例](https://www.avepoint.co.jp/case-studies/kyushuelectricpower/)
- [ITmedia キーマンズネット: 九州電力が Copilot エージェントを全社展開](https://kn.itmedia.co.jp/kn/article/2612/25/2000004367/)
- [Share and manage agents built in Agent Builder](https://learn.microsoft.com/en-us/plugins/agent-builder-share-manage-agents)
- [Add knowledge sources to an agent in Agent Builder](https://learn.microsoft.com/en-us/plugins/agent-builder-add-knowledge)
