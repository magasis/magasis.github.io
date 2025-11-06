# magasis.github.io

TikTok アプリ審査向けに公開する Terms of Service / Privacy Policy をホストする GitHub Pages リポジトリです。

## ページ一覧

- `https://magasis.github.io/` : ランディング (このトップページに TikTok の URL verification 用メタタグを挿入します)
- `https://magasis.github.io/terms.html` : 利用規約
- `https://magasis.github.io/privacy.html` : プライバシーポリシー

## 今後の手順

1. TikTok Developer Portal の「Verify URL properties」で指定された `<meta>` タグを `index.html` の `<head>` 内に追記する。
2. `git commit` & `git push` で GitHub に反映させる。
3. Verify が完了したら、App details の URL 欄に上記ページを登録して保存する。
