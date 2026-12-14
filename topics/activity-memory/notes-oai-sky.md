# `@oai/sky` と Linux 版 ChatGPT デスクトップアプリ

調査日は 2026-12-14。OpenAI が配布する Linux 版 ChatGPT デスクトップアプリの `.deb`（`chatgpt_26.1209.41427_amd64.deb`、sha256 `f5b16493…f82950`）を展開し、静的に読んだ。取得元は OpenAI の apt リポジトリ（`persistent.oaistatic.com/codex-app-prod/linux/deb`）で、ハッシュは codex-desktop-linux が `nix/upstream-linux-packages.json` に記録している値と一致した。
読んだのは、同梱の `@oai/sky` 0.8.5 のファイル構成とドキュメントの冒頭、ネイティブのバイナリ `sky_linux_x64` から抜き出した文字列、`app.asar` を展開した Electron 側の JavaScript（minify 済み）である。実行はしていない。展開物は `incoming/chatgpt-linux/` にあり、公開していない。
macOS 側の記述は `incoming/skysight/wisp-DESIGN.md`（`@oai/sky` 0.6.32 の解析）による。

## 分かったこと

### Linux 版のアプリと Computer History

- **公式の Linux 版アプリは存在する**。以前の記述（「codex-desktop-linux は macOS アプリからビルドする」）は誤りで、codex-desktop-linux は OpenAI 署名の Linux 用 `.deb` を再パッケージしている。
- **Computer History は Linux 版では動かない**。Skysight の制御コードは Linux 版の `app.asar` にも入っているが、記録コントローラを組み立てる箇所が `"darwin" === process.platform` を条件にしている。
- **同梱プラグインに記録系がない**。Linux 版の `plugins/openai-bundled/plugins/` は `browser`、`chrome`、`codex-app-tools`、`deep-research`、`latex`、`plan`、`unified-computer-use`、`visualize` の 8 つで、macOS 版にある `computer-history` と `record-and-replay` がない。
- **`sky_linux_x64` に記録の機能はない**。抜き出した文字列に `skysight` は 1 件もない。

### Linux の Computer Use（`sky_linux_x64`）

- **Rust 製で、X11 専用である**。動的リンクは `libX11.so.6` と libc 類だけで、XTEST の文字列がある。`wayland`、`wlr`、`portal`、`pipewire`、`libei`、`uinput`、`evdev` の文字列は 1 件もない。ドキュメントもウィンドウを「X11 のウィンドウ ID」「X11 のウィンドウクラス」で説明している。
- **AT-SPI は D-Bus を直接話す**。`org.a11y.Bus` と、`org.a11y.atspi` の `Registry`、`Action`、`Component`、`Text`、`EditableText`、`Table`、`Hypertext` の文字列がある。`libatspi` はリンクしていない。Wayluse の `packages/at-spi` と同じ方針である。
- **AT-SPI のシグナルは購読していない**（文字列からの推論）。`RegisterEvent`、`AddMatch`、`object:` で始まるイベント名は 1 件もない。操作後の待ちは `action_settler` で行う。
- **Linux は常に木の全体を返す**。macOS は差分を返せるが、Linux 向けのドキュメントは「常に完全なアクセシビリティの状態を返す」と書いている。木の出どころは `at_spi` か、依存のない `x11` のフォールバックである。
- **Wayluse の `sky-compatible` は公式の定義とよく一致する**。`FullDesktopComputerUseClient` のメソッド名、`AccessibilityNode` の欄、`ax_tree_source` の値、`action_settler` というファイル名まで同じである。公式の `src/targets/linux/` と Wayluse の `src/backend/`、`src/types/full-desktop/` が対応する。

### Skysight の制御と設定の形（Electron 側のコードから）

macOS でしか使われないが、形は Linux 版の `app.asar` から読める。

- **状態**: `state` は `stopped`、`running`、`paused` の 3 値。ほかに `eventStreamRootPath`、`currentSegmentEventsPath`、`currentSegmentMetadataPath`、`suppressedEventsPath`、`startedAt`、`endedAt` を持つ。記録しなかったイベントを書く専用のパス（`suppressedEventsPath`）がある。
- **観測の設定**: `defaultApplicationBehavior` と `defaultURLBehavior` がそれぞれ `observe` か `do_not_observe`。これに `allowlist` と `blocklist` が付く。項目は `{scope: "app" | "url", bundleID, urlDomain}` である。既定で観測しない設定にして許可リストで足す使い方ができる。
- **観測ポリシーの更新**: `{observe: boolean, target: {scope, bundleID, urlDomain}}`。アプリ単位かドメイン単位で 1 件ずつ切り替える。
- **一時停止**: 期間は `thirty_minutes`、`one_hour`、`until_tomorrow` の 3 つ。
- **履歴の消去**: 範囲は `application_session`、`last_ten_minutes`、`last_hour`、`last_day` の 4 つ。アプリの 1 セッション分だけを消せる。
- **利用状況のイベント名**: `SkysightServiceStarted`、`Stopped`、`Paused`、`Resumed`、`SkysightObservationSettingsUpdated`、`SkysightMemorySummaryFinished`、`SkysightMcpServerLaunched`、`SkysightMcpToolCalled`、`SkysightHistoryCleared` がある。Skysight には MCP サーバーがあると読める。

## 分からなかったこと

- 公式が Linux で Computer History を出す予定があるか。コードは共有されているが、Linux 向けの収集部分は見当たらない。
- `sky_linux_x64` が Wayland のセッションでどう振る舞うか。XWayland 経由のウィンドウだけを扱えると推測されるが、実行していない。
- Skysight の MCP サーバーが公開するツールの一覧。macOS 版のバンドルにある。
- macOS のネイティブ側（`SkyComputerUseService`）の収集の実装。今回は読んでいない。

## 作るものへの影響

- **公式の Linux 版は X11 専用で、記録もない**。niri のような Wayland のコンポジタでは、操作も記録も公式の実装に頼れない。Wayluse を土台にする案は、公式と重ならない。
- **AT-SPI のシグナル受信は公式にも Wayluse にもない**。記録のために足す部分は、どちらからも借りられない新規の実装になる。
- **設定の形は借りられる**。既定の振る舞い 2 つと許可リスト、拒否リストの組は、Linux では `bundleID` を `app_id` に置き換えればそのまま使える。codex-desktop-linux の除外ルール（部分文字列の一致）より正確である。
- **抑止の記録を分ける**。記録しなかったイベントを別のファイルに書く設計は、除外が効いているかを後から確かめるのに使える。
- **消去の単位にアプリのセッションを入れる**。「さっきのアプリの分だけ消す」ができる。
- **AX ノードの形を揃える**。`sky-compatible` の `AccessibilityNode` は公式と一致しているので、これに合わせれば操作と記録で同じ要素の表現を使える。
