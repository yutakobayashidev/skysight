# skysight

Linux と Android での活動を観測し、エージェントが参照できる記憶に変換する仕組みのサーベイと設計のためのリポジトリ。
対象プラットフォームは Linux と Android で、macOS と Windows は対象外とする。

## スコープ

次の 4 つの中間にあたるものを作る前提で、既存の実装と資料を調べる。

- ChatGPT Computer History（内部コードネーム Skysight）
- [ymotongpoo/activitylog](https://github.com/ymotongpoo/activitylog)
- [ActivityWatch](https://github.com/ActivityWatch/activitywatch)
- [ilysenko/codex-desktop-linux](https://github.com/ilysenko/codex-desktop-linux) の `chronicle-skysight`

観測経路の参考として、dotnix で常駐させている [nakasyou/wayluse](https://github.com/nakasyou/wayluse) も対象に含める。

## ディレクトリ

- `incoming/` — サーベイ対象の資料の写し。取得時点のコミットは `incoming/REVISIONS.tsv`、URL は `incoming/references.bib`
  - 写しそのものは公開しない。追跡するのは `REVISIONS.tsv` と `references.bib` だけである。要約に出てくる `incoming/...` のパスは、この 2 つから元の資料をたどれる
- `topics/{topic}/` — 資料ごとの要約と、トピック全体をまとめた `overview.md`
- `spec/` — 作るものの仕様（草案）
  - `segment-format.md` — 収集器が書き出して要約器が読む、操作のイベントの形式
  - `span-format.md` — イベントから導出して長期に残す、区間の形式

## ライセンス

TBD（未定）。
