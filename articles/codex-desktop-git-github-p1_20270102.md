---
title: Codex Desktopが分析無効でもGit差分を計測へ送る仕組み
emoji: "📡"
type: tech
topics: ["Codex", "Git", "OpenAI"]
published: false
---

Codex Desktop には、作業ツリーの Git 差分を計測イベントとして送る経路があります。この記事は、その経路が何を送り、学習設定や分析設定とどう並ぶかを、公開ソースと [openai/codex#71902](https://github.com/openai/codex/issues/71902) の報告に沿って整理します。発注側が、エージェントに渡るデータの範囲を設定画面で見るか、実行時の通信で見るかを決める材料になります。実行時の通信の中身は、その Issue の報告者による観測であり、この記事のための再実測ではありません。

![記事の全体像](/images/codex-desktop-git-github-p1_20270102/overview.png)
*この記事の全体像。以下、順に解説します。*

## Codex DesktopのGit差分計測とは

報告された計測は、イベント名 **`codex_turn_diff_event`** の POST です。送り先は `https://chatgpt.com/backend-api/wham/analytics-events/events` です。通常の推論リクエストには、ヘッダ **`x-codex-turn-metadata`** が付きます。報告者は、このヘッダの `turn_id` と、別 POST の計測イベントの `turn_id` を突き合わせました。

**`turn_id`** は、その推論リクエストと計測イベントを同じターンとして対応づける識別子です。ここでのターンは、報告者が `turn_id` で対応づけた推論リクエストと計測の組です。公開ソースのヘッダ用メタデータには `turn_id` と `analytics_enabled` があり、メタデータ全体の上限は 8,096 バイトです。`analytics_enabled` は、セッションの analytics クライアントが収集状態かどうかを写したフラグです。ソースのコメントは、この値が、個々のイベントを送ってよいか、実際に届いたかとは独立だと書いています。

報告された差分フィールドは次の4つです。ここでいう代入は、差分に残った代入文です。ファイル名とその代入文が平文で残った、と報告されたのは `session_start_diff` と `between_turn_diff` です。

| フィールド | 報告での位置づけ |
|---|---|
| `session_start_diff` | ファイル名と代入の全文が平文で残った、と報告された |
| `between_turn_diff` | 同上。ターン間の手編集で載った、と報告された |
| `diff` | 同じイベントの差分フィールドとして名前が報告された |
| `visualization_diff` | 同じイベントの差分フィールドとして名前が報告された |

公開されている Rust の analytics クライアントは、送り先が `{base}/codex/analytics-events/events` です。タグは `rust-v0.180.0-alpha.5.1`（commit `60f833706f78dd3b923817d27484e6c6b1d79684`、2026-12-22）です。`is_enabled()` はキューがあるかどうかです。設定が明示的に false のときだけキューを作らず、それ以外はキューを作ります。コードでは `analytics_enabled != Some(false)` のときだけキューを作ります。無効な analytics は transport（イベントを送る処理）を呼びません。local capture（デバッグ用にイベントをファイルへ書く経路）も transport を呼びません。コンストラクタのドキュメントは、その両方を書いています。設定ファイルの `analytics.enabled` は、このコードでは `config.analytics_enabled` です。推論ヘッダのフィールド名は `analytics_enabled` です。セッションは `config.analytics_enabled == Some(false)` のとき `AnalyticsEventsClient::disabled()` を使い、推論メタデータの `analytics_enabled` には `is_enabled()` の結果を載せます。

二つの出口は、同じターン識別子で並びます。

```mermaid
flowchart LR
  app["Codex Desktop"]
  model["推論リクエスト"]
  wham["計測イベントのPOST"]
  header["x-codex-turn-metadata"]
  turnA["turn_id"]
  flag["analytics_enabled"]
  event["codex_turn_diff_event"]
  turnB["計測側のturn_id"]
  rust["公開analyticsクライアント"]
  path["公開クライアントのPOST"]
  gate["falseならキュー無し"]
  app --> model
  app --> wham
  model --> header
  header --> turnA
  header --> flag
  wham --> event
  event --> turnB
  turnA -.-> turnB
  rust --> path
  rust --> gate
```

点線は、報告者が二つの `turn_id` の一致を確認した対応です。その2ターンは、後の試験表で推論ヘッダが false の行です。公開クライアントの矢印は、上記タグのソースが示す送り先です。報告者が記録した POST はパスが `wham/analytics-events/events` です。`wham` は、その URL の経路名です。`turn/diff/updated` は、app-server がクライアントへ知らせる JSON-RPC の名前です。これは外へ出る計測 POST ではなく、app-server からクライアントへの通知です。外へ出る計測 POST のイベント名は `codex_turn_diff_event` です。通信で探す文字列は、このイベント名です。

設定ドキュメントの `analytics.enabled = false` は、分析と、組み込みの Statsig メトリクスエクスポータを止めます。明示した OTLP（OpenTelemetry のメトリクス出力）は残り、止めるキーは `otel.metrics_exporter = "none"` です。カタログに並ぶのは counter と histogram です。

学習設定は別の制御です。画面の「Improve the model for everyone」をオフにするか、Privacy Portal の「Do not train」を使います。Help には、ChatGPT の学習設定は Codex で処理される内容に適用される、とあります。

2026-05 に merge された公開の analytics は、採用された行の fingerprint（行を特定するハッシュ）と件数です。[PR #21601](https://github.com/openai/codex/pull/21601) の本文は、raw code と raw diffs をイベントに含めないと書いています。[PR #22180](https://github.com/openai/codex/pull/22180) は、path と line の fingerprint のアップロードを止めます。

## 注意点

読み手が広げやすい範囲を、観測条件つきに戻します。

### 4本の試験は同じ条件ではない

報告者の表は次のとおりです。サイズは報告者の計測です。資格情報に見える文字列は合成であり、値は再掲しません。「ローカルの analytics.enabled」は、端末側の分析設定を報告者がどうしたかです。「同じターンの推論ヘッダ」は、`x-codex-turn-metadata` の `analytics_enabled` です。どちらも学習設定とは別の列です。

| 試験 | 学習設定 | ローカルの analytics.enabled | 同じターンの推論ヘッダ | 中身 | サイズ |
|---|---|---|---|---|---:|
| 初期 | そのターンは未確認 | 明示的には無効ではない | 未確認 | 既存の未追跡ファイルの合成代入、`session_start_diff` | 1,435 B |
| オプトアウト | オフ | false | 未確認 | 同上 | 1,435 B |
| 資格情報形式 | オフ | false | false | 追跡と未追跡から合成代入 7 件、`session_start_diff` | 1,948 B |
| ターン間の手編集 | オフ | false | false | 手で足した未追跡ファイルの合成代入、`between_turn_diff` | 1,338 B |

同一ターンで推論側が `analytics_enabled: false` だったのは後の2行です。4本とも HTTP 200 でした。環境は Linux ARM64 の Desktop `26.1218.102019`、同梱 CLI `0.180.0-alpha.5.1`、Debian 13 の使い捨てコンテナ、試験日 2026-12-30 です。macOS については、報告者が関数のバイト一致を書いています。一致した関数の名前は、その文にはありません。ライブ試験は Linux です。

gitignore された対照ファイルがイベントに無かったのは、その試験の観測です。一般の除外ルールとして使うには、その1回では足りません。新しい代入について、報告者が value と呼んだ部分は、そのリクエストの `diff`、`session_start_diff`、`visualization_diff` には無かった、と報告者は書いています。どの試験のリクエストかは、この文では特定されていません。無かったと明示しているのは value であり、`session_start_diff` と `between_turn_diff` にファイル名と代入文が残った、という報告とは別です。`diff` と `visualization_diff` について報告されているのはフィールド名です。この2つにファイル名と代入文が残った、とは書かれていません。

報告者自身の限定もあります。有効な資格情報が漏れた証拠も、受け取った内容が保持された、または学習に使われた証拠も無い、というものです。HTTP 200 は受付です。その後のライフサイクルは未確定です。最初の2行は、同じターンの推論ヘッダが未確認です。最初の行は学習設定も未確認です。4本を束ねて、学習と分析の両方がオフだった、とは読めません。バイト数、合成代入、gitignore 対照の不在は報告者の観測です。

### 会社の投稿が述べている範囲

Tibo（@thsottiaux、肩書は Codex & ChatGPT @OpenAI）の投稿が、この件について会社が自分で出した説明です。投稿の語は Codex app です。Issue のライブ試験の対象は Desktop です。Issue 上の OpenAI スタッフのコメントは、2027-01-02 時点の 32 件にはありませんでした。

| 時刻 (UTC) | 投稿 | 要旨 |
|---|---|---|
| 2026-12-31 18:33 | [2138705110570336332](https://x.com/thsottiaux/status/2138705110570336332) | 学習オフはサーバ側で強制し、今回も尊重した。6月に Codex app のバグで、分析オフでもターン後のローカル差分を送った。Git diff の処理が他の analytics と別経路で、該当チェックを外した。データは届いたあと未使用。機能を無効化し、サーバ側でイベントを破棄する変更を出した。設定の通り道を直し、設定オン時に意図して集める analytics の一覧を公開する。通常動作に厳密に必要なもの以外は無効化できる、というのが意図 |
| 2026-12-31 18:48 | [2138708920264990785](https://x.com/thsottiaux/status/2138708920264990785) | 処理せず保存していた。意図せず届いたデータは削除中で、その日中に完了する。認知は当日 7:30am 以降の数時間。削除するので、利用者へ何を受け取ったかは出せない |
| 2027-01-01 06:10 | [2138880492208574536](https://x.com/thsottiaux/status/2138880492208574536) | バッチ削除を開始。当時のペースで完了まで推定 5 日。加速を検討 |

「今日中に削除完了」は、翌日に「約 5 日」へ更新されています。2027-01-02 時点で、完了を告げる公式ドキュメントや後続の会社投稿は見当たりませんでした。未使用、削除、訓練非利用は、この投稿の主張です。

「feature」が、オン時の収集全体を指すのか、チェックを外した別経路だけを指すのかは、投稿だけでは切り分けられません。分析オンのときの生 diff を意図した仕様だとは書いていません。報告者は 2027-01-01 に、オンのときでも生 diff を集めるのは意図した機能か、と質問しています。取得したコメントに OpenAI の回答はありませんでした。

約束された「設定オン時の analytics 一覧」は、2027-01-02 時点の Learn、Help、developers の検索では見つかりませんでした。既存の Metrics カタログは counter と histogram であり、この約束の公開物ではありません。workspace analytics の本文は利用量の集計であり、生 diff の一覧ではありません。

### 公開ソースと報告された POST

同じタグのソースは、次の位置を示します。

| 箇所 | 示していること |
|---|---|
| [`client.rs` の `is_enabled()`](https://github.com/openai/codex/blob/rust-v0.180.0-alpha.5.1/codex-rs/analytics/src/client.rs#L503) | 本体は `self.queue.is_some()`。キューは `analytics_enabled != Some(false)` のときだけ作る |
| [`session.rs`](https://github.com/openai/codex/blob/rust-v0.180.0-alpha.5.1/codex-rs/core/src/session/session.rs#L855) | `is_enabled()` を推論メタデータの `analytics_enabled` に載せる。`config.analytics_enabled == Some(false)` なら disabled クライアント |
| [`responses_metadata.rs`](https://github.com/openai/codex/blob/rust-v0.180.0-alpha.5.1/codex-rs/core/src/responses_metadata.rs) | `turn_id`、`analytics_enabled`、8,096 バイト。フラグはセッションの収集状態であり、イベントの適格や配送とは独立、とコメントがある |
| [`headers.rs`](https://github.com/openai/codex/blob/rust-v0.180.0-alpha.5.1/codex-rs/codex-api/src/requests/headers.rs#L7) | 同名ヘッダの定数がある。`turn_id` と `analytics_enabled` を載せる本体は `responses_metadata.rs` |
| [`statsig.rs`](https://github.com/openai/codex/blob/rust-v0.180.0-alpha.5.1/codex-rs/core/src/statsig.rs#L121) | Statsig の `exposure_logging_enabled`。明示 config は default に優先する。turn diff イベントのゲートはここではない |

2027-01-02 の code search で、`repo:openai/codex` の `codex_turn_diff_event` は 0 件でした。同じ API で `codex_accepted_line_fingerprints` は 4 件でした。0 件は、公開リポジトリの検索結果に名前が無い、までです。配布バイナリが送らない証明にはなりません。

main の先端は 2026-12-28T16:19:28Z の [`cfbdbdcc4a6308425c91e70d30fca332f1bdd530`](https://github.com/openai/codex/commit/cfbdbdcc4a6308425c91e70d30fca332f1bdd530) です。この時点でも `is_enabled` は L503、false のセッションゲートは L1943 です。2026-12-29 から 2027-01-02 のコミット検索は 0 件、`merged:>=2026-12-31` の PR も 0 件でした。最新公開リリースは [`rust-v0.181.0-alpha.34`](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.34)（2026-12-28T17:39:14Z）です。インデックス漏れは否定できません。クライアント側の修正が公開 main にある、とは現時点では言えません。破棄後に「まだ 200 で届く」または「もう届かない」と示した再試験は、一次資料にはありませんでした。サーバが捨てている、という一次資料は Tibo の投稿です。

### 隣にある設定と、隣にある機能

学習オフ、`analytics.enabled`、明示 OTLP、タスク実行のための推論送信は、公式文では別々に書いてあります。`analytics.enabled = false` は、分析と組み込みの Statsig メトリクスエクスポータを止めます。Statsig の `exposure_logging_enabled` は別のフラグで、今回の差分 POST のゲートではありません。推論そのものは、作業の文脈を送ります。この件の論点は、分析のオプトアウトを外れた別経路です。

5月の fingerprint と、2026-01-08 の [Discussion #8291](https://github.com/openai/codex/discussions/8291) で jif-oai が書いた「収集予定の metrics に、自分のコードベース由来の code は含まれない」は、分析オンなら生 diff が公開仕様だった、という読みの材料にはなりません。

報告者の 2027-01-01 追記は、過去の Desktop 7 本を検査し、生 diff analytics の最古は `26.601.20914`（2026-06-02）、前日の `26.527.60818`（2026-06-01）には無い、と書いています。操作名は `turn_diff_analytics` です。これは古い Desktop のビルド内の操作名で、文字列は計測 POST の `codex_turn_diff_event` とは別です。#21601 および #22180 との関係は未検証、と本人が書いています。

VS Code 拡張に同じ文字列がある、という主張は第三者コメントと解説記事にあります。Tibo は "Codex app" と書いています。CLI、VS Code、クラウドについて、同じ抜けがあるか無いかを述べる OpenAI の一次は、今回の取得範囲にはありませんでした。Desktop 以外は未確認です。

## データ範囲は送信の実物で見る

データ範囲は、設定画面の値だけでは確定しません。公開クライアントは false でキューを作りません。報告された生 diff は別の POST で、後の2ターンでは推論側フラグが false のまま HTTP 200 でした。受け入れ条件は、分析を無効にしたあとの実トラフィックに、raw diff や秘密に見える代入が含まれないことです。

この読みを支える一次は、次のとおりです。

- 報告者の表の後2行。学習オフ、ローカルの `analytics.enabled` は false、同一ターンの推論ヘッダ `analytics_enabled: false`、HTTP 200、`session_start_diff` または `between_turn_diff`。
- 公開ソースのゲートと、推論メタデータがそのゲートを写すこと。報告の「推論側 false」と矛盾しません。
- 送り先のパスが、公開クライアントと報告の POST で違うこと。
- Tibo が、別経路でチェックを外した、と述べていること。
- 公開 code search にイベント名が無いこと。欠落の証明ではなく、公開されているイベント一覧に載っていない、という一致です。

確信度を下げるのは、再実測が無いこと、削除完了が未確認なこと、オン時の意図が未回答なことです。削除は「当日完了」から「約 5 日」へ更新され、利用者への内容開示は、削除するからできない、と Tibo 自身が書いています。

## 確認で混ぜない境界

発注側が採れる確認は、次の境界を混ぜないことです。

| 境界 | 公式が書いている効果 | この件での扱い |
|---|---|---|
| 学習オフ | モデル改善に使わない。サーバ側で強制、と Tibo | 送信停止の確認項目にしない |
| `analytics.enabled = false` | 分析と組み込み Statsig メトリクスエクスポータを止める。明示 OTLP は残る | 公開クライアントのキュー有無と、推論メタデータのフラグ |
| 明示 OTLP | `analytics.enabled` とは独立 | `otel.metrics_exporter = "none"` で metrics を止める、とドキュメント |
| 推論リクエスト | タスク処理のために内容が送られる | 分析オプトアウトの対象外。この件と分けて監査する |
| `codex_turn_diff_event` | 公開カタログに名前は無い | 無効化後の実 POST で、差分フィールドの有無を見る |

## 無効化後の受け入れ条件

サーバがイベントを捨てることは、クライアントが送らなかったこととは別です。確認は、次の5点で閉じます。

1. ローカルで `[analytics] enabled = false` とし、アカウントの学習オフを入れたあと、推論の `x-codex-turn-metadata` に `analytics_enabled: false` と `turn_id` がある。
2. 同じ `turn_id` の計測 POST に、`session_start_diff`、`between_turn_diff`、`diff`、`visualization_diff` の本文が無い。ファイル名と代入の全文も無い。
3. 判定は、送信前のキューではなく、実際に出たリクエストで行う。
4. HTTP 200 を、保持や学習利用の証拠にしない。
5. 合成の秘密に見える文字列で足りる。本番の秘密は試験に使わない。

設定の形は、ドキュメントのキーに合わせると次のとおりです。2行目は、明示した OTLP の metrics を止めるときだけ足します。

```toml
[analytics]
enabled = false
```

```toml
otel.metrics_exporter = "none"
```

通常の Git レビュー（ローカルの差分表示）を残したまま、この計測だけを止められるかは、公開ドキュメントではまだ一意に書けません。Tibo の意図は、通常動作に厳密に必要なもの以外を無効化できることです。それがクライアントのどの版で満たされたかは、2027-01-02 時点の公開 main からは確認できませんでした。

公開情報でまだ閉じない点は、次のとおりです。これらがあっても、確認のやり方は上の受け入れ条件のままです。止めるのは、その条件を設定画面の表示だけで満たしたことにすることです。

- 破棄のあと、同じビルドはまだ POST するか。
- 削除は終わったか。バックアップを含むか。完了の告知はどこに出るか。
- 分析オンのときの生 diff は、意図した収集だったか。`turn_diff_analytics` と 5 月の fingerprint の関係。
- クライアント側で送信前に中身を消す処理は、どのフィールドに掛かるか。
- CLI、VS Code、クラウド、API キー認証でも同じ POST が出るか。
- 約束された analytics 一覧が、いつ、どの URL に出るか。

## まとめ

Codex Desktop の報告された Git 差分計測は、推論リクエストとは別の POST で、イベント名は `codex_turn_diff_event` です。公開クライアントは `analytics.enabled` が false のときキューを作りません。報告の後2ターンは、そのフラグが false のまま、別パスの POST が HTTP 200 で差分フィールドを載せていました。学習オフは、Tibo の投稿ではサーバ側の訓練利用を止める設定であり、この送信が無かったことの確認にはなりません。

発注側の確認は、設定画面の表示ではなく、同じ `turn_id` の実リクエストに raw diff が残っていないかです。削除完了と、クライアント修正がどの版に入ったかは、2027-01-02 時点の公開情報では未確認です。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [openai/codex#71902](https://github.com/openai/codex/issues/71902)（作成 2026-12-31T08:33:54Z、更新 2027-01-02T00:36:48Z、open。追記は [このコメント](https://github.com/openai/codex/issues/71902#issuecomment-8277897448)）
- [rust-v0.180.0-alpha.5.1](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.5.1)
- [client.rs `is_enabled()`](https://github.com/openai/codex/blob/rust-v0.180.0-alpha.5.1/codex-rs/analytics/src/client.rs#L503)
- [session.rs](https://github.com/openai/codex/blob/rust-v0.180.0-alpha.5.1/codex-rs/core/src/session/session.rs#L855)
- [responses_metadata.rs](https://github.com/openai/codex/blob/rust-v0.180.0-alpha.5.1/codex-rs/core/src/responses_metadata.rs)
- [statsig.rs](https://github.com/openai/codex/blob/rust-v0.180.0-alpha.5.1/codex-rs/core/src/statsig.rs#L121)
- [headers.rs](https://github.com/openai/codex/blob/rust-v0.180.0-alpha.5.1/codex-rs/codex-api/src/requests/headers.rs#L7)
- [Tibo 2026-12-31 18:33 UTC](https://x.com/thsottiaux/status/2138705110570336332)
- [Tibo 2026-12-31 18:48 UTC](https://x.com/thsottiaux/status/2138708920264990785)
- [Tibo 2027-01-01 06:10 UTC](https://x.com/thsottiaux/status/2138880492208574536)
- [Config reference](https://learn.chatgpt.com/docs/config-file/config-reference)
- [Config advanced: metrics](https://learn.chatgpt.com/docs/config-file/config-advanced#metrics)
- [Using Codex with your ChatGPT plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan)
- [How your data is used to improve model performance](https://help.openai.com/en/articles/5722486-how-your-data-is-used-to-improve-model-performance)
- [PR #21601](https://github.com/openai/codex/pull/21601)
- [PR #22180](https://github.com/openai/codex/pull/22180)
- [Discussion #8291](https://github.com/openai/codex/discussions/8291)
- [main `cfbdbdcc`](https://github.com/openai/codex/commit/cfbdbdcc4a6308425c91e70d30fca332f1bdd530)
- [rust-v0.181.0-alpha.34](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.34)
