# 給与支出シミュレータ

開始予算から社員の給与とPM手当を差し引いた残予算の推移を試算するツール。

- `docs/index.html` … ツール本体（GitHub Pages で `/docs` を公開する）
- 共有するシミュレーションの状態は、非公開の別リポジトリ `FastNeura-Inc/Budget-Simulator` の `data/state.json` に保存する。このリポジトリにデータは置かない

## 使い方

1. GitHub Pages を有効にする（Settings → Pages → Branch: `main` / フォルダ: `/docs`）
2. 公開されたURLを開く
3. 「接続設定」に GitHub のトークンを入れる（各自1回）
   - Fine-grained personal access token、Resource owner は `FastNeura-Inc`、対象は `FastNeura-Inc/Budget-Simulator` のみ、権限は Contents: Read and write
   - トークンはそのブラウザにだけ保存される
4. 数字を変えたら「保存」。他の人は開き直すか「再読込」で同じ状態になる

データのリポジトリは非公開なので、トークンを持つ組織メンバーだけが読み書きできる。
