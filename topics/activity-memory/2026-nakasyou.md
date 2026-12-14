# Wayluse: "Standard"-level Computer Use for Wayland

GitHub リポジトリ（MIT）、2026

https://github.com/nakasyou/wayluse

- nakasyou

対象は dotnix が pin している rev `45013293` の `README.md`、`docs/unified-ax-design.md`、`docs/browser-bridge-protocol.md`、`docs/daemon-persistence.md`、`packages/at-spi/README.md`、`packages/sky-compatible/README.md` である。
ソース本体は読んでいない。

## どんなもの？

- Wayland のデスクトップをエージェントが操作するための Computer Use 実装。記録の仕組みではなく、操作の仕組みである。
- 1 つの Rust 製デーモン（`wayluse daemon`）が、Wayland のプロキシ、AT-SPI2 のブリッジ、Chromium 拡張とのブリッジ、アクセシビリティのスナップショットの保管をまとめて担う。
- クライアントは 2 種類ある。CLI（`wayluse snap`、`click` など）と、stdio の JSON-RPC 2.0 ゲートウェイ（`wayluse connect`）である。TypeScript の `sky-compatible` パッケージは後者を起動して使う。
- dotnix はこのデーモンを `graphical-session.target` に結び付いた systemd の user unit として常駐させ、Chromium 拡張と Native Messaging host も入れている。

## 先行研究と比べてどこがすごいの？

- 特定のコンポジタに依存しない、と README が掲げている。codex-desktop-linux の Computer Use はコンポジタごとの経路（GNOME、KDE、Sway、Hyprland、COSMIC）を持つ。
- ユーザーのフォーカスを奪わずに、すでに動いているアプリを調べて操作できる。
- `sky-compatible` は OpenAI の `@oai/sky` の Linux API に従う。公式の Computer History（Skysight）は、macOS ではこの Sky の Computer Use と同じネイティブサービスに同居している。Wayluse は、その土台にあたる部分の Linux 版とみなせる。

## 技術や手法の"キモ"はどこにある？

- **外部依存のない AT-SPI2 クライアント**（`packages/at-spi`、C）: `libatspi`、`libdbus`、GLib を使わず、D-Bus のワイヤープロトコルを Unix ドメインソケットの上に自前で実装している。`org.a11y.Bus.GetAddress()` でバスを見つけ、ウィジェットのツリーをたどり、境界と状態を読み、`Action`、`Text`、`EditableText`、`Value`、`Selection` を呼ぶ。
- **ブラウザの中身は AT-SPI ではなく拡張から取る**: AT-SPI のツリーからは Web コンテナ（`document_web` など）を取り除き、代わりに `tab:<id>` の surface として扱う。`--deep` を付けると、CDP 経由のアクセシビリティツリーをその位置に挿入する。
- **Chromium 拡張とのブリッジ**: MV3 の拡張が Native Messaging で `wayluse browser-host` と話し、そこからデーモンのソケットにつながる。拡張は `debugger` 権限と全 URL へのアクセスを持ち、ネットワークのキャプチャ（HAR）とコンソールログも取れる。
- **拡張からの通知を event listener に配る経路がある**: ブリッジのプロトコルでは、`id` のないメッセージが通知として event listener に配られる。閲覧履歴を返す `getUserHistory` もある。
- **統一された参照**: スナップショットの要素を `@s001:3` のような参照で指し、まずアクセシビリティの意味的なアクションか CDP の入力を試み、だめなら Wayland の入力に落とす 2 段構えで操作する。
- **Nix での常駐**: `wayluse service install` はストアパスを書いた可変の unit を作るので、dotnix は Home Manager で unit を定義している。

## どうやって有効だと検証した？

- 評価実験はない。ファイル一覧には、AT-SPI クライアントの単体テスト（モックの D-Bus サーバーに対するもの）、Wayland プロキシの結合テスト（weston と niri に対するもの）、`sky-compatible` と拡張のテストがある。
- niri に対する結合テスト（`tests/niri_integration.sh`）がある。dotnix のコンポジタは niri である。

## 議論はあるか？

- **常時記録の経路は書かれていない**: 読んだ 6 本のドキュメントの範囲では、Wayluse はエージェントの要求に応じてスナップショットを返す。ユーザーの操作を継続して記録する機能はない。
- **AT-SPI のイベント購読の有無が分からない**: `packages/at-spi` の README が挙げるのはメソッド呼び出しだけで、フォーカス変更やテキスト変更のシグナルを購読する記述はない。Computer History のような操作イベントの記録に再利用できるかは、ソースを読まないと判断できない。
- **Wayland プロキシで見える範囲が分からない**: プロキシを通るのがデーモン経由で起動したアプリだけなのか、既存のアプリも含むのかは、読んだ範囲では確定できなかった。README は「すでに動いているアプリをフォーカスを動かさずに調べて操作できる」と書いている。
- **拡張の権限が広い**: `debugger` と全 URL へのアクセスを持つ。Firefox は `debugger` API がないので非対応である。
- **新しいアプリの起動はフォーカスを奪う**と README が制限として書いている。
- **Android は対象外**である。
- スターは 38 で、2026 年 11 月時点で活発に更新されている。

## 次に読むべき論文はあるか？

1. nakasyou (2026). [Unified Accessibility & Browser Automation](https://github.com/nakasyou/wayluse/blob/main/docs/unified-ax-design.md). GitHub.
   - デーモン、AT-SPI、拡張の関係を示す構成図。写しは `incoming/wayluse/upstream/docs/`。
2. nakasyou (2026). [packages/at-spi](https://github.com/nakasyou/wayluse/tree/main/packages/at-spi). GitHub.
   - `atspi_dbus.c`（約 41 KB）と `atspi_client.c`。シグナルの購読を足せる構造かを確かめる対象である。今回は未読である。
3. missuo (2026). [wisp DESIGN.md](https://github.com/missuo/wisp/blob/main/DESIGN.md). GitHub.
   - macOS の Sky の解析。操作の後に `AXObserver` で UI の落ち着きを待つ仕組みが書かれており、AT-SPI のシグナルで同じことをする際の参考になる。
4. ilysenko (2026). [codex-desktop-linux](https://github.com/ilysenko/codex-desktop-linux). GitHub.
   - Linux の Computer Use の別実装と、その上に載せた記録機能。要約は `2026-ilysenko.md`。
