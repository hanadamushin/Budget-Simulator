# 給与支出シミュレータ

開始予算から社員の給与とPM手当を差し引いた残予算の推移を試算するツール。

- `docs/index.html` … ツール本体（GitHub Pages で `/docs` を公開する）
- `data/state.json` … 共有するシミュレーションの状態。ページの「保存」でここに書き込まれ、次に開いた人はここから再開する

## 使い方

1. GitHub Pages を有効にする（Settings → Pages → Branch: `main` / フォルダ: `/docs`）
2. 公開されたURLを開く
3. 「接続設定」に GitHub のトークンを入れる（各自1回）
   - Fine-grained personal access token、対象はこのリポジトリのみ、権限は Contents: Read and write
   - トークンはそのブラウザにだけ保存される
4. 数字を変えたら「保存」。他の人は開き直すか「再読込」で同じ状態になる

`data/` は Pages の公開対象（`/docs`）の外にあるため、リポジトリが非公開ならトークンを持つ人だけが読める。
