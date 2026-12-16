# GitLabの作業項目HTMLに入る非表示AI指示の仕組みと運用判断

元記事: [GitLabのwork item HTMLに入る非表示のAI contextの仕組みと運用上の判断](../../../../../articles/gitlab-cli-techno-edge-2026-p8_20261216.md)

## ひとことで言うと

GitLabが出力する非表示AI指示の仕組みと、版ごとの無効化条件・運用判断を整理した記事です。

## 核心ポイント

- GitLab v19.2〜v19.6.4の作業項目（課題など）HTMLに画面非表示のAI指示が入ります。一覧はv19.4以降で、通常Issueも転送されます。
- 中身は本体定型文とCLI案内、主要ファイルURL、v19.4以降のグループ設定の追加指示です。CLI案内は公式CLIを必須とし最新READMEを参照します。
- v19.6.4まではヘルパーやグループ設定に止めるフラグがありません。masterと19.7 RCで文言と参照先が改められ、フラグで既定オフです。
- 2026年12月16日時点で19.7安定版は未確認です。19.6系の自前インスタンスには既定オフが届いておらず、旧文言が出ます。

## メンタルモデル

![GitLabの非表示AI指示ブロックの出力経路](images/behavior.png)

左から右へ、版ごとの分岐と3系統の文面合流を追います。

## 具体例

2026年12月16日に取得した `invent.kde.org` の作業項目241には、非表示ブロックが入っていました。中にはREADME URLと、公式CLIを必須とする旧文言がありました。19.6系自前環境に既定オフが未到達な実例です。

## 適用と判断

向く場面:
- AIエージェントにGitLabの課題を読ませている環境です。
- 自前ホストのGitLab 19.2〜19.6系を運用中です。
- 外部HTMLに対するエージェントの権限境界を見直す場面です。

確認項目:
- 外部ページ由来の指示を社内ルールより低い信頼度に置いていますか。
- ページの文面だけでエージェントの許可ツールを増やさない設計ですか。
- 自前GitLabの稼働バージョンが19.2〜19.6系か確認しましたか。
- 19.7安定版の配布確認まで既定オフ扱いにしていませんか。

## 限界・注意点

- マージリクエスト詳細、Wiki、Snippet、リポジトリ一覧は対象外です。
- 機能フラグをオフにしてもDBのグループ追加指示は消えず、再有効化で再び出ます。
- 19.7安定版の公開時期とフラグ既定値は2026年12月16日時点で未確認です。
- 無償版公式パッケージへの同梱有無は未確認です。
- gitlab.comのログイン後や描画後に追加されるかは未確認です。

## 参考

- [元記事: GitLabのwork item HTMLに入る非表示のAI contextの仕組みと運用上の判断](../../../../../articles/gitlab-cli-techno-edge-2026-p8_20261216.md)
- [GitLab MR !240378 (AI context block 導入)](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/240378)
- [GitLab MR !245563 (グループの custom instructions 連結)](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/245563)
- [GitLab MR !280416 (文言の緩和)](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/280416)
- [GitLab MR !280705 (feature flag による既定オフ化)](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/280705)
