---
title: "エージェント記憶の訂正は当時の入力と訂正後の値を分けて残す"
emoji: "📒"
type: "tech"
topics: ["SQLite", "Python", "Database"]
published: false
---

予測を訂正したあと、最新の1行だけが残っていると、3月4日に記録していた件数も、その実行へ渡した文も、同じ行からは読めなくなります。本稿では、対象期間に適用する値、その版を記録した時点、実行へ渡した文字列を、別の行として残す形を説明します。読み終えると、今の値の更新で足りるか、対象期間を足すか、渡した文を残すかを、問いの種類で選べます。題材は AtoposDB が公開した SQLite の学習用サンプルです。数値は架空で、製品内部の実装説明そのものではありません。

![記事の全体像](/images/zenn-dev-atopos-ai-memory-p9_20261207/overview.png)
*この記事の全体像。以下、順に解説します。*

## エージェント記憶の訂正とは

エージェントへ渡した値をあとから訂正するとき、単一の最新値テーブルを `UPDATE` すると、訂正後はそのテーブルだけでは「3月4日に何を記録していたか」を復元できません。残す単位を、主張の版、記録の時点、渡した文の三つに分けます。

valid time は、その主張をモデル化した現実のどの期間に適用するかです。サンプルでは `valid_from` 以上、`valid_to` 未満の半開区間です。開始日は含み、終了日は含みません。system time は、データベースがその版をいつ記録したかです。このサンプルの system time は、SQLite の時計ではなく、教材アプリが割り当てる連番のコミット番号です。Git のコミットではありません。壁時計とは、コミット番号ではなく、現実の暦の日時です。その記録日時は、別テーブル `recorded_commits` の `recorded_at` に置きます。

主張の版は `assertions` に置きます。対象期間は `valid_from` と `valid_to`、記録区間は `system_from` 以上 `system_to` 未満です。`system_to` が NULL の行は、まだ閉じていない現在の版です。実行へ渡した文は `run_inputs` に、実行 ID、版 ID、文字列として残します。模擬の受信は、同じプロセスの中でその文字列を受け取り、同じ文字列を行へ書きます。

```mermaid
flowchart TD
  commits["recorded_commits<br/>コミット番号と記録日時"]
  assertions["assertions<br/>対象期間と値と記録区間"]
  inputs["run_inputs<br/>実行IDと渡した文"]
  view["問い合わせ<br/>対象日とコミット番号で版を1件"]
  commits --> assertions
  assertions --> view
  assertions --> inputs
```

架空の流れは次のとおりです。3月4日に、2026年6月の予測 50,000 件をコミット 1、版 `forecast-v1` として記録します。対象期間は `2026-06-01` 以上、`2026-07-01` 未満です。3月5日の実行 `run-before-correction` は、その版から作った文を `run_inputs` に残します。3月18日に同じ6月の予測を 5,000 件へ訂正し、コミット 2 で版 `forecast-v2` を開きます。古い版の `system_to` は 2 にします。3月19日の実行 `run-after-correction` は、新しい文を別の実行 ID で残します。

6月15日への問い合わせは、コミット 1 から見ると 50,000 件、コミット 2 から見ると 5,000 件です。4月15日は対象期間の外なので、訂正後のコミット 2 から見ても行はありません。同じ対象日に複数行が当たると、問い合わせは例外にします。

教材は、起こった変更を上書きせずに足していく記録、監査用のログ、データベース自身の履歴機能でも、ある記録時点の値を残せる、と書いています。渡した文は、その履歴の版だけでは足りません。

次のスクリプトは、その分離をメモリ上の SQLite で再現します。`subject` は、どの予測かを区別する名前です。サンプルでは `launch-a` です。先頭の `PRAGMA foreign_keys = ON` は、その接続で外部キーを有効にする準備であり、valid time や system time の条件ではありません。`lookup` の条件は、対象日が valid time の半開区間に入り、かつコミット番号が system time の半開区間に入る行だけを返します。

```python
import sqlite3


def connect():
    con = sqlite3.connect(":memory:")
    con.execute("PRAGMA foreign_keys = ON")
    con.executescript(
        """
        CREATE TABLE recorded_commits (
          commit_no INTEGER PRIMARY KEY,
          recorded_at TEXT NOT NULL
        );
        CREATE TABLE assertions (
          version_id TEXT PRIMARY KEY,
          subject TEXT NOT NULL,
          value INTEGER NOT NULL,
          valid_from TEXT NOT NULL,
          valid_to TEXT NOT NULL,
          system_from INTEGER NOT NULL REFERENCES recorded_commits(commit_no),
          system_to INTEGER REFERENCES recorded_commits(commit_no),
          CHECK (valid_from < valid_to)
        );
        CREATE TABLE run_inputs (
          run_id TEXT PRIMARY KEY,
          version_id TEXT NOT NULL REFERENCES assertions(version_id),
          delivered_text TEXT NOT NULL
        );
        """
    )
    return con


def open_commit(con, commit_no, recorded_at):
    con.execute(
        "INSERT INTO recorded_commits (commit_no, recorded_at) VALUES (?, ?)",
        (commit_no, recorded_at),
    )


def record_assertion(con, version_id, subject, value, valid_from, valid_to, system_from):
    con.execute(
        """
        INSERT INTO assertions (
          version_id, subject, value, valid_from, valid_to, system_from, system_to
        ) VALUES (?, ?, ?, ?, ?, ?, NULL)
        """,
        (version_id, subject, value, valid_from, valid_to, system_from),
    )


def close_assertion(con, version_id, system_to):
    con.execute(
        "UPDATE assertions SET system_to = ? WHERE version_id = ?",
        (system_to, version_id),
    )


def deliver(con, run_id, version_id, text):
    """同じプロセス内で文字列を受け取り、同じ文字列を行へ書く。"""
    received = text
    con.execute(
        "INSERT INTO run_inputs (run_id, version_id, delivered_text) VALUES (?, ?, ?)",
        (run_id, version_id, received),
    )
    return received


def lookup(con, subject, day, as_of_commit):
    rows = con.execute(
        """
        SELECT version_id, value
        FROM assertions
        WHERE subject = ?
          AND valid_from <= ?
          AND ? < valid_to
          AND system_from <= ?
          AND (system_to IS NULL OR ? < system_to)
        """,
        (subject, day, day, as_of_commit, as_of_commit),
    ).fetchall()
    if len(rows) > 1:
        raise RuntimeError("overlapping assertions")
    return rows[0] if rows else None


def main():
    con = connect()
    open_commit(con, 1, "2026-03-04")
    record_assertion(
        con, "forecast-v1", "launch-a", 50000, "2026-06-01", "2026-07-01", 1
    )
    before = "Launch A forecast: 50,000 orders (source version: forecast-v1)"
    deliver(con, "run-before-correction", "forecast-v1", before)

    open_commit(con, 2, "2026-03-18")
    close_assertion(con, "forecast-v1", 2)
    record_assertion(
        con, "forecast-v2", "launch-a", 5000, "2026-06-01", "2026-07-01", 2
    )
    after = "Launch A forecast: 5,000 orders (source version: forecast-v2)"
    deliver(con, "run-after-correction", "forecast-v2", after)

    assert lookup(con, "launch-a", "2026-06-15", 1) == ("forecast-v1", 50000)
    assert lookup(con, "launch-a", "2026-06-15", 2) == ("forecast-v2", 5000)
    assert lookup(con, "launch-a", "2026-04-15", 2) is None
    assert lookup(con, "launch-a", "2026-06-01", 2) == ("forecast-v2", 5000)
    assert lookup(con, "launch-a", "2026-06-30", 2) == ("forecast-v2", 5000)
    assert lookup(con, "launch-a", "2026-07-01", 2) is None
    texts = dict(con.execute("SELECT run_id, delivered_text FROM run_inputs"))
    assert texts["run-before-correction"] == before
    assert texts["run-after-correction"] == after


if __name__ == "__main__":
    main()
```

2026-12-07 に Python 3.14.6、SQLite 3.51.0 で、この `assert` は通りました。教材記事が確認環境として書くのは Python 3.13.5、SQLite 3.46.1 です。同日の SQLite リリースノートの最新見出しは、SQLite Release 3.54.1 On 2026-10-16 です。本稿の実行は、教材の確認環境でも、その最新リリースでもありません。

## 注意点

教材が確かめているのは、単一プロセスのメモリ DB 上で、上の `assert` が通ることです。`deliver` は同一プロセス内の関数です。プロセスの外の受け手が、その文字列を受け取った証拠にはなりません。対象期間と、system time の記録区間（`system_from` 以上 `system_to` 未満。以下、記録期間）の両方を持つ記録を、二時点と呼びます。本番の二時点データベース、同時の訂正、改ざんへの耐性、権限、出力の再現は、教材が別途必要だとしている範囲です。

用語集（Jensen と Dyreson 編、1998年2月版）の transaction time は、データベースが生成し、過去の transaction time は変更できない、としています。原文は "The transaction time of a database fact is the time when the fact is current in the database and may be retrieved." です。続く説明は "Transaction times may be implemented using transaction commit times, and are system-generated and -supplied." と "Also, as it is impossible to change the past, (past) transaction times cannot be changed." です。サンプルのコミット番号はアプリが割り当てる模擬であり、この定義そのものではありません。`recorded_at` は、用語集の user-defined time に近い属性です。用語集は user-defined time を "an uninterpreted attribute domain of date and time" と書きます。データベースが対象期間や記録区間としては扱わない、利用者の日時の列です。valid time の原文は "The valid time of a fact is the time when the fact is true in the modeled reality." です。

SQL:2011 の説明（Kulkarni と Michels、SIGMOD Record 2012年9月、41巻3号）では、period は半開区間（closed-open）です。原文は "a period represents all times starting from and including the start time, continuing to but excluding the end time." です。transaction time は、エンジンが履歴行を持つ system-versioned table の期間名 `SYSTEM_TIME` です。valid time は、利用者が入れる対象期間である application-time period です。application-time の重なりを禁じる構文が `WITHOUT OVERLAPS` です。system-versioned table の履歴は、利用者が書き換えられないことが監査上の保証として書かれています。教材は、この保証をアプリの `UPDATE` で再現していません。

XTDB の公式文書は、system time の版を "T1 ≤ time < T3" と書きます。T1 は版の開始、T3 は版の終了です。現在行の system to は null です。教材の WHERE 句はこの半開区間と同じ形です。XTDB は問い合わせの既定を、system time はいま知っている最善、valid time は現在時点としています。`FOR SYSTEM_TIME AS OF` は、指定した記録時点の行を返す問い合わせです。訂正を見ない当時の記録は、この側です。

SQL Server のシステムバージョン表は、`PERIOD FOR SYSTEM_TIME` の開始列の例を `ValidFrom` と呼びます。Microsoft Learn（ページの日付は 2026-08-18）は、この列にトランザクション開始時刻をエンジンが入れる、と説明しています。これは教材の valid time（主張の対象期間）とは別の軸です。列名が validity を連想しても、入っているのは記録の開始時刻です。

`CHECK (valid_from < valid_to)` は文字列比較です。同じ確認（Python 3.14.6、SQLite 3.51.0）で、`'2026-10-01'` と `'2026-9-01'` の組は CHECK を通過しました。`'2026-10-01' < '2026-9-01'` が真になるためです。教材本体の日付はゼロ埋めの `YYYY-MM-DD` なので、掲載された `assert` の範囲では、この辞書順のずれは現れません。ゼロ埋めを外した月、時刻付きの文字列、桁の違う日付は、時系列と辞書順が一致しません。SQLite には日付専用の storage class が無く、日付は TEXT、REAL、INTEGER のいずれかとして保存されます。

`system_to` と `delivered_text` は、後から `UPDATE` できます。閉じた境界や、渡した文の旧値は、その行の上に残りません。重複した半開区間は INSERT では止まらず、`lookup` が複数行を見たときに例外になります。外部キーは SQLite では接続ごとに既定で無効です。公式文書は、既定では無効なので接続ごとに有効化する、と書いています。教材は `PRAGMA foreign_keys = ON` をその接続で実行しています。2026-12-07 の確認では、新しい接続の既定は 0 でした。トランザクションを開いたあとで同じ `PRAGMA` を実行しても読み戻しは 0 のままで、孤立した外部キーは拒否されませんでした。有効化するなら、その接続の最初の書き込みより前です。

James Henderson（XTDB、2023-08-08）は "Most of the time, most people don’t need most of the power of bitemporality." と書いています。ここでいう bitemporality は、上で定義した二時点です。同じ文章には "90% of the time, this is what XTDB applications look like." ともあります。これは測定値ではなく、著者の記述です。今の値だけが問いなら、教材自身も上書きで足りる場合があると書いています。

SQLite は、同時に書ける書き込みトランザクションを一つに限ります。書き込みが重なると、結果コード `SQLITE_BUSY` が返ります。この単一ライターは、二時点の区間が重なることや、失われた `system_to` の更新を防ぐ仕組みではありません。

教材記事は、権限を取り消したあとの要約とキャッシュを 2026-12-02 公開の別稿へ、履歴に対応した比較の問いも同日の別稿へ案内しています。本稿はその二つを扱いません。

## どの問いには、どの記録が要るか

残す記録は、問いの形で決まります。三つを常に同時に採用する義務は、教材からも一次資料からも出てきません。

| 問い | サンプルでの答え | 足りる最小の形 |
|---|---|---|
| 今採用する値は何か | コミット 2 から見た 6月15日は 5,000 件 | 最新行の更新 |
| ある記録時点で、ある対象日に何を記録していたか | コミット 1 から見た 6月15日は 50,000 件。4月15日は対象外 | 記録時点の履歴。対象日が記録日と違うなら、対象期間の列が追加で要る |
| その実行に渡した文は何か | `run-before-correction` の文は 50,000 を含む | 実行 ID に結び付いた配送記録。履歴上に版があるだけでは足りない |

したがって、50,000 という古いセルを失わないことだけなら、システムバージョン表か追記ログで足ります。6月という対象期間と、3月という記録日を別の問いにするなら valid time が要ります。実行へ渡した文を説明するなら、第三の記録が要ります。

SQL:2011 の period と、XTDB の半開区間は、教材の境界（6月1日を含み、7月1日を含まない）と矛盾しません。教材のコードは、訂正後も訂正前の配送文を別行で残します。最新値 5,000 で、昔の入力行を上書きしません。

今の値だけが必要なら、上書きで足ります。これは教材の冒頭と、Henderson の記述が同じ方向を向いています。古いセルの復元だけなら、valid time は必須ではありません。`SYSTEM_TIME` だけ、または追記ログで、記録時点の行は説明できます。

## 渡した文字列は、出力の再現とは別です

`run_inputs` が示すのは、アプリケーションが模擬関数へその文字列を渡し、同じ文字列を行へ書いた、という記録です。エージェントが理解したこと、信じたこと、回答の原因に使ったことまでは分かりません。教材は、かつて渡した入力と、同じ出力を再現できることは別だ、とも書いています。

再実行の入口で、当時の入力を渡すのか、今の値を渡すのかを指定できるのは、この配送記録があるからです。同じ出力が返ることは、この記録の完了条件に入りません。同じ文字列を再び渡しても、出力が同じになるとは限りません。出力まで固定することは、配送した文字列を残すこととは別の完了条件です。文字列以外の実行条件を、どこまで同じ行に残すかは、教材が未解決として残しています。

## 記憶税とは測るものが違う

He ほか「Memory Tax: Dissecting the Net Value of Agent Memory」（arXiv:2610.34073、提出 2026-10-25）の要旨は、長期エージェントの記憶を作る純価値が、生の履歴を直接検索するより高いかを問題にします。純価値は、記憶が新たに正せる分と、生の検索なら正せるのに記憶だと外す分に分かれます。後者が記憶税です。要旨が測っているのは、整理と取り出しが回答をどう変えるかです。

教材が測っているのは、訂正のあとで「当時何を渡したか」と「今の正しい値」を別の問いにできるかです。想起が素の検索に勝つかは、この `assert` に含まれません。記憶税の数値を、二時点を採る理由にも、採らない理由にも使いません。

隣にあるのは、どちらも「記憶を加工すると、生の履歴が持っていたものが落ちる」という注意です。落ちるものが違います。記憶税では、検索で当たった根拠が落ちます。最新値だけに更新すると、過去の実行へ渡した入力が落ちます。その入力を別行に残すと、落ちません。論文中の temporal anchoring は、会話の相対表現を日付へ直す処理であり、ここでいう valid time ではありません。

## 先に足す順序

過去の実行へ渡した入力と、今採用する値の両方を残すときは、片方の更新で他方を消しません。二つは別レコードにします。今の値だけが問いなら、最新行の更新で足ります。再実行の入口では、当時の入力を渡すのか、今の値を渡すのかを、呼び出し側が指定します。

実装を教材の先へ進めるときは、次の順で足します。

1. 今の値だけが問いなら、二時点にしません。
2. 古いセルの復元が問いなら、追記ログか、エンジンが閉じる system time を先に置きます。アプリが `system_to` を上書きする形は、用語集が拒む「過去の transaction time の変更」に近づきます。
3. 対象期間と記録日が違う問いがあるときだけ、valid time を足します。日付はゼロ埋め文字列の大小に頼らず、整数にします。日付専用の型を持つデータベースでは、その型を使います。重なりは読み取り時の例外より前に、書き込み時へ置きます。
4. 実行の説明が問いなら、配送した文字列を不変の行として残します。同じ出力の再現とは別の完了条件にします。
5. 同時の訂正は、この教材の外で、コミット番号の単一の割り当てと、失われた更新の検出を設計します。

サンプルの外に残る決定は、次のとおりです。複数の書き手が同時に同じ版を閉じるとき、コミット番号の権威をどこに置くか。相反する出典が同じ対象期間に重なるとき、例外で止めるか、出典を併記するか、採用規則で一つに決めるか。配送記録を文字列だけにするか、文字列以外の実行条件まで同じ行に置くか。古い記録を、今の権限が無い相手へ返さない制御をどこで行うか。教材は、同時の訂正を範囲外とし、重なりは読み取り時の例外までとしています。

採用しない方がよい読み方は、すべての訂正を二時点にすること、SQL Server の `ValidFrom` を対象期間と読むこと、この教材を同時実行や同一出力の保証と読むこと、記憶税の精度差をこの記録方式の評価と読むことです。

## まとめ

訂正のあとで説明したい問いは、三つに分かれます。今採用する値、ある記録時点である対象日に何を記録していたか、その実行へ渡した文は何か。最初の問いだけなら最新行の更新で足ります。対象期間と記録日が違うなら valid time を足します。実行へ渡した文を残すなら、履歴の版とは別の行にします。再実行では、当時の入力と今の値のどちらを渡すかを呼び出し側が指定します。サンプルが保証しているのは、単一プロセスのメモリ DB で、ゼロ埋め日付の `assert` が通ることまでです。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [AIメモリの訂正を設計する：SQLiteで「当時の記録」と「訂正後の記録」を分ける](https://zenn.dev/atopos/articles/ai-memory-temporal-corrections)（AtoposDB、Zenn、公開 2026-12-07）
- [Time in XTDB](https://docs.xtdb.com/about/time-in-xtdb.html)（system time と valid time の半開区間）
- [But bitemporality always introduces complexity!](https://xtdb.com/blog/but-bitemporality-always-introduces-complexity)（James Henderson、2023-08-08）
- [Temporal features in SQL:2011](https://sigmodrecord.org/publications/sigmodRecord/1209/pdfs/07.industry.kulkarni.pdf)（Kulkarni と Michels、SIGMOD Record 41巻3号、2012-09）
- [The Consensus Glossary of Temporal Database Concepts — February 1998 Version](https://www2.cs.arizona.edu/~rts/pubs/LNCS1399.pdf)（Jensen と Dyreson 編、LNCS 1399）
- [SQLite: Transaction](https://www.sqlite.org/lang_transaction.html)（単一ライター。ページ表示の更新 2026-02-18）
- [SQLite: Foreign Key Support](https://www.sqlite.org/foreignkeys.html)（外部キーは接続ごとに有効化する）
- [SQLite Release 3.54.1 On 2026-10-16](https://www.sqlite.org/releaselog/3_54_1.html)
- [Temporal tables](https://learn.microsoft.com/en-us/sql/relational-databases/tables/temporal/overview?view=sql-server-ver17)（Microsoft Learn、`ms.date` は 2026-08-18）
- [Memory Tax: Dissecting the Net Value of Agent Memory](https://arxiv.org/abs/2610.34073)（He ほか、arXiv:2610.34073、提出 2026-10-25）
