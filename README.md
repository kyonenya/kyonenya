# kyonenya

## 技術

- Next.js, React（フロントエンド）
- Node.js（バックエンド）
- TypeScript
- Python

## 作ったもの

### 1. [kyonenya.github.io](https://github.com/kyonenya/kyonenya.github.io)

- メインで運用しているブログサイト
- ノーフレームワーク、ブラウザ標準のAPIだけで作成したSPA（シングルページアプリケーション）
- 使用技術：Vanilla JS, TypeScript, Web Components

### 2. [manuscript](https://github.com/kyonenya/manuscript)

- 自分が書き溜めている研究草稿を管理するためのWebアプリ。日記アプリ [Day One](https://dayoneapp.com) からのJSONインポートや記事の一括印刷に対応
- Next.js でフロントエンドとバックエンドをまとめて一つのアプリとして開発中
- 使用技術：Next.js (App Router), Prisma, Turso, Tailwind CSS, Vercel, (Isomorphic JavaScript)

### 3. [pandoc-jp-docx](https://github.com/kyonenya/pandoc-jp-docx)

Markdown から日本語組版向けの Word 文書を [Pandoc](https://github.com/jgm/pandoc) で生成する GitHub Actions ワークフロー

- 青空文庫記法のルビ、強調の傍点への変換、改ページ・セクション区切りに対応
- 記号の半角幅・全角幅の固定や和欧間アキの補完などWord の日本語組版の癖も後処理で補正
- DOCX から PDF への変換にも対応
- 使用技術：Pandoc, Lua filter, TypeScript, GitHub Actions, Microsoft Graph API

### 4. [yomitoku-slimpdf](https://github.com/kyonenya/yomitoku-slimpdf)

[YomiToku](https://github.com/kotaro-kinoshita/yomitoku) で OCR した検索可能 PDF のファイルサイズを大幅に削減するワークフロー

- 背景のページ画像を白黒の JBIG2 画像に差し替え、OCR のテキスト層を残したままサイズを20分の1以下にする
- 使用技術：Python, uv

### 5. [npm - search summary](https://www.npmjs.com/package/search-summary)

- テキスト検索の結果文字列を生成する util 関数を npm パッケージとして切り出して公開しておいた
  - 1と2のアプリで使用中
- 使用技術：TypeScript, 関数型プログラミング
