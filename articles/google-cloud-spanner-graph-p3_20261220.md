---
title: "Spanner code graphでエージェントの再読込を共有索引にする"
emoji: "🕸️"
type: "tech"
topics: ["GoogleCloud", "Spanner", "MCP", "AIAgent"]
published: false
---

Spanner code graph（SpannerCG）は、リポジトリのシンボルと呼出関係を Cloud Spanner のプロパティグラフにし、コーディングエージェントへ渡すオープンソースの索引です。プロパティグラフは、ノードと辺に属性を持たせるグラフです。渡し方は Model Context Protocol（MCP）で、エージェントが外部の道具を呼ぶ接続手順です。プラットフォームがリポジトリを一度索引し、開発者のエージェントは共有インスタンスを読みます。

発表は 2026-12-19、著者は Charlie Qian と Piyush Mathur です。対象は、大規模な複数ファイルのコードベースへエージェントを広げるチームです。ブログの削減率は、公開リポジトリに対する社内 A/B の上限として書かれています。この記事が参照する main は 2026-12-17 のコミット `b4f30132` です。npm の `@google-cloud/spannercg` 0.1.19 は 2026-12-16 の公開で、このコミットとは別です。

![記事の全体像](/images/google-cloud-spanner-graph-p3_20261220/overview.png)
*この記事の全体像。以下、順に解説します。*

## Spanner code graphとは

SpannerCG は、リポジトリを一度索引した共有グラフを、各開発者のエージェントが読む構成です。ライセンスは MIT で、README は Colby Mchenry の CodeGraph からの派生だと書いています。

### 役割の分かれ方

プラットフォームと開発者で、触るコマンドが分かれます。

| 役割 | 行うこと | 行わないこと |
|---|---|---|
| プラットフォーム | `setup`、`census`、`index`、`sync` | 開発者ごとの索引 |
| 開発者 | 公式プラグイン、または `spannercg connect` | 自分での索引 |

`setup` は接続先の Spanner を決めるコマンドで、対話ではインスタンス作成にも進みます。`census` は索引の前に、リポジトリのどこを対象にするかを見ます。`index` は、その時点のコミットをグラフとして初回公開します。`sync` は、その後のコミット差分を同じグラフへ反映します。`spannercg connect` は、開発者が共有インスタンスへ自分のエージェントを繋ぐコマンドです。

公式プラグインとして接続手順が書かれているのは Antigravity、Claude Code、Codex です。`spannercg install` が名前を見つける対象は別一覧で、Cursor、Gemini CLI、opencode、Hermes、Kiro も含まれます。

共有インスタンスは Spanner の Enterprise、または Enterprise Plus を前提にします。Enterprise Plus は Enterprise の上位エディションで、この索引が追加で必須にする機能差は README の作成例にはありません。Spanner Graph は、Cloud Spanner がプロパティグラフを持つ機能の名前で、SpannerCG の索引はその上に載ります。Standard の機能表には Spanner Graph が無く、Codelab もプロパティグラフには Enterprise が要ると書いています。Terraform README の作成例は、インスタンス名 `spanner-code-knowledge`、エディション Enterprise、構成 `regional-us-central1`、オートスケールはインスタンスのノード 1〜3（CPU 65%、ストレージ 95%）です。インスタンスのノードは、グラフの点ではなく、Spanner の計算容量の単位です。個人の実験用には、ローカルの Spanner Omni（Docker）があります。README は、チームや本番は Cloud Spanner だと書いています。

### インスタンスの中身

1つの共有インスタンスに、カタログデータベース `codegraph-registry` と、リポジトリ数だけのグラフデータベースが並びます。グラフデータベース名は `cg-` にリポジトリの slug を足したもので、Terraform は 30 文字で切られると書いています。長い ID がぶつかるときは、明示の別名を付けます。カタログが、各リポジトリのデータベース名と所在を持ちます。

グラフ名は `cg_graph` です。ノードラベルは Symbol、辺ラベルは Ref です。`src/types.ts`（`b4f30132`）の `EDGE_KINDS` は 12 種で、`contains`、`calls`、`imports`、`exports`、`extends`、`implements`、`references`、`type_of`、`returns`、`instantiates`、`overrides`、`decorates` です。辺の出自 `provenance` は 3 値です。`heuristic` は名前の当て推量、`scip` は次に書くコンパイラ検証、`tree-sitter` はそのどちらでもない構文抽出の値です。

```mermaid
flowchart TD
  commit["索引したコミット"]
  scip["SCIP 成果物 任意"]
  catalog["カタログ DB"]
  gdb["グラフ DB cg-repo"]
  nodes["ノード Symbol"]
  edges["辺 Ref"]
  bodies["file_contents 任意"]
  agent["エージェント MCP"]
  commit --> catalog
  commit --> gdb
  scip --> gdb
  catalog --> gdb
  gdb --> nodes
  gdb --> edges
  gdb --> bodies
  nodes --> agent
  edges --> agent
  bodies --> agent
```

レジストリの `repos` は `repo_id` が主キーで、`graph_database`、`default_branch`、`head_sha` はリポジトリあたり 1 つです。グラフ側の `nodes` と `edges` にブランチ列はありません。Terraform の定期 sync 例は `branch = "main"` を 1 つ指定します。

### エージェントが受け取るもの

エージェントへ既定で渡る MCP ツールは、`spannercg_explore` と、リポジトリ一覧の `spannercg_list_repos` です。`explore` は関連ソース、呼出経路、依存先を返します。返す本文が全文か、シグネチャと位置だけかは、直後の `--store-source` で決まります。using-spannercg.md は、1 つの問いに対する呼び出しは 1 回か 2 回だと書いています。未導入のリポジトリでは、エージェントは組み込みのファイルツールへ戻ります。

コンパイラ検証は任意の SCIP 成果物です。SCIP は、コンパイラや型検査器がシンボル定義とファイルをまたぐ参照を書き出す索引形式です。対応言語は TypeScript / JavaScript、Python、Java、Kotlin、C#、Go、Rust、Ruby、C / C++ です。それ以外はコンパイラ検証の対象ではなく、tree-sitter か heuristic で辺を結びます。

ソース本文を Spanner の `file_contents` に置くかは、別スイッチ `--store-source` です。対話プロンプトの初期値は置きません。保存する候補は、追跡ファイルと、gitignore 以外の未追跡ファイルです。保存の直前にディスクから読み直し、そのバイト列のハッシュが、グラフを作ったときの内容ハッシュと一致するファイルだけを残します。比較相手は、コミットに記録されたファイルのハッシュではありません。未追跡ファイルも、その時点で一致していれば保存します。索引のあとで中身が変わったファイルは、追跡済みでも未追跡でも保存しません。置くと、クローンしていない側の問い合わせが全文スニペットを返します。置かないと、シグネチャと file:line と呼出関係になります。ローカルクローン内の問い合わせは、ディスクのファイルを読みます。この本文の範囲と、シンボルと辺の範囲は別です。シンボルと辺は、最後に索引したコミットであり、作業ツリーの未コミット変更はそちらには入りません。

### 索引の入力

作業ツリーそのものは、シンボルと辺の入力ではありません。入力は、`index` または `sync` した時点のコミットです。using-spannercg.md は、グラフはプラットフォームが最後に索引したコミットであり、未コミットの変更は入らない、と書いています。鮮度の確認先は `spannercg repos` です。

## 注意点

ブログの削減率、状態表示の `healthy`、`sync` の終了コードは、別のものを測っています。採用の前に、どれが測定でどれが説明かを分けます。

### ブログの数字

| ブログの文 | 読み方 |
|---|---|
| トークン最大 50% 減、ツール呼出最大 65% 減 | 社内 A/B の上限。対象はオープンソースの複数ファイルのリポジトリ。コードの構造、言語、モデルの推論の強さ、エージェントの出力上限で変わると本文が書く。リポジトリ名、モデル名、試行数、中央値、絶対トークン数はブログに無い |
| 探索にターンとトークンの 40%〜60% | 削減率ではない。grep やファイル全読で探索している、という問題の記述である |
| 早期に 50,000 トークンを載せる | 再送で課金が積み上がる説明の例である。測定結果とは書いていない |

公式 Codelab は、同じプロンプトを SpannerCG ありとなしで自分で比べる手順であり、before/after の公開数値は置いていません。MCP の初回起動と Cloud Spanner への往復で、トークンが減っても 1 回の所要時間がほぼ同じになりうると書いています。

リポジトリの `__tests__/evaluation/` にあるのはシンボル検索の期待値で、トークン測定の結果ファイルではありません。

### 辺の正しさと鮮度

`VERIFIED` は、コンパイラ検証済みの SCIP の辺が占める割合です。Codelab の状態表では、リポジトリ全体に対するパーセントとして出ます。Codelab が `google/adk-python` を AST だけで索引したときの `VERIFIED` は 0% です。同じ Codelab が `scip-python --target-only src` のあとで示す全体の `VERIFIED` は約 22% で、クロスファイル参照の約 60% を解く、と書いています。`tests/` などは AST のままです。この 22% を、リポジトリ全体を SCIP にした割合としては使えません。`--target-only` を外した CI の方が高い、と Codelab は続けますが、その高い方の数値は Codelab にありません。

`src/portal/metrics.ts` の `STALE_AGE_MS` は 14 日で、コメントは git のずれとは独立だと書いています。`deriveStatus` では、直近ジョブが `DONE` で索引時刻が 14 日以内なら `healthy`、索引時刻が無い `DONE` も `healthy`、14 日を超えると `stale` です。直近が `FAILED` または `ABANDONED` なら `failed` です。`healthy` は、いまの git の先頭と一致していることではありません。

辺の正しさは、データベースが書き込み時に拒否しません。`edges.target` の外部キーは `NOT ENFORCED` で、スキーマコメントは、整合は索引を書き込む処理の削除と張り直しが担う、と書いています。SCIP で索引したグラフへ SCIP 無しで sync すると、コマンドは exit 1 で拒否します。`--no-scip-guard` はその 1 回だけ、当て推量への降格を許します。Terraform の定期ジョブ例は、既定イメージに SCIP indexer が無いため `no_scip_guard = true` を付けています。変わったファイルは当て推量で再索引され、レジストリ上の方針表示 `artifact_policy = required` はそのまま残ります。表示が `required` でも、その回の辺は当て推量です。

Terraform README の試験では、0.1.6 が公開したグラフに 0.1.18 の stateless `sync` を掛けると、全シンボルと全エッジが消え、終了コードは成功でした。stateless は、変更ファイルの状態を Spanner から取り込み、ローカルに `.spannercg/` を残さない同期で、Terraform の `--ephemeral`（既定 true）がこれに当たります。README は、CLI の版を変えたあとは `index` のやり直し、または `cg-*` データベースの作り直しを求めています。

ローカル索引には、別の作業ツリーを拾う経路があります。worktree は、同じリポジトリの別チェックアウトです。内側の worktree が親ディレクトリの `.spannercg`（ローカル索引の置き場）を使うと、結果が別ブランチのコードになりえます。`src/sync/worktree.ts` は、その取り違えを検出して警告文を返します。共有 Spanner 側の次元はブランチではなく、最後に sync した 1 つのコミットです。

### ソース本文と個人向けの期限

ブログは、ソースは利用者の境界内に残り、Spanner には構造メタデータが置かれる、と書いています。この説明は、顧客が管理する Spanner を境界に含めています。本文を `file_contents` に入れるかは `--store-source` で、対話の初期値は入れません。入れるときの範囲は、前に書いた候補と、保存直前の一致条件のとおりです。

個人向け Spanner Omni の期限は、文書の行で違います。ブログは、Developer edition を 90 日とだけ書いています。公式の Developer edition の節は、単一サーバかつ 4 vCPU 以下はライセンスキー無しで期限切れしない、と書いています。同じページの比較表は、Developer edition の Expiration を「既定 90 日」と書き、それを超えるか複数サーバ、4 vCPU 超へ広げるときは無期限キーを請求できる、としています。4 vCPU 以下の単一サーバか、それ以外かで、当たる行が変わります。

### 固定費と 1 回の遅さ

トークンとは別勘定で、ノード時間が先に立ちます。料金ページ（2026-12-20 に見た Iowa / us-central1）の Enterprise、割引なしは、ノード時間 $1.23 です。ページの計算例は、レプリカ時間 $0.41 × 3 = ノード時間 $1.230 と同じ額です。ここからの導出で、1 ノードを 30 日出しっぱなしにすると $1.23 × 24 × 30 = $885.60 です。これは月額 SKU ではなく、時間単価からの計算です。1 年列は $0.984、3 年列は $0.738 で、割引なしの 20% 引きと 40% 引きに一致します。ストレージ、バックアップ、外向き転送は別です。プロビジョニングした容量は、最短 1 時間分請求されます。

オートスケールの下限はインスタンスのノード 1 つで、ゼロには落ちません。料金ページは 1000 processing units をインスタンスのノード 1 つとします。Codelab の学習用の例は `--processing-units=100` であり、上の 1 ノードの額とは容量が違います。Codelab は、対話の `setup` が複数ノードのオートスケールを作るため、学習用プロジェクトではそのウィザードでインスタンスを作らないよう書いています。

シンボル数とエッジ数そのものの上限は、クォータページには見当たりません。同じページにあるのは、commit 100 MiB、commit 以外のリクエスト 10 MiB、1 回の commit に含められる変更件数（mutation。索引の更新も含む）80,000 です。この 80,000 は、Issue の約 70 万 edge と同じ単位だとは書かれていません。

公開の障害報告は、2026-12-20 時点で人間の Issue が 1 件です。[spannercg#25](https://github.com/cloudspannerecosystem/spannercg/issues/25) は open（2026-12-19 作成）で、Spanner Omni 上の約 6,500 ファイル、約 70 万 edge の TypeScript に対し、`spannercg explore` が 1 回 2〜4 分かかる、という報告です。投稿者は Cloud Spanner では測っていない、と書いています。同じ日の公開リポジトリは star 約 50、`pushedAt` は 2026-12-17、アーカイブではありません。上流 `colbymchenry/codegraph` は同日約 8.0 万 star で、`pushedAt` は 2026-12-13（任意ブランチへの push 日時）です。

## ファイルを渡すか、依存を渡すか

判断は、エージェントにファイル本文を渡すか、索引した依存を渡すかです。SpannerCG は、その依存を顧客の Spanner に置いた共有索引にします。

| 置き場所 | エージェントが受け取るもの | 鮮度の単位 | 向く条件 |
|---|---|---|---|
| 作業ツリーのファイル検索 | 開いているファイルの本文 | 今の作業ツリー | 開いている 1 リポジトリの修正 |
| ローカルの CodeGraph 系索引 | そのマシンの索引 | その作業ツリーで索引したとき | 共有インフラを置かない単一マシン |
| 言語サーバ経由の MCP | 開いているプロジェクトのシンボルと参照 | 開いているチェックアウト | いま編集しているブランチ |
| SpannerCG | 索引したコミットのシンボル、辺、任意で本文 | リポジトリあたり 1 つの `head_sha` | クローンしていない他リポジトリも一緒に見る |

## 導入前に決めること

先に決めるのは、直前の表のどの置き場所に索引を置くかです。ブログの 50% と 65% は、この判断の目標値にしません。

1. 開いている 1 リポジトリだけなら、作業ツリーのファイルか、そのチェックアウトの言語サーバで足ります。共有 Spanner の 1 ノードは、そのリポジトリのトークンより先に固定費になります。
2. クローンしていない複数リポジトリの依存までエージェントに渡すなら、SpannerCG を依存の索引として置けます。全文を Spanner に置くかは `--store-source` の別判断で、既定は置きません。
3. 鮮度の責任はプラットフォームに置きます。main へマージしたコミットから作った SCIP 成果物を付けて `sync` します。状態表示の `healthy` は、その完了条件にしません。14 日以内の成功ジョブと、HEAD との差は別です。機能ブランチの未コミット変更は、シンボルと辺には入りません。
4. 先に測るのは、自組織の同じ課題でのトークンとツール呼出の回数、および索引コミットと作業ツリーがずれた状態で出した修正の手戻りです。Codelab の比較手順では、経過した所要時間も一緒に記録します。
5. CLI の版を上げたあとは、`sync` の成功終了だけで索引を信用しません。`spannercg status --repo` でシンボルが残っていることを見てから、エージェントに使わせます。
6. 費用の比較は、注意点に書いた us-central1 Enterprise のノード時間から置きます。1 ノード 30 日の導出額を、探索トークンの月額が下回るチームでは、トークン削減が費用対策になりません。リージョンが違うと単価も違います。ストレージは別です。

共有索引を置くなら、止まり方は Cloud Spanner の SLA（最終更新 2026-10-14）に従います。Stockholm 以外のリージョナル構成は月間稼働 99.99% 以上、dual-region と multi-region は 99.999% 以上、Stockholm のリージョナルは 99.95% 以上です。月間稼働から引くのは Downtime Period で、5 分連続かつ毎分 60 リクエスト以上の区間です。その中の Downtime は、サーバ側の Error Rate が 5% を超えることです。Error Rate に数える応答は、HTTP 50x かつコードが Internal Error、Unknown、Unavailable のものに限ります。この稼働率は、索引への問い合わせが Spanner の応答エラーで止まる条件です。クレジットの申請条件は、索引の鮮度とは別です。

「削減率を目標にしない」をひっくり返す条件は 2 つです。公開された再現測定で、自組織に近いリポジトリとモデルの中央値が費用を上回る。または、ブランチごとにグラフを分け、誤った辺を修正前に落とす仕組みを別に持つ。そのいずれかが無いあいだは、削減率ではなく鮮度と手戻りを先に見ます。

## まとめ

SpannerCG は、索引した 1 コミットのシンボルと呼出関係を、共有の Cloud Spanner から MCP で渡す索引です。開いている 1 リポジトリだけなら、ファイル検索かそのチェックアウトの言語サーバで足ります。クローンしていない複数リポジトリの依存まで渡すなら、ソース本文は既定で置かず、鮮度は main へマージしたコミットの `sync` が持ちます。先に見るのは自組織のトークンと呼出回数、および索引と作業ツリーがずれた修正の手戻りです。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [Google Cloud Blog（2026-12-19）](https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner/)
- [cloudspannerecosystem/spannercg](https://github.com/cloudspannerecosystem/spannercg)
- [using-spannercg.md](https://github.com/cloudspannerecosystem/spannercg/blob/b4f30132ff1c80596efc96154861bfd3c344b17d/using-spannercg.md)
- [schema.spanner.sql](https://github.com/cloudspannerecosystem/spannercg/blob/b4f30132ff1c80596efc96154861bfd3c344b17d/src/db/schema.spanner.sql)
- [src/types.ts](https://github.com/cloudspannerecosystem/spannercg/blob/b4f30132ff1c80596efc96154861bfd3c344b17d/src/types.ts)
- [src/portal/metrics.ts](https://github.com/cloudspannerecosystem/spannercg/blob/b4f30132ff1c80596efc96154861bfd3c344b17d/src/portal/metrics.ts)
- [Terraform README](https://github.com/cloudspannerecosystem/spannercg/blob/b4f30132ff1c80596efc96154861bfd3c344b17d/terraform/README.md)
- [Codelab](https://codelabs.developers.google.com/spannercg-code-graphs-ai-agents)
- [Issue #25](https://github.com/cloudspannerecosystem/spannercg/issues/25)
- [Spanner editions](https://docs.cloud.google.com/spanner/docs/editions-overview)
- [Spanner quotas](https://docs.cloud.google.com/spanner/quotas)
- [Spanner pricing](https://cloud.google.com/spanner/pricing)
- [Spanner SLA](https://cloud.google.com/spanner/sla)
- [Spanner Omni editions](https://docs.cloud.google.com/spanner-omni/editions-overview)
- [上流 CodeGraph](https://github.com/colbymchenry/codegraph)
