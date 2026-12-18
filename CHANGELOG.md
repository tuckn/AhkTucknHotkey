# Changelog

TucknHotkeyの、使う人に関係する変更の記録。新しい版を上に書く。版は、Gitのタグ（`v1.0.0` など）と、GitHubのReleasesの版である。

2026-11-14に、Gitの履歴とREADMEから作った。

## v1.1.0 - 2026-12-19

- Mouse：F10（またはF12）を離したのに、押しっぱなしの扱いになることがある問題に対策した。F10 + サイドボタンで仮想デスクトップを切り替えた直後などに起き、次にF10を押して離すまで、ホイールやクリックがF10付きの動作になっていた。キーリピートを出さないマウスでは、この対策は働かず、動作は前と変わらない。
- Mouse：F10を押したまま別のウィンドウにカーソルを重ねると、クリックしなくても、そのウィンドウが手前に出るようにした。
- Mouse：F11を押しながら左上へ動かすジェスチャーで、直前に使っていたウィンドウへ切り替えられるようにした。ほかの仮想デスクトップのウィンドウは対象外。
- Keyboard・Mouse：クリップボードツールや拡大鏡、トレイメニューのHelp・Window Spyを起動すると、そのツールが終わるまで、TucknHotkeyのフォルダの名前変更・削除ができなかった問題を直した。
- この `CHANGELOG.md` を作り、README（日本語・英語）からリンクした。

## v1.0.1 - 2026-09-25

- IMEがONのときの目印を、キャレットの右下の短い横線から、赤丸（既定：直径6px、色 `#E04040`）に変えた。
- `TucknHotkey.ini` の `[ImeIndicator]` に、`shape`（`ellipse`・`rectangle`）、`width_px`・`height_px`（各2〜32px）、`offset_x_px`・`offset_y_px`（各-64〜64px）を足した。値が未設定・不正・範囲外なら、その項目だけ既定値を使う。
- 前の版の `size_px` があり、`shape`・`width_px`・`height_px` がどれもないときは、前の横線のまま表示する。赤丸にするには、READMEの「IME ON の目印を表示する」の設定を、使っている `TucknHotkey.ini` に書き、Keyboardを再読み込みする。
- READMEの説明を、分かりやすく直した。

## v1.0.0 - 2026-09-23

最初の公開版。リポジトリは2019-07-06に作り、この版までLICENSEとREADMEだけだった。

- Keyboard（`TucknHotkey_*`）とMouse（`TucknMouseKey_*`）のプログラムを、AutoHotkey v1とv2のソース（`src/v1/`・`src/v2/`）で置いた。Windowsの配列設定とキーボード（ANSI・JIS）の組み合わせ、かな入力（`Kana`）、マクロ付き（`KanaMacro`）、リモートの環境向け（`RemoteLimitedJis`）ごとのファイルがある。
- 設定は `TucknHotkey.ini` に書く。IMEがONのとき、キャレットの右下に短い横線の目印を出せる。
- README（日本語・英語）に、ファイルの選び方、起動と更新、キー配置、設定を書いた。
