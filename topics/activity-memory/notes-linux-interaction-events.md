# Linux でスクリーンショットなしに操作イベントを継続取得できるか

調査日は 2026-12-14。読んだのは at-spi2-core（rev `9d33237e`）、Wayluse（rev `45013293`）、codex-desktop-linux（rev `27f764cc`）のソースとドキュメントで、写しは `incoming/` にある。
4 節のために、GTK（rev `bc1e3d61`）、qtbase（rev `f78e752f`）、Chromium（rev `40719f09`）、Electron（rev `ef069710`）、Firefox（rev `fe174cf2`）、Ghostty（rev `3ffe84dc`）、niri（rev `87b89442`）の該当ファイルと、at-spi2-core のバスランチャーと ATK ブリッジを追加で読んだ。写しは `incoming/toolkits/` にある。
どのコードも実行していない。以下はすべてソースの読解にもとづく。読んだのは各リポジトリの調査日時点の先頭の rev であり、手元に入っている版とは挙動が違う可能性がある。

## 結論

- フォーカス変更、テキスト変更、選択変更、ウィンドウの活性化は、AT-SPI2 の仕様上は D-Bus シグナルとして購読できる。購読の手順は `Registry.RegisterEvent` の呼び出しと、バスへの `AddMatch` の 2 つである。
- 各ツールキットがシグナルを送る条件は、ソースから次のところまで決まった（4 節）。GTK4 は、支援技術が 1 つでもイベントを登録していれば、フォーカス、テキスト変更、キャレット、選択のシグナルを送る。Qt は `org.a11y.Status` の `IsEnabled` か `ScreenReaderEnabled` が true のときにブリッジを有効にし、登録された種類のイベントだけを送る。Firefox は `IsEnabled` の変化を監視して、実行中でも有効になる。Chromium と Electron は、起動時の `IsEnabled` か環境変数で ATK ブリッジを読み込むかを決め、Web コンテンツのツリーは支援技術が特定の API を呼んだ時点で初めて作る。
- at-spi2-core 2.61.0 以降のバスランチャーは、支援技術がイベントを登録すると `IsEnabled` を true にする。この版では、記録器が `IsEnabled` を自分で書く必要はない。
- Ghostty は、リリース版（v1.4.0）では端末の内容をアクセシビリティに公開していない。公開する実装は 2026-11-30 に main ブランチへ入った。
- キー入力とマウスのグローバルな取得は、at-spi2-core 自身が「Wayland では動かない」と書いている。ただし niri は 25.08 以降、`org.freedesktop.a11y.Manager` の `KeyboardMonitor` を提供しており、呼び出し元を確かめずに全キーイベントを D-Bus シグナルで渡す。クリックそのものを AT-SPI から得る経路は、読んだ範囲では Wayland にない。
- ソースからは決まらず、実機でしか分からないことが残る。手元の at-spi2-core と Ghostty の版、各アプリから届くシグナルの件数、Chromium と Electron で Web コンテンツのイベントを出させる呼び出しが実際に働くか、有効化したときの性能への影響である。
- Wayluse の AT-SPI クライアントはシグナルを受信しない。応答待ちのループが、応答以外のメッセージを捨てている。足すには受信ループ、ヘッダの解析、イベント本体の復号の 3 か所に手を入れる必要がある。
- Wayluse の Wayland プロキシを通るのは、プロキシのソケットに接続したアプリだけである。そのアプリについては、ユーザー自身のキーとボタンのイベントがプロキシを通過する。
- codex-desktop-linux の Record & Replay は、録画中のユーザー操作をイベントとして取っていない。タイムラインに入るのは、MCP ツールが呼ばれた時点のスナップショットと、呼び出し側が渡したテキストである。

## 1. AT-SPI2 のイベント

### 分かったこと

- イベントは D-Bus シグナルとして定義されている。インターフェースは `org.a11y.atspi.Event.Object`、`Event.Window`、`Event.Mouse`、`Event.Keyboard`、`Event.Terminal`、`Event.Document`、`Event.Focus` の 7 つである。
- 今回の問いに対応するシグナルは次のとおりである。

  | 知りたいこと | シグナル | libatspi でのイベント名 |
  |---|---|---|
  | フォーカス変更 | `Event.Object.StateChanged`（第 1 引数が `focused`） | `object:state-changed:focused` |
  | テキスト変更 | `Event.Object.TextChanged`（`detail`、`start_pos`、`length`、`text`） | `object:text-changed` |
  | テキスト選択 | `Event.Object.TextSelectionChanged` | `object:text-selection-changed` |
  | キャレット移動 | `Event.Object.TextCaretMoved`（`position`） | `object:text-caret-moved` |
  | リストなどの選択 | `Event.Object.SelectionChanged` | `object:selection-changed` |
  | ウィンドウの活性化 | `Event.Window.Activate`、`Deactivate` | `window:activate`、`window:deactivate` |
  | マウスボタン | `Event.Mouse.Button`（`detail`、`mouse_x`、`mouse_y`） | `mouse:b1p` など |

- `Event.Focus.Focus` は非推奨で、`StateChanged` の `focused` に置き換えられている。
- すべてのシグナルの引数は、文字列 1 つ、整数 2 つ、variant 1 つ、辞書 1 つの同じ並び（`siiva{sv}`）である。意味はイベントごとに変わる。仕様ファイルには「シグナル自体の文書化が必要」という TODO が残っており、引数の意味が書かれているのは一部だけである。
- 購読は 2 段である。libatspi の実装は、まず `type='signal',interface='org.a11y.atspi.Event.<カテゴリ>'` に `member` と `arg0` を足したマッチルールを `AddMatch` でバスに登録し、次に `org.a11y.atspi.Registry` の `RegisterEvent(event, properties, app_bus_name)` を呼ぶ。
- `RegisterEvent` が必要な理由は仕様に書かれている。アプリは `GetRegisteredEvents` と `EventListenerRegistered` シグナルを見て、支援技術が求めているイベントだけを送ってよい。`AddMatch` だけでは、アプリがそのイベントを送らない場合がある。
- `app_bus_name` を空文字列にすると、全アプリが対象になる。
- キー入力のリスナ（`DeviceEventController.RegisterKeystrokeListener`）は「レガシー」と明記されている。`mode` の `global` フラグを立てると X11 の `XGrabKey` に頼る。`global` でないリスナは、アプリのツールキットが渡してきたイベントを受ける。
- Wayland での制限は開発者向け文書に 1 文で書かれている。「デバイスイベントコントローラのコードは X11 では動くが、Wayland ではキーボードやマウスを覗くフックがないので動かない」。
- この文書の記述はレジストリのコードと一致する。X11 用のプラットフォーム処理を組み込むのは、`DISPLAY` があり、かつ `WAYLAND_DISPLAY` がないときだけである。組み込まれないとき、マウスの確認処理は常に「動いていない」を返す。
- libatspi の新しいデバイス API（`atspi_device_new_full`）は、`WAYLAND_DISPLAY` があると X11 の実装を選ばない。セッションバス上の「a11y manager」の `KeyboardMonitor` に接続を試み、所有者がいなければレガシー実装に戻る。Wayland でのキー監視は、コンポジタ側がこのインターフェースを提供していることが前提になる。

### 根拠

- `incoming/at-spi2-core/xml/Event.xml` 4-16 行（引数の共通形式と TODO）、55-62 行（`StateChanged`）、82-89 行（`SelectionChanged`）、199-233 行（`TextSelectionChanged`、`TextChanged`、`TextCaretMoved`）、327-343 行（`Activate`、`Deactivate`）、409-437 行（`Event.Mouse`）、558-571 行（`Event.Focus` の非推奨）
- `incoming/at-spi2-core/xml/Registry.xml` 20-53 行（`RegisterEvent` の引数と目的）、75-127 行（`GetRegisteredEvents` と通知シグナル）
- `incoming/at-spi2-core/atspi/atspi-event-listener.c` 389-438 行（マッチルールの組み立て）、510-560 行（イベント名の一覧）、653-667 行（`RegisterEvent` の呼び出し）、811-816 行（`dbus_bus_add_match`）
- `incoming/at-spi2-core/xml/DeviceEventController.xml` 4-8 行（レガシーの明記）、19-63 行（`RegisterKeystrokeListener` と `global` フラグ）
- `incoming/at-spi2-core/devel-docs/de-controller.rst` 24-26 行（Wayland で動かないという記述）
- `incoming/at-spi2-core/registryd/deviceeventcontroller.c` 121-139 行（プラットフォーム処理がないときのマウス確認）、1604-1607 行（X11 の組み込み条件）
- `incoming/at-spi2-core/atspi/atspi-device.c` 245-267 行（デバイス実装の選択）、`atspi-device-a11y-manager.c` 710-758 行（a11y manager への接続）、541-575 行（`WatchKeyboard` の呼び出し）

### 分からなかったこと

- niri 上のアプリ（GTK、Qt、Chromium、Electron、端末）が、これらのシグナルを実際にどの程度送るか。仕様に定義があることと、各ツールキットが送ることは別である。送出の条件は 4 節でソースから確かめたが、どのアプリも動かしていないので、届く件数と内容は分からない。
- `Event.Mouse.Button` を Wayland で誰かが送るか。レジストリの X11 実装（`deviceeventcontroller-x11.c`）は読んでいない。上に書いた「Wayland ではクリックを AT-SPI から得られない」は、プラットフォーム処理が組み込まれないことからの推論である。
- niri が a11y manager の `KeyboardMonitor` を提供しているかは、この節で読んだファイルからは分からなかった。4 節で niri のソースを読んで確かめた結果、提供している。
- シグナルの発生元の UI 要素をどう特定するか。D-Bus シグナルの送信者とオブジェクトパスで決まるはずだが（推測）、libatspi の受信側のコード（`atspi-event-listener.c` の 1090 行以降）は精読していない。
- `global` でないキーリスナが、Wayland 上の GTK4 や Qt6 のアプリで働くか。
- `TextChanged` の variant に、変更されたテキストそのものが入るかは、仕様ファイルからは分からなかった。引数名は `text` だが、型と中身の説明がない。4 節で読んだ GTK4、Qt、ATK ブリッジの実装は、どれも挿入または削除された文字列を入れている。

## 2. Wayluse のソース

### 分かったこと：AT-SPI クライアントはシグナルを受信しない

- `packages/at-spi` の公開 API は、メソッド呼び出しだけである。`atspi_dbus.h` が宣言する関数は、接続、切断、`GetChildren`、`GetRole`、`GetState`、プロパティの取得と設定、`GetExtents`、`GrabFocus`、`DoAction`、`GetText`、`SetTextContents`、`SelectChild` などの呼び出しに限られる。
- `AddMatch` と `RegisterEvent` という文字列は、`packages/at-spi` の C ソースと、デーモンの FFI（`atspi_ffi.rs`）のどちらにも現れない。`signal` と `event` の出現は、`send` のフラグ `MSG_NOSIGNAL` と `poll` の引数だけである。
- 受信したシグナルは捨てられる。応答待ちの関数 `dbus_exchange` は、種別が「メソッドの戻り」か「エラー」で、かつ応答先のシリアルが一致するメッセージだけを返す。それ以外のメッセージは、受信バッファから取り除いて次を読む。
- ヘッダの解析（`parse_hdr`）が保持するのは、エラー名、応答先シリアル、シグネチャの 3 つである。シグナルの識別に必要なパス、インターフェース、メンバー、送信者のフィールドは読み飛ばしている。
- メッセージの組み立て関数（`wb_begin_call`）は、種別をメソッド呼び出しに固定している。
- デーモンは 1 本の接続を mutex で守り、呼び出しのたびにその接続で要求と応答を 1 往復させる。接続に対して待ち受けを続けるスレッドは、FFI の層にはない。

### 分かったこと：シグナル受信を足すときに触る場所

以下は実装の構造から読み取った見積もりで、試してはいない。

- 使い回せる部品はある。ワイヤー形式の読み書き（`wb_*`、`wr_*`）、任意のシグネチャの値を読み飛ばす `wr_skip_value`、SASL と `Hello` を済ませる接続処理である。文字列引数 1 つのメソッド呼び出しはすでに書けるので、`AddMatch` の送信は既存の関数の組み合わせで書ける。
- 足す必要があるのは 3 つである。1 つ目は `parse_hdr` でパス、インターフェース、メンバー、送信者を保持すること。2 つ目は、応答を待たずにメッセージを読み続ける受信関数。3 つ目は、イベント本体（`siiva{sv}`）の復号で、variant の中身を取り出す処理が要る。`RegisterEvent` は文字列の配列を引数に取るので、その書き込みも要る。
- 接続は分けることになる。既存の接続は、呼び出し中に届いたシグナルを捨てる。同じ接続でシグナルを受けるなら、`dbus_exchange` が捨てる箇所でキューに積むよう直す必要がある。記録用に 2 本目の接続を開けば、既存の呼び出し経路を変えずに済む。

### 分かったこと：Wayland プロキシが見られる範囲

- プロキシは、`$XDG_RUNTIME_DIR` に新しいソケットを作り、そこに接続したクライアントの通信を本物のコンポジタへ中継する。対象になるのは、`WAYLAND_DISPLAY` をそのソケットに向けて起動したアプリである。`wayluse launch -- <コマンド>` と `wayluse -- <コマンド>` は、この環境変数を設定してから子プロセスを起動する。
- niri が通常どおり起動したアプリは、コンポジタに直接つながるので、プロキシを通らない。CLI のリファレンスは `list` を「プロキシ経由で接続したウィンドウの一覧」、`toplevels` を「プロキシの外のウィンドウも含むコンポジタのウィンドウ一覧」と書き分けている。
- dotnix の unit は `wayluse daemon -q` を起動するだけで、セッション全体の `WAYLAND_DISPLAY` をプロキシに向ける設定は、写しの `default.nix` にない。
- プロキシ経由のアプリについては、ユーザー自身の入力がプロキシを通る。コンポジタからクライアントへ向かうイベントは、すべて解析器（`dump_feed`）に渡される。解析器は `wl_pointer` と `wl_keyboard` のイベント表を持ち、実際のボタン押下とキー押下を見分けて、そのシリアルを記録している。クライアントのキーマップも読んでいる。
- この解析結果の今の用途は、エージェントが注入する入力のためのシリアル管理である。ユーザーの入力を外に通知する経路は、読んだ範囲にない。
- プロキシの外のウィンドウについて取れるのは、フォーカスの状態だけである。`focus.c` は、プロキシ自身がコンポジタに張る別の接続で `zwlr_foreign_toplevel_manager_v1` を使い、各ウィンドウの `app_id`、タイトル、`activated` の状態を受け続ける。ヘッダのコメントは対応コンポジタを「wlroots 系と niri 26.04 以降」と書いている。
- `focus.c` は `wl_seat` をバインドするが、用途はウィンドウの活性化要求である。この接続でキーボードやポインタのオブジェクトを取得する処理は見当たらない。
- README の「すでに動いているアプリを調べて操作できる」は、AT-SPI の経路で説明がつく。AT-SPI クライアントはレジストリのルートから全アプリを列挙するので、プロキシを通っていないアプリのツリーも読める。

### 根拠

- `incoming/wayluse/upstream/packages/at-spi/atspi_dbus.h` 全体（公開関数の一覧）
- `incoming/wayluse/upstream/packages/at-spi/atspi_dbus.c` 192-211 行（`wb_begin_call`）、447 行（`wr_skip_value`）、536-579 行（`parse_hdr`）、781-830 行（`dbus_exchange`。805-806 行が受理条件、827-828 行が破棄）、853-919 行（接続と `Hello`）
- `incoming/wayluse/upstream/packages/at-spi/atspi_client.h` 全体、`atspi_client.c` 186-204 行（レジストリからのアプリ列挙）
- `incoming/wayluse/upstream/packages/wayluse-daemon/src/atspi_ffi.rs` 65-120 行（FFI の宣言）、313-336 行（1 本の接続の使い回し）
- `incoming/wayluse/upstream/packages/wayland-use/wayluse.c` 1-10 行（プロキシの説明）、967-1008 行（イベントを解析器へ渡す箇所）、3978-3997 行（`WAYLAND_DISPLAY` を設定して子プロセスを起動）
- `incoming/wayluse/upstream/packages/wayland-use/dump.c` 207-230 行（`wl_pointer` と `wl_keyboard` のイベント表）、1628-1668 行（実入力のシリアルの記録）、1682-1686 行（キーマップの読み取り）
- `incoming/wayluse/upstream/packages/wayland-use/focus.h` 7-16 行、`focus.c` 1-12 行、316-334 行
- `incoming/wayluse/upstream/skills/wayluse/references/cli.md` 13 行、15 行、83 行、`skills/wayluse/SKILL.md` 24 行
- `incoming/wayluse/dotnix/default.nix`（`WAYLAND_DISPLAY` の出現は 86 行の説明文だけ）

### 分からなかったこと

- デーモン本体（`daemon.rs`、約 118 KB）は読んでいない。AT-SPI のシグナル購読がないという判断は、C のクライアントと FFI の層に受信の手段がないことにもとづく。
- セッション全体をプロキシ経由にできるか（niri の起動前にプロキシを立て、全アプリの `WAYLAND_DISPLAY` をそこへ向ける運用）。ソース上は禁止されていないが、性能と安定性は確かめていない。
- プロキシの解析器は、IME のプロトコル（`text-input`）の表を持たない（`dump.c` に該当する文字列がない）。日本語入力で確定したテキストを、キーイベントから復元することはできないと推測する。
- ブラウザ拡張から届く通知をどこまで記録に使えるかは、今回の範囲外で読んでいない。

## 3. codex-desktop-linux の Record & Replay

### 分かったこと

- 録画中のユーザー操作は、イベントとしては取っていない。タイムラインに行が増えるのは、CLI のサブコマンドか MCP ツールが呼ばれたときだけである。
- 録画の開始（`start_session`）は、診断、バックエンドの一覧、プロバイダーの準備状態を書き、スクリーンショットとアクセシビリティのスナップショットを 1 回ずつ取って終わる。この関数に、周期的に取得するループや、イベントを待つ処理はない。
- 録画中に増える行の入力源は 4 つである。ウィンドウ一覧から作る `desktop_snapshot`、呼び出し側が渡す JSON を保存する `browser_trace`、呼び出し側が渡す文字列を保存する `speech_context`、ユーザーのメモを保存する `mark` である。
- `desktop_snapshot` をいつ呼ぶかは、MCP サーバーの説明文でエージェントに委ねられている。説明文は「アプリやウィンドウが意味のある形で変わったときに `desktop_snapshot` を呼べ」と指示する。イベント駆動でもタイマーによるポーリングでもなく、LLM の判断による呼び出しである。
- `event_stream.rs` は取得の処理ではなく、変換の処理である。タイムラインの 1 行を、Sky のイベント形式の JSON に写して追記する。写し方は次のとおりで、イベント名と中身が一致していない。

  | タイムラインの行 | 出力するイベントの `kind` |
  |---|---|
  | `SpeechContext`（発話の書き起こし） | `keyboard.text_input` |
  | `UserMarker`（ユーザーのメモ） | `selection.changed` |
  | `DesktopSnapshot`、`BrowserTrace`、`Navigation` | `window.changed` |
  | `Diagnostic` | `debug.error` |
  | セッションの開始と終了 | `session.started`、`session.ended` |

- 上の表にない行（`Screenshot`、`AccessibilitySnapshot`、`ProviderEvidence` など）は、イベントにせず別ファイルへ書く。
- クリックやキー入力に対応するイベントは出力されない。`mouse` で始まる `kind` も、実際のキー入力から作る `keyboard.text_input` も、変換表にない。
- 入力の取得は未実装だと、ドキュメントが書いている。InputCapture/libei と X11 は「準備状態と証拠を記録するプロバイダー」であり、libei の生のイベントストリームと X11 の入力イベントの取得は「後続の作業」とされる。バックエンドの一覧でも、InputCapture/libei の注記は「準備状態のみ」である。
- AT-SPI のイベント購読も使っていない。`computer-use-linux/src/atspi_tree.rs` は Rust の `atspi` クレートでツリーを読むが、`RegisterEvent`、マッチルール、イベントストリームに当たる文字列は、このファイルに現れない。
- 設計の方針として、ドキュメントは録画を「座標のマクロ記録ではなく、デモから skill を作るコンパイラ」と位置づけ、ネイティブの記録は「盲目的なイベント記録としてではなく」拡張すると書いている。操作イベントを取らないのは、未着手であると同時に方針でもある。

### 根拠

- `incoming/codex-desktop-linux/record-replay-linux/src/event_stream.rs` 28-138 行（変換表）、7-18 行（イベントにならない行の書き先）
- `incoming/codex-desktop-linux/record-replay-linux/src/recorder.rs` 48-205 行（`start_session`）、207-291 行（`mark_session`、`record_speech_context`、`record_browser_trace`、`record_desktop_snapshot`）
- `incoming/codex-desktop-linux/record-replay-linux/src/mcp.rs` 413-440 行（`desktop_snapshot` ツール）、643 行（エージェントへの指示文）
- `incoming/codex-desktop-linux/record-replay-linux/src/backends.rs` 125-144 行（InputCapture/libei の注記）
- `incoming/codex-desktop-linux/docs/record-and-replay-linux.md` 3-9 行、341-342 行（方針）、345-352 行（候補バックエンドの表）、383-385 行（libei と X11 の入力取得が後続の作業であること）
- `incoming/codex-desktop-linux/computer-use-linux/src/atspi_tree.rs` 1-25 行（使用クレート）。購読に関する文字列の検索結果は 0 件

### 分からなかったこと

- 「Linux HUD」が `desktop_snapshot` を自動で呼ぶ頻度。ドキュメントは HUD もスナップショットを追記すると書くが、HUD の実装（`computer-use-linux-indicator` と Electron 側のパッチ）は読んでいない。
- `mcp.rs` は該当箇所の検索だけで、全文は読んでいない。録画中に走るバックグラウンドの処理がないという判断は、`recorder.rs` の全関数の一覧と、`mcp.rs` にスレッド起動やタイマーの呼び出しが検索で見つからなかったことにもとづく。
- 録画に付随して起動される Skysight の連続キャプチャ（60 秒間隔）が、録画のタイムラインにどう合流するか。

## 4. ツールキットごとのシグナル送出の条件

1 節は「仕様に定義があることと、各ツールキットが送ることは別である」と書いた。この節では、各ツールキットとコンポジタのソースを読み、シグナルを送る条件をどこまで決められるかを確かめる。パスは `incoming/toolkits/` からの相対で書く。

### 共通の前提：バスランチャーと ATK ブリッジ

#### 分かったこと

- `org.a11y.Status` を提供するのは at-spi2-core のバスランチャーである。rev `9d33237e`（2.62 系）のランチャーが公開するプロパティは `IsEnabled` だけで、`ScreenReaderEnabled` は定義にも取得処理にもない。
- このランチャーは、支援技術のイベント登録を見て `IsEnabled` を切り替える。レジストリの `EventListenerRegistered` シグナルを受けると、登録者を表に加えて `IsEnabled` を true にする。登録者のバス接続がすべて消えると false に戻す。NEWS によれば、この動作は 2.61.0 で入った。それより前は GSettings のキーの値に従っていた。
- true にするとき、ランチャーは GSettings の `org.gnome.desktop.interface` の `toolkit-accessibility` にも true を書く。false に戻すときは GSettings に書かない。登録者が消えたあとも、このキーは true のまま残る。
- Chromium と Firefox は、GTK4 や Qt と違って自前で D-Bus にシグナルを送らず、ATK のシグナルを出して at-spi2-core の ATK ブリッジ（`atk-adaptor`）に変換させる。ブリッジは、登録されたイベントに一致するシグナルだけをバスに送る。例外は `StateChanged`、`ChildrenChanged`、名前や役割の `PropertyChange` で、これらは登録の有無によらず送る。
- ATK ブリッジが送る `TextChanged` の variant には、挿入または削除された文字列が入る。

#### 根拠

- `at-spi2-core/bus/at-spi-bus-launcher.c` 93-95 行（`org.a11y.Status` の定義）、559-571 行（登録者が消えたときの処理）、573-616 行（`EventListenerRegistered` の処理）、759-808 行（プロパティの取得と設定）、812-846 行（`IsEnabled` の切り替えと GSettings への書き込み）
- `at-spi2-core/NEWS` 45-55 行（2.61.0 での変更）
- `at-spi2-core/atk-adaptor/event.c` 425-488 行（送るかどうかの判定）、1068-1110 行（`TextChanged` に文字列を入れる箇所）

### GTK4

#### 分かったこと

- GTK4 は `org.a11y.Status` を見ない。`gtk/a11y/` の読んだ 5 ファイルに、`Status`、`IsEnabled`、`ScreenReaderEnabled` という文字列は現れない。
- AT-SPI のバックエンドは既定で使われる。環境変数 `GTK_A11Y` が未設定なら、GTK はバックエンドの表を先頭から試し、Wayland と X11 のビルドでは AT-SPI が先頭にある。`GTK_A11Y=none` で無効になり、`GTK_A11Y=atspi` と `GTK_A11Y=accesskit` で明示的に選べる。
- Wayland では、セッションバスの `org.a11y.Bus` に `GetAddress` を呼んで、アクセシビリティバスのアドレスを得る。環境変数 `AT_SPI_BUS_ADDRESS` があればそれを優先する。アドレスが得られなければ、AT-SPI のコンテキストは作られない。
- シグナルを送る条件は「イベントを登録した支援技術が 1 つ以上あること」である。GTK は起動時にレジストリへ `GetRegisteredEvents` を呼び、以後は `EventListenerRegistered` と `EventListenerDeregistered` を購読して、登録者ごとの件数を表に持つ。送出の関数はどれも、先頭でこの表が空なら何もせずに戻る。
- 判定に使うのは登録者の有無だけで、登録されたイベントの種類は見ない。記録器が `StateChanged` だけを登録していても、GTK4 のアプリは `TextChanged` もバスに送る。受け取るかどうかは、記録器の `AddMatch` で決まる。
- 送るシグナルは次のとおりである。フォーカスは `StateChanged` の `focused`。ウィンドウの活性化は `StateChanged` の `active` と、`Event.Window` の `Activate`、`Deactivate`。テキストは `TextChanged`（`insert` か `delete`、開始位置、長さ、変更された文字列）、`TextCaretMoved`（位置）、`TextSelectionChanged`。リストなどの選択は `SelectionChanged`。
- Flatpak のサンドボックス内で、ポータルの版が 7 より古い場合は、登録の有無を確かめられないので常に送る。

#### 根拠

- `gtk/gtk/gtkatcontext.c` 700-715 行（バックエンドの表）、738-790 行（`GTK_A11Y` の解釈）
- `gtk/docs/reference/gtk/running.md` 589 行以降（`GTK_A11Y` の説明）
- `gtk/gtk/a11y/gtkatspicontext.c` 1922-1964 行（`GetAddress` の呼び出し）、1969-2040 行（アドレスの決定）、2046-2080 行（コンテキストの生成）
- `gtk/gtk/a11y/gtkatspiroot.c` 518-560 行と 680-725 行（登録者の表の更新）、790-842 行（サンドボックスの判定、購読、`GetRegisteredEvents`）、1141-1152 行（`gtk_at_spi_root_has_event_listeners`）
- `gtk/gtk/a11y/gtkatspicontext.c` 868-951 行（`TextChanged`、`TextCaretMoved`、`TextSelectionChanged`、`SelectionChanged`、`StateChanged` の送出）、1322-1345 行（`focused`、`active`、`Activate`、`Deactivate`）、1741-1850 行（`GtkAccessibleText` を実装するウィジェットからの送出）
- `gtk/gtk/a11y/gtkatspitext.c` 1000-1062 行と 1083-1106 行（`GtkEditable` の挿入、削除、キャレット、選択を拾う箇所）

#### 決まらなかったこと

- どのウィジェットがテキストのシグナルを出すか。送出の経路は `GtkAccessibleText` を実装するウィジェットと `GtkEditable` の 2 つだが、各ウィジェット（`GtkTextView`、`GtkLabel`、libadwaita や GtkSourceView のウィジェット）の実装は読んでいない。
- パスワード欄の扱い。`gtkatspitext.c` は `gtkpasswordentryprivate.h` を取り込んでいるが、入力された文字列を `TextChanged` に入れるかどうかは読んでいない。
- GTK3 のアプリ。GTK3 は ATK を使うので ATK ブリッジの条件に従うはずだが（推測）、GTK3 のソースは読んでいない。

### Chromium と Electron

#### 分かったこと

- Chromium が ATK ブリッジを読み込むかどうかは、`ShouldEnableAccessibility` の結果で決まる。判定は次の順である。環境変数 `ACCESSIBILITY_ENABLED`、`GNOME_ACCESSIBILITY`、`QT_ACCESSIBILITY` を順に見て、値が `1` なら有効、`0` なら無効とする。どれも設定されていなければ、`org.a11y.Bus` の `org.a11y.Status` の `IsEnabled` を読んで、その値に従う。D-Bus の応答がなければ、GSettings の `toolkit-accessibility` に従う。`ScreenReaderEnabled` は見ない。
- この判定を呼ぶ箇所は、読んだファイルでは 2 つである。1 つは、アプリケーションのルートノードを作るときの初期化である。もう 1 つは ATK のキーイベントの処理で、AXMode の `kNativeAPIs` が立っているときにだけ再判定する。初期化の時点で `IsEnabled` が false だったプロセスが、あとから true になったことに気づく経路は、読んだファイルにはない。
- ブリッジを読み込んでも、Web コンテンツのアクセシビリティツリーはまだ作られない。Chromium は AXMode というフラグの集合で段階を分けている。`kNativeAPIs` が立つまで、ATK のオブジェクトが作られるのはアプリケーションのノードとトップレベルのウィンドウだけである。
- Linux でプラットフォーム側から AXMode を上げるのは、支援技術による特定の ATK 関数の呼び出しである。関係の取得（`ref_relation_set`）と属性の取得（`get_attributes`）は、`kNativeAPIs`、`kWebContents`、`kExtendedProperties` を立てる。ソースのコメントは「ほとんどの支援技術はこれを呼ばないが Orca は呼ぶので、Orca の利用者に対して有効にする合図としてよい」と書いている。Web コンテンツのノードに対する、テキストの範囲の矩形や行境界を求める呼び出しは、`kNativeAPIs`、`kWebContents`、`kInlineTextBoxes` を立てる。名前、役割、子の取得は AXMode を変えない。
- コマンドライン引数 `--force-renderer-accessibility` は、起動時から AXMode を立てる。値は `basic`、`form-controls`、`complete`、`on-screen` で、値なしは `complete` にスクリーンリーダー用のフラグを足したものになる。この引数が設定するのは AXMode であり、ATK ブリッジの読み込みは別に `ShouldEnableAccessibility` で決まる。
- スクリーンリーダーの検出は、`/proc` を走査して `orca` という名前のプロセスを探す方法である。見つかると `complete` とスクリーンリーダー用のフラグを立てる。記録器は Orca ではないので、この経路では有効にならない。
- AXMode が立ったあとは、Web コンテンツのイベントが ATK のシグナルになる。フォーカスは `focus-event` と `focused` の状態変化。テキストは `text-insert` と `text-remove`（位置、長さ、文字列）で、対象は編集可能で読み取り専用でないノードとライブリージョンに限られる。キャレットは `text-caret-moved`、選択は `text-selection-changed`（選択範囲が空のキャレット移動では送らない）。これらが D-Bus に出るかどうかは、ATK ブリッジの判定（登録されたイベントとの一致）に従う。
- Electron のドキュメントは、`app.setAccessibilitySupportEnabled` を macOS と Windows の API として載せている。チュートリアルが挙げる外部からの有効化の手段は macOS の `AXManualAccessibility` だけで、Linux の手段は書かれていない。

#### 根拠

- `chromium/ui/accessibility/platform/atk_util_auralinux.cc` 30-34 行（環境変数の一覧）、125-176 行（`ShouldEnableAccessibility`）、179-190 行（初期化）、201-211 行（キーイベントでの再判定）
- `chromium/ui/accessibility/platform/atk_util_auralinux_gtk.cc` 12-18 行（`atk_bridge_adaptor_init` の呼び出し）
- `chromium/ui/views/accessibility/view_ax_platform_node_delegate_auralinux.cc` 185-193 行（ルートノードの生成時に初期化を呼ぶ箇所）
- `chromium/ui/accessibility/platform/ax_platform_node_auralinux.cc` 2588-2593 行（`kNativeAPIs` がないときに ATK オブジェクトを作らない条件）、2247-2256 行と 2264-2278 行（関係と属性の取得で AXMode を上げる箇所とコメント）、5222-5226 行（`kInlineTextBoxes`）、3728-3752 行（フォーカス）、4291-4330 行（テキストの挿入と削除）、3858-3886 行（選択とキャレット）
- `chromium/content/browser/accessibility/browser_accessibility_state_impl.cc` 310-357 行（`--force-renderer-accessibility`）、495-534 行（AXMode を上げる関数）
- `chromium/content/browser/accessibility/browser_accessibility_state_impl_auralinux.cc` 43-110 行（Orca の検出）、196-224 行（検出後の AXMode）
- `chromium/ui/accessibility/ax_mode.h` 233-249 行（`kAXModeBasic` と `kAXModeComplete` の定義）
- `electron/docs/tutorial/accessibility.md` 8-21 行、25-57 行、`electron/docs/api/app.md` 2369-2386 行、`electron/shell/browser/api/electron_api_app.cc` 1370-1387 行

#### 決まらなかったこと

- 記録器が購読だけをして ATK の関数を呼ばない場合、Web コンテンツのイベントは届かないと推測する。根拠は、AXMode を上げる呼び出しが、読んだファイルと GitHub のコード検索の範囲では上の関数に限られることである。Chromium の全体は読んでいないので、ほかの経路がないとは言い切れない。
- AT-SPI の `Accessible.GetAttributes` と `GetRelationSet` が、ATK ブリッジの中で上の ATK 関数に対応することは、関数名からの推定である。ブリッジの該当コードは読んでいない。
- ルートノードがいつ作られるか。起動直後か、最初のウィンドウの表示時かで、記録器がどれだけ先に起動している必要があるかが変わる。
- Electron が Chromium の有効化条件を変えているか。Electron の Chromium 向けパッチに `adjust_accessibility_ui_for_electron.patch` があるが、中身は読んでいない。
- Electron が Linux で `app.setAccessibilitySupportEnabled` を公開しているか。メソッドの登録箇所に OS の条件分岐は見当たらなかったが、ドキュメントは macOS と Windows に限っている。公開されていても、この API が設定するのは AXMode であり、ATK ブリッジの読み込みは変わらないと推測する。
- AXMode を一度上げたあと、Chromium が自動で下げるか。`browser_accessibility_state_impl.cc` には、隠れたタブのアクセシビリティを 5 分後に無効化する処理があり、スクリーンリーダーが検出されていないときに働く。この処理が有効になる条件（フィーチャーフラグの既定値）は読んでいない。

### niri

#### 分かったこと

- niri は `org.freedesktop.a11y.Manager` というバス名をセッションバスで取得し、`/org/freedesktop/a11y/Manager` に `KeyboardMonitor` と `PointerLocator` の 2 つのインターフェースを置く。at-spi2-core のヘッダが定義する a11y manager のバス名とパスは、これと一致する。
- 提供するのは、niri がセッションとして起動したときである（ディスプレイマネージャ経由か `niri-session`）。入れ子のウィンドウとして起動した場合や、TTY から `niri` を直接起動した場合は提供しない。wiki はこの対応を 25.08 以降としている。
- `KeyboardMonitor` の `WatchKeyboard` を呼んだクライアントは、すべてのキーの押下と解放を `KeyEvent` シグナルで受け取る。引数は、解放かどうか、修飾キーの状態、keysym、Unicode 文字、キーコードである。`WatchKeyboard` ではキーは通常どおりアプリにも届く。`GrabKeyboard` と `SetKeyGrabs` は、キーをアプリに渡さずに横取りする。
- これらのメソッドは、呼び出し元を確かめない。実装は送信者のバス名を表に記録するだけである。niri の Security Model の文書も、「niri の D-Bus インターフェースに届くものは、アクセシビリティのインターフェースを通じて、キーボード入力をすべて聞き取り、模倣できる」と書いている。
- niri 自身の UI は AccessKit で公開される。対象は、ワークスペースの切り替え、終了確認のダイアログ、ウィンドウ切り替え、スクリーンショット UI、オーバービュー、設定のエラー、ホットキー一覧の読み上げである。アプリのウィンドウの中身は、niri からは公開されない。
- wiki は、スクリーンリーダーで使える端末として GNOME Console と GNOME Terminal を挙げ、既定の Alacritty は対応していないと書いている。

#### 根拠

- `niri/docs/wiki/Accessibility.md` 3-16 行（対応の範囲と条件）、38 行（端末）
- `niri/docs/wiki/Security-Model.md` 28-31 行
- `niri/src/dbus/freedesktop_a11y.rs` 105-250 行（`KeyboardMonitor` のメソッドと `KeyEvent`）、252-296 行（キーごとのシグナル送出）、408-481 行（`PointerLocator`）、570-580 行（バス名の取得）
- `niri/src/dbus/mod.rs` 74 行と 153-170 行（a11y manager を始める箇所。条件は、セッションとして起動したか、デバッグ用の設定 `dbus_interfaces_in_non_session_instances` があること）
- `niri/src/input/mod.rs` 508-519 行（キー入力の処理から a11y manager を呼ぶ箇所）
- `niri/src/a11y.rs` 1-70 行（AccessKit のアダプタ）
- `at-spi2-core/atspi/atspi-constants.h` 1798-1799 行（バス名とパスの定数）

#### 決まらなかったこと

- 画面ロック中のキー入力が `KeyEvent` に流れるか。キー入力の処理の先頭付近で a11y manager を呼んでいるが、ロック状態との前後関係は読んでいない。
- `PointerLocator` からクリックを得られるか。読んだ範囲では、このインターフェースが提供するのはポインタ位置の変化の通知と、ポインタの下のウィンドウの問い合わせである。ボタンのイベントに当たるシグナルは見当たらなかった。

### Ghostty と端末

#### 分かったこと

- Ghostty の rev `3ffe84dc` の GTK ランタイムは、端末の内容をアクセシビリティに公開する。端末の表示面のウィジェットが `GtkAccessibleText` を実装し、役割は `terminal` である。
- この実装が入ったのは 2026-11-30 のコミットである。リリース版の v1.4.0（2026-10-27）には、実装のファイルがなく、表示面のソースに `AccessibleText` も役割の設定も現れない。
- 公開されるテキストは、ビューポート（いま表示されている行）である。1 行が端末の 1 行に対応し、キャレットはカーソル位置になる。スクロールバックは含まれない。
- 変更の通知は、支援技術が一度でもテキストを読んだあとに始まる。内容、キャレット位置、矩形のどれかを読まれた時点で内部のフラグが立ち、以後はフレームを描くたびに前回の内容との差分を取り、削除、挿入、キャレット移動を GTK に通知する。フラグが立つ前は、差分を取らない。
- GTK に通知したあとの送出は、GTK4 の条件（登録者が 1 つ以上）に従う。シグナルは `TextChanged` と `TextCaretMoved` になる。選択は実装されていない（「何も設定しない枠は GTK の既定のまま、つまり選択なし、属性なし」とコメントにある）。

#### 根拠

- `ghostty/src/apprt/gtk/class/surface.zig` 57 行、67-68 行（`GtkAccessibleText` の実装の登録）、4004 行（役割の設定）
- `ghostty/src/apprt/gtk/class/surface_a11y.zig` 33-35 行（フラグの説明）、73-86 行（フレームごとの確認の予約）、110-119 行（実装するメソッド）、218-237 行（読み取り時にフラグを立てる箇所）、262-290 行（差分と通知）
- `ghostty/src/a11y/text.zig` 1-3 行、47-60 行（ビューポートの行からテキストを作る箇所）
- v1.4.0 に実装がないことは、GitHub の API で `surface_a11y.zig` が 404 になることと、同タグの `surface.zig` の検索結果が 0 件であることで確かめた。

#### 決まらなかったこと

- 手元の Ghostty にこの実装が入っているか。パッケージの版による。
- VTE 系の端末の実装。VTE のソースは読んでいない。GNOME Console と GNOME Terminal がスクリーンリーダーで使えるという niri の wiki の記述が、今回の根拠のすべてである。
- 差分の通知が大量の出力（ビルドログなど）のときにどれだけの頻度になるか。

### Qt

#### 分かったこと

- Qt は `org.a11y.Status` の値でブリッジを有効にする。条件は、環境変数 `QT_LINUX_ACCESSIBILITY_ALWAYS_ON` が設定されているか、`ScreenReaderEnabled` が true か、`IsEnabled` が true かのいずれかである。環境変数 `AT_SPI_BUS_ADDRESS` があるときは、`Status` を見ずに有効にする。
- この判定は実行中も繰り返される。Qt は `org.a11y.Bus` の `PropertiesChanged` を購読しており、`Status` が変わるたびに判定し直す。起動後に `IsEnabled` が true になったアプリも、その時点でアクセシビリティバスに接続して自分を登録する。
- 有効になったあとは、登録されたイベントの種類だけを送る。Qt はレジストリの `GetRegisteredEvents` の結果からイベント名ごとのフラグを立て、`EventListenerRegistered` と `EventListenerDeregistered` のたびに読み直す。フラグを下ろす処理はないので、一度立ったフラグは登録が消えても残る。
- 送るシグナルは次のとおりである。フォーカスは、前の要素と新しい要素の `StateChanged`（`focused`）と、非推奨の `Event.Focus.Focus`。条件は `focus`、`object`、`object:state-changed` のどれかが登録されていること。テキストは `TextChanged`（`insert` か `delete`、位置、長さ、文字列）で、条件は `object` か `object:text-changed` の登録。`TextCaretMoved` と `TextSelectionChanged` も、それぞれの登録があれば送る。

#### 根拠

- `qtbase/src/gui/accessible/linux/dbusconnection.cpp` 38-44 行（`AT_SPI_BUS_ADDRESS`）、52-68 行（`Status` の監視）、96-116 行（有効化の判定）
- `qtbase/src/gui/accessible/linux/qspiaccessiblebridge.cpp` 32-51 行、63-79 行（有効化後の登録）、81-87 行（無効のときは通知を捨てる）
- `qtbase/src/gui/accessible/linux/atspiadaptor.cpp` 721-875 行（イベント名からフラグへの対応）、877-903 行（`GetRegisteredEvents` と再読み込み）、1094-1097 行（フォーカス）、1107-1156 行（テキスト変更）、1167-1193 行（キャレットと選択）、1439-1459 行（フォーカスのシグナルの中身）

#### 決まらなかったこと

- at-spi2-core 2.62 系のランチャーには `ScreenReaderEnabled` がないので、Qt がこのプロパティを読んだ結果は false になると推測する。QtDBus が存在しないプロパティの読み取りにどう応答するかは確かめていない。`IsEnabled` が true なら結果は変わらない。
- Qt Quick と Qt Widgets のどのコントロールがテキストのイベントを出すか。ブリッジより上の層は読んでいない。
- KDE のアプリが使う Qt の版と、読んだ rev の差。

### Firefox

#### 分かったこと

- Firefox がアクセシビリティを有効にする判定は、次の順である。設定 `accessibility.force_disabled` が無効側の値なら無効、強制有効側の値なら有効。次に環境変数 `GNOME_ACCESSIBILITY` があれば、その数値が 0 以外なら有効。次に `org.a11y.Status` の `IsEnabled` に従う。D-Bus から値を得られなければ、GSettings の `toolkit-accessibility` に従う。`ScreenReaderEnabled` は見ない。
- `IsEnabled` の変化は実行中も監視される。Firefox はウィンドウの生成前に `org.a11y.Status` のプロキシを作り、プロパティの変化で `IsEnabled` が true になると、フォーカス中のウィンドウに活性化のイベントを送ってアクセシビリティを始める。
- 有効になったあとは、ATK のシグナルを出す。フォーカスは `focused` の状態変化。テキストは `text-insert` と `text-remove`（位置、長さ、文字列）。キャレットは `text_caret_moved`、選択は `text_selection_changed`。D-Bus に出るかどうかは、ATK ブリッジの判定に従う。

#### 根拠

- `firefox/accessible/atk/Platform.cpp` 151 行（環境変数名）、156-171 行（プロパティ変化の処理）、175-230 行（プロキシの生成）、232-262 行（判定）、56 行と 112 行（ATK ブリッジの読み込み）
- `firefox/accessible/base/nsAccessibilityService.cpp` 94 行（設定名）、2324-2334 行（設定値の読み取り）
- `firefox/accessible/atk/AccessibleWrap.cpp` 1009-1010 行（選択）、1062-1076 行（フォーカス）、1078-1084 行（キャレット）、1115-1160 行（テキスト変更）

#### 決まらなかったこと

- `accessibility.force_disabled` の具体的な値。列挙の定義は別のヘッダにあり、読んでいない。読んだのは、設定値を上下限に丸める処理だけである。
- 判定がどの時点で呼ばれるか。呼び出し元（GTK のウィンドウの実装）は読んでいない。
- Chromium のような段階的な有効化が Firefox にあるか。キャッシュする情報の範囲を決める関数が `Platform.cpp` にあるが、Linux では引数をそのまま返すだけである。

### 記録器が有効化することの副作用

確かめた事実から導ける範囲で書く。性能を実測した値は、読んだソースとドキュメントにはなかった。

- 記録器が `RegisterEvent` を呼ぶと、at-spi2-core 2.61.0 以降では `IsEnabled` が true になる。記録器が動いている間は、アクセシビリティが有効な状態が続く。
- GTK4 のアプリは、登録者がいる間、状態変化とテキスト変更のたびに D-Bus シグナルを送るようになる。GTK のコメントは、登録者を確かめる理由を「何かが聞いていると分かるまで D-Bus の通信をできるだけ遅らせたい」と書いている。
- Qt のアプリは、アクセシビリティバスに接続して自分を登録し、登録された種類のイベントを送るようになる。
- Firefox は、実行中でもアクセシビリティを始める。アクセシビリティツリーの構築にかかるコストは、読んだ範囲には書かれていない。
- Chromium と Electron は、次に起動したプロセスから ATK ブリッジを読み込む。Web コンテンツのツリーは、記録器が属性や関係の取得を呼ぶまで作られない。Electron のドキュメントは「アクセシビリティツリーの描画はアプリの性能に大きく影響しうる。既定で有効にすべきではない」と書いている。Chromium のコメントは、`kNativeAPIs` だけを立てることの性能への影響は小さいと書いている。
- GSettings の `toolkit-accessibility` が true に書き換わり、記録器を止めても戻らない。Chromium と Firefox は D-Bus から値を得られないときにこのキーを読むので、次回以降の起動に影響する可能性がある。
- `ScreenReaderEnabled` を true にする手段は、読んだ rev のランチャーにはない。古い版で true にした場合に変わるのは、読んだ 4 つのうち Qt だけである。GTK4、Chromium、Firefox はこのプロパティを読まない。

根拠は各項の節に挙げたものに加えて、`gtk/gtk/a11y/gtkatspiroot.c` 826-830 行（GTK のコメント）、`electron/docs/api/app.md` 2386 行、`chromium/content/browser/accessibility/browser_accessibility_state_impl.cc` 505-510 行である。

### まとめの表

「登録」は、支援技術がレジストリに `RegisterEvent` でイベントを登録していることを指す。Chromium、Electron、Firefox の 3 列のシグナルは、ATK ブリッジを通るので、該当するイベントの登録があるときに D-Bus へ出る。

| ツールキット | 有効化の条件 | フォーカス | テキスト変更 | 選択とキャレット |
|---|---|---|---|---|
| GTK4 | 既定で AT-SPI に接続する。`GTK_A11Y=none` で無効。`Status` は見ない。送出は登録者が 1 つ以上あるとき | `StateChanged`（`focused`） | `TextChanged`（文字列つき） | `TextCaretMoved`、`TextSelectionChanged` |
| Qt | `IsEnabled` か `ScreenReaderEnabled` が true、または `QT_LINUX_ACCESSIBILITY_ALWAYS_ON`。実行中の変化に追従する | `StateChanged`（`focused`）と `Focus`。`focus` か `object` 系の登録が要る | `TextChanged`（文字列つき）。`object:text-changed` の登録が要る | `TextCaretMoved`、`TextSelectionChanged`。それぞれの登録が要る |
| Chromium / Electron | 起動時に `ACCESSIBILITY_ENABLED=1` などの環境変数、または `IsEnabled` が true。Web コンテンツは、支援技術が属性か関係の取得を呼ぶか、`--force-renderer-accessibility` を付けたとき | `focused` の状態変化 | 編集可能なノードとライブリージョンの挿入と削除（文字列つき） | キャレット移動。選択は範囲が空でないとき |
| Firefox | `GNOME_ACCESSIBILITY=1`、または `IsEnabled` が true。実行中の変化に追従する。`accessibility.force_disabled` で上書きできる | `focused` の状態変化 | 挿入と削除（文字列つき） | キャレット移動、選択 |
| Ghostty（main ブランチ） | GTK4 の条件に加えて、支援技術が一度テキストを読むこと。v1.4.0 は非対応 | GTK4 に従う（ウィジェット単位） | ビューポートの差分を `TextChanged` で送る | `TextCaretMoved` のみ。選択は未実装 |
| niri | セッションとして起動したとき。25.08 以降 | 対象外（アプリの中身は公開しない） | 対象外 | 対象外。キーは `KeyboardMonitor` の `KeyEvent` で得られる |

## niri 上で操作イベント記録を実現する現実的な経路

確認できた事実から言えることだけを並べる。各項目の末尾に、実機での確認が要る点を書く。

- フォーカスしているウィンドウの変化は、`zwlr_foreign_toplevel_manager_v1` の `activated` 状態で、イベントとして受け取れる。Wayluse の `focus.c` がこの接続を常時保っており、niri 26.04 以降を対象にしている。プロキシを通っていないアプリも対象になる。
- UI 要素単位のフォーカス、テキスト変更、選択は、AT-SPI のシグナルを購読して得る。必要な呼び出しは `AddMatch` と `Registry.RegisterEvent` で、対象を全アプリにするには `app_bus_name` を空にする。GTK4 のアプリは、この登録だけでシグナルを送り始める。Qt と Firefox のアプリは、`IsEnabled` が true になった時点で送り始める（at-spi2-core 2.61.0 以降なら登録で true になる）。Qt は登録された種類だけを送るので、記録器は必要なイベントをすべて登録する。実機で確認が要るのは、手元の at-spi2-core の版と、各アプリから届くシグナルの件数である。
- 記録器は、Chromium と Electron のアプリより先に起動して登録を済ませておく必要がある。読んだ範囲では、これらが ATK ブリッジを読み込むかどうかを決めるのは初期化のときだけだからである。記録器の起動順に頼らないなら、対象アプリを `ACCESSIBILITY_ENABLED=1` 付きで起動する。
- Chromium と Electron の Web コンテンツについては、購読に加えて記録器からの呼び出しが要る。ウィンドウのノードに対して属性か関係の取得を呼ぶと、Chromium は Web コンテンツのアクセシビリティを有効にする。この呼び出しが AT-SPI 経由で実際に働くか、有効化でアプリがどれだけ遅くなるかは、実機で確認が要る。エディタやチャットが Electron のアプリなら、この確認の結果で記録できる範囲が大きく変わる。
- 端末（Ghostty）の内容は、リリース版では AT-SPI から取れない。main ブランチの実装が入った版を使うか、端末の内容は別の手段（シェルの履歴など）で取ることになる。main ブランチの実装でも、得られるのはビューポートの差分であり、記録器が一度テキストを読んでからでないと通知は始まらない。
- AT-SPI のシグナル受信は、Wayluse にそのままでは載っていない。選択肢は 2 つある。Wayluse の C クライアントに受信を足すか（上の 3 か所）、記録用のプロセスを別に作り、シグナルを扱える既存のライブラリ（libatspi、または codex-desktop-linux が使う Rust の `atspi` クレート）で購読するかである。後者のライブラリがイベント購読を提供していることは、libatspi についてはソースで確認し、`atspi` クレートについては確認していない。
- キー入力そのものは、niri では a11y manager の `KeyboardMonitor` から取れる。`WatchKeyboard` を呼んだクライアントに、niri は全キーの押下と解放を `KeyEvent` シグナル（keysym、Unicode 文字、修飾キーの状態）で送る。libatspi の新しいデバイス API は、このインターフェースに接続する。at-spi2-core のレガシーなキーリスナが Wayland で動かないことは変わらない。
- `KeyboardMonitor` で得られるのはキーであって、入力されたテキストではない。IME で確定した日本語は、keysym からは復元できないと推測する（IME の確定文字列は、コンポジタが処理するキーイベントとは別に、アプリへ渡されるため）。パスワードの入力も区別なく届く。入力されたテキストは `TextChanged` と `TextCaretMoved` から得て、キーイベントの用途はショートカットなどの操作の検出に限るのが妥当である。Computer History の `keyboard.text_input` に相当するものを、キー入力ではなくテキスト変更から作るという overview.md の見立ては、この範囲では裏づけられた。
- クリックは 2 通りの取り方が考えられ、どちらも制約がある。1 つは、AT-SPI の状態変化（`focused`、`selected`、`checked` など）からクリックの結果を推定する方法で、座標もクリックの事実も得られない。もう 1 つは、Wayluse のプロキシを通したアプリについて `wl_pointer.button` を読む方法で、対象がプロキシ経由で起動したアプリに限られ、通知の経路を新しく作る必要がある。
- ブラウザの中は AT-SPI ではなく拡張から取るのが Wayluse の設計であり、拡張からデーモンへ通知を送る経路はプロトコルにある（`2026-nakasyou.md` に記載）。ブラウザ内の操作イベントに使えるかは、今回は調べていない。
- 既存の実装を転用して済む部分はない。codex-desktop-linux は操作イベントを取っておらず、Wayluse は取れる位置にいるが取り出していない。Linux の操作イベント記録は、今回の 3 つのソースのどれにも実装されていない。

次に実機で確かめる作業は、次の 4 つである。上から順に行う。

1. 手元の at-spi2-core と Ghostty の版を調べる。at-spi2-core が 2.61.0 以降なら、`RegisterEvent` だけで `IsEnabled` が true になる。それより前なら、記録器が `IsEnabled` を書く必要がある。
2. niri のセッションで、アクセシビリティバスに対して `RegisterEvent` と `AddMatch` を行い、GTK4 のアプリと Qt のアプリで `StateChanged`、`TextChanged`、`TextCaretMoved`、`TextSelectionChanged` が届くことを確かめる。
3. 記録器を先に起動した状態で、ブラウザと Electron のアプリ（エディタ、チャット）を起動し、AT-SPI のツリーにアプリが現れるかを見る。現れたら、ウィンドウのノードに属性の取得を呼び、Web コンテンツ内のフォーカスとテキスト変更が届くかを数える。あわせて、有効化の前後でアプリの応答が変わるかを見る。
4. `org.freedesktop.a11y.Manager` の `WatchKeyboard` を呼び、`KeyEvent` が届くかを確かめる。
