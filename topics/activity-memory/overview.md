# Topic Overview

このトピックは、人間のコンピューター上の活動を観測して記録する実装を扱う。
作りたいものは、Computer History（Skysight）、activitylog、ActivityWatch、codex-desktop-linux の `chronicle-skysight` の中間にあたり、対象は Linux（コンポジタは niri）と Android である。

要約は 9 本、調査ノートは 2 本ある。

| ファイル | 対象 |
|---|---|
| `2026-openai.md` | Computer History（公式ドキュメントと第三者の解析） |
| `2026-openai-codex.md` | Codex の記憶パイプラインと memory extensions |
| `2026-ymotongpoo.md` | activitylog |
| `2016-activitywatch.md` | ActivityWatch |
| `2026-ilysenko.md` | codex-desktop-linux の `chronicle-skysight` |
| `2026-nakasyou.md` | Wayluse |
| `2024-screenpipe.md` | Screenpipe |
| `2026-einsia.md` | OpenChronicle |
| `2023-2e3s.md` | awatcher |
| `notes-linux-interaction-events.md` | Linux で操作イベントを継続取得できるか（AT-SPI2、Wayluse、Record & Replay のソース読解） |
| `notes-android-observation.md` | Android で前面アプリ以上の文脈を記録する手段（公式ドキュメントと既存実装のソース読解） |
| `notes-oai-sky.md` | `@oai/sky` と Linux 版 ChatGPT デスクトップアプリ（公式の `.deb` を展開して静的に読んだ結果） |
| `notes-computer-history-macos.md` | macOS 版の同梱物で確かめた現行の Computer History（イベントの種類と欄、設定、MCP、要約プロンプト） |
| `notes-spans-activitywatch.md` | ActivityWatch の区間の作り方（ハートビートの結合、離席、保存、集計、同期） |
| `notes-spans-other-implementations.md` | 区間を扱うほかの実装（activitylog、Wakapi、arbtt、Timewarrior、Atuin、OpenTelemetry） |
| `notes-computer-history-constants.md` | 公式の記録器の定数（逆アセンブルで読んだ、間隔、上限、判定の規則） |
| `notes-thresholds-in-existing-implementations.md` | 仕様の数値と規則について、既存の実装が使っている値の比較 |
| `notes-click-target-resolution.md` | Linux でクリックの対象の要素を決める方法（`PointerLocator`、各コンポジタとツールキットの対応） |

どの実装も実機では動かしていない。以下はすべて資料とソースの読解にもとづく。

## 全体像

実装は、次の 3 つの問いへの答え方で分かれる。

1. 何を観測するか
2. 観測したものをどんな形で持つか
3. 誰がそれを読むか

| | 観測するもの | データの形 | 要約と記憶 | 読み手 | Linux | Android |
|---|---|---|---|---|---|---|
| ActivityWatch | 前面アプリ、タイトル、AFK、タブ、ファイル（区間） | バケットとイベント | なし（任意の AI Summary ページのみ） | 人間（Web UI） | 対応。niri は `aw-watcher-window-wayland` | `aw-android` |
| awatcher | 前面ウィンドウとアイドル（区間） | ActivityWatch のバケット | なし | 人間 | wlr のプロトコルで対応。niri は記載なし | なし |
| activitylog | 上と同種に加え、シェルのコマンド（区間） | OTel のスパン階層、メトリクス、ログ | なし | 人間（Grafana） | GNOME と端末のみ | 対応 |
| Computer History | クリック、入力、選択、ドラッグ、アクセシビリティの差分（操作イベント） | 10 分バケットの JSONL | 10 分と 6 時間の Markdown 要約 | エージェント（ChatGPT、Codex） | なし | なし |
| OpenChronicle | AX 通知とクリック、キー押下をきっかけにした状態のスナップショット（操作の中身は保存しない） | 1 件 1 ファイルの JSON | 1 分の正規化、セッション要約、永続的な事実の 3 層 | エージェント（読み取り専用の MCP） | 動かない | なし |
| Screenpipe | 操作イベント、アクセシビリティツリー、スクリーンショット、音声 | SQLite（`ui_events`、`elements`、`memories`、FTS5） | 固定の要約パイプラインは見当たらない。定期実行のエージェント（pipe）で代替 | エージェント（REST、MCP）と人間 | 入力は evdev で対応。niri では前面ウィンドウが取れず、アプリ名なしで記録される | なし |
| codex-desktop-linux | 60 秒ごとのスナップショット（ウィンドウ、スクリーンショット、AT-SPI、OCR） | セグメントの JSONL と成果物 | 10 分と 6 時間の Markdown 要約 | エージェント（Codex） | 対応。niri のウィンドウ取得あり（`niri msg`） | なし |
| Wayluse | 要求されたときのスナップショット | 保存しない | なし | エージェント（操作のため） | 対応。niri の結合テストあり | なし |

Codex の記憶パイプラインは観測をしない。上の実装が書いた要約を受け取り、長期の記憶に統合する側である。

区間を記録する実装は人間が読む前提で作られ、要約を持たない。
操作や画面を記録する実装はエージェントが読む前提で作られ、LLM の要約を挟む。
作りたい「中間」は、区間の記録のうえにエージェント向けの記憶を作る位置にあたる。Linux の niri と Android の両方でそれを行う実装は、調べた範囲にはなかった。

## 論文間の関係性

### 系譜

- **ActivityWatch → activitylog、awatcher**: activitylog は自分を「ActivityWatch と同種」と説明し、観測対象をほぼ引き継いだうえで持ち方を OpenTelemetry に変えた。awatcher は ActivityWatch の既定の watcher を置き換える。
- **Chronicle → Computer History**: OpenAI はスクリーンショット方式の Chronicle を、操作イベントとアクセシビリティのテキストによる方式に作り直した。
- **Chronicle → codex-desktop-linux、OpenChronicle**: どちらも Chronicle の再実装である。codex-desktop-linux は一定間隔のスナップショットを引き継ぎ、OpenChronicle はアクセシビリティの通知をきっかけにする方式に変えた。Linux 版が「古い版の再現か」という問いへの答えは、収集方式については再現、クライアントへの追従については現役、となる。
- **Sky（Computer Use）→ Skysight、Wayluse**: Computer History は macOS で、Computer Use と同じネイティブサービスに同居している。codex-desktop-linux の記録機能も自前の Computer Use クレートに依存する。Wayluse は Sky の Linux API に従う。どれも「操作のためにアクセシビリティを読む土台」と記録が隣り合っている。
- **Computer History → Codex の memory extensions**: Computer History は要約を `~/.codex/memories/extensions/skysight/` に書くだけで、長期の記憶への統合は Codex の Phase 2 が行う。この受け口は OSS の側にあり、`instructions.md` と時刻を名前に持つ `resources/*.md` を置けば、他の記録器からも使える（公開の仕様書はなく、ソースから読み取った条件である。`2026-openai-codex.md` に 8 項目を列挙した）。統合プロンプトが手順を書いているのは資源の削除だけで、追加された資源をどう記憶に取り込むかは `instructions.md` に書く必要がある。

### 収集の方式は 4 種類ある

1. **状態のポーリングとハートビート**（ActivityWatch、awatcher、activitylog）: 「いま前面にあるもの」を定期的に読み、変化で区間を切る。
2. **操作イベント**（Computer History、Screenpipe）: 入力やクリックのたびに記録する。
3. **通知をきっかけにしたスナップショット**（OpenChronicle、Screenpipe）: アクセシビリティの通知や操作が起きたときだけ、その時点の状態を取る。変化がないときは間隔を空ける。
4. **一定間隔のスナップショット**（codex-desktop-linux）: 60 秒ごとに丸ごと取る。同実装のドキュメントは、この方式では連続した活動や完了した作業を立証できないと書いている。

### Linux で操作イベントを取る経路

最初の調査では「Linux で操作イベントを取った実装はない」と書いたが、Screenpipe を読んで訂正する。経路は 3 つあり、取れるものが違う。

| 経路 | 取れるもの | 制約 | 実装例 |
|---|---|---|---|
| evdev（`/dev/input/event*`） | キー、クリック、移動、スクロール。コンポジタを通らない | ユーザーを `input` グループに入れる必要があり、そのユーザーの全プロセスが生のキー入力を読めるようになる。対象の UI 要素は付かない。IME を通った結果の扱いは未確認 | Screenpipe |
| AT-SPI2 のシグナル | UI 要素単位のフォーカス、テキスト変更、選択変更、ウィンドウの活性化。仕様では `AddMatch` と `Registry.RegisterEvent` で購読する | キー入力とマウスのグローバルな取得は、at-spi2-core の文書が「Wayland ではフックがなく動かない」と書いている。アプリが実際にシグナルを送るかはツールキットによる | 読んだ実装にはない |
| Wayland のプロトコルと niri の IPC | 前面ウィンドウの変化（`wlr-foreign-toplevel-management`、または `niri msg --json windows`）、アイドル（`ext-idle-notify-v1`） | ウィンドウ単位まで。アプリ内の文脈は取れない | `aw-watcher-window-wayland`、awatcher、Wayluse の `focus.c`、codex-desktop-linux の `windowing/backends/niri.rs` |
| コンポジタの a11y manager（`org.freedesktop.a11y.Manager` の `KeyboardMonitor`） | キーイベント。niri は 25.08 以降で提供する | 呼び出し元を確かめずに全キーイベントを渡す実装で、スクリーンリーダー向けの口である。対象の UI 要素は付かない。画面ロック中の扱いは未確認 | 読んだ実装にはない |

- Wayluse の AT-SPI クライアントはシグナルを受信しない。応答待ちのループが、応答以外のメッセージを捨てる。
- Wayluse の Wayland プロキシを通るのは、プロキシのソケットに接続して起動したアプリだけである。
- codex-desktop-linux の Record & Replay も、録画中のユーザー操作をイベントとして取っていない。
- Screenpipe は AT-SPI2 のツリーを zbus で読む実装を持つが、シグナルは購読していない。エンジンの収集時の分岐は、前面ウィンドウの矩形を返す実装が macOS と Windows にしかないため、Linux ではツリーを読まないと読める（ソースの読解による。別の経路から呼ばれるかは未確認）。
- Screenpipe は niri で前面ウィンドウを取れないので、`app_switch` と `window_focus` が出ず、入力イベントはアプリ名なしで記録され、アプリの除外判定も通らない。
- codex-desktop-linux の AT-SPI のスナップショットは、前面ウィンドウのアプリだけを 160 ノード、深さ 10、テキスト 4,096 文字まで読み、差分は取らない。ブラウザの URL は取っていない。

アプリがシグナルを送る条件は、ツールキットごとに違う（ソースの読解による。`notes-linux-interaction-events.md` の 4 節）。

| ツールキット | 有効になる条件 | 送るもの |
|---|---|---|
| GTK4 | イベントを登録した支援技術が 1 つでもあれば送る。`org.a11y.Status` は見ない | フォーカス、テキスト変更（文字列つき）、キャレット、選択 |
| Qt | `IsEnabled` か `ScreenReaderEnabled` が true、または環境変数。実行中の変化に追従する | 登録された種類のイベントだけ |
| Chromium、Electron | 初期化時の環境変数か `IsEnabled` で ATK ブリッジを読み込む。Web コンテンツは、支援技術が属性か関係の取得を呼ぶか、`--force-renderer-accessibility` を付けるまで有効にならない | 有効化後のフォーカスとテキスト変更 |
| Firefox | `GNOME_ACCESSIBILITY=1` か `IsEnabled`。実行中の変化に追従する | （送るイベントの種類は未確認） |
| Ghostty | v1.4.0 は端末の内容を公開しない。main（2026-11-30 以降）はビューポートの差分を公開するが、支援技術が一度テキストを読んでからでないと通知しない | 端末の差分（main のみ） |

- at-spi2-core 2.61.0 以降は、`RegisterEvent` を呼ぶだけで `IsEnabled` が true になる。同時に GSettings の `toolkit-accessibility` が true に書き換わり、記録器を止めても戻らない。記録器を動かすと、デスクトップ全体のアクセシビリティが有効になったままになる。
- 端末の中身は AT-SPI からは当面取れない。シェルフック（activitylog の方式）か Atuin のほうが確実である。

Computer History の `keyboard.text_input` に相当するものを権限の広い evdev なしで作るには、AT-SPI の `TextChanged` から間接的に得ることになる。クリックに相当するものは、AT-SPI からは状態変化としてしか見えない。

### アプリ内の文脈は、拡張から取るほうが確実である

- activitylog はブラウザ、エディタ、シェルにそれぞれ拡張やフックを入れ、ローカルの HTTP に生データを送らせる。Wayluse は AT-SPI のツリーから Web の部分を取り除き、拡張と CDP から取り直す。
- IRFlow の実機検証は、アクセシビリティで取れるテキストの量がアプリの UI ツールキットで決まることを示している（Slack 53,590 文字、Telegram 144 文字）。OpenChronicle は、Electron アプリの内容がツリーの 20〜60 層の下にあり、深さ 8 ではウィンドウの枠しか取れなかったと報告している。
- Android には拡張に相当する経路がなく、URL ですらユーザー補助サービスでアドレスバーのノードを読んで取る。

### Android で取れるもの

- 画面上のテキストと操作（クリック、テキスト変更、選択、ウィンドウ遷移）を他のアプリから継続して受け取れる手段は `AccessibilityService` だけである。`TYPE_VIEW_TEXT_CHANGED` には変更前後のテキストと位置が付く。API の水準では、Computer History と同じ材料が手に入る。
- `UsageStatsManager` で取れるのは前面の Activity と画面のオンとオフまで、`NotificationListenerService` で取れるのは通知までである。
- aw-android と activitylog は、ユーザー補助をブラウザのアドレスバーの読み取りにしか使っていない。使用状況の読み出しは aw-android が 1 時間間隔、activitylog が 15 分間隔である。
- 画面のテキストを継続して記録する OSS として ActivityTrace（GPL-3.0）が見つかった。ウィンドウ遷移時の画面テキストと通知を端末内の全文検索に入れるが、クリックや入力は記録せず、LLM の要約もエージェント向けの出力もない。
- サイドロードの障害は 3 つある。Android 13 以降の「制限付き設定」の手動解除、「高度な保護機能」をオンにした端末での利用不可、2026 年 9 月から段階的に始まった開発者認証である。Play で配布する場合は、アクセシビリティ API の利用目的の開示と申告が要る。
- AOSP（`android-17.0.0_r2`）のソースで次の 4 点を確かめた。
  - `UsageStatsManager` のイベントは 10 日保持される。メモリ上の統計から返るので、ディスクへの書き出し（20 分間隔）を待たずに読める
  - 標準の `TextView` のパスワード欄は、ノードのテキストもテキスト変更のイベントも同じ文字数の伏せ字になる。ただし「パスワードを表示」の設定（既定でオン）により、入力直後の 1 文字が最長 1.5 秒は平文で見える。記録器はパスワード欄のイベントを捨てる必要がある
  - `FLAG_SECURE` が止めるのはスクリーンショットで、ノードの取得とイベントの配送を止める処理は検索した範囲になかった（推論）
  - `accessibilityDataSensitive` のビューは、アクセシビリティツールを名乗らないサービスには操作だけでなくイベントもノードも隠される。ツールかどうかは XML の自己申告で決まる
- Compose と WebView のパスワード欄、メーカーによる改変は読んでいない。

### 要約の層の作り方

| | 層 | 区切り方 | 実行するもの |
|---|---|---|---|
| Computer History | 10 分の要約 → 6 時間の要約 →（Codex の Phase 2 で）`MEMORY.md` と `memory_summary.md` | 固定の時間窓 | `codex exec` と固定のプロンプト |
| codex-desktop-linux | 10 分 → 6 時間（1 時間ごとに更新） | 固定の時間窓 | `codex exec` と `openai-memgen`。既定では無効で、無効のときの Markdown は件数と診断だけになる |
| OpenChronicle | 1 分の正規化 → セッション要約 → 永続的な事実 | 活動の切れ目（5 分の無操作、無関係なアプリに 3 分、最長 2 時間） | LLM の呼び出しとツール呼び出しのループ |
| Screenpipe | 固定の層はない | pipe のスケジュール | 定期実行のエージェント |
| Codex の記憶 | rollout ごとの抽出（Phase 1）→ 全体の統合（Phase 2） | セッション単位 | モデルの呼び出しと統合エージェント |

- 最初の調査で「区間の境界で要約を区切る設計はどの実装にもない」と書いたが、OpenChronicle がセッション分割の規則を 3 つ持っている。activitylog の「離席していない連続区間」と組み合わせる前例として使える。
- 統合の段で「差分だけを渡す」「何も書かないことを既定にする」という方針は、Codex の Phase 2 と OpenChronicle の classifier に共通する。

### プライバシーと安全の規則

- **どこで伏せるか**: activitylog はエージェントの中で 1 か所にまとめて適用する。codex-desktop-linux は記録の前に除外し、抑止した件数だけを残す。Computer History は収集時の観測ルールと、要約時のプロンプトの 2 段である。ActivityWatch は収集時には伏せず、エージェントに渡す時点で集計して伏せる。
- **パスワード**: macOS では Secure Input Mode が記録を遮断する。Screenpipe（Linux）は AT-SPI の役割 `PASSWORD_TEXT` の値を取らないが、evdev のキー入力は別の経路である。Android は `isPassword()` で判別でき、ActivityTrace は該当ノードを読み飛ばす。
- **記録はプロンプトインジェクションの経路になる**: Computer History の要約プロンプトは、観測内容を信頼できない入力として扱い、派生した記述も信頼できないままとし、記憶を指示ではなく記述で書く。Codex の統合プロンプトと `ad_hoc` 拡張も、内容をデータとして扱い出所のタグを付ける。OpenChronicle のプロンプトには、同種の規則も秘密情報を書かない規則もない。codex-desktop-linux の要約プロンプトは約 10 行で、信頼できない入力と秘密情報の規則は持つが、「一度の観測を好みに格上げしない」規則を持たない（公式は約 240 行）。
- **消去の伝播**: Codex は記憶の置き場所を git リポジトリにし、資源の削除を差分として統合エージェントに渡す。ただし実行するのは LLM で、IRFlow は Computer History を消去した後も統合後の記憶が残ると報告している。IRFlow は 2026 年 8 月に git から消した要約を復元できたとも書くが、現在の Codex は統合が成功するたびに `.git` を作り直すので、履歴は残らないと読める。
- **除外の粒度**: codex-desktop-linux の除外はすべて部分文字列の一致で、一致するウィンドウがあると画面全体のスクリーンショットをやめる。activitylog は glob と正規表現をキーごとに使い分け、落とす、伏せる、粒度を下げるを選べる。

### ChatGPT との会話ログの検証結果

- **確認できた**: 公式の保存先と Markdown の構造、10 分と 6 時間の要約、48 時間の保持、`SkyComputerUseService` への同居、Skysight の IPC のリクエスト型、IRFlow の 54 カラムのスキーマ、codex-desktop-linux の `skysight.rs` の規模（4,509 行）、60 秒間隔、`codex exec` と `openai-memgen` による要約、スクリーンショット最大 8 枚、RapidOCR と Tesseract、`openai/codex` の Issue 5 件の実在、Screenpipe の Linux 対応と MCP、OpenChronicle が macOS 限定で MIT であること。
- **食い違いがあった**:
  - Computer History は Pro、Business、Enterprise 限定で、Plus は対象外である
  - Screenpipe のライセンスは独自の商用ライセンスで、OSS ではない
  - codex-desktop-linux の Record & Replay は「操作を記録して Skill に変換する」と紹介されていたが、ユーザーの操作イベントは取っていない
- **未確認のまま**: codex-desktop-linux の PR 番号と日付による開発履歴、Issue 536 の実機検証報告、chronicle-quota-check の内容。

## 今後の展望

### 既存の実装から借りられるもの

- **区間のモデル**: activitylog のスパン階層。AFK の理由、文脈の種類、文脈の取得元まで属性として定義済みで、Linux と Android で同じモデルを使っている。
- **niri での前面ウィンドウと AFK**: `aw-watcher-window-wayland` が使うプロトコル。dotnix はこの watcher と ActivityWatch、Wayluse をすでに常駐させている。
- **アプリ内の文脈**: activitylog のブラウザ拡張、エディタ拡張、シェルフックと、ローカルの ingest API の形。
- **間引きと重複除去**: OpenChronicle の 4 つの閾値と、内容のフィンガープリントによる重複除去。
- **永続的な事実に書く基準**: OpenChronicle の classifier（3 日後にも成り立つ事実だけを書く。1 回しか見ていない振る舞いは、過去の記憶に 2 件以上あれば書く）。
- **niri のウィンドウ取得**: codex-desktop-linux の `windowing/backends/niri.rs`（MIT）。タイトル、`app_id`、PID、フォーカスを取る。
- **要約の層とセッション分割**: OpenChronicle の 3 層と分割規則。固定の時間窓にするなら Computer History の 2 段。
- **要約プロンプトの安全規則**: Computer History の `SkysightSummarizer.md`（抜粋が MemoryPlugin の記事にある）。
- **記憶の受け渡し**: Codex の memory extensions の形（`instructions.md` と時刻付きの資源ファイル）。Codex 以外のエージェントに渡すには、OpenChronicle や Screenpipe のような読み取り専用の MCP が前例になる。
- **Android の画面テキストの取り方**: ActivityTrace の抽出の上限（深さ 32、1,000 ノード、10 万文字）と流量制御。GPL-3.0 なので、コードを取り込むとライセンスが及ぶ。

Screenpipe のコードは独自の商用ライセンスなので、設計の参考にとどめるのが安全である。

### 決める前に確かめること

1. **niri 上のアプリから AT-SPI のシグナルがどれだけ届くか**: 送出の条件はソースで分かったので、残るのは量と質の実測である。niri のセッションで `RegisterEvent` と `AddMatch` を行い、普段使うアプリで `StateChanged`、`TextChanged`、`TextSelectionChanged` を数える。特に Chromium と Electron で、記録器からの属性取得が Web コンテンツのイベントを出させるかを見る。計測すると `toolkit-accessibility` が true のまま残る点に注意する。
2. **区間だけの入力で記憶として足りるか**: 前面ウィンドウ、タブ、ファイル、コマンドの区間だけを要約に渡し、エージェントにとって役に立つ記憶になるかを試す。前面ウィンドウと AFK は dotnix の ActivityWatch にすでに溜まっているので、収集を作る前に試せる。足りるなら、1 の操作イベントも Android のユーザー補助サービスも要らなくなる。
3. **evdev を使うか**: 使えばコンポジタに依存せずキーとクリックが取れるが、`input` グループの権限が要る。日本語入力の結果がどう記録されるかも分かっていない。
4. **Android でユーザー補助サービスを使うか**: 使うなら、制限付き設定の解除、高度な保護機能との両立、開発者認証への対応が配布の条件になる。常時記録の電池への影響は資料から分からなかった。
5. **Linux と Android の記録をどこで合わせるか**: activitylog は両方を OTLP で同じ送信先に送り、`service.instance.id` で区別する。ローカルで完結させるなら、Android から Linux へ運ぶ経路を別に決める必要がある。
6. **要約をどこで実行するか**: Computer History はイベントを OpenAI のサーバーで処理する。ActivityWatch の指針はローカルのモデルを優先する。入力したテキストやウィンドウタイトルを含む記録を外部の LLM に送るかどうかは、収集範囲と一緒に決めることになる。
7. **記憶の読み手を誰にするか**: Codex の memory extensions に書けば Codex が統合まで行うが、資源は 14 日で削除され（Issue 67744 で扱いが問われている）、読めるのは Codex に限られる。Claude Code など他のエージェントにも渡すなら、MCP か Markdown を自前で用意することになる。

2 は 1、3、4 より先に試す価値がある。結果によって、操作イベントを取るための権限と実装の大半が不要になるからである。

### まだ分かっていないこと

資料を読んでも決まらず、実機か OpenAI の回答が要るものだけが残っている。

- niri 上の各アプリから AT-SPI のシグナルが実際にどれだけ届くか（上の 1）。手元の at-spi2-core と Ghostty の版、アクセシビリティを有効にしたときの性能への影響も実測が要る
- Screenpipe が Linux の収集時にアクセシビリティツリーを読むか。読解では読まない分岐に見える
- Codex の 14 日の削除が Computer History の要約に当たるか。ファイル名の形式は合うと推測されるが、Issue 67744 に回答がない
- 記憶のルートが v2（`~/.codex/memories_v2`）の環境で、拡張の資源がどちらに書かれるか
- Android の常時記録の電池への影響、Compose と WebView のパスワード欄の扱い、メーカー改変の影響
- 開発者認証での adb インストールの扱いと、日本での開始時期
