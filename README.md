# Tanzaku Todo の公開ページ

https://tanzaku.ymkokh.com/ で公開しているページです（GitHub Pages）。`main` に入れると、1〜2分で反映されます。

| ファイル | 内容 |
|---|---|
| `index.html` | 紹介ページ（LP）を置く場所。今はサポートに移動するだけ |
| `support/index.html` | サポート・よくある質問 |
| `releases/index.html` | リリースノート |
| `terms/index.html` | 利用規約 |
| `privacy/index.html` | プライバシーポリシー |
| `style.css` | 見た目（明るい表示・暗い表示） |

日本語は先頭のフォルダー、英語は `en/` にあり、フォルダーの名前は同じです。右上のリンクで切り替わります。

ビルドはありません。HTML を直接書き換えます。日本語を直したら、`en/` の同じファイルも直します。

## 新しいバージョンを出したとき

`releases/index.html` と `en/releases/index.html` の先頭のコメントに見本があります。コピーして、いちばん上の `<article>` の前に足します。

## URL を変えないこと

ページごとにフォルダーを作り、中に `index.html` を置きます。URL は https://tanzaku.ymkokh.com/support/ のように、`.html` が付かない形になります。

アプリと App Store からリンクしているので、フォルダーの名前は変えないでください。

## ドメイン

`CNAME` が独自ドメインの設定です。消すと https://tanzaku.ymkokh.com/ が開けなくなります。DNS は Vercel の `ymkokh.com` にあり、`tanzaku` の CNAME を `yumikokh.github.io` に向けています。

前の URL（https://yumikokh.github.io/tanzaku/ ）は、今の URL へ自動で移動します。ページ同士のリンクは相対パスで書いているので、置き場所を変えても直さなくて済みます。
