# nishi10000 Portfolio

nishi10000のポートフォリオサイトです。ゲーム制作、プロトタイピング、UI制御、電子工作/デバイス制御などの制作実績とスキルをまとめています。

## 概要

- 静的HTML/CSS/JavaScriptのポートフォリオサイト
- WORKS / SKILL / ABOUT / CONTACT セクション構成
- ゲーム、レーザープロジェクター、Max/Unity/Arduino等の制作実績を掲載

## 主なファイル

- `index.html` - トップページ
- `works-template.html` - 個別制作物ページ用テンプレート
- `css/style.css` - メインスタイル
- `css/ress.css` - リセットCSS
- `js/script.js` - ページ内の動き
- `img/` - 画像素材

## ローカルで見る

ビルドは不要です。`index.html` を直接開くか、簡易サーバーを起動します。

```bash
python3 -m http.server 8000
```

```text
http://localhost:8000/
```

## 更新メモ

- 制作実績は `index.html` の `#works` セクションを編集
- スキルは `#skill` セクションを編集
- 画像は `img/` に追加し、相対パスで参照
- OGPやcanonical URLは公開URLに合わせて調整
