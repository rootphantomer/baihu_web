# 白鵠アニメーション公式サイト

<div align="center">

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.zh-TW.md">繁體中文</a> ·
  <strong>日本語</strong>
</p>

![Vue 3](https://img.shields.io/badge/Vue-3.5-4FC08D?logo=vue.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8.0-646CFF?logo=vite&logoColor=white)
![Code License](https://img.shields.io/badge/code-MIT-blue)
![Content License](https://img.shields.io/badge/content-Private-red)

**杭州白鵠アニメーション株式会社公式サイト** — 日本式ミニマルデザインによるアニメ制作スタジオのオンライン名刺

[🌐 オンラインプレビュー](https://www.baihu-animation.com) · [📖 デザインドキュメント](DESIGN.md)

</div>

---

## 📋 プロジェクト概要

白鵠アニメーション（Baihu Animation）は、杭州に拠点を置く日本式2Dアニメーション制作スタジオです。中核メンバーは Sunrise、MAPPA、J.C.STAFF など日本のトップアニメーションスタジオ出身です。

本サイトは**日本式ミニマリズム**のデザイン理念を採用し、極限まで抑えたビジュアル言語で専門的な信頼感を醸成しています。ターゲットは日本のアニメ制作会社およびパートナー企業です。簡体字中国語、繁体字中国語、英語、日本語の4言語に対応し、作品展示、会社概要、ニュース、採用情報などの機能を提供します。

### ✨ 主な特徴

- 🎨 **日本式ミニマルデザイン** — 伝統的な書道と和風活版印刷に影響を受け、余白をふんだんに使い、タイポグラフィが主役
- 🌍 **多言語国際化** — zh-CN / zh-TW / en-US / ja-JP の4言語、自社開発の軽量 i18n（実行時依存ゼロ）
- 🌓 **ダーク / ライトテーマ** — システム設定に追従し手動切り替えも可能、選択は localStorage に永続化
- 📱 **完全レスポンシブ** — Desktop First、デスクトップ基準サイズ 10px、大型画面では `calc(100vw / 192)` で拡大
- ⚡ **オンデマンド読み込み** — ルート単位の遅延読み込み + 手動チャンク分割（vendor / libs）、トップページ gzip 約 69 KB
- 🔍 **SEO 標準装備** — ページごとに独立した title/description、OG/Twitter および JSON-LD 構造化データを自動注入
- 🎭 **抑制の効いたモーション** — 統一されたイージングカーブ、過度な演出なし

---

## 🖼️ サイトプレビュー

<p align="center">
  <img src="docs/screenshots/home-dark.png" alt="白鵠アニメーション公式サイト トップページ（ダークテーマ）" width="49%">
  <img src="docs/screenshots/home-light.png" alt="白鵠アニメーション公式サイト トップページ（ライトテーマ）" width="49%">
</p>

---

## 🛠️ 技術スタック

### 実行時依存

| 依存 | バージョン | 説明 |
| --- | --- | --- |
| [Vue](https://vuejs.org/) | ^3.5.32 | Composition API，`<script setup>` |
| [Vue Router](https://router.vuejs.org/) | ^5.0.4 | **History モード**、Cloudflare Workers SPA fallback |
| [normalize.css](https://necolas.github.io/normalize.css/) | ^8.0.1 | CSS リセット |

> **国際化は自社実装**であり、vue-i18n には依存しません。中核ロジックは `src/composables/useI18n.ts` にあり、Vue プラグインとして注入されます
> （`src/plugins/simple-i18n.ts`）、API は vue-i18n の使用感に準拠しています。採用理由：4言語・キー数は管理可能で、
> 30+ KB の実行時・コンパイル時依存を導入する必要がないためです。

### 開発依存

| 依存 | バージョン | 説明 |
| --- | --- | --- |
| [Vite](https://vite.dev/) | ^8.0.8 | ビルドツール |
| TypeScript | ~6.0.2 | 型システム |
| [Sass](https://sass-lang.com/) | ^1.99.0 | スタイルプリプロセッサ（`lang="scss"`） |
| [vue-tsc](https://github.com/vuejs/language-tools) | ^3.2.6 | SFC 型チェック |
| ESLint | ^10.2.0 | コード検査（flat config） |
| Prettier | 3.8.2 | コードフォーマット |
| vite-plugin-vue-devtools | ^8.1.1 | 開発環境のみ読み込み |

### デザイン関連リソース

- **フォント**：Google Fonts（`Shippori Mincho` / `Noto Serif SC` / `DM Sans` / `Noto Sans SC` / `DM Mono`）を
  `src/App.vue` で `@import` により読み込み；`index.html` に `preconnect` を設定し接続を事前確立
- **アイコン**：インライン SVG + `src/assets/sns/` の静的アイコン
- **自動インポートなし**：`unplugin-auto-import` / `unplugin-vue-components` は未使用、依存はすべて明示的に `import`

---

## 📁 プロジェクト構成

```
baihu_web/
├── .github/workflows/       # CI：ci.yml（チェック+ビルド）、size.yml（成果物サイズ）、auto-release.yml
├── public/                  # favicon.ico、robots.txt、sitemap.xml
├── src/
│   ├── assets/              # 静的リソース（logo、favicon、sns アイコン）
│   │   └── sns/             # SNS プラットフォームアイコン
│   ├── components/          # グローバルコンポーネント
│   │   ├── HeaderComponent.vue
│   │   ├── FooterComponent.vue
│   │   └── home/            # トップページのセクションコンポーネント
│   │       ├── HeroSection.vue
│   │       ├── MarqueeSection.vue
│   │       ├── ServicesSection.vue
│   │       ├── FeaturedWorksSection.vue
│   │       ├── AboutPreviewSection.vue
│   │       └── RecruitCta.vue
│   ├── composables/         # コンポーザブル
│   │   ├── useI18n.ts       # 軽量 i18n コア（リアクティブ locale、t()、フォールバック）
│   │   ├── useTheme.ts      # ダーク/ライトテーマの切り替えと永続化
│   │   ├── useSeoMeta.ts    # meta / OG / canonical / hreflang / JSON-LD 注入
│   │   └── useRouterPrefetch.ts # ルート単位のプリフェッチ
│   ├── data/                # 静的データ
│   │   ├── works.ts         # 参加作品
│   │   ├── news.ts          # ニュース
│   │   ├── recruitment.ts   # 募集職種
│   │   └── nav.ts           # ナビゲーション構成
│   ├── locales/             # 言語パック（各約 270 行）
│   │   ├── zh-CN.ts         # 簡体字中国語
│   │   ├── zh-TW.ts         # 繁体字中国語
│   │   ├── en-US.ts         # 英語
│   │   └── ja-JP.ts         # 日本語
│   ├── plugins/
│   │   └── simple-i18n.ts   # i18n Vue プラグイン（$t / $locale / provide を注入）
│   ├── router/index.ts      # ルート定義 + ページ別 SEO メタデータ + スクロール挙動
│   ├── types/               # 型定義とモジュール拡張
│   ├── views/               # ページコンポーネント（すべて遅延読み込み）
│   │   ├── HomeView.vue
│   │   ├── WorksView.vue
│   │   ├── AboutView.vue
│   │   ├── NewsView.vue
│   │   ├── JoinView.vue
│   │   ├── ContactView.vue
│   │   └── NotFoundView.vue
│   ├── App.vue              # ルートコンポーネント（Design Tokens、グローバルスタイル、フォント読み込み）
│   └── main.ts              # アプリケーションエントリ
├── BUILD.md                 # ビルド・デプロイ手順
├── DESIGN.md                # デザイン仕様
├── RULES.md                 # コード規約
├── CLAUDE.md                # AI アシスタント用コンテキスト
├── I18N_MIGRATION.md        # 国際化移行の説明
├── index.html               # HTML テンプレート（SEO meta、フォント preconnect、JSON-LD）
├── wrangler.jsonc           # Cloudflare Workers 設定（SPA fallback）
├── worker.js                # Cloudflare Workers 静的アセットエントリ
├── vite.config.ts           # Vite 設定
└── package.json
```

---

## 🚀 クイックスタート

### 動作環境

- **Node.js >= 22**
- **Yarn 1.22.x**（リポジトリで `yarn@1.22.22` に固定、npm との混在不可）

### 依存関係のインストール

```bash
yarn install
```

> 初回インストールでネットワークタイムアウトが発生する場合は、一時的にプロキシ経由で実行できます：
> `HTTP_PROXY=http://127.0.0.1:7892 HTTPS_PROXY=http://127.0.0.1:7892 yarn install`

### 開発モード

```bash
yarn dev
```

http://localhost:5173 にアクセスしてください。開発環境では Vue DevTools が自動的に読み込まれます。

### 本番ビルド

```bash
# 型チェック + ビルド（推奨、CI と同一）
yarn build

# ビルドのみ、型チェックをスキップ
yarn build-only

# ビルド成果物をローカルでプレビュー
yarn preview
```

ビルド成果物は `dist/` に出力され、ファイル名に 8 桁のコンテンツハッシュが付与されるため長期キャッシュに適しています。

### コード品質

```bash
yarn lint         # ESLint チェックと自動修正
yarn format       # Prettier で src/ をフォーマット
yarn type-check   # 型チェックのみ
```

### クリーン

```bash
yarn clean        # dist/ を削除
yarn clean:node   # node_modules/ を削除
```

---

## 🎨 デザイン仕様

> デザイン変数の唯一の定義元は **`src/App.vue` の `<style>` セクション**（Design Tokens）です。スタイルを変更する際はこちらを基準にしてください。

### カラーシステム

```css
:root,
[data-theme='dark'] {
  --c-bg: #0a0a0a;         /* メイン背景：ほぼ純黒 */
  --c-surface: #111111;    /* カード / セクションの表面 */
  --c-surface-2: #181818;  /* 二次表面 */
  --c-border: #242424;     /* 区切り線 / ボーダー */
  --c-muted: #444444;      /* プレースホルダー文字 */
  --c-secondary: #888888;  /* 補助説明文字 */
  --c-primary: #e8e4dc;    /* メイン文字：温かみのあるオフホワイト */
  --c-accent: #c4a35a;     /* アクセントカラー：ブロンズゴールド */
  --c-accent-hover: #d4b36a;
}

[data-theme='light'] {
  --c-bg: #ffffff;
  --c-surface: #f7f7f5;
  --c-border: #e2e2df;
  --c-primary: #1a1a1a;
  /* accent はダークテーマと同一 */
}
```

> ⚠️ 変数プレフィックスは `--c-*` であり、`--color-*` ではありません。

### タイポグラフィ

| 用途 | 変数 | フォントスタック | ウェイト |
| --- | --- | --- | --- |
| 表示 / 見出し | `--font-display` | `Shippori Mincho`, `Noto Serif SC`, serif | 300 / 400 / 600 |
| 本文 / ナビゲーション | `--font-body` | `DM Sans`, `Noto Sans SC`, sans-serif | 200 / 300 / 400 |
| ラベル / 数字 | `--font-mono` | `DM Mono`, monospace | 300 / 400 |

### レスポンシブ拡大

デスクトップでは 10px を基準サイズとし、1920px 以上ではビューポート幅に応じて線形に拡大します。rem 単位と組み合わせることでサイト全体を等比でレスポンシブ化しています：

```css
html {
  font-size: 10px;
}

@media (min-width: 1920px) {
  html {
    font-size: calc(100vw / 192);
  }
}
```

### モーション

| Token | 値 | 用途 |
| --- | --- | --- |
| `--duration-fast` | `200ms` | hover、カラー遷移 |
| `--duration-base` | `600ms` | セクション登場 |
| `--duration-slow` | `1000ms` | Hero 登場 |
| `--ease-out` | `cubic-bezier(0.16, 1, 0.3, 1)` | 統一イージング |

マーキーには `35s linear infinite` を使用し、バウンス・回転・拡大登場などの過度なモーションは使用していません。

詳細仕様は [DESIGN.md](DESIGN.md) を参照してください。

---

## 📄 ルーティング

History モード（`createWebHistory`）を採用し、Cloudflare Workers の
`not_found_handling: "single-page-application"` により `index.html` へフォールバックします。

| パス | 名称 | ページ | 遅延読み込み |
| --- | --- | --- | --- |
| `/` | home | ホーム | ✅ |
| `/works` | works | 参加作品 | ✅ |
| `/about` | about | 会社概要 | ✅ |
| `/news` | news | ニュース | ✅ |
| `/join` | join | 採用情報 | ✅ |
| `/contact` | contact | お問い合わせ | ✅ |
| `/*` | not-found | 404 フォールバック | ✅ |

各ルートは `src/router/index.ts` の `PAGE_SEO` に独立した SEO メタデータを持ち、ルート切り替え時に `setupRouterSeo` が自動的に `document` へ注入します。

> 共有画像は `public/og-image.png`（1200×630）に統一しています。ページごとに分ける場合は `/og-*.jpg`
> を追加し、`PAGE_SEO` の `ogImage` を更新してください。
>
---

## 🌍 国際化

### 言語検出の優先順位

1. URL クエリパラメータ `?lang=ja-JP`（共有・SEO 向け）
2. `localStorage` に永続化されたユーザー選択
3. ブラウザ言語（`navigator.language`）
   - `zh-*` かつ `Hant` / `TW` / `HK` を含む → `zh-TW`、それ以外 → `zh-CN`
   - `ja-*` → `ja-JP`、`en-*` → `en-US`
4. デフォルト `zh-CN` へフォールバック

翻訳キーが欠落している場合は `zh-CN` にフォールバックします。ユーザーが言語を切り替えると `localStorage` に書き込まれ、ブラウザ検出より優先されます。

### コンポーネントでの使用方法

```vue
<script setup lang="ts">
import { useI18n } from '@/plugins/simple-i18n'

const { t, locale, setLocale } = useI18n()
</script>

<template>
  <h1>{{ t('home.hero.title') }}</h1>
  <button @click="setLocale('ja-JP')">日本語</button>
</template>
```

`<script setup>` 内では、注入されたグローバルプロパティ `$t` / `$locale` / `$setLocale` を直接利用することもできます。

### 新しい言語の追加

1. `src/locales/` に言語ファイルを新規作成し、既存の構造をコピーして翻訳（キーは `zh-CN.ts` と一致させる）
2. `src/composables/useI18n.ts` の3箇所に登録：インポート、`messages` マップ、`LOCALE_ORDER` / `LOCALE_LABEL`
3. `Locale` ユニオン型は `src/composables/useI18n.ts` で定義されているため、新言語に合わせて拡張
4. 新しい言語パックに `seo.*` を追加し、その言語の title / description / canonical / hreflang に対応

---

## 🔧 設定

### Vite（`vite.config.ts`）

| 設定 | 値 | 説明 |
| --- | --- | --- |
| `base` | `'/'` | Cloudflare Workers ルートパスへのデプロイ |
| `target` | `'esnext'` | ビルドターゲットはモダンブラウザ |
| `cssTarget` | `'es2022'` | CSS 構文のダウングレード目標 |
| `assetsInclude` | `['**/*.png', '**/*.svg']` | 追加で認識する静的アセット |
| `manualChunks` | `vendor` / `libs` | Vue エコシステムとその他のサードパーティ製ライブラリのチャンク分割 |

### TypeScript

- `tsconfig.json` — ルート設定、以下の2つのサブ設定を参照
- `tsconfig.app.json` — アプリケーションコード
- `tsconfig.node.json` — Vite / ESLint など Node 側

### ブラウザ互換性

ビルドターゲットは `vite.config.ts` の `build.target` / `cssTarget` で制御され、現在はモダンブラウザ向けです。

---

## 📦 デプロイ

ビルド成果物は純粋な静的ファイルであり、`dist/` をそのままホスティングできます：

- **Vercel / Netlify** — Vite プロジェクトを自動認識、設定不要
- **GitHub Pages** — リポジトリの `gh-pages` ブランチと `auto-release.yml` を参照
- **Cloudflare Workers** — リポジトリ内の `wrangler.jsonc` + `worker.js` を使用、History ルートのフォールバックに対応
- **正規ドメイン** — `baihu-animation.com` を `www.baihu-animation.com` へ 301 リダイレクト
- **Nginx** — `dist/` を指定し gzip を有効化

History モードには SPA fallback が必要です。Cloudflare Workers では `wrangler.jsonc` で設定済みです。Nginx の設定例：

```nginx
server {
    listen 80;
    server_name baihu-animation.com;
    root /var/www/baihu_web/dist;
    index index.html;

    gzip on;
    gzip_types text/css application/javascript image/svg+xml;

    location / {
        try_files $uri $uri/ /index.html;
    }

    # ハッシュ付きの成果物は長期キャッシュ可能
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

---

## 🔄 CI/CD

| ワークフロー | トリガー | 内容 |
| --- | --- | --- |
| `ci.yml` | push / PR → `master` | Node 22 + yarn キャッシュ、順に `type-check`、`lint:check`、`format:check`、`build` を実行 |
| `size.yml` | PR | 成果物サイズの監視 |
| `auto-release.yml` | tag | ビルドとリリース |

PR は `check` と `size` の2つのチェックを通過する必要があります。

---

## 🤝 開発規約

- **コンポーネント**：PascalCase（`HeroSection.vue`）
- **コンポーザブル**：`use` プレフィックス（`useTheme.ts`）
- **通常ファイル**：kebab-case
- **変数 / 関数**：camelCase
- **コミットメッセージ**：Conventional Commits（例：`fix(deps): ...`、`feat(home): ...`）
- **スタイル**：`<style lang="scss">`、色は必ず `--c-*` 変数を参照し、色値を直接記述しない
- **型安全**：すべてのコードが `yarn type-check` と `yarn lint` を通過すること

---

## 📞 お問い合わせ

- **メール**：baihu_animation@163.com
- **住所**：浙江省杭州市滨江区长河街道齐飞路 350 号 圆伦大厦 A 座 1901
- **営業時間**：月曜日〜金曜日 10:00 – 19:00（JST / CST）

---

## 📄 ライセンス

本プロジェクトは**階層型ライセンス**を採用しています（完全な条項は [LICENSE](LICENSE) を参照）：ソースコードは MIT ライセンスで公開され、作品画像・ブランド・文章などのコンテンツは私有のままです。

### ソースコード（MIT License）

以下の「コンテンツ」に列挙されたリソースを除き、本リポジトリのソースコード（Vue / TypeScript / スタイル / ビルド・デプロイスクリプト）は MIT ライセンスに基づいて提供されます。

Copyright (c) 2026 杭州白鹄动画有限公司

```text
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

### コンテンツ（私有・無断転載禁止）

以下のリソースは上記 MIT ライセンスの対象外であり、白鵠アニメーションまたは各権利者に帰属します。書面による許可なく複製・改変・再配布することはできません：

- **作品画像および作品名**：`src/data/works.ts`、`src/components/home/FeaturedWorksSection.vue` が参照する `photos.baihu-animation.com` の作品画像およびサードパーティ製アニメ作品名
- **ブランド識別**：`src/assets/logo.png`、`public/logo.png`、`public/og-image.png` などのロゴ、アイコン、ビジュアルデザイン
- **サイトの文章および資料**：`src/locales/` の会社概要、ニュース、採用情報など、および本 README 内のサイトスクリーンショットと紹介内容

© 2025 杭州白鹄动画有限公司

---

<div align="center">

**一コマ一コマに命を宿す。**

Made with ❤️ by Baihu Animation Team

</div>
