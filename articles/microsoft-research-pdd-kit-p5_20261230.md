---
title: "Microsoft ResearchのPDD Kitは生成コードの何を証明するか"
emoji: "🔬"
type: "tech"
topics: ["FormalVerification", "AIAgent", "GitHub", "Rust"]
published: false
---

**PDD Kit** は、Microsoft Research と GitHub Next が公開した**証明駆動開発**のツールキットです。この記事は、報告の四つのラベル、検査を CI に足したときの止まり方、言語ごとの境界を、公開ドキュメントの記述に沿って整理します。README と SUPPORT.md は、研究プロトタイプと書いています。

記述の照合日は 2026-12-30 です。引用は、その日の default branch の先端 `74543c6415e80b6c2c367ef8100eaeee650cc80d`（committer 時刻 2026-12-26T20:33:19Z、0.0.20 のドキュメント準備）と、同日の GitHub API によります。最新の安定版タグは 0.0.20（公開 2026-12-26T21:26:42Z、draft でも prerelease でもない）です。`pushedAt` は 2026-12-26T21:11:56Z です。

![記事の全体像](/images/microsoft-research-pdd-kit-p5_20261230/overview.png)
*この記事の全体像。以下、順に解説します。*

## PDD Kitとは

PDD Kit では、コーディングエージェントが、人が述べた振る舞いに対して仕様と例と証明を書きます。証明器がコードを検査します。検査の報告は **Proven**、**Tested**、**Trusted**、**Not applicable** の四つのラベルに分かれます。配布物は [githubnext/pdd-kit](https://github.com/githubnext/pdd-kit) で、ライセンスは MIT です。想定する読み手は、エージェントが書いたコードのマージ条件に、この証明を加えるかを決めるエンジニアです。

証明の単位は、人が承認した規則です。経路は二つあります。一つは、関数の契約をその場のソースに書く経路です。もう一つは、プロトコルや状態機械を TLA+ のモデルとして検査する経路です。README は "A proof covers only the rules you approve." と書きます。

言語と証明器の対応は次のとおりです。README は、一つのリポジトリに複数言語を混在できる、と書きます。

| 言語 | 証明器 |
| --- | --- |
| Lean | Lean |
| Rust | Verus |
| TypeScript | LemmaScript |
| C | Pulse |
| C# | Pulse |
| Go | Gobra |

エージェント向けの技能は、計画、証明、出荷を含みます。プラグインは Claude Code、Codex、Copilot CLI、Droid、OpenCode、Amp です。拡張は Atomic、Pi、Gemini CLI です。Kiro CLI は macOS と Linux、と README の表が書きます。

出荷の技能は、既存の CI に証明器の検査を足します。README のチェックアウト例では、送料関数の単体テストが二つ通ります。10 ドルのクーポンを無視したチェックアウトの証明が落ち、マージが止まります。

証明のあと、ensures 節ごとに変異を一つ植えます。その変異が通れば節が弱く、節が空に近い、という検査を技能が持ちます。通った変異は、その節がほとんど何も除いていない、という公式の読みです。GitHub Next は、この弱い不変条件を **vibe verification** と呼んでいます。

報告の四ラベルは、README の表では次の意味です。

| ラベル | README の意味 | 送料の例 |
| --- | --- | --- |
| Proven | 証明が、仕様が覆うすべての入力について、述べた仮定の下で通った | 割引のあとの 50 ドルで送料を分ける |
| Tested | 特定の例でテストが通った | 画面の送料をブラウザで見る |
| Trusted | 証明が、自分では検査しない仮定に依存する | クーポンサービスが妥当な割引を返す |
| Not applicable | その性質はこの仕様の外 | ページの速さ |

動きは、README の "How it works" と同じ順です。小さい純粋関数は計画を挟まず、その場で検査します。それ以外は、エージェントが仕様を書いて人が承認し、証明器を走らせます。

```mermaid
flowchart TD
  ask["人が振る舞いを述べる"] --> scope{"小さい純粋関数か"}
  scope -->|はい| inline["その場で検査する"]
  scope -->|いいえ| plan["エージェントが仕様を書き、例で試す"]
  plan -->|人が承認する| prove["証明器を走らせ、証明を見る"]
  prove -->|仕様を直す| plan
  prove -->|検査が通る| ship["検査をビルドと CI に足す"]
  inline --> report["結果と仮定を報告する"]
  ship --> report
```

計画の状態行はエージェントが書きます。[demos.md](https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/docs/getting-started/demos.md) の記述では、`Status: ready to prove` は計画チェックと二人のレビュアー承認を意味します。demos は、この二人を人とも、後述の敵対エージェントとも書いていません。`Status: draft` でもその計画を頼めば証明し、報告に未承認と書きます。

## 注意点

到達の宣言と、計測の自己申告と、日付のずれた文章が、同じ製品名の上に並びます。どこまでを現行の main と読んでよいかは、ページごとに分けます。

### 人が読む対象はページで違う

Microsoft Research（MSR）のプロジェクトページは、証明、テスト、信頼の別を、manual code review なしで報告する、と書きます（[プロジェクトページ](https://www.microsoft.com/en-us/research/project/pdd-kit/)、2026-12-30 に本文を確認）。GitHub Next のウォークスルーは "Nobody does" と、証明を人が読む必要は無い、と書きます。理由は、エージェントが証明を書き、Verus が各ステップを検査するからです。同じページは "Signing off on the spec is where the developer’s review ends." とも書きます（[GitHub Next](https://githubnext.com/projects/pdd-kit/)、2026-12-30）。

同じ README の図は、承認の次の箱を "Run the verifier and review the proof" と書きます。本文は、仕様が意図を捉えていることの確認が人の仕事であり、PDD Kit ではそれが only job だ、とも書きます。`pdd-prove` の技能は、チェッカーが通っても証明は終わらない、と書きます。別の二つのモデル族の敵対エージェントが、意図と違う仕様、信頼した呼び出しの仕様違い、仕様の外の性質、チェッカーや前提が間違う入力を、同じラウンドで壊せなかったときだけ、レビューが通ります。敵対者を起動できなければ pass と報告してはならない、とも書きます（[pdd-prove/SKILL.md](https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/apps/skills/core/pdd-prove/SKILL.md)）。

読む対象が仕様だけなのか、証明も含むのかは、ページによって文が違います。機械検査が通ったあとも、技能はモデルによる敵対レビューを完了条件に数えます。

### Proven が覆う入力

GitHub Next の図の脚注は、テストは一部の入力、証明は全部、と描きます。同じページは、図の時間幅について "The widths are illustrative, not measured." と書きます。証明の説明は "meets that specification for every input" です。直後に、信頼に置く残りはテストだ、と分けます。

README の Proven は "every input the spec covers, under its stated assumptions" です。仕様が間違っているか欠けていれば、証明済みのコードでも意図と違う動きをしうる、と README が続けます。MSR ブログの FAQ も、証明は仕様を満たすことであり、仕様が意図どおりであることは別、と書きます（[ブログ](https://www.microsoft.com/en-us/research/blog/formally-verifying-agent-written-full-stack-web-apps-with-pdd-kit/)、2026-12-30 に本文を確認。本文中に公開日の文字列は無かった）。

### 形式手法の素養と、人が書く文

GitHub Next は "You don’t need a formal methods background for any of it." と書きます。同じ周辺は、平易な英語のコメントを ensures の隣に置き、Verus を知らなくても仕様を読める、とも書きます。仮定の直前に `// TRUSTED:` と理由の文が無いと失敗する、と [proof-backends.md](https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/packages/core/docs/proof-backends.md) が書きます。素養が不要だという文は、仕様と信頼の理由文を人が書く仕事までは消していません。

### Pet Store の数字は著者の自己申告

GitHub Next と MSR ブログは、著者らが作った Rust の店を約 5,000 行と書き、ログインだけを歩いた、と書きます。構成は Axum と SQLite のバックエンド、Leptos の店先です。依頼は二文です。`login_flow` の ensures は 8 節です。保証の強さは 6 つの信頼部品まで、と GitHub Next が書きます。そのうちパスワード検査と、トークンがどの口座を指すかの二つの参照が重い、とも書きます。ブログの冒頭は、Verus が既存のバグを見つけ、仕様に対するログインのバグの不在を証明した、と書きます。件数は無い。この店のソースは pdd-kit のリポジトリ内を 2026-12-30 にコード検索しても見つからず、行数は数え直していません。

ブログは "it only verifies Rust today" と書きます。GitHub Next のページ冒頭は "Update, December 2026" とし、オープンソース版は TypeScript、C#、Go、C、Rust、Lean も証明する、と書きます。ウォークスルー本体は "for PDD Kit today is Verus" のまま残ります。現行の言語範囲は README の対応表を見ます。

検査時間について、ブログの FAQ は、小さいモジュールでふつう数秒、大きいコードベースで数分まで、と書きます。条件は Verus と Z3 で、AI のモデルは合否に入らない、とも書きます。Pet Store の所要時間を止めた計測値は、確認した本文には無い。

### 告知の guarantee と Go の追加日

GitHub Next の投稿（2026-12-18、[status/2133974958921617738](https://x.com/GitHubNext/status/2133974958921617738)）は、研究プロトタイプが TypeScript、C#、C、Rust、Lean のコードを形式検証し、security と correctness の性質を guarantee する、と書きます。この文に Go は無い。Go のその場検証は CHANGELOG の 0.0.15（公開 2026-12-21T03:10:49Z）が追加しています。投稿は "already usable, but it’s very much a work in progress" とも書きます。guarantee は、README の「規則が間違えば証明済みでも意図と違う」より強いです。

### 安定版は検査条件がすぐ変わる

安定版タグは 0.0.1（2026-12-13T00:15:38Z）から 0.0.20 まで 20 個です。`tools-2026.12.14`、`tools-2026.12.14.1`、`tools-2026.12.20` は prerelease であり、Latest ではありません。README は、リリースのあいだに大きく変わりうる、と書きます。CHANGELOG の Breaking は版ごとに対象が違います。

| 版 | 日付 | CHANGELOG が求める更新 |
| --- | --- | --- |
| 0.0.18 | 2026-12-22 | 以前通った LemmaScript の証明が失敗しうる。`lemmascript trust-gate` で、利用者がコミットする `.github/pdd-kit/trust-gate.mjs` を更新する |
| 0.0.19 | 2026-12-26 | 以前通ったクレートが失敗しうる。`verus trust` のあと `verus trust-gate` でゲートを更新する |
| 0.0.20 | 2026-12-26 | 以前 PASS だった TLA+ モデルが UNCHECKED になりうる。`pdd-ship` で CI の TLA+ 手順を更新する |

0.0.20 の Verus の impl 照合は別箇条です。CHANGELOG は、位置だけでなく中身を比べる、と書きます。`verus trust-gate` の再実行を求めますが、見出しは Breaking ではありません。CHANGELOG は「再生成しないと以前の PASS が残る」とは書きません。新しい検査では以前の PASS が失敗しうる、と書きます。更新していないコミット済みゲートや CI に、その新しい失敗条件は入らない、というのはその文からの帰結です。

star 数は約 1.2k（2026-12-30 時点）です。アーカイブはされていません。

### 紹介記事は公式の限定より広い

起点の記事は [＠IT](https://atmarkit.itmedia.co.jp/ait/articles/2612/28/news033.html)（2026-12-28、[2 ページ目](https://atmarkit.itmedia.co.jp/ait/articles/2612/28/news033_2.html)）です。記事は MSR ブログと GitHub Next の紹介だと冒頭で書きます。次の言い回しは記事の要約であり、README の限定より広いです。

| ＠IT の言い回し | 公式側の対応する限定 |
| --- | --- |
| 「形式手法の素養がない」「専門知識は不要」 | 近い公式文は GitHub Next の background の一文。公式は仕様と `// TRUSTED:` の理由を残す |
| 「考えられる全ての入力」「あらゆる可能な入力」 | Proven は、仕様が覆う入力と述べた仮定の下 |
| 「現在の検証器は Verus」 | 記事のタイトルは複数言語に触れる。2026-12-28 時点の README は Verus 以外の証明器も対応表に載せる |
| 「ログイン処理にバグがない」 | 2 ページ目は「仕様に照らしてログイン処理にバグがないことを証明した」。ブログの "proving the absence of login bugs with respect to the specification" と同じ限定。件数はどちらにも無い |
| 「1 行ずつレビューすることなくマージできた」 | GitHub Next の、仕様への署名でレビューが終わる、という文に沿う。技能の完了条件には敵対レビューが残る |
| 「合否に AI は関与しない」 | Verus の検査が決定的、という FAQ に沿う。`pdd-prove` が証明完了に数える敵対レビューはモデルである |
| ブログの日付を 2026-11-05 とする記述 | 確認したブログ本文には公開日が無い。同じ URL を指す Hacker News の投稿は 2026-11-05（id 50386024、コメント 0、ポイント 2）で、これは投稿日であり、ブログの日付欄ではない |

## 証明は仕様のどの入力を検査するか

関数契約の経路では、証明器は requires と ensures を、その場のソースに対して検査します。README の送料例では、人が「ちょうど 50 ドルも無料」と承認したあと、コードの `>` は `>=` に直されています。その状態で、割引前の 50 ドルを渡す実装を二つの敵対エージェントが見つけます。仕様は、割引後に境界を適用するよう直して、再承認します。

TLA+ の経路は、モデルを TLC で検査します。実装との突き合わせはテストです。README は "A proof about the model alone doesn't prove the code." と書きます。TLA+ の技能は、PASS を、小さい定数と、その実行の制約の中で探索が完了したモデルについて、と書きます。CHANGELOG 0.0.20 は、制約下の偽の liveness を UNCHECKED に変えたうえで、"A safety property under a constraint still passes." と残します。[#809](https://github.com/githubnext/pdd-kit/issues/809) はこの liveness の報告で、2026-12-26 に閉じています。

## 失敗した検査を CI でどう読むか

利用者がコミットするゲートは `.github/pdd-kit/trust-gate.mjs` です。proof-backends が書く終了コードは次のとおりです。

| 入り口 | 0 | 0 以外 |
| --- | --- | --- |
| `node .github/pdd-kit/trust-gate.mjs BACKEND` | 信頼の勘定が justified | 1 は justified でない。2 はコミットしたファイルがその backend を扱えない |
| `pdd-kit tool BACKEND trust` | justified | 1。Verus は、cargo または rustc がターゲットを拒否し、検証は失敗していないとき 125。この 125 は契約が未検査 |
| `trust-gate --check` | 今の pdd-kit がコミット済みファイルを現行と認める | 1 |

表の justified は、信頼の勘定の呼び方です。仮定の中身を証明した、とは書いていません。

TLA+ に trust gate は無い、と proof-backends が書きます。CI はモデルの `.cfg` に TLC を走らせ、違反、エラー、未検査で失敗します。リポジトリ自身の [test.yml](https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/.github/workflows/test.yml) は、証明のジョブ名をテストのジョブと分けています。リポジトリ自身の TLA+ のシェルは、終了 150 または 151 では止めずに続け、他が成功なら最後に 125 を選びます。この 125 は反例ではありません。

失敗行の名前には、MISSING（`// TRUSTED:` が仮定の直前に無い）、STRAY、ASSUMPTION（assume や admit はコメントでは信頼できない）、NOT REFUTED（拒否リストは、非 ASCII の関数名でピン留め Verus がログを書けないときになりうる、と書く。#819 は、矛盾した仕様変異がこの名前にならずに残った、と書く）、UNCHECKED、UNFAITHFUL、CONTRACT、UNPROVEN があります。報告ステータスとして demos が書くのは pass、blocked、fail であり、プロセスの終了コードそのものではありません。

`pdd-ship` は、既存の CI に検査を足し、非ゼロでジョブを失敗させる、と書きます。証明用の別ジョブ名や、テスト失敗との表示の分離は要求しません。CI が無ければビルドかテストの入口に足し、まだ証明を強制するものは無い、と言え、とも書きます。GitHub Next は "a broken proof fails the build like a failing test" と、失敗の見え方をテストに寄せて書きます。

オープンな [#772](https://github.com/githubnext/pdd-kit/issues/772)（2026-12-30 も open）では、起票者が次のように書いています。出荷されたゲートと技能を見ても、GitHub の注釈も job summary も見つからなかった。失敗行はジョブのログの中にあり、成功は緑のチェックだけだ。存在しない、と断定してはいません。PR 上で理由が分かれる、と公式手順が書いていないことと、この Issue の主張は一致します。

ゲートの実体はコミットしたファイルです。proof-backends は、pdd-kit を更新したら手順を打ち直せ、ピンと検査が変わりうる、と書きます。更新しただけでは `trust-gate.mjs` は置き換わりません。

## 人が残す承認はどこか

人の承認が公式に残っているのは、計画の規則、`// TRUSTED:` の理由、信頼境界の仕様です。GitHub Next は、Verus を知らない人でも平易なコメントで ensures を読める、と書きます。

その範囲を、キットの手順は広げます。

- README の図は、証明も見る、と書きます。
- `pdd-prove` は、注意点に書いた四種類の入力を、敵対エージェントに渡します。
- demos は、未承認の draft でも頼めば証明する、と書きます。承認は、そのとき報告の注記になりえます。
- [#770](https://github.com/githubnext/pdd-kit/issues/770)（open）は、`total >= 50` を `total > 50` に弱めても証明は通り、50 ドルの注文が課金されうる、と書きます。技能は契約を弱めるなと命じますが、弱めたかを決めるチェックは見つからなかった、と起票者が書きます。緑は、今の契約テキストについてであり、一度承認した文面が凍結されていることまでを意味しません。
- [#773](https://github.com/githubnext/pdd-kit/issues/773)（open）は、証明済みの `refund` が `//@ requires amount > 0` を持っていても、証明していない `app.post` が負の額を渡せる、と書きます。Verus の [attacking.md](https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/apps/skills/core/verus/references/attacking.md) は "nothing checks it at runtime" と書きます。`// TRUSTED:` は、ゲートが読むファイルの外の呼び出し元を覆いません。

仕様に署名したあとも、呼び出し元が証明の外にいるときは、その境界を人が見る仕事が残ります。証明テキストを初日に読める人を置く、という公式の前提は無い。失敗行をテスト失敗と分けて読む人は、ゲートを赤にする日から要ります。

## 言語と実行環境の境界

| 対象 | 公式が書く検査 | 公式が書く境界 |
| --- | --- | --- |
| Lean | Lake のターゲット。別の trust gate は無い | 言語を名指ししない新規や移行では、Lean が既定 |
| Rust | Verus | 非 ASCII の関数名ではピン留め Verus がログを書けず、NOT REFUTED になりうる、と拒否リストが書く |
| TypeScript | LemmaScript が契約付き TypeScript を Lean に訳す | 使う `lsc` はツールフォルダのピン留めだけ。PATH 上の `lsc` は無視する |
| C | Pulse / PAL | PAL が拒んだ構文は Pulse で書き直し、C に抽出して戻す |
| C# | Pulse | 検査の細目は proof-backends の C# 節。ゲート再生成は 0.0.4 の変更手順に出てくる |
| Go | Gobra。0.0.15 で追加 | 自己完結パッケージ、Go 1.24 以降、64-bit。浮動小数、interface、名前付き整数、並列代入、ループ条件の算術を拒む。`go test ./...` は別に走らせる |
| プロトコル | TLC。Apalache の NoError は `--length` までの有界検査で、CI の判定ではない、と TLA+ の技能が書く | モデルの PASS は実装の証明を兼ねない |
| 表に無い言語の例 | バックエンド無し | `pdd-kit tool backend` の例は、Python について "no backend verifies it; it stays a trusted boundary with tests" |

LemmaScript の [attacking.md](https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/apps/skills/core/lemmascript-typescript/references/attacking.md) は、ゲートとは別に次を書きます。`sorry` があると、素の `lake build` は警告のまま終了 0 になりえます。`number` を非有界の `Int` として訳すと、`9007199254740992 + 1 === a` に `\result === false` を付けて証明でき、JavaScript は true を返す、という例を載せます。配列の `===` は Lean 側が構造の等しさ、JavaScript は参照です。境界内の読みを `a[i.toNat]!` に落とすと、Lean では範囲外を読まない、という性質を定理にできない、とも書きます。

Linux の glibc は、証明器ごとにページが違います。Verus の Z3 は glibc 2.38 以降で、例は Ubuntu 24.04 以降と Debian 13 以降です。Ubuntu 22.04 と Debian 12 では動かない、と installation.md が書きます。proof-backends の Verus の節は、その二つは glibc が古い、と書きます。Gobra の Z3 に glibc 2.38 以降が要る、と書くのは installation.md です。proof-backends は Gobra について、Ubuntu 22.04 と Debian 12 を対象外とは書いていません。

SUPPORT.md は、研究プロトタイプで応答時間を固定せず、GitHub Support でも GitHub Enterprise Support でもない、と書きます。コマンドはリリースごとに変わりうる、とも書きます。任意の `GH_TOKEN` または `GITHUB_TOKEN` は、`api.github.com` へのメタデータ要求にだけ付きます。使うのは prerelease の一覧か、latest-release のリンクが使えないときです。ダウンロードには付かない、と installation.md が書きます。

## マージ条件に証明を入れるとき

現時点の読みは、緑の証明をレビュー責任の代わりにしない、です。証明の非ゼロとテストの失敗で、止める人と理由を分けます。仕様と `// TRUSTED:` と未証明の呼び出し元は、人の承認に残します。

この読みを支える公式の記述は次のとおりです。

- Proven の定義が、仕様が覆う入力と述べた仮定の下、に置かれている。
- チェックアウトの図が、単体テストの成功と、証明によるマージ停止を並べている。
- 四ラベルが、証明、例、信頼、対象外を同じ報告の中で分ける。
- 変異が通る節を、弱い仕様として戻す手順がある。
- 0.0.20 が、空の状態空間の PASS と、制約下の偽 liveness を UNCHECKED に変えた（[#807](https://github.com/githubnext/pdd-kit/issues/807) のマージ、[#809](https://github.com/githubnext/pdd-kit/issues/809) の close、[#810](https://github.com/githubnext/pdd-kit/issues/810) のマージ）。同じ CHANGELOG は、ASSUME だけを検査するモジュールはなお PASS だ、とも書きます。[#814](https://github.com/githubnext/pdd-kit/issues/814) の impl の取り違えも、CHANGELOG は 0.0.20 で、位置だけでなく中身を比べる、と書きます。

適用を狭めるものは次のとおりです。

- [#770](https://github.com/githubnext/pdd-kit/issues/770)、[#773](https://github.com/githubnext/pdd-kit/issues/773)、[#819](https://github.com/githubnext/pdd-kit/issues/819) が 2026-12-30 も open である。#819 の本文は、再現時の版を pdd-kit 0.0.17、lsc 0.6.19、Lean 4.34.0、macOS arm64 と書き、矛盾した仕様変異が NOT REFUTED にならずに生き残った、と書きます。作成は 2026-12-28 で、0.0.20 より後です。0.0.20 で同じ手順が失敗した、という記録として閉じたものではありません。
- 制約で状態を除いた safety property は、0.0.20 のあとでも PASS のまま、と CHANGELOG が書きます。
- 終了 2 と Verus の 125 と TLA+ の 125 は、反例とは別の理由で赤になります。TLA+ の 125 は、上に書いた、終了 150 または 151 のあとでシェルが選ぶ終了です。Verus の 125 は、契約が未検査のときです。#772 は、PR 上ではテスト失敗と同じ種類の失敗に見える、と書きます。
- 更新していないコミット済みゲートには、0.0.18 以降の新しい失敗条件は入りません。新しい検査なら落ちる証明が、古いゲートの CI では緑のまま残りえます。これは CHANGELOG の文言そのものではなく、その帰結です。0.0.11 は、ゲートの終了 0 だけでは `proved` を記録しない、と手順を変えています。
- [#748](https://github.com/githubnext/pdd-kit/issues/748)（open）は、自分たちの `/pdd-graph` の一部がテストだけで、証明を生き残る変異がある、と書きます。リポジトリが CI で証明ジョブを持っていても、その機能の振る舞いが証明済みとは限りません。

止める列は三つです。

| 状態 | 止める人 | 理由の書き方 |
| --- | --- | --- |
| 証明器または trust gate が 0 以外 | その単位の仕様を承認した人 | ログの行（MISSING、NOT REFUTED、UNCHECKED など）と終了コード（1、2、125）を写す。1 だけを見てテスト失敗と書かない。Verus の 125 は契約が未検査、TLA+ の 125 は終了 150 または 151 のあとでシェルが選ぶ終了で、どちらも反例とは別の文にする |
| テストが失敗 | その TRUSTED 境界を受け入れた人 | 例が落ちたか、証明の届かない境界の経験的検査が落ちたかを書く |
| 両方とも成功 | 行単位の読みを省けるのは、承認した仕様が覆う主張だけ | 仕様の文、`// TRUSTED:` の理由、証明していない呼び出し元は、人が見た記録を残す。#770、#773、#819 が開いているあいだ、緑は「承認文面の凍結」「呼び出し元も証明済み」「矛盾した変異は必ず死ぬ」を意味しない |

初日に要るのは、仕様の平易な文と信頼の理由を承認できる人です。証明器のソースを読める人を、導入の同じ日に揃える前提は、公式の「証明は機械が検査する」という設計には無い。赤にした日に要るのは、上の表の行をテスト失敗と分けて書ける人です。ツールを入れた日と、失敗行を仕分ける人を置いた日は、公式の文面でも別です。仕分ける人がいないまま緑だけをマージ条件にすると、#772 が書くとおり、理由はログの奥に残ります。

研究プロトタイプとして入れるなら、PR に二つの日付を残します。使っているタグ（現時点の安定版は 0.0.20）と、そのタグの手順で CI の検査を書き直した日です。0.0.18 以降に CHANGELOG が求めるゲート再生成と TLA+ 手順の更新は、注意点の版の表のとおりです。

導入コマンドは [installation.md](https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/docs/getting-started/installation.md) にあり、この記事は再掲しません。

逆転条件は、次の三つが同時に満たされたときです。弱めた契約を機械的に落とす検査が入り #770 が閉じる。未証明の呼び出し元をゲートが拾い #773 が閉じる。LemmaScript の refute が、証明できる反証を NOT REFUTED として落とし #819 が閉じ、その修正を再実行するか、リリースノートが再現手順の失敗を記録する。この三つが揃っても、仕様そのものが意図と違う場合の承認は人に残ります。README がその場合を、証明済みでも意図と違う動き、と書いています。

## まとめ

PDD Kit の Proven は、人が承認した仕様が覆う入力について、述べた仮定の下で証明が通った、という意味です。TLA+ の PASS はモデルの探索であり、実装の証明を兼ねません。CI の緑は、終了コード 1、2、125 や、更新していない trust gate と切り分けて読みます。

マージ条件に加えるなら、仕様の文、`// TRUSTED:` の理由、証明の外の呼び出し元を人の記録に残します。#770、#773、#819 が開いているあいだ、緑は承認文面の凍結や、呼び出し元の証明済みを意味しません。使うタグと、その手順で CI を書き直した日を PR に残します。現時点の安定版は 0.0.20 です。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- README: https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/README.md
- proof-backends: https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/packages/core/docs/proof-backends.md
- how-it-works: https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/docs/getting-started/how-it-works.md
- demos: https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/docs/getting-started/demos.md
- installation: https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/docs/getting-started/installation.md
- CHANGELOG: https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/CHANGELOG.md
- SUPPORT: https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/SUPPORT.md
- test.yml: https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/.github/workflows/test.yml
- pdd-prove: https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/apps/skills/core/pdd-prove/SKILL.md
- pdd-ship: https://github.com/githubnext/pdd-kit/blob/74543c6415e80b6c2c367ef8100eaeee650cc80d/apps/skills/core/pdd-ship/SKILL.md
- GitHub Next: https://githubnext.com/projects/pdd-kit/
- MSR ブログ: https://www.microsoft.com/en-us/research/blog/formally-verifying-agent-written-full-stack-web-apps-with-pdd-kit/
- MSR プロジェクト: https://www.microsoft.com/en-us/research/project/pdd-kit/
- 告知: https://x.com/GitHubNext/status/2133974958921617738
- ＠IT: https://atmarkit.itmedia.co.jp/ait/articles/2612/28/news033.html
- Issues: https://github.com/githubnext/pdd-kit/issues/819 https://github.com/githubnext/pdd-kit/issues/770 https://github.com/githubnext/pdd-kit/issues/773 https://github.com/githubnext/pdd-kit/issues/772 https://github.com/githubnext/pdd-kit/issues/809 https://github.com/githubnext/pdd-kit/issues/814 https://github.com/githubnext/pdd-kit/issues/748 https://github.com/githubnext/pdd-kit/issues/807 https://github.com/githubnext/pdd-kit/issues/810
