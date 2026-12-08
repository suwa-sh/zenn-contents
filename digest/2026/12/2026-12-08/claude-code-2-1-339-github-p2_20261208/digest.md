# Claude Code 2.1.339で移す実行許可

元記事: [本文を読む](../../../../../articles/claude-code-2-1-339-github-p2_20261208.md)

## ひとことで言うと

Claude Code 2.1.339へ上げる前に、リポジトリを信頼しないときの許可をホストへ移します。

## 核心ポイント

- 承認なしの操作・フルパスのフォルダ・モデルをホスト設定へ置きます。対象は `--trust-workspace false`（リポジトリ許可を捨てる）です。
- `--trust-workspace on` は、リポジトリの許可をそのまま使います。
- Kubernetes の ConfigMap か Secret の読み取り専用マウントは、この版で読み方が変わります。
- ホストの settings.json は、起動時に一度だけ写します。変えたあとは、実行環境を再起動して次のセッションへ届けます。
- ホストへ書いた許可は、そのホストの全セッションへ配られます。

## メンタルモデル

![false の許可の置き場](images/structure.png)

左の「許可」は、承認なしで通す操作です。枠の「更新前」は、版を上げる前です。

## 具体例

| 条件 | リポジトリの許可 |
|---|---|
| プロジェクトスレッド以外、リポジトリ1つ、同時1、組み込みチェックアウト、false | 破棄してホスト側へ書きます |

## 適用と判断

向く場面:
- 自社のホストで動かすセッションを 2.1.339 へ上げるときです。
- ConfigMap か Secret を読み取り専用でマウントするときです。
- 複数リポジトリでホスト設定を共有するときです。

確認項目:
- リポジトリの許可を捨てる指定は付いていますか。
- 起動時に子の環境変数を作り直すなら、全部渡していますか。
- プロキシとBash sandbox併用のHTTP hook先は許可済みですか。
- ホストの許可を全セッションへ配ってよいですか。
- 起動時のスタックサイズは 540 KB 以上ですか。

## 限界・注意点

- 信頼しない設定の sandbox 接続先を移す要否は、まだ揃っていません。
- ホストのモデルが、実行を送る側の指定を上書きするかは、更新前後の実効値で見ます。
- マウントの項目ごとの差分は、実物を見て確認します。
- `allowManagedPermissionRulesOnly` が有効でないときだけ効きます。対象はホストへ書いた許可・確認待ち・拒否です。
- 対象は、自社ホストでクラウドセッションを動かす Linux と macOS です。

## 参考

- [元記事: Claude Code 2.1.339のセルフホストランナー互換性変更と移行手順](../../../../../articles/claude-code-2-1-339-github-p2_20261208.md)
- [Claude Code changelog](https://code.claude.com/docs/en/changelog)
- [Self-hosted environments reference](https://code.claude.com/docs/en/self-hosted-environments-reference)
- [Customize self-hosted environments](https://code.claude.com/docs/en/self-hosted-environments-configuration)
- [Settings reference](https://code.claude.com/docs/en/settings-reference)
