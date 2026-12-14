# Computer History（ChatGPT desktop app for macOS、内部コードネーム Skysight）

OpenAI 公式ドキュメントと第三者による解析、2026

https://learn.chatgpt.com/docs/customization/computer-history

- OpenAI（公式ドキュメント）
- Alara（MemoryPlugin。ChatGPT.app 26.1007.30912 のバンドル解析）
- r3nzsec（IRFlow Timeline。実機キャプチャ約 9,000 イベントとの突き合わせ）
- missuo（wisp。Computer Use 側の IPC 解析）

この要約は 1 本の論文ではなく、公式ドキュメント 1 本と第三者の解析 3 本をまとめたものである。
各記述の根拠は「公式」「バンドル解析」「実機検証」「IPC 解析」と書き分ける。
第三者の解析は macOS 版に対するもので、OpenAI が仕様として保証した内容ではない。

## どんなもの？

- ユーザーの操作を「操作イベントの列」として記録し、定期的に LLM で要約して、ローカルの Markdown ファイル（記憶）に変換する機能。ChatGPT と Codex がその記憶を参照する（公式）。
- 解こうとしている問題は、チャットの外でユーザーが何をしていたかをエージェントが知らないことである。公式は用途として、休憩前の作業の再開、今朝見ていた文書の特定、繰り返し作業からの skill や automation の提案を挙げている。
- 対象は macOS の ChatGPT デスクトップアプリで、Pro、Business、Enterprise に限られる。デフォルトはオフで、Memories が有効であることを要する（公式）。ChatGPT デスクトップアプリには公式の Linux 版があるが、Computer History は macOS に限定されている（Linux 版の `app.asar` で確認。`notes-oai-sky.md`）。
- 処理は 5 段階に分かれる（公式とバンドル解析）。
  1. 収集: クリック、入力、ショートカット、アプリ切り替えと、macOS のアクセシビリティ機能から得られるテキスト
  2. 一時保存: App Group コンテナ内の `segments/<時刻>/events.jsonl` と `metadata.json`。48 時間で削除
  3. 要約: 一時的な Codex セッションが 10 分単位の要約を作り、それを 6 時間単位にまとめる
  4. 保存: `~/.codex/memories/extensions/skysight/resources/` に Markdown を置く
  5. 参照: 同梱の `computer-history` プラグインがローカルの MCP サーバーを起動する

## 先行研究と比べてどこがすごいの？

- 前身の Chronicle はスクリーンショットを撮り、Screen Recording 権限を要した。Computer History は画像を履歴に含めず、操作イベントとアクセシビリティのテキストだけを使う。公式は「改名ではなく作り直したシステム」と説明している。
- ActivityWatch のような時間計測の系統が記録するのは「どのアプリが何秒前面にあったか」である。Computer History は「何をクリックし、何を入力し、何を選択したか」を、操作対象の UI 要素（role、ラベル）と一緒に記録する。
- 記録をそのままエージェントに渡さず、要約を挟んで Markdown にする。ユーザーはそのファイルを読み、編集し、1 件ずつ削除できる（公式）。
- OCR もデバイス上のモデルも使っていない。バンドル解析によれば、ネイティブのヘルパーは Vision も CoreML もリンクしていない。

## 技術や手法の"キモ"はどこにある？

- **イベントの種類**（実機検証）: `session.started`、`session.ended`、`window.changed`、`mouse.click`、`mouse.context_menu`、`mouse.drag`、`selection.changed`、`keyboard.text_input`、`keyboard.submit`、`keyboard.shortcut`、`terminal.value_changed` の 11 種。各イベントは前面アプリ、ウィンドウタイトル、URL、操作対象の要素、入力または選択された内容、`ax` ブロックを持ちうる。
- **アクセシビリティツリーは差分で記録される**（実機検証）: `ax` ブロックには全体のスナップショット（`fullTree`）と前回からの差分（`diffFromPrevious`）の 2 種類があり、差分が大半を占める。
- **セグメント**（実機検証）: 生イベントは UTC の 10 分固定のバケットに分かれる。閉じたバケットの `metadata.json` には `eventCount` と `suppressedEventCount` が入る。
- **要約は専用モデルではなく `codex exec`**（バンドル解析）: 固定のプロンプト `SkysightSummarizer.md`（約 240 行）を与え、ファイルの中身ではなくパスを渡す。エージェントが自分で生ファイルを読む。6 時間の要約は生イベントではなく、子にあたる 10 分の要約を読む。
- **プロンプトの大半は安全規則**（バンドル解析）: 観測内容を「信頼できない入力」として扱い、そこから派生した記述も信頼できないままとする。記憶は指示ではなく記述で書く（「Run x」ではなく「The user ran x」）。URL、Web ページの本文、秘密情報は落とす。1 回の観測を恒常的な好みに昇格させない。
- **出力の形**（バンドル解析）: frontmatter に `title`、ユーザー向けの二人称の `description`、bundle ID の配列 `applications`。本文は `Memory summary`（下位に `Relevant prior context` と `Important non-obvious context about the user`）、`Recording summary`、`Citations` の 3 見出し。
- **参照は埋め込み検索ではなくファイル読みと `rg`**（バンドル解析）: 広い質問には 6 時間の要約から読み、具体的な質問には生の JSONL を `rg` で検索する。
- **観測ルール**（バンドル解析）: アプリは bundle ID、サイトはドメイン単位で `observe` か `do_not_observe` を指定する。ブロックは許可に優先する。プライベートブラウジングは記録しない。
- **Computer Use と同じネイティブサービスに同居している**（バンドル解析と IPC 解析）: `SkyComputerUseService` が両方を担い、IPC には `Skysight{Start,Stop,Pause,Resume,Status,GetSettings,UpdateSettings,UpdateObservationPolicy,ClearHistory}` というリクエスト型がある。

## どうやって有効だと検証した？

公式ドキュメントに評価実験はない。検証と呼べるのは、IRFlow Timeline の作者が約 9,000 イベントの実機キャプチャで自分たちの以前の記述を確かめ直した結果である。

- **パスワードは記録されない**: パスワード欄がフォーカスを持つと macOS の Secure Input Mode が有効になり、記録側のイベントタップが遮断される。5,370 イベントのうち、Secure Input 中にテキストを持つ `keyboard.text_input` は 0 件だった。記録に残るのは「この時刻に、このアプリのこの欄でパスワードが入力された」という事実と、選択時の伏せ字の文字数である。
- **取得できるテキストの量は UI ツールキットで決まる**: Electron 製の Slack は 53,590 文字（チャンネルの本文を含む）を露出し、同じメッセージングアプリの Telegram は 144 文字だった。アプリの種類からは予測できない。
- **`EventId` は記録プロセスの再起動で 1 に戻る**: セッション ID はないので、連続性は 1 回の実行の中でしか判定できない。
- **統合された記憶は 48 時間で消えない**: 要約の一部は Codex の記憶統合によって `~/.codex/memories/` に `[skysight memory]` のタグ付きで写される。この写しは Computer History の履歴を消去しても残る。IRFlow は 2026 年 8 月の時点で、UI で消した要約を `~/.codex/memories/` の git から復元できたとも報告している。ただし `openai/codex` の rev `4a0dc511`（2026 年 12 月）は、統合が成功するたびに `.git` を作り直すので履歴が残らない（`2026-openai-codex.md`）。現在の版で復元できるかは確かめていない。

## 議論はあるか？

- **平文での保存**: 記憶ファイルは暗号化されず、同じ macOS ユーザーで動く他のプログラムから読める（公式が警告している）。
- **サーバーでの処理**: 要約のためにイベントファイルは OpenAI のサーバーで処理される。公式は、処理後は保持せず学習にも使わないと述べる。記憶が後のチャットで使われた場合は、そのチャットのデータ設定に従う。
- **プロンプトインジェクション**: 悪意のある Web ページの指示が履歴に入り、ChatGPT や Codex が従うおそれがある（公式）。要約プロンプトの安全規則はこの危険を下げるが、なくすわけではない。
- **要約は匿名ではない**: URL や本文は落ちるが、ファイルパス、Issue 番号、実行したコマンドは「ユーザーが Codex に貼る可能性がある情報」として意図的に残される（バンドル解析）。
- **「入力」の中身が未確定**: `keyboard.text_input` が生のキーストロークなのか、アクセシビリティが返すテキスト値なのかは、バンドルからは分からない。
- **他人との会話**: 公式は、相手の事前の同意がない限りコミュニケーション中はオフにするよう求めている。
- **トークン消費**: 要約はトークンを使う（公式）。量は書かれていない。
- **要約が 14 日で消える可能性**: Codex は memory extensions の資源のうち、ファイル名の先頭が `%Y-%m-%dT%H-%M-%S` の時刻で、14 日より古いものを削除する。codex-desktop-linux の移植版は資源のファイル名をこの形式と 4 文字の接尾辞で作っており、IRFlow が記録した公式のファイル名（`<ts>-<4char>-(10min|6h)-*.md`）と形が合う。公式の要約も削除の対象になると推測されるが、公式ドキュメントは「ユーザーが消すまで残る」と書いており、これを問う Issue 67744 には回答がない。
- **提供範囲の食い違い**: IRFlow の 2026 年 8 月の記事は EEA、スイス、英国で使えないと書き、現在の公式ドキュメントはこれらの地域で使えると書く。MemoryPlugin の記事は、提供開始時点では対象外だったと説明している。

## 次に読むべき論文はあるか？

1. Alara (2026). [ChatGPT Computer History: What It Records on Your Mac](https://blog.memoryplugin.com/chatgpt-computer-history/). The MemoryPlugin Blog.
   - 要約プロンプトの抜粋と、イベントと要約のサンプルがある。写しは `incoming/skysight/memoryplugin-teardown.md`。
2. r3nzsec (2026). [IRFlow Timeline 1.0.11 — Computer History, Verified Against the Artifact](https://github.com/r3nzsec/irflow-timeline/blob/main/docs/blog/v1.0.11-computer-history-verified.md). IRFlow Timeline.
   - 実機キャプチャと突き合わせて訂正した 4 点の記録。イベントの種類とファイルの場所は同リポジトリの `docs/dfir-tips/ai-apps/chatgpt-codex.md` にまとまっている。
3. missuo (2026). [wisp DESIGN.md](https://github.com/missuo/wisp/blob/main/DESIGN.md). GitHub.
   - Computer Use のネイティブサービスと IPC の解析。Skysight は同じサービスのリクエスト型として現れる。
4. ilysenko (2026). [Linux Chronicle / Skysight](https://github.com/ilysenko/codex-desktop-linux/blob/main/docs/linux-chronicle-skysight.md). GitHub.
   - Linux への移植。収集方式は前身の Chronicle に近い。要約は `2026-ilysenko.md`。
5. hankwangtw (2026). [chronicle-quota-check](https://github.com/hankwangtw/chronicle-quota-check). GitHub.
   - 要約処理による利用枠の消費を調べた診断スクリプト。今回は未読で、トークン消費の量を知りたいときの候補である。
