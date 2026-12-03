# educateVR-3Dscan

educateVR の 3F（3Dスキャン展示室）で読み込む点群PNGを置くリポジトリです。ChemiVR 1 の chemVR-3Dscan と同じ仕組みです。

- ワールドは `https://mazarin-l9.github.io/educateVR-3Dscan/scans/slot1.png` 〜 `slot64.png` を読みます（GitHub Pages）
- `scans/slots.json` に、どのスロットに何が入っているかが記録されます
- 空きスロットの画像は `node make-slots.mjs` で作り直せます（点で番号が書いてある画像）

## スキャンを入れる方法

### 1. 手で入れる（scan2png のページ）
`https://mazarin-l9.github.io/educateVR-3Dscan/` を開き、スキャンのファイルを選んで点群PNGにし、スロットを選んでアップロードします。

### 2. Google フォームから自動で入れる
1. Google フォームを作る。質問は「題名（タイトル）」と「スキャンのファイル（ファイルのアップロード）」または「スキャンのリンク」
2. 回答のスプレッドシート → 拡張機能 → Apps Script に `tools/form-to-github.gs` の中身を全部貼る
3. GitHub で Fine-grained トークンを作る（Repository access: educateVR-3Dscan だけ、Permissions: Contents の Read and write）
4. Apps Script の「プロジェクトの設定」→「スクリプト プロパティ」に `GITHUB_TOKEN` としてトークンを入れる
5. 「トリガー」→ 追加 → 関数 `onFormSubmit`・イベントのソース「スプレッドシートから」・イベントの種類「フォーム送信時」

フォームの回答が来ると `incoming/` にファイルが置かれ、GitHub Actions の scan-intake が点群PNGにして空いているスロットに入れます。変換できなかったときは Issue が作られます（GitHub からメールが届きます）。

## 最初の設定（1回だけ）
- Settings → Pages → Source を「Deploy from a branch」、Branch を `main` / `(root)` にする
- Settings → Actions → General → Workflow permissions を「Read and write permissions」にする
