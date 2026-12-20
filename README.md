# 長方形マップ原案ジェネレーター

長方形をランダムに重ねて、2D RPG のワールドマップの原案を一度に10〜20枚ほど作るツールです。
ブラウザで `index.html` を開くだけで動きます（インストール不要）。

A tool that generates rough 2D RPG world-map sketches by overlapping random rectangles. Just open `index.html` in a browser.

## 使い方

- 「別の案を作る」で新しい案がまとめて並びます。
- 長方形の数・大きさ、マップの大きさ、角の丸め具合を変えられます。
- 案をクリックすると拡大し、タイルデータ（0=海 1=陸）や長方形の座標をコピーできます。
- 同じシード番号と設定なら、同じマップが再現されます。

## バージョンの残し方（改変する人・AIへのお願い）

このリポジトリでは、**元のバージョンを残したまま、新しいバージョンを別ファイルとして追加する**ルールにしています。

1. `index.html`（オリジナル版）と、`versions/` の中の既存ファイルは**上書き・削除しない**でください。
2. 改変版は `versions/` フォルダに**新しいファイル**として作ってください。
   - 名前の例：`versions/v1.1-作者名-変更内容.html`
3. 新しいファイルの先頭コメントに、次の3つを書いてください。
   - 元にしたバージョン（例：v1.0）
   - 作者
   - 変更点
4. 下の「バージョン一覧」に1行追加してください。

### Version rule (for people and AI)

- Do **not** overwrite or delete `index.html` or existing files in `versions/`.
- Add your modified version as a **new file** in `versions/`, e.g. `versions/v1.1-yourname-change.html`.
- In its header comment, write the based-on version, author, and changes.
- Add one line to the version list below.

## バージョン一覧 / Versions

| バージョン | ファイル | 作者 | 元にした版 | 変更点 |
|---|---|---|---|---|
| v1.0 | index.html | （作者名） | — | 最初の版 |
