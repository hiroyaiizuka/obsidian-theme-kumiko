# テーマ仕様書（SPEC）— 注文書

AI はこのファイルを読んでから `theme.css` を書く。人間は **右側の列だけ** を書き換えれば開発を始められる。

## 1. 基本

| 項目 | 値（ここを書く） |
|---|---|
| テーマ名 | Kumiko <!-- "Obsidian" / "Theme" を含めない。公式一覧と重複不可。manifest.json の name と同じにする --> |
| 用途・世界観 | 和の木工幾何学（組子細工・麻の葉文様）と静かな秩序。木の温もりを感じる地色と青磁色のアクセントで、目が疲れず落ち着いて思考・執筆に向き合える和の空間。 |
| 対応モード | dark and light <!-- 原則 dark and light。片方のみにする時は理由を添える --> |
| 作者 | Hiroya Iizuka <!-- manifest.json の author と同じにする --> |

## 2. 主要カラー（HEX）

| 役割 | 変数 | ダーク | ライト |
|---|---|---|---|
| 背景（ノート本文） | `--background-primary` | `#1d1a16` | `#f6f1e6` |
| 背景（サイドバー・設定） | `--background-secondary` | `#171411` | `#ece3d0` |
| 本文テキスト | `--text-normal` | `#e0d8c9` | `#312d26` |
| 補助テキスト | `--text-muted` | `#a39784` | `#675f52` |
| アクセント | `--interactive-accent` / `--text-accent` | `#8fcbb4` | `#2c6650` |
| テキスト選択範囲 | `--text-selection` | `#8fcbb440` | `#2c665033` |
| 検索ハイライト | `--text-highlight-bg` | `#e0b67933` | `#e9c97a66` |

本文のコントラスト比（本文テキスト × 背景）は WCAG 4.5:1 以上を保つ。

### 拡張カラー（詳細トークン）

`.theme-dark` / `.theme-light` に以下の詳細カラー変数を定義する。

| 役割 | 変数 | ダーク | ライト |
|---|---|---|---|
| 背景（本文サブ） | `--background-primary-alt` | `#171411` | `#ece3d0` |
| 背景（サイドバーサブ） | `--background-secondary-alt` | `#171411` | `#ece3d0` |
| 境界線 | `--background-modifier-border` | `#312b24` | `#d8c8a8` |
| 見出し 1 | `--h1-color` | `#f2e8d4` | `#24201a` |
| 見出し 2 | `--h2-color` | `#e0b679` | `#7a4e1c` |
| 内部リンク | `--link-color` | `#8fcbb4` | `#2c6650` |
| 外部リンク | `--link-external-color` | `#8fcbb4` | `#2c6650` |
| タグ文字色 | `--tag-color` | `#8fcbb4` | `#2c6650` |
| タグ背景色 | `--tag-background` | `#22302a` | `#e3ecdf` |
| 引用ボーダー | `--blockquote-border-color` | `#e0b679` | `#7a4e1c` |
| チェックボックス | `--checkbox-color` | `#8fcbb4` | `#2c6650` |
| コード背景 | `--code-background` | `#171411` | `#ece3d0` |
| コード（キーワード） | `--code-keyword` | `#d0a8e0` | `#6b4a8e` |
| コード（文字列） | `--code-string` | `#bcd08a` | `#4a6214` |
| コード（関数） | `--code-function` | `#95bde0` | `#2c5a86` |
| コード（コメント） | `--code-comment` | `#8a7f6e` | `#7a705e` |

### コールアウト種別カラー

`.callout[data-callout="<type>"]` ごとに以下を適用する。

| 種別 (`data-callout`) | ダーク | ライト |
|---|---|---|
| `note` | `--callout-color: #8fcbb4` | `--callout-color: #2c6650` / `--callout-title-color: #2a614c` |
| `tip` | `--callout-color: #bcd08a` | `--callout-color: #4a6214` |
| `warning` | `--callout-color: #f0a77a` | `--callout-color: #9a4a10` / `--callout-title-color: #92460f` |
| `question` | `--callout-color: #d0a8e0` | `--callout-color: #6b4a8e` |

## 3. 部位ごとの特徴

| 部位 | 特徴（ここを書く） |
|---|---|
| 見出し | H1・H2 に明朝体（`--h1-font` / `--h2-font`: `"Shippori Mincho", "Hiragino Mincho ProN", serif`、太さ `--h1-weight: 700` / `--h2-weight: 700`）を適用。H1 は象牙／墨色（`#f2e8d4` / `#24201a`）、H2 は白木・胡桃色（`#e0b679` / `#7a4e1c`）。H2 は Reading View（`.markdown-rendered h2`）および Live Preview（`.HyperMD-header-2`）の両方に `border-bottom: 1px solid var(--background-modifier-border); padding-bottom: 4px;` の下線を引く。 |
| コールアウト | 角丸 `14px`（`--callout-radius: 14px`）、内側余白 `12px 16px`（`--callout-padding: 12px 16px`）。`note` / `tip` / `warning` / `question` の 4 種別にダーク・ライト個別のアクセント色（ライトの `note` / `warning` は `--callout-title-color` も個別指定）を設定。 |
| タグ | 完全なピル型（`--tag-radius: 999px`）。文字色は青磁アクセント（`--tag-color`: ダーク `#8fcbb4` / ライト `#2c6650`）、背景色は落ち着いた薄緑（`--tag-background`: ダーク `#22302a` / ライト `#e3ecdf`）。 |
| 引用・リンク・チェックボックス・コード | 引用左線は木調の琥珀／胡桃色（`--blockquote-border-color`: ダーク `#e0b679` / ライト `#7a4e1c`）。リンク・外部リンク・チェックボックスは青磁アクセントで統一。コードブロックは `--code-background`（`#171411` / `#ece3d0`）上に、キーワード（藤）・文字列（若草）・関数（浅葱）・コメント（利休鼠）の和色シンタックス配色を適用。 |
| 背景（ノート本文領域のみ） | 組子の麻の葉文様（SVG パターン `40px × 69.28px`）をうすく敷く。適用先は `.markdown-source-view.mod-cm6 .cm-scroller` および `.markdown-reading-view .markdown-preview-view` のみに限定し、設定モーダル・サイドバー・コマンドパレット・Bases 表には透けさせない。 |

### 文字・形状の共通変数（`body` スコープ）

```css
body {
	--h1-font: "Shippori Mincho", "Hiragino Mincho ProN", serif;
	--h2-font: "Shippori Mincho", "Hiragino Mincho ProN", serif;
	--h1-weight: 700;
	--h2-weight: 700;
	--callout-radius: 14px;
	--callout-padding: 12px 16px;
	--tag-radius: 999px;
}
```

### 組子の麻の葉 SVG 背景パターン仕様

- タイルサイズ・`viewBox`: `width="40" height="69.28" viewBox="0 0 40 69.28"`
- 配置ルール:
  - 対象セレクタ: `.markdown-source-view.mod-cm6 .cm-scroller, .markdown-reading-view .markdown-preview-view`
  - `background-image: var(--kumiko-asanoha);`
  - `background-size: 40px 69.28px;`
  - `background-attachment: local;`
- SVG 線属性: `fill="none" stroke-width="1"`
  - ダーク（`.theme-dark`）: `stroke="#e0b679"` / `stroke-opacity="0.17"`
  - ライト（`.theme-light`）: `stroke="#a8875a"` / `stroke-opacity="0.28"`
- SVG `<path d="...">`:
  `M0 0H40M0 34.64H40M0 69.28H40M0 0L40 69.28M40 0L0 69.28M20 11.55L0 0M20 11.55L40 0M20 11.55L20 34.64M0 23.09L0 0M0 23.09L20 34.64M0 23.09L-20 34.64M40 23.09L40 0M40 23.09L20 34.64M40 23.09L60 34.64M20 57.74L20 34.64M20 57.74L0 69.28M20 57.74L40 69.28M0 46.19L-20 34.64M0 46.19L20 34.64M0 46.19L0 69.28M40 46.19L20 34.64M40 46.19L60 34.64M40 46.19L40 69.28`
- データ URI 定義（`--kumiko-asanoha`）:
  - `.theme-dark`: `url("data:image/svg+xml,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20width%3D%2240%22%20height%3D%2269.28%22%20viewBox%3D%220%200%2040%2069.28%22%3E%3Cg%20fill%3D%22none%22%20stroke%3D%22%23e0b679%22%20stroke-opacity%3D%220.17%22%20stroke-width%3D%221%22%3E%3Cpath%20d%3D%22M0%200H40M0%2034.64H40M0%2069.28H40M0%200L40%2069.28M40%200L0%2069.28M20%2011.55L0%200M20%2011.55L40%200M20%2011.55L20%2034.64M0%2023.09L0%200M0%2023.09L20%2034.64M0%2023.09L-20%2034.64M40%2023.09L40%200M40%2023.09L20%2034.64M40%2023.09L60%2034.64M20%2057.74L20%2034.64M20%2057.74L0%2069.28M20%2057.74L40%2069.28M0%2046.19L-20%2034.64M0%2046.19L20%2034.64M0%2046.19L0%2069.28M40%2046.19L20%2034.64M40%2046.19L60%2034.64M40%2046.19L40%2069.28%22%2F%3E%3C%2Fg%3E%3C%2Fsvg%3E")`
  - `.theme-light`: `url("data:image/svg+xml,%3Csvg%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%20width%3D%2240%22%20height%3D%2269.28%22%20viewBox%3D%220%200%2040%2069.28%22%3E%3Cg%20fill%3D%22none%22%20stroke%3D%22%23a8875a%22%20stroke-opacity%3D%220.28%22%20stroke-width%3D%221%22%3E%3Cpath%20d%3D%22M0%200H40M0%2034.64H40M0%2069.28H40M0%200L40%2069.28M40%200L0%2069.28M20%2011.55L0%200M20%2011.55L40%200M20%2011.55L20%2034.64M0%2023.09L0%200M0%2023.09L20%2034.64M0%2023.09L-20%2034.64M40%2023.09L40%200M40%2023.09L20%2034.64M40%2023.09L60%2034.64M20%2057.74L20%2034.64M20%2057.74L0%2069.28M20%2057.74L40%2069.28M0%2046.19L-20%2034.64M0%2046.19L20%2034.64M0%2046.19L0%2069.28M40%2046.19L20%2034.64M40%2046.19L60%2034.64M40%2046.19L40%2069.28%22%2F%3E%3C%2Fg%3E%3C%2Fsvg%3E")`

## 4. 規約（再掲・変更不可）

- 深い DOM セレクタ・`.svelte-*`、`!important`、`:has()`、色名直書きは禁止（`npm run lint` で止まる）。
- 日本語フォントの Base64 埋め込み禁止。`font-family` の末尾はシステムフォント（`var(--default-font)` 等）に戻す。
- 詳しい約束は `AGENTS.md`、検証ノートは `test/KitchenSink.md`。
