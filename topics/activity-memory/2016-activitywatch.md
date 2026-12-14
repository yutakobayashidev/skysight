# ActivityWatch: The best free and open-source automated time tracker. Cross-platform, extensible, privacy-focused.

GitHub リポジトリ（MPL-2.0）と公式ドキュメント、2016〜

https://github.com/ActivityWatch/activitywatch

- ActivityWatch contributors

対象は `ActivityWatch/docs` の rev `0caab51b` のうち、アーキテクチャ、データモデル、watcher、エージェントと AI、プライバシーの各ページと、`aw-watcher-window-wayland` と `aw-android` の README である。

## どんなもの？

- コンピューターの利用状況を自動で記録する時間計測ツール。データはすべてローカルに置く。
- サーバー、watcher、UI の 3 つに分かれる。
  - サーバー（`aw-server` または `aw-server-rust`）は保存と検索だけを担い、自分ではデータを集めない
  - watcher が観測して、REST API でサーバーに送る
  - Web UI（`aw-webui`）もサーバーと REST API だけで通信する
- 既定で有効な watcher は 2 つである。`aw-watcher-afk` はマウスとキーボードの動きから離席を判定し（既定 3 分）、`aw-watcher-window` は前面ウィンドウのアプリ名とタイトルを見る。
- 2016 年から続き、スターは約 2 万である。

## 先行研究と比べてどこがすごいの？

- 収集と保存を分けたので、watcher を第三者が自由に書ける。公式の一覧には、ブラウザ、エディタ（Vim、VS Code、JetBrains、Neovim、Zed ほか）、メディア、tmux、ネットワーク状態などの watcher が並ぶ。
- データを外部に送らない。開発者はユーザーのデータにアクセスできないと、プライバシーポリシーに書かれている。
- この調査の対象のうち、niri で前面ウィンドウを取れると明記されているのは `aw-watcher-window-wayland` だけである。

## 技術や手法の"キモ"はどこにある？

- **バケットとイベント**: バケットは「1 つの watcher、1 つのホスト」に対応するイベントの系列である。イベントは `timestamp`、`duration`、`data` の 3 つだけを持つ。`data` は任意の JSON で、スキーマはバケットの `type` で決まる。
- **ハートビート**: watcher は「いまの状態」を繰り返し送る。サーバーは、`data` が同一で、時刻が `pulsetime` の窓に収まる隣接イベントを 1 つにまとめ、`duration` を伸ばす。watcher は区間の開始と終了を管理しなくてよい。
- **イベントの型**: `currentwindow`（`app`、`title`）、`afkstatus`（`status`）、`web.tab.current`（`url`、`title`、`audible`、`incognito`）、`app.editor.activity`（`file`、`project`、`language`）。
- **重ね合わせは問い合わせ時に行う**: ウィンドウ、AFK、ブラウザは別のバケットに入る。AFK の時間を除き、イベントをまとめ、カテゴリを付けた「canonical events」は、クエリで作る。
- **Wayland の watcher**: `aw-watcher-window-wayland` は、前面ウィンドウに `wlr-foreign-toplevel-management-unstable-v1`、アイドルに `ext-idle-notify-v1`（KDE は `kde-idle`）を使う。対応表では sway、niri、phosh が動作し、GNOME（Mutter）と KDE（KWin）は非対応である。
- **Android 版**（`aw-android`、Kotlin、MPL-2.0）: `aw-server-rust` をアプリに組み込み、端末のアプリ利用状況をデスクトップ版と同じ Web UI で表示する。Play ストアと F-Droid で配布している。README には使用状況へのアクセス権（`get_usage_stats`）が必要とあり、収集の詳細は README には書かれていない。
- **エージェントへの渡し方の指針**（`examples/agents-and-ai`）: 生のイベントではなく、範囲を区切った集計を渡す。安全な既定は、カテゴリ別、アプリ別、ドメイン別の合計と粗いタイムラインである。ウィンドウタイトル、完全な URL、文書名は、渡す前に確認する対象としている。渡すペイロードには、何を伏せたか（`redaction`）を含める。

## どうやって有効だと検証した？

- 評価実験はない。長期の利用実績と、第三者による watcher の数が有効性の根拠になる。
- v0.14 の Web UI には任意の「AI Summary」ページがある。ユーザーが自分の API キーを入れたときだけ、アプリ名、ブラウザのドメイン、カテゴリ名、ホスト名、時間の合計をブラウザから直接プロバイダーに送る。ウィンドウタイトル、完全な URL、個々のイベントの時刻は送らない。

## 議論はあるか？

- **取れるのは「何が前面にあったか」まで**: 操作の中身（クリック、入力、選択）は取らない。`aw-watcher-input` も、打鍵数とマウスの移動距離を数えるだけである。
- **タイムゾーンを捨てる**: 時刻は UTC で保存し、UTC オフセットは現在捨てている。
- **`currentwindow` と `afkstatus` の形式には改善提案がある**とドキュメントが注記している。
- **サーバーの実装が 2 つある**: Python 版が既定で、Rust 版への移行が計画されている。
- **エージェント連携は指針の段階**: MCP などのツール連携は層の 1 つとして挙げられているが、ドキュメントの中心は「集計して伏せてから渡す」という運用の手順である。記憶として蓄積する仕組みはない。
- **コンポジタ依存**: Wayland では、コンポジタが上記のプロトコルを実装していなければ前面ウィンドウを取れない。

## 次に読むべき論文はあるか？

1. ActivityWatch contributors. [ActivityWatch documentation](https://docs.activitywatch.net/). ActivityWatch.
   - データモデル（Buckets and events）と REST API（heartbeat）の定義。写しは `incoming/activitywatch/docs/`。
2. ActivityWatch contributors. [aw-watcher-window-wayland: Window and AFK watcher for some Wayland compositors](https://github.com/ActivityWatch/aw-watcher-window-wayland). GitHub.
   - niri で動く前面ウィンドウと AFK の watcher。dotnix はこれをすでに常駐させている。
3. ymotongpoo (2026). [activitylog: Collect ActivityWatch-like desktop and Android activity and send it to Grafana Cloud over OTLP](https://github.com/ymotongpoo/activitylog). GitHub.
   - 同じ種類のデータを OpenTelemetry のスパンとして送る実装。要約は `2026-ymotongpoo.md`。
4. 2e3s. [awatcher](https://github.com/2e3s/awatcher). GitHub.
   - X11 と Wayland の両方で、既定のウィンドウと AFK の watcher を置き換える実装。今回は未読である。
