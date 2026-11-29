# 厚木高校1L+α 同窓会サイト

Astro で作成している、同窓会の記録と同窓生の活動を紹介するサイトです。
GitHub Pages 配下での公開を前提にしています。

## 主なコマンド

プロジェクトルートで実行します。

| コマンド | 内容 |
| :-- | :-- |
| `npm install` | 依存関係をインストール |
| `npm run dev` | 開発サーバーを起動 |
| `npm run build` | 本番用の静的ファイルを `dist/` に出力 |
| `npm run preview` | ビルド結果をローカル確認 |

プレビューは、Astro が表示するローカル URL の `/atsugi-highschool-1l-reunion/` 配下で確認します。

## 最新情報の更新

`src/content/news/` に Markdown ファイルを追加します。フロントマターには `title` と `date` を指定し、必要に応じて関連リンクを `link` に指定します。終了した開催案内などに `archived: true` を設定すると、最新情報一覧に「過去の案内」として残り、トップページの最新情報からは外れます。

## メンバー専用ページ

旧 URL の `/atsugi-highschool-1l-reunion/members/` では、閉鎖のお知らせを表示します。同窓会当日の写真、動画、LINE グループへの招待リンクや QR コードは公開サイトに掲載しないでください。
