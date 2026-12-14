# 区間の仕様（草案 0.1）

`segment-format.md` のイベントは操作の時点を記録し、生データは 48 時間で消える。この仕様は、そこから導出して長期に残す「区間」の形式を定める。
区間は「いつからいつまで、何が前面にあったか、席にいたか」を表し、「何に何時間使ったか」に答えるために使う。

設計の根拠は、既存の実装の調査（`topics/activity-memory/notes-spans-activitywatch.md`、`notes-spans-other-implementations.md`）にある。各項目に、借りた元を括弧で示す。

## 1. 方針

1. 区間は、記録した端末が自分のイベントから導出する。ほかの端末の記録を待たないので、遅れて届く記録で作り直す必要がない。
2. 区間の終わりは、終わりを表すイベントから決める。タイムアウトで推定するのは、終わりのイベントが来なかったとき（異常終了）だけにする（Wakapi の「最後のハートビートの後は 0 秒」を避ける）。
3. 種類の違う区間は重なってよい。同じ種類の中では重ならない（Timewarrior の一本の時間軸を避け、ActivityWatch のバケットに倣う）。
4. 区間どうしの包含（離席を除く、ブラウザが前面の間だけ）は保存しない。読むときに時刻の重なりから求める（activitylog の固定した親子を避け、ActivityWatch に倣う）。
5. 分類（仕事、娯楽など）は保存しない。読むときに規則を当てる（ActivityWatch、arbtt）。
6. 「席を外していた」と「記録していなかった」を区別する（activitylog）。
7. 時点と区間を混ぜない。長さ 0 の区間は書かない（ActivityWatch の不具合を避ける）。

## 2. ディレクトリ

```
<root>/<device>/
  segments/…                 segment-format.md のとおり
  spans/
    <YYYY-MM>.jsonl          閉じた区間。追記のみ。開始の月で分ける
    open.json                開いたままの区間。30 秒ごとに書き直す
```

- 月をまたぐ区間は分割せず、開始の月のファイルに書く（Timewarrior）。
- 閉じた区間は、閉じた時点で 1 行を追記する。書いた行は書き換えない。
- 開いたままの区間は `open.json` にだけ置く。一時ファイルに書いてから名前を変える（activitylog のチェックポイント）。
- 端末は自分の `<device>/` にだけ書く（ActivityWatch の aw-sync、Atuin）。受け渡しは `segment-format.md` の 2.1 節と同じで、ファイルを写すだけでよい。
- `<device>` は変わらない短い名前にする。ホスト名を使わない（ActivityWatch で、表記の変化により系列が分かれる問題がある）。

## 3. 区間の形

```json
{"series":"app","start":"2026-12-14T19:20:03+09:00","end":"2026-12-14T19:31:40+09:00",
 "key":{"bundleIdentifier":"org.mozilla.firefox"},
 "attrs":{"name":"Firefox","titles":["Example Doc","Inbox"]},
 "endReason":"changed"}
```

| キー | 内容 |
|---|---|
| `series` | 区間の種類（4 節） |
| `start`、`end` | RFC 3339。記録した時点の UTC オフセットを付ける。日の区切りで集計するのに要る（ActivityWatch はオフセットを捨てている）。`start` < `end` |
| `key` | 区間の同一性を決める値。これが変わると区間が切れる |
| `attrs` | 区間に添える値。変わっても区間は切れない |
| `endReason` | 区間が閉じた理由（5 節） |
| `recovered` | 終了時刻が推定のとき `true`（activitylog） |

`key` と `attrs` を分けるのは、意味のない値の変化で区間が切れるのを防ぐためである（ActivityWatch は、タブの数を状態に入れて区間が切れる問題を起こしている）。窓の題名は、題名ごとの時間を求めるための専用の種類（`window`）でだけキーに入れ、`app` には入れない。

`open.json` は、同じ形から `end` と `endReason` を省いたオブジェクトの配列と、書いた時刻 `savedAt` を持つ。

## 4. 区間の種類

| `series` | `key` | `attrs` | 元になるイベント |
|---|---|---|---|
| `recorder` | `state`（`running`、`paused`） | なし | `session.started`、`session.ended`、一時停止と再開 |
| `presence` | `state`（`active`、`away`）、`away` のときは `reason`（`idle`、`locked`、`suspended`） | `idleThreshold`（秒。既定は 180） | `idle.*`、`screen.*`、`system.*` |
| `app` | `bundleIdentifier` | `name` | `window.changed` |
| `window` | `bundleIdentifier`、`title` | なし | `window.changed` |
| `web` | `url`（単位は設定による。下の説明を参照） | `title` | `window.changed` の `window.url` |
| `file` | `path` | `project`、`branch`、`language` | `file.focused` |
| `command` | `id` | `command`、`cwd`、`exit`、`shell`、`author` | `terminal.value_changed` の `command` |
| `media` | `title`、`artist` | `app` | `media.changed` |

- `recorder` の区間がない時間は、記録していなかった時間である。集計では、`recorder` が `running` の時間だけを対象にする。
- `presence` は、`recorder` が `running` の間を `active` と `away` で隙間なく埋める。
- `app` は、`presence` が `active` かどうかにかかわらず、前面のアプリが変わるまで続く。離席を除いた時間は、読むときに `presence` との重なりで求める。
- `window` は、題名をキーに入れた区間である。題名が変わると区間が切れる。題名をキーに入れるのは、ActivityWatch、Tockler、Selfspy、ulogme、activitylog と同じである。1 つの区間に題名の一覧を持たせる実装は見つからなかった。アプリごとの時間は `app` から、題名ごとの時間は `window` から求める。題名の長さは 4,096 文字までにする（Chromium の履歴の上限）。題名を記録しない設定を持ち、そのときは `window` の区間を作らない。
- `web` は、ブラウザが前面にある間だけ作る。URL をどこまで残すかは、設定の 4 段階から選ぶ（activitylog と Tockler が同じ 4 段階を持つ）。既定は `path` である（activitylog の Android の既定）。観測の設定で除外した URL とプライベートブラウズの区間は作らない。

  | 設定 | 残すもの |
  |---|---|
  | `full` | URL の全体。認証情報（`user:pass@`）だけは常に除く |
  | `path` | スキーム、ホスト、パス。クエリ文字列とフラグメントは捨てる |
  | `domain` | ホストだけ |
  | `none` | `web` の区間を作らない |

- 離席の閾値の既定は 180 秒である（ActivityWatch の Python 版、awatcher、activitylog、Selfspy が同じ値を使う。どの実装も、この値にした理由は書いていない）。
- `file` の `branch` は `.git/HEAD` から読む（wakatime-cli）。
- `command` は、ほかの区間と無関係に重なってよい。同時に走るコマンドどうしも重なる（この種類だけ、同じ種類の中での重なりを許す）。
- `command` の `author` は、人が打ったかエージェントが実行したかの区別に使う（Atuin）。Atuin を使っている環境では、フックを別に入れず、その履歴から作ってよい。

## 5. 区間を閉じる規則

区間は、確定した区切りのイベントを時刻の順に読んで作る。同じ入力からは、常に同じ区間ができる。

| `endReason` | 条件 |
|---|---|
| `changed` | `key` が変わった |
| `ended` | 終わりを表すイベントが来た（コマンドの終了、再生の停止、ブラウザが前面でなくなった） |
| `recorderStopped` | 記録器が止まった。`recorder` 以外の区間もすべて閉じる |
| `recorderPaused` | 一時停止した。`recorder` 以外の区間をすべて閉じ、再開のときに新しく開く |
| `suspended` | サスペンドした。`presence` を `away`（`suspended`）に切り替え、ほかは開いたままにする |
| `recovered` | 異常終了の後に、`open.json` の `savedAt` で閉じた。`recovered` を `true` にする |

- **離席の境目は、最後の入力の時刻に置く**: `idle.started` の時刻から閾値を引いた時刻を、`active` の終わりと `away` の始まりにする（ActivityWatch の Python 版、activitylog）。通知の時刻に置くと、閾値の分だけ在席が長くなる。
- **サスペンドは、アイドルの閾値に任せない**: `system.suspended` と `system.resumed` を明示的に記録する（ActivityWatch で、スリープを在席として数えた報告がある）。イベントの間隔が空いたことからの推定は、この 2 つが取れない環境の補いにだけ使う。
- **短い区間は捨てない**: 素早い切り替えで生じた短い区間も、そのまま書く。絞り込みとまとめは、読むときに行う（ActivityWatch、Tockler、ulogme、activitylog は保存の段階で捨てない。ActivityWatch の画面は、絞り込みの選択肢を 2 秒から用意し、既定では絞らない）。短い区間を前の区間に吸収する実装は見つからなかった。

## 6. `segment-format.md` に足すもの

区間を作るのに要るので、イベントの側に次を足す。

| 追加 | 内容 |
|---|---|
| `idle.started` の `idle.threshold` | 判定に使った閾値（秒） |
| `system.suspended`、`system.resumed` | サスペンドと復帰。Linux はログインマネージャの D-Bus、Android は画面のオフと起動のイベント |
| `file.focused` | エディタの拡張から。`file.path`、`file.project`、`file.language` |
| `terminal.value_changed` の `command` | シェルフックで書くときに、`id`、`cwd`、`exit`、`durationMs`、`shell`、`author` を持たせる。コマンドの終了の時点で 1 件を書き、開始は終了から長さを引いて求める（Atuin は開始で ID を発行し、終了で長さを渡す） |

## 7. 保持

- 区間は、既定では消さない（ActivityWatch、Tockler、Wakapi も消さない）。残す月数を設定できるようにし、設定したときは古い月のファイルを消す。
- 件数を抑えるために粗くまとめることはしない（Wakapi は 1 つの区間に対象を 1 つだけ残し、短く触ったファイルが消える）。
- 月ごとのファイルなので、古い月を別の場所へ移すことはファイルの移動で済む。

## 8. ほかの形式への書き出し

区間を一次の保存先とし、次の形式へは変換して書き出す。保存の形そのものにはしない（OpenTelemetry のスパンは、終了してからしか送られず、開いた区間が見えない）。

| 書き出し先 | 対応 |
|---|---|
| ActivityWatch | `app` → `currentwindow`（`app`、`title`）、`presence` → `afkstatus`（`status`）、`web` → `web.tab.current`（`url`、`title`）。バケットの ID に `<device>` を付ける |
| OTLP | 区間を 1 つのスパンにする。属性は `url.full`、`url.domain`、`code.file.path`、`vcs.ref.head.name`、`process.exit.code` など、activitylog が使う名前に合わせる |

## 9. 根拠と、残っていること

数値と規則は、既存の実装の値に合わせた。項目ごとの比較は `topics/activity-memory/notes-thresholds-in-existing-implementations.md` にある。

- 開いた区間を 30 秒ごとに書く値は、activitylog と同じである。activitylog は、この値にした理由を書いていない。
- サスペンドを、イベントの間隔から推定するときの閾値は決めていない。activitylog は「30 秒と、標本の間隔の 10 倍の大きいほう」を使うが、1 秒ごとの標本が前提で、そのままは使えない。サスペンドと復帰の通知が取れない環境が実際に出てから決める。

実装で確かめることは次のとおりである。

- `window` の区間が、題名に時刻や未読の件数を出すアプリでどれだけ細かく切れるか。
- 1 か月のファイルの大きさ。
- Android で `open.json` を 30 秒ごとに書けるか。15 分ごとのジョブでしか動けないなら、ジョブのたびに書く（activitylog の Android の方式）。
