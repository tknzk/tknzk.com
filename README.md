tknzk.com
=========

Takumi Kanzaki の個人ウェブサイトです。

## 構成

- 静的ファイル（`public/`）を Cloudflare Workers Static Assets で配信します。ビルド工程はありません。
- ページ本体は `public/index.html`、存在しないパスは `public/404.html` を 404 で返します。
- レスポンスヘッダは `public/_headers` で設定します。
- `https://tknzk.com/` から `https://www.tknzk.com/` へのリダイレクトは Cloudflare のゾーン側の設定です。

## ローカル起動

```bash
npm install
npm run dev
```

http://localhost:8787 で起動します。

## デプロイ

Cloudflare の Workers Builds が GitHub リポジトリと連携しています。

- `main` への push で `npx wrangler deploy` が走り、`www.tknzk.com` に反映されます。
- それ以外のブランチへの push では `npx wrangler versions upload` が走り、プレビュー URL が発行されます。本番には反映されません。

Worker 名とドメインは `wrangler.jsonc` にあります。
