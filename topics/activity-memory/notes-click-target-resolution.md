# Linux（Wayland）でクリックの対象の要素を決める方法

調査日は 2026-12-14。`spec/segment-format.md` の 5.2 節（押下の直後 300 ミリ秒の状態変化から対象を推定する規則）を置き換える方法を探した。

読んだリポジトリと rev は次のとおりである。写しは `incoming/` にあり、以下のパスは `incoming/` からの相対で書く。

| リポジトリ | rev | 置き場所 |
|---|---|---|
| niri-wm/niri | `87b89442` | `toolkits/niri/` |
| GNOME/mutter | `fda760ca` | `mutter/` |
| KDE/kwin | `139b5fb9` | `kwin/` |
| pop-os/cosmic-comp | `5035d8af` | `cosmic-comp/` |
| GNOME/at-spi2-core | `9d33237e` | `at-spi2-core/`、`toolkits/at-spi2-core/` |
| GNOME/gtk | `bc1e3d61` | `toolkits/gtk/` |
| qt/qtbase | `f78e752f` | `toolkits/qtbase/` |
| chromium/chromium | `40719f09` | `toolkits/chromium/` |
| mozilla-firefox/firefox | `fe174cf2` | `toolkits/firefox/` |
| GNOME/orca | `7872640c` | `orca/` |
| GNOME/accerciser | `9f4b81db` | `accerciser/` |
| dogtail/dogtail（gitlab.com） | `a1be74d5` | `dogtail/` |
| screenpipe/screenpipe | `001ff61f` | `screenpipe/` |
| nakasyou/wayluse | `45013293` | `wayluse/upstream/` |
| ymotongpoo/activitylog | `d44e91b8` | `activitylog/` |
| flatpak/xdg-desktop-portal | `68809391` | `xdg-desktop-portal/` |
| microsoft/playwright | `90e43c2c` | `playwright/` |
| rrweb-io/rrweb | `ec5822da` | `rrweb/` |

読んだ範囲は、各リポジトリのうち本文の「根拠」に挙げたファイルと行である。次のものは読んでいない。

- sway、Hyprland、labwc のソース。GitHub のコード検索（既定ブランチだけが対象）と issue 検索の結果だけを見た。wlroots（gitlab.freedesktop.org）は、検索に認証が要るので調べていない。
- qtwayland、Chromium の Wayland 向けウィンドウ実装（ozone）、Firefox の `ChildAtPoint` と `GetScreenCoordsForWindow` の中身、libei のソース。
- mutter の MR !4542 と KWin の MR !8883 の議論。GitLab の API が MR の本文を返さなかったので、コミットの履歴と NEWS、issue の本文から経緯を拾った。

どのコードも実行していない。このシェルには Wayland のセッションがなく、`QueryPointer` も `GetAccessibleAtPoint` も呼んでいない。以下はすべてソースと文書の読解にもとづく。手元で動いている niri、GTK、at-spi2-core の版も確かめていない。

## 結論

- 「座標から要素を引く」方法は、スクリーンリーダーの Orca が Wayland で実際に使っている。Orca 50.0 以降の mouse review は、libatspi の `pointer-moved`（中身は `PointerLocator.QueryPointer`）でアプリと座標を受け取り、`Component.GetAccessibleAtPoint` を `ATSPI_COORD_TYPE_WINDOW` で繰り返し呼んで最も深い要素まで降りる。5.2 節の第 1 の経路は、これと同じ手順に置き換えられる。
- ただし、依頼の前提のうち 2 点は niri に当てはまらない。niri の `QueryPointer` が返すのは `pid` だけで、`app-dbus-name` と `toplevel-object-path` は空である。また、niri の `PointerLocator` は 2026-07-17 のコミットで入り、調査日時点の最新リリース v26.04（2026-04-25）には含まれない。使うには main からビルドした niri が要る。
- `PointerLocator` を実装しているのは mutter（50.rc 以降）、KWin（6.7.90 以降、Plasma 6.8）、niri（main）である。cosmic-comp は `KeyboardMonitor` だけを実装している。sway、Hyprland、labwc の既定ブランチには見当たらなかった。
- 呼び出し元の制限はコンポジタごとに違う。mutter は `org.gnome.Orca.KeyboardMonitor` というバス名の所有者だけに許す。KWin は `KeyboardMonitor` には同じ制限を掛けるが、`QueryPointer` には掛けていない。niri は確認しない。
- 返る座標の原点は、3 つとも「ポインタの下にある表面（`wl_surface`）のバッファの左上」であり、ウィンドウジオメトリの左上ではない。GTK4 の `ATSPI_COORD_TYPE_WINDOW` の原点は、クライアント側の影を除いた位置にある。影を描いているウィンドウでは、影の幅だけ座標がずれる。ポインタがサブサーフェスやポップアップの上にあるときは、原点がその表面に移る。niri の作者がこの点を mutter の issue 4919 に報告しており、未解決である。
- クリックという事実を、evdev 以外でコンポジタに依存せずに受動的に得る方法は、調べた範囲で見つからなかった。a11y Manager にボタンの口はなく、AT-SPI の `mouse:button` は X11 でしか送られず、ポータルの InputCapture は入力を横取りする仕組みである。
- 既存の OSS のうち、Linux でユーザーのクリックに UI 要素を付けて記録しているものは見つからなかった。Screenpipe の Linux 実装は evdev でクリックを取るが `element` は常に空である。Wayluse は要素から座標を求める向き（操作の注入）だけを実装している。
- Web コンテンツについては、拡張のコンテンツスクリプトで `click` を受けるほうが確実である。イベントの対象がクリックされた要素そのものであり、座標の変換が要らない。activitylog の Chrome 拡張と aw-watcher-web はクリックを取っていない。
- 推奨は、「evdev の押下 → `QueryPointer` → `GetAccessibleAtPoint` を最深まで」を第 1 の経路にし、ブラウザの中は拡張で補い、どちらも使えないときに今の「状態変化から推定する」規則へ縮退する組み合わせである。どの経路で決めたかをイベントに書き残す。

## 分かったこと

### 1. `PointerLocator` を実装しているコンポジタ

#### インターフェースの出どころ

- 定義は mutter のリポジトリの `data/dbus-interfaces/org.freedesktop.a11y.xml` にある。freedesktop.org の仕様のリポジトリではない。この XML は、`KeyboardMonitor` を Lukáš Tyrychtr が 2025-02-05 に追加し（MR !4217）、`PointerLocator` を Carlos Garnacho が 2025-05-02 のコミットで追加した（MR !4542）。
- cosmic-comp と niri の実装は、冒頭のコメントで mutter の XML と KWin の実装を参照元に挙げている。KWin のツリーにも `src/org.freedesktop.a11y.xml` がある（中身は読んでいない）。
- `QueryPointer` の戻り値は `(a{sv} app_data, d rel_x, d rel_y)` である。`app_data` のキーは `app-dbus-name`、`toplevel-object-path`、`pid` の 3 つで、`pid` の説明は Nicolas Fella が 2026-08-29 に足した。
- XML は座標を「表面でのポインタの相対位置」とだけ書いており、原点がバッファかウィンドウジオメトリかを定めていない。

根拠: `mutter/data/dbus-interfaces/org.freedesktop.a11y.xml` 126-185 行。コミット `84fc62a2`、`62f6fa2e`、`fe44eb68`（GitLab の API でこのファイルの履歴を取得）。`cosmic-comp/src/dbus/a11y_keyboard_monitor.rs` 1 行。`toolkits/niri/src/dbus/freedesktop_a11y.rs` 1-3 行。

#### コンポジタごとの実装

| コンポジタ | `PointerLocator` | 入った版 | `app_data` の中身 | 座標の原点 | 呼び出し元の制限 |
|---|---|---|---|---|---|
| mutter | あり | 50.rc | GTK（gtk-shell v7 で a11y の名前を渡したウィンドウ）は `app-dbus-name` と `toplevel-object-path`。それ以外は `pid` | ポインタの下の表面 | `org.gnome.Orca.KeyboardMonitor` の所有者だけ |
| KWin | あり | 6.7.90（Plasma 6.8） | `pid` だけ | ウィンドウの `bufferGeometry()` の左上 | `QueryPointer` には確認がない |
| niri | あり | main（リリースには未収録） | `pid` だけ | ポインタの下の表面 | 確認しない |
| cosmic-comp | なし（`KeyboardMonitor` だけ） | | | | |
| sway | なし | | | | |
| Hyprland | なし | | | | |
| labwc | なし | | | | |

- mutter は、ポインタの下の表面を取り、その表面での相対座標を求め、その表面が属するトップレベルのウィンドウを返す。ウィンドウに a11y のバス名とオブジェクトパスが設定されていればその 2 つを、なければ `pid` を返す。
- mutter でバス名とパスを設定する口は、gtk-shell プロトコルの `set_a11y_properties`（v7）である。GTK は 4.21.6 でこれを送るようになった（MR !9495）。Qt、Chromium、Firefox のウィンドウは gtk-shell を使わないので、mutter でも `pid` だけになると推測する（各ツールキットの Wayland 実装は読んでいない）。
- mutter の `check_access` は、呼び出し元のユニーク名が `org.gnome.Orca.KeyboardMonitor` の現在の所有者と一致するときだけ通す。例外は、unsafe mode と、デバッグ用の「a11y manager のアクセス制御なし」の設定である。libatspi は `atspi_device_new_full` に渡されたアプリ ID に `.KeyboardMonitor` を付けた名前を取るので、Orca（アプリ ID は `org.gnome.Orca`）がこの名前の所有者になる。
- セッションバスでは、名前が空いていれば別のプロセスもその名前を取れる（D-Bus の一般的な挙動にもとづく推測。mutter 側に送信元の実行ファイルを確かめる処理は、読んだ範囲になかった）。記録器が Orca の名前を名乗れば mutter でも呼べることになるが、Orca と同時に動かせず、アクセス制御を迂回する使い方なので、推奨の経路には入れない。
- KWin の `QueryPointer` は、`workspace()->windowUnderMouse()` のウィンドウについて `pid` と、ポインタ位置から `bufferGeometry()` の左上を引いた座標を返す。`KeyboardMonitor` の 5 つのメソッドは先頭で `checkPermission()` を呼ぶが、`QueryPointer` は呼ばない。第三者の実測の記録（tobylo/auto-clicker の `docs/decisions/0001-cursor-position.md`、Plasma 6.8.2）も、権限の確認がないことと、呼ぶたびにシグナルの接続が増えることを報告している。
- KWin には、`app-dbus-name` を返すための draft の MR !8883（「Implement dbus-annotation and use it for org.freedesktop.a11y.PointerLocator」）がある。調査日時点で未マージである。もとになる Wayland プロトコルの提案（wayland-protocols の MR !493「dbus_annotation: New protocol」）も未マージである。
- sway では、`KeyboardMonitor` を実装する PR #9331 が 2026-11-29 に閉じられた。メンテナは「Wayland のセキュリティモデルを迂回するキーロガーのインターフェースであること」と「sway 本体は Wayland 以外のインターフェース（D-Bus）を受け入れてこなかったこと」を理由に挙げた。`PointerLocator` も同じ理由で sway 本体には入りにくいと推測する。

根拠: `mutter/src/compositor/compositor.c` 1795-1870 行、`mutter/src/wayland/meta-wayland.c` 1348-1371 行、`mutter/src/wayland/meta-wayland-gtk-shell.c` 316-335 行、`mutter/src/core/window.c` 9142-9169 行、`mutter/src/backends/meta-a11y-manager.c` 216-240 行と 395-409 行、`mutter/src/backends/meta-dbus-access-checker.c` 192-211 行、`mutter/NEWS` 267 行（50.rc の節）。`toolkits/gtk/gdk/wayland/protocol/gtk-shell.xml` 110-113 行、`toolkits/gtk/gdk/wayland/gdktoplevel-wayland.c` 2921-2961 行、`toolkits/gtk/NEWS` 1510 行（4.21.6 の節）。`at-spi2-core/atspi/atspi-device-a11y-manager.c` 549-554 行、`orca/src/orca/ax_device_manager.py` 60-61 行。`kwin/src/a11ymanager.cpp` 120-170 行と 189-227 行、コミット `23b04278`（最初のタグは v6.7.90）。<https://invent.kde.org/plasma/kwin/-/merge_requests/8883>、<https://gitlab.freedesktop.org/wayland/wayland-protocols/-/merge_requests/493>、<https://github.com/swaywm/sway/pull/9331>。GitHub のコード検索 `"org.freedesktop.a11y"` を swaywm/sway、hyprwm/Hyprland、labwc/labwc、pop-os/cosmic-comp に対して実行した結果（前 3 つは 0 件、cosmic-comp は `KeyboardMonitor` の 1 ファイル）。

#### niri の `QueryPointer`

- 返すのは `pid` だけである。構造体には `app_dbus_name` と `toplevel_object_path` の欄があるが、`None` を入れており、「`xdg_dbus_annotation` がマージされたら埋める」という FIXME が付いている。
- 座標は、ポインタの位置から「ポインタの下の表面の、グローバル座標での位置」を引いた値である。ここでの表面は、トップレベルのルートの表面とは限らず、サブサーフェスやポップアップの表面でもありうる。原点は表面の左上であり、ウィンドウジオメトリの左上ではない。
- 実装のコメントは、「今のプロトコルの定義はバッファ相対の座標を期待している。これは正しくないと思うので議論を開いた」と書き、mutter の issue 4919 を指している。issue は、libadwaita のアプリの左上で座標が 0 ではなく 10〜20 になること（影の分）と、winit のウィンドウでタイトルバーのサブサーフェスに入ると座標が飛ぶことを再現手順に挙げ、ウィンドウジオメトリ相対に変えることを提案している。調査日時点で open である。
- ポインタの下が niri 自身の UI のときは、空の `app_data` とグローバル座標を返す。クライアントの資格情報が取れない表面では `UnknownToplevel` のエラーを返す。ポインタのグラブは考慮していない。
- 呼び出し元は確認しない。送信元のユニーク名は、次の `PointerPositionChanged` を 1 回送る相手として記録するだけである。
- `PointerLocator` を足したコミットは `e83850f0`（2026-07-17）で、v26.04 から 41 コミット先にある。調査日時点のタグは v26.04 が最新である。

根拠: `toolkits/niri/src/dbus/freedesktop_a11y.rs` 77-84 行（`PointerAppData`）、435-467 行（`query_pointer`）、673-721 行（`on_a11y_manager_msg`）。`toolkits/niri/src/niri.rs` 604-613 行（`PointContents` の `surface` の説明）。`toolkits/niri/src/utils/mod.rs` 484-490 行。`mutter/issues/4919.json`（<https://gitlab.gnome.org/GNOME/mutter/-/issues/4919>）。GitHub の API で取得した niri のタグ一覧と、`v26.04...e83850f0` の比較。

#### libatspi の受け取り方

- libatspi は `QueryPointer` の応答を次のように使う。`app-dbus-name` と `toplevel-object-path` があれば、そのトップレベルのアクセシブルを `pointer-moved` に載せる。なければ `pid` から、デスクトップの子（アプリケーション）のうちプロセス ID が一致するものを探して載せる。後者ではトップレベルではなくアプリケーションが渡る。
- したがって niri と KWin では、トップレベルを選ぶ作業が受け取る側に残る。

根拠: `at-spi2-core/atspi/atspi-device-a11y-manager.c` 388-425 行、`at-spi2-core/atspi/atspi-misc.c` 2326-2350 行、`at-spi2-core/atspi/atspi-device.c` 200-218 行。

### 2. ツールキット側の `GetAccessibleAtPoint`

4 つとも `ATSPI_COORD_TYPE_WINDOW` での問い合わせを実装しており、内部の座標に直してから要素を探す。違いは、原点の取り方と、1 回の呼び出しで降りる深さにある。

| ツールキット | WINDOW 座標の扱い | 降りる深さ | ずれの要因（ソースから読み取れるもの） |
|---|---|---|---|
| GTK4 | その要素と祖先の境界の原点を順に引く | 最深まで再帰 | クライアント側の影。`Contains` の比較の誤り |
| Qt | トップレベルの `rect()` の左上を足して内部の座標にする | `childAt` を最深まで繰り返す | クライアント側装飾の分は未確認 |
| Chromium、Electron | 祖先の frame の原点を足して内部の座標にする | Views から Web へ再帰 | Web のツリーが作られていないと降りられない |
| Firefox | ウィンドウの原点（デバイスピクセル）を足す | `DeepestChild` | 入力の座標に拡大率を掛けていない |

#### GTK4

- `GetAccessibleAtPoint` は、座標を要素のローカル座標に直し、子を再帰的にたどって、境界に点を含む最も深い要素を返す。兄弟が重なるときは後のものが勝つ。
- WINDOW 座標からの変換は、その要素と祖先の境界の原点を順に引く。トップレベルの境界は、ウィジェット自身の座標系で求めるので、原点は GtkWindow のウィジェット座標の原点になる。
- GtkWindow のウィジェット座標の原点は、表面の原点から影の幅だけ内側にある（`gtk_window_native_get_surface_transform` が `shadow.left` と `shadow.top` を返す）。影の幅は、装飾なし、クライアント側装飾でない、最大化、フルスクリーンのいずれかなら 0 で、それ以外は CSS の `box-shadow` の広がりとリサイズ用の取っ手の幅の大きいほうになる。
- 以上から、影を描いている GTK4 のウィンドウでは、`QueryPointer` の座標（表面の左上が原点）をそのまま渡すと、影の幅だけ右下にずれた点を問い合わせることになる。mutter の issue 4919 の「libadwaita のアプリの左上で 10〜20」という報告と符合する。dogtail の README も、GTK4 では影が座標のずれを生むので影を消すよう求め、既知のずれを `gtk4_offset` という設定で補正していると書いている。
- niri でタイル表示されているウィンドウが影を描くかは確かめていない。niri の `prefer-no-csd` でサーバー側装飾になれば影は 0 になるはずだが、GTK 側の交渉のコードは読んでいない。
- `ATSPI_COORD_TYPE_SCREEN` を渡すと、変換は入力を捨てて (0, 0) を返す。Wayland ではスクリーン座標は使えない。
- `Contains` は、点を幅と高さではなく境界の x と y と比べている（`ret = x >= 0 && x <= bounds_x && y >= 0 && y <= bounds_y`）。誤りに見える。Orca は `pid` だけを受け取ったとき `Contains` でトップレベルを選ぶので（4 節）、niri の上の GTK4 アプリでは Orca の選び方が働かない可能性がある。記録器は `Contains` に頼らないほうがよい。

根拠: `toolkits/gtk/gtk/a11y/gtkatspicomponent.c` 52-79 行（`accessible_at_point`）、96-112 行（`Contains`）、113-139 行（`GetAccessibleAtPoint`）。`toolkits/gtk/gtk/a11y/gtkatspiutils.c` 511-563 行。`toolkits/gtk/gtk/gtkwidget.c` 9000-9041 行。`toolkits/gtk/gtk/gtkwindow.c` 2272-2286 行、4176-4208 行。`dogtail/README.md` 182-203 行。

#### Qt

- WINDOW 座標は、役割が Window か Dialog の祖先（またはアプリケーションの直下の要素）の `rect()` の左上を足して、Qt の内部の座標に直す。そのうえで `childAt` を、子が返らなくなるまで繰り返す。1 回の呼び出しで最深の要素が返る。
- Qt が Wayland でクライアント側装飾を描くとき、`rect()` の原点が表面の原点とどれだけ離れるかは、qtwayland を読んでいないので分からない。

根拠: `toolkits/qtbase/src/gui/accessible/linux/atspiadaptor.cpp` 1890-1900 行、1971-1991 行、2604-2618 行。

#### Chromium と Electron

- ATK ブリッジは、AT-SPI の `GetAccessibleAtPoint` を `atk_component_ref_accessible_at_point` にそのまま渡す。
- Chromium の実装は、WINDOW 座標に「役割が frame の祖先の、内部のスクリーン座標での原点」を足してから `HitTestSync` を呼ぶ。`HitTestSync` は、返った要素が自分の子孫であるかぎり繰り返し呼ばれる。コメントは、種類の違うツリー（Views から Web へ）にまたがって降りるためだと説明している。
- Web コンテンツの中まで降りられるのは、Web のアクセシビリティツリーが作られているときに限られると推測する。既存のノート（`notes-linux-interaction-events.md` の 4 節）にあるとおり、Chromium は支援技術が特定の ATK 関数を呼ぶまで Web のツリーを作らない。`ref_accessible_at_point` が AXMode を上げる処理は、読んだ範囲に見当たらなかった。
- frame の原点が表面の原点と一致するか（Chromium 自身が描くタイトルバーや影の分のずれ）は読んでいない。

根拠: `at-spi2-core/atk-adaptor/adaptors/component-adaptor.c` 65-89 行。`toolkits/chromium/ui/accessibility/platform/ax_platform_node_auralinux.cc` 200-209 行、487-502 行、4422-4437 行、4496-4522 行、5408-5420 行。

#### Firefox

- WINDOW 座標にウィンドウの原点を足し、`ChildAtPoint` を `DeepestChild` で呼ぶ。テキストの葉が返ったときは親を返す。リモートのドキュメント（Web コンテンツ）まで降りるかは `ChildAtPoint` の中身を読んでいないが、`DeepestChild` の指定からは降りる設計と読める。
- 入力と出力で拡大率の扱いが揃っていない。`getExtentsHelper` は矩形を拡大率で割って返すが、`refAccessibleAtPointHelper` は受け取った座標に拡大率を掛けず、デバイスピクセルの原点にそのまま足している。コメントも「`ChildAtPoint` はスクリーンピクセル」と書いている。拡大率が 1 でない出力では、論理座標をそのまま渡すと別の点を問い合わせることになる可能性がある。実機では確かめていない。

根拠: `toolkits/firefox/accessible/atk/nsMaiInterfaceComponent.cpp` 76-107 行、109-131 行、153-165 行。

### 3. クリックという事実の取得

evdev 以外で、コンポジタに依存せずにボタンの押下を受動的に得る方法は、次の範囲を調べて見つからなかった。

- a11y Manager の XML が定義するのは `KeyboardMonitor` と `PointerLocator` の 2 つだけで、ボタンのメソッドもシグナルもない。
- libatspi の `AtspiDevice` が出すシグナルは `key-pressed`、`key-released`、`pointer-moved` の 3 つである。機能の定数にタッチの監視（`ATSPI_DEVICE_CAP_TOUCH_MONITOR`）はあるが、ポインタのボタンはない。
- AT-SPI の `mouse:button`（`org.a11y.atspi.Event.Mouse` の `Button`）を送るのは、レジストリデーモンの X11 用のコードだけである。デーモンは、`DISPLAY` があり `WAYLAND_DISPLAY` がないときに限ってこのコードを有効にする。at-spi2-core の開発文書も「Wayland にはキーボードやマウスを覗くフックがないので動かない」と書いている。手元の写しの範囲では、GTK、Qt、Chromium、Firefox のどれも `Event.Mouse` を送っていない。
- ポータルの InputCapture は受動的な監視ではない。ポインタが画面の端の障壁を越えたときにコンポジタが取り込みを始め、その間の入力は画面上のポインタを動かす代わりにアプリへ送られる。ポータルの定義の一覧に、入力を監視するだけのものはなかった。RemoteDesktop は入力の注入と画面の取得のためのもので、GlobalShortcuts はキーボードのショートカットだけを扱う。
- niri の IPC のイベントには、ポインタのボタンに当たるものがない。
- libei そのものは読んでいない。InputCapture の文書によれば、取り込んだ入力は EIS の接続で渡されるので、libei は上のポータルの輸送路に当たる。

条件付きで使える情報源は 2 つある。

- Wayland プロキシ（Wayluse の方式）を通したアプリについては、`wl_pointer` の `enter`、`motion`、`button` がプロキシを通る。コンポジタには依存しないが、プロキシ経由で起動したアプリに限られる。
- ブラウザの中のクリックは、拡張が受け取れる（5 節）。

根拠: `mutter/data/dbus-interfaces/org.freedesktop.a11y.xml` 14 行と 130 行（インターフェースは 2 つだけ）。`at-spi2-core/atspi/atspi-device.c` 173-218 行、`at-spi2-core/atspi/atspi-constants.h` 1738-1744 行。`at-spi2-core/registryd/deviceeventcontroller.c` 1604-1607 行、`at-spi2-core/registryd/deviceeventcontroller-x11.c` 343 行と 369-381 行、`at-spi2-core/devel-docs/de-controller.rst` 24-26 行。`xdg-desktop-portal/data/org.freedesktop.portal.InputCapture.xml` 12-16 行と 49-75 行。`toolkits/niri/niri-ipc/src/lib.rs` 1925 行以降（`Event`）。Wayluse のプロキシについては `notes-linux-interaction-events.md` の 2 節。

### 4. 既存の OSS の方法

#### Orca の mouse review

- Orca は at-spi2-core が 2.59.90 以降なら `AtspiDevice` を使い、それより古ければ Wnck と `mouse:abs` を使う。後者は X11 でしか動かない。NEWS は 50.0 で「mouse review を新しい AtspiDevice の API を使うように作り直した」と書いている。
- 手順は次のとおりである。
  1. デバイスの機能に `POINTER_MONITOR` を足し、`pointer-moved` を受ける。50 ミリ秒のタイマーでまとめ、最後の 1 件だけを処理する。
  2. 渡されたアクセシブルの役割がアプリケーションなら（`pid` だけが返ったとき）、その子のうち `Contains(x, y, WINDOW)` が真のものを候補にする。候補が 1 つならそれを、複数なら active の状態を持つ 1 つを選ぶ。選んだトップレベルの `GetExtents(WINDOW)` の原点を座標から引く。
  3. トップレベルに対して `GetAccessibleAtPoint(x, y, WINDOW)` を呼ぶ。子が返り、その子がさらに子を持つなら、その子に同じ座標で呼び直す。これを最深まで繰り返す。`GetAccessibleAtPoint` が何も返さないのに `Contains` が真のときは、孫を順に `Contains` で調べる。
  4. フォーカスがメニューの中にあるときは、先にそのメニューに対して同じ問い合わせをする。
- Orca は影やサブサーフェスの分の補正をしていない。座標の原点の食い違いは、Orca でも未解決のまま残っていると推測する。
- Orca はマウスのボタンのイベント（`mouse:button`）を処理するコードを持つが、3 節のとおり、このイベントは Wayland では届かない。

根拠: `orca/src/orca/mouse_presenter.py` 413-423 行、437-451 行、497-503 行、834-855 行、871-905 行、994-998 行。`orca/src/orca/ax_utilities_component.py` 242-270 行。`orca/src/orca/ax_component.py` 100-128 行。`orca/src/orca/ax_device_manager.py` 125-156 行。`orca/NEWS` 434 行（50.0 の節）。

#### Screenpipe

- Linux の実装は、evdev でマウスのボタンの押下を受けて `click` のイベントを作る。付けるのは、コンポジタの IPC（Hyprland か Sway）か `xdotool` で得たアプリ名とウィンドウのタイトルだけで、`element` は付けない。Linux のファイルの中で `element` に値を入れている箇所はない。
- イベントの x と y は、evdev の相対移動を足し合わせた値で、画面上の位置ではない。
- macOS 用には、クリックの対象を決める処理の評価用のファイル（`macos_click_attribution_e2e.rs` など）がツリーにあるが、写しにはなく、読んでいない。

根拠: `screenpipe/crates/screenpipe-a11y/src/platform/linux.rs` 5-23 行、747-815 行、873-880 行。`screenpipe/TREE.tsv` 2819-2828 行。

#### Wayluse

- Wayluse が実装しているのは、要素から座標を求める向きである。要素をクリックするとき、AT-SPI の `GetExtents` を WINDOW 座標で呼び（失敗したら SCREEN）、矩形の中心を求め、プロキシがその座標に `wl_pointer` のイベントを注入する。
- このとき、AT-SPI の矩形に `xdg_surface.set_window_geometry` の x と y を足している。プロキシはクライアントが送る `set_window_geometry` を見ており、「AT-SPI の WINDOW 座標 + ジオメトリの原点 = 表面の座標」という対応を前提にしている。2 節の GTK4 の読解と同じ関係である。
- ウィンドウ座標をポップアップの表面の座標に直す処理（`pick_surface_dims`）もある。プロキシは `xdg_popup` の位置を覚えており、点がポップアップの中にあれば、その表面とローカル座標に変換する。
- 逆向き（プロキシが見たユーザー自身の `wl_pointer` の座標から要素を引く処理）はない。デーモンと AT-SPI クライアントの中に、`GetAccessibleAtPoint` に当たる呼び出しは見当たらなかった。
- プロキシを通したアプリに限れば、記録器が必要とする情報（押下の事実、表面の座標、ジオメトリの原点、ポップアップの位置）はすべてプロキシの中にある。逆向きの処理を足せば、コンポジタの `PointerLocator` なしで、影とポップアップの補正つきの座標が得られる。

根拠: `wayluse/upstream/packages/at-spi/atspi_client.c` 422-428 行、747-762 行。`wayluse/upstream/packages/wayluse-daemon/src/atspi_ffi.rs` 492-522 行。`wayluse/upstream/packages/wayluse-daemon/src/daemon.rs` 640-652 行、1037-1059 行、1263-1275 行。`wayluse/upstream/packages/wayland-use/wayluse.c` 1769-1814 行。`wayluse/upstream/packages/wayland-use/dump.c` 562-566 行。`wayluse/upstream/docs/unified-ax-design.md` 26 行。

#### Accerciser、dogtail、そのほか

- Accerciser の「マウスの下の要素を調べる」機能は、コンポジタごとの補助で画面全体の座標を得ている。KWin ではスクリプトを読み込ませてポインタの位置とウィンドウの位置を取り、GNOME では専用の Shell 拡張の D-Bus サービスから取り、それ以外は Wnck（X11 と XWayland）を使う。得たスクリーン座標を、ウィンドウの位置を引いて WINDOW 座標に直し、`getAccessibleAtPoint` を呼ぶ。コメントによれば、Gecko のブリッジは、それ以上の子がないとき `getAccessibleAtPoint` が自分自身を返す。
- Accerciser に同梱の Macaroon（操作の記録ツール）は、ウィンドウの活性化、フォーカス、文書の読み込みのイベントと、キーストロークのリスナーで記録する。マウスのクリックは記録していない。キーストロークのリスナーは旧来の仕組みで、Wayland では動かない。
- dogtail は記録ではなく再生（テストの自動操作）の道具である。Wayland では gnome-ponytail-daemon（ScreenCast と RemoteDesktop の API、GNOME Shell の Introspection）で、ウィンドウ内の座標を画面の座標に直して入力を注入する。対象は GNOME に限られる。
- RPA のツールと、GNOME の操作記録の機能は調べていない。Linux でクリックに AT-SPI の要素を付けて記録する OSS は、今回調べた中にはなかった。

根拠: `accerciser/src/lib/accerciser/window_manager.py` 28-34 行、256-325 行、327-427 行、431-490 行。`accerciser/plugins/quick_select.py` 79-83 行、159-197 行。`accerciser/macaroon/macaroon/record/main.py` 304-313 行。`dogtail/README.md` 128-176 行。

### 5. ブラウザ

- Web コンテンツのクリックは、コンテンツスクリプトで `document` の `click` を捕捉の段階で受けるのが確実である。イベントの `composedPath()[0]`（なければ `target`）がクリックされた要素そのものなので、座標から要素を引く必要がない。影、拡大率、AXMode の問題（2 節）を受けない。
- 既存の記録系の実装は、この方法を使っている。Playwright の記録器は、`document` に `click` と `auxclick` のリスナーを捕捉の段階で付け、`isTrusted` でないイベントを捨て、対象の要素から ARIA の役割とアクセシブルな名前を自前の実装で計算してセレクタを作る。rrweb は `composedPath()` の先頭を対象にして、クリックをノードの ID つきで記録する。
- 役割とラベルは、ブラウザの API からは直接取れないので、スクリプトの側で計算する。最小限なら、`closest('a, button, input, select, textarea, [role]')` で操作可能な祖先を探し、`role` 属性かタグ名から役割を、`aria-label`、`aria-labelledby`、関連付けられた `label`、テキストの順でラベルを決める。Playwright の `roleUtils.ts` がこの計算の実装例になる。
- 限界は 3 つある。ブラウザ自身の UI（タブ、アドレスバー、メニュー）は拡張から見えない。拡張が動かないページ（`chrome://`、拡張のストア、PDF ビューアなど）と、許可していないシークレットウィンドウでは取れない。`<canvas>` で描いたアプリ（Google Docs の本文など）では、対象が `canvas` 要素になる。これらは AT-SPI の経路で補う。
- activitylog の Chrome 拡張はクリックを取っていない。マニフェストに `content_scripts` がなく、権限は `tabs`、`storage`、`alarms` だけで、バックグラウンドのスクリプトはタブとウィンドウのフォーカスの変化だけを報告する。aw-watcher-web の写しにも、クリックのリスナーは見当たらなかった。
- 拡張のイベントと evdev の押下を結び付けるには、時刻で突き合わせる。拡張の `click` はボタンの解放のあとに起きるので、押下ではなく解放の時刻と比べる（DOM の仕様の一般的な挙動にもとづく設計上の推測）。

根拠: `playwright/packages/injected/src/recorder/recorder.ts` 1328-1329 行、1400-1408 行、1552-1563 行。`playwright/packages/injected/src/selectorGenerator.ts` 261-263 行、320-340 行。`playwright/packages/injected/src/roleUtils.ts` 281 行、567 行。`rrweb/packages/rrweb/src/record/observer.ts` 65-80 行、198-285 行。`activitylog/extensions/chrome/manifest.json`、`activitylog/extensions/chrome/background.js` 174-222 行。

## 方法の比較と推奨

### 候補の比較

| 方法 | 取れるもの | コンポジタへの依存 | 要る権限 | 対象を誤る場合 | 実装の重さ |
|---|---|---|---|---|---|
| A. evdev の押下 + `QueryPointer` + `GetAccessibleAtPoint` | 押下の時点でポインタの下にある要素（役割、名前） | `PointerLocator` が要る。niri（main）と KWin 6.8 は誰でも呼べる。mutter は Orca の名前の所有者だけ | `input` グループ（evdev）、セッションバス、a11y バス | 影のあるウィンドウ。サブサーフェスとポップアップ。同じ `pid` の複数のトップレベル。Firefox の拡大率。Chromium の Web ツリー未作成。問い合わせの前に UI が変わった場合 | 中。D-Bus の呼び出し 1 つと、再帰の問い合わせ |
| B. evdev の押下 + 直後の状態変化（今の 5.2 節） | 状態を変えた要素 | なし | `input` グループ、a11y バス | 状態が変わらないクリック（リンク、ただのボタン）。別の要因の状態変化。300 ミリ秒より遅い反応 | 軽い（既定の案） |
| C. Wayland プロキシ（Wayluse）+ `GetAccessibleAtPoint` | 押下と、ジオメトリとポップアップを補正した座標の下の要素 | なし | プロキシ経由でアプリを起動すること | プロキシを通らないアプリは対象外。ツールキット側の要因（Firefox、Chromium）は A と同じ | 重い。プロキシへの逆向きの処理の追加 |
| D. ブラウザ拡張の `click` | クリックされた DOM 要素（役割、ラベル、URL） | なし | 拡張のインストールと、ホストへのアクセスの許可 | ブラウザ自身の UI、拡張が動かないページ、`canvas` | 中。拡張と、記録器への受け口 |
| E. コンポジタ固有の補助（KWin スクリプト、GNOME Shell 拡張）+ `GetAccessibleAtPoint` | 画面全体の座標とウィンドウの位置から求めた要素 | コンポジタごとに別実装 | スクリプトや拡張の導入 | ウィンドウの位置とジオメトリの食い違い | 重い。niri には当てはまらない |

A が B より確実である理由は、「何が反応したか」ではなく「どこが押されたか」から対象を決めるので、状態を変えないクリック（リンク、ツールバーのボタン）にも要素が付くことにある。一方で A には、B にない座標の食い違いがある。両者は誤り方が違うので、併用して突き合わせられる。

### 推奨の組み合わせ

第 1 の経路は A とする。手順は次のとおりである。

1. evdev でボタンの押下を受けたら、すぐに `org.freedesktop.a11y.Manager` の `QueryPointer` を呼ぶ。libatspi の `pointer-moved` は使わない。`pointer-moved` はポインタが動くたびの通知で、押下の時点の位置を問い合わせる用途には、メソッドを直接呼ぶほうが単純だからである。
2. 応答に `app-dbus-name` と `toplevel-object-path` があれば、そのトップレベルを使う。`pid` だけなら、a11y バスのアプリケーションのうちプロセス ID が一致するものを探し、その子からトップレベルを選ぶ。子が 1 つならそれを、複数なら active の状態を持つものを選ぶ（Orca と同じ規則。クリックされたウィンドウはフォーカスを得るので、移動中の読み上げよりも当たりやすいと推測する）。決まらなければ、この経路をあきらめる。
3. トップレベルに `GetAccessibleAtPoint(x, y, WINDOW)` を呼び、返った要素が子を持つかぎり同じ座標で呼び直す。役割と名前を `target` に入れる。
4. 何も返らないか、トップレベル自身しか返らないときは、この経路をあきらめる。

縮退は次の順にする。

1. ブラウザのウィンドウで、拡張から同じ時刻の `click` が届いていれば、D の要素を `target` にする。Web コンテンツについては、A の結果より D を優先する。
2. A が使えないとき（`PointerLocator` がない、呼び出しが拒否された、トップレベルが決まらない、要素が返らない）は、B の規則（状態変化の待ち受け）で決める。
3. どれでも決まらなければ、`target` を省く。

あわせて、次の 3 点を仕様に入れることを勧める。

- どの経路で決めたかを `target` に書き残す（たとえば `hit-test`、`extension`、`state-change`）。「推定した要素を、確かな対象のように書かない」という 5.2 節の方針を、経路の種類として記録する形になる。A と B の両方が要素を返したときに一致したかどうかも残せば、あとで当たり具合を測れる。
- 起動時に `PointerLocator` の有無を調べ、ないときは `debug.error` に 1 回だけ書く。niri のリリース版には入っていないので、この分岐は当面よく通る。
- C（プロキシ）は第 2 段の拡張として残す。プロキシを通したアプリでは、影とポップアップの補正つきで A より正確な座標が得られるが、Wayluse への機能追加が要る。

A の誤りのうち、記録器の側で減らせるものは次のとおりである。

- 影のずれは、最大化とフルスクリーンでは起きない。niri でサーバー側装飾になっているウィンドウでも起きないはずである（未確認）。起きる条件では、B との突き合わせで不一致として現れる。
- ポップアップとメニューは、A の座標が当てにならない。フォーカスがメニューの中にあるとき（押下の時点で、フォーカスのある要素の祖先に menu の役割がある）は、A を飛ばして B を使う。メニューの項目は選択の状態変化を出すので、B で取りやすい。
- Firefox では、出力の拡大率が 1 でないとき、座標に拡大率を掛けてから渡す必要があるかもしれない。実機で確かめてから決める。
- 押下から問い合わせまでのあいだに UI が変わる場合を減らすため、解放ではなく押下の時点で問い合わせる。多くのウィジェットは解放で動作するので、押下の直後なら画面はまだ変わっていないことが多い（一般的な挙動にもとづく推測）。

上流の 2 つの動きが入れば、A の弱点の一部が消える。mutter の issue 4919（座標をウィンドウジオメトリ相対にする提案）が採られれば影とサブサーフェスのずれが消え、wayland-protocols の MR !493（`dbus_annotation`）が入れば niri と KWin でもトップレベルが直接返る。

## 分からなかったこと

実機でしか決まらないことは次のとおりである。

- 手元の niri が `PointerLocator` を持つ版か。持たない場合、main からビルドして使うか、リリースを待つか。
- niri の上で、GTK4、Qt、Chromium、Electron、Firefox のウィンドウに対する `QueryPointer` の座標と、各ツールキットの WINDOW 座標の原点が、実際に何ピクセルずれるか。とくに、niri がタイル表示するウィンドウで GTK4 が影を描くか。
- `pid` からアプリケーションを引く方法が、Flatpak のアプリで働くか。a11y バスへの接続がプロキシを経由する場合、バスから見えるプロセス ID がアプリのものと一致しない可能性がある（確認していない懸念）。
- Chromium と Electron で、`GetAccessibleAtPoint` が Web コンテンツの中の要素まで返すか。返させるために、先に AXMode を上げる呼び出しが要るか。
- Firefox で、拡大率が 1 でないときに座標の補正が要るか。
- GTK4 の `Contains` の比較が、読んだとおりに誤った結果を返すか。より新しい rev で直っているか。
- evdev の押下から `QueryPointer` の応答、`GetAccessibleAtPoint` の応答までにかかる時間と、そのあいだに UI が変わる頻度。
- A と B が返す要素が、実際の操作でどの程度一致するか。

ソースや文書を読めば決まるが、今回は読まなかったことは次のとおりである。

- wlroots と、sway、Hyprland、labwc の開発中のブランチや未マージの PR に `PointerLocator` の実装があるか。既定ブランチのコード検索と issue の検索では見つからなかった。
- mutter の MR !4542 での設計の議論（座標の原点をバッファにした理由、アクセス制御の方針）。
- KWin が `QueryPointer` に権限の確認を付けていないのが意図か。将来 `KeyboardMonitor` と同じ制限が付けば、KWin では記録器から呼べなくなる。
- qtwayland のクライアント側装飾と、Chromium の Wayland 向けウィンドウでの原点のずれ。
- GTK4 のポップオーバーとメニュー（別の表面）に対する `GetAccessibleAtPoint` の挙動。
- Screenpipe の macOS 版がクリックの対象を決める方法。公式の記録器との比較の材料になる。
- RPA のツールと、GNOME の操作記録の機能が、Linux でどう要素を取っているか。
