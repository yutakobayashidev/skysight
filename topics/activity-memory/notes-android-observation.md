# Android で前面アプリ以上の文脈を記録する手段

調査日は 2026-12-14。公式ドキュメントの写しは `incoming/android-docs/`、読んだソースは `incoming/` 配下にあり、rev は `incoming/REVISIONS.tsv` に記録した。AOSP のソースは `incoming/aosp/` にある。
実機での動作確認は一切していない。以下の記述は、公式ドキュメントとソースの読解に基づく。

## 結論

- 画面上のテキストと操作（クリック、テキスト変更、選択、ウィンドウ遷移）を他アプリから継続的に受け取れる手段は `AccessibilityService` だけである。`UsageStatsManager` で取れるのは前面の Activity と画面のオンとオフまで、`NotificationListenerService` で取れるのは通知までである。
- API の上では、Computer History と同じ材料（操作イベントと、アクセシビリティのツリー）が Android でも手に入る。`TYPE_VIEW_TEXT_CHANGED` には変更前後のテキストと変更位置が付く。
- 操作イベントまで記録してエージェント向けの記憶にしている OSS は見つからなかった。最も近い ActivityTrace は、ウィンドウ遷移時の画面テキストと通知を端末内の全文検索に入れるところまでで、クリックや入力は記録せず、LLM の要約も持たない。
- サイドロードで使う場合の障害は 3 つある。Android 13 以降の「制限付き設定」の手動解除、「高度な保護機能」をオンにした端末での利用不可、2026 年 9 月から段階的に始まった開発者認証である。Play で配布する場合は、アクセシビリティ API の利用目的の開示と申告が要る。
- 相手のアプリが `accessibilityDataSensitive` を指定したビューは、`isAccessibilityTool` が偽のサービスからは、イベントもノードも見えない。`filterTouchesWhenObscured` を指定したビューとその配下も同じ扱いになる。`FLAG_SECURE` が止めるのはスクリーンショットで、読んだソースにはノードの取得を止める処理がなかった（AOSP のソースで確認。後述）。銀行や認証のアプリで記録が欠ける前提で設計する必要がある。
- 標準のパスワード欄のテキストは伏せ字で返るが、「パスワードを表示」の設定がオン（既定）だと、入力直後の 1 文字が最長 1.5 秒のあいだ平文で返る。パスワード欄の `TYPE_VIEW_TEXT_CHANGED` を記録すると、パスワードを復元できる記録が残る可能性がある（AOSP のソースからの推論。後述）。記録する側で、`isPassword()` が真のイベントとノードを捨てる必要がある。
- `UsageStatsManager.queryEvents` のイベントは 10 日保持され、ディスクへの書き出し（20 分間隔）を待たずに読める（AOSP のソースで確認。後述）。

## 手段ごとの表

「公式」は developer.android.com か Google のヘルプで確かめたこと、「AOSP」は Android 17（タグ `android-17.0.0_r2`）のソースで確かめたことで、根拠の行番号は「AOSP のソースで確かめたこと」の節にある。「未確認」は筆者の一般知識で、今回の資料では裏づけが取れなかったことを指す。

| 手段 | 取れるもの | 権限と有効化の手順 | 制約 | 出典 |
|---|---|---|---|---|
| `UsageStatsManager.queryEvents` | イベント種別は `ACTIVITY_RESUMED`、`ACTIVITY_PAUSED`、`ACTIVITY_STOPPED`、`SCREEN_INTERACTIVE`、`SCREEN_NON_INTERACTIVE`、`KEYGUARD_SHOWN`、`KEYGUARD_HIDDEN`、`DEVICE_STARTUP`、`DEVICE_SHUTDOWN`、`FOREGROUND_SERVICE_START`、`FOREGROUND_SERVICE_STOP`、`USER_INTERACTION`、`SHORTCUT_INVOCATION`、`STANDBY_BUCKET_CHANGED`、`CONFIGURATION_CHANGE`。各イベントにパッケージ名、クラス名、時刻が付く（公式） | マニフェストで `PACKAGE_USAGE_STATS` を宣言し、ユーザーが設定アプリの「使用状況へのアクセス」で許可する（公式） | イベントの保持はリファレンスに「a few days」とだけ書かれている（公式）。実装では 10 日で、日次のファイル単位で消える（AOSP）。Android 11 以降、ユーザーがロック解除していない状態では `null` が返る（公式）。これは起動後の最初のロック解除より前を指す（AOSP）。ポーリングで読む API で、変化の通知は来ない。イベントはメモリ上の統計から返るので、20 分間隔のディスクへの書き出しを待たずに読める（AOSP）。画面内のテキスト、URL、操作は含まれない | [UsageStatsManager](https://developer.android.com/reference/android/app/usage/UsageStatsManager)、[UsageEvents.Event](https://developer.android.com/reference/android/app/usage/UsageEvents.Event) |
| `AccessibilityService` のイベント | 種別は `TYPE_VIEW_CLICKED`、`TYPE_VIEW_LONG_CLICKED`、`TYPE_VIEW_CONTEXT_CLICKED`、`TYPE_VIEW_FOCUSED`、`TYPE_VIEW_SELECTED`、`TYPE_VIEW_SCROLLED`、`TYPE_VIEW_TEXT_CHANGED`、`TYPE_VIEW_TEXT_SELECTION_CHANGED`、`TYPE_WINDOW_STATE_CHANGED`、`TYPE_WINDOW_CONTENT_CHANGED`、`TYPE_WINDOWS_CHANGED`、`TYPE_NOTIFICATION_STATE_CHANGED` など 27 種。クリックやフォーカスなどビュー単位のイベントには、種別、パッケージ名、クラス名、時刻、イベント元のノードが付く。`TYPE_VIEW_TEXT_CHANGED` には変更後のテキスト、変更前のテキスト、開始位置、追加と削除の文字数が付く。`TYPE_WINDOW_STATE_CHANGED` にはイベント元のサブツリーのテキストが付く。`TYPE_NOTIFICATION_STATE_CHANGED` には `Notification` 本体が付く（公式） | サービスを `BIND_ACCESSIBILITY_SERVICE` 付きで宣言し、XML で受け取る種別、対象パッケージ、`notificationTimeout` を指定する。ユーザーが設定アプリの「ユーザー補助」でオンにする（公式） | `View.isAccessibilityDataSensitive()` が真のビューでは、イベントの項目が埋まらないことがある。該当イベントは `isAccessibilityTool` が真のサービスにだけ届く（公式）。別のビューが発生源のイベントにも、該当するビューのテキストは載らない（AOSP）。パスワード欄の `TYPE_VIEW_TEXT_CHANGED` は伏せ字のテキストと実際の文字数を含み、直前に入力した 1 文字が平文で入る場合がある（AOSP。平文が入る条件は推論を含む）。`TYPE_NOTIFICATION_STATE_CHANGED` ではイベント元のノードを取れない（公式）。タッチの座標はイベントに含まれない（未確認） | [AccessibilityEvent](https://developer.android.com/reference/android/view/accessibility/AccessibilityEvent) |
| `AccessibilityService` のツリー | ウィンドウの内容を `AccessibilityWindowInfo` と `AccessibilityNodeInfo` の木として読める。入口は `AccessibilityEvent.getSource()`、`getRootInActiveWindow()`、`getWindows()`、`findFocus()`。ノードからテキスト、`contentDescription`、ビュー ID、クラス名、画面上の矩形、`isPassword()` が取れる（公式） | 上と同じサービスで、XML に `canRetrieveWindowContent="true"` を書く。この指定は XML でしかできない（公式） | 木はアプリが自己申告したもので、ビュー階層と一対一に対応するとは限らない（公式）。ノードは取得した時点の写しで、古くなる（公式）。`accessibilityDataSensitive` のビューは `isAccessibilityTool` が偽のサービスから操作できない（公式）。操作だけでなく、ノードが子の一覧にも検索結果にも出ない。`filterTouchesWhenObscured` を指定したビューとその配下も対象になる（AOSP）。標準のパスワード欄の `getText()` は、同じ文字数の伏せ字（`•`）を返す。「パスワードを表示」の設定がオンだと、入力直後の 1 文字は最長 1.5 秒のあいだ平文で返る。表示に切り替えた欄は `isPassword()` が偽になる（AOSP）。`FLAG_SECURE` の説明はスクリーンショットと非セキュアなディスプレイへの表示を防ぐことだけで、ノードの取得を止めるとは書かれていない（公式）。ソースにも、`FLAG_SECURE` を見てノードの取得を止める処理は見つからなかった（AOSP。検索した範囲は後述） | [AccessibilityService](https://developer.android.com/reference/android/accessibilityservice/AccessibilityService)、[AccessibilityNodeInfo](https://developer.android.com/reference/android/view/accessibility/AccessibilityNodeInfo)、[View](https://developer.android.com/reference/android/view/View) |
| `AccessibilityService.takeScreenshot` | 指定したディスプレイかウィンドウの画像（公式） | XML に `canTakeScreenshot="true"` を書く（公式） | セキュアなウィンドウでは `ERROR_TAKE_SCREENSHOT_SECURE_WINDOW` で失敗する。前回から間隔が短いと `ERROR_TAKE_SCREENSHOT_INTERVAL_TIME_SHORT` で失敗する（公式）。このエラーを返すのはウィンドウを指定する `takeScreenshotOfWindow` で、ディスプレイを指定する `takeScreenshot` はセキュアな内容を伏せて撮る。最短間隔は 333 ミリ秒である（AOSP） | [AccessibilityService](https://developer.android.com/reference/android/accessibilityservice/AccessibilityService) |
| `NotificationListenerService` | 通知の投稿、削除、順位の変化。`onNotificationPosted` に `StatusBarNotification` が渡る（公式）。タイトルと本文は `Notification.extras` から読む（ActivityTrace のソースで確認） | サービスを `BIND_NOTIFICATION_LISTENER_SERVICE` 付きで宣言する（公式）。ユーザーが設定アプリの「通知へのアクセス」で許可する（aw-android のソースが `enabled_notification_listeners` を見ていることで確認） | Android 15 以降、OTP を検出した通知は、信頼されていないアプリのリスナーには内容を伏せて渡される（公式） | [NotificationListenerService](https://developer.android.com/reference/android/service/notification/NotificationListenerService)、[Android 15 の動作変更](https://developer.android.com/about/versions/15/behavior-changes-all) |
| `MediaProjection` | 画面全体か 1 アプリのウィンドウの映像（公式） | セッションごとにユーザーの同意が要る。Android 14 以降を対象にするアプリは、`mediaProjection` 型のフォアグラウンドサービスの権限を宣言する（公式） | 同意を毎回求めるので、常時記録には合わない。Android 15 以降は、共有中の通知内容とパスワード入力が伏せられる（公式） | [Media projection](https://developer.android.com/media/grow/media-projection) |

URL を取る専用の API はない。既存実装はどれも、`AccessibilityService` のツリーからブラウザのアドレスバーのノードをビュー ID で探して読んでいる（次節）。

バックグラウンド実行の条件は手段で異なる。`AccessibilityService` と `NotificationListenerService` はシステムがバインドするサービスで、イベントが来るたびにコールバックが呼ばれるので、アプリ側でフォアグラウンドサービスを立てなくても動く（バインドするのがシステムであることは公式。フォアグラウンドサービスが不要であることは、後述の 3 つの実装がそうしていることからの推定）。`UsageStatsManager` は自分で定期的に読みに行く必要があり、WorkManager の定期ジョブは最短 15 分である（公式: [PeriodicWorkRequest](https://developer.android.com/reference/androidx/work/PeriodicWorkRequest)）。15 分より細かく読むにはフォアグラウンドサービスが要り、型の宣言が必須で、どの型にも当てはまらない用途には `specialUse` がある（公式: [Foreground service types](https://developer.android.com/develop/background-work/services/fgs/service-types)）。

## 既存実装の収集方法

### aw-android（rev `f5accb25`）

収集は 3 つのサービスに分かれている。

- **前面アプリ**（`watcher/UsageStatsWatcher.kt`、`watcher/SessionEventWatcher.kt`）: 最後に保存したイベントの時刻から現在までを `queryEvents` で読み、アプリごとの区間とロック解除のイベントに変換して保存する。旧方式のコードでは `ACTIVITY_RESUMED` と `ACTIVITY_PAUSED` を区間に、`KEYGUARD_HIDDEN` をロック解除に対応させている。読み出しは `AlarmManager.setInexactRepeating` の 1 時間間隔（`INTERVAL_HOUR`）で起動する。ウィジェットの更新からも呼ばれるとコメントにあるが、その呼び出し元と、区間を組み立てる `parser/SessionParser.kt` は読んでいない。
- **ブラウザの URL とタイトル**（`watcher/WebWatcher.kt`）: `AccessibilityService` で `typeWindowContentChanged`、`typeWindowsChanged`、`typeWindowStateChanged` を、対象パッケージを絞らずに受ける（`notificationTimeout` は 100 ミリ秒）。ブラウザ以外のイベントは捨てる。URL はアドレスバーのノードをビュー ID で引いて読む（Chrome と Vanadium と Edge は `url_bar`、Firefox 系は `ADDRESSBAR_URL_BOX` など、Samsung Internet と Opera は固有の ID）。一覧にないブラウザは、https のリンクを開けるアプリを `PackageManager` で調べ、Chromium 型か Gecko 型かを試して覚える。タイトルは `WebView` のノードのテキストから取る。フォーカス中のアドレスバーは読まない。入力途中の文字を訪問として記録してしまう不具合（aw-android#409）への対処だとコメントにある。
- **メディア再生**（`watcher/MediaWatcher.kt`）: `NotificationListenerService` を継承しているが、通知の内容は記録しない（`onNotificationPosted` は空）。通知へのアクセス権があると `MediaSessionManager` から再生中のセッションを読めるので、そのために使っている。15 秒ごとにポーリングし、アプリ、曲名、アーティスト、アルバム、再生状態を記録する。

フォアグラウンドサービス（`BackgroundService`、型は `specialUse`）は収集のためではなく、端末内の HTTP サーバーを動かし続けるために使っている（マニフェストの `PROPERTY_SPECIAL_USE_FGS_SUBTYPE` の説明文による）。配布は Google Play、F-Droid、GitHub のリリースである（README）。

### activitylog の Android（rev `d44e91b8`）

- **前面アプリと画面の状態**（`collect/UsageEventSource.kt`）: `queryEvents` の結果から 7 種（`ACTIVITY_RESUMED`、`SCREEN_INTERACTIVE`、`SCREEN_NON_INTERACTIVE`、`KEYGUARD_SHOWN`、`KEYGUARD_HIDDEN`、`DEVICE_SHUTDOWN`、`DEVICE_STARTUP`）だけを拾う。読み出しは WorkManager の 15 分周期のジョブである（`work/Scheduler.kt`）。
- **ブラウザの URL**（`browser/UrlCaptureService.kt`）: `AccessibilityService` で `typeWindowStateChanged` と `typeWindowContentChanged` を受ける。対象は XML の `packageNames` で Chromium 系の 7 パッケージに絞ってある（`notificationTimeout` は 500 ミリ秒）。イベントが来たら 700 ミリ秒待ち、`rootInActiveWindow` から `url_bar` か `location_bar_status` のノードを探してテキストを読む。フォーカス中なら読まない。同じ値は 5 分間は記録し直さない。読んだ値は端末内のキューのファイルに追記する。
- **突き合わせ**（`collect/ActivityEngine.kt`）: 15 分ごとのジョブで、使用状況のイベントと URL の観測を時刻順に並べ、スパンの階層に変換する。

クリック、テキスト入力、通知は記録していない。Play には出さず、サイドロードで使う前提である（`android/README.md`）。

### ActivityTrace（rev `f9055476`、GPL-3.0、F-Droid で配布）

今回の検索で見つかった中で、画面のテキストを継続的に記録して後から引けるようにしている唯一の実装である。

- **画面のテキスト**（`capture/AccessibilityCaptureService.kt`、`capture/AccessibilityTextExtractor.kt`）: `typeWindowContentChanged`、`typeWindowStateChanged`、`typeNotificationStateChanged` を全パッケージから受ける。`TYPE_WINDOW_STATE_CHANGED` が来たときに、イベント元のノードから下のサブツリーをたどり、各ノードのテキストと `contentDescription` を連結して 1 件の記録にする。上限は深さ 32、1,000 ノード、10 万文字である。`TYPE_WINDOW_CONTENT_CHANGED` ではトーストしか記録しないので、同じ画面でスクロールして現れた内容は入らない。
- **通知**（`capture/ActivityTraceNotificationListener.kt`）: `NotificationListenerService` でタイトル、本文、`bigText`、`subText`、`summaryText`、画像を記録する。
- **除外**: `isPassword()` が真のノードは読み飛ばし、イベント元がパスワード欄ならイベントごと捨てる。ユーザーが指定したアプリも除外する。
- **流量の制御**: 1 秒に 10 イベントまで、同じウィンドウの内容変化は 300 ミリ秒に 1 回まで。同じアプリ、種別、テキストの記録はハッシュで重複を除く。
- **保存と読み手**: 端末内のデータベースに入れ、FTS5 で全文検索する（README）。読み手は人間で、検索画面から引く。LLM の要約も、エージェントに渡す出力もない。インターネットの権限を持たないと README に書かれている。

クリック、テキスト変更、選択のイベントは購読していない。

### mobilerun-portal（rev `11242feb`、旧名 droidrun-portal）

Android 向け computer-use エージェントの端末側アプリで、記録ではなく、エージェントが要求した時点のスナップショットを返す。

- `AccessibilityService` の XML で `canRetrieveWindowContent`、`canTakeScreenshot`、`canPerformGestures`、`flagIncludeNotImportantViews` を指定し、`isAccessibilityTool="true"` を自己申告している。
- ツリーは JSON に直して返す（`core/AccessibilityTreeBuilder.kt`）。ノードごとにビュー ID、クラス名、テキスト、`contentDescription`、矩形、`isPassword`、選択範囲などを持つ。取得の入口は ContentProvider（adb 経由）、端末内の HTTP、WebSocket である（README）。
- イベントとして流すのは通知、アプリの出入り（`APP_ENTERED`、`APP_EXITED`）、電池、ネットワーク、SMS で、クリックや入力は含まない（`events/model/EventType.kt`）。
- スクリーンショットは `AccessibilityService` 経由と `MediaProjection` 経由の両方を持つ（ファイル名から判断。中身は読んでいない）。

サービス本体（`service/MobilerunAccessibilityService.kt`、約 62 KB）は読んでいない。

### 見つからなかったもの

- **Screenpipe の Android 対応**: ない。公式 FAQ は、インストール手順が macOS、Windows、Linux の録画を対象とし、モバイルの画面を継続的に取れるとは考えないよう書いている。リポジトリ（rev `001ff61f`）のファイル一覧で `android` を含むパスは、Tauri のアイコン 21 件だけだった。
- **操作イベント（クリック、入力、選択）を記録してエージェントの記憶にする Android の OSS**: 見つからなかった。試した検索は次のとおりである。
  - GitHub のリポジトリ検索: `android accessibility lifelog`、`android rewind alternative`、`android screen history accessibility`、`android recall accessibility`、`accessibilityservice logger android`、`android memory agent accessibility`、`android activity tracker accessibility llm`、`android screen context mcp accessibility`、`openrecall android`、`android timeline accessibility capture`、`screenpipe android`、`lifelog android`、`android recall`、`ActivityTrace`、および README と説明文を対象にした `AccessibilityService memory android`
  - Web 検索: `github open source Android app AccessibilityService capture screen text continuously personal memory LLM "Rewind" OR "Recall" for Android`、`github android accessibility service records screen content activity log for AI agent memory open source`、`screenpipe Android support accessibility service`
- 検索結果には、スクリーンショットを定期的に撮って OCR する方式の小規模なリポジトリ（`amresalehin/emrecall`、`123Satyajeet123/android-recall`、どちらもスター 0）と、操作を代行するエージェント（OpenPhoneUse、ClosePaw など）が出た。前者は Chronicle と同じ方式で、後者は mobilerun-portal と同じ種類なので、ソースは読んでいない。

## サイドロードと権限の制約（Android のバージョン別）

| 時期 | 変更 | 個人利用のサイドロードアプリへの影響 | 確かめた範囲 |
|---|---|---|---|
| Android 13 | 「制限付き設定」の導入 | ストア以外から入れたアプリは、ユーザー補助などの設定をオンにできない。設定 → アプリ → 対象のアプリ → メニューの「制限付き設定を許可」で解除できる | 解除手順と「Android 13 以降」は Google のヘルプで確認。対象がユーザー補助と通知リスナーであること、ストア向けのインストール API を使わない経路が「サイドロード」と扱われることは Android Authority の記事による |
| Android 14 | `accessibilityDataSensitive` | アプリ側がビューを「アクセシビリティツール専用」にできる。`isAccessibilityTool` が偽のサービスには、そのビューのイベントとノードが渡らない | 属性の意味は View と AccessibilityEvent のリファレンスで確認。イベントとノードが渡らないことは AOSP のソースで確認（後述）。Android 14 のソース（`android-14.0.0_r1`）に実装があることは確認したが、Android 13 にないことは確かめていない |
| Android 15 | 制限付き設定の対象の拡大 | 使用状況へのアクセス、他のアプリの上に重ねて表示、デバイス管理者なども、手動で解除するまで許可できない | Android Authority の記事による。activitylog の README も、使用状況へのアクセスが制限付き設定に含まれると書いている。公式ドキュメントでは確認できなかった |
| Android 15 | 通知の OTP の伏せ字 | `NotificationListenerService` で読む通知のうち、OTP を検出したものは内容が伏せられる | Android 15 の動作変更のページで確認 |
| Android 16 | 「高度な保護機能」（Advanced Protection Mode） | オンにした端末では、提供元不明のアプリのインストールと、そうして入れたアプリの更新が止まる。ユーザー補助サービスは「verified accessibility tools」に限られる。保護を 3 時間だけ一時停止する操作がある | 開発者向けページ（Android 16 で導入、サイドロードの遮断）と Google のヘルプ（アクセシビリティの制限、一時停止）で確認。アクセシビリティの制限が Android 17 からであることは報道の見出しだけを見ており、本文は読めていない |
| 2026 年 9 月〜 | 開発者認証（Android developer verification） | 認証済みの開発者が登録したアプリでないと、認定端末にインストールできない。開始はブラジル、インドネシア、シンガポール、タイで、2027 年に全世界へ広げるとある。対象は Android 8 以降の認定端末。回避するには、開発者向けオプションで「未認証の開発者のアプリを許可」をオンにし、24 時間の待ち時間を経る必要がある | Google のヘルプ 2 ページで確認 |

Google Play で配布する場合は、別の制約がかかる（[Use of the AccessibilityService API](https://support.google.com/googleplay/android-developer/answer/10964491?hl=en) で確認）。

- `isAccessibilityTool` を名乗れるのは、障害のある人の支援を主目的とするアプリだけである。該当しない例として、自動化ツール、アシスタント、監視アプリ、パスワードマネージャーが挙がっている。活動の記録はこの定義に当てはまらない。
- 名乗れないアプリは、アプリ内での目立つ開示と同意の取得、Play Console でのアクセシビリティ利用の申告が要る。申告では、アクセシビリティ経由で集めるデータの種類を答える。
- アクセシビリティ API で「自律的に行動を開始、計画、実行する」ことは、アクセシビリティツール以外には禁止されている。観測だけのアプリはこの条項の対象ではないが、記録を使って操作まで行う構成にすると該当する。

`isAccessibilityTool` は XML に書くだけの自己申告で、既定値は偽である。偽の場合、システムが一定時間後にプライバシーへの影響を知らせる通知を出す。リファレンスには「この基準はインストーラーが定めることがある」と書かれている（[AccessibilityServiceInfo](https://developer.android.com/reference/android/accessibilityservice/AccessibilityServiceInfo) で確認）。サイドロードしたアプリが真を名乗った場合に、`accessibilityDataSensitive` のビューや「高度な保護機能」の判定を通るかは、ドキュメントからは分からない。AOSP の実装は、どちらの判定でも XML の値だけを見ている（「AOSP のソースで確かめたこと」の節）。mobilerun-portal は真を名乗っている。

## AOSP のソースで確かめたこと

公式ドキュメントで決まらなかった 4 点を、AOSP の `platform/frameworks/base` のソースで確かめた。読んだのはタグ `android-17.0.0_r2`（Android 17、コミット `008444ab`）で、一部をタグ `android-14.0.0_r1`（Android 14、コミット `299fe6f5`）と比べた。取得元は android.googlesource.com である。GitHub のミラー `aosp-mirror/platform_frameworks_base` は `main` の先頭が 2025-03-27 のコミットで止まっていたので使わなかった。写しは `incoming/aosp/frameworks/base/`（Android 17）と `incoming/aosp/android-14.0.0_r1/frameworks/base/`（Android 14）にある。

以下のパスは `frameworks/base/` からの相対で、行番号は断らないかぎり `android-17.0.0_r2` のものである。「ソースで確認」はその行を読んで確かめたこと、「推論」は複数の箇所を読み合わせて導いたことを指す。どれも実機では確かめていない。Android 15 と 16、およびメーカーが手を入れた実機のソースは読んでいない。

### `queryEvents` の保持日数と、読めるまでの遅延

保持日数は 10 日である（ソースで確認）。`queryEvents` は日次のファイルだけを読む（`services/usage/java/com/android/server/usage/UserUsageStatsService.java:1137`）。日次のファイルは、開始時刻が現在の 10 日前より古いものが消される（`UsageStatsDatabase.java:116` の `DEFAULT_DAILY_STAT_RETENTION_DAYS = 10`、`:1029-1033`）。Android 14 でも同じ 10 日である（Android 14 の `UsageStatsDatabase.java:933`）。Android 17 では、保護者による管理が有効なユーザーだけ 30 日になる（`UserUsageStatsService.java:98`、`:217-220`）。

消す単位はイベントではなくファイルで、消す処理は日付が替わってファイルを切り替えるとき（`UserUsageStatsService.java:1552`）と初期化のときに走る。したがって、読める最古のイベントの古さは 10 日ちょうどにはならず、前後 1 日ほどの幅が出る（推論）。日次のファイルには 100 個までという上限もある（`UsageStatsDatabase.java:105`、`:337`）。

遅延については、ディスクへの書き出しを待たずに読める（ソースで確認）。報告されたイベントは、ハンドラのメッセージを経て、メモリ上の当日分の統計に足される（`UsageStatsService.java:1439`、`:2587-2588`、`UserUsageStatsService.java:886-907`）。問い合わせは、ディスクから読んだ結果の後ろにメモリ上の統計を連結して返す（`UserUsageStatsService.java:1045-1075`。コメントに、ディスクへの書き込みを減らすためとある）。ディスクへの書き出しは、変更が入ってから 20 分後である（`UsageStatsService.java:176-179` の `FLUSH_INTERVAL`、`:962-964`）。ほかに、日次ファイルの切り替えとシャットダウンのときにも書き出す（`UserUsageStatsService.java:1551`、`UsageStatsService.java:1179-1186`）。20 分という値は Android 14 でも同じである（Android 14 の `UsageStatsService.java:152-155`）。

起動後にユーザーが一度もロック解除していないあいだは、イベントは別のキューにたまり、`queryEvents` は `null` を返す（`UsageStatsService.java:1448-1469`、`:1992-1995`）。ここでのロック解除は起動後の最初の解除（`onUserUnlocking`、`:575-577`）で、画面ロックのたびに `null` になるわけではない。

ソースからは決まらなかったことが 3 つある。1 つめは、イベントの発生から `queryEvents` に現れるまでの実時間である。固定の待ち時間はコードにないが、ハンドラの処理待ちの長さは測っていない。2 つめは、Activity の再開が使用状況のサービスに報告されるタイミングで、報告する側（`ActivityTaskManager`）は読んでいない。3 つめは、メーカーが保持日数や書き出し間隔を変えているかどうかである。

### パスワード欄のテキスト

標準の `TextView` と `EditText` のパスワード欄では、`getText()` は平文でも空でもなく、文字数が同じ伏せ字の列を返す（ソースで確認）。ノードのテキストには、表示用に変換した文字列が入る（`core/java/android/widget/TextView.java:14272-14274`、`:15210-15218`）。パスワード用の変換は、各文字を `•`（U+2022）に置き換える（`core/java/android/text/method/PasswordTransformationMethod.java:179-216`、`:310`）。Android 14 でも同じである（Android 14 の `TextView.java:14439-14447`）。

ただし、入力した直後の 1 文字は平文で返る場合がある（ソースで確認）。「パスワードを表示」の設定がオンのとき、1 文字の入力ごとにその文字へ印が付き、印の付いた文字は変換されずに元の文字が返る（`PasswordTransformationMethod.java:142-151`、`:201-211`）。印は 1.5 秒後、次の入力、フォーカスが外れたときのいずれかで外れる（`:284-289`、`:143`、`:160-169`）。この設定の既定値はオンである（`core/java/android/text/method/TextKeyListener.java:339`）。Android 17 には、タッチ入力と物理キーボードで設定を分ける分岐がある（`:343-347`）。分岐先の `ShowSecretsSetting` は読んでいない。

`TYPE_VIEW_TEXT_CHANGED` のイベントは、パスワード欄でもテキストを含む（ソースで確認）。イベントのテキストにも、変更前のテキストにも、ノードと同じ変換後の文字列が入る（`TextView.java:13971-13974`、`:16738-16740`、`core/java/android/view/View.java:2712-2722`）。開始位置と追加、削除の文字数は実際の値なので、パスワードの長さと編集の位置は分かる（`TextView.java:15253-15260`）。イベントの `isPassword()` は真になる（`:14257-14258`）。

以上から、パスワード欄の `TYPE_VIEW_TEXT_CHANGED` を連続して記録すると、パスワードを 1 文字ずつ復元できる可能性がある（推論）。変更を監視する処理の優先度（100）は、印を付ける処理の優先度（0）より高く、イベントは監視の処理の中で同期的に送られる（`TextView.java:482`、`:7472-7480`、`:16745-16755`、`View.java:9401-9418`）。この順序だと、ある文字を入力したときのイベントには、その文字は伏せ字で、1.5 秒以内に入力した直前の文字が平文で入る。優先度どおりに呼ばれることは、並べ替えの実装（`core/java/android/text/SpannableStringBuilder.java:868-889`）を呼び出し先まで追って確かめたわけではない。イベントを受けてからノードを読み直す実装では、入力したばかりの文字が平文で読める。

`isPassword()` の判定は入力種別ではなく、変換の方式を見ている（`TextView.java:7817-7834`）。目のアイコンなどでパスワードを表示に切り替えた欄は、変換が外れているので `isPassword()` が偽になり、`getText()` は平文を返す（推論）。ActivityTrace のように `isPassword()` だけで除外する実装は、この状態の欄を記録する。

ソースからは決まらなかったことは、標準の `TextView` を使わない欄の挙動である。Compose のテキスト欄、WebView（Chromium）のパスワード欄、アプリが自作したビューは、それぞれの実装がノードに入れる文字列を決めるが、どれも読んでいない。

### `FLAG_SECURE` のウィンドウのノードツリー

読んだ範囲では、`FLAG_SECURE` はノードの取得もイベントの配送も止めない（推論）。アクセシビリティに関係するファイルで `FLAG_SECURE` を参照しているのは、スクリーンショットの処理だけだった（`services/accessibility/java/com/android/server/accessibility/AbstractAccessibilityServiceConnection.java:1422-1435`、`core/java/android/view/AccessibilityInteractionController.java:733-736`）。ノードを探す処理、ウィンドウの一覧、イベントの配送には参照がない。

「参照がない」と言える範囲は、検索した次のファイルに限られる。`services/accessibility/` の `AbstractAccessibilityServiceConnection.java`、`AccessibilityServiceConnection.java`、`AccessibilityWindowManager.java`、`AccessibilityManagerService.java`、`AccessibilitySecurityPolicy.java`、`AccessibilityUserState.java`。`services/core/java/com/android/server/wm/` の `AccessibilityController.java` と `AccessibilityWindowsPopulator.java`。`core/java/android/view/` の `AccessibilityInteractionController.java`、`ViewRootImpl.java`、および `accessibility/` の `AccessibilityNodeInfo.java`、`AccessibilityEvent.java`、`AccessibilityRecord.java`、`AccessibilityWindowInfo.java`、`AccessibilityManager.java`。ここに挙げていないファイルに検査がある可能性は残る。Android 14 では、サーバー側の `AbstractAccessibilityServiceConnection.java` に `FLAG_SECURE` の参照がなく、アプリ側の同じ検査だけがある（Android 14 の `AccessibilityInteractionController.java:616`）。

スクリーンショットの挙動は、API によって異なる（ソースで確認）。ウィンドウを指定する `takeScreenshotOfWindow` は、`FLAG_SECURE` のウィンドウで `ERROR_TAKE_SCREENSHOT_SECURE_WINDOW` を返す（`AbstractAccessibilityServiceConnection.java:1422-1435`）。ディスプレイを指定する `takeScreenshot` はこのエラーを返さず、セキュアな内容を伏せる指定（`SECURE_CONTENT_POLICY_REDACT`）で撮る（`:1537-1545`）。伏せた部分がどう写るかは、描画側を読んでいないので分からない。例外として、`isAccessibilityTool` が真で、かつシステムアプリのサービスは、セキュアな内容も撮れる（`:1586-1590`）。サイドロードしたアプリは該当しない。スクリーンショットの最短間隔は 333 ミリ秒である（`core/java/android/accessibilityservice/AccessibilityService.java:790`、`AbstractAccessibilityServiceConnection.java:1483-1485`）。

ソースからは決まらなかったことは、`FLAG_SECURE` を立てているアプリが、同時に `accessibilityDataSensitive` も指定しているかどうかである。指定していれば、次の項の理由でノードは読めない。

### `accessibilityDataSensitive` の効果の範囲

`isAccessibilityTool` が偽のサービスに対しては、操作だけでなく、イベントとノードも隠される（ソースで確認）。隠し方は次の 4 つである。

- **そのビューが発生源のイベント**: イベントは発生源のビューの値を引き継ぎ（`core/java/android/view/accessibility/AccessibilityRecord.java:169-170`）、サーバーは該当するイベントを、ツールでないサービスには配送しない（`AbstractAccessibilityServiceConnection.java:1872-1875`）。Android 14 でも同じである（Android 14 の同ファイル `:1642`）。
- **別のビューが発生源のイベントに載るテキスト**: 親のビューが発生源の `TYPE_WINDOW_STATE_CHANGED` などには子孫のテキストが載るが、該当する `TextView` は自分のテキストを足さない（`TextView.java:13964-13969`）。Android 17 では、`ViewGroup` も該当する子を飛ばす（`core/java/android/view/ViewGroup.java:3862-3875`）。この `ViewGroup` 側の処理は機能フラグ（`:471-472`）で切り替わり、Android 14 にはない（Android 14 の `ViewGroup.java:3534`）。
- **ノード**: ツールでないサービスからの要求では、該当するビューは子の一覧に入らない（`View.java:16542-16551`、`ViewGroup.java:2657`）。ルートの取得、ビュー ID での検索、テキストでの検索、フォーカスの検索も、該当するビューを返さない（`AccessibilityInteractionController.java:1111-1116`、`:1968`、`:687`、`:854`、`:877`）。ツールかどうかは、要求ごとにサービスのフラグから決まる（`:1118-1122`、`AbstractAccessibilityServiceConnection.java:368-372`）。
- **操作**: アクションの実行は拒否される（`AccessibilityInteractionController.java:998`）。ツールでないサービスが注入したタッチも、該当するビューで捨てられる（`View.java:17432-17439`）。

対象になるビューは、属性を明示したものだけではない（ソースで確認）。属性が既定値（自動）のビューは、`filterTouchesWhenObscured` を指定している場合と、親が対象である場合に、対象になる（`View.java:16589-16603`）。Android 14 でも同じである（Android 14 の `View.java:14902-14910`）。タップジャッキング対策で `filterTouchesWhenObscured` を付けた画面は、アプリの開発者が意図していなくても、その配下ごとツールでないサービスから読めなくなる。

サーバーがツールかどうかの判定に使うのは、サービスの XML に書かれた `isAccessibilityTool` の値である（`core/java/android/accessibilityservice/AccessibilityServiceInfo.java:835-836`、`AbstractAccessibilityServiceConnection.java:368-372`）。読んだ範囲では、インストール元や署名を見る処理はこの経路になかった。したがって、サイドロードしたアプリが真を名乗れば、AOSP の実装では対象のビューが読める（推論）。Play で配布する場合は、前節のポリシーで真を名乗れない。

「高度な保護機能」の判定も、AOSP の実装では同じ値を使う（ソースで確認）。保護がオンのとき、許可されるパッケージは、サービスがシステムアプリのものかツールを名乗っていて、かつ、ツールを名乗らないサービスを 1 つも含まないものである（`AccessibilityManagerService.java:1513-1550`、`:8212-8269`）。ヘルプの「verified accessibility tools」に当たる検証がこの関数の外（Google Play 開発者サービスなど、AOSP に含まれない部分）にあるかどうかは、ソースからは分からない。

ソースからは決まらなかったことが 2 つある。1 つめは、ID を直接指定してノードを取る経路である。この経路は、要求されたビューが表示中かどうかだけを確かめており、該当するビューを除く検査が見当たらない（`AccessibilityInteractionController.java:429-435`）。ツールでないサービスが該当するビューの ID を得る方法があるかどうかは追っていない。2 つめは、Compose や WebView のように、1 つのビューの中に仮想のノードを持つ画面である。判定はビュー単位なので、仮想のノードごとに指定できるかどうかは、それぞれの実装を読まないと分からない。

## 分からなかったこと

- **パスワード欄のテキスト**: 標準の `TextView` については前節で確かめた。Compose、WebView、自作のビューのパスワード欄がノードとイベントに何を入れるかは読んでいない。直前の 1 文字が平文で出るという読みは、実機で確かめていない。
- **`FLAG_SECURE` のウィンドウのツリー**: 読んだソースには、ノードの取得を止める処理がなかった。実機では確かめていない。`FLAG_SECURE` を使うアプリが `accessibilityDataSensitive` や `filterTouchesWhenObscured` を併用している割合は分からない。
- **`accessibilityDataSensitive` を実際に指定しているアプリの範囲**: 銀行や認証のアプリがどの程度使っているかは調べていない。`filterTouchesWhenObscured` を指定したビューも対象になるので、属性の検索だけでは範囲を見積もれない。
- **「verified accessibility tools」の判定方法**: AOSP の実装は XML の自己申告を見ている（前節）。AOSP の外に追加の検証があるかどうかは、ヘルプにも開発者向けページにも書かれていない。
- **制限付き設定の対象の公式な一覧**: バージョンごとにどの設定が対象かを列挙した公式ドキュメントは見つからなかった。表の該当行は二次資料に基づく。
- **開発者認証と adb**: `adb install` で入れる場合に認証が要るか、日本での開始時期がいつかは、読んだヘルプからは分からない。
- **`UsageStatsManager` の遅延の実測**: 保持日数（10 日）と、書き出しを待たずに読めることは前節で確かめた。イベントの発生から `queryEvents` に現れるまでの実時間と、メーカーによる変更の有無は分からない。
- **常時記録の負荷**: 全パッケージの `TYPE_WINDOW_CONTENT_CHANGED` を受けてツリーを読み続けたときの電池と応答性への影響は、測っていない。aw-android のコメントには、ツリーの探索がメインスレッドを塞いで ANR になった事例（aw-android#421）がある。
- **サービスが止められる頻度**: activitylog の README は、メモリ不足やメーカー独自の省電力機能でユーザー補助サービスが止まることがあると書いている。機種ごとの頻度は分からない。
- **ツリーに現れるテキストの網羅性**: WebView、Compose、Flutter、ゲームの画面で、どこまでテキストがノードとして出るかは確かめていない。
- **Play の審査**: 個人の活動記録を目的とするアクセシビリティ利用が申告で通るかは、ポリシーの文面からは判断できない。aw-android は URL 取得のためにアクセシビリティを使ったまま Play で配布されている。
- **読んでいないソース**: aw-android の `parser/SessionParser.kt` と `MainActivity.kt`、mobilerun-portal のサービス本体、ActivityTrace の保存層（暗号化と保持期間）。
