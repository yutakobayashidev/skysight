# セグメントの仕様（草案 0.1）

収集器（Linux、Android）が書き出し、要約器が読み込む記録の形式を定める。
ChatGPT の Computer History（2026-12 時点）が書く形式をそのまま写し、Linux と Android に必要な分だけを足す。

各項目には出どころを付ける。

- **公式**: macOS 版の同梱物で確かめた（`topics/activity-memory/notes-computer-history-macos.md`）
- **IRFlow**: IRFlow Timeline のテスト用セグメントとパーサで確かめた（同上）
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
- 区切りは 10 分の固定で、活動がなかった区切りのディレクトリは作らない（IRFlow）。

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
- 差分の行数が全体の行数の半分を超えたら、差分をやめて `fullTree` を書く（独自。公式にも差分の行数の上限はあるが、値は確認できていない）。
- Linux の公式の Computer Use は差分を返さない。差分は収集器が計算する。
- `text` の上限は 64 KiB とし、超えた分は切り捨てて最後の行に `[truncated]` と書く（独自。IRFlow の実測では、1 つの木の最大は Slack の 53,590 文字だった）。
- 要素の `value` の上限は 16 KiB とする。端末のように見えている範囲だけを取ったときは、公式と同じく先頭に `[truncated to visible range] ` を付ける（接頭辞は公式、上限は独自）。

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
| `mouse.click` | `mouse.button`、`mouse.clickCount`、`mouse.target` | 任意: evdev。`target` は 5.2 節の規則で決める | 核: `TYPE_VIEW_CLICKED` |
| `mouse.context_menu` | 同上 | 任意: evdev の右ボタン | 核: `TYPE_VIEW_LONG_CLICKED`、`TYPE_VIEW_CONTEXT_CLICKED` |
| `mouse.drag` | `mouse.origin`、`mouse.destination` | 任意: evdev | 取らない |
| `terminal.value_changed` | `keyboard.target.value` に端末の見えている範囲 | 核: シェルフック（コマンドと終了コード） | 取らない |
| `debug.error` | `error.source`、`error.message`（独自。公式の欄は未確認） | 情報源の失敗を書く | 同左 |

- `keyboard.text` はその回に入力した分で、`keyboard.target.value` は入力後の欄の全体である（IRFlow）。
- `mouse.origin` と `mouse.destination` は、それぞれ `app`、`window`、`element` を持つ（IRFlow）。
- `selection` は `selectedText`、`selectedRange`（`location` と `length`）、`selectedItems`、`target` を持つ（IRFlow）。
- 公式の `terminal.value_changed` は、秘密の入力中に端末の表示が変わったときに書かれる（IRFlow）。この仕様では、シェルフックで得たコマンドの記録にも使う。値の先頭に `$ ` とコマンド、次の行に `[exit N]` を書く（独自）。

### 5.1 追加の種類（独自）

公式にない情報を記録する。名前は公式と同じ「領域.動詞」の形にする。

| `kind` | 中身 | Linux | Android |
|---|---|---|---|
| `notification.posted` | `notification.title`、`notification.text` | 通知の D-Bus | `NotificationListenerService` |
| `media.changed` | `media.title`、`media.artist`、`media.state` | MPRIS | `MediaSessionManager` |
| `idle.started`、`idle.ended` | なし | `ext-idle-notify-v1` | 画面のオフとオン |
| `screen.locked`、`screen.unlocked` | なし | ログインマネージャの D-Bus | `KEYGUARD_SHOWN`、`KEYGUARD_HIDDEN` |

### 5.2 Linux でクリックに対象の要素を付ける規則（独自）

macOS の公式の記録器は、クリックの座標から要素を引く。Wayland では、記録器もアプリも画面全体での座標を知らないので、同じ方法は使えない。次の規則で代える。

1. evdev でボタンの押下を受けたら、その時点の前面の `app` と `window` を持つ `mouse.click` を作り、書き出しを 300 ミリ秒だけ待つ。
2. 待つ間に、同じアプリから AT-SPI の `object:state-changed`（`focused`、`selected`、`checked`、`expanded`、`armed`、`pressed`）か `object:selection-changed` が届いたら、最初に届いたイベントの発生元を `target` にする。
3. 何も届かなければ、`target` を省いて書く。推定した要素を、確かな対象のように書かない。
4. 座標は記録しない。
5. `mouse.drag` は、押下から解放までに 300 ミリ秒以上あり、その間にポインタが動いたときに作る。`origin` と `destination` には、押下と解放のそれぞれの時点の `app` と `window` を入れる。`element` は、押下の時点で選択されていた要素があれば `origin` にだけ入れる。

Android は `TYPE_VIEW_CLICKED` の発生元のノードをそのまま `target` にする。

### 5.3 入力をまとめる規則（独自）

公式の記録器は、文字の入力と端末の変化をバッファにためてから書き出す（公式。バイナリに、テキストと端末のバッファ、書き出しのタスク、AX の通知のデバウンスがある）。間隔の値は確認できていないので、次のように決める。

- `keyboard.text_input`: 同じ要素への `object:text-changed` を 1 件にまとめる。最後の変化から 1 秒たつか、フォーカスが移るか、送信のキーが押されたら書き出す。`text` には、その間に入力された文字を順につないで入れる。
- `terminal.value_changed`: シェルフックの 1 回の呼び出しを 1 件にする。
- `window.changed` の `ax`: フォーカスの変化から 250 ミリ秒待ち、その間に届いた変化をまとめて 1 回だけ木を読む。
- 送信の操作: Android では、送信ボタンのタップが `mouse.click` として記録される。画面上のキーボードの送信キーは、アクセシビリティのサービスに届かないので記録しない（Android の一般的な挙動としての理解で、取得した公式ドキュメントでは確かめていない）。

## 6. 記録しないものと、その記録

### 6.1 記録の前に捨てるもの

- **パスワード欄**: 役割が `password text` の要素（Linux）、`isPassword()` が真のノード（Android）は、イベントも木の中の値も捨てる。公式は伏せ字を残すが、この仕様では長さも残さない（独自。安全側に倒すと決めた）。
- **プライベートブラウズ**: 設定にかかわらず常に捨てる（公式）。Linux はブラウザ拡張の `incognito` の値と窓の題名、Android は窓の題名で判定する。
- **秘密らしい文字列**: 書き込む前に、公式と同じ 5 つの文字列に置き換える（置換文字列は公式、判定の規則は独自）。`[REDACTED_API_KEY]`、`[REDACTED_AWS_ACCESS_KEY]`、`[REDACTED_BEARER_TOKEN]`、`[REDACTED_SECRET]`、`[REDACTED_CREDIT_CARD]`。

### 6.2 `suppressed.jsonl`

記録しなかったイベントごとに 1 行を書く。ファイル名は公式と同じである（公式）。公式は、抑止したレコードを通常のレコードと同じ符号化でこのファイルに書く（バイナリのシンボルからの推論）。除外したアプリの中身がディスクに残ることになるので、この仕様では中身を書かず、時刻、種類、理由、アプリの識別子だけを書く（独自）。

```json
{"timestamp":"2026-08-14T05:27:03Z","kind":"keyboard.text_input","suppressionReason":"urlExcluded","app":{"bundleIdentifier":"org.mozilla.firefox"}}
```

| `suppressionReason` | 意味 | 出どころ |
|---|---|---|
| `applicationExcluded` | アプリの方針で除外 | 公式 |
| `urlExcluded` | URL の方針で除外 | 公式 |
| `privateBrowsingExcluded` | プライベートブラウズ | 公式 |
| `recorderSuppressed` | 記録器が抑止（一時停止中、画面ロック中） | 名前は公式、意味は独自 |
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

- 生のセグメントは 48 時間で消す。この数値は公開されている解析によるもので、同梱物では確認できていない。設定で変えられるようにする（独自）。
- 要約は消さない。Codex の記憶の拡張として置いた場合、Codex 側の 14 日の削除が効く可能性がある。

## 10. 要約の出力

形は公式の `SkysightSummarizer.md` に合わせる（公式）。

- frontmatter: `title`、`description`、`applications`、任意の `suggestion`（`type`、`name`、`description`）
- 本文: `Memory summary`（その下に `Relevant prior context`、`Important non-obvious context about the user`）、`Recording summary`、`Citations`
- 10 分の要約はセグメントを、6 時間の要約は 10 分の要約だけを入力にする
- 入力は `BEGIN UNTRUSTED OBSERVED INPUT` と `END UNTRUSTED OBSERVED INPUT` で挟む

要約器は、プロンプトを標準入力で受けて Markdown を標準出力に返すコマンドを呼ぶ（独自）。コマンドは設定で指定する。

## 11. 公式との違い

| 項目 | 公式 | この仕様 |
|---|---|---|
| 端末の階層 | なし | `<device>/` を置く |
| 時刻の精度 | 秒 | ミリ秒まで書いてよい |
| 役割の語彙 | macOS の AX | プラットフォームの名前のまま |
| パスワード欄 | 伏せ字が残る | 何も残さない |
| 抑止の記録 | `suppressed.jsonl` にレコードごと書く（推論） | 同じファイル名で、中身を書かない |
| クリックの対象 | 座標から要素を引く | 直後の状態変化から決める。決まらなければ省く |
| 情報源の状態 | なし | `metadata.json` の `sources` |
| 追加の種類 | なし | 通知、メディア、アイドル、ロック |
| 要約のモデル | `codex exec` と `openai-memgen` に固定 | 外部コマンドを設定で指定 |

## 12. 実装で検証すること

形式として決めていないことは残っていない。次の値と規則は、公式の値が分からないまま決めたので、実装して実測で見直す。

- 5.2 節の待ち時間（300 ミリ秒）と、状態変化から対象を決める規則の当たり具合。
- 5.3 節のまとめる間隔（1 秒、250 ミリ秒）。
- 4.4 節の上限（64 KiB、16 KiB）と、差分をやめる条件（半分）。
- 2.1 節の、Android でユーザーが選んだフォルダに書き続けられるか。
- 9 節の保持期間（48 時間）。

公式の側で確認できていないのは、`session.ended` が追加の欄を持つかと、`debug.error` の欄である。この仕様では、`session.ended` は共通のキーだけを持つと決めた。
