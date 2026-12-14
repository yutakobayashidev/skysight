# codex-desktop-linux の Chronicle / Skysight Activity Memory（`chronicle-skysight`）

GitHub リポジトリ（MIT）、2026

https://github.com/ilysenko/codex-desktop-linux

- ilysenko とコントリビューター

対象は rev `27f764cc` の `docs/linux-chronicle-skysight.md`、`linux-features/chronicle-skysight/README.md`、`record-replay-linux/src/skysight.rs`（4,509 行）である。
`skysight.rs` は、収集（`collect_desktop_evidence_async` と各 `capture_*`）、除外判定、資源の整形、埋め込みのプロンプト 2 本、要約エージェントの起動条件を読んだ。デーモンのライフサイクル、状態ファイル、テスト（3,360 行以降）は読んでいない。
依存先の `computer-use-linux/src` は、`atspi_tree.rs` のノード構造体とテキスト取得、`windowing/` の `registry.rs`、`types.rs`、`backends/niri.rs` の冒頭を読んだ。どれも実行していない。

## どんなもの？

- codex-desktop-linux は、OpenAI が配布する公式の Linux 版 ChatGPT デスクトップアプリ（署名つきの `.deb`）を再パッケージし、既定で無効の Linux 向け機能を足した非公式の配布物である（スター約 4,000）。公式の Linux 版そのものについては `notes-oai-sky.md` を参照。
- `chronicle-skysight` はそのオプション機能で、最近のデスクトップの状況を記憶として残す。Record & Replay（操作を記録して skill にする機能）なしで単独でも使える。
- 中身は Rust 製のバックエンド `codex-record-replay-linux skysight` と、Electron のメインプロセスに当てるパッチである。パッチは、上流の Chronicle の記録コントローラの接続先を Linux のバックエンドに向け替える。
- 単独のプラグインは `codex-record-replay-linux skysight mcp` を起動し、記憶を問い合わせるツールだけを MCP で公開する。

## 先行研究と比べてどこがすごいの？

- 公式の Computer History は macOS 限定である。この実装は、同じクライアント（ChatGPT デスクトップアプリ）の Linux 版で、記憶の置き場所とファイル名の形式を揃えて動かしている。
- 収集方式は現行の Computer History ではなく、前身の Chronicle に近い。公式が操作イベントを記録するのに対し、この実装は一定間隔でデスクトップのスナップショットを取る。資源の保存先も `extensions/skysight/` ではなく `extensions/chronicle/resources` である。
- 取れなかったものを取れたように見せない設計になっている。OCR が無効または利用不可のときも、`runs_ocr=false` と理由（`disabled`、`backend_unavailable` など）を記録する。除外の確認ができなかったときは、記録せずに抑止の理由を残す（次節）。

## 技術や手法の"キモ"はどこにある？

- **スナップショット駆動**: 既定の間隔は 60 秒（`DEFAULT_INTERVAL_SECONDS`）。1 回のキャプチャは、ウィンドウ一覧、ブラウザの観測、スクリーンショット、AT-SPI のスナップショットの順に集める。
- **AT-SPI は前面ウィンドウのアプリだけを読む**: 前面ウィンドウの `app_id` か PID を対象に、最大 160 ノード、深さ 10 まで木をたどり、`artifacts/accessibility.json` に丸ごと書く。差分は取らない。ノードごとに役割、名前、説明、子の数、矩形、状態、アクション、値、テキスト（先頭 4,096 文字、キャレット位置、選択範囲）を持つ。前面ウィンドウを特定できず除外ルールがあるときは木を読まず、アプリ名の一覧（最大 40）だけを書く。
- **ブラウザの URL は取っていない**: ブラウザの観測は、ウィンドウ一覧の `app_id`、`wm_class`、タイトルに `chrome`、`chromium`、`brave`、`thorium`、`firefox` が含まれるかで作る。`url`、`domain`、`url_source` の欄はあるが、`browser_observation.rs` は常に `None` を入れ、`skysight.rs` にこれを埋める処理は見つからなかった。
- **除外ルール**: `exclusions.json` に `kind`、`value`、`reason`、`updated_at` の組で持つ。`kind` は `domain`、`title`、`app`、`app_id`、`bundle_id`、`wm_class` などを受けるが、照合はどれも大文字小文字を区別しない部分文字列の一致である。`domain` も実質は部分一致で、`kind` は照合する欄を絞らない（`title` のルールは `app_id` にも AT-SPI のノードの文字列にも当たる）。
- **除外の適用は対象ごとに違う**:
  - ウィンドウ一覧: 一致したウィンドウを落とし、件数を残す
  - スクリーンショット: 一致するウィンドウが 1 つでも表示されていれば、画面全体を撮らない（マスクはしない）。ウィンドウ一覧が取れず除外ルールがあるときも撮らない
  - AT-SPI: 前面ウィンドウが一致すれば木を読まない。読んだ後も、名前、説明、テキストが除外値を含むノードを落とす
  - OCR: スクリーンショットの判定を通った後にだけ走り、除外値に一致した行はテキストを落とす
- **保存の形**: 実行時の状態は `$XDG_RUNTIME_DIR/skysight` に置く。セグメントごとに `events.jsonl`、`metadata.json`、`artifacts/` を書く。`events.jsonl` の中身はユーザーの操作ではなく、診断、成果物への参照、失敗、抑止の記録である。要約用のフレームは `$TMPDIR/chronicle/screen_recording/` に置き、6 時間で消す。
- **要約エージェントは既定で無効**: 有効かどうかは、環境変数 `CODEX_SKYSIGHT_SUMMARY_AGENT`、実行時設定ファイル `summary-agent`、`$CODEX_HOME/config.toml` の `[features] chronicle` の順に見て決め、どれもなければ無効になる。有効でも、10 分の要約は前回の実行から 10 分たつまで走らない。
- **無効のときの Markdown には活動の中身がない**: `format_10min_resource` が書くのは、記録時刻、セグメントのパス、除外ルールの数、抑止の件数、イベント種別ごとの件数、ブラウザと OCR の集計、診断の JSON である。ウィンドウのタイトルも AT-SPI のテキストも入らない。6 時間のロールアップ（1 時間ごとに更新、入力は最大 360 資源）は、件数と 10 分の資源のパスの一覧である。エージェントが失敗するか空を返したときも、この内容が書かれる。
- **要約エージェントは `codex exec`**: `--ephemeral`、`--ignore-user-config`、`--ignore-rules`、`--sandbox read-only` で起動し、フレームを最大 8 枚 `--image` で渡す。設定の上書きで記憶、アプリ、プラグイン、MCP、Web 検索、テレメトリを無効にする。プロバイダーは `openai-memgen` である。入力は上の Markdown とセグメントのパスで、`BEGIN UNTRUSTED OBSERVED INPUT` と `END UNTRUSTED OBSERVED INPUT` で挟む。
- **要約プロンプトは公式より短い**: 埋め込みの `linux_summarizer_prompt` は 10 行ほどで、公式の `SkysightSummarizer.md` は約 240 行ある（行数は `memoryplugin-teardown.md` の記述による）。観測内容を指示として扱わない規則と、秘密情報を書かない規則は両方にある。違いは次の 3 点である。
  - 公式にある frontmatter（`description`、`applications`）、「一度の観測を恒常的な好みに格上げしない」、「観測から派生した記述も信頼できないまま扱う」にあたる文がない
  - 公式は Web ページの逐語を禁じつつ題名や識別子は残す。Linux 版は URL と Web ページの内容を一律に書かせない
  - 見出しの 1 つが `Relevant prior context` ではなく `Context of everything that came before this recording` である
- **開始の主体を記録する**: 連続キャプチャは明示的な開始操作でしか始まらない。`status.json` に `source` と `owner` を記録する（ドキュメントの記述。該当のコードは読んでいない）。

## どうやって有効だと検証した？

- `record-replay-linux/tests/skysight_tests.rs` と、パッチの統合テスト `linux-features/chronicle-skysight/test.js` がある。`skysight.rs` の後半にも単体テストがある（いずれも中身は読んでいない）。
- 設計ドキュメントに、再ビルド後の確認手順が 6 項目ある（`skysight status` が資源のパスを返すこと、`skysight snapshot` でセグメントに `events.jsonl`、`metadata.json`、`artifacts/diagnostics.json` と 10 分の資源ができること、など）。
- ChatGPT との会話ログは、2026 年 7 月 2 日に GNOME と Wayland の環境で記憶の生成に成功した報告（Issue 536）があると述べている。この Issue は今回読んでおらず、未確認である。

## 議論はあるか？

- **操作イベントを取らない**: クリック、入力、選択は記録しない。ドキュメント自身が「サンプリングした画面の観測は、連続した活動や完了した作業を立証しない」と書いている。60 秒の間に起きて終わったことは残らない。
- **記憶の中身は要約エージェントに依存する**: エージェントが無効だと、資源には件数と診断しか残らない。活動を文章にするのは、フレームと成果物を読んだ Codex だけである。
- **ドメインの除外を 1 つでも入れると、ブラウザのある画面は記録されなくなる**（ソースからの推論）: URL が常に空なので、ドメインのルールがあるとブラウザのウィンドウはすべて「確認できない」扱いになる。その結果、ブラウザが表示されている間はスクリーンショットを撮らず、ブラウザが前面なら AT-SPI も読まない。漏らさない側に倒れるが、ドメイン単位の除外としては働かない。
- **部分文字列の照合は広く当たる**: 短い除外値は無関係なウィンドウやノードにも一致する。逆に、除外したい内容がタイトルにもノードの文字列にも現れなければ除外されない。
- **パスワード欄の扱いは確認できなかった**: `skysight.rs` に入力欄の役割で値を落とす処理はない。`atspi_tree.rs` のスナップショット側は語の検索をしただけで、伏せ字の処理は見つからなかった。
- **niri にはソース上は対応している**: README とドキュメントに niri の記述はないが、`windowing/backends/niri.rs` がある。`niri msg --json windows` か IPC ソケット（`NIRI_SOCKET`）からウィンドウの ID、タイトル、`app_id`、PID、フォーカスの有無を取る。バックエンドは GNOME、COSMIC、KWin、Hyprland、niri、i3 と Sway、labwc、`wlr-foreign-toplevel`、X11 などの順に試す。niri でのスクリーンショットと AT-SPI の挙動は読んでいない。
- **OpenAI の内部インターフェースへの依存**: 要約は Codex CLI と `openai-memgen` プロバイダーを前提にしている。他の LLM に差し替える口は見当たらない。
- **スクリーンショットを使う**: 公式の Computer History がやめた方式である。画像は要約エージェントに渡る。
- **単独では切り出しにくい**: バックエンドは `codex-computer-use-linux` に依存し、このクレートの `server.rs` は 1.1 MB ある。
- **Android は対象外**である。

## 次に読むべき論文はあるか？

1. ilysenko (2026). [Linux Chronicle / Skysight](https://github.com/ilysenko/codex-desktop-linux/blob/main/docs/linux-chronicle-skysight.md). GitHub.
   - キャプチャのライフサイクル、保存先、OCR の方針。写しは `incoming/codex-desktop-linux/docs/`。
2. ilysenko (2026). [record-replay-linux/src/skysight.rs](https://github.com/ilysenko/codex-desktop-linux/blob/main/record-replay-linux/src/skysight.rs). GitHub.
   - 実装本体。収集、除外判定、資源の整形、プロンプトを読んだ。写しは `incoming/codex-desktop-linux/record-replay-linux/src/`。
3. ilysenko (2026). [computer-use-linux/src/windowing/backends/niri.rs](https://github.com/ilysenko/codex-desktop-linux/blob/main/computer-use-linux/src/windowing/backends/niri.rs). GitHub.
   - niri の IPC からウィンドウ一覧を取る実装。区間の記録を自作するときの参考になる。写しは `incoming/codex-desktop-linux/computer-use-linux/src/windowing/`。
4. ilysenko (2026). [Record & Replay 設計ドキュメント](https://github.com/ilysenko/codex-desktop-linux/blob/main/docs/record-and-replay-linux.md). GitHub.
   - 同じリポジトリの `event_stream.rs` は、区切られた録画の中で操作を記録する経路である。連続記録に転用できるかを確かめる価値がある。今回は未読である。
5. OpenAI (2026). [Computer History](https://learn.chatgpt.com/docs/customization/computer-history). ChatGPT + Codex user docs.
   - 移植元の現行仕様。要約は `2026-openai.md`。
6. nakasyou (2026). [Wayluse: "Standard"-level Computer Use for Wayland](https://github.com/nakasyou/wayluse). GitHub.
   - Linux の Computer Use の別実装。要約は `2026-nakasyou.md`。
