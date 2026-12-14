# ActivityWatch は区間をどう記録し、保存し、集計しているか

調査日は 2026-12-14。区間（アプリ、窓、URL、離席などの開始と終了）を長期に残す層を設計するために、ActivityWatch のソースを読んだ。

読んだリポジトリと rev は次の表のとおりで、`incoming/REVISIONS.tsv` にも記録した。読んだファイルの写しは `incoming/activitywatch/<リポジトリ>/` 以下に同じ相対パスで置いた。本文の根拠は `<リポジトリ>/<パス>:<行>` の形で書き、`incoming/activitywatch/` を省く。同じ節で一度フルパスを書いたファイルは、以後ファイル名だけで指す（`datastore.rs`、`afk.py` など）。`awatcher` の写しだけは `incoming/awatcher/` にあるので、`incoming/` から書く。

| リポジトリ | rev | 読んだ範囲 |
|---|---|---|
| `ActivityWatch/aw-server-rust` | `ca5c5669` | `aw-models` の `event.rs` と `bucket.rs`。`aw-transform/src/` の全ファイル（`split_url.rs` と `merge_subwatcher_fields.rs` は冒頭の説明だけ）。`aw-datastore` の `datastore.rs`（スキーマ、挿入、ハートビート、読み出し）と `worker.rs`（コミットの条件）。`aw-query` の `functions.rs` と `datatype.rs` の該当箇所。`aw-server/src/endpoints/bucket.rs` のハートビート。`aw-sync` の README、`sync.rs` の主要な関数とコメント、`v2/` の構造体 |
| `ActivityWatch/aw-core` | `cec453ae` | `aw_transform/heartbeats.py`、`aw_transform/flood.py`、`aw_datastore/storages/peewee.py` のモデルと範囲検索 |
| `ActivityWatch/aw-server` | `79e1f274` | `aw_server/api.py` の `heartbeat` だけ |
| `ActivityWatch/aw-client` | `e58068fa` | `aw_client/client.py` の `heartbeat` と `config.py` の既定値 |
| `ActivityWatch/aw-watcher-afk` | `19d6ba4d` | `afk.py`、`config.py`、`unix.py` |
| `ActivityWatch/aw-watcher-window` | `b14928cc` | `main.py` のループと `config.py` の既定値 |
| `ActivityWatch/aw-watcher-window-wayland` | `e86fbfca` | `src/main.rs`、`src/idle.rs` |
| `ActivityWatch/aw-watcher-web` | `e3a788bc` | `src/background/heartbeat.ts`、`client.ts` のバケット ID、`config.ts` |
| `ActivityWatch/aw-webui` | `f536ac39` | `src/queries.ts` の 1〜1040 行、`src/util/classes.ts` の 1〜140 行 |
| `ActivityWatch/aw-android` | `f5accb25` | `parser/SessionParser.kt`、`data/SessionModels.kt`、`watcher/SessionEventWatcher.kt`、`watcher/UsageStatsWatcher.kt`、`watcher/ScreenStateWatcher.kt` と `ScreenStateSpans.kt` の冒頭の説明 |
| `2e3s/awatcher` | `6e3aeee8` | 既存の写しの `report_client.rs` と `config/defaults.rs` の該当行だけ。要約は `2023-2e3s.md` にある |

読んでいない範囲は次のとおりである。

- `aw-server-rust` の `query_cache.rs`、`recovery.rs`、`legacy_import.rs`、`export.rs`、`aw-sync` の `dedupe.rs`、`android.rs`、`staging.rs`、`status.rs`、2 階層の配置を使う `sync_run` の経路。
- `aw-core` の変換のうち `heartbeats.py` と `flood.py` 以外。Rust 版と行単位で突き合わせたのは、この 2 つだけである。
- エディタの watcher のソース。`app.editor.activity` の欄は公式ドキュメントの記述による。
- `aw-client-js`。標準のクエリは `aw-webui` の `queries.ts` にあったので、そちらを読んだ。
- Issue は、コードのコメントが参照していたものと、GitHub の検索で題名が該当したものだけを見た。本文まで読んだのは `aw-core#194`、`aw-server-rust#926`、`activitywatch#854`、`aw-watcher-afk#26` の 4 件（いずれも冒頭の 1500 文字）で、ほかは題名と状態だけである。

実行していないことは次のとおりである。ActivityWatch のビルド、起動、クエリの実行は一切していない。以下の挙動の記述は、すべてソースの読解による。ソースから導いたが動かして確かめていない挙動には「推論」と書く。

## 結論

- 区間は「開始時刻、長さ、状態（任意の JSON）」の 1 行で表される。区間の同一性は ID ではなく「同じバケットの最新のイベントと `data` が完全に一致するか」で決まる。
- watcher は開始と終了を送らない。「いまの状態」を繰り返し送り、サーバーが最新のイベントを伸ばす。伸ばす条件は、`data` の一致、時刻の順序、「最新のイベントの終了 + `pulsetime`」以内の 3 つである。比べる相手は最新の 1 件だけなので、順序が前後した送信は重複や重なりとして残る。
- 保存時には、重なりも隙間も直さない。直すのは読むときで、`flood` が 5 秒以下の隙間を埋め、重なりは後から始まったイベントを優先して切る。離席の除外も読むときに行い、窓のバケットと離席のバケットの積を取る。
- 保存は SQLite の 1 テーブルで、開始と終了をナノ秒の整数で持つ。古いイベントを消す処理は、読んだ範囲に存在しない。長いイベントは分割せずに 1 行で持ち、範囲検索は重なりの条件で引いてから問い合わせの範囲に切り詰める。
- 端末をまたぐ統合は「端末ごとに自分のファイルだけを書く」規則で衝突を避けている。取り込んだバケットは `<元の ID>-synced-from-<ホスト名>` という別のバケットになり、混ぜるのはクエリの `union_no_overlap` で、先に並べた端末が勝つ。
- Android 版は、UsageStats のイベントを「前面は常に 1 つ」の状態機械で区間に変え、開いたままの区間を同じ開始時刻で送り直してサーバーに伸ばさせる。
- 長さ 0 のイベントは「瞬間の目印」と「まだ伸びていない区間」の両方に使われている。この二義性が原因の不具合の報告が、2026 年に複数閉じられている。

## 分かったこと

### 1. バケットとイベントの欄

イベントの欄は 4 つである（`aw-server-rust/aw-models/src/event.rs:13-31`）。

| 欄 | 型 | 内容 |
|---|---|---|
| `id` | 整数または無し | サーバーが保存時に振る。全バケットで通しの番号である（`aw-server-rust/aw-datastore/src/datastore.rs:982-985`） |
| `timestamp` | UTC の RFC 3339 | 区間の開始 |
| `duration` | 秒の浮動小数。省くと 0 | 区間の長さ。精度はナノ秒まで |
| `data` | JSON オブジェクト | 状態。形はバケットの `type` で決まる |

バケットの欄は次のとおりである（`aw-server-rust/aw-models/src/bucket.rs:13-38`）。

| 欄 | 内容 |
|---|---|
| `id` | バケットの名前。慣例は `<watcher 名>_<ホスト名>` |
| `type` | イベントの `data` の形を示す文字列 |
| `client` | 書き込んだプログラムの名前 |
| `hostname` | 収集した端末のホスト名 |
| `created` | 作成時刻 |
| `data` | 任意の JSON。同期の出どころ（`$aw.sync.origin`）もここに入る |
| `metadata.start`、`metadata.end` | 最初のイベントの開始と、最後のイベントの終了。サーバーが計算する |

標準の watcher が `data` に入れる欄は次のとおりである。

| `type` | バケット ID | `data` の欄 | 根拠 |
|---|---|---|---|
| `currentwindow` | `aw-watcher-window_<ホスト名>` | `app`、`title`。macOS の JXA 経路では `url` と `incognito` も付くとコメントにある | `aw-watcher-window/aw_watcher_window/lib.py:19,25,75`、`main.py:189` |
| `afkstatus` | `aw-watcher-afk_<ホスト名>` | `status`（`"afk"` か `"not-afk"`） | `aw-watcher-afk/aw_watcher_afk/afk.py:52-60,70` |
| `web.tab.current` | `aw-watcher-web-<ブラウザ名>_<ホスト名>` | `url`、`title`、`audible`、`incognito`、`tabCount`。設定したときだけ `profile`、`tab_group`、`tab_group_color` | `aw-watcher-web/src/background/heartbeat.ts:89-107`、`client.ts:30,116-124` |
| `app.editor.activity` | 未確認 | `file`、`project`、`language` | `docs/buckets-and-events.rst:75-86`（ドキュメントのみ） |
| `currentwindow`（Android） | `aw-watcher-android` | `app`（表示名）、`package`、`classname` | `aw-android/.../data/SessionModels.kt:23-31`、`watcher/SessionEventWatcher.kt:16,124` |
| `os.lockscreen.unlocks` | `aw-watcher-android-unlock` | 空。長さ 0 のイベント | `watcher/SessionEventWatcher.kt:17,160-163` |
| `os.screen.state` | `aw-watcher-android-screen` | `screen`（`interactive` か `non-interactive`）、`keyguard`（`shown` か `hidden`） | `watcher/ScreenStateWatcher.kt:20-29` |

時刻は UTC だけを保存し、UTC オフセットは捨てている（`docs/buckets-and-events.rst:41`）。

### 2. ハートビートが区間を伸ばす規則

ハートビートは、watcher が「いまの状態」を 1 件のイベントとして送る API である。サーバーは、そのバケットの最新のイベント（開始時刻が最も新しい 1 件）とだけ比べ、条件を満たせば最新のイベントを伸ばし、満たさなければ新しい行を挿入する。

| 項目 | Rust（`aw-transform/src/heartbeat.rs`） | Python（`aw-core/aw_transform/heartbeats.py`） |
|---|---|---|
| `data` の一致 | `heartbeat.data != last_event.data` なら結合しない（14-17 行）。JSON オブジェクト全体の比較である | `last_event.data == heartbeat.data`（33 行） |
| 順序 | ハートビートの開始が最新のイベントの開始より前なら結合しない（25-28 行） | 同じ（39 行） |
| 窓 | ハートビートの開始が「最新のイベントの終了 + `pulsetime`」より後なら結合しない（23-32 行） | 同じ（35-40 行） |
| 結合後の開始 | 最新のイベントの開始のまま（34-38 行） | 同じ |
| 結合後の長さ | 2 つの終了の遅いほうから開始を引く（40-46 行） | `max(元の長さ, ハートビートの開始 − 元の開始 + ハートビートの長さ)`（44-53 行） |
| 比べる相手 | メモリ上のキャッシュ、無ければ `get_events(limit=1)`（`aw-datastore/src/datastore.rs:1193-1211`）。並びは `starttime DESC`（同 1318 行） | 同じ構成（`aw-server/aw_server/api.py:605-611`） |
| 結合したとき | 最新のイベントの行を ID で `UPDATE` する（`datastore.rs:1134-1180,1212-1224`） | ID があれば ID で置き換える（`api.py:635-639`） |
| 結合しないとき | 新しい行を `INSERT` する（`datastore.rs:1225-1231`） | 同じ |

サーバーの入口は `POST /<bucket_id>/heartbeat?pulsetime=<秒>` で、負や非有限の `pulsetime` と、負の `duration` を拒否する（`aw-server-rust/aw-server/src/endpoints/bucket.rs:213-244`）。

`data` の一致は全キーの比較なので、状態と無関係に変わる値を `data` に入れると区間が切れる。`aw-watcher-web` は開いているタブの数（`tabCount`）を `data` に入れているので、タブを開閉するたびに区間が切れるはずである（推論。`heartbeat.ts:95` と `heartbeat.rs:14` から）。

Python のクライアントは、送る前に同じ規則で手元でも結合する。結合できている間は送らずに持ち、結合済みの長さが `commit_interval`（既定 10 秒）以上になったときと、結合できなかったときに送る（`aw-client/aw_client/client.py:378-417`、`config.py:36`）。

各 watcher の間隔と `pulsetime` は次のとおりである。

| watcher | 送る契機 | `pulsetime` | 根拠 |
|---|---|---|---|
| `aw-watcher-window` | 1.0 秒ごとのポーリング | `max(poll × 1.5, poll + 1)`。既定で 2.0 秒 | `main.py:31-40,439-448`、`config.py:16` |
| `aw-watcher-afk` | 5 秒ごとのポーリング | `timeout + poll`。既定で 185 秒 | `afk.py:62`、`config.py:8-9` |
| `aw-watcher-window-wayland` | Wayland のイベントの到着時と、5 秒ごとのタイマー | 窓と離席のどちらも 6 秒 | `src/main.rs:98,107-108,178-181,216-256` |
| `awatcher` | 窓は 1 秒ごと、アイドルは 5 秒ごと | 窓は `poll + 1`、アイドルは `timeout + poll`（185 秒） | `incoming/awatcher/watchers/src/report_client.rs:90,140`、`config/defaults.rs:1-9` |
| `aw-watcher-web` | タブの切り替え、URL か題名の変化、60 秒ごとのアラーム | 80 秒 | `heartbeat.ts:108-128,189-240`、`config.ts:6` |
| `aw-android`（セッション方式） | 1 時間ごとのアラームほか（ほかの契機は未確認） | 0 | `UsageStatsWatcher.kt:141`、`RustInterface.kt:333-337` |

`aw-watcher-window` の `pulsetime` が「間隔 + 1 秒」から変わった理由は、5 秒間隔では OS のスケジューリングの揺れ（約 0.75 秒）が 1 秒の余裕を約 10% の頻度で超え、タイムラインに欠けが出たからだとコメントにある（`main.py:31-40`。`activitywatch#1177`）。

`aw-watcher-window` と `aw-watcher-web` は、状態が変わったときの扱いが違う。`aw-watcher-window` は新しい状態を送るだけなので、前の区間は最後のポーリングの時刻で終わり、次の区間との間に最大 1 周期の隙間が残る（推論。`main.py:430-446`）。`aw-watcher-web` と `aw-watcher-window-wayland` は、新しい状態を送る直前に前の状態をもう一度送り、前の区間を変化の時刻まで伸ばす（`heartbeat.ts:108-120`、`src/main.rs:222-225`）。

除外したアプリを挟んだ後の最初のハートビートは `pulsetime` を 0 にして送る。除外した時間が前のアプリの区間に含まれるのを防ぐためである（`aw-watcher-window/aw_watcher_window/main.py:289-294,433-439`）。

### 3. 離席の判定

`aw-watcher-afk`（Python）は、最後の入力からの経過秒を 5 秒ごとに調べ、180 秒以上なら離席とする（`config.py:8-9`、`afk.py:142-144`）。離席と在席の境目は、判定した時刻ではなく最後の入力の時刻に置く。

- 離席になったとき: `not-afk` を最後の入力の時刻に送って在席の区間を閉じ、その 1 ミリ秒後を開始とする `afk` を「現在 − 最後の入力」の長さで送る（`afk.py:152-160`）。
- 在席に戻ったとき: `afk` を新しい入力の時刻に送って離席の区間を閉じ、その 1 ミリ秒後に `not-afk` を送る（`afk.py:124-140`）。
- 変化がないとき: 在席なら `not-afk` を最後の入力の時刻で送る。離席なら、離席の開始 + 1 ミリ秒を開始として現在までの長さで送る（`afk.py:162-180`）。

1 ミリ秒ずらす理由は、サーバーが比べる相手を「開始時刻が最も新しい 1 件」で選ぶからである（`afk.py:139,159` のコメント）。画面ロックも離席として扱う分岐があるが、Linux の `is_screen_locked` は未実装で常に偽を返す（`unix.py:111-113`）。

Linux（X11）の経過秒は、pynput のリスナーが入力を受けた時刻と壁時計の現在時刻の差である（`unix.py:79-96`）。X サーバーの再起動などでリスナーが止まると作り直し、最後の入力を現在時刻に戻す（`unix.py:37-77`）。

`aw-watcher-window-wayland` は、`ext-idle-notify-v1`（無ければ KDE の idle プロトコル）に 120 秒のタイムアウトを登録し、`Idled` と `Resumed` の通知で状態を切り替える（`src/main.rs:145-160`、`src/idle.rs:103-133`）。タイムアウトの 120 秒はソースに直接書かれており、設定の項目は読んだ範囲にない。

Wayland 版の境目の置き方は Python 版と違う（`src/idle.rs:38-68`）。

- 在席の間は、`not-afk` を「現在 − 120 秒」（状態の開始より前にはしない）の時刻で、長さ 0 で送る。在席の区間の終わりは、常に現在より 120 秒遅れる。
- 離席の間は、`afk` を現在時刻で送る。離席の区間は、通知が届いた時刻（最後の入力の約 120 秒後）から始まる。

したがって、Wayland 版では最後の入力から約 120 秒の間がどちらの区間にも入らず、在席に戻ってから 120 秒の間は `not-afk` の区間の長さが 0 のままになるはずである（推論。動かして確かめていない）。

`awatcher` は `aw-watcher-afk` の Python 実装を書き直したもので、判定は 180 秒、送信は 5 秒ごとである（`2023-2e3s.md`、`incoming/awatcher/watchers/src/config/defaults.rs:1-6`）。

### 4. 保存の形と保持

`aw-server-rust` の SQLite のスキーマは 3 テーブルである（`aw-datastore/src/datastore.rs:141-297`。スキーマのバージョンは 6）。

| テーブル | 列 |
|---|---|
| `buckets` | `id`（整数の主キー）、`name`（一意。バケット ID の文字列）、`type`、`client`、`hostname`、`created`、`data`（JSON の文字列） |
| `events` | `id`（整数の主キー）、`bucketrow`（`buckets.id` への外部キー）、`starttime`、`endtime`（どちらもエポックからのナノ秒の整数）、`data`（JSON の文字列） |
| `key_value` | `key`、`value`、`last_modified`。設定の保存に使う |

`events` の索引は 2 つである。v5 で単一列の索引 3 つを捨てて作り直している（`datastore.rs:255-297`）。

| 索引 | 列 | 用途 |
|---|---|---|
| `events_bucketrow_starttime_endtime_index` | `(bucketrow, starttime DESC, endtime)` | 既定。新しい順の走査と `LIMIT` |
| `events_bucketrow_endtime_starttime_index` | `(bucketrow, endtime, starttime DESC)` | 問い合わせの開始がバケットの終わりに近いとき（`datastore.rs:299-331`） |

保存できる時刻は 1677 年から 2262 年までで、範囲外のイベントは拒否する（`datastore.rs:368-383`）。

書き込みは 1 つのトランザクションにためてからコミットする。コミットの条件は、15 秒の経過、未コミットのイベントが 100 件を超えたこと、強制コミットの要求、終了のいずれかである（`aw-datastore/src/worker.rs:31-33,587-591`）。ジャーナルは WAL、`synchronous` は `FULL` である（`worker.rs:431-438`）。経過時間は `CLOCK_BOOTTIME` で測るので、サスペンド中の時間も数える（`worker.rs:35-38`）。

古いイベントを消す処理は見つからなかった。`aw-datastore/src` と `aw-server/src` を `retention`、`prune`、`vacuum`、`expire`、`older than` で検索して 0 件だった。イベントを消す経路は、ID を指定した削除とバケットごとの削除だけで（`datastore.rs:881-893,1024-1060`）、時刻の範囲で消す関数は TODO のコメントとして残っている（`datastore.rs:1097`）。

長いイベントは分割せずに 1 行で持つ。ハートビートの結合に長さの上限はなく、オーバーフローだけを調べる（`aw-transform/src/heartbeat.rs:46-58`）。範囲検索は `endtime >= 問い合わせの開始 AND starttime <= 問い合わせの終了` で引き、返すときにイベントの両端を問い合わせの範囲に切り詰める（`datastore.rs:1314-1319,438-468`）。したがって、日をまたぐ区間は、問い合わせるたびにその範囲の分だけが返る。

Python 版（peewee）は列の持ち方が違う。`eventmodel` は `timestamp`（日時）、`duration`（10 進数）、`datastr` を持ち、索引は `(bucket_id, timestamp)` の 1 つである（`aw-core/aw_datastore/storages/peewee.py:84-86,138-146`）。終了時刻の列が無いので、範囲検索は「イベントは 24 時間を超えない」と仮定して開始時刻を絞っている（`peewee.py:532-541`）。24 時間を超えるイベントが範囲検索から漏れるという報告（`aw-core#194`）は、調査日の時点で未解決である。

保存の前に、サーバー側のプライバシーフィルターを通す。規則は、バケット ID の接頭辞、対象の欄、正規表現、動作（イベントごと捨てるか、欄を置き換えるか）からなる（`aw-datastore/src/privacy_filter.rs:9-37`、`worker.rs:756-772`）。

### 5. 集計の関数と、標準のクエリの流れ

集計は、サーバーに送る小さな言語のクエリで行う。クエリは保存されたイベントを変えず、読むたびに計算する。Rust 版に登録されている関数は `aw-query/src/functions.rs:14-123` にある。区間に関わるものは次のとおりである。

| 関数 | すること | 根拠（`aw-server-rust/aw-transform/src/`） |
|---|---|---|
| `query_bucket` | 問い合わせの範囲と重なるイベントを、範囲に切り詰めて返す。新しい順 | `aw-query/src/functions.rs:149-`、`datastore.rs:1314-1319` |
| `flood` | 短い隙間を埋め、同じ `data` の近いイベントをまとめ、重なりを解消する。規則は下の表 | `flood.rs:42-169` |
| `filter_period_intersect` | 第 1 引数の各イベントを、第 2 引数のイベントと重なる部分だけに切る。1 つのイベントが複数の断片になることがある。負の長さのイベントは両方から捨てる | `filter_period.rs:22-103` |
| `filter_keyvals`、`exclude_keyvals`、`filter_keyvals_regex` | `data` の指定のキーが、値の一覧か正規表現に合うイベントを残す（または捨てる） | `filter_keyvals.rs:15-77` |
| `merge_events_by_keys` | 指定のキーの値が同じイベントを、隣り合っているかに関係なく 1 件にまとめ、長さを合計する。開始時刻と `data` は最初の 1 件のものが残る。キーを欠くイベントは捨てる | `merge.rs:5-78` |
| `chunk_events_by_key` | 指定のキーの値が同じで、連続しているイベントだけをまとめる。非推奨で、削除の予定とある | `chunk.rs:5-56` |
| `union_no_overlap` | 2 つの列を合わせる。重なる部分は第 1 引数を残し、第 2 引数のイベントを切るか捨てる | `union_no_overlap.rs:5-91` |
| `period_union` | 2 つの列の時間の和を、重なりのない列として返す。`data` はすべて空にする | `period_union.rs:5-56` |
| `categorize`、`tag` | 規則に合うカテゴリを `data` の `$category` に、タグを `$tags` に書く | `classify.rs:238-258,321-349` |
| `split_url_events` | `url` から `$protocol`、`$domain`、`$path`、`$params` を足す | `split_url.rs` の冒頭の説明 |
| `merge_subwatcher_fields` | 基になる列を、別の watcher の列の境目で分割し、指定の欄を写す。合計の時間は変わらない | `merge_subwatcher_fields.rs` の冒頭の説明 |
| `sum_durations`、`sort_by_duration`、`sort_by_timestamp`、`limit_events`、`concat` | 合計、並べ替え、件数の制限、連結 | `functions.rs:29-46,107` |

`merge_events_by_keys` の結果は、区間ではなく合計である。開始時刻が最初の 1 件のものになるので、結果を `union_no_overlap` などの区間の演算に渡すと、同時でなかった時間が切られる。`aw-webui` はこの誤用を 2 か所で直した跡をコメントに残している（`aw-webui/src/queries.ts:120-126,1013-1018`）。

`flood` の規則は次のとおりである（`flood.rs:42-169`）。`pulsetime` の既定は 5 秒で、クエリの第 2 引数で変えられる（`aw-query/src/functions.rs:285-289`）。Python 版も同じ規則で、互いに一致させるとコメントにある（`aw-core/aw_transform/flood.py:10-29`、`flood.rs:8-10`）。

| 段階 | 条件 | 処理 |
|---|---|---|
| 前処理 | すべて | 開始時刻、長さの順に並べる（45 行） |
| 前処理 | 負の長さ | 捨てる（54-56 行） |
| 前処理 | 長さ 0 で、直前に残したイベントの範囲の内側にある | 捨てる。範囲の外か端にある長さ 0 のイベントは残す（57-59 行） |
| 隣どうし | 重なっていて `data` が同じ | 2 つの和の 1 件にまとめる（93-104 行） |
| 隣どうし | 0.1 秒を超えて重なり、`data` が違う | ここでは触らず、正規化に回す（105-111 行） |
| 隣どうし | 隙間が −0.1 秒より大きく `pulsetime` 以下で、`data` が同じ | 長いほうを伸ばして、隙間ともう一方を覆う（113-123 行） |
| 隣どうし | 同じ隙間の条件で、`data` が違う | 隙間の中点まで両方を伸ばす（124-131 行） |
| 隣どうし | 隙間が `pulsetime` より大きい | 何もしない。隙間は残る（133 行） |
| 正規化 | 長さ 0 | 捨てる（141 行） |
| 正規化 | 接しているか重なっていて、`data` が同じ | まとめる（146-157 行） |
| 正規化 | 重なっていて、`data` が違う | 後から始まったほうを残し、前のイベントをその開始で切る（158-162 行） |

中点で分ける理由は、「隙間はどちらの状態だったか分からない時間で、どちらが多く占めたかの証拠が無いから」とコメントにある（`flood.rs:125-126`）。

「離席を除いたアプリごとの時間」を出す標準のクエリは、`aw-webui` の `canonicalEvents` と `fullDesktopQuery` が組み立てる（`aw-webui/src/queries.ts:237-393,794-851`）。流れは次のとおりである。

1. `events = flood(query_bucket(窓のバケット))`（270 行）。
2. `not_afk = flood(query_bucket(離席のバケット))` の後、`filter_keyvals(not_afk, "status", ["not-afk"])` で在席だけを残す（301-302 行）。
3. 任意で、在席とみなす時間を `period_union` で足す。対象は、アプリ名か題名が指定の正規表現に合う窓の時間（303-308 行）と、ブラウザのタブが音を出していた時間（315-320 行）である。
4. `events = filter_period_intersect(events, not_afk)` で、窓のイベントを在席の時間だけに切る（325-328 行）。
5. `events = categorize(events, 規則)` でカテゴリを付け、`exclude_keyvals` と `filter_keyvals` で `$category` による絞り込みをする（341,350,379-381 行）。
6. `merge_events_by_keys(events, ["app", "title"])` で題名ごとの合計を作り、それを `["app"]` でまとめてアプリごとの合計にする。`sort_by_duration` と `limit_events` で上位だけを返す。全体の時間は `sum_durations(events)` である（804-811 行）。

ブラウザの時間は、ブラウザのバケットを `flood` した後、窓のイベントのうちアプリ名がそのブラウザに合うものとの積を取って求める（`queries.ts:719-745`）。URL の区間を「そのブラウザが前面だった時間」に限るためである。

複数の端末をまとめるクエリは、端末ごとに上の 1〜5 を実行し、結果を端末の並び順に `union_no_overlap` で重ねる（`queries.ts:425-512`）。重なった時間は、先に並べた端末のものになる（`queries.ts:853-865`）。

### 6. カテゴリ規則の形式

カテゴリ規則は「カテゴリの階層の配列」と「規則のオブジェクト」の組の配列である。保存先はサーバーの設定（`key_value` テーブル）で、キーは `classes` と `category_sets` である（`aw-webui/src/stores/settings.ts:306-317` の該当行だけ確認）。クエリには、この配列が JSON のまま `categorize` の引数として埋め込まれる（`aw-webui/src/queries.ts:242-244,341`）。

```json
[
  [["Work", "Programming"], {"type": "regex", "regex": "GitHub|vim", "ignore_case": true}],
  [["Media"], {"type": "none"}]
]
```

規則のオブジェクトの欄は次のとおりである（`aw-webui/src/util/classes.ts:17-25`、`aw-server-rust/aw-query/src/datatype.rs:251-304,415-503`）。

| 欄 | 既定 | 内容 |
|---|---|---|
| `type` | 必須 | `"regex"` か `"none"`。`"none"` は何にも合わない。親のカテゴリを置くだけのときに使う |
| `regex` | `regex` のとき必須 | 正規表現。エンジンは `fancy-regex`。空文字列は何にも合わない（`classify.rs:69-74,94`） |
| `ignore_case` | 偽 | 真なら先頭に `(?i)` を付ける（`classify.rs:96-103`） |
| `select_keys` | 無し | 調べる `data` のキーの一覧。無ければ、`data` の文字列の値すべてを調べる（`classify.rs:54-58,151-162`）。空の配列はエラー |
| `priority`（別名 `weight`） | 無し | 整数。無ければ「階層の深さ × 10」を順位にする（`classify.rs:351-357`） |

1 つのイベントに付くカテゴリは 1 つである。合う規則が複数あれば順位が最も高いものを選び、同順位なら配列の後ろのものを選ぶ。どれにも合わなければ `["Uncategorized"]` になる（`classify.rs:218-227,280-315`）。

カテゴリは保存されない。読むたびに規則を適用するので、規則を変えると過去のイベントの分類も変わる（推論。`categorize` がクエリの関数で、書き込みの経路に呼び出しが無いことから）。

### 7. 端末をまたぐ統合（aw-sync）

`aw-sync` は通信をしない。同期フォルダの中のファイルを読み書きするだけで、フォルダを端末の間で運ぶのは Syncthing などに任せる（`aw-server-rust/aw-sync/README.md` の「Setting up sync」）。衝突の解決を実装しない代わりに、「各端末は、同期フォルダの中の自分のファイルだけを書く」という規則を置いている（同「Why do it this way?」）。

- **配置**: 端末ごとに SQLite のファイルを 1 つ置く。`aw-sync sync` と Android は `<ホスト名>/<device_id>/sync.db`、既定のデーモンは `<device_id>/sync.db` に書く。この 2 つの配置は互換が無く、デーモンは 3 階層の配置を読めない（README の「Usage」。`aw-server-rust#682`、未解決）。
- **端末の識別子**: `device_id` は、初回の起動時に作る UUID v4 で、データのディレクトリのファイルに保存する（`aw-server-rust/aw-server/src/device_id.rs:7-19`）。
- **書き出し**: 手元のバケットを、同じバケット ID のまま自分の `sync.db` に写す（`aw-server-rust/aw-sync/src/sync.rs:601-602`。以下 `sync.rs`）。
- **取り込み**: ほかの端末の `sync.db` のバケットを、手元のサーバーの `<元の ID>-synced-from-<出どころ>` という別のバケットに写す。出どころは、バケットの `data` の `$aw.sync.origin`、無ければ `hostname` である（`sync.rs:603-623`）。
- **再開の位置**: 写し先のバケットの最新のイベントの終了時刻から先だけを写す（`sync.rs:1081-1088`）。境目のイベントは、終了時刻と `data` の組で重複を判定し（`sync.rs:1098-1136`）、伸びただけのイベントはハートビートで結合する（`sync.rs:1173-1180`）。
- **反映されないもの**: イベントの削除は同期されない。同じ開始時刻と長さで `data` だけが変わった編集は、再開の位置から 7 日以内のものだけを反映する（README の「What are the limitations?」、`sync.rs:949-964`）。再開の位置より古いイベントは二度と取りに行かない（`sync.rs:1324-1327`）。

バケット ID の衝突は、ID にホスト名を入れることで避けている。その結果、ホスト名の表記が変わるとバケットが分かれる。Android 側がホスト名を正規化（小文字化、記号の置換）する前後で写し先の ID が変わり、全履歴を取り込み直す問題があったので、取り込みは「元の表記の ID、正規化した ID、`$aw.sync.origin` を正規化して一致するもの」の順に既存のバケットを探す（`sync.rs:625-700`）。ホスト名が `unknown` になるバケットは、出どころを区別できないので取り込みを拒否する（`sync.rs:661-674,867-880`）。ホスト名に頼らない識別（`device_id` とバケット ID の組）への変更は、2019 年からの未解決の課題である（`activitywatch#302`）。

端末の間の重なりは、保存の段階では解消しない。取り込んだバケットは別のバケットとして残り、5 節のとおりクエリで `union_no_overlap` を使って重ねる。端末の間の時計のずれを補正する処理は、読んだ範囲には見つからなかった。

実験段階の v2 の形式が、機能フラグ `sync-v2` の下にある。書き込む側だけがあり、どのコマンドにもつながっていない（README の「Experimental v2 folder format」）。

- 配置は `devices/<device_id>/manifest.json` と `devices/<device_id>/<バケットの slug>.<世代 8 桁>.jsonl.zst` である（`aw-server-rust/aw-sync/src/v2/mod.rs:1-8`。以下 `v2/`）。
- セグメントは、1 行目がヘッダー、以降が 1 行 1 イベントの JSONL を zstd で圧縮したものである（`v2/segment.rs:45-75`）。
- 圧縮後 1 MiB に達するか、最初に書いてから 1 日たつと、セグメントを確定（`sealed`）して以後は書き換えない。確定前の末尾のセグメントは、一時ファイルに書いて名前を変える手順で毎回書き直す（`v2/segment.rs:1-11,26-34`）。
- マニフェストは、バケットごとのセグメントの一覧（件数、最初と最後の時刻、SHA-256、確定済みか）を持つ（`v2/manifest.rs:16-60`）。

### 8. Android 版は UsageStats のイベントをどう区間にするか

現在の既定はセッション方式である（`UsageStatsWatcher.kt:53`）。UsageStats のイベントを端末の上で区間に変えてから、1 区間を 1 イベントとして送る。以前の方式は、`ACTIVITY_RESUMED` と `ACTIVITY_PAUSED` を 1 件ずつハートビートで送っていた（`UsageStatsWatcher.kt:246-264`）。その方式では、約 35 分使ったアプリが約 18 秒と表示されたと `SessionParser.kt` の冒頭に書かれている（`parser/SessionParser.kt:20-24`）。

区間への変換は「前面のアプリは常に 1 つ」とする状態機械である（`parser/SessionParser.kt:292-396`）。

| 入力のイベント | 処理 |
|---|---|
| `ACTIVITY_RESUMED`（開いている区間と同じパッケージ） | 区間を続ける。再開した Activity のクラス名を集合に足す（365-368 行） |
| `ACTIVITY_RESUMED`（別のパッケージ） | 開いている区間をこの時刻で閉じ、新しい区間を開く。前のアプリの `PAUSED` が遅れても欠けても閉じる（369-374 行） |
| `ACTIVITY_PAUSED`（開いている区間と同じパッケージ） | クラス名を集合から除き、集合が空になったら区間を閉じる（379-382 行） |
| `ACTIVITY_PAUSED`（別のパッケージ） | 無視する（377-378 行） |
| `SCREEN_NON_INTERACTIVE`、`DEVICE_SHUTDOWN` | 開いている区間を閉じる（386-387 行） |
| 入力の終わり | 取り込みのときだけ、開いたままの区間を現在時刻で閉じて出す（391-393 行） |

`RESUMED` と `PAUSED` を単純に対にする方式をやめた理由は、別のアプリのイベントが入り交じると区間が重なって二重に数えられたからだとコメントにある（`parser/SessionParser.kt:298-300`）。1 秒以下の区間と 24 時間以上の区間は捨てる（`parser/SessionParser.kt:286-290,347`）。

送信と再開の手順は次のとおりである（`watcher/SessionEventWatcher.kt:114-185`）。

1. サーバーから最新のイベントを 1 件読み、その開始時刻を再開の位置にする（129-140 行）。端末の側に別の位置の記録は持たない。
2. その時刻以降の UsageStats のイベントを読み、区間に変える（145-147 行）。
3. 各区間を `pulsetime` 0 のハートビートで送る（174-182 行、`RustInterface.kt:333-337`）。

開いたままの区間は、実行のたびに同じ開始時刻で、より長い長さで送り直される。開始時刻と `data` が同じなので、サーバーは既存のイベントを伸ばす（`watcher/SessionEventWatcher.kt:41-46`）。`data` を一致させるために、保存済みの区間を送り直すときは、保存済みの `data` をそのまま使う。アプリの表示名を取り直すと、言語の切り替えやアプリの更新で名前が変わり、別のイベントとして挿入されるからである（`watcher/SessionEventWatcher.kt:63-67,155`）。

画面の状態は別のバケットに、`screen` と `keyguard` の組が一定だった区間として記録する（`watcher/ScreenStateWatcher.kt:20-45`）。Android は、時計が補正されると保存済みのイベントの時刻も動かす。そのため、送り直す区間の開始時刻と状態は、読み直したイベントからではなく保存済みのイベントから取る（`watcher/ScreenStateSpans.kt:42-48`）。数秒を超える時計の補正には対応していないと明記されている（`watcher/ScreenStateWatcher.kt:50-52`）。

### 9. 既知の問題

状態は 2026-12-14 に GitHub の API で確認した。題名と状態だけを見たものが多く、修正の内容は確かめていない。

| 問題 | 内容 | 出どころ |
|---|---|---|
| 同じ開始時刻のイベントの重複 | 順序が前後したハートビートは最新のイベントに結合されず、別の行として残る。離席のバケットで、同じ開始時刻で長さの違うイベントが 2 件できる | `aw-watcher-afk#61`（未解決）。`aw-server/aw_server/api.py:630-634`、`afk.py:108-116` |
| `flood` が重なりを返す | 重なったイベントが残り、1 時間の合計が 1 時間を超えた。現在の実装は後勝ちで正規化する | `activitywatch#1369`（解決済み）。`flood.rs:18-20,136-167` |
| 長さ 0 のイベントが隙間の穴埋めを止める | 2 つのイベントの間に長さ 0 のイベントがあると、隣どうしの比較が分断される | `aw-core#201`、`aw-server-rust#746`（解決済み）。`flood.rs:21-23,47-59` |
| 長さ 0 のイベントの扱いが実装で違う | `filter_period_intersect` が、Python 版では残る長さ 0 のイベントを Rust 版では捨てていた | `aw-server-rust#747`（解決済み）。`filter_period.rs:26-28` |
| 長いイベントの内側のイベントが落ちる | `filter_period_intersect` は 2 つの列を 1 回ずつ進むので、長いイベントの内側で始まる別のイベントを落とす。入力に重なりが無いことを前提にしている | `aw-server-rust#926`（未解決）。`filter_period.rs:38-76` |
| 24 時間を超えるイベントが範囲検索から漏れる | Python 版の範囲検索の仮定による | `aw-core#194`（未解決）。`peewee.py:532-535` |
| ポーリングの揺れで区間が切れる | `pulsetime` の余裕が足りず、同じ窓が複数のイベントに分かれて時間が欠けた | `activitywatch#1177`（解決済み）。`aw-watcher-window/.../main.py:31-40` |
| サスペンドの時間が在席になる | 一晩のスリープが `not-afk` として記録された（2023 年、Debian 11） | `activitywatch#854`（解決済み。修正の内容は未確認） |
| 入力のリスナーが止まる | X サーバーの再起動で pynput のリスナーが止まり、離席を送り続けた | `aw-watcher-afk#27`（解決済み）。`unix.py:37-77` |
| 負の長さ | 不正な取り込みや時計の逆行で生じる。`flood` と `filter_period_intersect` は捨てる。挿入の時点では、ハートビートの入口だけが拒否する | `flood.rs:54-56`、`filter_period.rs:30-36`、`endpoints/bucket.rs:236` |
| 同期で境目のイベントが増え続ける | 再開の位置が境目を含むので、同じイベントを毎回取り込んだ。1 つの時刻に約 550 行の重複があった例がコメントにある | `aw-server-rust#711`（解決済み）。`sync.rs:1098-1136` |
| 同期の配置が 2 種類ある | 既定のデーモンが、Android と `aw-sync sync` の書いたものを読めない | `aw-server-rust#682`（未解決） |
| ホスト名の表記でバケットが分かれる | 7 節のとおり | `activitywatch#302`（未解決）。`sync.rs:625-647` |
| 変換の結果が 2 つのサーバーで違う | `merge_events_by_keys`、`chunk_events_by_key`、`split_url_events`、`tag` の返す形が Python 版と Rust 版で違った | `activitywatch#1466`（解決済み） |

挿入の経路（`insert_events`）は、同じバケットの既存のイベントとの重なりを調べない（`datastore.rs:967-1022`）。重なりのないことは、保存の形では保証されていない。

スリープからの復帰について、ソースから言えるのは次の 2 点である（どちらも推論で、動かして確かめていない）。

- 窓のバケットでは、スリープの時間が `pulsetime` を超えれば、復帰後の最初のハートビートは結合されず、スリープの時間は隙間として残る（`heartbeat.rs:29-32`）。
- Python 版の離席の判定は、壁時計の差で経過秒を出すので（`unix.py:83-96`）、復帰の直後に経過秒がタイムアウトを超え、最後の入力の時刻にさかのぼって離席になる。

## 分からなかったこと

- 実際の挙動。3 節の Wayland 版の境目のずれ、9 節のスリープ復帰の挙動は、ソースからの推論である。
- Wayland のコンポジタが、サスペンドの前後で `Idled` と `Resumed` をどう送るか。`aw-watcher-window-wayland` の側には、サスペンドを扱う処理が見当たらなかった。
- `activitywatch#854`（サスペンドが在席になる）がどう直されたか。現在の `afk.py` に、以前のログにあった「Woke up from suspend/hibernation」の分岐は無い。
- 長期の運用でのデータベースの大きさと、クエリの速さ。保持が無いので行は増え続けるが、数値は測っていない。
- Python 版と Rust 版の変換が、`heartbeat` と `flood` 以外でも一致しているか。
- エディタの watcher が実際に送る `data` の欄と `pulsetime`。
- `aw-sync` の v2 の形式を読む側の設計。書く側しか無い。
- `aw-android` がセッションの取り込みを実行する契機の全体。確認したのは 1 時間ごとのアラームだけである。
- `awatcher` の KDE と GNOME のアイドルの取り方。

## 区間の層を作るときに借りられるもの、避けるべきもの

この節は、上の事実からの筆者の解釈である。

ActivityWatch と Skysight では、区間の材料が違う。ActivityWatch の watcher は状態をポーリングして送り、区間の終わりは「送信が止まった時刻」として間接的に決まる。Skysight の `events.jsonl` には、`window.changed`、`idle.started`、`idle.ended`、`session.started`、`session.ended` という変化の時点がすでにある。したがって、区間は変化の時点の組から直接作れる。ハートビートの規則が要るのは、終わりの時点が記録されない場合（記録器の異常終了、サスペンド）の打ち切りに限られる。

借りられるものは次のとおりである。

- **区間の形**: 「開始、終了、状態」の 1 行。開始と終了を整数で持ち、範囲検索は `終了 >= 問い合わせの開始 AND 開始 <= 問い合わせの終了` で引いてから切り詰める（4 節）。長い区間を保存の段階で分割しなくて済む。
- **系列を分けて持ち、読むときに重ねる**: 窓、離席、URL を別の系列にし、「離席を除く」「ブラウザが前面の間だけ」は積で求める（5 節）。離席の閾値を後から変えても、窓の系列を作り直さなくて済む。
- **離席の境目を最後の入力の時刻に置く**: Python 版の方式（3 節）。Wayland 版のように通知の時刻に置くと、閾値の分だけ在席が長く、または所属のない時間ができる。どちらの定義にするかを仕様に書く必要がある。
- **開いたままの区間の送り直し**: Android 版の「同じ開始時刻で、長さだけ伸ばして書き直す」方式（8 節）。開始時刻と状態を、読み直した値からではなく保存済みの値から取る点も含めて使える。
- **前面は 1 つとする状態機械**: UsageStats の `RESUMED` と `PAUSED` を対にせず、別のアプリの `RESUMED` と画面のオフでも区間を閉じる（8 節）。
- **端末ごとに自分のファイルだけを書く**: `spec/segment-format.md` の 2.1 節の方針と同じである。v2 の「確定したセグメントは書き換えない。末尾だけを一時ファイルと名前の変更で書き直す。マニフェストに確定済みかを書く」は、長期の区間のファイルにそのまま使える（7 節）。
- **カテゴリは保存せず、読むときに付ける**: 規則は「階層の配列と、正規表現、調べるキー、順位」の組で足りる（6 節）。
- **隙間と重なりの規則**: 短い隙間は中点で分け、重なりは後から始まったほうを残す（5 節）。区間を作る段階で使えば、保存する系列に重なりが無いことを保証できる。
- **`pulsetime` の決め方**: ポーリングで作る系列が残る場合は、`max(間隔 × 1.5, 間隔 + 1 秒)`（2 節）。記録を止めた区間（除外、一時停止）をまたいで伸ばさないために、再開の直後は 0 にする。

避けるべきものは次のとおりである。

- **最新の 1 件とだけ比べる結合**: 遅れて届いた記録が重複や重なりになる（9 節）。Skysight は確定した区切りを時刻順に並べ直せるので、区間は並べ直した後の列から決定的に作るほうがよい。
- **長さ 0 を 2 つの意味に使うこと**: 「瞬間の目印」と「まだ伸びていない区間」を同じ形で持った結果、変換の関数ごとに特別扱いが要り、実装の間で食い違った（9 節）。時点のイベントと区間は、種類で分ける。
- **状態の同一性に、変わりやすい値を含めること**: `tabCount` のような値が入ると区間が切れる（2 節）。区間の同一性を決めるキーと、区間に添えるだけの値を分けて定義する。
- **合計を区間として扱うこと**: `merge_events_by_keys` の結果を区間の演算に渡す誤りが繰り返されている（5 節）。合計と区間は、型か種類で区別する。
- **「区間は 24 時間を超えない」という仮定**: 範囲検索から漏れる（4 節）。
- **識別子にホスト名を使うこと**: 表記の変化でバケットが分かれる（7 節）。`<device>` は変わらない短い名前に固定し、表示名は別に持つ。
- **UTC オフセットを捨てること**: 日の区切りで集計するなら、記録の時点のオフセットが要る（1 節）。
- **サスペンドをアイドルの閾値に任せること**: 復帰の扱いが実装ごとに違い、過去に在席として数えた報告がある（9 節）。サスペンドと復帰、画面のロックは、時点として明示的に記録する。
- **保持を後回しにすること**: ActivityWatch には保持の仕組みが無く、時刻の範囲で消す関数も無い（4 節）。長期に残す層の粒度と消し方は、ここからは借りられないので、独自に決める必要がある。
