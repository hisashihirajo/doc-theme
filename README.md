# doc-theme

天織姫/共通 HTMLドキュメントのデザインシステム（単一CSS）。

- 配布(CDN, FontAwesome方式): `https://cdn.jsdelivr.net/gh/hisashihirajo/doc-theme@1/doc-theme.css`
- 使い方:
  ```html
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/hisashihirajo/doc-theme@1/doc-theme.css">
  <div class="doc" data-doc-theme="navy"><div class="wrap"> …本文… </div></div>
  ```
- テーマ: `data-doc-theme` = navy / warm / mono
- ブロック枠: `<div class="cb" data-variant="info|note|guard|success|soul|accent|quote|card">`
- バッジ: `<span class="bdg" data-color="blue|green|amber|red|gray">`

CSSの定義元(生成元): 天織姫リポジトリ `src/services/docThemes.ts`（`npm run gen:doc-theme`）。
更新時はここへ反映し新しいタグ(v1.x.x)を打つ。
