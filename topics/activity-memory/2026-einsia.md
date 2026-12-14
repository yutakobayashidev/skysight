# OpenChronicle: Open-source, local-first memory for any tool-capable LLM agent

GitHub リポジトリ（MIT）、2026

https://github.com/Einsia/OpenChronicle

- Einsia（コントリビューターは Qianli Ren、Bowen Wang ほか）

対象は rev `bad3a1e8` の `README.md` と `docs/` の 8 本（`architecture`、`capture`、`config`、`mcp`、`memory-format`、`timeline`、`writer`、`troubleshooting` の一部）である。
ソースは、プロンプト 4 本（`classifier.md`、`timeline_block.md`、`session_reduce.md`、`compact.md`）を通読し、`schema.md` は冒頭と語の検索だけにとどめた。Swift 製の `mac-ax-watcher.swift`（約 650 行）は、通知の購読、クリックとキー入力の取得、伏せ字の処理を読んだ。Python は `capture/event_dispatcher.py` のイベントの振り分けと、`writer/classifier.py` の書き込み先の検査を読んだ。`mac-ax-helper.swift`（AX ツリーの取得）、`docs/session.md`、テストは読んでいない。実機では動かしていない。

## どんなもの？

- macOS の画面とアプリの文脈を集め、エージェントが読める Markdown の記憶に変える常駐デーモン。Python 製で、v0.1.0、「macOS only · early alpha」と README に書かれている。
- OpenAI の Chronicle の「オープンな代替」を名乗る。収集はアクセシビリティツリーを主とし、スクリーンショットは補助である。
- 記憶は `~/.openchronicle/memory/` の Markdown と、`~/.openchronicle/index.db` の SQLite（FTS5）に置く。エージェントはデーモン内の MCP サーバー（`127.0.0.1:8742/mcp`）から読む。
- LLM は LiteLLM 経由で、OpenAI、Anthropic、Ollama などを段階ごとに選べる。

## 先行研究と比べてどこがすごいの？

- Chronicle を「スクリーンショットと OCR が中心」と位置づけ、アクセシビリティツリーを主にした理由を、処理コストの低さ、編集中のテキストや URL やフォーカス要素が取れること、重複除去のしやすさで説明している。
- 一定間隔のスナップショットではなく、アクセシビリティの通知と操作で収集を起動する。codex-desktop-linux の 60 秒間隔とは起動の方式が違う。
- 要約の区切りを固定の時間窓ではなくセッションにしている。`overview.md` が「どの実装にもない」とした「区間の境界で要約を区切る設計」にあたる。
- 記憶を 3 層に分ける。1 分単位の正規化（原文を保つ）、セッション単位の要約、対象ごとの永続的な事実である。Computer History の 10 分と 6 時間の 2 段とは、層の分け方が時間幅ではなく役割になっている点が違う。

## 技術や手法の"キモ"はどこにある？

- **収集のトリガーは 2 系統ある（Swift のソースで確認）**:
  - AX 通知: 起動中の通常アプリごとに `AXObserver` を作り、アプリ要素に `kAXFocusedWindowChangedNotification`、`kAXTitleChangedNotification`、`kAXApplicationActivatedNotification`、`kAXValueChangedNotification` の 4 つを登録する
  - 操作: 読み取り専用の `CGEventTap` でマウスの押下とキーの押下を受ける。クリックは、その座標の AX 要素を引いて `UserMouseClick` を出す。キーは内容を保存せず、5 秒の休止（連続入力なら 60 秒）で、フォーカス要素の `AXValue` を読んで `UserTextInput` を 1 件出す。IME の確定後の文字列が取れる、とコメントにある。Command か Control を伴うキーは無視する
- **操作の中身は収集のきっかけにしか使われない**: ウォッチャーは標準出力に JSONL を流す。Python 側は、ウィンドウのフォーカス、アプリのアクティブ化、クリック、入力で即時に収集し、値の変更は 3 秒のデバウンスにかけ、タイトルの変更は捨てる。このとき、イベントの種別、バンドル ID、ウィンドウタイトルだけを引き継ぎ、クリックした要素や入力した文字列（`details`）は引き継がない。記録に残るのは、その後に取る状態のスナップショットである。通知がなくても 10 分ごとにハートビートで 1 回収集する。
- **間引き**: 同じ（イベント種別、アプリ、タイトル）は 1 秒、収集どうしは最低 2 秒、同じウィンドウのフォーカス以外のイベントは 5 秒でまとめる。そのうえで内容のフィンガープリント（バンドル ID、タイトル、フォーカス要素の値、可視テキスト、URL）が直前と同じなら書き込まず、セッションの判定にも渡さない。
- **1 回の収集の中身**: 前面ウィンドウの AX ツリー（深さ 100 まで）、`focused_element`（役割、タイトル、値、編集可能か）、`visible_text`（ツリーを Markdown にしたもの、約 1 万字まで）、`url`（可視テキストから正規表現で抽出）、ウィンドウのメタデータ、スクリーンショット。これを 1 件 1 ファイルの JSON として `capture-buffer/` に書く。Electron アプリは内容が 20〜60 層の下にあるため、深さの既定値を 100 にしたと `capture.md` にある。
- **タイムライン（1 分）のプロンプト**: 「要約ではなく正規化」と明記し、ユーザーが入力したテキスト、URL、タイトル、ファイルパス、固有名詞を逐語で残させる。別々の会話やタブに出た人名と話題を混ぜない規則と、検索欄への入力をチャットへの参加と書かない規則がある。失敗時はアプリ名の集計による記録に落とす。
- **セッションの切り方**: 5 分間イベントがなければ切る。無関係な 1 つのアプリに 3 分とどまれば切る。2 時間で強制的に切る。
- **セッション要約（S2 reducer）のプロンプト**: セッション中は 5 分ごとに途中経過を、終了時に最終版を `event-YYYY-MM-DD.md` に追記する。出力は `summary` と時刻範囲つきの `sub_tasks` である。引用された入力文は逐語で引き継ぐ。繰り返しが観察できたときだけ、`Observed regularity:` で始まる 1 文を `summary` に足す。classifier は書かれていない主張を作れないので、習慣の候補はここで明示させる設計である。
- **永続的な事実（classifier）に書くもの**: 30 分ごととセッション終了時に、ツール呼び出しのループ（最大 12 回）で動く。書く対象は、`user-`（好み、習慣、肩書きや居住地の変化）、`project-`（技術選定や設計上の決定）、`topic-`（複数のセッションで繰り返し現れる知識領域）、`tool-`、`person-`（役割、所属、関係）、`org-` の、3 日後にも成り立つ事実。1 件は 1〜3 文で、タグを 1〜3 個付ける。
- **classifier が書かないもの**: 「Cursor を 2 時間使った」のような活動そのもの、1 回きりの出来事や予定、入力から裏づけられない推測、固有名詞を「〜への関心」に言い換えただけのもの。既定は「何も書かない」である。1 回しか見ていない振る舞いは、過去の記憶を検索して別のセッションに 2 件以上あれば書き、0 件なら書かない。`event-*.md` への書き込みはプロンプトで禁じ、コードでも拒否する。
- **更新は取り消し線**: 事実が変わったときは古いエントリを取り消し線にし、新しいエントリを追記する。圧縮（compact）でも取り消し線のエントリは消さない。
- **MCP のツールはすべて読み取り専用**: 圧縮された記憶を読むツールと、生の収集を読むツールの 2 層である。記憶への書き込みはデーモン側だけが行う。

## どうやって有効だと検証した？

- 評価実験はない。`tests/` に 15 本のテストがある（一覧で確認、中身は読んでいない）。
- `capture.md` は、既定値で 1 日あたり数百件の収集になり、バッファは数百 MB に収まるとしている。測定条件は書かれていない。

## 議論はあるか？

- **観測内容を信頼できない入力として扱う規則はない**: 通読したプロンプト 4 本と、語を検索した `schema.md` のどれにも、画面上の文字列を指示として扱わない規則や、それに近い語（untrusted、instruction、inject）は見つからなかった。プロンプトにあるのは、誤った帰属と作り話を防ぐ規則（anti-hallucination）だけである。Computer History と codex-desktop-linux の要約プロンプトにはこの規則がある。
- **秘密情報を書かない規則もない**: プロンプトには secret、credential、password にあたる語がない。タイムラインは入力したテキストを逐語で残すので、パスワード欄以外に打ち込んだトークンなどは、そのまま記憶まで引き継がれうる（推論）。伏せ字はウォッチャーとヘルパーにだけあり、役割が `AXTextField` で副役割が `AXSecureTextField` の要素の値を `[REDACTED]` に置き換え、その欄にフォーカスがある間はウィンドウタイトルも伏せる。
- **アプリや URL の除外がない**: 除外リストの PR #4 はマージされずに閉じられ、PR #30 と Issue #27 は open である。ウォッチャーのコメントは「バンドル単位の除外は Python の `MemoryPrivacyFilter` が行う」と書いているが、`src/` と `docs/` を検索してもその名前は見つからなかった。現状の制御は、全体の一時停止（`openchronicle pause`）と上の伏せ字である。
- **AX 通知と AT-SPI2 のシグナルの対応（以下は推論で、実装も実機の確認もない）**:

  | macOS（OpenChronicle が使うもの） | AT-SPI2 の候補 | 対応の程度 |
  |---|---|---|
  | `AXFocusedWindowChanged` | `Window:Activate` | ほぼ対応する |
  | `AXApplicationActivated` | 直接のシグナルはない。`Window:Activate` の送り主が変わったことから導く | 導出が要る |
  | `AXValueChanged` | `Object:TextChanged`（テキスト）、`Object:PropertyChange:accessible-value`（数値） | 2 つに分かれる |
  | `AXTitleChanged` | `Object:PropertyChange:accessible-name` | OpenChronicle 自身が捨てている |
  | フォーカス要素の読み出し | `Object:StateChanged:focused` の送り主を覚えておく | 問い合わせではなく追跡になる |
  | `CGEventTap`（クリック、キー） | なし。at-spi2-core の文書は Wayland でキーとマウスのフックが動かないとしている | evdev か、`TextChanged` での代用が要る |

  macOS はアプリ要素に 1 回登録すれば配下の通知が届くが、AT-SPI2 はバス全体への購読で、届くかどうかはアプリのツールキットによる。5 秒の休止で値を読む方式は、`TextChanged` をきっかけにすれば移せると考えられる。
- **Linux では動かない**: インストーラーは macOS 以外でエラーを出す。「Any Linux support?」という Issue #26 は 2026 年 4 月から open のままで、返信がない。Windows UI Automation 対応（PR #16、#21）と Android の ADB による MCP サーバー（PR #17）も、マージされずに閉じられている。
- **保持期間は収集バッファにだけある**: JSON は 7 日で削除、スクリーンショットは 24 時間で JSON から取り除く。全体が 2 GB を超えたら古いものから消す。Markdown の記憶に期限はなく、30 日触れられないファイルは一覧から隠れるだけである。
- **スクリーンショットは保存するが使っていない**: どの LLM の段階にも渡さず、将来の視覚モデルとデバッグのために残すと書かれている。サイズは各収集の約 77% を占める。
- **1 分ごとに LLM を呼ぶ**: 活動がある間、タイムラインの段階が毎分動く。ローカルモデルで足りるかは、ツール呼び出しと JSON モードに対応したモデルが要るという条件つきで書かれている。
- **開発が止まっている可能性がある**: スターは 2,788 だが、最終 push は 2026-05-09 で、リポジトリの作成（2026-04-21）から 3 週間弱しか活動していない（2026-12-14 時点）。

## 次に読むべき論文はあるか？

1. Einsia (2026). [OpenChronicle: Capture](https://github.com/Einsia/OpenChronicle/blob/main/docs/capture.md). GitHub.
   - 間引きの閾値、内容による重複除去、収集 JSON の形。写しは `incoming/openchronicle/docs/capture.md`。
2. Einsia (2026). [prompts/classifier.md](https://github.com/Einsia/OpenChronicle/blob/main/src/openchronicle/prompts/classifier.md). GitHub.
   - 永続的な事実に書くものと書かないものの基準。信頼できない入力と秘密情報の規則を足せば、そのまま下敷きにできる。写しは `incoming/openchronicle/src/openchronicle/prompts/`。
3. Einsia (2026). [resources/mac-ax-watcher.swift](https://github.com/Einsia/OpenChronicle/blob/main/resources/mac-ax-watcher.swift). GitHub.
   - 通知の購読と、キー入力を保存せずに確定後の値を読む方式。写しは `incoming/openchronicle/resources/`。
4. OpenAI (2026). [Computer History](https://learn.chatgpt.com/docs/customization/computer-history). ChatGPT + Codex user docs.
   - 固定の時間窓で要約する側。要約は `2026-openai.md`。
5. nakasyou. [wayluse](https://github.com/nakasyou/wayluse). GitHub.
   - `mac-ax-watcher` にあたる部分を Linux で作る場合の土台の候補。
