
# 芦屋保育園 公式サイト（サンプル）

これは GitHub Pages ですぐ公開できる、ビルド不要の静的サイトです。

## 公開手順（最短）
1. ここ一式を新規リポジトリにアップロード（例: `ashiya-hoikuen`）。
2. GitHub のリポジトリ設定 → **Pages** → Source を `main` / `(root)` に設定。
3. 数十秒後、`https://<ユーザー名>.github.io/ashiya-hoikuen/` で公開されます。

## 独自ドメイン（例: www.ashiya-hoikuen.com）
- DNS で `www` の **CNAME** を `<ユーザー名>.github.io` に向けます。
- リポジトリの **Settings → Pages → Custom domain** に `www.ashiya-hoikuen.com` を入力して保存します。
- ルートドメイン（`ashiya-hoikuen.com`）はレジストラの URL 転送（www へ）や ALIAS/ANAME をご利用ください。

## 編集のしかた
- 画面上の `Edit` ボタンで各ページ（`*.html`）を編集→`Commit` で反映。
- 画像は `images/` フォルダへ追加、HTML から `/images/ファイル名` で参照。
- スタイル変更は `styles.css` を編集。

## よくある拡張
- お知らせをブログ化したい → Jekyll で `_posts/` を使う or 画像つき一覧を news.html に追記
- 問い合わせフォームを本格運用 → Google Forms / Formspree / Netlify Forms を連携
- 多言語（日本語/英語）対応 → `en/` ディレクトリを作りナビを切替

## ローカル開発（任意）
- 単なる静的HTMLなのでブラウザで `index.html` を開けばOK。
- Jekyll等のビルドは不要です。
