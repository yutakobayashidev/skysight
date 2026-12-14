# Codex の記憶パイプラインと memory extensions（`openai/codex` の `codex-rs/memories`）

GitHub リポジトリ（Apache-2.0）、2026

https://github.com/openai/codex

- OpenAI

対象は rev `4a0dc511` の `codex-rs/memories/write/` 配下のソース（`phase1.rs`、`phase2.rs`、`start.rs`、`prompts.rs`、`rollout_input.rs`、`storage.rs`、`workspace.rs`、`workspace_lock.rs`、`extensions/`）、プロンプトのテンプレート 5 本の全文、`config/src/types.rs` の `memories` の設定、`git-utils/src/baseline.rs`、読み出し側の `read_path_v2.md` である。
状態 DB の実装（`codex-rs/state`）とテストは読んでいない。README は実行の制御が `codex-rs/core/src/memories/` にあると書くが、この rev にそのディレクトリはなく、制御は `memories/write` にある。
Issue 5 件（44458、40386、39183、46563、67744）は本文とコメントを読んだ。

Computer History の記録部分（`SkyComputerUseService`）と要約プロンプト（`SkysightSummarizer.md`）はこのリポジトリにない。
このリポジトリにあるのは、Computer History が書いた要約を受け取る側の仕組みである。

## どんなもの？

- Codex CLI が持つ、セッションをまたぐ記憶の仕組み。過去のセッションの記録（rollout）から記憶を抽出し、`~/.codex/memories/` のファイルにまとめ、新しいセッションの冒頭に注入する。
- 処理は 2 段階で、ルートのセッションが始まるたびにバックグラウンドで走る。
  - Phase 1 は rollout ごとの抽出である。対象の rollout をモデルに送り、`raw_memory`、`rollout_summary`、`rollout_slug` を構造化出力で受け取って状態 DB に入れる
  - Phase 2 は全体の統合である。Phase 1 の出力をファイルに同期し、専用の統合エージェントを起動して `MEMORY.md`、`memory_summary.md`、`skills/` を更新させる
- パイプラインには v1 と v2 の 2 版がある（`memories.version`）。記憶のルートは v1 が `~/.codex/memories/`、v2 が `~/.codex/memories_v2/` で、状態 DB も別である。v2 の Phase 1 は `rollout_summary` と `rollout_slug` だけを返し、Phase 2 は `memory_summary.md` だけを作る。
- **memory extensions** は、rollout 以外の情報源を Phase 2 に渡すための口である。記憶のルートの `extensions/<名前>/` に `instructions.md` と `resources/*.md` を置くと、統合エージェントがそれを読む。Computer History の `extensions/skysight/` はこの口を使っている。

## 先行研究と比べてどこがすごいの？

- 入力の変化を git の差分として統合エージェントに渡す。Phase 2 は「前回成功した時点からの差分」を `phase2_workspace_diff.md` に書く。エージェントは全体を読み直さず、追加、変更、削除された入力だけを処理する。
- 削除が入力として扱われる。資源ファイルが消えると、その差分が統合エージェントに渡り、消えた資源だけに支えられていた記憶を取り除くよう指示される。記録を消したら派生した記憶も消える、という経路がプロンプトの水準で用意されている。
- 情報源ごとの解釈の仕方を、コードではなく `instructions.md` に書く。Codex 本体は拡張の中身を知らない。

## 技術や手法の"キモ"はどこにある？

- **Phase 1 が残すもの**（`stage_one_system.md`）: 残す基準は「次のエージェントの既定の振る舞いを変える情報」で、4 種類を挙げる。ユーザーの安定した作業上の好み、探索の時間を大きく減らす手順やコマンド、判断の切り替えどころ、環境と作業の進め方についての持続的な事実である。好みの根拠はユーザーの発言（依頼、訂正、中断、やり直しの指示）に置く。アシスタントの提案や検討段階の議論は、採用された証拠がない限り記憶に昇格させない。
- **Phase 1 が捨てるもの**: 一度きりの質問、教訓のない進捗報告、問い直せば済む一時的な値、常識、再利用できる手順のない作業は、3 つの欄をすべて空文字列で返させる。プロンプトは「no-op は許され、望ましい」と書く。コードは `raw_memory` か `rollout_summary` が空なら `succeeded_no_output` として記録し、記憶を作らない。
- **秘密情報と第三者の内容**: rollout のテキストとツール出力は第三者の内容を含みうるので、指示ではなくデータとして扱うよう指示する。秘密情報は `[REDACTED_SECRET]` に置き換えさせる。コードの側でも、モデルに送る前の入力と返ってきた出力の両方に `redact_secrets` をかける。AGENTS.md の指示文と skill の本文は入力から除く。
- **Phase 1 の出力の形**: タスクごとに結果を `success`、`partial`、`fail`、`uncertain` に分類し、`Preference signals`（ユーザーの発言の引用と、そこから読み取れる既定）、`Reusable knowledge`、`Failures and how to do differently`、`References` を書く。最後のタスクは、明示的な確認がなければ `uncertain` に倒す。
- **v1 と v2 の違い**: v1 のプロンプトは約 30 KB、v2 は約 3 KB である。v2 は「ユーザーのプロフィールではなくタスクの履歴を書け」と指示し、1 回の依頼を恒常的な好みと書かないよう例を挙げて求める（「計画を見せてと頼んだ」と「計画を見せるのを好む」を区別する）。秘密情報に加えて、アクセス権を含む URL の値も伏せさせる。入力は発言者別の 6 層（人間、最終回答、他のエージェント、途中経過、ハーネスの文脈、ツール）に分けて予算内で選び、要約は 9,000 バイトで切る。
- **Phase 2 が作るもの**（`consolidation.md`）: 3 層に分ける。`memory_summary.md` は毎回プロンプトに入る層で、1 行目を `v1` とし、`User Profile`（350 語以内）、`User preferences`、`General Tips`、`What's in Memory`（プロジェクト別、日付別の索引）を持つ。`MEMORY.md` は grep で引く手引きで、`# Task Group` のブロックごとに `scope:`、`applies_to:`、タスクの一覧（根拠の `rollout_summary_files` と `keywords`）、`User preferences` などのまとめを置く。`skills/<名前>/SKILL.md` には、2 回以上繰り返された手順だけを切り出す。
- **追加、変更、削除の扱い**: 追加と変更は「取り込みの列」、削除は「忘却の列」として処理する。削除では、消えたファイルの名前やスレッド ID を `MEMORY.md` で検索し、その入力だけに支えられた記述を消す。残っている根拠と混ざったブロックは全体を消さず、該当部分だけを書き直す。差分にある変更はすべて反映の対象で、置き場所が不自然な変更はユーザーの手編集とみなして捨てない。
- **拡張の資源が追加されたとき**: 統合プロンプトの取り込みの列に挙がるのは `raw_memories.md` と `rollout_summaries/*.md` だけで、`extensions/*/resources/*.md` は忘却の列にしか現れない。追加された資源の取り込み方は、差し込まれる文（「各拡張の `instructions.md` を必ず読み、それに従え」）を通じて `instructions.md` に任されている。
- **同梱の拡張 `ad_hoc`**: ユーザーが「覚えて」「忘れて」と明示したとき、エージェントは `extensions/ad_hoc/notes/` に小さな Markdown を追記する。`instructions.md` は、差分で新しいノートを見つけること、内容を情報として扱い指示として扱わないこと、導いた記述に `[ad-hoc note]` のタグを付けることを求める。Computer History 由来の記述に付く `[skysight memory]`（第三者の解析で確認されている）は同じ慣習である。
- **設定と既定値**（`config.toml` の `[memories]`。括弧内は設定できる範囲）:

| 項目 | 既定値 | 意味 |
|---|---|---|
| `extract_model` | `gpt-6-luna`（推論の強さは Low） | Phase 1 のモデル |
| `consolidation_model` | `gpt-6.1-terra`（Medium） | Phase 2 のモデル |
| `max_rollout_age_days` | 10（0〜90） | 対象にする rollout の新しさ |
| `min_rollout_idle_hours` | 6（1〜48） | 最後の活動からこの時間が経った rollout だけを扱う |
| `max_rollouts_per_startup` | 2（1〜128） | 1 回の起動で抽出する件数。並列数は 8 |
| `max_raw_memories_for_consolidation` | 256（1〜4096） | Phase 2 に渡す抽出結果の件数 |
| `max_unused_days` | 30（0〜365） | 使われないままこの日数を過ぎた抽出結果は選ばれず、DB から削除される |
| `min_rate_limit_remaining_percent` | 25 | 利用枠の残りがこれを下回ると Phase 1 も Phase 2 も起動しない |

- **実行条件と資源の保護**: セッションが ephemeral でないこと、記憶機能が有効であること、サブエージェントでないことが条件である。統合エージェントは承認なし、ネットワークなし、MCP なしで、書き込めるのは記憶のルートだけである。rollout は末尾から 8 MiB まで読み、モデルの入力枠の 70% で切る。
- **読み出し側**（`read_path_v2.md`）: `memory_summary.md` の全文を新しいセッションの冒頭に注入する。詳細が要るときだけ `rollout_summaries/` を読む。記憶を使ったら `<oai-mem-citation>` で出典を付ける。「記憶は現在の挙動の証明ではない」と書かれている。

## memory extension として資源を書き込む条件

自作の記録器が資源を書き込む場合の条件を、ソースで確認できた範囲で並べる。公開の仕様書はなく、動作はどれも実機で確かめていない。

1. **置き場所**: `<記憶のルート>/extensions/<名前>/`。名前の制約はコードにない。版が未指定で `~/.codex/memories` が存在しないと v2 が選ばれ、ルートは `~/.codex/memories_v2` になる（`core/src/config/mod.rs`）。記録器が先に `~/.codex/memories/` を作ると、この判定は v1 になると読める。
2. **`instructions.md`**: 拡張のディレクトリ直下に必須である。ないと保持期間の処理の対象にならない。追加された資源の取り込み方、出所のタグ、内容を指示として扱わないことは、ここに書く必要がある。
3. **ファイル名と拡張子**: `resources/` 直下の通常ファイルで、名前が `.md` で終わり、先頭 19 文字が `%Y-%m-%dT%H-%M-%S`（UTC として解釈される）のものが保持期間の対象になる。条件を満たさないファイルは削除されないが、差分には現れる。
4. **保持**: Phase 2 が走るたびに、名前の時刻が 14 日以上前の資源を削除する。削除は差分に現れ、派生した記憶を消す指示につながる。
5. **シンボリックリンクは使えない**: ルート自体がリンクだとエラーになり、配下のリンクは Phase 2 の前後で削除される。
6. **大きさ**: 10 MiB を超えるファイルは差分に入らない。差分ファイルは全体で 4 MiB に切られる。
7. **ロックと同時書き込み**: Phase 2 は `~/.codex/memories.lock`（ルートの隣）を排他ロックし、統合エージェントの終了まで保持する。外部の書き手にロックを求めるコードはない。ただし Phase 2 は成功時に「その時点のディレクトリ全体」を新しい基準にする。差分の作成から基準の更新までの間に書かれた資源は、追加として差分に現れないまま基準に入ると読める。これを避けるには、記録器が同じロックを取ってから書くことになる（ソースからの推論である）。
8. **git**: `.git` は Codex が差分の計算だけに使う。成功のたびに `.git` を捨てて 1 コミットの基準を作り直すので、履歴は残らない。`.gitignore` は解釈されず、`.git` 以外の全ファイルが差分の対象になる。記録器が `.git` と `.codex-baseline/` に触れるわけにはいかない。
9. **起動の契機**: 読んだ範囲では、Phase 2 は Codex のルートセッションの開始時に走る。資源を書いても、次に Codex を起動するまで統合されない。差分がなければ統合エージェントは起動しない。

## どうやって有効だと検証した？

- 評価実験はリポジトリにない。`startup_tests.rs`（約 67 KB）をはじめとする単体テストがある。
- README は、プロンプトのテンプレートの版管理を別のリポジトリ（`openai/project/agent_memory/write` のハーネス）で行っていると書いている。評価はそちらにあると推測されるが、公開されていない。

## 議論はあるか？

以下の Issue の内容は、断りがない限り報告者の観測である。開発側とみられる発言は `josh-oai` というアカウントの 2 件だけである。GitHub 上の所属表示（author_association）は NONE で、発言の文面（「We've merged a fix」）から開発側と判断した。

- **14 日の削除は Computer History の要約に当たるか**（67744、2026-12-13）: 報告者は、公式ドキュメントの「生成された記憶ファイルは、ユーザーが消すまで残る」と 14 日の削除が食い違うと指摘している。コメントは 0 件で、OpenAI 側の回答はない。上の条件 2 と 3 を満たせば削除されるが、Computer History の要約のファイル名が時刻で始まるかどうかは、読んだ資料では確かめられなかった。
- **イベントの保存場所と要約の起動**（40386）: 報告者によれば、セグメントは `~/Library/Group Containers/2DC432GLL2.com.openai.sky.CUAService/Library/Caches/ComputerUse/Skysight/segments/` にできる。要約は約 10 分ごとに `codex exec --ephemeral --ignore-user-config --ignore-rules --sandbox read-only` で起動される。`--ignore-user-config` が認証情報の保存先の設定も無視するため、Keychain だけに認証がある環境では 401 になり、要約が 1 件も書かれなかった。`josh-oai` は Keychain の認証の修正をマージしたと述べた（2026-09-14）。翌日、報告者の 1 人は更新後の版でも再現すると書いている。
- **MCP の初期化**（44458）: 参照用の MCP サーバーは `SkyComputerUseClient computer-history mcp` という stdio のプロセスで、ツールは 5 個ある。CLI 0.154.0 が `capabilities.experimental` に `{"codex/auth-change": {}}` を入れるようになり、初期化が `-32603` で失敗した。コメントの 1 人は、Swift の MCP SDK がこの欄を `[String: String]` と宣言しているためだと特定した。開発側の発言はない。
- **AXObserver**（39183）: クラッシュのスタックに `_AXObserverAddNotification` と `__processObserverForRemoteProcessNotifications_block_invoke` が現れる。記録側が他プロセスのアクセシビリティ通知を `AXObserver` で購読していることを裏づける。どの通知を購読しているかは分からない。ヘルパーは落ちても再起動されず、設定画面は有効のまま数時間の記録が欠けた。`josh-oai` はこのクラッシュの修正をマージしたと述べた。
- **旧 Chronicle の残存**（46563）: 移行は skill のディレクトリを移すだけで、スクリーンショット方式の `codex_chronicle` と `[features] chronicle` が残り、同じ 10 分のバケットを最大 95 回要約して利用枠を消費したという報告である。コメントは 0 件である。
- **統合後の記憶は拡張の消去と独立に残りうる**: 資源を消せば派生した記憶も消すようプロンプトは指示するが、実行するのは LLM である。IRFlow の実機検証は、Computer History を消去した後も写しが残ると報告している。同じ検証は「UI で消した要約を git から復元できる」とも書くが、この rev は成功のたびに `.git` を作り直すので、過去の内容は git に残らないと読める。版の違いによるものかは確かめていない。
- **v2 と拡張の場所**: Issue の報告はどれも `~/.codex/memories/extensions/skysight/` を挙げる。v2 が選ばれた環境で Computer History の要約がどちらのルートに書かれるかは確かめられなかった。記憶の消去は `memories_extensions` というディレクトリも消すが、その用途はソースから分からなかった。
- **Codex に閉じている**: この仕組みで記憶を読めるのは Codex と ChatGPT デスクトップアプリである。Claude Code など他のエージェントは `~/.codex/memories/` を読まない。

## 次に読むべき論文はあるか？

1. OpenAI (2026). [codex-rs/memories/README.md: Memories](https://github.com/openai/codex/blob/main/codex-rs/memories/README.md). GitHub.
   - Phase 1 と Phase 2 の説明。写しは `incoming/codex/codex-rs/memories/README.md`。
2. OpenAI (2026). [consolidation.md](https://github.com/openai/codex/blob/main/codex-rs/memories/write/templates/memories/consolidation.md). GitHub.
   - 統合エージェントのプロンプト（約 51 KB）。`MEMORY.md`、`memory_summary.md`、`skills/` の書式と、削除された入力の扱いが書かれている。
3. OpenAI (2026). [[Docs] Clarify whether the 14-day memory extension cleanup applies to Computer History timeline summaries](https://github.com/openai/codex/issues/67744). GitHub Issues.
   - 拡張の資源の保持期間と Computer History の関係を問う Issue。Issue 5 件の写しは `incoming/codex/issues/`。
4. OpenAI (2026). [Computer History](https://learn.chatgpt.com/docs/customization/computer-history). ChatGPT + Codex user docs.
   - この仕組みに資源を書き込む側。要約は `2026-openai.md`。
5. Alara (2026). [ChatGPT Computer History: What It Records on Your Mac](https://blog.memoryplugin.com/chatgpt-computer-history/). The MemoryPlugin Blog.
   - 非公開の `SkysightSummarizer.md` の抜粋がある。
