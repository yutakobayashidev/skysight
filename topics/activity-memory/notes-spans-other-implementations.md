# 区間を扱う既存実装の作り方（ActivityWatch 以外）

調査日は 2026-12-14。読んだソースは `incoming/` 配下にあり、rev は `incoming/REVISIONS.tsv` に記録した。ActivityWatch は別のノートで扱うので、ここには含めない。

| 対象 | リポジトリ | rev | 読んだ範囲 | 読んでいない範囲 |
|---|---|---|---|---|
| activitylog | ymotongpoo/activitylog | `d44e91b8` | エージェントの `tracker`、`model`、`ingest`、`resolve`、`agent/agent.go`、`config` の既定値。Chrome、VS Code、Neovim、zsh の拡張。Android の `collect/ActivityEngine.kt`、`collect/TrackerState.kt`、`work/StateStore.kt` | `metrics`、`otlp` の符号化と再送、`rules`、macOS 側、bash のフックの本体、Android の `work/Pipeline.kt`（grep だけ）、`emit terminal` サブコマンドの実装 |
| Wakapi | muety/wakapi | `d7437571` | `models/heartbeat.go`、`models/duration.go`、`models/summary.go` の前半、`services/duration.go`、`services/summary.go` の `Retrieve`、`Summarize`、`aggregateBy`、`repositories/heartbeat.go` の一部、`config.default.yml` | マイグレーション、`routes/api/heartbeat.go` の大部分、エイリアスとラベル、日次の集計ジョブ、SQL 版の集計スクリプト |
| wakatime-cli | wakatime/wakatime-cli | `1e9304b7` | `pkg/heartbeat/heartbeat.go` の構造体と `ID`、`pkg/heartbeat/entity.go`、`pkg/project/project.go` の検出順、`pkg/project/file.go`、`pkg/project/git.go` の一部、`pkg/ratelimit/ratelimit.go`、`USAGE.md` | 言語の判定、カテゴリ、オフラインのキューの中身、エディタ側のプラグイン（別リポジトリ） |
| arbtt | nomeata/arbtt | `f578f91f` | `src/Data.hs`、`src/TimeLog.hs`、`src/capture-main.hs`、`src/Capture/X11.hs` の `captureData`、`src/Stats.hs` の集計部分、`src/Categorize.hs` の構文の定義、`categorize.cfg` | `Categorize.hs` の評価器、`LeftFold.hs`、macOS と Windows の取得、`doc/arbtt.xml` の大部分 |
| Timewarrior | GothenburgBitFactory/timewarrior | `f581936b` | `src/Interval.cpp`、`src/IntervalFactory.cpp`、`src/Database.cpp` と `src/Datafile.cpp` の追加と書き出し、`src/validate.cpp` の `autoAdjust`、`src/commands/CmdStart.cpp`、`src/data.cpp` の関数の一覧 | `Journal.cpp`（undo）、`AtomicFile.cpp`、除外（exclusion）の展開の中身、`CmdStop.cpp`、日時の直列化（libshared 側） |
| Atuin | atuinsh/atuin | `8af7607e` | クライアントのマイグレーション、`atuin-client/src/history.rs` の構造体、`history/builder.rs`、`history/store.rs` の一部、`atuin/src/command/client/history.rs` の開始と終了、`shell/atuin.zsh`、`atuin-domain/src/record/mod.rs` と `cmd_origin.rs` の一部 | 同期（`record/sync/`）、サーバー、デーモン、暗号化、`host_id` を生成して保存する箇所、bash と fish のフック |
| OpenTelemetry | open-telemetry/opentelemetry-specification、open-telemetry/opentelemetry-proto | `f4e8561c`、`5d8ff08e` | `specification/trace/api.md` のスパンの生成、終了、リンクの節。`specification/trace/sdk.md` のスパンプロセッサの節。`trace.proto` の `Span` | セマンティック規約、ログとメトリクス、サンプリング |

どの実装もビルドも実行もしていない。以下はソースと仕様の読解に基づく。行番号は上の rev のものである。

## 結論

- 一次データに何を置くかで、実装は 3 つに分かれる。時点（ハートビートや標本）を一次データにして区間を後から導出するもの（Wakapi、arbtt）、区間を一次データにするもの（Timewarrior、Atuin）、区間を手元に残さず外へ送るもの（activitylog）である。
- 時点から区間を作る実装は、区間を捨てて作り直せるものとして扱っている。Wakapi の durations は、設定したタイムアウトでの計算結果を入れたキャッシュで、古いハートビートが届くとその時刻以降を消して作り直す。arbtt は区間を保存せず、報告のたびに標本から数える。
- 開いた区間の表現は 4 通りあった。終了時刻を書かない（Timewarrior）、長さに番兵の値 `-1` を入れる（Atuin）、開いている区間の一覧を別ファイルに 30 秒ごとに書く（activitylog のチェックポイント）、開いた区間という概念を持たない（Wakapi、arbtt）である。
- 異常終了のあとの閉じ方が明示されていたのは activitylog だけである。次の起動時に、最後のチェックポイントの時刻で閉じ、`activity.recovered=true` を付ける。Atuin は、終了のフックが来なかった行を `-1` のまま残す（後から掃除する処理があるかは確かめていない）。
- 離席の開始は、判定した時刻ではなく最後の入力の時刻にさかのぼらせるのが activitylog の方式である。スリープは、ポーリングの間隔が空いたことで検出し、空いた時間を `sleep` という理由の離席の区間にする。
- 端末のコマンドは、開始と終了の 2 回の通知で作る点が activitylog と Atuin で共通する。対応づけるキーは異なり、activitylog はシェルの PID、Atuin は開始時に発行した UUID を環境変数に持たせる。
- 端末をまたぐ識別子は、Wakapi が機器名（`X-Machine-Name` ヘッダ）、Atuin がホストごとの ID と連番（`(host, tag, idx)`）である。Timewarrior と arbtt には無い。
- OpenTelemetry のスパンは、終了してからでないとエクスポーターに渡らない。activitylog はこの制約を、root を 1 時間で切ること、進行中の状態をメトリクスとログで別に送ること、チェックポイントを持つことで補っている。

## 方式の比較

| | 一次データ | 区間を作る規則 | タイムアウトの既定値 | 保存の形 | 開いた区間の表現 | 端末をまたぐ識別子 |
|---|---|---|---|---|---|---|
| activitylog（デスクトップ） | 1 秒ごとの標本（アイドル時間、ロック、前面の窓）と、拡張から届く最新の状態 | キーが変わったら閉じて開く。アプリは `AppID` と `AppName`、文脈は種類、題名、URL、ファイル、ブランチ、cwd | 離席 3 分、スリープの判定 30 秒、root の分割 1 時間、拡張の報告の有効期間 90 秒、コマンドの打ち切り 24 時間 | 手元には区間を保存しない。閉じたスパンを OTLP で送る。手元にあるのはチェックポイントと未送信分の退避 | `checkpoint.json` に開いているスパンの一覧 | リソース属性（`agent/resource.go`。未読） |
| activitylog（Android） | 15 分ごとに読む UsageStats のイベントと、URL の観測 | イベントの種別で開閉する。URL は値が変わったら閉じて開く | root の分割 1 時間、観測の猶予 3 秒 | 同上。状態は `state.json` | `state.json` に root、アプリ、タブを ID ごと保存 | 同上（未読） |
| Wakapi | 時点（ハートビート） | 時刻順に並べ、前の区間の終わりからの間隔がタイムアウト未満なら前の区間を延ばす。属性のハッシュが変わるか、間隔がタイムアウト以上か、日付が変わると新しい区間にする | 10 分（1 分から 1 時間で設定できる。旧既定は 2 分） | `heartbeats` 表（原本）、`durations` 表（キャッシュ）、`summaries` と `summary_items` 表 | なし。最後のハートビートは長さ 0 の区間になる | `machine` 列。ヘッダ `X-Machine-Name` から入る |
| arbtt | 時点（標本） | 区間は保存しない。区間の報告では、分類結果が同じで間隔が標本間隔の 2 倍未満の連続する標本を 1 つにまとめる | 標本間隔 60 秒。`$idle > 60` で `inactive` | 追記専用の 1 つのバイナリファイル `capture.log` | なし | なし |
| Timewarrior | 区間 | 人が `start` と `stop` を打つ。開いた区間があるときの `start` は、前の区間を新しい開始時刻で閉じる | なし | 月ごとのテキストファイル `YYYY-MM.data`、1 行 1 区間 | 終了時刻を書かない行 | なし |
| Atuin | 区間（開始時刻と長さ） | シェルのフックが開始と終了を通知する | なし | SQLite の `history` 表と、同期用の追記専用の `store` 表 | `duration = -1`、`exit = -1` | ホストの ID（UUID）と、ホストとタグごとの連番。行には `hostname`（`host:user`）と `session` |

Atuin の表のうち、ホストの ID が UUID であることは型の名前からの推定で、生成の箇所は読んでいない。

## 実装ごとに分かったこと

### activitylog のエージェント（デスクトップ）

**標本から状態機械を回す。** エージェントは `poll_interval`（既定 1 秒、`config/config.go:181-182`）ごとに、アイドル時間、ロックの有無、前面の窓を 1 つの標本として取る（`model/model.go:42-54`）。標本を `Tracker.Observe` に渡し、`modeNone`、`modeActive`、`modeAFK` の 3 状態を遷移させる（`tracker/tracker.go:127-189`）。拡張からのイベントは、スパンを直接開閉しない。届いた報告は「送り元ごとの最新の状態」としてメモリに置かれ、標本のたびに前面の窓と突き合わされる（後述）。

**階層は root、アプリ、文脈の 3 種類だが、実装では文脈の親も root である。** 設計書は文脈をアプリの子として描いている（`docs/design.md:54-58`）。しかしコードでは、アプリのスパンも文脈のスパンも同じ `child` で作られ、親はどちらも root になる（`tracker.go:231-233`、`369-370`、`356`）。Android の実装はタブの親をアプリにしている（`ActivityEngine.kt:287`）ので、デスクトップと Android で木の形が違う。既存の要約（`2026-ymotongpoo.md`）の「さらに下に文脈のスパン」という記述は、デスクトップについては設計書の図に基づくもので、コードとは合わない。

各層の属性は次のとおりである。

| 層 | スパン名 | 属性 | 根拠 |
|---|---|---|---|
| root（active） | `active` | `activity.state`、終了時に `activity.app.switches` | `tracker.go:238`、`247` |
| root（afk） | `afk` | `activity.state`、`activity.afk.reason`（`idle`、`locked`、`sleep`、`logged_out`） | `tracker.go:42-50`、`254-255` |
| アプリ | アプリ名（無ければ ID、どちらも無ければ `unknown`） | `activity.app.name`、`activity.app.id`、`process.pid` | `tracker.go:493-502`、`522-528` |
| 文脈 | `window`、`browser.tab`、`editor.file`、`terminal` | 共通: `activity.context.kind`、`activity.context.source`、`activity.category`、`activity.window.title`。ブラウザ: `activity.browser.name`、`activity.browser.tab.title`、`url.full`、`url.scheme`、`url.domain`、`url.path`、`activity.browser.incognito`、`activity.browser.audible`。エディタ: `activity.editor.name`、`activity.editor.project`、`activity.editor.project.path`、`code.file.path`、`activity.editor.language`、`vcs.ref.head.name`、`vcs.repository.url.full`。端末: `activity.terminal.shell`、`activity.terminal.cwd`、`activity.terminal.program`、`activity.terminal.tty` | `model.go:8-13`、`tracker.go:530-573` |
| コマンド | `terminal.command` | `activity.terminal.shell`、`activity.terminal.cwd`、`activity.terminal.program`、`process.parent_pid`、`process.command`、`activity.terminal.command.name`、終了時に `process.exit.code`、打ち切り時に `activity.terminal.command.incomplete` | `tracker.go:403-420`、`444-447`、`470` |

空文字列と 0 の属性は落とされる（`tracker.go:504-520`）。

**スパンを閉じる条件はキーの変化である。** アプリのキーは `AppID` と `AppName` の連結で、変わるとアプリと文脈の両方を閉じて開き直す（`model.go:105-110`、`tracker.go:333-351`）。文脈のキーは、種類と題名に、ブラウザなら URL、タブの題名、シークレットかどうか、エディタならプロジェクト、ファイル、ブランチ、端末なら cwd を連結したものである（`model.go:114-132`）。題名がキーに入っているので、題名が頻繁に変わる窓では文脈のスパンが細かく切れる（キーの定義からの推論で、実際の件数は測っていない）。プライバシールールで `drop` された活動はキーが空になり、アプリと文脈のスパンを作らないが、active の時間には数えられる（`model.go:99-110`、`tracker.go:365-368`）。

**離席は、最後の入力の時刻にさかのぼって始まる。** 離席の条件は、ロック中、端末モードでセッションが無い、アイドル時間が `afk.timeout`（既定 3 分、`config.go:187-188`）以上、のどれかである（`tracker.go:141`）。active から離席に移るとき、active の終了と afk の開始は「現在からアイドル時間を引いた時刻」に置かれる（`tracker.go:140`、`162-165`）。その時刻は、開いているスパンの開始より前にも、現在より後にもならないように丸められる（`tracker.go:193-207`）。戻ったときも同じ計算で afk を閉じる（`tracker.go:177-181`）。メトリクスへの加算は最後の入力の時刻までにとどめ、その後の時間は、戻るか離席が確定するまで保留する（`tracker.go:173-175`）。アイドル抑止（動画や会議）が有効で、設定で尊重することになっていれば、アイドル時間を 0 として扱う（`tracker.go:137-139`）。

**スリープは標本の間隔で検出する。** 前の標本からの間隔が `SleepGap` を超えると、開いているスパンを前の標本の時刻で閉じ、その時刻から現在までを `activity.afk.reason=sleep` の afk スパンとして出す（`tracker.go:131-133`、`308-330`）。`SleepGap` は 30 秒と、ポーリング間隔の 10 倍の大きいほうである（`agent/agent.go:85`）。スリープの時間は afk のメトリクスには数えない（`tracker.go:328-329`）。スリープの後は `modeNone` に戻り、次の標本から新しい root を始める。

**アイドル時間を読めないときは、区間を閉じて数えるのをやめる。** 標本に `IdleUnknown` が立っていると `Unavailable` が呼ばれ、開いているスパンを最後に読めた標本の時刻で閉じて `modeNone` に戻る（`agent.go:150-153`、`tracker.go:289-305`）。

**root は 1 時間で切り、前の root へのリンクを付ける。** root の開始から `max_session_span`（既定 1 時間、`config.go:184-185`）を過ぎると、root、アプリ、文脈を閉じ、新しいトレース ID で開き直す。新しい root には前の root の ID を持つリンクが付く（`tracker.go:169-171`、`272-284`）。afk の root も同じ間隔で切られる（`tracker.go:184-186`）。

**開いたままのスパンは、30 秒ごとのチェックポイントで保護する。** 30 秒ごとに、開いている root、アプリ、文脈、コマンドのスパンを、ID、開始時刻、属性ごと `checkpoint.json` に書く（`agent.go:27`、`157-163`、`tracker/checkpoint.go:16-33`）。書き込みは一時ファイルへの書き出しと改名で行う（`checkpoint.go:45-58`）。正常終了では、開いているスパンを現在時刻で閉じて送り、チェックポイントを消す（`tracker.go:477-491`、`agent.go:168-171`）。次の起動時にチェックポイントが残っていれば、異常終了したとみなし、保存時刻で閉じて `activity.recovered=true` を付けて送る（`checkpoint.go:36-42`、`agent.go:91`、`182-195`）。したがって異常終了では、最後のチェックポイントより後の最大 30 秒ぶんが記録に残らない。再起動をまたぐ扱いはこれだけで、再起動そのものを表す区間は作らない。

**拡張は「最新の状態」を送り、エージェントが標本のたびに引く。** 取り込み口は `POST /v1/browser`、`/v1/editor`、`/v1/terminal` の 3 つである（`ingest/server.go:35-38`）。本体の形は次のとおり。

| 送り元 | 欄 | 送る契機 | 根拠 |
|---|---|---|---|
| Chrome 拡張 | `browser`、`instance`、`focused`、`url`、`title`、`incognito`、`audible`、`tab_id`、`window_id`、`time` | タブの切り替えと更新、窓のフォーカスの変化、30 秒ごとのハートビート（フォーカス中のみ）。同じ内容は 1 秒以内なら送らない | `ingest/store.go:11-23`、`extensions/chrome/background.js:16-18`、`107-129`、`163`、`174-203` |
| VS Code 拡張、Neovim | `editor`、`app_name`、`instance`、`event`（`focus`、`blur`、`open`、`edit`、`save`、`heartbeat`）、`focused`、`project`、`project_path`、`file`、`language`、`branch`、`repository`、`pid`、`time` | フォーカスの変化、ファイルを開く、編集（2 秒に 1 回まで）、保存、30 秒ごとのハートビート（フォーカス中のみ） | `store.go:26-43`、`extensions/vscode/src/extension.ts:11-16`、`98-126`、`151-153`、`extensions/nvim/lua/activitylog/init.lua:237-239`、`263-296` |
| zsh と bash のフック | `event`（`start`、`end`、`cwd`）、`shell`、`pid`、`tty`、`cwd`、`command`、`exit_code`、`term_program`、`time` | `preexec` で `start`、`precmd` で `end`、`chpwd` と読み込み時に `cwd` | `store.go:46-56`、`extensions/shell/activitylog.zsh:31-60` |

ブラウザとエディタの報告は、送り元（`browser/instance`、`editor/instance`）ごとに最新の 1 件だけがメモリに置かれる（`store.go:88-108`）。スパンに変えるのは `resolve` で、前面の窓のアプリ ID がブラウザの一覧にあれば、90 秒以内に届いた `focused=true` の報告を引いて文脈を `browser.tab` にする（`resolve/resolve.go:16`、`79-123`、`store.go:120-143`）。エディタと端末も同じ形である（`resolve.go:96-102`、`125-139`）。報告が 90 秒より古いと、文脈は題名だけの `window` に戻る。この 90 秒は「ハートビートなしで報告が有効な時間」とコメントされている（`resolve.go:15-16`）。拡張が 30 秒ごとにハートビートを送るのは、この有効期間を切らさないためだと考えられる（推論）。拡張が送った時刻は、受信時刻から 5 分を超えてずれていれば受信時刻で置き換える（`server.go:16`、`104-110`）。

**コマンドだけは、開始と終了のイベントからスパンを作る。** `start` が来ると、シェルの PID をキーにしてスパンを開く。同じ PID に開いたスパンが残っていれば、先にそれを閉じる（`tracker.go:397-421`）。`end` が来ると、終了コードを付けて閉じる（`tracker.go:428-458`）。フックはエージェントのバイナリをバックグラウンドで起動するので、短いコマンドでは `end` が `start` より先に届くことがある。その `end` は 5 秒だけ保持され、`start` が来た時点で適用される（`tracker.go:112-118`、`422-427`）。親は `start` の時点の root で、root が無ければ単独のトレースになる（`tracker.go:403-408`）。シェルが終了のフックを実行せずに死んだ場合に備えて、開始から 24 時間を過ぎたスパンは `incomplete` を付けて打ち切る（`agent.go:28`、`tracker.go:462-474`）。

**手元に区間は保存していない。** デスクトップのエージェントがディスクに書くのは、チェックポイントと、送信に失敗した OTLP の本体の退避（`spool`、上限は既定 256 MiB）の 2 つである（`agent.go:51`、`90`、`config.go:203-204`）。拡張の報告はメモリ上のマップにあり、ブラウザとエディタは 1 時間、シェルは 24 時間で消える（`store.go:68`、`221-238`）。閉じた区間を後から引ける場所は、送信先（Tempo など）だけである。リポジトリのファイル一覧（`incoming/activitylog/TREE.tsv`）にも、区間を入れるデータベースに当たるファイルは見当たらなかった。

### activitylog の Android

**15 分ごとのジョブが、前回の続きから状態機械を回す。** ジョブは、前回処理した時刻（`checkpointMs`）から現在までの UsageStats のイベントを読み、同じ期間の URL の観測と合わせて時刻順に並べ、1 件ずつ処理する（`work/Pipeline.kt:152-154`、`collect/ActivityEngine.kt:67-84`）。同じ時刻なら、UsageStats のイベントを先に処理する（`ActivityEngine.kt:69-72`）。

**root は「画面が使われている区間」で、離席のスパンは作らない。** `KEYGUARD_HIDDEN`（ロック画面の無い端末では `SCREEN_INTERACTIVE`）で `active` の root を開き、`SCREEN_NON_INTERACTIVE`、`KEYGUARD_SHOWN`、`DEVICE_SHUTDOWN`、`DEVICE_STARTUP` で閉じる（`ActivityEngine.kt:86-122`）。デスクトップと違い、`afk` という名前のスパンは出さない（出力しているスパン名は `active`、アプリ名、`browser.tab` だけである。`ActivityEngine.kt:175`、`242`、`288`）。画面の変化はログとして別に送る（`ActivityEngine.kt:354-368`）。

**アプリのスパンは `ACTIVITY_RESUMED` のパッケージが変わるまで続く。** 同じパッケージの `RESUMED` は無視し、別のパッケージが来たら前のスパンを閉じて新しく開く（`ActivityEngine.kt:123-133`、`208-218`）。root が無いときに `RESUMED` が来た場合は、画面がオフでもロック中でもないと分かっていれば root を開く。初回の実行と、画面のイベントを取りこぼした場合のためである（`ActivityEngine.kt:127-130`）。除外に指定されたアプリは、スパンを出さずに閉じる（`ActivityEngine.kt:233-248`）。

**URL の観測は、ブラウザのアプリのスパンの中でだけタブのスパンになる。** 観測の値が前と違えばタブを閉じて開く（`ActivityEngine.kt:252-260`）。観測がアプリの `RESUMED` より先に届くことがあるので、該当するアプリのスパンがまだ無い観測は保留し、3 秒以内にそのアプリが開いたら適用する（`ActivityEngine.kt:137-145`、`220-227`、`393`）。タブの親はアプリのスパンである（`ActivityEngine.kt:287`）。

**開いたままの区間は、ID と開始時刻ごと次のジョブに引き継ぐ。** 現在時刻まで来ても閉じない root、アプリ、タブは、スパンとして出さず、状態（`TrackerState`）に残す（`collect/TrackerState.kt:33-54`）。状態は `state.json` に、書き込みの途中で壊れない方法（`AtomicFile`）で保存する（`work/StateStore.kt:10-32`、`Pipeline.kt:63`）。メトリクスには、開いた区間の経過ぶんを現在時刻まで加算し、どこまで加算したかを区間ごとに覚えて二重に数えないようにする（`ActivityEngine.kt:295-344`）。root の分割は 1 時間で、デスクトップと同じくリンクを付ける（`ActivityEngine.kt:192-206`、`392`）。

再起動の扱いには注意が要る。`DEVICE_STARTUP` は root を「起動の時刻」で閉じる（`ActivityEngine.kt:117-122`）。`DEVICE_SHUTDOWN` が記録されずに電源が落ちた場合、root は電源が落ちていた時間を含んで起動の時刻まで延びることになる（コードからの推論で、実機では確かめていない）。

### Wakapi（WakaTime 互換のサーバー）

**ハートビートは「ある時刻にこの対象を触っていた」という 1 件の記録である。** 表の主な列は、`entity`（ファイルのパス、ドメイン、URL、アプリ名）、`type`（`file`、`domain`、`url`、`event`、`app`）、`category`、`project`、`branch`、`language`、`is_write`、`editor`、`operating_system`、`machine`、`user_agent`、`time`、`hash` である（`models/heartbeat.go:15-22`、`40-76`）。`hash` は重複の排除に使う一意の索引で、計算に入るのは `hash:"ignore"` が付いていない欄（`UserID`、`Entity`、`Type`、`Category`、`Project`、`Branch`、`Language`、`IsWrite`、`Time`）である（`heartbeat.go:40-59`、`195-202`）。`machine` はリクエストの `X-Machine-Name` ヘッダか、本体の値から入る（`routes/api/heartbeat.go:88`、`117-124`）。受け付けるのは、既定で 168 時間前までのハートビートである（`config.default.yml:35`、`models/heartbeat.go:82-85`）。

**durations は次の規則でハートビートから作る。** この節で単に `duration.go`、`summary.go` と書いたものは `services/` の下のファイルを指す。対象は、利用者の、ある期間のハートビートを時刻の昇順に並べたものである（`repositories/heartbeat.go:372-377`、`services/duration.go:260-266`）。

1. ハートビートを 1 件ずつ、長さ 0 の区間の候補に変える。候補には属性のハッシュ（`GroupHash`）を付ける（`duration.go:284-288`、`models/duration.go:59-116`）。
2. 直前の区間の終わり（開始時刻と長さの和）から、この候補の時刻までの間隔を求める。日付（利用者のタイムゾーン）が違えば間隔は 0 とする（`duration.go:305-306`）。
3. 間隔がタイムアウト未満なら、直前の区間をその間隔だけ延ばす。タイムアウト以上なら延ばさない（`duration.go:307`。延ばさないときに足す値 `heartbeatPadding` は 0 秒である。`duration.go:24`）。
4. 間隔がタイムアウト以上か、ハッシュが直前の区間と違うか、日付が違えば、候補を新しい区間にする。どれでもなければ、直前の区間のハートビート数を 1 増やす（`duration.go:313-326`）。

手順 3 は手順 4 の判定より先に、ハッシュの違いを見ずに行われる。したがって、プロジェクトを切り替えた場合でも、前の区間は次のハートビートの時刻まで延びる。区間の終わりは「次のハートビート（タイムアウト未満のとき）」か「その区間の最後のハートビート（タイムアウト以上あいたとき）」のどちらかになり、最後のハートビートから作業をやめるまでの時間は数えられない。ハートビートが 1 件だけなら長さは 0 である（`duration.go:333-335`）。

同一判定のキー（`GroupHash`）に入る欄は、`UserID`、`Project`、`Language`、`Editor`、`OperatingSystem`、`Machine`、`Category`、`AIModel`、`Branch`、`Extension` である（`models/duration.go:16-57`）。`Entity`（ファイル）は、プロジェクトの詳細を表示するときだけキーに入り、通常は入らない（`duration.go:285-287`、`models/duration.go:43-46`）。通常の区間には、その区間で最も長く触っていたファイルが 1 つだけ残る。10 分のうち 6 分をファイル A、4 分をファイル B に使うと、B は残らない。作者はこれを、区間の件数を抑えるための妥協としてコメントに書いている（`duration.go:318-325`、`443-458`）。

タイムアウトの既定値は 10 分で、利用者ごとに 1 分から 1 時間の範囲で変えられる。以前の既定値は 2 分だった（`models/user.go:20-23`、`60`、`188-193`）。

**durations は作り直せるキャッシュである。** `durations` 表には、利用者の設定のタイムアウトで計算した区間だけを保存する（`models/duration.go:14-37`、`duration.go:94-98`）。別のタイムアウトやファイル単位の集計を求められたときは、保存された区間を使わずにハートビートから計算し直す（`duration.go:97-109`）。保存された区間より新しい部分は、求められた時点でハートビートから計算して継ぎ足し、境目の 2 つの区間は同じ規則でつなぐ（`duration.go:119-155`、`362-399`）。保存済みの最新より古いハートビートが届いたら、その時刻以降の区間を消す（`duration.go:68-78`）。保存への書き出しは、ハートビートが届いたときに利用者ごとに 12 時間に 1 回まで起動される（`duration.go:25`、`80-86`、`160-206`）。コード内の呼び名も「ephemeral durations」である（`duration.go:182`）。

フィルタは、区間を作った後にかける。先にハートビートを絞ると、別のプロジェクトで作業していた時間が空白に見えなくなり、絞ったプロジェクトの区間が誤って延びるからである（`duration.go:345-348` のコメント）。

**summary は、durations を属性ごとに合計したものである。** 種類（プロジェクト、言語、エディタ、OS、機器、カテゴリ）ごとに、区間の長さをキーの値で合計して秒に直す（`services/summary.go:224-241`、`330-352`、`models/summary.go:93-95`）。ブランチとファイルの合計は保存せず、プロジェクトで絞ったときにだけ計算する（`models/summary.go:52-54`、`summary.go:231-235`）。保存の形は、期間（`from_time`、`to_time`）を持つ `summaries` の行と、`(type, key, total)` を持つ `summary_items` の行である（`models/summary.go:34-68`）。問い合わせでは、保存済みの summary を取り、足りない期間だけを durations から作って合わせる（`summary.go:165-200`）。日次の集計の時刻は設定にある（`config.default.yml:25`）が、そのジョブの実装は読んでいない。

ハートビートの原本は、既定では消さない（`data_retention_months: -1`、`config.default.yml:36`）。

### wakatime-cli（ハートビートを送る側）

**ハートビートの欄は Wakapi の表とほぼ対応する。** 送る JSON の主な欄は、`entity`、`type`、`category`、`project`、`branch`、`language`、`is_write`、`time`（浮動小数の秒）、`lineno`、`cursorpos`、`lines`、`dependencies`、`user_agent` である（`pkg/heartbeat/heartbeat.go:22-57`）。`type` は `file`、`domain`、`url`、`event`、`app` の 5 種である（`pkg/heartbeat/entity.go:11-30`）。ハートビートの同一性は、時刻、カーソル位置、種類、カテゴリ、プロジェクト、ブランチ、対象、書き込みかどうかを連結した文字列で判定する（`heartbeat.go:188-224`）。

**プロジェクトは 4 段階で決める。** 順に、`.wakatime-project` ファイルか設定のプロジェクト対応表、`--project` 引数、バージョン管理のリポジトリからの検出、`--alternate-project` 引数である（`pkg/project/project.go:139-141`）。`.wakatime-project` は、対象のファイルから上へたどって探し、1 行目をプロジェクト名、2 行目をブランチ名として読む。ファイルが空なら、置かれたフォルダの名前がプロジェクト名になる（`pkg/project/file.go:24-56`）。

**ブランチは `git` コマンドを呼ばず、`HEAD` ファイルを読んで決める。** `HEAD` の 1 行目が `ref: ` で始まれば、2 つ目の `/` より後ろをブランチ名にする。`ref: ` で始まらない（detached HEAD の）場合は空になる（`pkg/project/git.go:290-314`）。サブモジュールと worktree は、`.git` ファイルの `gitdir:` と `commondir` をたどって扱う（`git.go:28-150`、`204-265`）。

**送信は既定で 120 秒に 1 回に抑える。** 前回の送信から `heartbeat_rate_limit_seconds`（既定 120）がたっていなければ、API に送らず手元のキュー（BoltDB の `offline_heartbeats.bdb`）に入れる（`pkg/ratelimit/ratelimit.go:21-35`、`cmd/heartbeat/heartbeat.go:276-288`、`USAGE.md:110`、`pkg/offline/offline.go:28-30`）。機器名は `X-Machine-Name` ヘッダで送り、既定ではホスト名である（`pkg/api/option.go:217-224`、`USAGE.md:130`）。

どの操作でハートビートを出すか（ファイルの切り替え、保存、同じファイルでの最短間隔）は、エディタ側のプラグインが決める。プラグインは別のリポジトリにあり、今回は読んでいない。

### arbtt

**標本は「その瞬間の全部の窓」である。** 1 件の記録は、時刻、標本間隔（ミリ秒）、取得した内容の 3 つを持つ（`src/Data.hs:27-31`）。内容は、窓の一覧、最後の入力からの経過時間（ミリ秒）、現在のデスクトップ名である（`Data.hs:33-39`）。窓ごとに、アクティブか、隠れているか、題名、プログラム名、その窓のデスクトップ名を持つ（`Data.hs:41-47`）。X11 では、`_NET_CLIENT_LIST` の全部の窓を列挙し、入力フォーカスのある窓をアクティブとする（`src/Capture/X11.hs:32-64`）。アクティブでない窓の題名まで残すので、「メールを書いている窓の題名には件名しか無いが、別の窓の題名にフォルダ名がある」といった規則が書ける（`categorize.cfg:39-45`）。

**間隔の既定値は 60 秒で、標本は 1 つのファイルに追記し続ける。** 既定の標本間隔は 60 秒、保存先は `~/.arbtt/capture.log` である（`src/capture-main.hs:33-38`、`89-90`）。取得して追記し、間隔だけ眠る、を繰り返す（`src/TimeLog.hs:37-48`）。ファイルは先頭にマジック文字列を持つバイナリで、文字列は直前の標本と同じなら参照で済ませて小さくしている（`TimeLog.hs:27`、`56-58`、`Data.hs:108-113`）。保持期間や分割の処理は、読んだ範囲には無かった。

**分類は保存せず、報告のたびに規則を標本に当てる。** 規則は「条件 `==>` `tag` 名前」の並びで、`分類:値` の形のタグを付ける（`src/Categorize.hs:200-210`、`categorize.cfg:18-50`）。条件に使える変数は、`$title`、`$program`、`$wdesktop`、`$active`、`$hidden`、`$idle`、`$time`、`$sampleage`、`$date`、`$now`、`$desktop` である（`Categorize.hs:436-446`）。`current window` と `any window` で、アクティブな窓か、どれかの窓かを指定する（`Categorize.hs:235-236`）。正規表現の一致部分は `$1` でタグの値に使える（`categorize.cfg:44-50`）。離席も規則の 1 つで、既定の設定では `$idle > 60 ==> tag inactive` と書かれている（`categorize.cfg:16-18`）。`inactive` の付いた標本は、既定のフィルタで集計から外れる（`src/Stats.hs:129`、`Data.hs:58-59`）。

**集計は標本の数え上げである。** 合計時間は、対象の標本の標本間隔の和である（`Stats.hs:182-183`）。タグごとの時間は、そのタグの付いた標本の標本間隔の和である（`Stats.hs:185-189`）。1 つの標本に複数のタグが付けば、それぞれに同じ時間が加算される。区間の報告を求めたときだけ、分類の値が同じで、時刻の差が標本間隔の 2 倍未満の連続する標本を 1 つにまとめ、最後の標本の時刻に標本間隔を足した時刻を終わりとする（`Stats.hs:329-350`）。

標本の精度は間隔で決まる。60 秒の間に窓を切り替えて戻した場合は記録に残らず、標本の時点の窓が 60 秒ぶんとして数えられる（方式からの推論）。

### Timewarrior

**データファイルは 1 行 1 区間のテキストである。** 行の形は `inc <開始> [- <終了>] [# <タグ>...] [# "<注釈>"]` である（`src/IntervalFactory.cpp:60-61`、`src/Interval.cpp:114-139`）。日時は 16 文字の文字列として読む（`IntervalFactory.cpp:74-75`、`81-83`）。`20261214T051500Z` のような ISO 8601 の基本形式（UTC）だと理解しているが、直列化の実装は別のライブラリにあり、確かめていない。属性はタグと注釈だけで、キーと値の組は持たない。

**開いた区間は、終了時刻の無い行である。** 終了のエポックが 0 のときは ` - <終了>` を書かない（`Interval.cpp:122-123`）。開いているかどうかは「開始があり、終了が無い」で判定する（`src/Range.cpp:78-81`）。

**ファイルは区間の開始月で分ける。** 区間は、開始時刻の年と月で決まる `YYYY-MM.data` に入る（`src/Database.cpp:314`、`369-377`）。月をまたぐ区間は分割されず、開始月のファイルに 1 行で入る（`Database.cpp:314` からの推論）。期間を指定した読み出しでは、期間を月ごとに分けて該当するファイルだけを開く（`Database.cpp:404-450`）。ファイル名で並べれば古い順になる（`Database.cpp:537`）。書き出しでは、行を文字列として並べ替えてからファイル全体を書き直す（`src/Datafile.cpp:148-168`）。行は `inc ` と開始時刻で始まるので、文字列の順が時刻の順になる。追加する前に、直列化した行を読み戻して元と一致するかを確かめている（`Datafile.cpp:99-115`）。タグの使用回数は `tags.data` に別に持つ（`Database.cpp:262`、`302-310`）。

**重なりは、書き込みの時点で許さない。** 追加する区間に重なる既存の区間があると、`:adjust` を付けていなければエラーにする（`src/validate.cpp:158-177`）。`:adjust` を付けると、新しい区間を優先し、既存の区間を縮めるか、消すか、2 つに分ける（`validate.cpp:179-235`）。例外が 1 つあり、開いた区間が追跡中のときに新しい開いた区間を始めると、`:adjust` が無くても、追跡中の区間を新しい開始時刻で閉じる。タグが同じなら何もしない（`validate.cpp:126-148`、`src/commands/CmdStart.cpp:63-75`）。したがって、ある時点で開いている区間は高々 1 つで、並行する区間は表せない。

開いた区間が除外の時間帯（昼休みなど）にかかるときは、読み出しの時点で複数の区間に展開して見せ、閉じるときに実際の行に直す（`src/data.cpp:134-190`）。この展開の中身は読んでいない。

### Atuin

**1 行が 1 つのコマンドの区間である。** `history` 表の列は、`id`、`timestamp`、`duration`、`exit`、`command`、`cwd`、`session`、`hostname` で始まり、後から `deleted_at`、`author`、`intent`、`shell`、`author_kind` が足された（`crates/atuin-client/migrations/20210422143411_create_history.sql`、`20230319185725_deleted_at.sql`、`20260224000100_history_author_intent.sql`、`20260709214605_shell.sql`、`20260818000000_history_author_kind.sql`）。`timestamp` が開始時刻、`duration` がナノ秒の長さで、終了時刻の列は無い（`crates/atuin-client/src/history.rs:379-387`）。`(timestamp, cwd, command)` に一意の制約がある（`create_history.sql`）。`hostname` の中身は `ホスト:ユーザー` の組である（`crates/atuin-domain/src/record/cmd_origin.rs:83-98`）。`author` と `intent` は、コマンドを書いたのが人かエージェントかと、その理由を残す欄である（`history.rs:399-410`）。

**開始と終了は、シェルのフックが 2 回のコマンド呼び出しで通知する。** zsh では次の流れになる（`crates/atuin/src/shell/atuin.zsh`）。

1. シェルの起動時に、`atuin uuid` で `ATUIN_SESSION` を作る。入れ子のシェルでは作り直す（30-31 行）。
2. `preexec` で `atuin history start -- <コマンド>` を同期で呼び、標準出力に返った ID を `ATUIN_HISTORY_ID` に入れる。開始時刻をシェルの `EPOCHREALTIME` で覚える（82-88 行）。
3. `precmd` で終了コードを取り、長さをシェルの中で計算して、`atuin history end --exit <コード> --duration=<ナノ秒> -- <ID>` をバックグラウンドで呼ぶ（90-103 行）。

`start` の側は、ID（UUID v7）を発行し、`duration = -1`、`exit = -1` の行を SQLite に保存する（`history.rs:487-499`、`crates/atuin-client/src/history/builder.rs:86-108`、`crates/atuin/src/command/client/history.rs:460-466`）。保存に失敗しても、シェルを止めないためにエラーを無視する。`end` の側は、ID で行を読み、すでに長さが入っていれば何もしない。失敗したコマンドを残さない設定で終了コードが 0 でなければ行を消す。それ以外は終了コードと長さを書き込む。長さが渡されなければ、現在時刻と開始時刻の差を使う（`command/client/history.rs:476-514`）。長さをシェルの中で測って渡すのは、`atuin` の起動にかかる時間を長さに含めないためだと考えられる（コメントは無く、推論である）。

**開いた区間は `duration = -1` の行である。** 構造体のコメントに「実行中は `-1`」とあり、JSON の出力にもそのまま出る（`history.rs:381-387`）。終了のフックが呼ばれなかった行（端末を閉じた場合など）は `-1` のまま残る。それを後から掃除する処理があるかは確かめていない。

**同期に載るのは、閉じた区間だけである。** 同期の単位は、`history` の行ではなく、追記専用の記録（`store` 表）である。記録は `id`、`idx`、`host`、`tag`、`timestamp`、`version`、暗号化した `data` を持ち、`(host, tag, idx)` が一意である（`crates/atuin-client/record-migrations/20231127090831_create-store.sql`、`crates/atuin-domain/src/record/mod.rs:88-117`）。履歴の記録は「作成（履歴 1 件の全体）」か「削除（ID）」のどちらかである（`crates/atuin-client/src/history/store.rs:40-43`）。記録を追記するのは `end` の処理の中だけなので、実行中のコマンドは他の端末に伝わらない（`command/client/history.rs:513-514`）。

**端末をまたぐ識別は、ホストの ID と連番で行う。** 記録の列は「ホストの ID とタグ」の組ごとに 1 本の追記専用の列になり、`idx` はその中の連番である（`record/mod.rs:76-79`、`store.rs:254-279`）。同期の状態は「ホスト、タグごとの最大の `idx`」の表で表す（`record/mod.rs:205-208`）。各端末は自分のホストの列にだけ追記するので、端末どうしで同じ列に書き込んで衝突することがない（列の定義からの推論。同期の実装は読んでいない）。行の側では、`id` が端末をまたいで一意な UUID、`session` がシェルの 1 回の起動、`hostname` が人の読める出どころである。

デーモンを有効にしていると、開始と終了はデーモンへの gRPC に回り、失敗したら手元の SQLite に落ちる（`command/client/history.rs:585-634`）。デーモン側の実装は読んでいない。

### OpenTelemetry のスパンで長い区間を表すときの制約

- **スパンは終了してからエクスポーターに渡る。** 仕様の標準のプロセッサは 2 つとも「finished spans」を渡すと書かれている（`specification/trace/sdk.md:1124-1128`、`1137-1139`）。`OnEnd` は終了時刻が入った後に呼ばれる（`sdk.md:1060`）。OTLP の `Span` では終了時刻が「semantically required」である（`opentelemetry/proto/trace/v1/trace.proto:193-202`）。したがって、開いたままの区間は受信側から見えず、プロセスが落ちると失われる。
- **終了は 1 回だけである。** `End` の後の呼び出しは無視すべきだとされ、終了したスパンは記録を受け付けなくなる（`specification/trace/api.md:650-658`）。「いまのところここまで」という途中経過を同じスパンで送り直す方法は、仕様には無い。
- **開始と終了の時刻は、後から指定できる。** 開始時刻は生成時の引数で、終了時刻は `End` の引数で渡せる（`api.md:411`、`675-676`）。過去の観測からスパンを後で組み立てる使い方（activitylog の Android）は、仕様の範囲内である。
- **親が先に終わっても、子は続けられる。** `End` は子に影響を与えてはならず、終了したスパンを親にすることもできる（`api.md:665-671`）。ただし、仕様は親子を「因果関係のある操作」と説明している（`api.md:415-417`）。「この区間の中にあった」という包含の関係を親子で表すのは、流用である。
- **リンクは生成時に付けるのが望ましい。** 後から付ける API もあるが、サンプラーは生成時の情報しか見ない（`api.md:565-566`、`881-883`）。root を時間で切って前の root にリンクする activitylog の方法は、生成時に相手の ID が分かっているので、この条件に合う。

長い区間についての指針（何時間以上は分けよ、など）は、読んだ節には無かった。

## 分からなかったこと

- activitylog の端末を識別する属性（`agent/resource.go`、Android の `otlp/DeviceInfo.kt`）。デスクトップと Android のスパンを 1 つの時系列に並べるキーが何かは確かめていない。
- activitylog で、題名の変化によって文脈のスパンが実際にどのくらい細かく切れるか。実行していないので件数は分からない。
- activitylog の Android で、`DEVICE_SHUTDOWN` が記録されなかった場合の root の終わり。コードからは起動の時刻まで延びると読めるが、UsageStats が実際にどのイベントを返すかは実機で見ていない。
- Wakapi の日次の集計ジョブと、summary を保存するタイミング。ハートビートの保持期間を設定したときに durations と summary がどう扱われるか。
- WakaTime 本家のサーバーの durations の規則。Wakapi は互換実装であり、本家と一致するかは確かめていない。
- wakatime のエディタのプラグインがハートビートを出す条件（同じファイルでの最短間隔など）。
- arbtt の `capture.log` が長期間でどのくらいの大きさになるか。分割や保持の仕組みが無いことは、読んだファイルの範囲での確認にとどまる。
- Timewarrior の日時の直列化の形式（16 文字であることだけ確認した）と、undo の記録の形式。
- Atuin で `duration = -1` のまま残った行の扱い、`host_id` の生成と保存の場所、同期で記録が衝突したときの処理、サーバー側の保存の形。
- OpenTelemetry のセマンティック規約に、利用者の活動やセッションを表す規約があるか。今回は取得していない。

## 区間の層を作るときに借りられるもの、避けるべきもの

以下は、上の事実からの筆者の提案である。

### 借りられるもの

- **イベントから区間を導出し、区間は作り直せるものとして置く（Wakapi）。** 生のイベントが 48 時間で消えるこの仕様では、Wakapi のように後から全部を作り直すことはできない。ただし、生データが残っているあいだは区間を再計算でき、遅れて届いた区切り（`spec/segment-format.md` の 2.1 節）があれば、その時刻以降の区間を消して作り直す、という Wakapi の手順（`services/duration.go:68-78`）がそのまま使える。
- **区間に、作ったときの規則の値を残す（Wakapi）。** Wakapi は区間ごとにタイムアウトの値を持たせている（`models/duration.go:35`）。離席の閾値や同一判定のキーを後で変えたとき、古い区間がどの規則で作られたかが分かる。
- **離席の開始を最後の入力の時刻にさかのぼらせる（activitylog）。** 判定の時刻で切ると、閾値のぶんだけ active が長くなる。`idle.started` を受けた時点で、閾値を引いた時刻を区間の境目にすればよい。
- **スリープと記録の欠落を、離席とは別の理由として残す（activitylog）。** activitylog は `idle`、`locked`、`sleep`、`logged_out` を区別し、アイドル時間を読めなかった期間は区間を閉じて何も数えない。「離席していた」と「記録できていなかった」を同じ空白にしない、というこのプロジェクトの方針（取れなかったことを記録する）に合う。
- **開いた区間をチェックポイントで保護し、復旧した区間に印を付ける（activitylog）。** 異常終了のあとに閉じた区間へ `recovered` を付けておけば、終了時刻が推定であることが後から分かる。Android の実装のように、開いた区間を ID ごと状態ファイルに持ち越す形（`collect/TrackerState.kt`）は、15 分ごとのバッチと相性がよい。
- **コマンドの区間は、開始時に ID を発行して終了時に渡す（Atuin）。** PID をキーにする activitylog の方式は、`end` が先に届く場合の保留（5 秒）と、同じ PID の開始が重なった場合の打ち切りが要る。ID を環境変数で持ち回る Atuin の方式には、どちらも要らない。長さをシェルの中で測って渡す点も借りられる。
- **コマンドの欄（Atuin）。** `timestamp`、`duration`、`exit`、`cwd`、`session`、`hostname`、`shell`、`author`、`intent` は、エージェントが実行したコマンドを区別する欄まで含んでおり、そのまま区間の属性の候補になる。Atuin を使っている環境では、フックを別に入れず、Atuin の履歴を読むだけで足りる可能性がある。
- **端末ごとに追記専用の列を持つ（Atuin）。** `<device>/` の階層を持つこの仕様と形が近い。端末が自分の階層にだけ書けば、同期で同じファイルを 2 台が書き換えることがない。
- **月ごとのテキストファイルと、終了時刻を省いた行（Timewarrior）。** 長期に残す層を JSONL にするなら、開始月でファイルを分け、月をまたぐ区間は分割しない、という単純な規則が使える。開いた区間を「終了の欄が無い行」で表せば、番兵の値を決めなくて済む。
- **エディタの区間の属性（wakatime-cli、activitylog）。** `entity`、`type`、`project`、`branch`、`language`、`is_write` の組と、`.git/HEAD` を読むだけのブランチの検出は、外部コマンドを呼ばずに実装できる。
- **属性名（activitylog）。** `url.full`、`url.domain`、`code.file.path`、`vcs.ref.head.name`、`process.exit.code` など、OTel の規約に寄せた名前は、後で OTLP に書き出す道を残す。
- **アクティブでない窓の一覧（arbtt）。** 区間の属性にはしないとしても、「そのとき他に何が開いていたか」は、何の作業だったかを後から推定する材料になる。

### 避けるべきもの

- **区間を手元に残さず、外部のトレース基盤だけに置く（activitylog）。** 長期に残して手元のエージェントが引く、という目的に合わない。OTLP は書き出しの形式の 1 つにとどめ、一次の保存は手元に置くほうがよい。
- **終了してからしか書かない区間（OpenTelemetry のスパンをそのまま保存の形にする場合）。** 開いた区間が見えず、落ちると失われる。保存の形では、開始の時点で行を書き、終了で更新するか（Atuin、Timewarrior）、チェックポイントを併用する。
- **1 つの区間に対象を 1 つだけ残す圧縮（Wakapi）。** 10 分のうち 4 分触ったファイルが消える。件数を抑えたいなら、区間を粗くするのではなく、粗い区間と細かい区間を別の層として持つほうが、情報を失わない。
- **最後のハートビートの後を 0 秒とする規則（Wakapi）。** 短い作業が系統的に短く数えられる。このプロジェクトでは窓のフォーカスや離席の開始と終了がイベントとして取れるので、区間の終わりをタイムアウトで推定する必要が少ない。タイムアウトは、終了のイベントが来なかったときの打ち切りにだけ使う。
- **題名を区間のキーに入れる（activitylog）。** 題名に時刻や未読件数が入るアプリでは、区間が細かく切れる。題名は区間の属性にとどめ、キーはアプリ、URL、ファイルなど変化の意味がはっきりしたものにする。
- **重なりを禁止する一本の時間軸（Timewarrior）。** コマンドの実行、前面の窓、離席は同時に成り立つ。区間の種類ごとに別の列を持ち、同じ種類の中でだけ重なりを禁じる形が要る。activitylog が `terminal.command` をフォーカスの階層から外しているのも、同じ理由である。
- **包含を親子の ID で固定する（activitylog）。** 親子を収集の時点で確定させると、離席の閾値を変えたときに子の区間まで作り直すことになる。区間どうしの包含は、時刻の重なりから問い合わせの時点で求められるので、保存する必要は薄い。デスクトップと Android で木の形が食い違っていたことも、固定した階層を保つ手間を示している。
- **一定間隔の標本だけに頼る（arbtt）。** 間隔より短い切り替えが消える。このプロジェクトはイベントを取れるので、標本は「イベントが来ない情報源」の補いにとどめる。
- **番兵の値で開いた区間を表す（Atuin の `-1`）。** 合計や平均を取るたびに除外が要る。作者自身が `Option` にしたいとコメントしている（`history.rs:383-385`）。
