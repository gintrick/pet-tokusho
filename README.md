# pet-tokusho

「ペットの気持ちAI」の特定商取引法に基づく表記のページ。https://gintrick.github.io/pet-tokusho/ で公開している。

ビルドの無い静的な HTML で、本文は `public/index.html` に直接書く。

## 確認

`public/index.html` をブラウザで直接開けば、公開時と同じ表示になる (外部ファイルを読み込まない)。

## 公開

`npm run deploy` は手元の `public/` をそのまま出すので、変更を main にコミット・push してから、main の内容で実行する。

```sh
npm ci
npm run format  # prettier で public/index.html を整形
npm run deploy  # public/ の中身を gh-pages ブランチに push する
```

GitHub Pages は `gh-pages` ブランチを公開元にしている。push から反映まで数分かかる。
