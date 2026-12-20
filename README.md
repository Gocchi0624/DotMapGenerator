# 長方形マップ原案ジェネレーター

長方形をランダムに重ねて、2D RPG のワールドマップの原案を一度に10〜20枚ほど作るツールです。
ブラウザで `index.html` を開くだけで動きます（インストール不要）。

A tool that generates rough 2D RPG world-map sketches by overlapping random rectangles. Just open `index.html` in a browser.

## 使い方

- 「別の案を作る」で新しい案がまとめて並びます。
- 長方形の数・大きさ、マップの大きさ、角の丸め具合を変えられます。
- 案をクリックすると拡大し、タイルデータ（0=海 1=陸）や長方形の座標をコピーできます。
- 同じシード番号と設定なら、同じマップが再現されます。
- 拡大画面から .txt / .csv / .json / PNG で保存できます（GitHub Pages版やパソコンで直接開いたとき）。

### 合成・整形タブ

- 「1枚作る」で案を拡大して「合成のレイヤーに追加」を押すか、.txt / .csv / .json を読み込んでレイヤーにします。
- レイヤーごとに位置・回転・反転・拡大・合成のしかた（足す／削る／上書き）を決め、プレビュー上でドラッグして動かせます。
- 整形（角を丸める・陸を広げる／狭める・小さな島を消す・小さな湖を埋める・外周を海にする）をかけてから書き出します。
- 「陸を描く」「海を描く」で1マス単位の手直しができます（ペンの太さ・表示の大きさを変えられます。元に戻す：Ctrl+Z、やり直す：Ctrl+Y）。手直しは整形のあとに最後にかかり、キャンバスのマスに記録されます。
- 合成の設定は `rect-map-composition` 形式のJSONで保存・読み込みできます（レイヤーの中身も入っています）。
- 処理のきまりは `docs/composition-spec.md` にあり、Unity側（GRPGMaker）と同じ結果になるようにしています。

## 保存形式 / File formats

すべて「1行目＝マップの一番上」「0=海、1=陸」です。Unityなど上方向がYプラスのエンジンでは、上下を反転して読み込んでください。
All formats: first row = TOP of the map, 0 = sea, 1 = land. Flip vertically for Y-up engines such as Unity.

- `.txt`：`0110…` のように1行1列ずつ並べた文字 / one line per row, no separators
- `.csv`：カンマ区切り / comma separated
- `.json`：`width` `height` `seed` `settings` `rects`（x, y, w, h）`tiles`（2次元配列）
- `_1px.png`：1マス=1ピクセル、白=陸・黒=海 / 1 pixel per tile, white = land, black = sea

## バージョンの残し方（改変する人・AIへのお願い）

このリポジトリでは、**前のバージョンの機能を消さず、切り替えで選べるように残す**ルールにしています。

1. `index.html` は直接改変してかまいません（元のファイルのコピーは不要です）。
2. ただし、**前のバージョンの機能・見た目・動きは消さないでください。** 新しい機能を入れるときは、トグルボタンや切り替えメニューを付けて、前のバージョンの動きもそのまま選べるようにしてください。
3. 同じシード番号と設定なら、元の方法では今までと同じマップが出るようにしてください。
4. ファイル先頭のコメントのバージョン番号を上げ、下の「バージョン一覧」に1行追加してください。

AI向けの詳しいルールは `AGENTS.md` にあります。

### Version rule (for people and AI)

- You may edit `index.html` directly. No separate copy of the original is needed.
- Do **not** remove existing features. Add a toggle or selector so the previous behavior can still be chosen.
- With the original method, the same seed and settings must still produce the same map.
- Bump the version in the header comment and add a row to the table below.
- Details for AI agents: see `AGENTS.md`.

## バージョン一覧 / Versions

| バージョン | ファイル | 作者 | 元にした版 | 変更点 |
|---|---|---|---|---|
| v1.0 | index.html | （作者名） | — | 最初の版 |
| v1.1 | index.html | （作者名） | v1.0 | .txt / .csv / .json / PNG の保存ボタンを追加 |
| v1.2 | index.html | （作者名） | v1.1 | 「合成・整形」タブを追加（複数マップの重ね合わせ・整形・設定の保存） |
| v1.2.1 | index.html | （作者名） | v1.2 | 合成プレビューの表示幅とレイヤー一覧の折り返しを修正 |
| v1.3 | index.html | （作者名） | v1.2.1 | 合成・整形に手直し（1マス単位で陸・海を描く、元に戻す／やり直す、表示の拡大）を追加 |
