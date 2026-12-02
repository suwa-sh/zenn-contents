---
title: "Mastra FactoryでGitHubの課題を取り込み、計画を承認してPRをレビューする"
emoji: "🏭"
type: "tech"
topics: ["Mastra", "GitHub", "TypeScript", "AI"]
published: true
published_at: 2026-12-03
---

GitHub の課題をエージェントに任せるとき、着手してよいという判断と、提案された実装方針で進めてよいという判断は別々に発生します。Mastra Factory は、その二つの判断を共有ボード上の課題カードと、その会話に残せる開発環境です。小さな課題を一つ取り込む例に沿って、人が確認する箇所と、コードや会話が保存される場所を見ていきます。

![課題の受理から計画承認、PRレビューまでの流れと、会話・コードの保存場所](/images/mastra-factory_20261130/overview.png)

## Mastra Factoryとは

Mastra Factory は、既存のリポジトリにコーディングエージェントを接続し、課題の受理からプルリクエスト（PR）のレビューまでをチームで進めるオープンソースの開発環境です。たとえば「README に実行例を一つ追加する」という課題なら、担当者はまず課題を受理します。次にエージェントが示した追加先と実行例を確認し、計画を承認します。実装後、チームは GitHub で差分をレビューしてマージを判断します。[公式ガイド](https://factory.mastra.ai/using/work-and-approvals)

画面の **Work ボード**は、課題をカードとして並べ、現在の工程を示します。カードを開くと、会話、計画、コマンドの結果がまとまった**セッション**を読めます。コードの変更先は、対象リポジトリをチェックアウトしたセッション用の作業環境（サンドボックス）です。[Sessions](https://factory.mastra.ai/using/sessions)

## 特徴

| チームが知りたいこと | Factory で見る場所 |
|---|---|
| この課題に着手してよいか | Work ボードの Intake。担当者が課題の内容を見て受理します |
| 何を変更する予定か | Planning のセッション。担当者は計画を読み、修正を求めるか承認します |
| 実装はどこまで進んだか | Building のセッション。実行中の作業、失敗したチェック、差分を見られます |
| 何をマージするか | 課題に対応する GitHub の PR。課題の受け入れ条件と実際の差分を照合します |

Web で個人が始めるチャットは非公開で始まります。Work カードに結び付いた実行は組織で共有されるので、翌日の担当者も計画を承認した経緯から読み進められます。[Sessions](https://factory.mastra.ai/using/sessions)

## 構造

### システムコンテキスト図

GitHub は課題の入口であり、実装した変更を PR として返す先でもあります。Linear を使うチームなら、課題を受け取るサービスとコードを返すサービスを分けられます。[Mastra Factory](https://mastra.ai/factory)

```mermaid
flowchart LR
  team["担当者"] -->|"受理・計画承認"| factory["Factory"]
  tracker["GitHub Issues・Linear"] -->|"課題"| factory
  repo["対象リポジトリ"] -->|"チェックアウト"| factory
  factory -->|"PR"| repo
  factory -->|"推論の依頼"| llm["モデルプロバイダ"]
```

### コンテナ図

Factory Server はブラウザの画面を配信し、課題の進行を管理する Node.js のサーバです。データベースは会話と工程を保持し、サンドボックスは作業中のファイルを保持します。この区別は、サーバを手元に置く場合にも変わりません。[Deployment](https://factory.mastra.ai/deployment)・[Storage](https://factory.mastra.ai/configure/storage)

```mermaid
flowchart LR
  ui["ブラウザ"] --> server["Factory Server"]
  server --> auth["認証プロバイダ"]
  server --> db["データベース"]
  server --> agent["コーディングエージェント"]
  agent --> box["サンドボックス"]
```

### コンポーネント図

サーバの起動処理を変更する入口は、Factory プロジェクトの `src/mastra/index.ts` です。`Mastra` はエージェントやストレージを束ねるフレームワークの中核で、Factory はそこに課題の進行管理を組み込みます。`prepare()` は API ルートや外部連携のワーカーを含む設定を作り、ホストがその設定で `Mastra` インスタンスを構築します。`finalize()` は構築後のコントローラーを初期化し、バックグラウンド処理を起動します。[0.31.0 の起動処理](https://github.com/mastra-ai/mastra/blob/05cad114ab838c3248e21dd8673203c636611cb1/mastracode/factory/src/factory.ts#L2793-L2829)・[MastraFactory API](https://factory.mastra.ai/reference/mastra-factory-api)・[公式テンプレート](https://github.com/mastra-ai/template-factory)

```mermaid
flowchart LR
  entry["index.ts"] --> prepare["prepare()"]
  prepare --> host["new Mastra(...)"]
  host --> finish["finalize()"]
  finish --> controller["コントローラーの初期化"]
  finish --> dispatcher["バックグラウンド処理の起動"]
```

## データ

### 概念モデル

一枚のカードには「どの課題か」「どこから来たか」「今どの工程にあるか」という三種類の情報があります。Factory は課題本体を `WorkItem`、GitHub など外部サービスの番号や URL を `Source`、ボード上の位置を `BoardItem` として扱います。[パッケージのデータモデル](https://github.com/mastra-ai/mastra/blob/05cad114ab838c3248e21dd8673203c636611cb1/mastracode/factory/README.md)

```mermaid
flowchart LR
  source["Source<br/>外部の課題やPR"] --- work["WorkItem<br/>課題本体"]
  work --- place["BoardItem<br/>ボード上の位置"]
  place --> phase["現在の工程"]
  place --> session["作業のセッション"]
  session --> box["サンドボックス"]
```

### 情報モデル

この記事の例では、担当者がカードを Intake から Planning に進めたときに課題を受理します。工程履歴（`stageHistory`）で、移動元・移動先と操作した人を確認できます。新しいカードの `acceptedAt` は `null` です。この項目は旧カード用に残っているため、受理の有無はこの値だけでは判定できません。カードの `revision` はボード上の情報の版番号です。外部課題の更新とカードの移動を区別できるので、二人が同時にカードを動かしたときは、操作前に読んだ版番号を使って競合を検出できます。[パッケージのデータモデル](https://github.com/mastra-ai/mastra/blob/05cad114ab838c3248e21dd8673203c636611cb1/mastracode/factory/README.md)・[CLI リファレンス](https://github.com/mastra-ai/skills/blob/main/skills/mastra-factory/references/factory-cli.md)

```mermaid
classDiagram
  class WorkItem {
    id
    title
  }
  class Source {
    provider
    externalId
    url
  }
  class BoardItem {
    board
    revision
    stageHistory
  }
  WorkItem --> Source : 外部での識別
  WorkItem --> BoardItem : 工程の追跡
```

## 導入

ここでは Factory Server を手元で起動し、認証とデータベースに Mastra のマネージドサービスである Mastra platform を使います。変更対象のリポジトリとは別のディレクトリで、次を実行します。2026年11月30日時点の公式テンプレートの Node.js 要件は 22.19.0 以上です。[Get started](https://factory.mastra.ai/)・[テンプレートの package.json](https://github.com/mastra-ai/template-factory/blob/main/package.json)

```bash
npm create factory@latest my-factory
cd my-factory
```

インストーラでサインインして組織とリージョンを選びます。生成された `.env` にはデータベース接続などが入ります。保存する認証情報の暗号化に使う `FACTORY_CREDENTIAL_ENCRYPTION_KEY` も確認します。変数が未設定または空なら、モデルを接続する前に、次のコマンドで作った値を設定します。同じデータベースを使うデプロイでは同じ鍵が必要です。[Get started](https://factory.mastra.ai/)・[環境変数](https://factory.mastra.ai/reference/configuration)

```bash
openssl rand -base64 32
```

`npm run dev` で起動し、端末に表示された URL を開きます。初期設定では GitHub App に作業対象のリポジトリへのアクセスを許可してから、そのリポジトリを選びます。モデルプロバイダも接続し、課題の実行に使うモデルを選んでください。[GitHub の接続設定](https://factory.mastra.ai/configure/github)・[モデル設定](https://factory.mastra.ai/configure/models)

## 使い方

以下は `@mastra/factory@0.31.0` の実装と同じリビジョンの UI に沿った手順です。生成したプロジェクトで `npm ls @mastra/factory` を実行すると、利用中の版を確認できます。

1. **取り込み元を確認する。** Settings → Work Intake で GitHub の **Bring in issues from** を確認します。初期設定の既定では対象リポジトリが登録済みなので、その場合は次の手順へ進みます。未登録の場合だけ **Add repository** から追加し、**Intake sources updated** の表示を確認します。ここで指定するのは課題の取り込み元です。コードの変更先は Settings → Repositories で確認できます。
2. **新しい課題を一件作る。** 例は「README に実行例を一つ追加する」です。完了条件を「新しい利用者がコピーして実行できる」と書けば、計画と PR の両方を同じ観点で読めます。Work の Intake に課題番号が現れたことを確認します。
3. **計画を確認する。** カードの **Plan** で受理して Planning に進めます。エージェントが計画を提出したら、対象ファイルと確認方法を読みます。追加したい条件があればここで伝え、合意したら承認します。
4. **差分をレビューする。** Building でチェック結果を確認します。この例のように Factory が元の課題に対応付けて PR を開いた場合、Review に進んだ課題カードに PR のリンクが加わります。実装とは別のレビューセッションで所見を読み、PR の実行例を課題の完了条件と照合してからマージします。

標準ボードでは新規カードを Intake から直接 Building に移せません。この手順では **Plan** で Planning に進み、提出された計画をセッションで承認します。人は Planning から Building に手動でも移せるので、承認した経緯を知りたいときはカードの列とあわせてセッションを確認してください。[手動操作とエージェントの遷移テスト](https://github.com/mastra-ai/mastra/blob/05cad114ab838c3248e21dd8673203c636611cb1/mastracode/factory/src/rules/transition-service.test.ts#L2267-L2297)・[取り込み設定の UI](https://github.com/mastra-ai/mastra/blob/05cad114ab838c3248e21dd8673203c636611cb1/mastracode/factory-ui/src/ui/domains/settings/components/GithubIntakeSection.tsx#L61-L76)・[カードの操作名を確認するテスト](https://github.com/mastra-ai/mastra/blob/05cad114ab838c3248e21dd8673203c636611cb1/mastracode/factory-ui/src/ui/domains/factory/cardPrimaryAction.test.ts#L398-L449)・[標準ボードの定義](https://github.com/mastra-ai/mastra/blob/05cad114ab838c3248e21dd8673203c636611cb1/mastracode/factory/src/boards/work.ts#L29-L51)

## 運用

| 配置 | サーバを動かす場所 | チームが用意するもの |
|---|---|---|
| Mastra platform に配置 | Mastra platform | 対象リポジトリ、モデル接続、配置先の設定 |
| 手元のサーバと platform を併用 | 開発者のマシン | ローカルサーバと platform への接続。この記事の導入例 |
| セルフホスト | 自社のインフラ | 認証、永続データベース、サンドボックス、外部サービスとの連携 |

この記事の `npm run dev` では、会話や工程は platform の PostgreSQL に残ります。標準テンプレートの開発起動では、コードの編集とテストはサーバと同じマシンで実行します。作業中のチェックアウトは既定で `~/.mastracode/web/sandboxes/<sessionId>/` の配下です。[開発時のサンドボックス選択](https://github.com/mastra-ai/mastra/blob/05cad114ab838c3248e21dd8673203c636611cb1/mastracode/factory/src/factory.ts#L560-L580)・[ローカル作業ディレクトリの定義](https://github.com/mastra-ai/mastra/blob/05cad114ab838c3248e21dd8673203c636611cb1/mastracode/factory/src/sandbox/local-factory-sandbox.ts#L49-L74)

platform 用プロジェクトでは `npm run check` と `npm run build` で確認してから `npm run deploy` で配置します。既定の配置先は production です。配置先の公開 URL と認証コールバックを合わせ、保存済みの認証情報を読めるよう暗号鍵を引き継ぎます。セルフホスト用の雛形を作るコマンドは `npm create factory@latest my-factory -- --no-platform` です。[Deployment](https://factory.mastra.ai/deployment)・[セルフホスト用テンプレート](https://github.com/mastra-ai/template-factory-self-hosted)

## 実践指針

初めて導入するリポジトリでは、一つの課題で「取り込めた」「計画を読めた」「PR で受け入れ条件を確認できた」の三つを順に確かめると、設定を見直す場所が分かります。たとえばカードと計画は見えるのにテストが始まらない場合は、作業環境で依存関係を導入できているかを見ます。リポジトリごとの **Setup** には、普段 CI で使っている依存導入・ビルドの手順を登録できます。[Sandboxes](https://factory.mastra.ai/configure/sandboxes)

その後で、チームが人の判断を残したい工程を決めます。自動開始はフェーズごとの設定です。実行手順を定義するスキルを割り当てた作業フェーズでは、**Start on its own** で自動開始を選び、**Start only when** で条件を絞れます。[Boards and rules](https://factory.mastra.ai/configure/boards-and-rules)

## 注意点

- **Work ボードの列は作成時期で変わります。** 製品ページには Triage（課題を事前調査する工程）が登場します。現行の標準ボードは Intake、Planning、Building、Review、Done、Canceled の6段階です。既存プロジェクトでは Triage が残る場合があります。[製品ページ](https://mastra.ai/factory)・[現行のフェーズ一覧](https://factory.mastra.ai/using/work-and-approvals)
- **PR とカードの対応は画面で確認できます。** 利用ガイドは、課題の成果を見るカードと、PR の変更を見る Review カードを説明しています。0.31.0 では、同じリポジトリの未完了の課題カードから Factory が開き、作成元を特定できた PR は、そのカードに追加の Source として記録されます。対応する課題カードが見つからない PR は独立したカードになります。カード数で完了を判定する処理を書く前に、対象環境でカードの Source と PR の URL を照合してください。[Work items](https://factory.mastra.ai/using/work-and-approvals)・[0.31.0 の PR とカードの対応](https://github.com/mastra-ai/mastra/blob/05cad114ab838c3248e21dd8673203c636611cb1/mastracode/factory/README.md#L588-L598)
- **サンドボックスの起動時期はプロジェクトで決まります。** API は最初の利用時に用意する設定を既定としますが、公開 platform テンプレートは `sandboxStart: 'eager'` を渡して先に準備します。初回実行の待ち時間を調べるときは、生成した `src/mastra/index.ts` を確認してください。[MastraFactory API](https://factory.mastra.ai/reference/mastra-factory-api)・[テンプレートの起動処理](https://github.com/mastra-ai/template-factory/blob/main/src/mastra/index.ts)

## トラブルシューティング

| 症状 | 確認する場所 |
|---|---|
| GitHub の既存課題が一件も出ない | 0.31.0 は初回に未解決の課題を最大5ページ取得します。未解決の課題がある場合は取り込み元の選択とサーバログを確認し、新規課題でも切り分けます |
| 新しい課題も出ない | GitHub App の対象、Factory に接続したリポジトリ、Work Intake の **Bring in issues from** で選択した取り込み元を順に見ます |
| サインイン後に別のローカルアプリが開く | 端末に出たポートと、認証の戻り先に使う `MASTRACODE_PUBLIC_URL` のポートを照合します |
| 実装が始まらず計画が表示され続ける | 標準の Planning では提出済みの計画への承認を待ちます。カードのセッションを開き、修正依頼か承認を選びます |

公式ガイドには接続前の課題は取り込まれないという説明が残っています。0.31.0 の実装では、リポジトリ連携時や取り込み元への新規追加時に既存課題を取得します。そこで、既存課題が現れるかと、設定後に作った課題が届くかを分けて確かめます。前者は初回取り込みの確認です。後者は定期照合でもカードが作られるため、GitHub から通知が届いたかまで確認したい場合は、その課題の配送記録を見ます。[GitHub 連携ガイド](https://factory.mastra.ai/configure/github#how-issues-sync)・[選択時の処理](https://github.com/mastra-ai/mastra/blob/05cad114ab838c3248e21dd8673203c636611cb1/mastracode/factory/src/factory.ts#L2374-L2391)・[初回取り込みの実装](https://github.com/mastra-ai/mastra/blob/05cad114ab838c3248e21dd8673203c636611cb1/mastracode/factory/src/integrations/github/routes.ts#L296-L341)

## まとめ

Mastra Factory を試すなら、同期を有効にしたあと、チームが普段扱う規模の課題を一件新しく作ると、導入の判断がしやすくなります。担当者が計画に修正を返せるか、別のレビュー担当者がカードから経緯を追って PR を判断できるか。その二点を確かめてから、自動開始する工程と、サーバや作業環境をどこに置くかを決められます。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [Mastra Factory のセットアップと最初の課題](https://factory.mastra.ai/)
- [課題の受理、計画承認、PR の違い](https://factory.mastra.ai/using/work-and-approvals)
- [ボードと自動化ルールの設定](https://factory.mastra.ai/configure/boards-and-rules)
- [Factory の配置構成](https://factory.mastra.ai/deployment)
- [MastraFactory の API リファレンス](https://factory.mastra.ai/reference/mastra-factory-api)
