# GitHub Flavored Markdown Preview

単一ファイルのMarkdownプレビューツールです。
ブラウザで開くだけで利用可能でビルドや依存関係のインストールは不要です。

## 機能

- リアルタイムの分割画面エディタ（行番号表示付き）とプレビュー
- GitHub Flavored Markdown (GFM) のサポート
- シンタックスハイライティング付きコードブロック（highlight.js）
- GitHub スタイルのアラート（`> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!WARNING]`, `> [!CAUTION]`）
- フットノート（`[^1]` 記法 → 脚注 + バックリンク。ジャンプ/戻る操作はプレビューで動作し、エクスポート先は静的な表示になります）
- 折りたたみセクション（`<details>`/`<summary>` をブラウザのネイティブ機能で開閉）
- エモジショートコード（33種の `:name:` 記法を Unicode に変換）
- Mermaid ダイアグラム（` ```mermaid ` フェンスコードブロックを図として描画）
- プレビューのスタンドアロン HTML ファイルとしてエクスポート

## 使い方

`markdown-preview.html` をブラウザで開きます。
左ペインにMarkdownを入力すると、右ペインにプレビューがリアルタイムで表示されます。
**Export (HTML)** ボタンをクリックすることで、結果をスタンドアロンのHTMLファイルとしてダウンロードできます。
ファイル名は最初の `#` 見出しから生成され、見出しがない場合は `preview.html` になります。

## 依存関係

すべての依存関係はCDN経由で読み込まれます：

- [marked](https://github.com/markedjs/marked) — Markdownパーサー
- [highlight.js](https://highlightjs.org/) — シンタックスハイライティング（JS + github テーマCSS）
- [marked-footnote](https://www.npmjs.com/package/marked-footnote) — フットノート拡張
- [DOMPurify](https://github.com/cure53/DOMPurify) — HTMLサニタイズ（XSS対策）
- [mermaid](https://mermaid.js.org/) — ダイアグラム描画（ESM）

## 開発・テスト

ビルドやインストールは不要です。リンティング・整形チェックは [Biome](https://biomejs.dev/) を使います：

```
biome check markdown-preview.html
```

自動テストはないため、ブラウザで `markdown-preview.html` を開いて動作確認を行います。

## ライセンス

MIT（[LICENSE](LICENSE)）
