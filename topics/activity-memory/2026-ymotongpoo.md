# activitylog: Collect ActivityWatch-like desktop and Android activity and send it to Grafana Cloud over OTLP

GitHub リポジトリ（Apache-2.0）、2026

https://github.com/ymotongpoo/activitylog

- ymotongpoo

対象は rev `d44e91b8` の `README.md` と `docs/design.md`、エージェントのソースの一部である。

## どんなもの？

- ActivityWatch と同じ種類の活動（前面アプリ、ウィンドウタイトル、AFK、ブラウザのタブ、エディタのファイル、シェルのコマンド）を集め、OpenTelemetry の Traces、Metrics、Logs として OTLP で送るアプリ一式。
- GUI を持たない。可視化は Grafana（Tempo、Mimir、Loki）に任せる。
- 対象は macOS、Linux（GNOME のデスクトップと、ウィンドウシステムのないサーバー）、Android。
- 構成は、Go 製の常駐エージェントと、そこへ生データを送る拡張群（Chromium 拡張、VS Code 拡張、Neovim プラグイン、zsh と bash のフック、GNOME Shell 拡張）である。

## 先行研究と比べてどこがすごいの？

- ActivityWatch は独自のサーバー、独自のイベント形式、独自の Web UI を持つ。activitylog はこの 3 つをすべて OpenTelemetry と Grafana の既存の仕組みに置き換えた。保存、検索、ダッシュボード、アラートを自前で作っていない。
- 区間をトレースの階層で表す。ActivityWatch ではウィンドウ、AFK、ブラウザのバケットが別々にあり、重ね合わせは問い合わせ時に行う。activitylog は収集の時点で親子関係を確定させる。ただし木の形は実装で違う。デスクトップでは、タブやファイルの文脈スパンの親はアプリではなく root である。Android では、タブの親がアプリで、`afk` のスパンは出さない（`notes-spans-other-implementations.md`。設計書の図とは合わない）。
- Linux のサーバーにも対応する。ウィンドウがない環境では、入力のあった端末と、その前面プロセスを「アプリ」として記録する。

## 技術や手法の"キモ"はどこにある？

- **スパンの階層**:
  - root は `active` か `afk`。`afk` には理由（`idle`、`locked`、`sleep`、`logged_out`）が付く
  - その下に前面アプリのスパン
  - さらに下に文脈のスパン（`browser.tab`、`editor.file`、`terminal`、`window`）
  - `terminal.command` はフォーカスと無関係に走るので root の直下に置く
- **root は 1 時間で分割する**: 新しい root には前の root へのスパンリンクを付ける。スパン名はカーディナリティを低く保ち、タイトルや URL は属性に入れる。
- **属性は OTel のセマンティック規約に寄せる**: `url.full`、`url.domain`、`code.file.path`、`vcs.ref.head.name`、`process.command`、`process.exit.code` など。独自の属性は `activity.*` に置く。
- **3 つのシグナルの使い分け**: スパンは区間が閉じてから送るので、進行中の区間はトレースに現れない。現在の状況と長期の集計はメトリクス（累積カウンタ、60 秒ごと）で見る。状態の遷移はログで送り、その時点の root スパンの ID を持たせる。
- **ローカル ingest API**: 拡張は `127.0.0.1:5610` に JSON を POST する（`/v1/browser`、`/v1/editor`、`/v1/terminal`）。DNS rebinding 対策として `Host` を検査し、`Origin` があれば `chrome-extension://` で始まるものだけを通す。
- **プライバシールールはエージェントの中で適用する**: 拡張は生データを送ってよい。ルールは上から順にすべて評価して重ねる。アクションは `drop`（スパンを作らないが active 時間には含める）、`mask_title`、URL の粒度（`full`、`path`、`domain`、`none`）、コマンドの粒度（`full`、`name`、`none`）。コマンドの既定はコマンド名のみである。
- **文脈の取得元を記録する**: `activity.context.source` に `extension`、`applescript`、`accessibility`、`shell`、`proc`、`title` のどれで取ったかを入れる。
- **AFK とスリープ**: 1 秒ごとにアイドル時間とロック状態を取る。アイドルが 3 分を超えたら最後の入力時刻までさかのぼって active を閉じる。ポーリングの間隔が 30 秒を超えて空いたらスリープとみなす。
- **オフライン耐性**: 送信に失敗したトレースとログはディスクに退避して 30 秒ごとに再送する（上限 256 MiB）。開いている区間は 30 秒ごとにチェックポイントする。
- **GNOME Wayland の前面ウィンドウ**: 外部プロセスからは取れないので、Shell 拡張が D-Bus（`net.ymotongpoo.ActivityLog1` の `GetFocusedWindow`）で公開し、エージェントが 1 秒ごとに読む。
- **Android は別実装で、エージェントを介さない**: Kotlin 製のアプリが端末から直接 OTLP/HTTP（JSON を gzip）で送る。
  - WorkManager の定期ジョブが 15 分ごとに `UsageStatsManager` のイベントを読む。ロック解除から画面オフまでを root の `active`、`ACTIVITY_RESUMED` のパッケージごとを app スパンにする
  - URL は `AccessibilityService` が Chromium 系ブラウザのアドレスバーの文字列を読んで取る。ページタイトルは取らない
  - 閉じていない区間はトレース ID とスパン ID ごと端末に保存して次回に引き継ぐ。未送信のデータは 32 MiB まで退避する
  - プライバシー設定は、除外アプリ、除外ドメイン、URL の粒度。トークンは AndroidKeyStore の鍵で暗号化する
  - 画面の利用以外に、アプリ別の通信量、位置（既定はオフ）、Health Connect 経由の睡眠、Garmin の時計の値も送れる

## どうやって有効だと検証した？

- 評価実験はない。`tracker_test.go`、`rules_test.go`、`otlp_test.go` などの単体テストと、Grafana ダッシュボード（`dashboards/`）の実物がある。
- `activitylog-agent doctor` が、動作モード、取得できる項目、レシーバーへの疎通を確かめる。

## 議論はあるか？

- **意味の解釈はしない**: 記録するのは区間と属性であり、「何をしようとしていたか」の要約は範囲外である。LLM もエージェント向けのインターフェース（MCP など）も持たない。
- **操作の中身は取らない**: クリック、入力したテキスト、選択したテキスト、アクセシビリティツリーは収集しない。取るのは、どのアプリのどのタブやファイルが前面にあったかである。
- **Linux のデスクトップは GNOME だけ**: 前面ウィンドウは GNOME Shell 拡張、アイドルは Mutter の IdleMonitor、ロックは `org.gnome.ScreenSaver` に依存する。GNOME Shell 拡張が応答しない環境では端末モードになる。niri や sway への対応は README と設計ドキュメントに書かれていない。
- **データは外に出る前提**: 既定の送信先はローカルの OTLP レシーバーだが、その先は Grafana Cloud を想定している。ローカルだけで完結させる構成は書かれていない（OTLP を受けるものをローカルに置けば成り立つはずだが、未確認）。
- **ブラウザは Chromium 系のみ**: Linux ではウィンドウタイトルに URL が含まれないので、URL を取るには拡張が要る。
- **Android は 15 分周期のバッチ**: 収集も送信も WorkManager の定期ジョブで行うので、リアルタイムではない。実行時刻は Android が調整する。
- **Android はサイドロード前提**: Play ストアには出していない。Android 13 以降では、ストア以外から入れたアプリは使用状況へのアクセスとユーザー補助を「制限付き設定」として一度拒否され、アプリ情報から手動で許可する手順が要る。端末の「高度な保護機能」がオンだと許可できない。
- **Android で取るのは前面アプリと URL まで**: ユーザー補助サービスを使っているが、読むのはブラウザのアドレスバーだけで、画面上のテキストや操作は取らない。
- 2026 年 10 月に作られた個人のリポジトリで、スターは 1 である。

## 次に読むべき論文はあるか？

1. ymotongpoo (2026). [activitylog 設計](https://github.com/ymotongpoo/activitylog/blob/main/docs/design.md). GitHub.
   - 属性名、メトリクス名、ingest API、プライバシールールの一覧。写しは `incoming/activitylog/docs/design.md`。
2. ActivityWatch contributors (2016). [ActivityWatch: The best free and open-source automated time tracker](https://github.com/ActivityWatch/activitywatch). GitHub.
   - activitylog が「同種」と呼ぶ元の実装。要約は `2016-activitywatch.md`。
3. ActivityWatch contributors. [aw-watcher-window-wayland: Window and AFK watcher for some Wayland compositors](https://github.com/ActivityWatch/aw-watcher-window-wayland). GitHub.
   - GNOME 以外の Wayland コンポジタ（sway、niri など）で前面ウィンドウと AFK を取る実装。
4. OpenAI (2026). [Computer History](https://learn.chatgpt.com/docs/customization/computer-history). ChatGPT + Codex user docs.
   - activitylog が取らない「操作の中身」と「要約」を扱う側。要約は `2026-openai.md`。
