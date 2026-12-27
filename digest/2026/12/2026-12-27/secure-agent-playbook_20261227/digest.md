# OWASP Secure Agent Playbookの使い方を依存関係の監査から読み解く

元記事: [OWASP Secure Agent Playbookの使い方を依存関係の監査から読み解く](../../../../../articles/secure-agent-playbook_20261227.md)

## ひとことで言うと

監査の指摘0件は、対象ファイルと完了状況と報告条件を確かめて読みます。

## 核心ポイント

- このプレイブックは、AIエージェント向けのレビュー手順書集です。Claude Code用としても配られます。
- 依存関係の監査では、スキャナ出力をエージェントが所見と報告書にまとめます。
- 所見の深刻度は影響の大きさ、確信度は裏付けの強さです。HIGHで確信度がLOWなら、指摘が実在するかを先に確認します。
- 報告下限の既定はMEDIUMです。
- 全体を0件とするのは、予定した全ファイルが完了し、報告対象の脆弱性が0件のときです。

## メンタルモデル

![指摘0件の意味は対象範囲と完了と報告条件で決まる](images/structure.png)

左に開発者、中央に担当エージェントとスキャナ、右に依存関係ファイル、下に所見と報告書です。矢印は、範囲と報告条件、照合の依頼、検出結果、まとめた結果の流れです。

## 具体例

注文サービスの監査が完了し、除外する脆弱性なしでMEDIUM以上の報告が0件、と書けば判断の範囲が伝わります。

## 適用と判断

向く場面:

- 依存関係の監査結果を受け取るときです。
- 監査の依頼条件を決めるときです。
- 前回の監査結果と比べるときです。

確認項目:

- 対象の依存関係ファイルを指定していますか。
- 報告する深刻度の下限を記録していますか。
- 除外条件を記録していますか。
- スキャナが対象ファイルごとに完了していますか。
- 依頼したコミットと評価したコミットを照合していますか。

## 限界・注意点

- Claude Code用プラグインの動作は実行未確認です。
- マーケットプレイス名だけでは版を固定できません。導入した版が v0.2.11 か確認します。
- 担当エージェントと手順書で、MEDIUMの出し方が食い違います。実行時の優先は未確認です。
- 監査の集計欄の件数は、下限と除外の適用前か後か、手順書から判別できません。
- 担当エージェントの作業ツリーの起点は、既定ではデフォルトブランチです。未コミットの変更まで含まれるとは限りません。

## 参考

- [元記事: OWASP Secure Agent Playbookの使い方を依存関係の監査から読み解く](../../../../../articles/secure-agent-playbook_20261227.md)
- [OWASP Secure Agent Playbook の配布物と使い方](https://github.com/OWASP/secure-agent-playbook/blob/65d4efd2cd0b081d52101e9708792b944e4ddebb/README.md)
- [依存関係の監査手順](https://github.com/OWASP/secure-agent-playbook/blob/65d4efd2cd0b081d52101e9708792b944e4ddebb/plugins/code-security-skills/plays/sca-audit.md)
- [所見の書式と評価基準](https://github.com/OWASP/secure-agent-playbook/blob/65d4efd2cd0b081d52101e9708792b944e4ddebb/plugins/code-security-skills/templates/finding.md)
- [監査報告書の書式](https://github.com/OWASP/secure-agent-playbook/blob/65d4efd2cd0b081d52101e9708792b944e4ddebb/plugins/code-security-skills/templates/report.md)
