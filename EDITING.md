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

`works/banner.html` の `.banner-grid` 内で `<figure>…</figure>` を複製します。画像リンクの `href` は作品ごとの詳細ページへ、`img` の `src` はバナー素材へ指定します。TOPのバナー画像も、同じ詳細ページにリンクします。

## デザイン

共有スタイルは `css/portfolio.css`、今回の一覧・各カテゴリー・素材枠のスタイルは `css/works.css` に分けています。JavaScriptの追加はありません。

## 確認

TOP・一覧・各カテゴリー・従来の詳細ページのリンク、PC/スマホ幅、画像の読み込みと拡大、メニューを確認してから反映してください。

## TOPのレイアウトと画像

TOP専用の配置・色・余白は `css/home.css` で調整します。他のページには読み込んでいません。

- ヘッダー画像：`css/home.css` の `.home-masthead` にある背景画像URLを変更。
- プロフィール写真：`index.html` の `PROFILE PHOTO` コメント直下の枠を、`<img class="profile-image" src="images/profile.jpg" alt="後藤麻紀" width="300" height="300">` などに変更。実際の画像も配置してください。
- TOPのバナー6点：`index.html` の `.home-banner-grid` 内の画像URLと説明を変更。
- 自己紹介とスキルはPCで左右、スマホで縦に表示。WebサイトとバナーはPCで3列、スマホで1列です。

BLOG・CONTACTは追加していません。経歴は「これまでの経歴を見る」から開けます。

## 作品詳細ページ

`css/detail.css` が詳細ページの共通スタイルです。中央1カラムで「作品名→メイン画像→この作品について→説明・工夫→一覧へ戻る」の順に配置しています。既存の詳細ページ内の比較画像は、引き続き拡大できます。

- サイト改修：`works/renewal.html`
- チーズケーキLP：`works/lp.html`
- 商品画像：`works/product.html`
- 転職サイト・ポイントサイト：`works/hr.html` / `works/point-site.html`（素材・説明は準備中）
- バナー8作品：`works/banner-*.html`

バナーの個別ページは `.case-main-image` の画像、`.case-overview` の制作概要、`BANNER NOTES` コメント後の制作意図・工夫を編集します。バナーごとの担当範囲や制作時期を確認して追記し、「追記予定」を削除してください。数字の成果や未確認の担当内容は追加していません。

新規作品は同種の詳細HTMLを複製し、title・description・h1・パンくず・画像・説明・戻り先を更新。TOPまたは一覧の画像リンクをその新規ページへ向けます。
