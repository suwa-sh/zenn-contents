---
title: "仕様を揃えたあとに残る理解負債を説明し返しで検査する"
emoji: "📘"
type: "tech"
topics: ["AI", "ADR", "Architecture", "Documentation"]
published: false
---

2027年1月1日、Zenn の bur（表示名 au-aii）はアイデア記事「[AI時代の理解負債 — DIKUWモデルで考える開発の引き継ぎ](https://zenn.dev/bur/articles/ai-understanding-debt-dikuw)」を公開しました。記事は、コードを書く速度と、新しいメンバーやエージェントが設計意図を理解する速度を分けて扱います。

この記事では、その記事が挙げる文書のセット、落ちやすい文脈、Ackoff の区別、ADR に残す項目を、公開されている文書の型に当てます。読み終えると、居なかった人がリポジトリだけで何を言えれば引き継ぎとするかの検査が分かります。外す条件も、末尾に置きます。

公開された記事はアイデア記事であり、理解の速度、手戻り、負債の大きさの測定値は含みません。Zenn API の `published_at` は 2027-01-01T19:47:30.848+09:00、`article_type` は idea、`body_letters_count` は 1273 です（2027年1月2日取得）。

![記事の全体像](/images/zenn-dev-bur-ai-understanding-p7_20270102/overview.png)
*この記事の全体像。以下、順に解説します。*

## 理解負債とは

**理解負債**は、設計を選んだ理由が残らず、その不足が将来の手戻りにつながる状態を、bur の記事が呼ぶ名前です。記事の **DIKUW** は、R. L. Ackoff の Data、Information、Knowledge、Understanding、Wisdom の5段です。

記事は、仕様駆動のプロジェクトで少なくとも3セットの文書を整えたいと書きます。3セットが共有できると書く範囲は、何を作るかと、どう開発を進めるかです。

| 文書 | 記事が書く役割 |
|---|---|
| README.md | プロジェクトの概要、目的、入口 |
| CLAUDE.md / AGENTS.md | AI エージェント向けの開発の文脈とルール |
| requirements.md / design.md / tasks.md | 要件、設計、実装タスク |

記事が文脈と呼ぶ、落ちやすい中身は次の3つです。

- なぜその設計を選んだか
- 何を試して失敗したか
- なぜ代替案を採用しなかったか

**ADR**（Architecture Decision Record）は、アーキテクチャ上重要な決定を短い文書として残す記録です。記事は、すべての会話を残すのではなく、重要な決定について次の4項目を ADR に残すと書きます。

- 背景
- 採用理由
- 却下理由
- 優先順位

記事内の対応は、**Knowledge** を「どうするか」、**Understanding** を「なぜそうするか」、**Wisdom** を「何を優先して判断するか」とします。図のキャプションは、次のとおりです。

> Ackoff（1989）の5階層をソフトウェア開発に当てはめた独自の整理。図の幅は情報量を示さない。

参考文献は1件です。R. L. Ackoff (1989). From Data to Wisdom. Journal of Applied Systems Analysis, 16, 3–9。

設計の結論だけが残ると、却下済みの選択肢を、新しいメンバーやエージェントが再提案しうると、記事は書きます。

```mermaid
flowchart TD
  sets["少なくとも3セット"] --> readme["README.md<br/>概要、目的、入口"]
  sets --> agent["CLAUDE.md / AGENTS.md<br/>エージェント向けの文脈とルール"]
  sets --> spec["requirements.md<br/>design.md、tasks.md"]
  readme --> share["共有できる範囲<br/>何を作るか、どう進めるか"]
  agent --> share
  spec --> share
  share --> gap["落ちやすい文脈"]
  gap --> why["なぜその設計を選んだか"]
  gap --> tried["何を試して失敗したか"]
  gap --> rejected["なぜ代替案を<br/>採用しなかったか"]
  dikuw["開発へ当てはめた<br/>Ackoff の区別"] --> know["Knowledge<br/>どうするか"]
  dikuw --> und["Understanding<br/>なぜそうするか"]
  dikuw --> wis["Wisdom<br/>何を優先して判断するか"]
  adr["重要な決定の ADR"] --> bg["背景"]
  adr --> adopt["採用理由"]
  adr --> rej["却下理由"]
  adr --> pri["優先順位"]
```

図は、記事が共有できると書く範囲と、その外に置いた文脈と、DIKUW の対応と、ADR の4項目です。

## Ackoff の再録が分けるもの

ここで使う Ackoff の文は、[faculty.ung.edu の DataWisdom.pdf](https://faculty.ung.edu/kmelton/Documents/DataWisdom.pdf) に書いてある範囲です。脚注は Ackoff, R. L. (1999) *Ackoff's Best*, John Wiley & Sons, pp. 170–172 を指します。

再録では、Data は対象と事象の性質を表す記号です。Information は、有用さのために加工した data です。Information は記述であり、who、what、when、where、how many に答えます。Knowledge は指示であり、how-to に答えます。Understanding は説明であり、why に答えます。

Information、knowledge、understanding が増やすのは効率です。効果は増やしません。Wisdom は価値を扱い、判断の行使です。行為の価値の判断は判断者から独立しません。二人の判断者が一致することは滅多にありません。計算機で information、knowledge、understanding を生成する仕組みは作れます。そのような仕組みで wisdom を生成することはできない、と結びます。

## 文書の型が持つ欄

記事の3セットは、出所の違う文書を、著者の希望として束ねたものです。記事本文は、次の二つの名前を書いていません。Kiro の公式ドキュメントは、requirements.md、design.md、tasks.md を生成すると書きます。GitHub Spec Kit の計画コマンドは、spec、plan、tasks などを生成します。

### Kiro の spec

Kiro の spec は、各 spec が `.kiro/specs/<名前>/` に requirements.md（不具合修正では bugfix.md）、design.md、tasks.md を生成します（[Specs](https://kiro.dev/docs/specs/)、ページの更新表示は 2026年12月15日）。

requirements-first は、公式がその design の手順に付けた名前です。その design の中身として公式が挙げるのは、アーキテクチャ、シーケンス図、データモデルとインターフェース、技術スタック、エラー処理、テスト戦略です（[Requirements-first](https://kiro.dev/docs/specs/feature-specs/requirements-first.md)、更新表示は 2026年11月15日）。この列挙は、その手順の design に限ります。人の役割には、タスクの優先度を調整することが含まれます。

要求の形として公式が示す EARS は、WHEN と THE SYSTEM SHALL で、条件と振る舞いを書く書き方です。「なぜこの機能が必要か」は、人が入れるときの案内です。生成物の必須の節ではありません。却下した代替案は、公式が挙げる生成項目の必須見出しには入っていません。

### GitHub Spec Kit

GitHub Spec Kit の計画コマンドが生成し、参照する名前は、記事の3番目のセットとは違います。spec、plan、tasks に加え、research.md、data-model.md、quickstart.md、contracts/ があります。

2027年1月2日時点の [plan コマンド](https://raw.githubusercontent.com/github/spec-kit/main/templates/commands/plan.md) は、文脈の読み込み先を `FEATURE_SPEC` と `/memory/constitution.md` と書きます。`FEATURE_SPEC` は、その機能の仕様を指す読み込み先の名前です。`/memory/constitution.md` は、同じコマンドが文脈として読む憲章ファイルのパスです。このパスに `.specify/` は付きません。同じ plan コマンドのファイルで `.specify/` が付くのは、`.specify/extensions.yml` です。

Phase 0 は、Technical Context に残った未決を research.md にまとめます。テンプレートはこの未決を NEEDS CLARIFICATION と呼びます。対象は、その未決、依存、統合です。形は次のとおりです。

| 見出し | 書くこと |
|---|---|
| Decision | 何を選んだか |
| Rationale | なぜ選んだか |
| Alternatives considered | 他に何を検討したか |

この節が残すのは、技術文脈の未決を解消した記録です。失敗した試作の全履歴を却下理由つきで残す要件は、同じ節にはありません。

[plan テンプレート](https://raw.githubusercontent.com/github/spec-kit/main/templates/plan-template.md) の Complexity Tracking には、列 “Simpler Alternative Rejected Because” があります。注記は “Fill ONLY if Constitution Check has violations that must be justified” です。憲章チェック（テンプレートの語は Constitution Check）に違反し、その違反を正当化するときだけ、この列を埋めます。

### Kiro の steering

Kiro の steering は、記事が名指しした3セットの外にある補足の文書です。product.md はその一つです。公式（[Steering](https://kiro.dev/docs/steering/)、更新表示は 2026年12月21日）は、product.md について、技術的決定の背後にある why を Kiro が理解する助けになると書きます。ベストプラクティスには、次の文があります。

> Include Context - Explain why decisions were made, not just what the standards are.

自分が書いた常時読み込みファイルは、1ファイルが 40,000 文字を超えるとき、または合計が 100,000 文字を超えるときに警告します。対象は、Kiro の IDE と、VS Code 向けです。Kiro の CLI V3 も、同じ文字数で警告します。組織から配られる steering など、公式がこの文字数から外すと書くものもあります。

### README とエージェント向けファイル

[agents.md](https://agents.md/) は、README を人向けの入口とします。AGENTS.md は、エージェントへの追加の文脈（ビルド、テスト、慣習）です。例に、却下理由の必須節はありません。

Claude Code のメモリ文書（[Memory](https://code.claude.com/docs/en/memory)）は、CLAUDE.md を、セッションごとに読む指示と規則として扱います。1ファイルあたり 200 行未満を目標にします。長いファイルはコンテキストを消費し、遵守が下がります。二つの指示が矛盾すると、Claude はどちらかを任意に選ぶことがあります。200K のコンテキスト窓では、1ファイル 40,000 文字から警告が始まります。

プロジェクトの CLAUDE.md に、アーキテクチャ上の決定を含めてよい、という案内もあります。公式が短い常時ファイルとして指定している、という範囲で読みます。

### Nygard と MADR

Michael Nygard の 2011年11月15日の記事（[Documenting Architecture Decisions](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions)）の節は、Title、Context、Decision、Status、Consequences です。Context は、決定を押している事情を、良い悪いを付けずに書きます。どちらが勝つかの順位は、この節の必須ではありません。Decision は “We will …” で書きます。長さは1ページから2ページです。大きな文書は更新されず、誰も読まない、と書きます。対象は、アーキテクチャ上重要な決定です。

2011年8月上旬からの利用で、入れ替わる6人から10人の開発者が、文脈の程度を評価した、という自己報告があります。これは、彼らが意図を説明できた試験の結果ではありません。ページには CC0 の表示があります。CC0 は、著作権を保持しないという印です。

MADR は、ADR のテンプレートの一つです。2027年1月2日時点の develop ブランチのテンプレート（[adr-template.md](https://raw.githubusercontent.com/adr/madr/develop/template/adr-template.md)）では、骨格が3つです。Context and Problem Statement、Considered Options、Decision Outcome です。Decision Outcome の文は “We chose option X, because …” です。

Decision Drivers、選択肢ごとの却下理由、Consequences、Confirmation、Pros and Cons、More Information は、テンプレートが削除してよいと書きます。却下理由の例文は “We rejected option …, because …” です。注記は “Feel free to remove” です。

Confirmation は、実装が決定に沿うかを見る適合確認です。テンプレートが例に挙げる手段は、人のレビューと、実装が決定に沿うかの確認です。決定の場に居なかった人が意図を説明する検査ではありません。

### 項目ごとの所在

| 記事の項目 | 3セットの必須欄 | 隣接する公式ファイル | ADR の型 |
|---|---|---|---|
| なぜその設計か | Kiro の design.md の生成一覧は、作るものと進め方が中心です。AGENTS.md の例は、ビルド、テスト、慣習です | Spec Kit の research.md は、技術文脈の未決に Rationale を求めます。Kiro steering の product.md は why を案内します | Nygard の Decision は “We will …” です。because の節はありません。MADR の Decision Outcome は because を本文に含みます |
| 何を試して失敗したか | 生成一覧が必須にするのは、要件、設計、タスクの中身です。失敗の全履歴を置く欄は、その一覧に入っていません | research.md の Alternatives considered は、検討したものの一覧です。失敗の全履歴ではありません | 採択されなかった決定は、Nygard が対象にする「アーキテクチャ上重要な、採った決定」の外に残りえます |
| なぜ代替案を採らなかったか | 生成一覧が必須にするのは、要件、設計、タスクの中身です。却下理由の欄は、その一覧に入っていません | Complexity Tracking の却下列は、憲章違反を正当化するときだけ埋めます | MADR の却下行は “Feel free to remove” です |
| 優先順位 | Kiro が人の役割に書くのは、タスクの優先度の調整です。制約が衝突したときの勝敗ではありません | steering の why は、順位の表ではありません | Nygard の Context は、良い悪いを付けない事情です。順位の必須欄ではありません。MADR の Decision Drivers は任意の箇条書きで、順位づけを必須にしていません |

## 注意点

理解負債は、記事の中の呼び方です。速度、手戻り、負債の大きさを測る数値は、記事にありません。この言葉から、測定済みの負債量は読めません。

図のキャプションが書くとおり、DIKUW の図はソフトウェア開発への独自の当てはめです。棒の幅は情報量を示しません。この棒グラフは bur の記事の図です。この記事の図は、主張の範囲を示すフローチャートです。記事の Knowledge、Understanding、Wisdom の対応は、再録の how-to、why、価値判断に沿います。優先順位を「理解が渡った」と同じ段に置くと、再録が分ける効率（理解まで）と効果（価値判断）が、一段に重なります。

Ackoff の文は、省略記号を含む2ページの再録 PDF の範囲です。Journal of Applied Systems Analysis, 16, 3–9 の誌面は、この記事の根拠に含めていません。

「少なくとも3セット」は、記事の希望です。Kiro や Spec Kit の公式が、この3セットを必須の一式としているわけではありません。3番目のファイル名は Kiro の spec に近く、GitHub Spec Kit の spec、plan、tasks とは一致しません。

知識が蒸発するという現象を、bur の記事が発見したとは書きません。プレプリント arXiv:2604.27333v1 は、knowledge vaporization を、Jansen and Bosch (2005) が最初に述べた、埋め込まれたアーキテクチャ知識の喪失だと要約しています。2005年の論文の本文は、この記事の根拠に含めていません。ここでの扱いは、プレプリントの要約という二次情報です。

Spec Kit についてこの記事が使う根拠は、plan コマンドが research.md に求める Decision、Rationale、Alternatives considered と、plan テンプレートの Complexity Tracking の注記です。constitution テンプレートが rationale をどの文面で求めるかは、含めていません。

履歴を分ける理由は、常時ファイルへ矛盾した指示を混ぜないことと、Nygard の長さの助言に置きます。

### テンプレート比較の読み方

[arXiv:2604.27333v1](https://arxiv.org/html/2604.27333v1)（2026年4月30日のプレプリント。Fernando Nogueira、Nabson Silva、Tayana Conte、Federal University of Amazonas）は、ADR テンプレートを採点して比べました。論文中の方法名は DESMET Feature Analysis です。会議の採録としては扱いません。

読み方は先に置きます。専門家の合成点は MADR の方が高く、学生の中央値は Nygard の方が高い、と論文は報告します。向きが逆です。この差は、理解が後継者へ移った証拠にはしません。

専門家（主著者2人）の合成点 Overall Score は、MADR が 0.900、Nygard が 0.868 です（Table 3）。重みは、構造理解 0.15、効率と使いやすさ 0.50、採用可能性 0.35 です。構造理解は、記入者が Decision、Context、Consequences を識別できるかです。効率と使いやすさと、採用可能性は、論文の重みの名前です。この二つで合成点の 0.85 を占めます。

続く実験の参加者は、ソフトウェア工学の学部生 n=33 です。従属変数は、同じ Overall Score です。中央値は、Nygard がおよそ 0.8、MADR がおよそ 0.7 です。およそ、は論文の語です。論文は、二つのテンプレートの合成点に差がある、と報告します。Wilcoxon の符号順位検定は W=84.0、p=0.002 です。効果の大きさ Cliff の δ は 0.6364、95% 信頼区間は [0.2842, 0.7011] です。

構造理解の点は、1、0.5、0 です。著者は、学生であるため、経験のある産業の実務者へ直接一般化しにくい、と書きます。Falessi et al. 2018 は、現実的な課題なら学生が代理になりうる先行研究として、論文が引く文献です。

この実験が測っているのは、記入者がテンプレートの節を識別でき、合成点がどう動くかです。却下理由を足すと、理解が後継者へ移るかは測っていません。どちらか一方だけを、「短い方が理解を渡す」の証拠にはしません。

### 一社の自己実験の読み方

TechDoctor のブログ（2026年8月5日、著者 筧、[エントリ](https://techblog.technology-doctor.com/entry/2026/08/05/073000)）は、一社の自己実験です。社内で ADR を持つリポジトリは8つです。ADR は合計119本で、ほとんどがこの1年に書かれました。実験素材は、実リポジトリ3つ、ADR 70本、仕様に関する質問7つです。

条件は3つです。ADR をそのまま渡す。索引も含める。後継に置き換えた印を機械的に除く対照です。ブログの語では、この印を supersede と呼びます。この記事が読む結果は、印を除いた対照と、ステータスが食い違う同一ペアです。索引を足した条件の結果は、ここには書きません。

Claude の4モデル（fable-5、Opus 4.8、Sonnet 5、Haiku 4.5）は、各条件2試行と追試で合計175試行です。このうち上位モデルは、fable-5、Opus 4.8、Sonnet 5 です。Haiku 4.5 は含みません。Codex は gpt-5.4 と gpt-5.4-mini で、試行数を減らした 50 試行です。採点は、正解を知る筆者による非盲検です。実行と採点に Claude Code を使っています。

明示的に廃止済みの仕様を現行として答えた試行は、Claude の175試行でゼロでした。印を除いた対照でも、fable-5 は誤答しませんでした。著者は、後継本文の「なぜやめたか」、ファイル名の連番、後続の参照を手がかりにした、と書きます。Codex も、廃止済みを現行と答えた回答はゼロです。減点12件は、すべて同一の ADR ペアでした。印を除いた対照を正解できたのは、Claude の上位モデルだけです。Codex の2モデルは、この対照では正解できませんでした。

Claude の減点13件も、すべて同一ペアです。旧 ADR が Accepted のままです。新しい方は実装済みなのに Proposed のままです。関連 ADR が、旧を置き換え元として示していませんでした。Haiku はステータスを信じて、旧を現行と答えました。上位モデルは、更新漏れを警告することがありました。

著者は、試行は小規模、Codex は試行数を減らした実験、撤回理由を書く文化のリポジトリなので他では結果が変わりうる、と書きます。「エージェントは古い Accepted を決して現行と読まない」には一般化しません。この実験から読めるのは、次の2点です。ステータスの不一致が、この実験での Claude の減点の出どころだったこと。印が無いときに、「なぜやめたか」の本文が上位モデルの手がかりになった、という著者の観察です。

「ADR を増やしても引き継ぎが良くならなかった」という前後比較は、この記事の根拠には含めていません。文書を増やすと引き継ぎが悪化する、という証拠としても使いません。

## 仕様を共有しても理解までは渡るか

再録は、understanding を why の説明、wisdom を価値判断と分けます。bur の記事が仕様の共有に置いているのは、何を作るかと、どう進めるかです。why の説明は、その共有の外です。この範囲で、記事の「仕様を共有しても理解までは渡らない」は成立します。優先順位（価値）は、「理解が渡らない」と同じ段には置きません。検査の3点目は、書かれた勝敗を言えるかを見ます。価値判断が共有されたことの証明ではありません。計算機が information、knowledge、understanding を生成でき、wisdom は生成できない、という再録の結びは、この成立とは別の文です。

記事の3セットに対応する公式の必須欄は、what と how が中心です。why の一切片は、記事が名指しした3セットの外に既にあります。Spec Kit の research.md と、Kiro の steering です。

したがって、負債の中身は「どの仕様形式も why を聞かない」ではありません。記事の3セットの必須欄と、説明できるかの検査は、別です。

Nygard の標準節に、却下理由の節と優先順位の節はありません。記事の4項目を、Nygard の標準節だけで満たしたことにはなりません。

ファイルがあることは、別の人が意図を説明できることとは別の条件です。3セット、research.md、steering、Nygard または MADR を並べても、必須欄の完了条件は次の文ではありません。「会話に居ない読み手が、採った案と捨てた理由を言える」。

## 会話に居なかった人に3点を言わせる

検査の対象は、アーキテクチャ上重要な決定を1件に限ります。完了条件は、その会話に居ない人、またはチャット履歴を持たないエージェントが、リポジトリの文書だけから次の3点を言えることです。

1. 採った案
2. 検討した代替を1つと、それが負けた理由
3. 書いた制約が二つ衝突するとき、どちらが勝つか

言えなければ、ファイルが揃っていても、その決定の引き継ぎは未了です。

この3点は、再録における understanding の作業的な代理です。書かれた why を、説明し直せるかを見ます。wisdom（価値判断が共有されたこと）の証明にはしません。再録は、二人の判断者が一致することは滅多にない、と書きます。

文の復唱を、新しい案件で意図を使えることと同じだとは扱いません。説明し返しができても新しい案件では意図を使えない、という偽陽性を測った研究は、この記事の根拠に含めていません。

## 現行の意図と失敗の履歴を分ける

残す文は短くします。Nygard は、1ページから2ページを勧めます。

現行の意図と、失敗した試行の履歴は、ファイルを分けます。現行の意図に置くのは、採った案、because、勝つ制約です。履歴を、常時の規則として読ませません。

矛盾する指示があると、Claude はどちらかを任意に選ぶことがあります。すべての会話を、CLAUDE.md や Kiro の常時 steering に流し込みません。CLAUDE.md は、1ファイル 200 行未満が目標です。Kiro の常時ファイルは、1ファイル 40,000 文字、合計 100,000 文字で警告します。

MADR の任意欄は、記事の4項目のうち採用理由と却下理由を、Nygard より多く書けます。欄があることは、理解が移った測定にはなっていません。MADR の却下行を使うとき、次の2つを効果の根拠にしません。テンプレートが、その行を任意だと書いていること。学生実験の合成点では、短い Nygard の方が高かったこと。

## まとめ

仕様の3セットが共有する範囲は、何を作るかと、どう進めるかです。なぜ選んだか、何を試して失敗したか、なぜ代替を採らなかったかは、その必須欄の外に残りやすいです。

検査は、重要な決定を1件選ぶことです。会話に居ない読み手が、採った案、負けた代替とその理由、衝突する制約のどちらが勝つかを、リポジトリだけで言えるかを見ます。言えなければ、その決定の引き継ぎは未了です。

現行の意図と失敗の履歴は分けます。履歴は、常時の規則にしません。テンプレートの欄が増えることと、理解が移ったことは、別です。

逆転条件は2つです。説明し返しの偽陽性を測った研究が、復唱できても新しい案件では意図を使えない、と示すなら、検査項目に「新しい案件へ適用する」を足します。前後比較が、この3点を言えることと引き継ぎ成果が無関係だと示すなら、検査を完了条件から外します。

自分の決定記録に、採った案、負けた代替とその理由、勝つ制約を、1段落で書きます。Nygard の標準節には、その段落を入れる欄がありません。標準節とは別に、短い記録として残します。ツールの導入や、ADR の一括変換は、この記事の手順に含めません。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- bur（au-aii）「AI時代の理解負債 — DIKUWモデルで考える開発の引き継ぎ」Zenn. 2027-01-01. https://zenn.dev/bur/articles/ai-understanding-debt-dikuw
- Ackoff, R. L. 再録抜粋 “From Data to Wisdom”. 脚注は *Ackoff's Best* (1999), pp. 170–172. https://faculty.ung.edu/kmelton/Documents/DataWisdom.pdf
- Kiro Docs. Specs. 更新表示 2026-12-15. https://kiro.dev/docs/specs/
- Kiro Docs. Requirements-first. 更新表示 2026-11-15. https://kiro.dev/docs/specs/feature-specs/requirements-first.md
- Kiro Docs. Steering. 更新表示 December 21, 2026. https://kiro.dev/docs/steering/
- GitHub Spec Kit. `templates/commands/plan.md`（2027-01-02 時点）. https://raw.githubusercontent.com/github/spec-kit/main/templates/commands/plan.md
- GitHub Spec Kit. `templates/plan-template.md`（2027-01-02 時点）. https://raw.githubusercontent.com/github/spec-kit/main/templates/plan-template.md
- agents.md. https://agents.md/
- Claude Code Docs. Memory. https://code.claude.com/docs/en/memory
- Nygard, M. “Documenting Architecture Decisions”. 2011-11-15. https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions
- MADR. `template/adr-template.md` on develop（2027-01-02 時点）. https://raw.githubusercontent.com/adr/madr/develop/template/adr-template.md
- Nogueira, F., Silva, N., Conte, T. “One Size Fits All? An Empirical Comparison of ADR Templates regarding Comprehension, Usability, and Ease of Adoption.” arXiv:2604.27333v1. 2026-04-30. https://arxiv.org/html/2604.27333v1
- 筧「AIはsupersede済みADRに惑わされるのか。175試行で確かめて運用ルールを決めた」TechDoctor開発者Blog. 2026-08-05. https://techblog.technology-doctor.com/entry/2026/08/05/073000
