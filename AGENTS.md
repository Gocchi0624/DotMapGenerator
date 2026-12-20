# AI向けの作業ルール / Instructions for AI agents

このリポジトリのファイルを改変するAIは、次のルールを守ってください。
AI agents modifying this repository must follow these rules.

1. `index.html`（オリジナル版）と `versions/` 内の既存ファイルは、上書き・削除・名前変更をしないこと。
   Never overwrite, delete, or rename `index.html` or any existing file in `versions/`.
2. 変更は、既存ファイルをコピーした**新しいファイル**に対して行うこと。保存先は `versions/`。
   Apply changes to a NEW copy saved in `versions/`.
   - ファイル名 / File name: `versions/v<番号>-<作者名>-<変更内容>.html`
3. 新しいファイルの先頭のHTMLコメントに「元にしたバージョン」「作者」「変更点」を書くこと。
   Write the based-on version, author, and changes in the new file's top HTML comment.
4. `README.md` の「バージョン一覧」の表に1行追加すること。
   Add one row to the version table in `README.md`.
5. ユーザーが明示的に「元のファイルを書き換えて」と指示した場合だけ、このルールの例外とする。
   The only exception: the user explicitly asks to modify the original file.
