# 白鵠動畫官方網站

<div align="center">

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.zh-CN.md">簡體中文</a> ·
  <strong>繁體中文</strong> ·
  <a href="README.ja-JP.md">日本語</a>
</p>

![Vue 3](https://img.shields.io/badge/Vue-3.5-4FC08D?logo=vue.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8.0-646CFF?logo=vite&logoColor=white)
![Code License](https://img.shields.io/badge/code-MIT-blue)
![Content License](https://img.shields.io/badge/content-Private-red)

**杭州白鵠動畫有限公司官方網站** — 日式極簡風格的動畫製作工作室線上名片

[🌐 線上預覽](https://www.baihu-animation.com) · [📖 設計文件](DESIGN.md)

</div>

---

## 📋 專案簡介

白鵠動畫（Baihu Animation）是一家位於杭州的日式二維動畫製作工作室，核心成員來自 Sunrise、MAPPA、J.C.STAFF 等日本頂級動畫公司。

本網站採用**日系極簡主義**設計理念，以極克制的視覺語言建立專業信任感，目標受眾為日本動畫製作公司及合作伙伴。網站支援簡體中文、繁體中文、英文、日文四種語言，提供作品展示、公司介紹、新聞動態、人才招聘等功能。

### ✨ 核心特性

- 🎨 **日系極簡設計** — 受傳統書道與日式活版印刷影響，大量留白，字型即主角
- 🌍 **多語言國際化** — zh-CN / zh-TW / en-US / ja-JP 四語，自研輕量 i18n（零執行時依賴）
- 🌓 **明暗雙主題** — 跟隨系統偏好並可手動切換，選擇持久化到 localStorage
- 📱 **完全響應式** — Desktop First，桌面端 10px 基準字號，超大屏按 `calc(100vw / 192)` 縮放
- ⚡ **按需載入** — 路由級懶載入 + 手動分包（vendor / libs），首頁 gzip 約 69 KB
- 🔍 **SEO 內建** — 每頁獨立 title/description，自動注入 OG/Twitter 與 JSON-LD 結構化資料
- 🎭 **剋制動效** — 統一緩動曲線，無過度表演

---

## 🖼️ 網站預覽

<p align="center">
  <img src="docs/screenshots/home-dark.png" alt="白鵠動畫官網首頁（深色主題）" width="49%">
  <img src="docs/screenshots/home-light.png" alt="白鵠動畫官網首頁（淺色主題）" width="49%">
</p>

---

## 🛠️ 技術棧

### 執行時依賴

| 依賴 | 版本 | 說明 |
| --- | --- | --- |
| [Vue](https://vuejs.org/) | ^3.5.32 | Composition API，`<script setup>` |
| [Vue Router](https://router.vuejs.org/) | ^5.0.4 | **History 模式**，Cloudflare Workers SPA fallback |
| [normalize.css](https://necolas.github.io/normalize.css/) | ^8.0.1 | CSS 重置 |

> **國際化為自研實現**，不依賴 vue-i18n。核心邏輯在 `src/composables/useI18n.ts`，以 Vue 外掛形式注入
> （`src/plugins/simple-i18n.ts`），API 相容 vue-i18n 的使用習慣。選型理由：四語言、鍵數量可控，
> 無需引入 30+ KB 執行時與編譯期依賴。

### 開發依賴

| 依賴 | 版本 | 說明 |
| --- | --- | --- |
| [Vite](https://vite.dev/) | ^8.0.8 | 構建工具 |
| TypeScript | ~6.0.2 | 型別系統 |
| [Sass](https://sass-lang.com/) | ^1.99.0 | 樣式預處理（`lang="scss"`） |
| [vue-tsc](https://github.com/vuejs/language-tools) | ^3.2.6 | SFC 型別檢查 |
| ESLint | ^10.2.0 | 程式碼檢查（flat config） |
| Prettier | 3.8.2 | 程式碼格式化 |
| vite-plugin-vue-devtools | ^8.1.1 | 僅開發環境載入 |

### 設計相關資源

- **字型**：Google Fonts（`Shippori Mincho` / `Noto Serif SC` / `DM Sans` / `Noto Sans SC` / `DM Mono`），
  在 `src/App.vue` 中透過 `@import` 引入；`index.html` 已配置 `preconnect` 提前建連
- **圖示**：內聯 SVG + `src/assets/sns/` 靜態圖示
- **無自動匯入**：未使用 `unplugin-auto-import` / `unplugin-vue-components`，依賴均顯式 `import`

---

## 📁 專案結構

```
baihu_web/
├── .github/workflows/       # CI：ci.yml（檢查+構建）、size.yml（產物體積）、auto-release.yml
├── public/                  # favicon.ico、robots.txt、sitemap.xml
├── src/
│   ├── assets/              # 靜態資源（logo、favicon、sns 圖示）
│   │   └── sns/             # 社交平臺圖示
│   ├── components/          # 全域性元件
│   │   ├── HeaderComponent.vue
│   │   ├── FooterComponent.vue
│   │   └── home/            # 首頁區塊元件
│   │       ├── HeroSection.vue
│   │       ├── MarqueeSection.vue
│   │       ├── ServicesSection.vue
│   │       ├── FeaturedWorksSection.vue
│   │       ├── AboutPreviewSection.vue
│   │       └── RecruitCta.vue
│   ├── composables/         # 組合式函式
│   │   ├── useI18n.ts       # 輕量 i18n 核心（響應式 locale、t()、回退）
│   │   ├── useTheme.ts      # 明暗主題切換與持久化
│   │   ├── useSeoMeta.ts    # meta / OG / canonical / hreflang / JSON-LD 注入
│   │   └── useRouterPrefetch.ts # 路由級預取
│   ├── data/                # 靜態資料
│   │   ├── works.ts         # 參與作品
│   │   ├── news.ts          # 新聞動態
│   │   ├── recruitment.ts   # 招聘崗位
│   │   └── nav.ts           # 導航結構
│   ├── locales/             # 語言包（各約 270 行）
│   │   ├── zh-CN.ts         # 簡體中文
│   │   ├── zh-TW.ts         # 繁體中文
│   │   ├── en-US.ts         # 英文
│   │   └── ja-JP.ts         # 日文
│   ├── plugins/
│   │   └── simple-i18n.ts   # i18n Vue 外掛（注入 $t / $locale / provide）
│   ├── router/index.ts      # 路由表 + 每頁 SEO 後設資料 + 滾動行為
│   ├── types/               # 型別宣告與模組擴充套件
│   ├── views/               # 頁面元件（均懶載入）
│   │   ├── HomeView.vue
│   │   ├── WorksView.vue
│   │   ├── AboutView.vue
│   │   ├── NewsView.vue
│   │   ├── JoinView.vue
│   │   ├── ContactView.vue
│   │   └── NotFoundView.vue
│   ├── App.vue              # 根元件（Design Tokens、全域性樣式、字型載入）
│   └── main.ts              # 應用入口
├── BUILD.md                 # 構建與部署說明
├── DESIGN.md                # 設計規範
├── RULES.md                 # 程式碼規範約定
├── CLAUDE.md                # AI 助手上下文
├── I18N_MIGRATION.md        # 國際化遷移說明
├── index.html               # HTML 模板（含 SEO meta、字型預連線、JSON-LD）
├── wrangler.jsonc           # Cloudflare Workers 配置（SPA fallback）
├── worker.js                # Cloudflare Workers 靜態資源入口
├── vite.config.ts           # Vite 配置
└── package.json
```

---

## 🚀 快速開始

### 環境要求

- **Node.js >= 22**
- **Yarn 1.22.x**（倉庫鎖定 `yarn@1.22.22`，請勿混用 npm）

### 安裝依賴

```bash
yarn install
```

> 首次安裝若報網路超時，可臨時走代理：
> `HTTP_PROXY=http://127.0.0.1:7892 HTTPS_PROXY=http://127.0.0.1:7892 yarn install`

### 開發模式

```bash
yarn dev
```

訪問 http://localhost:5173 。開發環境會自動載入 Vue DevTools。

### 生產構建

```bash
# 型別檢查 + 構建（推薦，與 CI 一致）
yarn build

# 僅構建，跳過型別檢查
yarn build-only

# 本地預覽構建產物
yarn preview
```

構建產物輸出到 `dist/`，產物檔名帶 8 位內容雜湊，便於長期快取。

### 程式碼質量

```bash
yarn lint         # ESLint 檢查並自動修復
yarn format       # Prettier 格式化 src/
yarn type-check   # 僅型別檢查
```

### 清理

```bash
yarn clean        # 刪除 dist/
yarn clean:node   # 刪除 node_modules/
```

---

## 🎨 設計規範

> 設計變數的唯一權威定義在 **`src/App.vue` 的 `<style>` 段**（Design Tokens）。修改樣式請以該處為準。

### 色彩系統

```css
:root,
[data-theme='dark'] {
  --c-bg: #0a0a0a;         /* 主背景：近乎純黑 */
  --c-surface: #111111;    /* 卡片 / 區塊表面 */
  --c-surface-2: #181818;  /* 次級表面 */
  --c-border: #242424;     /* 分割線 / 邊框 */
  --c-muted: #444444;      /* 佔位文字 */
  --c-secondary: #888888;  /* 輔助說明文字 */
  --c-primary: #e8e4dc;    /* 主文字：暖調米白 */
  --c-accent: #c4a35a;     /* 點綴色：古銅金 */
  --c-accent-hover: #d4b36a;
}

[data-theme='light'] {
  --c-bg: #ffffff;
  --c-surface: #f7f7f5;
  --c-border: #e2e2df;
  --c-primary: #1a1a1a;
  /* accent 與暗色主題一致 */
}
```

> ⚠️ 變數字首是 `--c-*`，不是 `--color-*`。

### 字型系統

| 用途 | 變數 | 字型棧 | 字重 |
| --- | --- | --- | --- |
| 展示 / 標題 | `--font-display` | `Shippori Mincho`, `Noto Serif SC`, serif | 300 / 400 / 600 |
| 正文 / 導航 | `--font-body` | `DM Sans`, `Noto Sans SC`, sans-serif | 200 / 300 / 400 |
| 標籤 / 數字 | `--font-mono` | `DM Mono`, monospace | 300 / 400 |

### 響應式縮放

桌面端使用 10px 基準字號；1920px 以上基於視口寬度線性放大，配合 rem 單位實現全站等比響應式：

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

### 動效

| Token | 值 | 用途 |
| --- | --- | --- |
| `--duration-fast` | `200ms` | hover、顏色過渡 |
| `--duration-base` | `600ms` | 區塊入場 |
| `--duration-slow` | `1000ms` | Hero 入場 |
| `--ease-out` | `cubic-bezier(0.16, 1, 0.3, 1)` | 統一緩動 |

跑馬燈使用 `35s linear infinite`，禁用彈跳、旋轉、縮放出現等過度動效。

詳細規範見 [DESIGN.md](DESIGN.md)。

---

## 📄 路由

採用 History 模式（`createWebHistory`），由 Cloudflare Workers 的
`not_found_handling: "single-page-application"` 回退到 `index.html`。

| 路徑 | 名稱 | 頁面 | 懶載入 |
| --- | --- | --- | --- |
| `/` | home | 首頁 | ✅ |
| `/works` | works | 參與作品 | ✅ |
| `/about` | about | 關於我們 | ✅ |
| `/news` | news | 最新動態 | ✅ |
| `/join` | join | 加入我們 | ✅ |
| `/contact` | contact | 聯絡我們 | ✅ |
| `/*` | not-found | 404 回退 | ✅ |

每條路由在 `src/router/index.ts` 的 `PAGE_SEO` 中攜帶獨立 SEO 後設資料，路由切換時由 `setupRouterSeo` 自動注入 `document`。

> 分享圖統一使用 `public/og-image.png`（1200×630）。如需按頁面區分，可再補充 `/og-*.jpg`
> 並更新 `PAGE_SEO` 中的 `ogImage`。
>
---

## 🌍 國際化

### 語言檢測優先順序

1. URL 查詢引數 `?lang=ja-JP`（便於分享和 SEO）
2. `localStorage` 中持久化的使用者選擇
3. 瀏覽器語言（`navigator.language`）
   - `zh-*` 且含 `Hant` / `TW` / `HK` → `zh-TW`，其餘 → `zh-CN`
   - `ja-*` → `ja-JP`，`en-*` → `en-US`
4. 回退預設 `zh-CN`

翻譯鍵缺失時回退到 `zh-CN`。使用者切換語言後會寫入 `localStorage`，優先順序高於瀏覽器檢測。

### 在元件中使用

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

`<script setup>` 中也可直接使用注入的全域性屬性 `$t` / `$locale` / `$setLocale`。

### 新增新語言

1. 在 `src/locales/` 新建語言檔案，複製現有結構並翻譯（鍵需與 `zh-CN.ts` 保持一致）
2. 在 `src/composables/useI18n.ts` 中三處登記：匯入、`messages` 對映、`LOCALE_ORDER` / `LOCALE_LABEL`
3. `Locale` 聯合型別定義在 `src/composables/useI18n.ts`，新增語言需同步擴充套件該型別
4. 在新語言包中補充 `seo.*`，用於該語言的 title / description / canonical / hreflang

---

## 🔧 配置說明

### Vite（`vite.config.ts`）

| 配置 | 值 | 說明 |
| --- | --- | --- |
| `base` | `'/'` | Cloudflare Workers 根路徑部署 |
| `target` | `'esnext'` | 構建目標為現代瀏覽器 |
| `cssTarget` | `'es2022'` | CSS 語法降級目標 |
| `assetsInclude` | `['**/*.png', '**/*.svg']` | 額外識別的靜態資源 |
| `manualChunks` | `vendor` / `libs` | Vue 生態與其他第三方庫分包 |

### TypeScript

- `tsconfig.json` — 根配置，引用下方兩個子配置
- `tsconfig.app.json` — 應用程式碼
- `tsconfig.node.json` — Vite / ESLint 等 Node 側

### 瀏覽器相容性

構建目標由 `vite.config.ts` 的 `build.target` / `cssTarget` 控制，當前面向現代瀏覽器。

---

## 📦 部署

構建產物為純靜態檔案，`dist/` 可直接託管：

- **Vercel / Netlify** — 自動識別 Vite 專案，零配置
- **GitHub Pages** — 參見倉庫的 `gh-pages` 分支與 `auto-release.yml`
- **Cloudflare Workers** — 使用倉庫內 `wrangler.jsonc` + `worker.js`，支援 History 路由回退
- **規範域名** — `baihu-animation.com` 301 到 `www.baihu-animation.com`
- **Nginx** — 指向 `dist/` 並啟用 gzip

History 模式需要 SPA fallback。Cloudflare Workers 已由 `wrangler.jsonc` 配置；Nginx 示例：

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

    # 帶雜湊的產物可長期快取
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

---

## 🔄 CI/CD

| 工作流 | 觸發 | 內容 |
| --- | --- | --- |
| `ci.yml` | push / PR → `master` | Node 22 + yarn cache，依次執行 `type-check`、`lint:check`、`format:check`、`build` |
| `size.yml` | PR | 產物體積監控 |
| `auto-release.yml` | tag | 構建併發布 |

PR 需透過 `check` 與 `size` 兩項檢查方可合併。

---

## 🤝 開發規範

- **元件**：PascalCase（`HeroSection.vue`）
- **組合式函式**：`use` 字首（`useTheme.ts`）
- **普通檔案**：kebab-case
- **變數 / 函式**：camelCase
- **提交資訊**：Conventional Commits（如 `fix(deps): ...`、`feat(home): ...`）
- **樣式**：`<style lang="scss">`，顏色一律引用 `--c-*` 變數，不寫死色值
- **型別安全**：所有程式碼須透過 `yarn type-check` 與 `yarn lint`

---

## 📞 聯絡方式

- **郵箱**：baihu_animation@163.com
- **地址**：浙江省杭州市滨江区长河街道齐飞路 350 号 圆伦大厦 A 座 1901
- **營業時間**：週一至週五 10:00 – 19:00（JST / CST）

---

## 📄 許可證

本專案採用**分層授權**（完整條款見 [LICENSE](LICENSE)）：原始碼按 MIT 許可開放，作品圖片、品牌與文案等內容仍為私有。

### 原始碼（MIT License）

除下方「內容」所列資源外，本倉庫中的原始碼（Vue / TypeScript / 樣式 / 構建與部署指令碼）按 MIT 許可授權。

Copyright (c) 2026 杭州白鵠動畫有限公司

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

### 內容（私有，保留所有權利）

以下資源不屬於上述 MIT 授權範圍，仍為白鵠動畫或相應權利人所有，未經書面許可不得複製、改編或再分發：

- **作品圖片與名稱**：`src/data/works.ts`、`src/components/home/FeaturedWorksSection.vue` 引用的 `photos.baihu-animation.com` 作品圖及第三方動畫作品名稱
- **品牌標識**：`src/assets/logo.png`、`public/logo.png`、`public/og-image.png` 等 logo、圖示與視覺設計
- **網站文案與資料**：`src/locales/` 中的公司介紹、新聞動態、招聘資訊等，以及本 README 中的網站截圖與展示內容

© 2025 杭州白鵠動畫有限公司

---

<div align="center">

**以匠心，賦每一幀以生命。**

Made with ❤️ by Baihu Animation Team

</div>
