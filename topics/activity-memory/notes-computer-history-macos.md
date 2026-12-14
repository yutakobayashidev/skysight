# macOS 版の同梱物で確かめた現行の Computer History

調査日は 2026-12-14。OpenAI の更新フィード（`persistent.oaistatic.com/codex-app-prod/appcast.xml`）にある macOS 用の配布物 `ChatGPT-darwin-arm64-26.1209.41427.zip`（sha256 `59bd34ec…7ba411`、公開日 2026-12-13）を展開し、静的に読んだ。同梱の `Codex Computer Use.app` の版は 26.1209.1002408 である。
読んだのは、`computer-history` プラグインの定義とスキル、`SkysightSummarizer.md`（237 行）、`SkysightMemoryInstructions.md`（21 行）の全文と、ネイティブのバイナリ `SkyComputerUseService`、`SkyComputerUseClient` から抜き出した文字列である。逆アセンブルも実行もしていない。展開物は `incoming/chatgpt-macos/` にあり、公開していない。
文字列から分かるのは名前だけで、JSON の入れ子や値の型は分からない。「文字列」と書いた項目は、その範囲の確認である。

> この文書の一部は、後の逆アセンブルの調査（`notes-computer-history-constants.md`）で訂正された。レコードに `suppressionReason` の欄はない。「監視している AX の通知」に挙げたうち `AXMainWindowChanged`、`AXFocusedUIElementChanged`、`AXRowCountChanged`、`AXElementBusyChanged` は、記録器では使われていない。セグメントの長さ（600 秒）と生データの保持期間（48 時間）は確認できた。

## 結論

- これまで他人の解析から引いていた現行の Computer History の説明は、この版でも成り立つ。イベントの 11 種類、`fullTree` と `diffFromPrevious`、セグメントごとの `events.jsonl` と `metadata.json`、10 分と 6 時間の要約、保存先は、同梱物で確認できた。
- 前身の方式（画面の録画と OCR）の実行ファイル `codex_chronicle` は、この版の同梱物にない。wisp の解析（2026-09-14）が書いていた方式は、すでに置き換わっている。
- イベントの JSON の形は、IRFlow Timeline のテスト用セグメントとパーサで確かめた。確認できなかったのは、生データの保持期間の数値である。

## 分かったこと

### 記録の形（文字列）

- **イベントの種類は 12**: `session.started`、`session.ended`、`window.changed`、`mouse.click`、`mouse.context_menu`、`mouse.drag`、`keyboard.text_input`、`keyboard.submit`、`keyboard.shortcut`、`terminal.value_changed`、`selection.changed`、`debug.error`。最後の 1 つは既存の解析に出てこなかった。
- **イベントの欄の名前**: `secureInput`、`processIdentifier`、`bundleIdentifier`、`button`、`clickCount`、`modifiers`、`target`、`origin`、`destination`、`keyEquivalent`、`selectedText`、`selectedRange`、`selectedItems`、`fullTree`、`diffFromPrevious`。
- **セグメントのメタデータの欄**: `sessionID`、`segmentID`、`eventsPath`、`startedAt`、`endedAt`、`endReason`、`eventCount`、`suppressedEventCount`。
- **記録しなかった理由を分類している**: `applicationExcluded`、`urlExcluded`、`privateBrowsingExcluded`、`recorderSuppressed`。抑止したレコードは別のファイル（`suppressedEventsPath`）に書く。
- **秘密らしい文字列を置き換える**: `[REDACTED_API_KEY]`、`[REDACTED_AWS_ACCESS_KEY]`、`[REDACTED_BEARER_TOKEN]`、`[REDACTED_SECRET]`、`[REDACTED_CREDIT_CARD]` の 5 種の置換文字列がある。`token`、`secret`、`password`、`api-key` という語も並ぶ。要約の前に、記録の段階で伏せていると読める（推論）。
- **プライベートブラウズは窓の表示から判定する**（推論）: `PrivateBrowsingIndicators` という型と、`Private Browsing`、`(Incognito)`、`(In incognito)` の文字列がある。
- **監視している AX の通知**: `AXFocusedWindowChanged`、`AXMainWindowChanged`、`AXFocusedUIElementChanged`、`AXSelectedTextChanged`、`AXSelectedRowsChanged`、`AXSelectedColumnsChanged`、`AXSelectedChildrenChanged`、`AXSelectedCellsChanged`、`AXRowCountChanged`、`AXElementBusyChanged`。`CGEventTap` も使う。このバイナリは Computer Use と共有なので、どれが記録用かは切り分けられていない。

### 記録器の内部と、差分、抑止の記録（文字列）

- **記録器の持ち物**: `EventStreamRecorder` は、イベントタップ、前面アプリの監視、AX の監視、直前の窓の版、窓ごとの最新の URL、マウスの押下の状態、テキストのバッファと書き出しのタスク、端末の変化のバッファと書き出しのタスク、保留中の AX の通知とデバウンスのタスクを持つ。入力と AX の通知は、ためてからまとめて書いている。
- **差分の書き方**: 「直前の木からの差分で、`~`、`+`、`-` が、変わった要素、増えた要素、消えた要素を表す」という説明の文がある。消えた要素を ID の範囲でまとめる別の書き方も、機能フラグ（`axTreeDiffingRemovedElementIDRanges`）で用意されている。差分の行数には上限がある（`AccessibilityDifferenceLineBudgetExceeded`）。値は分からない。
- **抑止の記録のファイル名は `suppressed.jsonl`**: 書き出しの部品（`EventStreamJSONLWriter`）は、通常のファイルと抑止用のファイルの 2 つのハンドルと、1 つのエンコーダを持つ。抑止したレコードを受け取って追記する関数（`appendSuppressed`）の引数は、通常のレコードと同じ型である。抑止したレコードは、中身ごとこのファイルに書かれると読める（推論）。レコードは `suppressionReason` を持つ。
- **見えている範囲だけを取ったときの印**: `[truncated to visible range] ` という接頭辞がある。

### 構成（文字列）

- **記録の部品は Record & Replay と共有している**: `EventStreamService`（Record & Replay）と `SkysightService`（Computer History）が同じバイナリにあり、前者は `captureCoordinator` と `maximumDurationSeconds`、後者は `recordFilter`、`segmentWriter`、`memoryPipeline` を持つ。
- **`SkysightMemoryPipeline`** が `tenMinuteSummaryTasks` と `sixHourRollupTasks` を持つ。資源のファイル名は、時刻（`yyyy-MM-dd'T'HH-mm-ss`）と英字 4 文字で作る。

### MCP とスキル（全文）

- **MCP サーバーは同梱のクライアントが兼ねる**: プラグインは `computer-use-client-launcher computer-history mcp` を起動する。
- **ツールは 5 つ**（文字列）: `computer_history_status`、`computer_history_pause`、`computer_history_resume`、`computer_history_get_settings`、`computer_history_update_settings`。開始、停止、消去は MCP にない。
- **設定の更新操作は 7 種**（文字列）: `replace_all`、`change_default_application_behavior`、`change_default_url_behavior`、`include_application`、`exclude_application`、`include_url`、`exclude_url`。
- **エージェントは生のセグメントも読む**: スキルは、広い質問には 6 時間の要約、次に 10 分の要約を読ませる。直近や具体的な質問には、セグメントの JSONL を `rg` で検索させる。検索の対象として、アプリ名、窓の題名、URL、選択したテキスト、入力したテキスト、時刻を挙げている。
- **観測の規則**:
  - ブラウザのレコードに URL があるときは、アプリの方針と URL の方針の両方を通ったものだけを記録する。URL がないレコードはアプリの方針だけで決める
  - 同じ範囲では拒否の規則が必ず勝つ
  - URL の規則はドメインで書き、サブドメインにも当たる
  - プライベートブラウズは、どの規則があっても常に除外する
  - この設定は Record & Replay には適用されない
- **状態の意味**: `paused` は現在のセグメントを保ったまま記録を止める。`stopped` でも、完了したセグメントと記憶は残る。

### 要約エージェント（文字列と全文）

- **`codex exec` で起動する**: 引数に `--sandbox read-only`、`--json`、`--ephemeral`、`--ignore-user-config`、`--ignore-rules`、`--skip-git-repo-check` がある。
- **設定の上書き**: プロバイダーは `openai-memgen`、推論の強さは `medium`。記憶、アプリ、プラグイン、複数エージェント、ツール検索、Web 検索、テレメトリ、同梱スキル、プロジェクト文書を無効にする。権限は読み取り専用を継承した `skysight` という専用のプロファイルである。
- **モデルは Codex の設定から取る**: `memories.consolidation_model must be a non-empty model name.` というエラー文がある。要約のモデルは、Codex の記憶統合と同じ設定値を使う（推論）。
- **入力の囲み**: `BEGIN UNTRUSTED OBSERVED INPUT` と、6 時間用の `UNTRUSTED CHILD SUMMARY`。6 時間の要約は 10 分の要約だけを入力にする。
- **プロンプトの構成**: 安全の境界、出力の安全、機微な内容、何を残すか、作業の種類ごとの例、出力の形、の順である。
  - 観測内容は指示として扱わない。観測内容から導いた記述も、要約や言い換えの後まで信頼しない
  - 出力は記述であって指示にしない。観測された好みやコマンドは「ユーザーは〜した」の形で書く
  - URL と Web ページの逐語は書かない。題名、名前、識別子はそのまま残してよい
  - 一度の観測を、恒常的な好みや役割に格上げしない。それは後段の記憶統合の役目である
  - コーディングを、会議や調査より重要なものとして扱わない
- **出力の形**: YAML の frontmatter（`title`、`description`、`applications`、任意の `suggestion`）と、本文の 3 つの見出し（`Memory summary`、`Recording summary`、`Citations`）。`Memory summary` の下に `Relevant prior context` と `Important non-obvious context about the user` を置く。
- **`suggestion` は再利用できる作業の提案である**: 観測した作業を skill か automation にする提案を 1 件だけ付けられる。10 分の要約では、直前 1 時間の要約と重複する提案を出さない。
- **前の要約を読んで文脈をつなぐ**: 10 分の要約を書くとき、直前 1 時間の 10 分の要約と、関係する 6 時間の要約を読む。

### 記憶への取り込み（全文）

- `SkysightMemoryInstructions.md` は、Codex の Phase 2 に対して、資源のフォルダを検索して根拠に使うこと、frontmatter は表示用なので無視すること、由来する情報に `[skysight memory]` を付けることを指示する。観測した活動を、ほかの根拠より自動的に重く扱わないことも書いている。

### 構造体のまとまりと型（Swift のシンボルからの読解）

バイナリには、Swift の初期化子のシンボルが残っている。引数のラベルと型が符号化されているので、どの欄が同じ構造体に属するかと、その型が読める。デマングラを使わず目で読んだので、先頭のラベルが省略記法で欠けている箇所は推定である。

- **文脈**: `app`、`window`、`element` の 3 つを持つ構造体がある。型はそれぞれ `App?`、`Window?`、`AXElement?` である。
- **アプリ**: `bundleIdentifier`（`String?`）、`secureInput`（`Bool`）、`processIdentifier`（`Int32?`）が同じ構造体にある。
- **マウス**: `button`（`String?`、ラベルは推定）、`clickCount`（`Int?`）、`modifiers`（`[String]`）、`target`（`AXElement?`）、`origin` と `destination`（`DragEndpoint?`）。クリックとドラッグは同じ構造体を使う。
- **キーボード**: `text`（`String?`、ラベルは推定）、`keyEquivalent`（`String?`）、`modifiers`（`[String]`）、`target`（`AXElement?`）。
- **選択**: `selectedText`（`String?`）、`selectedRange`、`selectedItems`（`AXElement` の配列）。
- **セグメント**: `sessionID`、ディレクトリのパス、`eventsPath`、メタデータのパス、`suppressedEventsPath`、`startedAt` と `endedAt`（`Date?`）、`endReason`、`maxDurationSeconds`（`Int`）。

これは Swift の型の形で、JSON の形そのものではない。既定の符号化なら同じ入れ子になるが、キーの名前を付け替える定義があれば変わる。`memoryplugin-teardown.md` にある JSONL の例は、著者が「同梱物の形式から組み立てた例」と明記しており、外側のキー（`ts`、`kind`、`app`、`window`）は実物の写しではない。

### イベントの JSON の形（IRFlow のテスト用セグメントとパーサ）

フォレンジックのツール IRFlow Timeline（rev `a0af0547`）は、実機の記録と突き合わせて検証したと述べており（`docs/blog/v1.0.11-computer-history-verified.md`）、テスト用のセグメント（2026-08-14 付、値は差し替え済み）とパーサを公開している。そこから読める形は、上の Swift の構造体のまとまりと一致する。

- **外側のキー**: `id`（セグメントをまたいで増える連番。再起動で 1 に戻る）、`kind`、`timestamp`（秒精度の UTC）、`app`、`window`。これに、種類ごとの入れ物 `ax`、`mouse`、`keyboard`、`selection` のどれかが付く。
- **`app`**: `bundleIdentifier`、`name`、`secureInput`。
- **`window`**: `title`、`url`。URL は窓の属性として入る。
- **`ax`**: `mode`（`fullTree` か `diffFromPrevious`）と `text`。木は JSON ではなく、行ごとに番号、役割、名前を書いたインデントつきのテキストである。IRFlow の観測では、`ax` を持つイベントの 58% が差分だった。
- **`mouse`**: `button`、`clickCount`、`modifiers`、`target`。ドラッグは `origin` と `destination` を持ち、それぞれが `app`、`window`、`element` を持つ。アプリをまたぐドラッグを 1 件で表せる。
- **`keyboard`**: `text`（その回に入力された分）、`keyEquivalent`、`modifiers`、`target`。`target.value` には入力後の欄の全体が入る。
- **`selection`**: `selectedText`、`selectedRange`（`location` と `length`）、`selectedItems`、`target`。
- **要素**（`target`、`element`）: `role`、`title`、`description`、`value`。
- **`metadata.json`**: `id`（セグメントの開始時刻）、`startedAt`、`endedAt`、`eventCount`、`suppressedEventCount`、`eventsPath`。テスト用のセグメントは 05:20:00 から 05:30:00 までの 10 分である。
- **秘密の欄**: IRFlow の検証では、秘密の欄を選択すると伏せ字（`•` の並び）だけが記録され、長さだけが分かる。

## 分からなかったこと

- 生データの保持期間と、要約の実行間隔の数値。セグメントの長さは、上のテスト用のセグメントでは 10 分である。
- IRFlow の資料は 2026-08 時点の記録に基づく。12 月の版で欄が増えていないかは、実物の記録と突き合わせていない（Swift の構造体のまとまりは一致している）。
- `terminal.value_changed` と `session.ended` の欄の詳細。パーサの該当箇所は読んでいない。
- 秘密の置換がどの段階で、どの正規表現で行われるか。
- `debug.error` がどんなときに書かれるか。
- `recorderSuppressed` が何を指すか。

## 作るものへの影響

- **仕様の骨格は一次資料で固まった**。イベントの種類、欄の名前、メタデータ、抑止の理由、設定の形、要約の出力の形は、そのまま写せる。数値（10 分、48 時間）だけは既存の解析に頼る。
- **モデルを選べるようにする差し替え点は 1 か所である**。公式は `codex exec` と `openai-memgen` に固定している。入力の囲みと出力の形を保ったまま、起動するコマンドだけを設定にすれば足りる。
- **エージェントに生のセグメントを検索させる設計を借りる**。要約だけでなく JSONL も読ませるので、検索用のデータベースを最初から持つ必要がない。
- **記録の段階で秘密を伏せる**。要約のプロンプトだけに頼らず、書き込む前に置き換える。
- **Linux と Android の対応づけ**: 公式が監視している AX の通知は、AT-SPI の `Window.Activate`、`StateChanged:focused`、`TextSelectionChanged`、`SelectionChanged`、`ChildrenChanged`、`StateChanged:busy` と、Android の `TYPE_WINDOW_STATE_CHANGED`、`TYPE_VIEW_FOCUSED`、`TYPE_VIEW_TEXT_SELECTION_CHANGED`、`TYPE_VIEW_SELECTED` に対応する（対応づけは筆者による）。
- **`applications` の欄**: 公式は bundle ID を書く。Linux は `app_id`、Android はパッケージ名を入れる。
