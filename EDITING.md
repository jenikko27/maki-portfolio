# 素材・文章を追加する場所

## ページ構成

- `index.html`：TOP。制作実績5分類 → 担当できること → 自分について
- `works/index.html`：制作実績5分類の一覧
- `works/sweets-ec.html`：洋菓子ECのまとめ
- `works/hr.html`：転職サイトのひな形
- `works/point-site.html`：ポイントサイトのひな形
- `works/banner.html`：バナーギャラリー
- `works/beginner.html`：Figma・イラストなどの学習・自主制作

`renewal.html`、`lp.html`、`product.html`、`gallery.html`は従来URLとして残しています。元の作品・説明文を削除せず、洋菓子ECのまとめからリンクしています。

## 準備中のページに画像を入れる

1. 転職サイトなら `images/works/hr/`、ポイントサイトなら `images/works/point-site/` へ画像を追加。
2. HTML内の `MATERIAL SLOT` コメントの下にある `<div class="material-slot">…</div>` を、以下のように差し替え。

```html
<figure>
  <img src="../images/works/hr/desktop.jpg" alt="転職サイトのPC画面" width="1440" height="900" loading="lazy">
  <figcaption>制作したPC画面</figcaption>
</figure>
```

widthとheightは画像の実寸へ変更。画像名は半角英数字とハイフンを推奨。

3. `pending-copy` の「掲載予定の内容」を、実際の概要・担当範囲・制作時期・工夫の説明に差し替え。
4. 公開できる内容になったら「掲載準備中」と案内文を削除。
5. TOPと一覧ページにも同じ作品のサムネイル・説明があるので、両方更新。`.project-placeholder` を画像へ置き換え、`project-status` とリンク文言を更新。

## Figma・イラスト

`works/beginner.html` の `FIGMA MATERIAL SLOT` / `ILLUSTRATION MATERIAL SLOT` が追加位置です。各作品に使用ツール・学習した内容・制作時期を添え、実務実績と混同しない表記を残してください。素材用フォルダーは `images/works/beginner/` です。

## バナー

`works/banner.html` の `.banner-grid` 内で `<figure>…</figure>` を複製します。画像を拡大する場合は、`data-full` と `img` の `src` を両方変更してください。

## デザイン

共有スタイルは `css/portfolio.css`、今回の一覧・各カテゴリー・素材枠のスタイルは `css/works.css` に分けています。JavaScriptの追加はありません。

## 確認

TOP・一覧・各カテゴリー・従来の詳細ページのリンク、PC/スマホ幅、画像の読み込みと拡大、メニューを確認してから反映してください。
