# Screenpipe: Continuously record computer work locally, discover recurring workflows, and hand the result to any agent you already use

GitHub リポジトリ（Screenpipe Commercial License、ソース公開）、2024

https://github.com/screenpipe/screenpipe

- Negentropy Labs, Inc.（dba Screenpipe）

対象は rev `001ff61f` である。読んだのは `README.md`、`LICENSE.md` の冒頭、公式ドキュメントの原稿（`docs/mintlify/` の `architecture`、`privacy-filter`、`storage-and-retention`、`ai-memory`、`mcp-server` の前半、`faq` の該当箇所）、`packages/screenpipe-mcp/README.md` のツール一覧、DB のマイグレーション 3 本である。Linux 向けのソースは `screenpipe-a11y` の `platform/linux.rs` と `tree/linux.rs`、`screenpipe-engine` の `focus_tracker/linux.rs`、`screenpipe-screen` の `monitor/linux_wayland.rs` を、関数の一覧と該当箇所の抜き読みで確かめた。エンジンは `event_driven_capture.rs`（7,007 行）のトリガーの定義、設定の既定値、`do_capture` のフォーカス判定と除外の関門を読み、`ui_recorder.rs`、`frame_linker.rs`、`retention.rs`、`power/profile.rs` は該当箇所だけ読んだ。リポジトリは 7,243 ファイルあり、`screenpipe-capture`（木がないときの OCR 経路）、`screenpipe-screen` のウィンドウフィルター、macOS と Windows のソース、pipe の実行系、音声、同期は読んでいない。実機では動かしていない。

## どんなもの？

- 画面、音声、入力を手元で記録し続け、SQLite に入れて検索とエージェントからの参照に使うアプリ。Rust のワークスペースと Tauri のデスクトップアプリからなる。
- README が挙げる収集対象は、アクセシビリティツリー（主）、OCR（代替）、音声の文字起こしと話者、キーボード入力、アプリの切り替えである。
- 対応 OS は macOS、Windows、Linux（x86_64）。README の対応表は macOS と Windows を「Full support」、Linux を「Desktop app available」と書き分け、Linux の収集の挙動はディストリビューション、デスクトップ環境、権限に依存すると断っている。
- 現行の README は用途の中心を「繰り返される作業の発見と自動化への引き渡し」に置いている。記憶としての利用（「remember everything」）はその一部である。

## 先行研究と比べてどこがすごいの？

- 区間、操作イベント、スナップショットの 3 種類を 1 つの DB に持つ。`overview.md` の分類では ActivityWatch 系（区間）と Chronicle 系（スナップショット）に分かれていたものが、同じ `frame_id` と時刻で結びつく。
- 収集はイベント駆動である。毎秒の録画ではなく、操作や画面の変化をきっかけに、スクリーンショットとアクセシビリティツリーを同じ時刻で取る（きっかけの種類と間隔は次節）。
- Linux で操作イベントを取る実装がある（次節）。`overview.md` は「Linux で操作イベントを実現した実装は今回の対象になかった」としていた。

## 技術や手法の"キモ"はどこにある？

- **収集のきっかけは 10 種類（`CaptureTrigger`、ソースで確認）**: `app_switch`、`window_focus`、`click`、`typing_pause`（入力のまとまりが 300 ms 途切れたとき）、`scroll_stop`（スクロールが 200 ms 止まるか 1 秒続いたとき）、`key_press`、`clipboard`、`visual_change`、`idle`、`manual`。収集どうしの最小間隔は 200 ms で、キー入力とクリップボードによる収集は 1.5 秒に 1 回までに抑える。
- **操作がないときの間隔**: `visual_change` は 3 秒ごとにフレームを比べ、差が 5% を超えたら収集する。`idle` は最後の収集から 30 秒で収集する。どちらも電源の状態で延び、バッテリー駆動では `idle` が 60〜300 秒、フレームの比較が 10〜60 秒おきになる。会議中だけ 5 秒である。ドキュメントの「何も起きないときは約 5 秒ごと」は、既定値とは一致しない。
- **イベントとフレームの対応づけ**: 収集を起こした `ui_events` の行に、できたフレームの `frame_id` を後から書き込む（`frame_linker.rs`）。
- **スキーマ（マイグレーションで確認）**:
  - `ui_events`: `event_type` は `click`、`move`、`scroll`、`key`、`text`、`app_switch`、`window_focus`、`clipboard`。座標、キーコード、修飾キー、テキスト、アプリ名、ウィンドウタイトル、URL、対象要素（役割、名前、値、範囲）、`frame_id` の列を持つ
  - `elements`: フレームごとの要素の木。`source` が `ocr` か `accessibility` で、役割、テキスト、親、深さ、正規化した矩形を持つ
  - `accessibility`: アプリ名、ウィンドウ名、テキスト、URL
  - `memories`: 内容、出所、タグ、重要度
  - いずれも FTS5 の索引を持つ。保存先は `~/.screenpipe/db.sqlite` と `~/.screenpipe/data/`（メディア）である
- **エージェント向けインターフェース**: REST API（`localhost:3030`、既定では認証なし）、MCP サーバー（`npx screenpipe-mcp` の stdio と、ポート 3031 の HTTP）、JavaScript SDK。MCP のツールには `search-content`、`search-elements`、`get-frame-elements`、`frame-context`、`activity-summary`（アプリ別の稼働分数とウィンドウの内訳）、`update-memory` などがある。
- **要約と記憶の作り方**: 記録から要約を定期的に作る固定のパイプラインは、読んだ範囲には見当たらなかった。代わりに「pipe」がある。pipe は Markdown 1 枚（プロンプトとスケジュール）で定義する定期実行のエージェントで、`day-recap` や `time-breakdown` が同梱されている。`memories` テーブルは、エージェントが `update-memory` で事実や好みを書き込む場所である。モデルはクラウドか Ollama などのローカルを選べる。
- **Linux の入力イベントは evdev から取る（ソースで確認）**: `/dev/input/event*` を直接読み、キー、クリック、移動、スクロール、クリップボード操作（Ctrl+C、X、V の検出）を記録する。ユーザーが `input` グループに入っている必要がある。Wayland のプロトコルを通らないので、仕組みの上ではコンポジタの種類に依存しない（niri の実機では確かめていない）。キーコードから文字への固定の対応表を持つ。
- **Linux の前面ウィンドウは 200 ms のポーリング**: `hyprctl`、`swaymsg -t get_tree`、`xdotool` の順に外部コマンドを試す。変化があれば `app_switch` と `window_focus` を出す。
- **Linux のアクセシビリティは AT-SPI2 を D-Bus（zbus）で直接読む**: レジストリの根からアプリとウィンドウをたどり、`ACTIVE` か `FOCUSED` の状態を持つウィンドウを見つけて木を歩く。要素の矩形、フォーカス状態、ブラウザの URL を取る。パスワード欄（役割 `PASSWORD_TEXT`）の値は取らない。
- **Wayland のスクリーンショットは 3 経路**: デスクトップ名が `niri`、`sway`、`hyprland`、`river`、`labwc` などなら `grim`、GNOME や KDE などなら xdg-desktop-portal と PipeWire、それ以外は xcap。環境変数 `SCREENPIPE_WAYLAND_CAPTURE` で固定できる。

## どうやって有効だと検証した？

- 評価実験の論文はない。リポジトリには E2E テスト、会議検出と音声の評価用クレート、ベンチマークのドキュメントがある（一覧で確認、中身は読んでいない）。
- リソースの目安は README にあり、CPU 5〜20%、RAM 0.5〜3 GB、FAQ には 1 FPS で月 30 GB 前後とある。README 自身が「計画用の見積もりで、ベンチマークではない」と断っている。

## 議論はあるか？

- **niri では前面ウィンドウを取る分岐がない**: `platform/linux.rs` の取得関数は Hyprland、Sway、X11 の 3 つだけで、niri の IPC も `wlr-foreign-toplevel-management` も使っていない。3 つとも失敗すると関数は `None` を返す（niri の XWayland 経由で `xdotool` が値を返す場合があるかは確かめていない）。
- **前面ウィンドウが取れないときの挙動（ソースで確認した分岐と、そこからの推論）**:
  - ウィンドウを監視するループは `None` のあいだ何も送らない。`app_switch` と `window_focus` のイベントは出ず、この 2 つによる収集も起きない。収集はクリック、キー入力、クリップボード、`visual_change`、`idle` で起きる
  - evdev のループが持つ「現在のアプリ」は空のままになる。アプリの除外判定は名前があるときだけ行うので、入力イベントは除外されず、アプリ名とタイトルなしで記録される
  - エンジンの無視パターンは、イベントのアプリ名とタイトル（空文字列）に対して照合する。空文字列がパターンに一致しない限り、無視の設定は入力イベントに適用されない（照合関数は読んでいないので推論である）
- **Linux では収集時にアクセシビリティツリーを読まない分岐になっている（ソースの読解）**: `do_capture` は、前面ウィンドウの矩形がそのモニターにあると確かめられたときだけ木を読み、前面アプリの名前を問い合わせる。矩形を返す実装は macOS と Windows にしかなく、それ以外では `None` を渡して「このモニターは前面ではない」と判定する。コメントも「所有が不明なら、テキストの抽出を許さない」と書いている。この分岐どおりなら、Linux のフレームのアプリ名とタイトルは `app_switch` と `window_focus` のイベントが持つ値だけになり、niri ではどちらも空になる。`tree/linux.rs` の AT-SPI の実装がこの分岐の外から呼ばれる経路があるかは追えておらず、実機でも確かめていない。
- **除外フィルターは空のメタデータに対して判定される**: 収集の最後の関門は、解決したアプリ名とタイトルを無視パターン、許可リスト、URL の方針に照合する。コメントは「所有が不明な場合、ホストのないページ、URL のないブラウザは閉じる側に倒す」と書いている。名前が空のとき、無視パターンだけの設定で収集が通るのか止まるのかは、`WindowFilters` を読んでいないので分からない。macOS では除外するウィンドウを ScreenCaptureKit に渡して画素から外すが、Linux でそれにあたる処理があるかも確かめていない。
- モニター単位のフォーカス追跡（`focus_tracker/linux.rs`）は Linux では常に「不明」を返すスタブで、全モニターを収集の対象にする。
- **niri のスクリーンショットには修正が入っている**: niri でフレームが 1 枚も保存されない不具合（Issue #3505）に対し、`grim` を優先する PR #4533 が 2026 年 6 月にマージされた。PR の本文は、作者が niri の実機では試せなかったと書いている。
- **Linux の操作イベントには対象要素が付かない**: `platform/linux.rs` がイベントを作る 10 か所すべてで `element` は `None` である。エンジン側にも Linux で要素を補う処理はない。`ui_recorder.rs` にあるのは、macOS と Windows のアクセシビリティ層が 100 ms 以内に送ってくる「クリック位置の要素」のイベントを、元のクリックの行に合流させる処理だけである。Linux で使えるのは `frame_id` の対応づけで、「何をクリックしたか」は同じフレームの要素から座標で引くことになる。上の分岐どおり木を読まないなら、引ける要素は OCR 由来のものに限られる（推論）。Linux ではスクロールの記録も既定で無効である（1 目盛りごとに 1 行になるため、とコメントにある）。AT-SPI のシグナル（フォーカスやテキストの変更）は購読しておらず、`RegisterEvent` は起動済みアプリにアクセシビリティを有効化させる目的でだけ呼んでいる。
- **evdev は権限が広い**: `input` グループに入ったユーザーのプロセスは、どれも全デバイスの生のキー入力を読めるようになる（これは資料ではなく Linux の一般的な知識による）。日本語入力（IME を通った結果）や US 以外の配列がどう記録されるかは確かめていない。
- **FAQ は Linux を「部分対応」としている**: 「デスクトップアプリは X11 が最もよく、Wayland の対応はコンポジタによる」とある。
- **プライバシー制御は多いが、有料のものがある**: 無視または対象にするウィンドウ、アプリ、URL の設定、入力欄の値の既定の伏せ字、pipe ごとのアクセス制限（アプリ、内容の種類、時間帯）がある。PII を伏せるフィルターは、ローカルのモデルか外部の機密計算環境（Tinfoil）で動き、チャットからの利用は有料プランに限られる。Linux のシークレットウィンドウの検出はタイトルの文字列照合だけである。
- **保持期間**: `media`、`lean`、`all` の 3 モードと期限があり、期限を過ぎたデータを自動で消すと FAQ にある。`retention.rs` の既定値は「無効、14 日、`media`」である。`media` は DB の行を残して動画、音声、画像のファイルだけを消し、`lean` は要素の木と `ui_events` も消し、`all` は期限より古いものをすべて消す。有効にしなければ何も消えない。デスクトップアプリが初期設定で有効にするかは確かめていない。
- **Android には対応しない**: FAQ は、PC に入れても他の端末の画面は記録しないと答えている。
- **ライセンスは OSS ではない**: 個人の非商用、非営利、教育、研究の利用と 7 日間の評価は無償で、商用利用は Enterprise 契約が要る。コードを取り込んで別のものを作る場合は条項の確認が要る。
- スターは 22,773、コミットは約 14,500、最終 push は 2026-12-12 である（2026-12-14 時点）。YC S26 と説明欄にある。

## 次に読むべき論文はあるか？

1. Screenpipe (2026). [crates/screenpipe-a11y/src/platform/linux.rs](https://github.com/screenpipe/screenpipe/blob/main/crates/screenpipe-a11y/src/platform/linux.rs). GitHub.
   - evdev による入力の記録と、前面ウィンドウのポーリング。写しは `incoming/screenpipe/` の同じパス。
2. Screenpipe (2026). [crates/screenpipe-a11y/src/tree/linux.rs](https://github.com/screenpipe/screenpipe/blob/main/crates/screenpipe-a11y/src/tree/linux.rs). GitHub.
   - AT-SPI2 の木を zbus で歩く実装。除外アプリの一覧と行数の予算もここにある。
3. Screenpipe (2026). [crates/screenpipe-engine/src/event_driven_capture.rs](https://github.com/screenpipe/screenpipe/blob/main/crates/screenpipe-engine/src/event_driven_capture.rs). GitHub.
   - トリガーの定義、間隔の既定値、収集 1 回の手順（`do_capture`）。未読の `screenpipe-capture/src/paired_capture.rs` を読めば、木がないときの OCR 経路が分かる。写しは `incoming/screenpipe/` の同じパス。
4. Screenpipe (2026). [Screenpipe architecture: event-driven capture and storage](https://docs.screenpi.pe/architecture). Screenpipe docs.
   - トリガーの一覧とクレートの構成。写しは `incoming/screenpipe/docs/mintlify/docs-mintlify-mig-tmp/architecture.mdx`。
5. Einsia (2026). [OpenChronicle](https://github.com/Einsia/OpenChronicle). GitHub.
   - Screenpipe が持たない、セッション単位の要約と永続的な事実への分類を持つ側。要約は `2026-einsia.md`。
