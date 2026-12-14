# Computer History（Skysight）の定数と挙動: 逆アセンブルで読んだ範囲

調査日: 2026-12-14

## この文書の位置づけ

ChatGPT デスクトップアプリ macOS 版に入っている `SkyComputerUseService` を逆アセンブルし、Computer History（内部名 Skysight）の数値定数と分岐を読んだ記録である。先行する [notes-computer-history-macos.md](./notes-computer-history-macos.md) は文字列だけを見た調査で、「10 分」「48 時間」のような値は文言からの推測だった。この文書は同じ値を命令から読み直し、項目ごとに「値」「根拠」「確かさ」を書く。

確かさは次の 3 段階で書く。

- **直接**: 定数を置く命令、比較命令、呼び出し先の名前を読んだ。
- **推論**: 文字列、型の名前、前後の流れからそう読める。命令だけでは意味が決まらない。
- **未読**: 読めなかった。試したことと理由を添える。

### 対象と版

| 項目 | 値 |
| --- | --- |
| アプリ | ChatGPT 26.1209.41427（macOS 版） |
| 対象バイナリ | `ChatGPT.app/Contents/Resources/cua_node/lib/node_modules/@oai/sky/Codex Computer Use.app/Contents/MacOS/SkyComputerUseService` |
| 同梱アプリの版 | Codex Computer Use 26.1209.1002408 |
| 形式 | Mach-O arm64、Swift |

### 使った道具

- `llvm-objdump --macho`（逆アセンブル）、`llvm-nm`（シンボル）、`llvm-objdump --dyld-info` 相当の出力（スタブと GOT から import 名を戻す）
- 自作の Python スクリプト（Swift の型メタデータから欄名と enum の case を取り出す、即値を double や小文字列に戻す、静的配列の文字列を並べる、async 関数ポインタを逆引きする）

### 読んだ範囲と、していないこと

読んだのは `SkysightService`、`SkysightSegmentStore`、`SkysightSegmentWriter`、`SkysightMemoryPipeline`、`EventStreamRecorder` とその周辺の関数である。このバイナリはグローバルなシンボル名を残しているが、局所関数の名前は消されている。以下で `R6257` のように書くものは、消された関数に解析の都合で振った番号で、併記したアドレスが実体を指す。

バイナリは一度も実行していない。改変、署名や保護の回避、外部の解析サービスへの送信もしていない。したがって、ここに書いた挙動はすべて「命令がそう読める」という水準で、動かして確かめたものは無い。Statsig のようなサーバー側の設定で変わる値は、バイナリに埋まった既定値だけを書いた。

## 一覧

| # | 項目 | 値 | 確かさ |
| --- | --- | --- | --- |
| 1 | セグメント長 | 600 秒。Unix 時刻の 600 秒の倍数で区切る | 直接 |
| 2 | 生セグメントの保持 | 172800 秒（48 時間）。セグメントの終わりが基準 | 直接 |
| 3 | 10 分要約 | セグメントが閉じるたび。開始前に 0〜60 秒の乱数待ち（上限 600） | 直接 |
| 3 | 6 時間要約 | 21600 秒。UTC の 0/6/12/18 時で区切る | 直接 |
| 3 | `codex exec` の制限時間 | 600 秒 | 値は直接、用途は推論 |
| 3 | 再試行 | 最大 3 回、間隔 2 秒、通信系のエラー文 4 種のみ | 直接 |
| 4 | 文字入力のまとめ | 最後の入力から 750 ms | 直接 |
| 5 | 端末の変化のまとめ | 750 ms。端末アプリ 11 種 | 直接 |
| 6 | AX 通知のデバウンス | 選択テキスト 500 ms、選択行など 250 ms、窓の切替 250 ms | 直接 |
| 7 | AX 木の上限 | 子は要素ごと 100、深さ 200。行数や文字数の上限は記録経路に無い | 定数は直接、記録経路で効くかは推論 |
| 7 | 差分の行数予算 | 固定値でなく新しい木の行数。記録経路では無視 | 直接 |
| 8 | 値の切り詰め | 1000 文字超で、見えている範囲の先頭から 1000 文字 | 直接 |
| 8 | `selectedText` の上限 | 見つからない | 未読 |
| 9 | 全体か差分か | 前回の木があり、窓 ID が同じで、呼び出し元が許すとき差分 | 直接 |
| 10 | ドラッグの判定 | 押下と解放の距離が 6.0 pt 以上。時間は見ない | 直接 |
| 11 | クリック対象 | システム全体要素への `AXUIElementCopyElementAtPosition`。再試行なし | 直接 |
| 12 | 秘密の置換 | JSON の 1 行全体に 5 種。正規表現でなく手書きの走査 | 直接（Luhn だけ推論） |
| 13 | `suppressed.jsonl` | 通常と同じ形のレコード。理由の欄は無い | 直接 |
| 14 | `endReason` | Computer History では常に nil | 直接 |
| 15 | プライベートブラウズ | 窓の題名に各言語の目印が含まれるか | 直接 |
| 16 | 既定の除外アプリ | 記録の除外一覧は空。別に表示用の一覧がある | 直接 |
| 17 | 「明日まで」 | 翌日の 9:00（`Calendar.current`） | 直接 |
| 17 | アイドル、画面ロック | 読んだ範囲に処理が無い | 未読に近い |

## 1. セグメント長

セグメント長は 600 秒で、設定から読むのでなくコードに埋まっている。`SkysightService` の初期化（R6545、0x10012d504）が double の 600.0（0x4082C00000000000）を作り、0x10012db70 付近で自身の欄へ、0x10012ddf8 付近で `SkysightMemoryPipeline.segmentDurationSeconds` へ入れる。`SkysightSegmentStore` も同名の欄 `segmentDurationSeconds: Double` を持つ。

区切りは開始からの経過時間でなく、Unix 時刻の倍数に揃う。開始時刻を `floor(timeIntervalSince1970 / 600) * 600` で求める命令列が、記録の開始時（R6258、0x100116a1c）と切替時（R6262、0x100118610）にある。切替は「いまの時刻から求めた区切りが、いまのセグメントの `startedAt` より後」のときに起きる（0x100118674 の `Date` の比較）。レコードが来ない間は切替の判定も走らないと読める（推論）。

| 事項 | 値 | 根拠 | 確かさ |
| --- | --- | --- | --- |
| 長さ | 600.0 秒 | R6545 0x10012db70、0x10012ddf8 | 直接 |
| 区切りの揃え方 | Unix 時刻の 600 秒の倍数 | R6258 0x100116a1c、R6262 0x100118610 | 直接 |
| 閉じるときの `endedAt` | `startedAt + 600` | R6262 0x1001186c8 | 直接 |
| ディレクトリ名 | ISO 8601（`withInternetDateTime`）の `:` を `-` に置換 | R6259 0x100116eb0、0x100116f08 | 直接 |
| 同じ区切りでの再開 | 既存の `metadata.json` を読み直して続ける | R6259 | 推論 |

## 2. 生セグメントの保持期間

保持は 172800 秒（48 時間）である。`SkysightSegmentStore` の掃除（R6257、0x100115d50）が 0x100116044 で -172800.0（0xC105180000000000）を現在時刻に足して閾値を作る。`segments/` の各ディレクトリの `metadata.json` を復号し、`startedAt + segmentDurationSeconds` が閾値より前ならディレクトリごと消す（0x100116570、0x1001165c0）。基準は開始でなく終わりなので、セグメントは開始から最長 48 時間 10 分残る。`metadata.json` が読めないディレクトリは消さずに飛ばす。

掃除はタイマーでなく、次の時機に呼ばれる。記録が止まったままアプリも起動しなければ、48 時間を過ぎたセグメントは残り続けることになる。

| 時機 | 根拠 | 確かさ |
| --- | --- | --- |
| サービスの起動時 | R448 0x1000142e4 → `SkysightService.pruneExpiredSegments()` 0x100121ba8 | 直接 |
| 記録の開始時 | R6258 0x100116c50 | 直接 |
| セグメントの切替時 | R6262 0x100118c34 | 直接 |

要約（Markdown）を同じ期限で消す処理は、この関数には無い。要約の保持期間は読んでいない（未読。掃除が見るのは `segments/` だけで、要約の置き場所を走査する関数を探していない）。

## 3. 要約

### 10 分要約

10 分要約は、セグメントが閉じたときに予約される（R6402 0x100124644 → R5860 0x1000fdd34）。記録の開始時にも、要約がまだ無いセグメントを拾って予約する経路がある（R5858、0x1000fd6bc。中身は細かく読んでいない）。タスク本体（R5866、0x1000fe53c）は、`events.jsonl` の大きさが 0 以下か取れないときは何もせず終わる（0x1000fe8fc）。

開始前に 0 秒から上限までの乱数だけ待つ（0x1000fe980）。上限は Statsig の動的設定の `summary_jitter_max_seconds` から取り、既定は 60.0、600.0 を超える値は 600.0 に丸める（R12960、0x10023ea3c と 0x10023eaa8）。全利用者の要約要求が毎時 0 分、10 分に集中するのを避ける待ちと読める（推論）。

### 6 時間要約

6 時間は 21600.0 秒（0x40D5180000000000）で、区切りは `floor(t / 21600) * 21600`、つまり UTC の 0、6、12、18 時である（R6038、0x10010e988）。日本時間では 9、15、21、3 時にあたる。10 分要約が 1 本終わるたびに、「窓の終わりがそのセグメントの終わり以前」で「6 時間要約がまだ無い」窓を探してまとめる（R5889 0x1001049c0、R5900 0x100106b08）。定時のタイマーは無く、10 分要約の完了が引き金になる。

### `codex exec` の制限時間と再試行

要約は `codex exec` を子プロセスとして呼ぶ。呼び出し（R5927、0x100108c1c）が `Duration` の 600 秒（下位 0x86AC351052600000、上位 0x20）を渡す。値は命令から読めるが、これが制限時間だというのは、引数の型と `SkysightSummaryError.codexExecTimedOut` という case の存在からの推論である。

再試行は最大 3 回、間隔は 2 秒である（R5917 0x100107ec8、R5922 0x100108230 が再試行の補助関数 R6018 へ 3 を渡す）。再試行するのは、エラーの文に次のどれかが含まれるときに限る（R6017、0x10010d220）。回数を使い切るとエラーをそのまま投げる（R6022、0x10010d640）。

- `stream disconnected before completion`
- `error sending request`
- `connection reset`
- `timed out`

| 事項 | 値 | 根拠 | 確かさ |
| --- | --- | --- | --- |
| 10 分要約の引き金 | セグメントが閉じたとき | R6402 0x100124644 | 直接 |
| 空セグメント | 要約しない | R5866 0x1000fe8fc | 直接 |
| 開始前の待ち | 0〜60 秒（設定で最大 600） | R12960 0x10023ea3c、0x10023eaa8 | 直接 |
| 6 時間の窓 | 21600 秒、UTC 基準 | R6038 0x10010e988 | 直接 |
| 6 時間要約の引き金 | 10 分要約の完了 | R5889 0x1001049c0 | 直接 |
| 制限時間 | 600 秒 | R5927 0x100108c1c | 値は直接、用途は推論 |
| 再試行 | 3 回、2 秒間隔 | R5917 0x100107ec8、R6018 | 直接 |
| 既定のモデル名 | `gpt-5.5` | R6008 0x10010c838 | 直接（文字列） |
| 履歴の消去時 | 重なる区間の要約タスクを取り消す | R5881 0x100103bcc | 直接 |

## 4. 文字入力のまとめ

連続する文字入力は、最後の入力から 750 ms 入力が無いときに 1 レコードになる（R4577、0x1000c02cc の `mov w8, #0x2ee`）。入力のたびに前の待ちを取り消して作り直すので、打ち続ける限りレコードは出ない。途中で打ち切るのは、マウスの押下、文字入力でないキー、対象（pid と窓 ID）が変わったときである。

「文字入力」と数えるのは、control も command も押されておらず、入力された文字が制御文字（U+001F 以下と U+007F）でもファンクションキーの私用領域（U+F700〜U+F8FF）でもないキーである（R4758、R4631）。それ以外のキーは 250 ms 後に単独のレコードになる（R4568、0x1000bc810）。Return や Enter をテキスト欄で押したときに `submit`、command を伴うときに `shortcut` とする分岐があるが（R4579、0x1000c0574）、全部の組み合わせは読んでいない。

| 事項 | 値 | 根拠 | 確かさ |
| --- | --- | --- | --- |
| 文字入力の待ち | 750 ms | R4577 0x1000c02cc | 直接 |
| その他のキーの待ち | 250 ms | R4568 0x1000bc810 | 直接 |
| 聞くイベントの種類 | `CGEventType` の 1、2、3、4、25、26、10（聞くだけ） | R4539 0x1000b5428 | 直接 |
| `submit` と `shortcut` の振り分け | Return、欄の role、command で分かれる | R4579 0x1000c0574 | 一部だけ直接 |
| secure input 中のキーを捨てるか | R4568 に分岐は見当たらない | 関連する R4571 を読んでいない | 未読 |

## 5. 端末の変化のまとめ

端末の内容の変化も 750 ms でまとめる（R4589、0x1000c2414）。記録するのは、`valueChanged` の通知で、アプリが端末の一覧に入り、role が `textArea` で、さらに secure input を握っている pid がそのアプリ自身のときである（R4567、0x1000bb4d8）。最後の条件は、端末でパスワードを打っている間の画面の変化を拾うための分岐と読めるが、意図は確かめていない（推論）。

端末の一覧は `BundleIdentifiers.terminalBundleIdentifiers`（静的配列 0x101078870）の 11 件である。

`com.apple.Terminal`、`com.googlecode.iterm2`、`org.alacritty`、`dev.warp.Warp-Stable`、`net.kovidgoyal.kitty`、`co.zeit.hyper`、`com.github.wez.wezterm`、`org.tabby`、`com.mitchellh.ghostty`、`com.raphaelamorim.rio`、`dev.commandline.waveterm`

## 6. AX 通知のデバウンス

通知ごとの待ち時間は次のとおりで、どれも「最後の通知から」数える。待ちは通知の種類と対象を `|` でつないだキーごとに持つ（R4591、R4780）ので、別の要素の通知が互いを取り消すことは無い。

| 通知 | 待ち | 根拠 | 確かさ |
| --- | --- | --- | --- |
| `selectedTextChanged` | 500 ms | R4594 0x1000c3270 | 直接 |
| `selectedRows`、`selectedColumns`、`selectedChildren`、`selectedChildrenMoved`、`selectedCells` の変化 | 250 ms | R4594 0x1000c3388、0x1000c33d4 | 直接 |
| `focusedWindowChanged`（配置のまとめ） | 250 ms | R4567 0x1000bb7c4 | 直接 |
| 選択項目の記録数 | 最大 12 件 | R4781 0x1000cfa24 | 直接 |

登録する通知は基本の 7 種で（R4467、0x1000b2644）、端末アプリにだけ `valueChanged` を足すと読める（推論）。先行ノートが文字列から挙げた `mainWindowChanged`、`focusedUIElementChanged`、`rowCountChanged`、`elementBusyChanged` は、記録器の範囲では参照されていない。

## 7. AX 木の上限と差分の行数予算

差分の行数予算は固定の数でなく、新しい木の全行数である。`UIElementTreeRevision.differenceLines`（0x1003dcbd0）は、差分が全体より長くなったら nil を返し、呼び出し側が全体の木に戻す。ただし記録の経路はこの予算を無視する引数を渡す（R4611、0x1000c4cc8 の `mov w2, #1`）ので、記録では差分が全体より長くても差分のまま書かれる。

木の大きさの上限として読めた定数は 2 つある。子は要素ごとに 100 まで（`UIElementProtocol.defaultMaxChildrenCount`、0x10051a82c）、深さは 200 まで（`flatTree`、0x10048c450 の `cmp #0xc9`）。記録の経路が `flatTree` を通るかは呼び出しをたどりきれておらず、推論である。記録の経路に行数や文字数の上限は見つからなかった。ノード総数の上限は読めていない（未読。木を組む関数が汎用のジェネリクスで、定数の出どころを追えなかった）。

| 事項 | 値 | 根拠 | 確かさ |
| --- | --- | --- | --- |
| 差分の予算 | 新しい木の行数 | 0x1003dd610、0x1003dd938 | 直接 |
| 記録経路での予算 | 無視 | R4611 0x1000c4cc8、0x1003dd8f4 | 直接 |
| 子の数 | 要素ごと 100 | 0x10051a82c `mov w0, #0x64` | 定数は直接、適用は推論 |
| 深さ | 200 | 0x10048c450 | 定数は直接、適用は推論 |
| ノード総数 | 不明 | — | 未読 |
| 差分が空のとき | `no_change` | — | 直接（文字列） |
| 消えた要素 | `Removed element IDs: ` で始まる 1 行 | — | 直接（文字列） |
| `eventStreamWebShapedCopyHierarchyMaxChildrenCount` | 20 | 0x10042eff0。使う場所は不明 | 定数だけ直接 |

行頭の `~`、`+`、`-` を出力する箇所は読んでいない（未読）。

## 8. 値の切り詰め

`[truncated to visible range] ` が付くのは、role が `textArea`、`textField`、`staticText` のどれかで、値の長さが 1000 を超えるときである（R4640、0x1000c70f4 と 0x1000c7320 の `cmp #0x3e9`）。長さは `NSString.length` と AX の `numberOfCharacters` の大きいほうを使う。切り方は、`visibleCharacterRange` の先頭から最大 1000 文字で、範囲が取れなければ文字列の先頭 1000 文字になる（0x1000c734c）。接頭辞は切った値の前に付く。

これが入る欄は `EventStreamAXElement.value` と読めるが、欄の順序からの推論である。`selectedText` の上限は見つからなかった（未読。R4590 0x1000c24ac を読み、選択範囲の長さが 0 以下なら記録しない分岐までは確認したが、長さを切る命令は無かった）。

## 9. 全体の木と差分の切替

`diffFromPrevious` になるのは、次の 3 つがすべて成り立つときである。どれかが欠けると `fullTree` になる。

1. 呼び出し元が差分を許している（R4560、0x1000b9a28 の第 3 引数）。`window.changed` は常に全体を求める。
2. `_previousWindowRevision` が nil でない（R4599、0x1000c40f0）。
3. `_previousWindowRevisionWindowID` がいまの窓の ID と等しい（0x1000c4188）。

時間や行数による切替は無い。7 で書いたとおり予算も効かないので、同じ窓にいる限り差分が続く。ラベルが `diffFromPrevious` のまま本文が全体の木になる経路がありそうだが、確かめていない（未読）。

## 10. ドラッグとクリックの区別

押下と解放の座標の距離が 6.0 pt 以上ならドラッグである（R4570、0x1000bd758 の `hypot` と `fmov d1, #6.0`、比較は以上）。押していた時間は見ない。押下時に覚えるのはボタン、位置、対象要素だけで、時刻を比べる命令が無い。

| 事項 | 値 | 根拠 | 確かさ |
| --- | --- | --- | --- |
| ドラッグの閾値 | 6.0 pt 以上 | R4570 0x1000bd758 | 直接 |
| 種類の決め方 | ドラッグ → `drag`、右ボタンか control → `context_menu`、ほか → `click` | 0x1000be080 | 直接 |
| ボタン名 | `left`、`right`、`other` | — | 直接（文字列） |
| `clickCount` | `CGEvent` の整数フィールド 1（`mouseEventClickState`） | 0x1000bda00 | 直接 |
| 書き出し | 解放の 250 ms 後 | 0x1000bebf8、R4573 | 直接 |

左クリックで対象の role が `staticText`、`textArea`、`textField` のとき、レコードを作らずに抜ける分岐がある（0x1000be19c）。テキスト上のクリックは選択の通知に任せる設計と読めるが、意図は推論である。

## 11. クリックの対象要素

対象は、システム全体の要素に対する `AXUIElementCopyElementAtPosition` で引く（R4572 0x1000bf1c8 → `AXUIElementRef.element(at:)` 0x10046536c）。失敗や nil のときは再試行せず、対象なしで記録する。押下と解放の両方で引く。

引いた要素の role が `staticText` か `image` のときは、`parentChain(maxDepth: 4, includingSelf: true)`（0x1000bf3fc）で祖先を 4 段までたどり、`row`、`textArea`、`textField` があればそちらを対象にする。呼び出しと深さ 4 は直接読んだが、持ち上げる条件の細部は推論である。

## 12. 秘密の置換

置換は、レコードを JSON の 1 行に符号化したあとの文字列全体に掛かる（R6297、0x10011a76c。事前判定 R5836、置換 R5837 0x1000fa1e0）。欄を選んで掛けるのではないので、窓の題名、URL、AX 木のどこにあっても置換される。`events.jsonl` と `suppressed.jsonl` の両方が同じ関数を通る。実装は正規表現でなく、バイト列を手で走査する関数である。

| 置換後 | 条件 | 根拠 | 確かさ |
| --- | --- | --- | --- |
| `[REDACTED_API_KEY]` | `sk-`（大文字小文字を区別）の直後に英数字が 20 以上続く。ハイフンや下線で切れる | 0x1000fa3e4、0x1000fa5c8 `cmp #0x14` | 直接 |
| `[REDACTED_AWS_ACCESS_KEY]` | `AKIA` で始まる計 20 文字。前後が語の境界 | 0x1000fa460、0x1000fa790 | 直接 |
| `[REDACTED_SECRET]` | キーワード + `=` か `:` + 値。値が 8 文字以上のとき値だけ置換 | R5847 0x1000fc160、0x1000fc674 | 直接 |
| `[REDACTED_BEARER_TOKEN]` | `bearer`（大文字小文字を無視）+ 空白 + `[A-Za-z0-9._-]` が 16 以上 | R5848 0x1000fc6e8、`cmp #0x10` | 直接 |
| `[REDACTED_CREDIT_CARD]` | 数字 13〜19 桁（間に空白かハイフン可）。先頭の桁と桁数の表を引き、検査和を確かめる | R5849 0x1000fcbf8、R5851 0x1000fcf60 | 走査は直接、検査和が Luhn だというのは推論 |

`[REDACTED_SECRET]` のキーワードは `token`、`password`、`api_key`、`api-key`、`apikey`、`secret` の 6 個で、大文字小文字を無視し、前後が英数字や下線でないことを求める。区切りの前後の空白、値の前のバックスラッシュと引用符は読み飛ばす。値は空白、引用符、バックスラッシュの手前で終わる。

この規則から外れるものは残る。たとえば `sk-proj-...` のように `sk-` の後 20 文字以内にハイフンや下線が入る鍵、`ghp_` などほかの接頭辞の鍵、`AKIA` 以外の AWS の鍵、8 文字未満のパスワードである。これは規則から導いた帰結で、実際の出力で確かめてはいない。

## 13. `suppressed.jsonl` の内容

`suppressed.jsonl` に入るのは、通常の `events.jsonl` と同じ形のレコードである。`SkysightService` は、抑止と判定したレコードを加工せず、同じ符号化関数で抑止用のファイルへ書く（R6402 0x100124200、0x1001243b0）。したがって秘密の置換は掛かるが、内容（窓の題名、AX 木など）は削られない。

先行ノートは「レコードが `suppressionReason` を持つ」と推測していたが、`EventStreamRecord` の `CodingKeys` は `id`、`timestamp`、`kind`、`app`、`window`、`mouse`、`keyboard`、`selection`、`ax`、`diagnostic` の 10 個で、理由の欄は無い。理由の enum（`SkysightObservationSuppressionReason`）は `applicationExcluded`、`privateBrowsingExcluded`、`urlExcluded`、`urlPolicyBlocked` の 4 つで、判定には使うがレコードには書かれない。件数だけが `metadata.json` の `suppressedEventCount` に残る。

抑止には 2 つの出どころがある。

| 出どころ | 条件 | 根拠 | 確かさ |
| --- | --- | --- | --- |
| サービス側の方針 | 15 と 16 の判定で理由が付いたレコード | R6413 0x100125394、R6572 0x100130994 | 直接 |
| 記録器側 | 操作部品でない要素への単発クリックで、250 ms 後の AX 木が無いか変化なし | R4563 0x1000b9f64、0x1000ba854 | 直接 |

記録器側の条件は「何も起きなかったクリック」を本流から外すためのものと読める（推論）。`_shouldCaptureApplication` が偽を返すアプリは、イベントも AX 通知も処理せずに捨てるので（R4552 0x1000b8da4、R4567 0x1000bb218）、`suppressed.jsonl` にも残らない。

## 14. `debug.error`、`session.ended`、`endReason`

`debug.error` のレコードは `diagnostic: {message}` を持つ。メッセージの出どころは 2 か所読めた。AX 木の取得の失敗（R4612、0x1000c51d0）と、AX 通知の監視の失敗（R4557、0x1000b93f8）である。ほかに出どころがあるかは追っていない（未読）。

`session.started` と `session.ended` は `makeSessionBoundaryRecord(kind:)`（0x1000b22c0）が作り、`id`、`timestamp`、`kind` だけを入れる。`app` 以下が nil のままというのは、初期値の代入を読んだうえでの推論である。終了の理由はレコードでなく `metadata.json` の `endReason` に入る。

`endReason` の値（`ComputerUseIPCEventStreamEndReason` の rawValue、0x100979210）は次の 6 つである。ただしこれは Record & Replay 用の値で、Computer History はセグメントの切替でも停止でも `endReason` を nil にする（R6262 0x1001188b4、R6263 0x10011906c）。Skysight 自身の停止理由の enum（`StopReason`）は `requested` と `serviceTerminated` の 2 つで、`metadata.json` には書かれない。

`tool_stopped`、`debug_ui_stopped`、`recording_controls_stopped`、`recording_controls_cancelled`、`max_duration`、`service_terminated`

| 型 | 欄 | 確かさ |
| --- | --- | --- |
| `EventStreamMetadata` | `id`、`eventsPath`、`startedAt`、`endedAt`、`endReason`、`eventCount`、`suppressedEventCount`（`CodingKeys` には `sessionID`、`segmentID` もある） | 直接（型メタデータ） |
| `EventStreamDiagnostic` | `message` | 直接 |
| `EventStreamApp` | `name`、`secureInput`、`processIdentifier`、`bundleIdentifier` | 直接 |
| `EventStreamWindow` | `title`、`url`、`windowID` | 直接 |
| `EventStreamAXElement` | `role`、`subrole`、`title`、`description`、`value`、`placeholder`、`identifier` | 直接 |

停止時の `endedAt` は現在時刻になる（R6263、0x100118d50）。切替時は 1 で書いたとおり `startedAt + 600` である。

## 15. プライベートブラウズの判定

判定は `PrivateBrowsingIndicators.isPrivateBrowserWindow(bundleIdentifier:title:)`（0x100287c64）で、見るのはアプリの識別子と窓の題名の 2 つだけである。識別子でブラウザの系統を決め、題名にその系統の目印が部分一致で含まれるかを調べる。目印は各言語の訳語を並べた静的配列で、大文字小文字を区別する。識別子か題名が nil なら偽を返す。

| 系統 | 識別子の条件 | 目印 | 件数 |
| --- | --- | --- | --- |
| Brave | `com.brave.Browser` で始まる | `(Private)`、`(Incognito)` などの訳語 | 58 |
| Edge | `com.microsoft.edgemac` で始まる | `InPrivate` | 1 |
| Chromium 系 | 一覧 12 件のどれかで始まる | `(Incognito)`、`(In incognito)` などの訳語 | 41 |
| Safari | `com.apple.Safari` か `com.apple.SafariTechnologyPreview` と一致 | `Private Browsing` などの訳語 | 36 |
| Firefox 系 | 一覧 8 件のどれかで始まる | `Private Browsing` などの訳語 | 65 |
| DuckDuckGo | `com.duckduckgo.macos.browser` と一致 | `Fire Window` | 1 |

Chromium 系の一覧には Chrome、Atlas、Opera、Vivaldi、Arc、Dia、Comet、Helium などが、Firefox 系には Firefox、Nightly、Floorp、Zen、LibreWolf、Waterfox が入る。どの一覧にも無いブラウザ（たとえば Orion）は常に偽になる。

題名に頼る方式なので、目印を題名に出さない設定やテーマでは見逃し、逆にページの題名に `Private Browsing` を含む通常の窓は誤って当たる。これは命令から導いた帰結で、動かして確かめてはいない。

判定が真のレコードは、設定の許可一覧や既定の方針にかかわらず `privateBrowsingExcluded` で抑止される（R6572、0x100130cd8）。分析イベントの型に `observePrivateBrowsing` という欄があるが、この判定関数へ渡る引数にそれに当たるものは無い。プライベート窓を記録に含める設定が別の経路にあるかは追っていない（未読）。

## 16. 既定の除外アプリ

記録の除外一覧に、バイナリに埋まった既定値は無い。観測の設定は `settings.json` から読み、読めないときは既定値を使う（R6413、0x100125428 と 0x100125578）。その既定値を作る関数（R6365、0x10011c61c）は 3 命令で、2 つの既定の方針を 0（`observe`）に、許可一覧と拒否一覧を空の配列にする。`settings.json` の置き場所は確かめていない。

判定（R6572、0x100130994）は次の順で読める。

1. アプリが拒否一覧にあれば `applicationExcluded`（窓がプライベートなら `privateBrowsingExcluded`）。
2. 窓がプライベートなら `privateBrowsingExcluded`。
3. アプリが許可一覧に無く、アプリの既定が `do_not_observe` なら `applicationExcluded`。
4. URL があれば URL の規則（R6570）を見て、当たれば `urlExcluded`。
5. ここまで通って URL があるとき、別の非同期の検査（R5676）へ進む。`urlPolicyBlocked` はここから来ると読める（推論。R5676 の中身は読んでいない）。

規則の型は `scope`（`app` か `url`）、`bundleID`、`urlDomain` を持つ。

除外一覧のように見える配列は別に 2 つあるが、どちらも記録の除外には使われていない。

| 配列 | 中身 | 使われる場所 | 確かさ |
| --- | --- | --- | --- |
| 0x10106d4d0 + `systemSecurityBundleIdentifiers` | `com.apple.WindowManager`、`com.apple.controlcenter`、`com.apple.dock`、`com.apple.notificationcenterui`、`com.apple.LocalAuthentication.UIAgent`、`com.apple.UserNotificationCenter`、`com.apple.LocalAuthenticationRemoteService`、`com.apple.SecurityAgent` | `SkysightService.recentApplications(now:)`（0x100126f38）が呼ぶ R6573 だけ。設定画面の「最近のアプリ」から外す | 参照元は直接、用途は推論 |
| `elevatedRiskBundleIdentifiers`（0x101078790） | パスワード管理アプリなど 11 件（Keychain Access、Passwords、1Password、Bitwarden、Dashlane、LastPass、NordPass、Proton Pass ほか） | Computer Use 側の R9015（0x10019ba94）だけ | 直接 |

つまり、読んだ範囲では、パスワード管理アプリは既定で記録の対象になる。記録器に渡す `shouldCaptureApplication` のクロージャの本体は特定できなかった（未読。クロージャは `SkysightService` の初期化で作られるはずだが、名前の消えた関数が多く、代入元を追いきれなかった）。そこに別の一覧がある可能性は残る。

## 17. 一時停止、アイドル、画面ロック

一時停止の長さは `SkysightPauseDuration.resumeDate(now:calendar:)`（0x10011bf00）が決める。30 分と 1 時間は現在時刻への加算で、「明日まで」は暦の計算である。`Calendar.date(byAdding: .day, value: 1, to: now)` で翌日を求め、`date(bySettingHour: 9, minute: 0, second: 0, of:)` で 9:00 にする（0x10011c10c、0x10011c1d4 の `mov w0, #0x9`）。暦は `Calendar.current` を渡す（`SkysightService.pause(for:)`、0x10011ffd8）ので、端末の地域の時刻で翌朝 9 時になる。深夜 1 時に押しても当日でなく翌日の 9 時になる。

| 事項 | 値 | 根拠 | 確かさ |
| --- | --- | --- | --- |
| `thirtyMinutes` | 1800.0 秒 | 0x10011c0d0（0x409C200000000000） | 直接 |
| `oneHour` | 3600.0 秒 | 0x10011c0c4（0x40AC200000000000） | 直接 |
| `untilTomorrow` | 翌日の 9:00:00 | 0x10011c10c、0x10011c1d4 | 直接 |
| 再開時刻の保存先 | `UserDefaults` の `skysight.pauseResumeDate` | R6367、R6368 | 直接（文字列）。読み書きの流れは推論 |
| 再開の予約 | `scheduledResumeTask` | 型メタデータ、R6375 0x10011f1f8 | 欄は直接、中身は未読 |

アイドルと画面ロックについては、Skysight と記録器の範囲に処理が見つからなかった。バイナリには `com.apple.screenIsLocked` などの文字列と `SystemLockScreenMonitor` があるが、`CGSession.isScreenLocked` を呼ぶ関数はどれも Computer Use 側にあり、`SkysightService` と `EventStreamRecorder` のアドレス範囲からの呼び出しは無い。無操作の時間を測る API（`CGEventSourceSecondsSinceLastEventType` など）の import も見当たらない。ロック中やアイドル中はイベントが来ないので何も書かれない、という受け身の扱いだと読めるが、これは「処理が見つからない」ことからの推論で、通知を別の経路で受けている可能性は否定できない。

## 先行ノートへの訂正

この調査で、[notes-computer-history-macos.md](./notes-computer-history-macos.md) の次の記述が変わる。

- レコードは `suppressionReason` を持たない（13）。
- `endReason` の 6 つの値は Record & Replay 用で、Computer History のセグメントでは nil になる（14）。
- `mainWindowChanged` など 4 つの通知は、記録器では使われていない（6）。
- 既定の除外アプリの一覧は無い。それらしい配列は表示用と Computer Use 用である（16）。

## 読めなかったこと

- 要約（Markdown）の保持期間（2）
- secure input 中のキー入力を捨てるか（4）
- AX 木のノード総数の上限、`~ + -` の出力箇所（7）
- `selectedText` の長さの上限（8）
- `debug.error` のほかの出どころ（14）
- プライベート窓を記録に含める設定の有無、`urlPolicyBlocked` の検査の中身（15、16）
- `shouldCaptureApplication` のクロージャの本体、`settings.json` の置き場所（16）
- アイドルと画面ロックの扱い（17）
