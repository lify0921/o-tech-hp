# O-Tech ホームページ

## ローカルで確認
```
open index.html
```

## GitHub Pagesで公開する手順

1. GitHubで新しいリポジトリ `o-tech-hp` を作成（Public）
2. ターミナルで以下を実行:
```bash
cd ~/Projects/o-tech-hp
git add -A
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/ユーザー名/o-tech-hp.git
git push -u origin main
```
3. GitHub → リポジトリ → Settings → Pages → Source: `main` / `/ (root)` → Save
4. 数分後に `https://ユーザー名.github.io/o-tech-hp/` で公開

## 独自ドメインを設定する場合
1. ドメインを取得（お名前.com、ムームードメイン等）
2. DNS設定でCNAMEレコードを追加: `ユーザー名.github.io`
3. GitHub → Settings → Pages → Custom domain にドメインを入力
4. `Enforce HTTPS` にチェック

## テキスト・画像の差し替え方法

### テキスト変更
`index.html` を開いて `<!-- 変更: -->` コメントを検索。その直下のテキストを書き換えるだけ。

### 画像差し替え
`images/` フォルダに以下のファイル名で配置:

| ファイル名 | 用途 |
|---|---|
| `logo.png` | ヘッダーロゴ（HTMLの該当箇所を `<img>` タグに変更） |
| `hero.jpg` | ヒーロー背景（CSSの `.hero` の `background` を変更） |
| `work-01.jpg` ~ `work-03.jpg` | 施工事例写真 |
| `favicon.svg` | ファビコン |
| `og-image.jpg` | SNSシェア時の画像（1200x630px推奨） |

### カラー変更
`css/style.css` の `:root` 内のCSS変数を変更:
```css
--color-primary: #2563eb;      /* メインカラー */
--color-primary-dark: #1d4ed8; /* ホバー時 */
```
