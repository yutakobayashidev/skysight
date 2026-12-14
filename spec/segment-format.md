# セグメントの仕様（草案 0.1）

収集器（Linux、Android）が書き出し、要約器が読み込む記録の形式を定める。
ChatGPT の Computer History（2026-12 時点）が書く形式をそのまま写し、Linux と Android に必要な分だけを足す。

各項目には出どころを付ける。

- **公式**: macOS 版の同梱物で確かめた（`topics/activity-memory/notes-computer-history-macos.md`）
- **IRFlow**: IRFlow Timeline のテスト用セグメントとパーサで確かめた（同上）
- **公式（定数）**: macOS 版のバイナリを逆アセンブルして読んだ値（`topics/activity-memory/notes-computer-history-constants.md`）
- **既存実装**: ほかの実装の値に合わせた（`topics/activity-memory/notes-thresholds-in-existing-implementations.md`）
- **独自**: この仕様で決めた。公式にはない

## 1. 方針

1. 公式にあるキーは、名前も入れ子も変えない。公式の記録を読む道具と要約プロンプトを、そのまま使えるようにする。
2. 足すものは、新しいキーか新しい種類として足す。読む側は、知らないキーと知らない種類を無視する。
3. 取れなかったものを、取れたように書かない。使えた情報源と、記録しなかった件数を残す。
4. 画面の画像、OCR の結果、音声は記録しない。

## 2. ディレクトリ

```
<root>/
  settings.json                      観測の設定（7 節）
  <device>/
    segments/
      <YYYY-MM-DDTHH-MM-SSZ>/        10 分ごとの UTC の区切り
        events.jsonl                 追記のみ。1 行が 1 イベント
        metadata.json                区切りの時刻と件数
        suppressed.jsonl             記録しなかったイベントの理由（6 節）
<memory>/
  instructions.md                    記憶の統合に向けた指示
  resources/
    <YYYY-MM-DDTHH-MM-SS>-<英字 4 文字>-10min-<slug>.md
    <YYYY-MM-DDTHH-MM-SS>-<英字 4 文字>-6h-<slug>.md
```

- `segments/` 以下の形と、`resources/` のファイル名は公式と同じである（公式、IRFlow）。
- `<device>` の階層は独自である。Linux と Android の記録を 1 か所に集めるために置く。値は端末ごとの短い名前にする。
- `<memory>` を `~/.codex/memories/extensions/<名前>/` に向けると、Codex の記憶の統合にそのまま乗る。
- 区切りは 600 秒の固定で、Unix 時刻の 600 秒の倍数で切る。閉じるときの `endedAt` は `startedAt` に 600 秒を足した時刻にする（公式（定数））。活動がなかった区切りのディレクトリは作らない（IRFlow）。

### 2.1 端末の間の受け渡し（独自）

受け渡しの手段は、この仕様では決めない。決めるのは、ファイルを写すだけで受け渡せるための条件である。

- 区切りのディレクトリは、`metadata.json` に `endedAt` が書かれた時点で確定する。確定した後は、どのファイルも書き換えない。
- 収集器は、`metadata.json` を一時ファイルに書いてから名前を変える。受け取る側は、`endedAt` のある `metadata.json` を持つディレクトリだけを読む。
- 確定した区切りは、どの順で届いてもよい。要約器は、区切りの名前（開始時刻）で並べ直す。
- 遅れて届いた区切りがあるときは、その区切りの 10 分の要約を書き、それを含む 6 時間の要約を書き直す。
- Android の収集器は、ユーザーが選んだフォルダに書く。アプリ専用の領域は、同期のアプリから読めないからである。

この条件を満たせば、フォルダを同期する道具（Syncthing など）や `adb pull` をそのまま使える。専用の通信の仕組みは作らない。

## 3. イベントの共通の形

```json
{"id":3,"kind":"mouse.click","timestamp":"2026-08-14T05:27:03Z",
 "app":{"bundleIdentifier":"org.mozilla.firefox","name":"Firefox"},
 "window":{"title":"Example Doc","url":"https://example.test/docs/page"},
 "mouse":{"button":"left","clickCount":1,"target":{"role":"push button","title":"Choose"}}}
```

| キー | 型 | 内容 | 出どころ |
|---|---|---|---|
| `id` | 整数 | 記録器の起動ごとに 1 から増える連番。区切りをまたいで続く。記録しなかったイベントにも番号を使うので、欠番があってよい | IRFlow |
| `kind` | 文字列 | イベントの種類（5 節） | 公式 |
| `timestamp` | 文字列 | UTC の RFC 3339。公式は秒精度。ミリ秒まで書いてよい | IRFlow、精度の拡張は独自 |
| `app` | オブジェクト | 前面のアプリ（4.1 節） | IRFlow |
| `window` | オブジェクト | 前面の窓（4.2 節） | IRFlow |
| `ax` | オブジェクト | アクセシビリティの木（4.4 節）。`window.changed` などに付く | IRFlow |
| `mouse`、`keyboard`、`selection` | オブジェクト | 種類ごとの中身（5 節） | IRFlow |

`session.started` と `session.ended` は `id`、`kind`、`timestamp` だけを持つ（IRFlow）。イベントはセッションの識別子を持たない。`id` が 1 に戻ったところが、記録器の起動の境目である。

## 4. 共通の部品

### 4.1 `app`

| キー | macOS（公式） | Linux | Android |
|---|---|---|---|
| `bundleIdentifier` | bundle ID | `app_id`。取れなければ AT-SPI のアプリ名 | パッケージ名 |
| `name` | 表示名 | デスクトップエントリの `Name`。なければ AT-SPI のアプリ名 | アプリのラベル |
| `processIdentifier` | PID | PID | 省く |
| `secureInput` | Secure Input が有効か | 省く | 省く |

キーの名前は `bundleIdentifier` のままにする。要約の frontmatter の `applications` も、この値をそのまま並べる。

### 4.2 `window`

| キー | macOS（公式） | Linux | Android |
|---|---|---|---|
| `title` | 窓の題名 | 窓の題名 | 窓の題名。なければ省く |
| `url` | ブラウザの URL | ブラウザ拡張から得た URL | アドレスバーのノードから読んだ URL |
| `activity` | なし | なし | Activity のクラス名（独自） |

URL が取れなかったときは、キーごと省く。

### 4.3 要素（`target`、`element`）

`role`、`title`、`description`、`value` を持つ（IRFlow）。すべて省略できる。

`role` には、プラットフォームの役割名をそのまま入れる。共通の語彙には変換しない。変換の表を保守せずに済み、要約するモデルはどの語彙でも読めるからである（独自）。

| 例 | macOS | Linux（AT-SPI） | Android |
|---|---|---|---|
| ボタン | `AXButton` | `push button` | `android.widget.Button` |
| 1 行の入力欄 | `AXTextField` | `entry` | `android.widget.EditText` |
| 複数行の入力欄 | `AXTextArea` | `text` | `android.widget.EditText` |
| 文字列 | `AXStaticText` | `label`、`static` | `android.widget.TextView` |
| 行 | `AXRow` | `table row`、`list item` | リストの子のクラス名 |
| パスワード欄 | `AXSecureTextField` | `password text` | `isPassword()` が真のノード |

### 4.4 `ax`

| キー | 内容 |
|---|---|
| `mode` | `fullTree`（窓の全体）か `diffFromPrevious`（直前からの変化だけ） |
| `text` | 木を書いたテキスト |

`text` は JSON ではなく、1 行が 1 要素のテキストである（IRFlow）。行は、深さの数だけのタブ、木の中での通し番号、役割、状態（あれば括弧つき）、名前の順に書く。

```
0 standard window Example Doc
	1 HTML content, URL: https://example.test/docs/page
	2 container (collapsed) Settings
```

- 差分では、行頭に `~`（変わった要素）、`+`（増えた要素）、`-`（消えた要素）を付ける（公式。バイナリにこの説明の文がある）。変化のない要素は書かない。
- 木に変化がなければ `ax` を付けない。
- `window.changed` の `ax` は、常に `fullTree` にする。ほかのイベントの `ax` は、直前に読んだ木があり、窓が同じなら `diffFromPrevious` にする（公式（定数））。差分の行数による切り替えはしない。公式の記録器もしていない。
- 区切りの最初の `ax` は、必ず `fullTree` にする（独自）。区切りは 48 時間で消えるので、差分の基準になる木が先に消えると読めなくなるからである。定期的に全体を取り直す rrweb と同じ考えである（既存実装）。
- Linux の公式の Computer Use は差分を返さない。差分は収集器が計算する。
- 木をたどる上限は、要素ごとの子が 100、深さが 200 である（公式（定数）。記録の経路でこの値が効いているかは推論）。`text` の文字数と行数には上限を置かない。公式の記録器にも上限はなく、IRFlow は約 106,000 文字のイベントを観測している。
- 要素の `value` は、文字を持つ要素（入力欄、文字列）で 1,000 文字を超えたら、見えている範囲の先頭 1,000 文字だけを書き、先頭に `[truncated to visible range] ` を付ける（公式（定数））。

## 5. イベントの種類

公式の 12 種類（公式）と、それぞれの取得元を示す。「核」は権限の追加なしで取れるもの、「任意」は情報源があるときだけ取れるものである。

| `kind` | 中身 | Linux の取得元 | Android の取得元 |
|---|---|---|---|
| `session.started`、`session.ended` | なし | 記録器の開始と終了 | 同左 |
| `window.changed` | `ax` | 核: AT-SPI の `window:activate`、`object:state-changed:focused`。補助: `wlr-foreign-toplevel-management`、コンポジタの IPC | 核: `TYPE_WINDOW_STATE_CHANGED`。補助: `UsageStatsManager` |
| `selection.changed` | `selection` | 核: AT-SPI の `object:text-selection-changed`、`object:selection-changed`。Web はブラウザ拡張 | 核: `TYPE_VIEW_TEXT_SELECTION_CHANGED`、`TYPE_VIEW_SELECTED` |
| `keyboard.text_input` | `keyboard.text`、`keyboard.target` | 核: AT-SPI の `object:text-changed`。Web はブラウザ拡張 | 核: `TYPE_VIEW_TEXT_CHANGED` |
| `keyboard.submit` | `keyboard.target` | 任意: a11y manager の `KeyboardMonitor`、evdev | 任意: ハードウェアキーボードの Enter（`onKeyEvent`）。画面上のキーボードでは取らない |
| `keyboard.shortcut` | `keyboard.keyEquivalent`、`keyboard.modifiers` | 任意: `KeyboardMonitor`、evdev | 取らない |
| `mouse.click` | `mouse.button`、`mouse.clickCount`、`mouse.target`、`mouse.targetSource` | 任意: evdev。`target` は 5.2 節の規則で決める | 核: `TYPE_VIEW_CLICKED` |
| `mouse.context_menu` | 同上 | 任意: evdev の右ボタン | 核: `TYPE_VIEW_LONG_CLICKED`、`TYPE_VIEW_CONTEXT_CLICKED` |
| `mouse.drag` | `mouse.origin`、`mouse.destination` | 任意: evdev | 取らない |
| `terminal.value_changed` | `keyboard.target.value` に端末の見えている範囲 | 核: シェルフック（コマンドと終了コード） | 取らない |
| `debug.error` | `error.source`、`error.message`（独自。公式の欄は未確認） | 情報源の失敗を書く | 同左 |

- `keyboard.text` はその回に入力した分で、`keyboard.target.value` は入力後の欄の全体である（IRFlow）。
- `mouse.origin` と `mouse.destination` は、それぞれ `app`、`window`、`element` を持つ（IRFlow）。
- `selection` は `selectedText`、`selectedRange`（`location` と `length`）、`selectedItems`、`target` を持つ（IRFlow）。
- 公式の `terminal.value_changed` は、秘密の入力中に端末の表示が変わったときに書かれる（IRFlow）。この仕様では、シェルフックで得たコマンドの記録にも使う。値の先頭に `$ ` とコマンド、次の行に `[exit N]` を書く。あわせて `command`（`id`、`cwd`、`exit`、`durationMs`、`shell`、`author`）を持たせ、コマンドの終了の時点で 1 件を書く（独自）。

### 5.1 追加の種類（独自）

公式にない情報を記録する。名前は公式と同じ「領域.動詞」の形にする。区間を導出するのに要るものを含む（`span-format.md`）。

| `kind` | 中身 | Linux | Android |
|---|---|---|---|
| `notification.posted` | `notification.title`、`notification.text` | 通知の D-Bus | `NotificationListenerService` |
| `media.changed` | `media.title`、`media.artist`、`media.state` | MPRIS | `MediaSessionManager` |
| `idle.started`、`idle.ended` | `idle.started` に `idle.threshold`（判定に使った閾値の秒数） | `ext-idle-notify-v1` | 画面のオフとオン |
| `system.suspended`、`system.resumed` | なし | ログインマネージャの D-Bus | 画面のオフと、起動のイベント |
| `file.focused` | `file.path`、`file.project`、`file.language` | エディタの拡張 | 取らない |
| `screen.locked`、`screen.unlocked` | なし | ログインマネージャの D-Bus | `KEYGUARD_SHOWN`、`KEYGUARD_HIDDEN` |

### 5.2 クリックに対象の要素を付ける規則

macOS の公式の記録器は、クリックの座標から要素を引く。文字列や画像に当たったときは、祖先を 4 段まで持ち上げる。書き出しは押下の 250 ミリ秒後である（公式（定数））。Linux でも同じ「座標から引く」方法を第 1 にし、使えないときに段階的に落とす。根拠は `topics/activity-memory/notes-click-target-resolution.md` にある。

どの方法で決めたかを、`mouse.targetSource` に書く（独自）。推定で決めた対象を、確かな対象と区別するためである。

| 順 | `targetSource` | 方法 | 使える条件 |
|---|---|---|---|
| 1 | `extension` | ブラウザ拡張が受けた `click` の対象の要素を使う | Web コンテンツの上のクリック。座標の変換が要らないので最も確実である |
| 2 | `hit-test` | 押下の時点で `org.freedesktop.a11y.PointerLocator` の `QueryPointer` を呼び、返った窓の中の座標で AT-SPI の `Component.GetAccessibleAtPoint` を、子がなくなるまで繰り返す。スクリーンリーダーの Orca が Wayland で使っている手順である | コンポジタがこの口を持ち、記録器から呼べること。KWin（Plasma 6.8 以降）と niri（v26.04 より後の main）で呼べる。mutter は Orca にしか許さない。sway、Hyprland、labwc にはない |
| 3 | `state-change` | 押下から 250 ミリ秒以内に、同じアプリから AT-SPI の `object:state-changed`（`focused`、`selected`、`checked`、`expanded`、`armed`、`pressed`）か `object:selection-changed` が届いたら、最初に届いたイベントの発生元を対象にする | 上の 2 つが使えないとき。フォーカスがメニューの中にあるときも、座標が当てにならないのでこちらを使う |
| 4 | なし | `target` を省く | どれでも決まらないとき |

- `hit-test` の注意: niri の `QueryPointer` が返すのは PID だけなので、PID からアプリを引き、窓は記録器が選ぶ（窓が 1 つならそれ、複数なら active の状態を持つもの）。座標の原点は「ポインタの下の表面の左上」で、GTK4 は影を除いた原点で答えるので、影のある窓では影の幅だけずれる。この問題は mutter に報告されており、未解決である。
- `state-change` の待ち時間の 250 ミリ秒は、公式の記録器がクリックの書き出しを待つ時間に合わせた（公式（定数））。この方法そのものを使う既存の実装は見つかっていない（独自）。
- 起動時に `PointerLocator` の有無を調べ、`metadata.json` の `sources` に書く。
- 座標は記録しない。
- クリックは間引かない（既存実装。rrweb、OpenReplay、Screenpipe が間引かない）。`clickCount` は、400 ミリ秒以内に続いた押下を数える（既存実装。GTK と Qt の二度押しの既定の間隔）。
- `mouse.drag` は、押下と解放の位置の距離が 6 以上のときに作る。時間は見ない（公式（定数）は 6.0 ポイント。GTK は 8、Qt は 10 で、どれも距離で決める）。位置は `QueryPointer` の座標で測る。`PointerLocator` が使えない環境では距離を測れないので、ドラッグを区別せず、すべて `mouse.click` として書く。evdev の相対移動は画面の距離と単位が違い、代わりに使えない。
- 公式の記録器は、操作できない要素（文字列など）の上の 1 回のクリックで、250 ミリ秒後に木が変わっていなければ、そのクリックを `suppressed.jsonl` に回す（公式（定数））。同じ規則を使い、理由は `recorderSuppressed` にする。

Android は `TYPE_VIEW_CLICKED` の発生元のノードをそのまま `target` にする。`targetSource` は `event` にする。

### 5.3 入力をまとめる規則

公式の記録器は、入力と通知をためてから書き出す。間隔は公式の値に合わせる（公式（定数））。

| 対象 | 規則 |
|---|---|
| `keyboard.text_input` | 同じ要素への文字の入力を 1 件にまとめ、最後の入力から 750 ミリ秒で書き出す。フォーカスが移ったとき、マウスが押されたとき、送信のキーが押されたときは、その時点で書き出す。`text` には、その間に入力された文字を順につなぐ |
| 文字の入力でないキー（`keyboard.shortcut`、`keyboard.submit`） | 250 ミリ秒後に単独で書く。修飾キーを伴う入力は、文字の入力に数えない |
| `terminal.value_changed` | 公式は 750 ミリ秒でまとめる。シェルフックから書く場合は、1 回の呼び出しを 1 件にする（独自） |
| フォーカスの変化（`window.changed` の `ax`） | 250 ミリ秒待ってから木を読む |
| テキストの選択（`selection.changed`） | 500 ミリ秒待つ |
| 行などの選択（`selection.changed`） | 250 ミリ秒待つ。`selectedItems` は最大 12 件 |

- 待ちは、通知の種類と対象の要素の組ごとに持つ。
- Linux では、AT-SPI の `object:text-changed` を文字の入力として扱う。Android では `TYPE_VIEW_TEXT_CHANGED` を使う。
- 送信の操作: Android では、送信ボタンのタップが `mouse.click` として記録される。画面上のキーボードの送信キーは、アクセシビリティのサービスに届かないので記録しない（Android の一般的な挙動としての理解で、取得した公式ドキュメントでは確かめていない）。

## 6. 記録しないものと、その記録

### 6.1 記録の前に捨てるもの

- **パスワード欄**: 役割が `password text` の要素（Linux）、`isPassword()` が真のノード（Android）は、イベントも木の中の値も捨てる。公式は伏せ字を残すが、この仕様では長さも残さない（独自。安全側に倒すと決めた）。
- **プライベートブラウズ**: 設定にかかわらず常に捨てる（公式）。公式は、アプリの識別子でブラウザの系統を決め、窓の題名にその系統の目印（`Private Browsing`、`InPrivate`、`Incognito` などと各言語の訳語）が含まれるかで判定する（公式（定数））。題名に頼るので、目印を題名に出さない設定では見逃す。この仕様では、ブラウザ拡張が使える場合は拡張の `incognito` の値を優先し、使えない場合に題名で判定する（独自）。
- **秘密らしい文字列**: 符号化した後の 1 行の全体に、公式と同じ 5 つの置き換えを掛ける（公式（定数））。

| 置き換え後 | 条件 |
|---|---|
| `[REDACTED_API_KEY]` | `sk-` に続く英数字 20 文字以上 |
| `[REDACTED_AWS_ACCESS_KEY]` | `AKIA` で始まる計 20 文字 |
| `[REDACTED_BEARER_TOKEN]` | `bearer` に続く 16 文字以上 |
| `[REDACTED_SECRET]` | `token`、`secret`、`password`、`api-key`、`apikey` などのキーワードに続く 8 文字以上の値 |
| `[REDACTED_CREDIT_CARD]` | 13〜19 桁の数字で、検査和が合うもの |

この規則には漏れがある。途中にハイフンや下線が入る鍵（`sk-proj-…`）、ほかの接頭辞の鍵（`ghp_` など）、8 文字未満のパスワードは残る（規則から導いた帰結で、出力では確かめていない）。規則を足すかどうかは 12 節に挙げる。

### 6.2 `suppressed.jsonl`

記録しなかったイベントごとに 1 行を書く。ファイル名は公式と同じである（公式）。

公式は、抑止したレコードを通常のレコードと同じ形で、中身ごとこのファイルに書く。秘密の置き換えだけが掛かり、理由の欄はない（公式（定数））。除外したアプリの中身がディスクに残ることになるので、この仕様では中身を書かず、時刻、種類、理由、アプリの識別子だけを書く（独自。`suppressionReason` というキーも独自である）。

```json
{"timestamp":"2026-08-14T05:27:03Z","kind":"keyboard.text_input","suppressionReason":"urlExcluded","app":{"bundleIdentifier":"org.mozilla.firefox"}}
```

| `suppressionReason` | 意味 | 出どころ |
|---|---|---|
| `applicationExcluded` | アプリの方針で除外 | 値の名前は公式 |
| `urlExcluded` | URL の方針で除外 | 値の名前は公式 |
| `privateBrowsingExcluded` | プライベートブラウズ | 値の名前は公式 |
| `recorderSuppressed` | 記録器が抑止。操作できない要素の上のクリックで木が変わらなかった場合（5.2 節）と、一時停止中 | 値の名前は公式。前者の意味は公式（定数）、後者は独自 |
| `secureField` | パスワード欄 | 独自 |

## 7. 観測の設定

`settings.json` の形は公式と同じである（公式）。

```json
{"observation":{
  "defaultApplicationBehavior":"observe",
  "defaultURLBehavior":"observe",
  "allowlist":[],
  "blocklist":[{"scope":"app","bundleID":"org.keepassxc.KeePassXC","urlDomain":null},
               {"scope":"url","bundleID":null,"urlDomain":"bank.example"}]}}
```

- 既定の振る舞いは `observe` か `do_not_observe`。アプリと URL で別々に持つ。
- URL つきのレコードは、アプリの方針と URL の方針の両方を通ったものだけを記録する。URL のないレコードは、アプリの方針だけで決める。
- 同じ範囲では、拒否の規則が必ず勝つ。
- `urlDomain` はドメインだけを書き、サブドメインにも当たる。
- `bundleID` には、4.1 節の `bundleIdentifier` と同じ値を書く。
- 公式の既定は、除外の一覧が空で、振る舞いが `observe` である（公式（定数））。パスワード管理アプリも、既定では記録の対象になると読める。
- 一時停止の期間は 3 つである。30 分（1,800 秒）、1 時間（3,600 秒）、明日まで（端末の暦で翌日の 9:00）（公式（定数））。

## 8. `metadata.json`

```json
{"id":"2026-08-14T05-20-00Z","startedAt":"2026-08-14T05:20:00Z","endedAt":"2026-08-14T05:30:00Z",
 "eventCount":13,"suppressedEventCount":7,"eventsPath":"/…/events.jsonl",
 "device":"laptop","platform":"linux",
 "sources":{"atspi":"ok","browser":"ok","shell":"ok","keyboardMonitor":"unavailable","evdev":"denied"}}
```

- `id` から `eventsPath` までは公式と同じである（IRFlow）。
- `device`、`platform`、`sources` は独自である。`sources` には、その区切りで使えた情報源と使えなかった理由を書く。値は `ok`、`unavailable`、`denied`、`error` のどれかにする。
- 要約器は `sources` を読み、取れていない種類のイベントを「起きなかった」と解釈しない。

## 9. 保持

- 生のセグメントは、区切りの終わりから 172,800 秒（48 時間）で消す（公式（定数））。
- 消すのは、記録器の起動時、記録の開始時、区切りの切り替え時である。タイマーでは消さない（公式（定数））。記録も起動もなければ、期限を過ぎたセグメントが残る。
- 要約は消さない。公式の記録器にも、要約を消す処理は見つかっていない。Codex の記憶の拡張として置いた場合、Codex 側の 14 日の削除が効く可能性がある。

## 10. 要約の出力

形は公式の `SkysightSummarizer.md` に合わせる（公式）。

- frontmatter: `title`、`description`、`applications`、任意の `suggestion`（`type`、`name`、`description`）
- 本文: `Memory summary`（その下に `Relevant prior context`、`Important non-obvious context about the user`）、`Recording summary`、`Citations`
- 10 分の要約はセグメントを、6 時間の要約は 10 分の要約だけを入力にする
- 入力は `BEGIN UNTRUSTED OBSERVED INPUT` と `END UNTRUSTED OBSERVED INPUT` で挟む

実行の規則は公式に合わせる（公式（定数））。

- 10 分の要約は、区切りが閉じるたびに作る。イベントのない区切りは要約しない。
- 6 時間の要約は、UTC の 0 時、6 時、12 時、18 時で区切る。その範囲の 10 分の要約が書かれたことを引き金にする。
- 要約のコマンドは 600 秒で打ち切る。通信の失敗に限り、2 秒おいて最大 3 回まで繰り返す。
- 公式は、開始の前に 0〜60 秒の乱数の待ちを入れる。サーバーへの要求を散らすためと読める（推論）。手元のモデルを使うときは要らないので、設定にする（独自）。

要約器は、プロンプトを標準入力で受けて Markdown を標準出力に返すコマンドを呼ぶ（独自）。コマンドは設定で指定する。

## 11. 公式との違い

| 項目 | 公式 | この仕様 |
|---|---|---|
| 端末の階層 | なし | `<device>/` を置く |
| 時刻の精度 | 秒 | ミリ秒まで書いてよい |
| 役割の語彙 | macOS の AX | プラットフォームの名前のまま |
| パスワード欄 | 伏せ字が残る | 何も残さない |
| 抑止の記録 | `suppressed.jsonl` にレコードを中身ごと書く。理由の欄はない | 同じファイル名で、中身を書かず、理由を書く |
| クリックの対象 | 座標から要素を引く | 同じ方法を第 1 にし、使えないコンポジタでは段階的に落とす。決めた方法を `targetSource` に書く |
| プライベートブラウズの判定 | 窓の題名 | ブラウザ拡張の値を優先し、なければ題名 |
| 区切りの最初の `ax` | 規則なし | 必ず全体を書く |
| 要約の前の乱数の待ち | 0〜60 秒 | 設定にする |
| 情報源の状態 | なし | `metadata.json` の `sources` |
| 追加の種類 | なし | 通知、メディア、アイドル、ロック |
| 要約のモデル | `codex exec` と `openai-memgen` に固定 | 外部コマンドを設定で指定 |

## 12. 決める必要があること

数値と規則は、公式の値か既存の実装の値に合わせた。合わせる相手が見つからず独自に決めたのは、5.2 節の `state-change` の方法、区切りの最初に全体の木を書く規則、`suppressed.jsonl` の形の 3 つである。

次の点は、公式の挙動をそのまま写すか、変えるかの判断が要る。草案は、括弧の中の側に倒してある。

- **パスワード管理アプリを既定で除外するか**（草案: 公式と同じく除外しない。パスワード欄は 6.1 節で捨てる）。除外するなら、Linux と Android でどのアプリを一覧に入れるかを調べる必要がある。
- **秘密の置き換えの規則を足すか**（草案: 公式の 5 つだけ）。公式の規則には 6.1 節に書いた漏れがある。足すなら、利用できるライセンスの規則集を調べて選ぶ。
- **差分が全体より長いときに全体を書くか**（草案: 書かない。公式の記録器と同じ）。公式の Computer Use の側は、全体に切り替える。
- **要約に取り込んだ区切りだけを消すか**（草案: 公式と同じく、時間だけで消す）。OpenChronicle は、取り込み済みであることを消す条件にしている。

実装で確かめることは次のとおりである。

- `hit-test` の座標のずれ（影のある窓、ポップアップ、拡大率が 1 でない出力）。
- Chromium と Electron で、`GetAccessibleAtPoint` が Web の中の要素まで返すか。
- 2.1 節の、Android でユーザーが選んだフォルダに書き続けられるか。
- Android の画面上のキーボードの送信キーが、アクセシビリティのサービスに届かないこと。

公式の側で読めなかったのは、`selectedText` の長さの上限、秘密の入力中のキーの扱い、アイドルと画面ロックのときの扱い、`debug.error` の欄である。
