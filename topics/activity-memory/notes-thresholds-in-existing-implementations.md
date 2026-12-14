# 既存の実装は、区間とイベントの閾値をどの値にしているか

調査日は 2026-12-14。`spec/span-format.md` と `spec/segment-format.md` には、既存の実装を調べずに決めた数値と規則がある。このノートは、その項目ごとに、既存の実装が使っている値をソースの行つきで並べ、仕様の値をどうするかの推奨を添える。

## 調べた範囲

根拠のパスは `incoming/` からの相対で書く。rev は `incoming/REVISIONS.tsv` にある。同じ表の中で二度目以降に出るファイルは、ファイル名だけで指す。

| 対象 | rev | 今回読んだ範囲 |
|---|---|---|
| ActivityWatch | 既存ノートと同じ | 既存ノート（`notes-spans-activitywatch.md`）の値を引いた。追加で読んだのは、`aw-webui` の `src/views/Timeline.vue`（同じ rev `f536ac39` から取得）、`aw-watcher-web` の `heartbeat.ts` の 60〜110 行、`aw-watcher-window` の `config.py`、`aw-android` の `BrowserSessionTracker.kt`、`TitleLookupGate.kt`、`AccessibilityNodeTraversal.kt` の定数、`UrlExtraction.kt` の 10〜24 行、`SessionParser.kt` の 276〜350 行 |
| activitylog、Wakapi、wakatime-cli、arbtt、Timewarrior、Atuin | 既存ノートと同じ | 既存ノート（`notes-spans-other-implementations.md`）の値を引いた。追加で読んだのは、activitylog の `rules/rules.go` の 94〜227 行、`config.example.yaml` の 50〜70 行、Chrome 拡張の定数と 180〜200 行、Android の `Privacy.kt` と `UrlCaptureService.kt` の一部、arbtt の `Stats.hs` の `roMinPercentage` |
| OpenChronicle | `bad3a1e8` | `capture/event_dispatcher.py`、`config.py` の全体、`mac-ax-watcher.swift` の 86〜180 行と入力の節、`mac-ax-helper.swift` の定数、`docs/capture.md` の該当節 |
| Screenpipe | `001ff61f` | `screenpipe-a11y` の `config.rs` の既定値、`platform/linux.rs` の入力と窓の監視、`tree/mod.rs` の `TreeWalkerConfig`、`tree/linux.rs` の打ち切り、`platform/macos.rs` は grep だけ。`screenpipe-engine` の `event_driven_capture.rs` の定数、`retention.rs` の既定値、`ui_recorder.rs` の定数。`screenpipe-core/src/pii_removal.rs` の正規表現の一覧。`config.rs`、`tree/mod.rs`、`platform/macos.rs`、`platform/macos/text_buffer.rs`、`budget.rs`、`pii_removal.rs` は今回取得した |
| codex-desktop-linux | `27f764cc` | `record-replay-linux/src/skysight.rs` の定数と削除の関数、`computer-use-linux/src/atspi_tree.rs` の定数 |
| ActivityTrace | `f9055476` | `CaptureLimits.kt`、`AccessibilityTextExtractor.kt`、`AccessibilityCaptureService.kt`、`CaptureIngestor.kt` の重複排除、`accessibility_service_config.xml` |
| Wayluse | `45013293` | `packages/at-spi/atspi_client.c` の上限、`sky-compatible` の `action-settler.ts`、`wayluse-daemon/src/daemon.rs` の `wait_for_tab_quiet` の呼び出し |
| 公式の `@oai/sky`（Linux 版 0.8.5、macOS 版） | `.deb` と `.zip` のハッシュ | `targets/linux/` の `action_settler.js`、`accessibility_tree.js`、`get_window_state.js`。`sky_linux_x64` は文字列の検索だけ。`docs/*.md` と macOS 版の `cua/docs/*.md` は数値と待ち時間の語の検索だけ |
| IRFlow Timeline | `a0af0547` | `computer-history.js`、`computer-history-schema.js`、`computer-history-terminal.js` のコメントと定数、`docs/blog/` の 2 本、`docs/dfir-tips/ai-apps/chatgpt-codex.md`、テストの fixture のイベント |
| Tockler、Selfspy、ulogme、Thyme、GNOME Shell、kactivitymanagerd、plasma-activities-stats、browser-wakatime | 今回取得（`REVISIONS.tsv` の末尾） | 補助の調査に読ませ、報告の主要な行（GNOME Shell の 7 秒と 30 秒、browser-wakatime の既定値と切り方、Tockler の既定値と同一判定、ulogme の 10 秒、KDE の削除の間隔）を筆者が写しで照合した。照合していない行は、報告のままである |
| rrweb、OpenReplay、Chromium の履歴 | rrweb `ec5822da`、OpenReplay `81884078`、Chromium `40719f09` | 同上。筆者が照合したのは、rrweb の `observer.ts:124-130,494`、Chromium の保持の 90 日、題名の 10 回と 5 秒、`visit_duration` の定義、URL の保存形、OpenReplay のクリックの連打の定数である |
| GTK、Qt | 既存の rev | `gtk/gtksettings.c` と `src/gui/kernel/qplatformtheme.cpp` の既定値だけ（今回取得） |

読んでいない範囲は次のとおりである。

- macOS 版の記録器のバイナリ。別の担当が逆アセンブルし、結果を `notes-computer-history-constants.md` に書いた。このノートの「公式（逆アセンブル）」の行は、そのノートの一覧と該当の節から値を写したもので、筆者は命令を読んでいない。
- クリックの対象の特定方法（`segment-format.md` の 5.2 節の 300 ミリ秒）。別の担当が調べている。
- コミットメッセージ、issue、PR。作者の理由は、コードのコメントと同梱のドキュメントからだけ拾った。
- 補助の調査が「読んでいない」と報告したファイル。Tockler の `track-item-service.ts`、Selfspy の `sniff_x.py` の本体、GNOME Shell の `shell-window-tracker.c`、kactivitymanagerd の `src/common/database/`、rrweb の再生側、OpenReplay の `sanitizer.ts` と backend、Chromium の `ShouldUpdateHistory()` の実装と失効処理の本体などである。
- WakaTime の本家のサーバー、Thyme の macOS と Windows の取得。

実行していないことは次のとおりである。どの実装もビルドも起動もしていない。記述はすべてソースとドキュメントの読解による。IRFlow の実測値は、IRFlow の作者が実機で測ったとコメントに書いた値で、筆者は測っていない。

表の「時点」は、その規則が収集のとき（保存する前）に働くか、読むとき（集計や表示）に働くかを示す。「該当なし」は、読んだうえでその機能が無かったことを、「未確認」は、読んでいないか値が分からなかったことを表す。

## A. 区間（`span-format.md`）

### 1. 短い区間を捨てるか、吸収するか、残すか

| 実装 | 値や規則 | 時点 | 根拠 | 作者が書いた理由 |
|---|---|---|---|---|
| ActivityWatch（デスクトップ） | 保存では捨てない。`flood` が 5 秒以下の隙間を埋め、長さ 0 のイベントを捨てる | 読むとき | `notes-spans-activitywatch.md` の 5 節 | 隙間は「どちらの状態だったか分からない時間」 |
| aw-webui のタイムライン | 長さの絞り込みは既定で「すべて」。選択肢は 2、5、10、30 秒、1、2、3、10 分。「似たものをまとめる」は、同じアプリで隙間が 30 秒未満なら 1 本にする（既定は切） | 読むとき | `activitywatch/aw-webui/src/views/Timeline.vue:41-50,170-172,391-394,431` | まとめた後で絞り込む順にしたのは、先に絞ると「長い塊にまとまるはずの短いイベントが落ちた」から（388-390 行） |
| aw-webui の集計 | 短いイベントを除く処理は無い。`merge_events_by_keys` で全部を合計する | 読むとき | `aw-webui/src/queries.ts:804-811` | なし |
| aw-android | 1 秒以下と 24 時間以上の区間を捨てる | 収集 | `activitywatch/aw-android/.../parser/SessionParser.kt:287-288,347` | 24 時間は「壊れたイベント列への備え」。1 秒の理由は書かれていない |
| activitylog | 最小の長さは無い。キーが変わるたびにスパンを閉じて開く | 収集 | `activitylog/agent/internal/tracker/tracker.go:333-351`。`min.?dur`、`too short` で検索して 0 件 | なし |
| Tockler | 保存では捨てず、まとめもしない。表示で、同じアプリの間隔 60 秒未満を 1 本にまとめる（表示の範囲が 4 時間を超えるときだけ） | 収集と、読むとき | `tockler/electron/src/background/watchTrackItems/watchAndSetAppTrackItem.ts:15-34`、`tockler/client/src/components/Timeline/timeline.utils.ts:291-304` | 「この間隔より近い同じアプリの項目は、そのアプリでのひと続きの作業である」（303 行） |
| ulogme | 保存では題名が変わるたびに 1 行を書く。描画で 10 秒未満のイベントを描かない（合計には入れる）。合計が 60 秒未満の分類は描かない | 収集と、読むとき | `ulogme/logactivewin.sh:47-50`、`ulogme/render/index.html:247-249,257` | 「数秒未満のイベントは、集中した活動ではない」（249 行） |
| GNOME Shell のアプリ利用 | フォーカスが 7 秒続くごとに得点を 1 足す。7 秒未満は得点にならず、端数は切り捨てる。区間そのものは保存しない | 収集 | `gnome-shell/src/shell-app-usage.c:41,174-184` | 「7 秒の連続したフォーカスが要る」（41 行）。7 秒にした理由は書かれていない |
| arbtt | 保存は標本のまま。報告で、選んだ時間の 1% 未満のタグを表示しない（既定。`--min-percentage` で変えられる） | 読むとき | `arbtt/src/Stats.hs:72,80,256,300`、`arbtt/src/stats-main.hs:95` | なし |
| Selfspy、Thyme | 区間を保存しない。読むときに入力や標本から区間を作る。最小の長さは無い | 読むとき | `selfspy/selfspy/period.py:27-54`、`thyme/show.go:151-162` | なし |
| Chromium の履歴 | 滞在の下限は無い。確定したナビゲーションごとに 1 行を書く | 収集 | `toolkits/chromium/chrome/browser/history/history_tab_helper.cc:525`。下限は読んだ範囲に無い | なし |
| kactivitymanagerd | 最小の長さは無い。長さ 0 の利用は、得点の計算で 1 分として数える | 読むとき | `kactivitymanagerd/src/service/plugins/sqlite/ResourceScoreCache.cpp:204-214` | 「1 分開いていたのと同じに扱う」（210 行） |
| Timewarrior、Atuin、Wakapi | 該当なし（短い区間を除く処理は読んだ範囲に無い） | | | |

- **仕様の現在の値**: 1 秒未満の `app` と `web` の区間は書かず、前の区間を延ばす（収集のとき）。
- **既存の実装の値の範囲**: 収集で捨てるのは aw-android（1 秒以下）と GNOME Shell（7 秒未満は得点にしない）だけである。区間を保存するデスクトップの実装（ActivityWatch、Tockler、ulogme、activitylog）は、すべて保存では捨てず、読むときに 2 秒〜60 秒の範囲で絞るかまとめる。前の区間に吸収する実装は見つからなかった。
- **推奨**: 収集では捨てない。長さが 0 より大きい区間はそのまま書き、絞り込みとまとめは読むときに行う（ActivityWatch、Tockler、ulogme に合わせる）。読むときの既定は「絞らない」とし、表示の選択肢に aw-webui の値（2 秒から）を使う。aw-android の 1 秒に合わせない理由は 2 つある。1 つは、理由が書かれておらず、UsageStats のイベント列の癖への対処である可能性を否定できないことである。もう 1 つは、この仕様では生のイベントが 48 時間で消えるので、収集で捨てた区間は後から取り戻せないことである。「長さ 0 の区間は書かない」（方針 7）は残す。

### 2. 窓の題名をキーに入れるか、どう持つか

| 実装 | 値や規則 | 時点 | 根拠 | 作者が書いた理由 |
|---|---|---|---|---|
| ActivityWatch（窓） | 題名は `data` に入り、`data` の完全一致が区間の同一性なので、題名が変わると区間が切れる。長さの上限は無い。`exclude_title`（既定は偽）で題名を記録しない設定と、正規表現で除外する `exclude_titles` がある | 収集 | `notes-spans-activitywatch.md` の 2 節、`activitywatch/aw-watcher-window/aw_watcher_window/config.py:13-14` | なし |
| aw-webui | アプリごとの合計と題名ごとの合計を、読むときに `["app"]` と `["app","title"]` でまとめて別々に作る | 読むとき | `aw-webui/src/queries.ts:804-811` | なし |
| aw-android（Web） | キーは URL とブラウザ。題名は 1 つの訪問に 1 つで、最後に見えた題名が残る。題名の読み取りは 500 ミリ秒に 1 回まで、題名が分かった後は 5 秒に 1 回まで | 収集 | `aw-android/.../watcher/BrowserSessionTracker.kt:37-50,85-88`、`TitleLookupGate.kt:5-8` | 「題名はページの読み込みや操作の後にしか届かないことが多いので、URL が変わるまで書き出しを待つ」（37-40 行） |
| activitylog | 文脈のキーに題名が入る。題名が変わるとスパンが切れる。`mask_title` で `[redacted]` に置き換えられる。長さの上限は無い | 収集 | `activitylog/agent/internal/model/model.go:114-132`、`rules/rules.go:111,121-122,197-202` | なし |
| Tockler | 題名とアプリの両方が同じときだけ同じ項目とする。上限は無い。`recordTitles`（既定は真）を偽にすると題名を定数に置き換える | 収集 | `tockler/electron/src/background/watchTrackItems/watchForActiveWindow.utils.ts:81-87`、`tockler/electron/src/recording-settings.shared.ts:18` | なし |
| Selfspy | 窓の行は題名とプロセスの組で一意。上限は無い | 収集 | `selfspy/selfspy/activity_store.py:140-152`、`selfspy/selfspy/models.py:63` | README は、未読件数などを題名から外すと集計しやすいと助言している（137 行） |
| ulogme | 題名の文字列だけがキーである（アプリ名を持たない）。分類は読むときに正規表現で付ける | 収集 | `ulogme/logactivewin.sh:42,48`、`ulogme/render/index.html:371-372` | なし |
| kactivitymanagerd | キーは、アクティビティ、起動したアプリ、対象のリソースの 3 つ。題名はリソースごとに 1 件で、上書きされる（最後が残る） | 収集 | `kactivitymanagerd/src/service/plugins/sqlite/StatsPlugin.cpp:241-267` | なし |
| Chromium の履歴 | 題名は URL の行に 1 つ。上書きは 1 ページ 10 回まで、読み込み中か読み込みの完了から 5 秒以内に限る。長さは 4,096 文字まで | 収集 | `toolkits/chromium/components/history/core/browser/history_constants.cc:19-24`、`toolkits/chromium/third_party/blink/public/mojom/frame/frame.mojom:242-244` | 「題名を頻繁に変えるページから守る」「利用者への通知に使われた題名の変更が履歴に残るのを防ぐ」 |
| Screenpipe | 窓の題名を 200 文字で切る。題名が変わると `WindowFocus` のイベントを出す（区間は持たない） | 収集 | `screenpipe/crates/screenpipe-a11y/src/platform/linux.rs:961-973`、`platform/macos.rs:1555,2386` | なし |
| OpenChronicle | 窓の題名に上限は無い。要素の題名は 200 文字。題名の変化の通知（`AXTitleChanged`）は捨てる | 収集 | `openchronicle/resources/mac-ax-watcher.swift:99,132-140`、`openchronicle/src/openchronicle/capture/event_dispatcher.py:12` | 「雑音が多く、窓とアプリのイベントで足りる」 |
| GNOME Shell、Wakapi、Timewarrior、Atuin | 該当なし（題名を扱わない） | | | |

- **仕様の現在の値**: 題名は `app` の区間の `attrs.titles` に入れ、区間は切らない。重複を除いて最大 20 件。長さの上限は書いていない。
- **既存の実装の値の範囲**: 窓を記録する実装（ActivityWatch、activitylog、Tockler、Selfspy、ulogme）は、すべて題名をキーに入れている。キーに入れない実装（aw-android の Web、kactivitymanagerd、Chromium）は、対象ごとに題名を 1 つだけ持ち、最後の値を残す。題名の一覧を上限つきで持つ実装は見つからなかった。長さの上限は、なし、200 文字（Screenpipe）、4,096 文字（Chromium）である。
- **推奨**: 「最大 20 件の一覧」をやめ、系列を 2 つに分ける。`app` はキーを `bundleIdentifier` だけにして題名を持たせない。新しく `window` の系列を足し、キーを `bundleIdentifier` と `title` にする（ActivityWatch、Tockler に合わせる）。一覧にしない理由は、一覧では「どの題名に何分いたか」が残らず、aw-webui が出している題名ごとの合計を作れないからである。題名で区間が細かく切れる問題は、保存ではなく読むときのまとめ（1 節）で扱う。題名の長さは 4,096 文字で切る（Chromium）。Screenpipe の 200 文字に合わせないのは、理由が書かれておらず、長い文書名やパスを含む題名が切れるからである。題名を記録しない設定（ActivityWatch の `exclude_title`、Tockler の `recordTitles`、activitylog の `mask_title`）に当たるものは、仕様にまだ無いので足す。`web` の `attrs.title` は、最後に見えた題名を 1 つ持つ（aw-android、Chromium）。

### 3. Web の区間の単位

| 実装 | 既定値 | 選択肢 | 時点 | 根拠 | 作者が書いた理由やプライバシーの扱い |
|---|---|---|---|---|---|
| aw-watcher-web | URL の全体（復号したもの）。URL が変わると区間が切れる | 設定は無い | 収集 | `activitywatch/aw-watcher-web/src/background/heartbeat.ts:89-95` | `incognito` の真偽を `data` に入れる |
| ActivityWatch の集計 | 読むときに URL を `$protocol`、`$domain`、`$path`、`$params` に分け、URL、ドメイン、題名のそれぞれで合計する | | 読むとき | `aw-server-rust/aw-transform/src/split_url.rs:4-22`、`aw-webui/src/queries.ts:815-822` | なし |
| aw-android | アドレスバーから読んだ文字列からスキームだけを除く | 設定は無い | 収集 | `aw-android/.../watcher/UrlExtraction.kt:16-21` | 「ブラウザや画面の違いで同じページが別の表記になり、1 つの訪問が 2 つに割れた」 |
| activitylog（デスクトップ） | コードの既定は `full`。同梱の設定例は、全部の活動に `path` を当てている | `full`、`path`（クエリとフラグメントを除く）、`domain`、`none`。規則ごとに指定し、複数が合えば最も厳しいものが勝つ | 収集 | `activitylog/agent/internal/rules/rules.go:97-105,182-191,209-227`、`agent/cmd/activitylog-agent/config.example.yaml:64-66` | プライバシーの規則として定義されている。ユーザー名とパスワードも除く |
| activitylog（Android） | `path` | `full`、`path`、`domain`、`none` | 収集 | `activitylog/android/.../collect/Privacy.kt:8-21,47` | なし |
| Tockler | `full` | `full`、`page`（クエリ、フラグメント、認証情報を除く）、`site`（オリジンだけ）、`none` | 収集 | `tockler/electron/src/recording-settings.shared.ts:1-2,19` | なし |
| browser-wakatime | `domain`（スキームとホストだけ） | `domain`、`url`（加工せず全体） | 収集 | `browser-wakatime/src/config/config.ts:15,159`、`src/utils/getDomainFromUrl.ts:4-8` | 理由は書かれていない。除外は、拒否リスト（既定）か許可リストを URL の全体に当てる（`src/core/WakaTimeCore.ts:67-80`） |
| Chromium の履歴 | URL の全体。クエリとフラグメントを残し、ユーザー名とパスワードだけを除く | 設定は無い | 収集 | `toolkits/chromium/components/database_utils/url_converter.cc:11-17` | シークレットのプロファイルは履歴のサービスを持たない（`history_tab_helper.cc:702-704`） |
| Chromium の「よく見るページ」 | ホストから `www.`、`m.` などを除き、クエリ、フラグメント、ポートを除き、https を http に寄せる。パスは残す | | 収集 | `toolkits/chromium/components/history/core/browser/visitsegment_database.cc:165-193` | 「ホスト名をまとめて重複を避ける」 |
| kactivitymanagerd | リソースの URL の全体。既定で `about:*`、隠しファイル、`/`、`/tmp/*` を除く | | 収集 | `kactivitymanagerd/src/service/plugins/sqlite/StatsPlugin.cpp:102-107` | なし |
| Wakapi | 受け取った `entity` をそのまま使う。種類に `domain` と `url` がある | | | `notes-spans-other-implementations.md` | なし |

- **仕様の現在の値**: `web` のキーは `urlDomain` と `path`。クエリとフラグメントは捨てる。設定は無い。
- **既存の実装の値の範囲**: 既定は 3 つに分かれる。URL の全体（aw-watcher-web、Tockler、Chromium、activitylog のコードの既定）、クエリとフラグメントを除いたもの（activitylog の Android と設定例）、ドメインだけ（browser-wakatime）である。設定を持つ実装（activitylog、Tockler）の選択肢は、どちらも 4 段階で意味が一致している。
- **推奨**: 既定は現在のまま「ドメインとパス、クエリとフラグメントは捨てる」とする（activitylog の Android の既定と、デスクトップの設定例に合わせる）。そのうえで、activitylog の 4 段階（`full`、`path`、`domain`、`none`）を設定として足し、名前もそのまま使う。URL の全体を既定にしない理由は、クエリに検索語やトークンが入るからで、activitylog と Tockler がこの段階をプライバシーの設定として置いていることと合う。ドメインだけを既定にしない理由は、パスを落とすと「どのリポジトリ、どの文書を見ていたか」が残らず、長期の区間を残す目的に足りないからである。パスまでで切る場合、クエリでページを区別するサイト（動画の ID など）は 1 つの区間にまとまる。この場合の区別は `attrs.title` に頼ることになる。ユーザー名とパスワードは、どの段階でも除く（Chromium、activitylog、Tockler）。

### 4. 開いた区間のチェックポイントの間隔と、異常終了後の閉じ方

| 実装 | 開いた区間を保存に反映する間隔 | 異常終了後の閉じ方 | 根拠 | 作者が書いた理由 |
|---|---|---|---|---|
| activitylog（デスクトップ） | 30 秒ごとに、開いているスパンの一覧を `checkpoint.json` に書く | 次の起動で、保存時刻で閉じて `activity.recovered=true` を付ける。最大 30 秒ぶんが失われる | `notes-spans-other-implementations.md`（`agent.go:27,157-163`、`checkpoint.go:36-58`） | 30 秒の理由は書かれていない |
| activitylog（Android） | 15 分ごとのジョブのたびに `state.json` を書く | 開いた区間を ID ごと次のジョブに引き継ぐ | 同上（`StateStore.kt:10-32`） | なし |
| ActivityWatch（デスクトップ） | ポーリング（窓は 1 秒）のたびにハートビートで最新のイベントを伸ばす。Python のクライアントは 10 秒ぶんをためてから送る。サーバーは 15 秒か 100 件でコミットする | 閉じる処理は要らない。最後に届いたハートビートまでの長さが残る | `notes-spans-activitywatch.md` の 2 節と 4 節 | なし |
| aw-android（Web） | 60 秒ごとに調べ、開いた訪問が 5 分に達したら、そこまでを 1 件として書き出して次の区間を始める | 最大 5 分ぶんが失われる | `aw-android/.../watcher/BrowserSessionTracker.kt:6-8,66-83`、`WebWatcher.kt:464-465` | 「メモリにだけ持つ時間の上限。プロセスが `onDestroy` なしで死んだときに失う量を抑える」（6-7 行。`aw-android#429`） |
| Tockler | 反映しない。進行中の項目はメモリにだけあり、窓の変化、アイドル、終了のときに書く | 復旧の処理は見つからなかった。進行中の項目は失われると読める | `tockler/electron/src/background/watchTrackItems/watchAndSetAppTrackItem.ts:13,21-24`（補助の調査の報告） | なし |
| GNOME Shell | 得点を足した後、5 分後の保存を 1 回だけ予約する | 進行中のフォーカスは、次のフォーカスの変化まで数えない | `gnome-shell/src/shell-app-usage.c:60,177-183` | なし |
| kactivitymanagerd | 開始のときに終了が NULL の行を書く | NULL の行を後から閉じる処理は見つからなかった | `kactivitymanagerd/src/service/plugins/sqlite/StatsPlugin.cpp:136-152,163-169`（補助の調査の報告） | なし |
| Timewarrior、Atuin | 開始のときに開いた行を書く（終了を省く行、長さ `-1` の行） | 開いたまま残る | `notes-spans-other-implementations.md` | なし |
| Chromium の履歴 | 訪問の行はナビゲーションの確定で書く。長さは、次のナビゲーションかタブを閉じたときに書く | 長さは既定の 0 のまま残る（列の定義からの推論） | `toolkits/chromium/chrome/browser/history/history_tab_helper.cc:263-269,721-728`、`components/history/core/browser/visit_database.cc:146-209` | なし |
| Selfspy、ulogme、arbtt、Thyme、Wakapi | 該当なし（開いた区間を持たない） | | | |

- **仕様の現在の値**: `open.json` を 30 秒ごとに書き直す。異常終了の後は `savedAt` で閉じ、`recovered` を付ける。
- **既存の実装の値の範囲**: 専用のチェックポイントを持つのは activitylog（30 秒）と aw-android の Web（60 秒ごとに調べて 5 分で切る）である。ActivityWatch のデスクトップは 1〜15 秒で保存に届く。失う量の上限は、30 秒から 5 分の範囲にある。
- **推奨**: 30 秒と、`savedAt` で閉じて `recovered` を付ける規則を変えない（activitylog に合わせる）。30 秒という値そのものの理由は activitylog にも書かれていないので、根拠は「同じ方式の実装が使っている値」にとどまる。aw-android の「5 分で切って書き出す」方式に合わせない理由は、長い区間が 5 分ごとの行に分かれ、読むときにつなぎ直す処理が要るからである。Android で 30 秒ごとに書けない場合は、ジョブのたびに書く（activitylog の Android）。この点は仕様の 9 節にすでにある。

### 5. 離席の閾値の既定値と、境目の置き方

| 実装 | 閾値の既定 | 境目 | 時点 | 根拠 | 作者が書いた理由 |
|---|---|---|---|---|---|
| aw-watcher-afk（Python） | 180 秒。5 秒ごとに調べる | 最後の入力の時刻 | 収集 | `notes-spans-activitywatch.md` の 3 節（`config.py:8-9`、`afk.py:152-160`） | 180 秒の理由は書かれていない |
| aw-watcher-window-wayland | 120 秒（ソースに直書き） | 通知が届いた時刻。最後の入力からの 120 秒は、どちらの区間にも入らない（推論） | 収集 | 同上（`src/main.rs:145-160`、`src/idle.rs:38-68`） | なし |
| awatcher | 180 秒 | Python 版と同じ | 収集 | 同上（`config/defaults.rs:1-6`） | なし |
| activitylog | 180 秒。ロック中と、セッションが無いときも離席とする | 最後の入力の時刻。開いているスパンの開始より前にはしない | 収集 | `notes-spans-other-implementations.md`（`config.go:187-188`、`tracker.go:140-165,193-207`） | なし |
| Tockler | 60 秒。5 秒ごとに調べる | 検出した時刻 | 収集 | `tockler/electron/src/drizzle/worker/queries/settings-service.ts:8`、`tockler/electron/src/background/watchStates/watchForIdleState.utils.ts:8,12-13`（境目は補助の調査の報告） | なし |
| Selfspy | 180 秒。キーかクリックの後、この秒数を在席とみなす | 最後の入力に 180 秒を足した時刻 | 読むとき | `selfspy/selfspy/stats.py:45`、`selfspy/selfspy/period.py:29` | README は「数を大きくすると、少なく大きなセッションになる」とだけ書く（143 行） |
| arbtt | 60 秒。既定の規則が `$idle > 60` の標本に `inactive` を付ける | 標本の時刻 | 読むとき | `notes-spans-other-implementations.md`（`categorize.cfg:16-18`） | なし |
| GNOME Shell | セッションのアイドルの通知（コメントでは 5 分）を使う。アイドルになったら、フォーカスの開始から 30 秒だけを利用として数える | フォーカスの開始に 30 秒を足した時刻 | 収集 | `gnome-shell/src/shell-app-usage.c:48-49,246-258` | 「セッションの通知は 5 分で、この目的には長い。代わりに 30 秒だけを足す」（246-247 行） |
| ulogme | 閾値は無い。スクリーンセーバーが動いていれば題名を `__LOCKEDSCREEN` に置き換える | ロックを検出したポーリングの時刻 | 収集 | `ulogme/logactivewin.sh:20-40` | なし |
| OpenChronicle | 離席の区間は持たない。記録に値するイベントが 5 分無ければセッションを切る | | 収集 | `openchronicle/src/openchronicle/config.py:75-76` | なし |
| Wakapi | 離席ではなくハートビートの間隔。10 分（1 分〜1 時間。旧既定は 2 分） | 最後のハートビートの時刻 | 読むとき | `notes-spans-other-implementations.md` | なし |
| Thyme、kactivitymanagerd、Chromium | 該当なし | | | | |

- **仕様の現在の値**: 閾値の既定値を決めていない（`idle.threshold` と `idleThreshold` の欄だけがある）。境目は、最後の入力の時刻に置く。
- **既存の実装の値の範囲**: 60 秒（Tockler、arbtt）、120 秒（ActivityWatch の Wayland 版）、180 秒（ActivityWatch の Python 版、awatcher、activitylog、Selfspy）。境目は、最後の入力の時刻（ActivityWatch の Python 版、awatcher、activitylog）と、検出した時刻（Tockler、ActivityWatch の Wayland 版、ulogme）に分かれる。
- **推奨**: 既定値を 180 秒と仕様に書く（ActivityWatch の Python 版、awatcher、activitylog、Selfspy の 4 つが一致している）。境目は現在のまま最後の入力の時刻に置く。180 秒の理由を書いた実装は無かったので、根拠は「最も多くの実装が使う値」である。読むときに閾値を変えられるようにするには、在席と離席の区間ではなく入力の時刻そのものが要る（Selfspy の方式）。この仕様の生データは 48 時間で消えるので、その方式は取れない。区間に `idleThreshold` を残す現在の形（Wakapi が区間にタイムアウトを持たせるのと同じ）で足りる。

### 6. ファイルの分割単位と保持

| 実装 | 分割 | 保持の既定 | 根拠 | 作者が書いた理由 |
|---|---|---|---|---|
| Timewarrior | 区間の開始月ごとのテキストファイル。月をまたぐ区間は分けない | 消す処理は読んだ範囲に無い | `notes-spans-other-implementations.md`（`Database.cpp:314,369-377`） | なし |
| ulogme | 1 日 1 ファイル。日の境目は 7 時 | 消す処理は見つからなかった | `ulogme/logactivewin.sh:63`、`ulogme/rewind7am.py:5-22` | 「深夜 3 時の作業は前の日の活動に数える」（9-10 行） |
| Tockler | 1 つの SQLite。項目は、手元の日付の 0 時で 2 つに分けて書く | `retentionDays: 0`（すべて残す）。設定すると 6 時間ごとに調べ、日の始まりで切る | `tockler/electron/src/drizzle/worker/queries/trackItem.db.util.ts:14-20,35-68`、`tockler/electron/src/recording-settings.shared.ts:22`、`tockler/electron/src/app/retention.ts:8-21`（補助の調査の報告） | 「日を丸ごと残す」（`retention.ts:10`） |
| ActivityWatch | 1 つの SQLite。長い区間は分けない。実験中の同期の形式は、圧縮後 1 MiB か 1 日でセグメントを確定する | 消す処理は無い | `notes-spans-activitywatch.md` の 4 節と 7 節 | なし |
| kactivitymanagerd | 1 つの SQLite | 4 か月（`keep-history-for`。0 なら消さない）。起動時と 12 時間ごとに消す | `kactivitymanagerd/src/service/plugins/sqlite/StatsPlugin.cpp:93-97,119,485-524` | 「再起動しない人のために、ときどき実行する。1 日 2 回で十分」（94-95 行） |
| GNOME Shell | 1 つの XML ファイル | 得点が低く、最後の利用が 1 週間より前のアプリを、起動時の読み込みで消す | `gnome-shell/src/shell-app-usage.c:434-456,711` | 「一覧をきれいに保ち、ビッグブラザーにならないため」（55-56 行） |
| Chromium の履歴 | 1 つの SQLite | 90 日。サブフレームの訪問は 3 日早く消す | `toolkits/chromium/components/history/core/browser/history_backend.h:209-211`、`expire_history_backend.cc:42-54` | サブフレームは「履歴の大半を占めうるので、早く消すと場所を大きく節約できる」 |
| Wakapi | データベースの表 | 消さない（`data_retention_months: -1`） | `notes-spans-other-implementations.md` | なし |
| Selfspy、arbtt、Thyme、Atuin | 1 つのファイル（SQLite、バイナリ、JSON） | 消す処理は見つからなかった | 各ノートと補助の調査の報告 | なし |
| OpenChronicle | 要約は日ごとの Markdown（`event-YYYY-MM-DD.md`）。収集のバッファは 1 件 1 ファイル | 要約を消す設定は読んだ範囲に無い。バッファは 12 節 | `openchronicle/src/openchronicle/config.py:83-90` | なし |
| 公式の Computer History | 10 分ごとのディレクトリ（生のイベント） | 12 節 | `notes-computer-history-macos.md` | |

- **仕様の現在の値**: 開始の月ごとの JSONL。月をまたぐ区間は分けない。区間は消さない。
- **既存の実装の値の範囲**: 分割は、なし（多数）、日（ulogme）、月（Timewarrior）。日をまたぐ区間を日で分けるのは Tockler だけである。保持は、消さない（ActivityWatch、Wakapi、Tockler の既定、Timewarrior ほか）、1 週間（GNOME Shell）、90 日（Chromium）、4 か月（KDE）である。
- **推奨**: 月ごとの分割と「月をまたぐ区間は分けない」は変えない（Timewarrior に合わせる）。保持は、既定を「消さない」のままにし、月数で指定する任意の設定を足す（Tockler の `retentionDays: 0`、KDE の `keep-history-for`、Wakapi の `data_retention_months` と同じ形）。消す単位は月のファイルにする。Tockler が「日を丸ごと残す」としているのと同じ考えで、ファイルの途中を書き換えずに済む。OS に組み込まれた記録（GNOME、KDE、Chromium）が既定で消すのに対し、時間の記録を目的にした道具（ActivityWatch、Tockler、Wakapi、Timewarrior）は既定で消さない。この仕様は後者の目的なので、既定で消さないほうに合わせる。

## B. イベント（`segment-format.md`）

### 7. 文字入力をまとめる間隔

| 実装 | 値や規則 | 時点 | 根拠 | 作者が書いた理由 |
|---|---|---|---|---|
| 公式の Computer History（macOS、逆アセンブル） | 最後の文字入力から 750 ミリ秒で 1 件にする。マウスの押下、文字入力でないキー、対象（プロセスと窓）の変化で打ち切る。Control か Command を伴うキーと制御文字は文字入力に数えない。それ以外のキーは 250 ミリ秒後に単独の 1 件になる。端末の変化も 750 ミリ秒でまとめる | 収集 | `notes-computer-history-constants.md` の 4 節と 5 節（確かさは「直接」） | バイナリなので理由は無い |
| 公式の記録の実測（IRFlow） | 「キー入力のまとまりごとに 1 件を出し、どれも欄の全体の値を持つ。2 文のプロンプトが約 40 行になる」。途中の状態が全部出るわけではない（「evnt」から「evn」を経て「events」に直す例で、間の状態が欠けている）。時刻は秒精度なので、間隔は記録から直接には測れない | 収集 | `skysight/irflow-timeline/electron/parsers/ai-history/computer-history.js:772-776,789-791` | IRFlow の作者の観察で、公式の説明ではない |
| IRFlow の fixture | `keyboard.text_input` の時刻の間隔は 12 秒と 3 秒。fixture は作られたデータなので、間隔の根拠には使えない | | `skysight/irflow-timeline/tests/fixtures/.../segments/2026-08-14T05-20-00Z/events.jsonl` の id 7〜9 | |
| OpenChronicle | 最後のキー入力から 5.0 秒で 1 件を出す。打ち続けている場合は 60 秒で強制的に出す。クリックとフォーカスの移動でも出す。Cmd か Ctrl を伴うキーと移動のキーは、入力として数えない。出すのは打った文字ではなく、欄の最終的な値である | 収集 | `openchronicle/resources/mac-ax-watcher.swift:167-176,225-229,292-301,581-587` | 「5 秒は製品の仕様に合わせた。文の途中の短い間で、1 つの『何かを打った』という意図が分かれないだけの長さ」。生のキー入力を残さないのは「キーロガーの形を避ける」ためと、IME の変換途中を拾わないため（153-161 行） |
| OpenChronicle（値の変化） | `AXValueChanged` は 3.0 秒のデバウンスの後に画面を取る | 収集 | `openchronicle/src/openchronicle/config.py:28`、`capture/event_dispatcher.py:11,118-126` | 「入力中に 1 打鍵ごとに取るのを防ぐ」（`docs/capture.md:29`） |
| Screenpipe | 最後のキー入力から 300 ミリ秒で 1 件を出す（`text_timeout_ms`）。50 ミリ秒ごとに調べる。Backspace は直前の 1 文字を消す | 収集 | `screenpipe/crates/screenpipe-a11y/src/config.rs:79-80,228`、`platform/linux.rs:329-368,440-455` | 「入力のひと続き（burst）ごとに 1 行」（`screenpipe-engine/src/ui_recorder.rs:1822`）。300 の理由は書かれていない |
| Screenpipe（画面の取得） | キー入力、入力の切れ目、クリップボードを契機にした取得は、1,500 ミリ秒に 1 回まで | 収集 | `screenpipe/crates/screenpipe-engine/src/event_driven_capture.rs:624-633` | 間引かないと「打ち続ける間、1 打鍵ごとにスクリーンショットと木の読み取りが連なった」（`#4844`） |
| rrweb | まとめない。`input` のイベントごとに欄の全体の値を記録する。値が前回と同じなら出さない。`sampling.input: 'last'` にすると、確定（`change`）のときだけ記録する | 収集 | `rrweb/packages/rrweb/src/record/observer.ts:479-497`、`rrweb/packages/types/src/index.ts:297-298` | 「同じ操作から出る別々のイベントの重複を除く」（`rrweb/docs/observer.md:100`） |
| OpenReplay | 入力欄の値を約 120 ミリ秒ごとに調べ、変わっていれば出す（補助の調査の読みでは 30 ミリ秒の周期の 4 回に 1 回）。確定のときに、ためらいの時間と入力にかかった時間を付けた 1 件を別に出す | 収集 | `openreplay/tracker/tracker/src/main/modules/input.ts:219-235,283-297`、`main/app/ticker.ts:7,44` | 「JS による変更も含めて、あらゆる入力の変化を追う唯一の方法」（218 行） |
| activitylog（VS Code、Neovim） | 編集のイベントは 2 秒に 1 回まで | 収集 | `notes-spans-other-implementations.md` | なし |
| browser-wakatime | クリックとキー入力を、待ち 1 分、最大 5 分のデバウンスでハートビートにする（補助の調査の報告） | 収集 | `browser-wakatime/src/wakatimeScript.ts:3-4,14-27` | なし |
| ActivityTrace、codex-desktop-linux、Wayluse | 該当なし（文字入力のイベントを取らない） | | | |

- **仕様の現在の値**: 同じ要素への変化を 1 件にまとめる。最後の変化から 1 秒、フォーカスの移動、送信のキーで書き出す。
- **既存の実装の値の範囲**: 入力の値そのものを記録する実装は 120 ミリ秒（OpenReplay）、300 ミリ秒（Screenpipe）、750 ミリ秒（公式）。「何を打ち終えたか」を 1 件にしたい実装は 5 秒（OpenChronicle）である。1 秒を使う実装は見つからなかった。
- **推奨**: 750 ミリ秒にする（公式に合わせる）。この仕様は公式の記録の形を写すことを方針にしており、公式の値が分かった以上、ほかの実装の値を選ぶ理由が無い。IRFlow の観察（2 文で約 40 件、途中の状態は一部だけ）とも矛盾しない。書き出しの契機も公式に合わせ、現在の 2 つ（フォーカスの移動、送信のキー）にクリック（マウスの押下）を足す。修飾キーを伴うキーを文字入力に数えない規則も足す（公式と OpenChronicle が一致している）。打ち続けたときの上限（OpenChronicle の 60 秒）は公式に無いので足さない。AT-SPI の `object:text-changed` で取る場合は、IME の変換途中が届くかを実装で確かめる必要がある（OpenChronicle が欄の最終的な値を読む理由がこれである）。

### 8. フォーカスや AX の変化のデバウンス

| 実装 | 値や規則 | 時点 | 根拠 | 作者が書いた理由 |
|---|---|---|---|---|
| 公式の Computer History（macOS、逆アセンブル） | 窓の切り替え（`focusedWindowChanged`）は 250 ミリ秒、選択テキストの変化は 500 ミリ秒、選択行などの変化は 250 ミリ秒。どれも最後の通知から数え、通知の種類と対象の組ごとに別々に待つ。クリックは解放の 250 ミリ秒後に書く | 収集 | `notes-computer-history-constants.md` の 6 節と 10 節（確かさは「直接」） | バイナリなので理由は無い |
| Screenpipe | フォーカスの変化から 300 ミリ秒待って木を読む（`tree_debounce_ms`。木の取得そのものは既定で切）。Windows と macOS では、アプリか窓の切り替えの後 750 ミリ秒待ってから画面を取る。取得どうしの最短の間隔は 200 ミリ秒。Linux の前面の窓は 200 ミリ秒ごとのポーリングで調べる | 収集 | `screenpipe/crates/screenpipe-a11y/src/config.rs:66-67,223-224`、`screenpipe-engine/src/event_driven_capture.rs:55-56,592`、`screenpipe-a11y/src/platform/linux.rs:987` | 値の理由は書かれていない |
| ActivityTrace | 窓の内容の変化（`TYPE_WINDOW_CONTENT_CHANGED`）は、パッケージとクラス名の組ごとに 300 ミリ秒に 1 回まで。全体で 1 秒に 10 イベントまで。サービスの `notificationTimeout` は 500 ミリ秒 | 収集 | `activitytrace/app/src/main/java/com/activitytrace/capture/CaptureLimits.kt:6-7`、`AccessibilityCaptureService.kt:50,120-121`、`activitytrace/app/src/main/res/xml/accessibility_service_config.xml` | なし |
| OpenChronicle | フォーカスとアプリの切り替え、クリックはすぐ取る。値の変化は 3 秒のデバウンス。取得どうしは 2 秒あける（フォーカスの変化は除く）。同じ窓では 5 秒あける（同上）。同じ種類、アプリ、題名のイベントは 1 秒以内なら捨てる | 収集 | `openchronicle/src/openchronicle/capture/event_dispatcher.py:6-20,56-59,90-96,160-176`、`config.py:28-31` | 「クリック、値の変化、フォーカスの変化が続く連発で、200 ミリ秒に 5 枚を書かないため」（18-20 行）。既定値で「1 日の作業で数百件」（`docs/capture.md:34`） |
| activitylog（Chrome 拡張） | 窓のフォーカスの変化を 150 ミリ秒待つ | 収集 | `activitylog/extensions/chrome/background.js:19,183-199` | 「ブラウザの窓の間の切り替えで、一瞬だけ『どの窓にもフォーカスが無い』が届く環境がある」 |
| activitylog（Android） | 内容の変化が続く間は待ち、700 ミリ秒静かになってから URL を読む。`notificationTimeout` は 500 ミリ秒 | 収集 | `activitylog/android/.../browser/UrlCaptureService.kt:34-37,88` | 「内容の変化はまとまって届くので、落ち着いてから 1 回読む」 |
| aw-android | `notificationTimeout` は 100 ミリ秒。題名の読み取りは 500 ミリ秒に 1 回まで | 収集 | `activitywatch/aw-android/mobile/src/main/res/xml/accessibility_service_config.xml:6`、`TitleLookupGate.kt:5-12` | 「木をたどる処理はサービスのメインスレッドで動き、内容の変化は 100 ミリ秒ごとに届く」 |
| Wayluse と公式の `@oai/sky`（Linux） | 操作の後、次の操作か観測の前に 100 ミリ秒あける（`post_action_sleep_ms`。既定値は両者で同じ） | 操作のとき | `wayluse/upstream/packages/sky-compatible/src/backend/action-settler.ts:11`、`chatgpt-linux/.../@oai/sky/dist/project/cua/sky_js/src/targets/linux/action_settler.js`（1 行に圧縮されたファイル） | 「入力の操作の後の最短の静かな時間」（Wayluse のコメント）。記録ではなく操作の側の値である |
| Wayluse（ブラウザ） | 操作の後、タブの木のノード数が落ち着くのを 300〜600 ミリ秒まで待つ | 操作のとき | `wayluse/upstream/packages/wayluse-daemon/src/daemon.rs:408-420,1150,1184,1428,1513` | なし |
| 公式の Computer Use のドキュメント | 状態の取得は「適切な時間だけ自動で待つ」と書かれ、数値は無い。ブラウザの入力は「250 ミリ秒以内にフォーカスを確立して確かめる」 | 操作のとき | `chatgpt-macos/.../@oai/cua/docs/tinysky-alt-core-cua-repl-mac.md:249`、`tinysky-alt-core-node-repl-mac.md:313` | 依頼にあった「約 1 秒」「最大 5 秒」という記述は、検索した範囲（`second`、`timeout`、`settl`）では見つからなかった |
| rrweb | DOM の変化はコールバックごとにすぐ出す。時間でのデバウンスは無い | 収集 | `rrweb/packages/rrweb/src/record/mutation.ts:149-152` | なし |
| codex-desktop-linux | 該当なし（60 秒ごとのスナップショットで、通知を購読しない） | | `codex-desktop-linux/record-replay-linux/src/skysight.rs:36` | |

- **仕様の現在の値**: フォーカスの変化から 250 ミリ秒待ち、その間の変化をまとめて 1 回だけ木を読む。
- **既存の実装の値の範囲**: フォーカスの変化の後に木を読むまでの待ちは、0（OpenChronicle）、250 ミリ秒（公式）、300 ミリ秒（Screenpipe）、750 ミリ秒（Screenpipe の Windows と macOS の画面の取得）。内容の変化の間引きは、300 ミリ秒（ActivityTrace）、700 ミリ秒（activitylog の Android）、3 秒（OpenChronicle）である。
- **推奨**: 250 ミリ秒を変えない。仕様を書いた時点では根拠が無かったが、公式の値と一致していた。選択の変化については、仕様に待ち時間が書かれていないので、公式の値（選択テキスト 500 ミリ秒、選択行など 250 ミリ秒）を足す。待ちを「通知の種類と対象の組ごと」に持つ点も公式に合わせる。全体で 1 つの待ちにすると、別の要素の通知が互いを取り消すからである。仕様は、フォーカスの変化が無いまま内容だけが変わる場合の規則を持っていない。公式は、端末のアプリ以外では値の変化の通知を購読していないと読める（同ノートの 6 節。推論）ので、足さないのが公式に合う。

### 9. アクセシビリティの木の上限と、要素の値の上限

| 実装 | ノード数 | 深さ | 文字数 | 時間 | 要素の値 | 超えたとき | 根拠 | 作者が書いた理由 |
|---|---|---|---|---|---|---|---|---|
| 公式の記録の実測（IRFlow） | 未確認 | 未確認 | 1 つのアプリの最大の全体の木は、Slack の 53,590 文字、Chrome の 6,814 文字、Telegram の 144 文字。1 件のイベントでは「約 106K 文字まで観測した」 | | 端末の値は見えている範囲だけで、先頭に `[truncated to visible range]` が付くことがある | 未確認 | `skysight/irflow-timeline/electron/parsers/ai-history/computer-history-schema.js:193-197,277`、`computer-history.js:344-348`、`computer-history-terminal.js:16-22` | 木の大きさは「アプリの種類ではなく UI ツールキットで決まる」 |
| 公式の Computer History（macOS、逆アセンブル） | 総数の上限は読めていない。子は要素ごとに 100 まで | 200 | 記録の経路に、行数と文字数の上限は見つかっていない | | 1,000 文字を超えたら、見えている範囲の先頭から 1,000 文字を取り、前に `[truncated to visible range] ` を付ける。選択した項目は 12 件まで | 値は切る。木は未確認 | `notes-computer-history-constants.md` の 6〜8 節（値の切り詰めは「直接」。子と深さは、定数は直接、記録の経路で使われるかは推論） | バイナリなので理由は無い |
| IRFlow（読む側の道具） | | | 画面のテキストの表示は既定で 64 × 1024 文字、1 件の中身は 1024 × 1024 文字で切る | | | 末尾に、切った文字数を書く | `computer-history-schema.js:278-279`、`computer-history.js:114-120` | 記録器ではなく解析の道具の上限である |
| 公式の `sky_linux_x64` | 上限がある。値は未確認 | 上限がある。値は未確認 | 未確認 | | 未確認 | エラーにする（「AT-SPI accessibility tree exceeded its node limit」「…its depth limit」の文字列がある。X11 の木にも同じ 2 つがある） | `chatgpt-linux/.../@oai/sky/bin/linux/sky_linux_x64` の文字列 | 文字列からの推論で、動かしていない |
| 公式の `@oai/sky` の木の整形（Linux） | 上限は無い。100 文字を超えるか改行を含む文字列は、同じ要素の中で後ろに並べる | | | | | | `chatgpt-linux/.../targets/linux/accessibility_tree.js`（1 行に圧縮されたファイル。末尾の関数 `u`） | なし |
| codex-desktop-linux（記録） | 160 | 10 | | | | 打ち切る | `codex-desktop-linux/record-replay-linux/src/skysight.rs:47-49,1609-1610` | 書かれていない。アプリの一覧は 40 件まで |
| codex-desktop-linux（操作） | 既定 1,000、指定で 10,000 まで | 既定 32、指定で 64 まで | | 10 秒と猶予 2 秒 | 4,096 文字（`MAX_TEXT_READBACK_CHARS`） | 木を打ち切って `truncated` を立てる。値は `truncated` を立てる | `codex-desktop-linux/computer-use-linux/src/atspi_tree.rs:117,122-131,2390-2414` | 「大きな木は指定したときだけ。既定と 10 秒の期限は変えない」（123 行） |
| ActivityTrace | 1,000 | 32 | 100,000 | | | 黙って止める | `activitytrace/app/src/main/java/com/activitytrace/capture/AccessibilityTextExtractor.kt:49-54,71-101` | なし |
| Wayluse | 1,024 | 24 | | | | 打ち切る | `wayluse/upstream/packages/at-spi/atspi_client.c:10-11,361,488` | なし |
| Screenpipe | 5,000 | 35 | 50,000 | 250 ミリ秒。要素 1 つの読み取りは 200 ミリ秒 | フォーカスのある入力欄は 1,000 文字、クリックした要素は 500 文字、名前と説明は 200 文字 | `truncated` を立て、理由（ノード数か時間）を記録する。文字列は切る | `screenpipe/crates/screenpipe-a11y/src/tree/mod.rs:540-553,631-638`、`tree/linux.rs:626-640,1343-1351`、`platform/macos.rs:2476-2485,2711-2713` | 「入力欄には長めの文字列を許す」（2713 行） |
| OpenChronicle | | 100（以前は 8） | | アプリごとに 3 秒 | 木の中の値は 1,000 文字、クリックと入力の要素の値は 2,000 文字、要素の題名は 200 文字 | 末尾に `...` か `…` を付ける | `openchronicle/resources/mac-ax-helper.swift:32-34,176,206-208`、`mac-ax-watcher.swift:86-102`、`config.py:48-49` | 深さ 8 では Electron のアプリで「窓の枠とサイドバーの見出ししか取れなかった」。深さ 100 で会話の全体が取れた。「30 までは下げてよい。20 より下げない」（`docs/capture.md:42-48`） |
| aw-android | 2,000（子の読み取りの回数） | 64 | | | | 止める | `activitywatch/aw-android/.../watcher/AccessibilityNodeTraversal.kt:15-27` | 「実際のツールバーと WebView は根から約 20 段以内にある。64 を超えるものは異常」「幅の広い木は深さの上限だけでは防げない」 |
| OpenReplay | | | 属性の値は 100,000 文字を超えたら空にする。クリックと入力のラベルは 100 文字 | | | | `openreplay/tracker/tracker/src/main/app/observer/observer.ts:423`、`main/utils.ts:96-99` | 「切れたか複数行の文字列は、その要素ではなく入れ物のものである」 |
| rrweb | 文字数の上限は見つからなかった | | | | | | 補助の調査が `mutation.ts` と `rrweb-snapshot` を検索 | |

- **仕様の現在の値**: `ax.text` は 64 KiB で切り、最後の行に `[truncated]` と書く。要素の `value` は 16 KiB。ノード数と深さの上限は無い。
- **既存の実装の値の範囲**: ノード数は 160 から 5,000（指定で 10,000）、深さは 10 から 200、文字数は 50,000 から上限なし。要素の値は 500 から 4,096 文字で、公式は 1,000 文字である。64 KiB と 16 KiB を記録器の上限に使う実装は見つからなかった。64 × 1024 文字は IRFlow の表示の既定値と同じだが、IRFlow は公式の記録で約 106K 文字のイベントを観測しており、公式の記録の経路に文字数の上限が無いという逆アセンブルの結果と合う。
- **推奨**: 公式の値が読めた項目は公式に合わせ、読めなかった項目だけをほかの実装から取る。
  - 要素の `value`: 1,000 文字を超えたら、見えている範囲の先頭から 1,000 文字を取り、`[truncated to visible range] ` を前に付ける（公式）。対象は、文字を持つ役割（公式では `textArea`、`textField`、`staticText`）の要素である。16 KiB は根拠が無かった。1,000 文字は、Screenpipe のフォーカスのある入力欄と、OpenChronicle の木の中の値とも一致する。
  - 子の数と深さ: 要素ごとに子は 100 まで、深さは 200 までにする（公式の定数。記録の経路で使われているかは、逆アセンブルでも推論にとどまる）。
  - ノードの総数: 公式の値は読めていない。上限を置くなら 1,000（指定で 10,000 まで）にする。codex-desktop-linux の操作側（AT-SPI）と ActivityTrace の 2 つが 1,000 で一致し、Wayluse の 1,024 もほぼ同じである。codex-desktop-linux の記録側の 160 に合わせない理由は、OpenChronicle が「浅い上限では Electron のアプリの本文に届かない」と実例つきで書いているからである。1,000 で Slack のような大きな木（53,590 文字）が切れるかは確かめていない。
  - `ax.text` の文字数: 上限を置かない（公式の記録の経路に、行数と文字数の上限は見つかっていない）。64 KiB は根拠が無く、公式が実際に出した約 106K 文字のイベントを切ることになる。超えたときの扱いは、ノードの総数で打ち切った場合に印と理由を残す（codex-desktop-linux、Screenpipe）。公式の Linux 版のようにエラーにすると、木が大きいアプリの記録が丸ごと欠ける。読み取りの時間の上限は仕様に無い。常駐の記録器の値は、Screenpipe の 250 ミリ秒と OpenChronicle の 3 秒である。

### 10. 差分をやめて全体を書く条件

| 実装 | 値や規則 | 根拠 | 作者が書いた理由 |
|---|---|---|---|
| 公式の Computer History（macOS、逆アセンブル） | 差分になるのは、呼び出し元が差分を許し、直前の木があり、窓の ID が同じときである。`window.changed` は常に全体を書く。時間や行数による切り替えは無い。差分が全体より長ければ全体に戻す仕組み（行数の予算は、新しい木の行数）があるが、記録の経路はこれを無視する | `notes-computer-history-constants.md` の 7 節と 9 節（確かさは「直接」） | バイナリなので理由は無い |
| 公式の記録の実測（IRFlow） | `ax` を持つイベントの 58% が差分だった。イベントの 43% は `ax` を持たない | `skysight/irflow-timeline/electron/parsers/ai-history/computer-history.js:47-48`、`computer-history-schema.js:250` | |
| 公式の Computer Use のドキュメント | 「適切なときは」直前の木からの差分を返す。条件の数値は無い。スクリーンショットだけを取った後は、全体の木を取り直すよう指示している | `chatgpt-macos/.../@oai/cua/docs/tinysky-alt-core-cua-repl-mac.md:203` | 「トークンの効率のため」 |
| rrweb | 変化が多いときに全体へ切り替える規則は、読んだ範囲に無い。全体を取るのは、開始のとき、定期の取り直し（`checkoutEveryNth`、`checkoutEveryNms`。既定は無し）、API の呼び出しの 3 つである。ドキュメントの例は 200 イベントごと、5 分ごと | `rrweb/packages/rrweb/src/record/index.ts:71-72,233-240,589,678-683`、`rrweb/guide.md:214-216,234,273` | 「すべてのイベントを保存したくないとき」のための設定で、「ほとんどの場合は設定しなくてよい」（`guide.md:214-216`） |
| Screenpipe | 差分は書かない。内容のハッシュが前回と同じなら取得を捨てる。ただし、最後の書き込みから 30 秒たてば書く | `screenpipe/crates/screenpipe-engine/src/event_driven_capture.rs:1147-1160` | なし |
| OpenChronicle | 差分は書かない。内容の指紋（アプリ、題名、フォーカスのある値、見えているテキスト、URL）が直前と同じなら捨てる | `openchronicle/src/openchronicle/capture/scheduler.py:132-135,181-186,247-257` | 「変わらない画面（ロック画面、止めた動画）が同じ内容のイベントを出し続け、バッファを埋める」（`docs/capture.md:40`） |
| 公式の `@oai/sky`（Linux）、Wayluse、codex-desktop-linux、ActivityTrace | 該当なし（常に全体を返す） | `notes-oai-sky.md` | |

- **仕様の現在の値**: 差分の行数が全体の行数の半分を超えたら、差分をやめて `fullTree` を書く。
- **既存の実装の値の範囲**: 「半分」に当たる規則を持つ実装は見つからなかった。公式の Computer Use は「差分が全体より長ければ全体」とし、公式の記録はその判定もしない。rrweb は量ではなく、件数か時間で定期に全体を取り直す。
- **推奨**: 「半分」の規則をやめ、公式の規則に置き換える。`window.changed` は常に `fullTree` を書く。それ以外のイベントは、直前の木があり、窓が同じなら `diffFromPrevious` を書く。公式の記録に合わせるなら、行数による切り替えは持たない。差分が全体より長いときに全体を書く規則（公式の Computer Use の側の規則）を足すかは、仕様を決める人の判断になる。足しても、読む側は `mode` を見て読むだけなので互換は崩れない。それとは別に、公式に無い規則を 1 つ足す必要がある。区切り（10 分）の中で最初に `ax` を書くときは、必ず `fullTree` にする。この仕様では区切りが 1 つずつ別々に届きうる（`segment-format.md` の 2.1 節）ので、前の区切りの木が無いと差分を読めないからである。rrweb の定期の取り直しと同じ考えである。

### 11. クリックなどのイベントの重複排除と間引き

| 実装 | 値や規則 | 時点 | 根拠 | 作者が書いた理由 |
|---|---|---|---|---|
| 公式の記録の実測（IRFlow） | クリックは `clickCount` を持つ。「macOS は、ダブルクリックの間隔に収まる間 `clickCount` を増やし続ける」。10 分の区切り 1 つで、連番は 2,374 進んだのに残ったイベントは 329 件、抑止の件数は 13 件だった。作者は、書かれなかった分を「閾値未満の動き、除外したアプリ、まとめた入力」と推定している | 収集 | `skysight/irflow-timeline/electron/parsers/ai-history/computer-history.js:32-37,440-445` | 推定であり、公式の説明ではない |
| rrweb | クリックは間引かず、重複も除かない。マウスの移動は 50 ミリ秒に 1 点で、500 ミリ秒ごとにまとめて 1 件にする。スクロールは 100 ミリ秒、窓の大きさは 200 ミリ秒 | 収集 | `rrweb/packages/rrweb/src/record/observer.ts:124-130,219-286,361,380-391` | 「1 件に位置がたまりすぎて大きくなるのを防ぐ」（`rrweb/docs/observer.md:88`。同じ文は 20 ミリ秒と書いており、コードの 50 と食い違う） |
| OpenReplay | クリックは 1 回ごとに 1 件を出す。連打（同じラベルを 300 ミリ秒未満の間隔で 3 回以上）と、反応の無いクリック（1,234 ミリ秒以内に DOM が変わらない）は、別の導出したイベントとして検出する。マウスの移動は約 210〜240 ミリ秒ごとに最後の 1 点、スクロールは約 180 ミリ秒ごと | 収集 | `openreplay/tracker/tracker/src/main/modules/mouse.ts:303-337,347`、`webworker/detectors/clickRage.ts:17-18`、`webworker/detectors/deadClick.ts:19` | なし |
| Screenpipe | クリックはボタンの押下ごとに 1 件。macOS は OS のクリック数（`MOUSE_EVENT_CLICK_STATE`）を写す。マウスの移動は既定で記録せず、記録する場合は 5 ピクセル動くごと。スクロールは 1 つの動作を 1 件にまとめる | 収集 | `screenpipe/crates/screenpipe-a11y/src/platform/linux.rs:786-814`、`platform/macos.rs:1256-1265,2261`、`config.rs:222,227` | 移動は「量が多い」 |
| OpenChronicle | クリックは OS のイベントごとに出す。ただし、その後の画面の取得は、同じ種類、アプリ、題名の組で 1 秒以内なら捨てる | 収集 | `openchronicle/src/openchronicle/capture/event_dispatcher.py:90-96` | 8 節のとおり |
| ActivityTrace | 同じアプリ、種類、テキストの組は 2 秒以内なら捨てる。全体で 1 秒に 10 イベントまで | 収集 | `activitytrace/app/src/main/java/com/activitytrace/capture/CaptureIngestor.kt:18,89-95`、`CaptureLimits.kt:7,26-45` | なし |
| activitylog（Chrome 拡張） | 同じ内容の報告は 1 秒以内なら送らない | 収集 | `activitylog/extensions/chrome/background.js:18,141` | なし |
| GTK | ダブルクリックの間隔は 400 ミリ秒、距離は 5 ピクセル | | `toolkits/gtk/gtk/gtksettings.c:326-342` | なし |
| Qt | ダブルクリックの間隔は 400 ミリ秒 | | `toolkits/qtbase/src/gui/kernel/qplatformtheme.cpp:621-622` | なし |

- **仕様の現在の値**: 重複排除と間引きの規則を書いていない。`mouse.clickCount` の決め方も、Linux については書いていない。
- **既存の実装の値の範囲**: クリックそのものを間引く実装は無い（rrweb、OpenReplay、Screenpipe）。間引くのは、マウスの移動（50〜240 ミリ秒）、スクロール（100〜180 ミリ秒）と、クリックを契機にした画面の取得（1〜2 秒）である。
- **推奨**: クリック、ショートカット、送信は 1 回ごとに 1 件を書き、間引かない（rrweb、OpenReplay、Screenpipe に合わせる）。マウスの移動とスクロールは、公式の 12 種類に無いので記録しない。`mouse.clickCount` は、公式では OS が数えた値（`mouseEventClickState`）である。Linux では evdev から生の押下しか得られないので、記録器が数える。同じボタンの押下が 400 ミリ秒以内に続いたら数を増やす（GTK と Qt の既定値）。GTK の距離の条件（5 ピクセル）は、Wayland では座標が取れないので使わない。公式は、文字を持つ要素（`staticText`、`textArea`、`textField`）の上の左クリックを記録せずに抜ける分岐を持つ（`notes-computer-history-constants.md` の 10 節。意図は推論）。この規則を写すかは、クリックの対象を決める規則と一緒に決める必要がある。

### 12. 生データの保持期間

| 実装 | 値や規則 | 根拠 | 作者が書いた理由 |
|---|---|---|---|
| 公式の Computer History | 172,800 秒（48 時間。逆アセンブルで直接確認）。基準は区切りの終わりで、開始から最長 48 時間 10 分残る。消すのは、サービスの起動時、記録の開始時、区切りの切り替え時で、タイマーは無い。記録もアプリも止まっていれば残り続ける（36 時間ぶんの 90 個の区切りが、最後の書き込みから 3 日後にも残っていたという IRFlow の実測と合う）。要約と Codex の記憶は、この処理では消えない | `notes-computer-history-constants.md` の 2 節、`skysight/irflow-timeline/docs/dfir-tips/ai-apps/chatgpt-codex.md:124,191,205` | バイナリなので理由は無い |
| OpenChronicle | 収集のバッファは 168 時間（7 日）で消す。ただし、要約に取り込み済みのものに限る。スクリーンショットは 24 時間で外す。全体で 2,000 MB を超えたら古いものから消す | `openchronicle/src/openchronicle/config.py:34-44`、`docs/capture.md:106-116` | 「スクリーンショットは 1 件の約 77% を占めるが、いま使う処理が無い。24 時間で外すと、7 日の保持が現実的になる」 |
| Screenpipe | 自動の削除は既定で切。入れたときの既定は 14 日で、既定のモードは画像と音声のファイルだけを消し、データベースの行は残す | `screenpipe/crates/screenpipe-engine/src/retention.rs:55-64,85-92` | なし |
| codex-desktop-linux | 画面の記録のファイルを 6 時間で消す。イベントの区切りを消す処理は、読んだ範囲では確認できなかった | `codex-desktop-linux/record-replay-linux/src/skysight.rs:39,1816-1823` | なし |
| Chromium の履歴 | 90 日 | 6 節 | |
| rrweb | 記録器は保存しない。定期の取り直しを使うと「最後の 200〜400 イベントだけを残す」使い方ができる | `rrweb/guide.md:253` | |
| ActivityWatch、Wakapi、Selfspy、ulogme | 消さない | 6 節 | |

- **仕様の現在の値**: 生のセグメントは 48 時間で消す。設定で変えられる。
- **既存の実装の値の範囲**: 6 時間（codex-desktop-linux の画像）、48 時間（公式）、7 日（OpenChronicle）、14 日（Screenpipe を有効にしたとき）、消さない。
- **推奨**: 48 時間を変えない（公式に合わせる）。仕様の 9 節の「同梱物では確認できていない」は、逆アセンブルで確認できたので直す。あわせて、基準を区切りの終わりにすることと、消す時機（起動時、記録の開始時、区切りの切り替え時）を公式に合わせて書く。公式に無い規則として、消す条件に「要約に取り込み済みであること」を足すかは判断が要る（OpenChronicle はこの条件を持つ）。足せば、要約器が止まっていた間の生データを要約する前に消さずに済むが、要約器が止まり続けると生データが 48 時間を超えて残る。

## C. 一覧に無かった項目

仕様を通読して、依頼の一覧に無い「独自」の数値と規則を 3 つ拾った。クリックの対象を決める規則（`segment-format.md` の 5.2 節の 1〜4）は、別の担当が調べているので含めない。

### 13. ドラッグと判定する条件

| 実装 | 値や規則 | 根拠 |
|---|---|---|
| 公式の Computer History（macOS、逆アセンブル） | 押下と解放の位置の距離が 6.0 ポイント以上ならドラッグ。押していた時間は見ない | `notes-computer-history-constants.md` の 10 節（確かさは「直接」） |
| GTK | ポインタが 8 ピクセル動いたらドラッグを始める（`gtk-dnd-drag-threshold`）。長押しは 500 ミリ秒 | `toolkits/gtk/gtk/gtksettings.c:424-429,935-942` |
| Qt | 10 ピクセル動くか、500 ミリ秒押し続けたらドラッグを始める（`StartDragDistance`、`StartDragTime`） | `toolkits/qtbase/src/gui/kernel/qplatformtheme.cpp:623-626` |
| Screenpipe | ドラッグ中の動きを、マウスの移動と同じ扱いにする（5 ピクセルごと。既定では記録しない）。ドラッグのイベントは作らない | `screenpipe/crates/screenpipe-a11y/src/platform/macos.rs:1256-1265` |
| rrweb、OpenReplay | 該当なし（押下、解放、移動を別々に記録する） | 11 節 |

- **仕様の現在の値**: 押下から解放までに 300 ミリ秒以上あり、その間にポインタが動いたとき。
- **既存の実装の値の範囲**: どれも距離で判定する（公式 6 ポイント、GTK 8 ピクセル、Qt 10 ピクセル）。時間の条件を持つのは Qt だけで、500 ミリ秒の「どちらかを満たせば」である。300 ミリ秒を使う実装は見つからなかった。
- **推奨**: 時間の条件をやめ、距離だけで判定する（公式に合わせる）。300 ミリ秒の条件を残すと、素早いドラッグ（項目の並べ替えなど）がクリックとして記録される。公式が比べるのは押下と解放の 2 点の距離で、途中の移動の合計ではない。Linux では evdev の相対移動を足し合わせて 2 点の差を求めることになる。その単位は機器の刻みで、画面のポイントと一致しない。6 という値が実機で妥当かは確かめていないので、この値は「公式の値を、単位の違いを承知で流用したもの」と仕様に書く。座標が取れる環境（`PointerLocator` など、別の担当の調査）では、その座標で 6.0 を比べる。

### 14. 秘密らしい文字列の判定の規則

| 実装 | 値や規則 | 根拠 |
|---|---|---|
| 公式の Computer History（macOS、逆アセンブル） | 正規表現ではなく手書きの走査で、JSON に符号化した 1 行の全体に掛ける。`sk-` の後に英数字 20 以上、`AKIA` で始まる 20 文字、`bearer` と空白の後に 16 文字以上、6 つのキーワード（`token`、`password`、`api_key`、`api-key`、`apikey`、`secret`）と `=` か `:` の後の 8 文字以上の値、検査和の合う 13〜19 桁の数字 | `notes-computer-history-constants.md` の 12 節（確かさは「直接」。検査和が Luhn であることだけ推論） |
| Screenpipe | 正規表現の一覧で置き換える。クレジットカード（4 桁 × 4）、AWS のアクセスキー（`AKIA` と 16 文字）、`authorization` か `bearer` の後の 20 文字以上、各社の API キー（OpenAI、Anthropic、GitHub、Stripe、Slack など）、`SECRET`、`TOKEN`、`KEY`、`PASSWORD` を含む環境変数への代入、JWT、秘密鍵のヘッダー、認証情報つきの URL などがある | `screenpipe/crates/screenpipe-core/src/pii_removal.rs:55-212` |
| OpenReplay | 入力欄の既定は、値を送らず長さだけを送る。数字が 4 桁続く値とメールアドレスは伏せる。パスワード欄は常に隠す | `openreplay/tracker/tracker/src/main/modules/input.ts:127-130,152-172` |
| rrweb | パスワード欄だけを既定で伏せる。文字数を保ったまま `*` に置き換える | `rrweb/packages/rrweb/src/record/index.ts:160-162`、`rrweb/packages/rrweb-snapshot/src/utils.ts:292` |
| OpenChronicle、ActivityTrace | パスワード欄だけを扱う。文字列の中身は調べない | `openchronicle/resources/mac-ax-watcher.swift:58-60,102`、`activitytrace/.../PrivacyFilter.kt:14` |
| activitylog | 題名が正規表現に合えば題名を伏せる（設定例は `password` と「パスワード」） | `activitylog/agent/cmd/activitylog-agent/config.example.yaml:62-63` |

- **仕様の現在の値**: 公式と同じ 5 つの文字列に置き換える。判定の規則は「独自」とだけあり、中身を書いていない。
- **推奨**: 判定の規則を公式の 5 つの条件に合わせる（上の表の 1 行目。詳細は `notes-computer-history-constants.md` の 12 節）。欄ごとではなく、符号化した 1 行の全体に掛ける点も合わせる。公式の規則から漏れる鍵（`sk-proj-` のように途中にハイフンが入るもの、`ghp_` など別の接頭辞のもの）を足すかは、公式との一致と安全のどちらを取るかの判断になる。足す場合、対象の種類は Screenpipe の一覧（`pii_removal.rs:93-186`）が参考になる。ただし Screenpipe は商用ライセンス（`screenpipe/LICENSE.md` の冒頭）なので、正規表現をそのまま写すわけにはいかない。接頭辞と桁数は各社が公開している形式から書く。

### 15. サスペンドをイベントの間隔から推定する閾値

| 実装 | 値や規則 | 根拠 |
|---|---|---|
| activitylog | 標本の間隔が、30 秒とポーリング間隔の 10 倍の大きいほうを超えたら、その間をスリープとする | `notes-spans-other-implementations.md`（`agent/agent.go:85`、`tracker.go:308-330`） |
| ActivityWatch | 明示の検出は無い。ハートビートの間隔が `pulsetime`（窓は 2 秒）を超えると区間が切れ、隙間として残る | `notes-spans-activitywatch.md` の 9 節 |
| Tockler | OS のサスペンドと復帰の通知を使う。間隔からの推定はしない | `tockler/electron/src/background/watchStates/watchForPowerState.ts:8-16`（補助の調査の報告） |
| GNOME Shell、Selfspy、Thyme、kactivitymanagerd | 該当なし（サスペンドを扱う処理は見つからなかった） | 補助の調査の報告 |

- **仕様の現在の値**: 「イベントの間隔が空いたことからの推定は、サスペンドの通知が取れない環境の補いにだけ使う」とあり、閾値を書いていない。
- **推奨**: 推定の規則は、一定間隔の刻みがあって初めて成り立つ（activitylog は 1 秒の標本を持つ）。この仕様の記録器はイベントで動くので、刻みに使えるのは `open.json` の 30 秒の書き直しだけである。activitylog の式をそのまま当てると、閾値は 300 秒（30 秒の 10 倍）になる。この値は式を流用した結果で、30 秒の刻みで妥当かを確かめた実装は無い。まずサスペンドの通知（ログインマネージャの D-Bus）を主とし、推定の閾値は、通知が取れない環境が実際に見つかってから決めるのがよい。

## 根拠が見つからなかった項目

- **公式の記録器の値のうち読めていないもの**: ノードの総数の上限、`selectedText` の上限、子 100 と深さ 200 が記録の経路で使われているか（`notes-computer-history-constants.md` が未読か推論としている項目）。公式の Linux 版（`sky_linux_x64`）の木の上限の値も読めていない。
- **差分をやめる「半分」**（10 節）: 当たる規則を持つ実装が無かった。公式の規則に置き換えることを推奨した。
- **`ax.text` の 64 KiB と `value` の 16 KiB**（9 節）: 記録器の上限として使う実装が無かった。公式は、前者に上限が無く、後者は 1,000 文字である。
- **題名の一覧の「最大 20 件」**（2 節）: 一覧で持つ実装が無かった。
- **短い区間の「1 秒未満を前の区間に吸収」**（1 節）: 吸収する実装が無かった。1 秒で捨てる実装（aw-android）はあるが、理由は書かれていない。
- **値の理由**: 180 秒（離席）、30 秒（チェックポイント）、300 ミリ秒（Screenpipe の 2 つの値と ActivityTrace）、160 ノードと深さ 10（codex-desktop-linux）は、どれも値だけがあり、理由は書かれていなかった。コミットメッセージと issue は読んでいないので、そこに理由がある可能性は残る。
- **ドキュメントの「約 1 秒」「最大 5 秒」**: 公式の `docs/*.md` を `second`、`timeout`、`settl`、数値と単位の組で検索したが、見つからなかった。見つかった数値は、`post_action_sleep_ms` の既定 100 ミリ秒（JavaScript）と、ブラウザの入力の前の 250 ミリ秒（ドキュメント）だけである。
