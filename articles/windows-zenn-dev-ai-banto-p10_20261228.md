---
title: "一台のWindowsで並列エージェントが同じファイルを開き止まる4場面"
emoji: "🪟"
type: "tech"
topics: ["Python", "Windows", "SQLite", "ClaudeCode"]
published: false
---

Windows 11 の 1 台で複数のコーディングエージェントが同じファイルを触ると、単体では通る手順が途中で止まります。止まる操作は、状態ファイルの置き換え、Excel の読み取り、SQLite の分割バックアップ、実行中シェルスクリプトの編集の 4 つです。この記事では、各 API が何を返し、待ちと停止ログをどこで切るかを整理します。秒数とページ数は、[AI番頭ノートの記事](https://zenn.dev/ai_banto_note/articles/f0cf06b29cbb18) に書かれた記録です。

![記事の全体像](/images/windows-zenn-dev-ai-banto-p10_20261228/overview.png)
*この記事の全体像。以下、順に解説します。*

## Windowsで同じファイルを触ると止まる4場面とは

4 場面は、並列エージェントが共有パスへ出す 4 種類の操作です。環境の記述は Windows 11、Python 3.13、SQLite 3.50、openpyxl 3.1（Excel のブックを読むライブラリ）、Git for Windows の bash です。読み手は、並列ワーカーに任せる作業の停止条件を、権限と検証に加えて、ファイルを開いたままにする時間と記録の仕方まで含めて決める人です。

| 場面 | 操作 | 記録されている停止と対処 |
|---|---|---|
| 1 | 一時ファイルを `os.replace` で状態ファイルへ置き換える | 宛先を他プログラムが読み取りで開いていると `PermissionError`（WinError 5、「アクセスが拒否されました」）。50 回まで 0.1 秒待ち、最後は例外を再送出する。読み手は `with open` で短く閉じて戻る |
| 2 | `openpyxl.load_workbook(..., read_only=True)` でセルを読んだあと、同じプロセスが `os.replace` する | `Workbook.close()` まで WinError 5 が続く |
| 3 | `Connection.backup(dst, pages=256)` で段階コピーする | コピーの途中で別接続がソースを更新すると、次の step でコピーを最初からやり直す。`pages=-1`（引数を省略したときの既定）で 1 回の step にまとめる |
| 4 | 実行中の `.sh` の先頭に行を足す | `run.sh: line 3: leep: command not found`。`leep` は `sleep` の先頭 1 文字が欠けた結果。実行を止めてから直すか、別のファイル名に書く |

```mermaid
flowchart TD
  agents["並列エージェント"] --> s1["場面1<br/>状態ファイルの置換"]
  agents --> s2["場面2<br/>ブックを読んだあとの置換"]
  agents --> s3["場面3<br/>データベースの段階コピー"]
  agents --> s4["場面4<br/>実行中スクリプトの編集"]
  s1 --> m1["os.replace<br/>MoveFileExW"]
  s2 --> m2["openpyxl<br/>read_only のハンドル"]
  s3 --> m3["sqlite3<br/>Online Backup"]
  s4 --> m4["bash<br/>ファイルから読む"]
```

場面 1 の置換は Win32 の `MoveFileExW` に落ちます。場面 2 は、その置換の前に openpyxl が同じプロセスでブックを開いたままにします。場面 3 はファイル名の置換ではなく、SQLite がページ単位でコピーします。場面 4 は、Git for Windows が供給する bash が、スクリプトファイルを読みながら実行します。

**`os.replace`** は、一時ファイルを宛先のパスへ置き換える Python の関数です。**WinError 5** は Win32 の `ERROR_ACCESS_DENIED` で、メッセージは「アクセスが拒否されました」です。**`read_only=True`** は、openpyxl がブックを遅延読み込みで開く指定です。**Online Backup** は、SQLite がページ単位でデータベースをコピーする API で、Python では `Connection.backup` が呼びます。

## 注意点

次の数は AI番頭ノートの本文にだけあり、生ログや別の公開実験は見つかっていません。独立した測定としては扱わず、著者の自己申告として読みます。

| 記録 | 読み方 |
|---|---|
| リトライ 50 回、間隔 0.1 秒。宛先を 1 秒開いた試行では、素の `os.replace` が失敗し、リトライが約 1 秒後に通った | 著者の自己申告 |
| 5,013 ページの DB。他接続が 0.02 秒ごとに書く。`pages=256` は 20 秒で残り 4,247 ページのまま打ち切り。`pages=-1` は 0.5 秒で終わり、`integrity_check` が ok。実験で渡した `backup()` の sleep は 0.05 秒 | 著者の自己申告 |
| 運用では段階バックアップが 3 時間を超え、空きディスクが減り続けた | 著者の自己申告。運用の記録と書かれている |
| Windows 11 で十以上のエージェント。Python 3.13、SQLite 3.50、openpyxl 3.1 | 著者の自己申告。同梱 SQLite が 3.50 かは未確認 |
| `run.sh: line 3: leep: command not found` | 著者の自己申告。公開 diff はない |

`pages` の既定が -1 であること、`backup()` の `sleep` 引数のライブラリ既定が 0.250 秒であることは、Python の公式の記述です。0.05 秒は実験で渡した引数であり、ライブラリ既定ではありません。5,013 ページは、1 ページあたりのバイト数である `page_size` が書かれていないので、バイト数には換算しません。

やり直す 1 回のバックアップは、宛先を新しいファイルにせず、排他で掴んだ同じファイルへ書き直します。空きディスクが減り続けるには、コピー元の肥大、残骸ファイル、ジャーナルなど、分けられていない要因が要ります。3 時間のディスク減少は、この書き直しのサイズ公式としては扱いません。

CPython 3.13.0 と 3.13.11 の `Modules/_sqlite/connection.c` では、`sqlite3_sleep` は `SQLITE_BUSY`（データベースが使用中）または `SQLITE_LOCKED`（ロックされている）のときだけです。`SQLITE_OK`（その step でページを写せた）のあいだは寝ません。ソースのコメントは、まだページが残り、エンジンが進めなかったときだけ寝る、と書いています。Python 3.13 の文書は sleep を "The number of seconds to sleep between successive attempts to back up remaining pages." と書き、このソースより広く読めます。2026-12-28 時点の現行文書は "The number of seconds to wait before retrying a backup step when the database is busy or locked." であり、CPython 3.13 のソースと揃います。記事の「写す合間の sleep は 0.05 秒」は、成功した step の間を 0.05 秒空ける、という意味には、このソースは合いません。別接続の更新でコピーが最初からやり直され、完了しない、という機構自体は、この sleep の読みとは別に、SQLite の C API リファレンス [c3ref](https://www.sqlite.org/c3ref/backup_finish.html) に残っています。

openpyxl は「3.1」とだけあります。3.1.0 から 3.1.2 では、read-only で中身のあるセルを触ったあと `close()` してもハンドルが残る不具合 [#2122](https://foss.heptapod.net/openpyxl/openpyxl/-/issues/2122) があり、3.1.3 で修正されました（close は 2024-03-13、commit `727d7d9aba91`）。openpyxl の read-only の文書は、遅延読み込みなので `close()` が要る、と書いています。`close()` の docstring は "Close workbook file if open. Only affects read-only and write-only modes." です。`close()` のあと置換できた、という記録は、3.1.3 以降、またはそのアクセスの仕方では説明がつきます。3.1 のすべてのパッチでハンドルが必ず解放される、という読みにはしません。

共有違反の番号 `ERROR_SHARING_VIOLATION` は 32 です。記事のメッセージは 5 の「アクセスが拒否されました」と一致します。[python/cpython#90161](https://github.com/python/cpython/issues/90161)（bpo-46003）は 2021-12-08 に not a bug / invalid で閉じられました。Eryk Sun の説明は、Windows の `os.replace` が `MoveFileExW(MOVEFILE_REPLACE_EXISTING)` であり、宛先を開いたままの置換は MoveFileExW では許されない、というものです。Python の `open()` は `FILE_SHARE_DELETE`（削除を共有する指定）を付けません。同じ WinError 5 は、ACL の拒否や、ウイルス対策、ファイルを短時間開いて索引する処理（インデクサ）の短い掴みでも起きます。リトライはこれらを同じ例外で待ちます。

次の 2 つの読みは、一次資料が弱めています。

- 「別接続が書けば必ず再開」を、ジャーナル方式を問わない規則として読む読み方。`journal_mode` は、変更をどう記録するかの設定です。**WAL** はその一つです。先に読み取りトランザクションを張った接続と、C API の `sqlite3_backup_step(backup, -1)` を組にしたときに、作者がスナップショット読みを認めています。スナップショット読みは、並行の書き込みでコピーを最初からやり直さず、その時点の内容だけを読むことです。引数 -1 は、残りを 1 step でコピーする指定です。Python の `backup(pages=-1)` はその step を呼ぶ側です。呼び出し前に読み取りトランザクションを張る根拠は、参照した CPython 3.13 にはありません。著者の DB が WAL かは未確認です。
- 「場面 4 は Windows の共有違反が、その場の書き換えを誘う」。Git bash の open は削除共有を含みます。

次の読みは、参照した一次資料からは支持できないので採用しません。

- 場面 1 を、Python 3.13 で解消済みの不具合として扱う
- 場面 2 を、3.1 系は最初からファイルを閉じる、として扱う
- 場面 4 を、実行前にスクリプト全体を読む bash、または git の lock ファイル、として扱う
- 5,013 ページや 0.5 秒を、公開ログのある計測として扱う

## 各APIが止める範囲

待ちが通るのは、相手がすぐハンドルを放すときだけです。自分のプロセスが掴んでいるハンドルと、SQLite の再開と、実行済みのシェル断片は、`PermissionError` の再試行では戻りません。

| 場面 | 公式側の振る舞い | 対処が届く範囲 |
|---|---|---|
| 1 | `MoveFileExW`。Python の `open` は削除共有を付けない。#90161 は不具合ではないとして閉じられた | 相手がすぐ閉じるとき、有限回の `PermissionError` 待ちが通る。上限後は再送出 |
| 2 | openpyxl は `close()` までブックのファイルを持つ。3.1.3 未満は `close()` 後も残ることがある | `close()`。自分のハンドルなのでリトライは外さない |
| 3 | 負のページ数は残りを 1 step でコピーする。別接続の更新は次の step で再開する。宛先は操作中ずっと排他。コピー元の共有ロックは各 step のあいだ | `pages=-1` は完了側。書き手はその step のあいだ待つ。再開ループは `PermissionError` ではない |
| 4 | bash はファイルからコマンドを読んで実行し、前に読んだ位置から続ける | 止めてから直す、または新しいファイル名。すでに実行した断片はリトライで戻らない |

場面 1 の `PermissionError` は、宛先を開いた Windows で観測されます。POSIX の `rename(2)` は開いたファイルの上へ置換でき、既存のファイル記述子は旧 inode を読み続けます。Python の文書が POSIX の原子性要件に合わせているのは、成功した `os.replace` の改名です。開いた宛先の置換は、Windows では `MoveFileExW` が拒みます。Python 3.13 の What's New には、既定の `open` へ `FILE_SHARE_DELETE` を足した変更が載っていません。

場面 3 の再開は、OS のファイルロックではありません。SQLite の c3ref は、ソースを外部プロセス、またはバックアップに使っている接続以外が変更すると、次の `sqlite3_backup_step` がバックアップを最初からやり直す、と書いています。同じ接続からの更新は、やり直しではなく in-place に反映します。最初の step は `SQLITE_BUSY` または `SQLITE_LOCKED` を返すことがあります。Python の `backup()` は、target と source が同一の接続オブジェクトだと `ValueError` になります（CPython 3.13.0）。`pages==0` は実装で -1 にしています。

2026-04-14、Richard Hipp は SQLite フォーラムで、WAL モードかつ先に読み取りトランザクションを張った接続に対する `sqlite3_backup_step(backup, -1)` について、"I think the backup API does what you want." と答えています。質問者の理解は、並行書き込みでリセットせず、そのスナップショットだけを読む、というものでした。この返答は、その構成への回答です。c3ref の再開の文は残っています。CPython 3.13 の `backup()` が、呼び出し前に読み取りトランザクションを自分で張る根拠は、参照した資料にはありません。作者の回答に合わせるなら、バックアップに使う接続が先にそのトランザクションを張っているかを確認します。

場面 4 の `leep` は、改行コードのずれで出る典型（コマンド名の末尾に CR が残る形）とは別の見え方です。GNU bash のマニュアルは、スクリプトファイルからコマンドを読んで実行し、その後終了する、と書きます。前に読んだ位置から続けるので、前に字が増えると後ろの行が途中から読まれます。`{ ...; }` のあと `exit` する書き方や、本体を関数に入れてから `exit` する書き方は、実行前に本体を読み終えるので、その後の編集を読み直しません。

Git bash が掴んでいるスクリプトについては、条件が弱いです。Git for Windows の bash が使う MSYS2 ランタイムの通常の open は、テープ装置以外で `FILE_SHARE_VALID_FLAGS` を渡します（[msys2-runtime の fhandler.cc](https://github.com/msys2/msys2-runtime/blob/master/winsup/cygwin/fhandler.cc)）。このフラグ集合は、Win32 では読み、書き、削除の共有です。削除共有で開いたハンドルの上では、別プロセスの置換が共有違反だけで必ず失敗する、とは言えません。`leep` が、同じファイルへのその場の書き換えで起きうる、という対応は残ります。「Windows だから置換が失敗し、エージェントはその場書き換えに落ちる」は、開いているのがこの bash である場合には主因にしません。Git for Windows は、この場面では bash の供給元として読みます。

記録されている待ちは、次の形です。最後の `os.replace` が失敗すると、その `PermissionError` が呼び出し元へ戻ります。

```python
import os
import time

def replace_state(tmp: str, dest: str) -> None:
    for _ in range(50):
        try:
            os.replace(tmp, dest)
            return
        except PermissionError:
            time.sleep(0.1)
    os.replace(tmp, dest)
```

Excel 側は、読んだ関数の中で閉じます。置換のリトライはこのハンドルを外しません。

```python
from openpyxl import load_workbook

def read_and_close(path: str) -> None:
    book = load_workbook(path, read_only=True)
    book.close()
```

完了を優先するバックアップは、既定の 1 step です。`source` と `dest` は別々の `sqlite3.Connection` です。

```python
def backup_once(source, dest) -> None:
    source.backup(dest, pages=-1)
```

## 自分の環境で確かめる条件

推奨の方向は、次の未確定があっても止まりません。パッチ番号とジャーナル方式は、場面 2 と場面 3 の手順の細部を変えます。

| 確かめること | 手順への影響 |
|---|---|
| openpyxl のパッチ番号 | 3.1.3 未満なら、`close()` のあとにもハンドルが残りうる |
| 著者 DB の `journal_mode` と `page_size` | WAL と先行読み取りの有無で、再開の起き方が変わる。ページ数はバイト数に換算しない |
| `.sh` の編集が同じファイルへの書き込みだったか、置換だったか | `leep` は先頭 1 文字欠けと整合する。どちらだったかは公開 diff がない |
| 当該の WinError 5 が共有、ACL、ウイルス対策のどれだったか | 番号はアクセス拒否と一致する。50 回の待ちは ACL の拒否も同じ秒数だけ待つ |
| 宛先を数分掴む相手に、50×0.1 秒の上限が足りるか | 1 秒の試行からは決まらない。上限で再送出し、停止ログに残す |
| Python 3.13 の同梱 SQLite が 3.50 か | 版の一致は未確認のまま、c3ref と CPython 3.13 の `backup()` を根拠にする |

## 並列を増やす前の分け方

並列数を上げる前に、共有パスを 4 種類に分けます。待ちは、エージェントがファイルの中身を誤って編集したこととは別の停止として記録します。

1. 状態ファイルは、1 人が置き換え、他が短く読みます。読み手は開いたらすぐ閉じます。置き換えは `PermissionError` を有限回だけ待ち、上限で再送出して停止ログに残します。50×0.1 秒は記事の例であり、ACL の拒否も同じ秒数だけ待ちます。無限リトライはしません。
2. Excel を `read_only=True` で開いた処理は、同じ関数で `close()` します。置換のリトライは自分のハンドルを外しません。3.1.3 未満では、`close()` 後のハンドル残存を別途見ます。
3. ライブな SQLite を段階コピーしません。完了を優先するなら `pages=-1`（既定）で 1 step にします。その step のあいだ書き手は共有ロックで待たされ、Python の `sqlite3.connect` の timeout 既定 5.0 秒を超えると `OperationalError` になりえます。書き手を止めたくないなら、書き込みを止める区間を決めるか、先に読み取りトランザクションを張った同じ接続で `backup(pages=-1)` を呼ぶ構成が、作者の回答（WAL と `sqlite3_backup_step(backup, -1)`）と合うかを、自分の接続の張り方で確認します。完了しない実行は、SQLITE の再開として記録します。
4. 実行中のシェルスクリプトは編集しません。新しいファイル名に書くか、プロセスを止めてから同じ名前を直します。

エージェントごとのコピーは、1 と 2 の「同じパスを同時に開く」衝突を外します。3 のライブな DB と 4 の実行中ファイルは、コピーだけでは止まりません。

macOS のワーカーへ Windows のリトライだけを移植すると、場面 1 の症状は別の形になります。置換は成功し、開いたままの読み手は旧 inode を読みます。場面 3 の再開は OS をまたぎます。場面 4 は、同じファイルをその場で書き換えたときに macOS の bash でも起きえます。パスを原子的に置換したときは、実行中のシェルが旧 inode を読み続けます。

## 推奨が逆になるとき

次の条件では、上の待ちと記録の形を変えます。

- 読み手が `FILE_SHARE_DELETE` で開き、かつ置換 API が開いた宛先の置換を許すなら、場面 1 の `PermissionError` は出ません。Python の既定 `open` はこの共有を付けません（#90161、3.13 の What's New に変更なし）。
- バックアップと同じ接続がソースを更新するなら、c3ref どおり再開ではなく in-place 更新です。
- WAL で先に読み取りトランザクションを張り、その同じ接続で `sqlite3_backup_step(backup, -1)` に相当する `backup(pages=-1)` を呼ぶなら、2026-04-14 の作者回答の範囲ではスナップショット読みが成り立ちます。
- シェルが実行前に本体を読み終える書き方（ブレースグループのあと `exit`、関数のあと `exit`）なら、その後の編集は実行に乗りません。
- POSIX で状態ファイルを原子的に置換するなら、開いた読み手は旧内容を見続けます。待ちの記録は `PermissionError` ではなく、古い読み取りになります。

## まとめ

Windows では、開いた宛先への `os.replace` は `MoveFileExW` が拒み、WinError 5 になります。Excel の read-only は `close()` まで同じプロセスが掴み、SQLite の段階バックアップは別接続の更新で最初からやり直し、実行中の bash は読んだ位置の後ろをずらして読みます。並列を増やす前に、この 4 種類を分け、有限の待ちと、戻らない停止の記録を別に残します。

この記事が少しでも参考になった、あるいは改善点などがあれば、ぜひリアクションやコメント、SNSでのシェアをいただけると励みになります！

## 参考リンク

- [AI番頭ノート「AI エージェントを並べて動かすと止まる、ファイルの書き換え 4 つの場面（Windows）」](https://zenn.dev/ai_banto_note/articles/f0cf06b29cbb18)
- [SQLite backup](https://www.sqlite.org/c3ref/backup_finish.html)
- [Richard Hipp の返答（2026-04-14）](https://www.sqlite.org/forum/info/0580e3fe6ebfce79)
- [Python sqlite3（3.13 の sleep 文）](https://docs.python.org/3.13/library/sqlite3.html)
- [Python sqlite3（2026-12-28 時点の現行）](https://docs.python.org/3/library/sqlite3.html)
- [CPython 3.13.0 Modules/_sqlite/connection.c](https://github.com/python/cpython/blob/v3.13.0/Modules/_sqlite/connection.c)
- [python/cpython#90161](https://github.com/python/cpython/issues/90161)
- [openpyxl #2122](https://foss.heptapod.net/openpyxl/openpyxl/-/issues/2122)
- [Moving and Replacing Files](https://learn.microsoft.com/en-us/windows/win32/fileio/moving-and-replacing-files)
- [bash Shell Scripts](https://www.gnu.org/software/bash/manual/html_node/Shell-Scripts.html)
- [MSYS2 open の共有フラグ](https://github.com/msys2/msys2-runtime/blob/master/winsup/cygwin/fhandler.cc)
