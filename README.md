# Baihu Animation Official Website

<div align="center">

<p align="center">
  <strong>English</strong> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.zh-TW.md">繁體中文</a> ·
  <a href="README.ja-JP.md">日本語</a>
</p>

![Vue 3](https://img.shields.io/badge/Vue-3.5-4FC08D?logo=vue.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-6.0-3178C6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-8.0-646CFF?logo=vite&logoColor=white)
![Code License](https://img.shields.io/badge/code-MIT-blue)
![Content License](https://img.shields.io/badge/content-Private-red)

**Official website of Hangzhou Baihu Animation Co., Ltd.** — An online card for a Japanese-style 2D animation production studio

[🌐 Live Site](https://www.baihu-animation.com) · [📖 Design Docs](DESIGN.md)

</div>

---

## 📋 Overview

Baihu Animation is a Japanese-style 2D animation production studio based in Hangzhou. Its core members come from leading Japanese animation companies such as Sunrise, MAPPA, and J.C.STAFF.

The site adopts **Japanese minimalism**, using a highly restrained visual language to build professional trust with Japanese animation studios and partners. It supports Simplified Chinese, Traditional Chinese, English, and Japanese, and features a works showcase, studio profile, news, and recruitment.

### ✨ Key Features

- 🎨 **Japanese minimalist design** — Influenced by traditional calligraphy and Japanese letterpress, generous whitespace, typography as the protagonist
- 🌍 **Four languages** — zh-CN / zh-TW / en-US / ja-JP, with a lightweight custom i18n implementation (zero runtime dependency)
- 🌓 **Dark & light themes** — Follows the system preference with manual override, persisted in `localStorage`
- 📱 **Fully responsive** — Desktop First with a 10px base font size, scaling via `calc(100vw / 192)` on ultra-wide screens
- ⚡ **On-demand loading** — Route-level lazy loading + manual chunking (`vendor` / `libs`); home page ~69 KB gzipped
- 🔍 **Built-in SEO** — Per-page title/description, automatic OG/Twitter tags and JSON-LD structured data
- 🎭 **Restrained motion** — Unified easing curve, no exaggerated effects

---

## 🖼️ Site Preview

<p align="center">
  <img src="docs/screenshots/home-dark.png" alt="Baihu Animation homepage (dark theme)" width="49%">
  <img src="docs/screenshots/home-light.png" alt="Baihu Animation homepage (light theme)" width="49%">
</p>

---

## 🛠️ Tech Stack

### Runtime Dependencies

| Dependency | Version | Purpose |
| --- | --- | --- |
| [Vue](https://vuejs.org/) | ^3.5.32 | Composition API, `<script setup>` |
| [Vue Router](https://router.vuejs.org/) | ^5.0.4 | **History mode**, Cloudflare Workers SPA fallback |
| [normalize.css](https://necolas.github.io/normalize.css/) | ^8.0.1 | CSS reset |

> **i18n is custom-built**, not `vue-i18n`. Core logic lives in `src/composables/useI18n.ts` and is injected as a Vue plugin
> (`src/plugins/simple-i18n.ts`) with a vue-i18n-compatible API. Rationale: four languages with a manageable number of keys
> do not justify a 30+ KB runtime plus compile-time dependency.

### Dev Dependencies

| Dependency | Version | Purpose |
| --- | --- | --- |
| [Vite](https://vite.dev/) | ^8.0.8 | Build tool |
| TypeScript | ~6.0.2 | Type system |
| [Sass](https://sass-lang.com/) | ^1.99.0 | CSS preprocessing (`lang="scss"`) |
| [vue-tsc](https://github.com/vuejs/language-tools) | ^3.2.6 | SFC type checking |
| ESLint | ^10.2.0 | Linting (flat config) |
| Prettier | 3.8.2 | Code formatting |
| vite-plugin-vue-devtools | ^8.1.1 | Development only |

### Design Assets

- **Fonts**: Google Fonts (`Shippori Mincho` / `Noto Serif SC` / `DM Sans` / `Noto Sans SC` / `DM Mono`),
  imported in `src/App.vue` via `@import`; `index.html` preconnects to the font hosts
- **Icons**: Inline SVG + static icons in `src/assets/sns/`
- **No auto-imports**: `unplugin-auto-import` / `unplugin-vue-components` are not used; all dependencies are explicitly imported

---

## 📁 Project Structure

```
baihu_web/
├── .github/workflows/       # CI: ci.yml (checks + build), size.yml (bundle size), auto-release.yml
├── public/                  # favicon.ico, robots.txt, sitemap.xml
├── src/
│   ├── assets/              # Static assets (logo, favicon, SNS icons)
│   │   └── sns/             # Social platform icons
│   ├── components/          # Global components
│   │   ├── HeaderComponent.vue
│   │   ├── FooterComponent.vue
│   │   └── home/            # Home page sections
│   │       ├── HeroSection.vue
│   │       ├── MarqueeSection.vue
│   │       ├── ServicesSection.vue
│   │       ├── FeaturedWorksSection.vue
│   │       ├── AboutPreviewSection.vue
│   │       └── RecruitCta.vue
│   ├── composables/         # Composables
│   │   ├── useI18n.ts       # Lightweight i18n core (reactive locale, t(), fallback)
│   │   ├── useTheme.ts      # Theme switching and persistence
│   │   ├── useSeoMeta.ts    # meta / OG / canonical / hreflang / JSON-LD injection
│   │   └── useRouterPrefetch.ts # Route-level prefetching
│   ├── data/                # Static data
│   │   ├── works.ts         # Participating works
│   │   ├── news.ts          # News
│   │   ├── recruitment.ts   # Open positions
│   │   └── nav.ts           # Navigation structure
│   ├── locales/             # Locale files (~270 lines each)
│   │   ├── zh-CN.ts         # Simplified Chinese
│   │   ├── zh-TW.ts         # Traditional Chinese
│   │   ├── en-US.ts         # English
│   │   └── ja-JP.ts         # Japanese
│   ├── plugins/
│   │   └── simple-i18n.ts   # i18n Vue plugin (injects $t / $locale / provide)
│   ├── router/index.ts      # Routes + per-page SEO metadata + scroll behavior
│   ├── types/               # Type declarations and module augmentations
│   ├── views/               # Page components (all lazy-loaded)
│   │   ├── HomeView.vue
│   │   ├── WorksView.vue
│   │   ├── AboutView.vue
│   │   ├── NewsView.vue
│   │   ├── JoinView.vue
│   │   ├── ContactView.vue
│   │   └── NotFoundView.vue
│   ├── App.vue              # Root component (Design Tokens, global styles, font loading)
│   └── main.ts              # Application entry
├── BUILD.md                 # Build and deployment guide
├── DESIGN.md                # Design specification
├── RULES.md                 # Coding conventions
├── CLAUDE.md                # AI assistant context
├── I18N_MIGRATION.md        # i18n migration notes
├── index.html               # HTML template (SEO meta, font preconnect, JSON-LD)
├── wrangler.jsonc           # Cloudflare Workers config (SPA fallback)
├── worker.js                # Cloudflare Workers static asset entry
├── vite.config.ts           # Vite config
└── package.json
```

---

## 🚀 Quick Start

### Requirements

- **Node.js >= 22**
- **Yarn 1.22.x** (locked to `yarn@1.22.22`; do not mix with npm)

### Install

```bash
yarn install
```

> If the first install times out on the network, you can temporarily use a proxy:
> `HTTP_PROXY=http://127.0.0.1:7892 HTTPS_PROXY=http://127.0.0.1:7892 yarn install`

### Development

```bash
yarn dev
```

Visit http://localhost:5173 . Vue DevTools loads automatically in development.

### Production Build

```bash
# Type-check + build (recommended, matches CI)
yarn build

# Build only, skip type-check
yarn build-only

# Preview the production build locally
yarn preview
```

Build output goes to `dist/`, with 8-character content hashes in filenames for long-term caching.

### Code Quality

```bash
yarn lint         # ESLint check with auto-fix
yarn format       # Prettier format src/
yarn type-check   # Type-check only
```

### Cleanup

```bash
yarn clean        # Remove dist/
yarn clean:node   # Remove node_modules/
```

---

## 🎨 Design System

> The single source of truth for design variables is the **`<style>` block of `src/App.vue`** (Design Tokens). Update styles there.

### Color Palette

```css
:root,
[data-theme='dark'] {
  --c-bg: #0a0a0a;         /* Main background: near-black */
  --c-surface: #111111;    /* Card / section surface */
  --c-surface-2: #181818;  /* Secondary surface */
  --c-border: #242424;     /* Dividers / borders */
  --c-muted: #444444;      /* Placeholder text */
  --c-secondary: #888888;  /* Secondary text */
  --c-primary: #e8e4dc;    /* Primary text: warm off-white */
  --c-accent: #c4a35a;     /* Accent: bronze gold */
  --c-accent-hover: #d4b36a;
}

[data-theme='light'] {
  --c-bg: #ffffff;
  --c-surface: #f7f7f5;
  --c-border: #e2e2df;
  --c-primary: #1a1a1a;
  /* accent is shared with the dark theme */
}
```

> ⚠️ The variable prefix is `--c-*`, not `--color-*`.

### Typography

| Role | Variable | Font stack | Weights |
| --- | --- | --- | --- |
| Display / headings | `--font-display` | `Shippori Mincho`, `Noto Serif SC`, serif | 300 / 400 / 600 |
| Body / navigation | `--font-body` | `DM Sans`, `Noto Sans SC`, sans-serif | 200 / 300 / 400 |
| Labels / numbers | `--font-mono` | `DM Mono`, monospace | 300 / 400 |

### Responsive Scaling

Desktop uses a 10px base font size; above 1920px it scales linearly with viewport width, paired with `rem` units for proportional layout:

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

### Motion

| Token | Value | Purpose |
| --- | --- | --- |
| `--duration-fast` | `200ms` | hover, color transitions |
| `--duration-base` | `600ms` | section entrance |
| `--duration-slow` | `1000ms` | Hero entrance |
| `--ease-out` | `cubic-bezier(0.16, 1, 0.3, 1)` | unified easing |

The marquee runs `35s linear infinite`; bouncy, rotating, and scale-in effects are avoided.

See [DESIGN.md](DESIGN.md) for full details.

---

## 📄 Routing

Uses History mode (`createWebHistory`) with Cloudflare Workers' `not_found_handling: "single-page-application"` falling back to `index.html`.

| Path | Name | Page | Lazy-loaded |
| --- | --- | --- | --- |
| `/` | home | Home | ✅ |
| `/works` | works | Works | ✅ |
| `/about` | about | About | ✅ |
| `/news` | news | News | ✅ |
| `/join` | join | Careers | ✅ |
| `/contact` | contact | Contact | ✅ |
| `/*` | not-found | 404 fallback | ✅ |

Each route carries its own SEO metadata in `PAGE_SEO` (`src/router/index.ts`), injected into `document` by `setupRouterSeo` on navigation.

> Social share image: `public/og-image.png` (1200×630). To differentiate per page, add `/og-*.jpg`
> and update `ogImage` in `PAGE_SEO`.
>
---

## 🌍 Internationalization

### Locale Detection Priority

1. URL query parameter `?lang=ja-JP` (for sharing and SEO)
2. User choice persisted in `localStorage`
3. Browser language (`navigator.language`)
   - `zh-*` with `Hant` / `TW` / `HK` → `zh-TW`, otherwise → `zh-CN`
   - `ja-*` → `ja-JP`, `en-*` → `en-US`
4. Fallback to `zh-CN`

Missing translation keys fall back to `zh-CN`. A user's explicit choice is saved to `localStorage` and takes precedence over browser detection.

### Usage in Components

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

The injected global properties `$t` / `$locale` / `$setLocale` are also available in `<script setup>`.

### Adding a Language

1. Create a new locale file in `src/locales/`, copying the existing structure and translating it (keys must match `zh-CN.ts`)
2. Register it in three places in `src/composables/useI18n.ts`: the import, the `messages` map, and `LOCALE_ORDER` / `LOCALE_LABEL`
3. Extend the `Locale` union type in `src/composables/useI18n.ts`
4. Add `seo.*` keys in the new locale for title / description / canonical / hreflang

---

## 🔧 Configuration

### Vite (`vite.config.ts`)

| Option | Value | Purpose |
| --- | --- | --- |
| `base` | `'/'` | Root-path deployment on Cloudflare Workers |
| `target` | `'esnext'` | Modern browser build target |
| `cssTarget` | `'es2022'` | CSS downlevel target |
| `assetsInclude` | `['**/*.png', '**/*.svg']` | Additional static asset extensions |
| `manualChunks` | `vendor` / `libs` | Split Vue ecosystem from other third-party libraries |

### TypeScript

- `tsconfig.json` — Root config referencing the two configs below
- `tsconfig.app.json` — Application code
- `tsconfig.node.json` — Vite / ESLint and other Node-side code

### Browser Compatibility

Controlled by `build.target` / `cssTarget` in `vite.config.ts`; currently targets modern browsers.

---

## 📦 Deployment

The build output is pure static files in `dist/` and can be hosted directly:

- **Vercel / Netlify** — Auto-detects Vite, zero configuration
- **GitHub Pages** — See the `gh-pages` branch and `auto-release.yml`
- **Cloudflare Workers** — Use `wrangler.jsonc` + `worker.js` in this repo for History-mode SPA fallback
- **Canonical domain** — `baihu-animation.com` 301-redirects to `www.baihu-animation.com`
- **Nginx** — Point at `dist/` and enable gzip

History mode requires SPA fallback. Cloudflare Workers is already configured via `wrangler.jsonc`; Nginx example:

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

    # Hashed assets can be cached indefinitely
    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }
}
```

---

## 🔄 CI/CD

| Workflow | Trigger | Purpose |
| --- | --- | --- |
| `ci.yml` | push / PR → `master` | Node 22 + yarn cache; runs `type-check`, `lint:check`, `format:check`, `build` |
| `size.yml` | PR | Bundle size monitoring |
| `auto-release.yml` | tag | Build and publish |

PRs must pass both `check` and `size` before merging.

---

## 🤝 Development Conventions

- **Components**: PascalCase (`HeroSection.vue`)
- **Composables**: `use` prefix (`useTheme.ts`)
- **Other files**: kebab-case
- **Variables / functions**: camelCase
- **Commit messages**: Conventional Commits (e.g. `fix(deps): ...`, `feat(home): ...`)
- **Styles**: `<style lang="scss">`, always use `--c-*` variables for colors, never hard-coded values
- **Type safety**: all code must pass `yarn type-check` and `yarn lint`

---

## 📞 Contact

- **Email**: baihu_animation@163.com
- **Address**: 浙江省杭州市滨江区长河街道齐飞路 350 号 圆伦大厦 A 座 1901
- **Business hours**: Mon–Fri 10:00 – 19:00 (JST / CST)

---

## 📄 License

This project uses **tiered licensing** (full terms in [LICENSE](LICENSE)): source code is licensed under MIT, while artwork, brand assets, and written content remain private.

### Source Code (MIT License)

Except for the resources listed under "Content" below, the source code in this repository (Vue / TypeScript / styles / build and deployment scripts) is licensed under MIT.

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

### Content (Private, All Rights Reserved)

The following resources are excluded from the MIT license above and remain the property of Baihu Animation or their respective rights holders. They may not be copied, adapted, or redistributed without written permission:

- **Artwork and titles**: images hosted at `photos.baihu-animation.com` referenced by `src/data/works.ts` and `src/components/home/FeaturedWorksSection.vue`, and third-party animation titles
- **Brand assets**: logos, icons, and visual design including `src/assets/logo.png`, `public/logo.png`, and `public/og-image.png`
- **Site copy and materials**: studio profile, news, and recruitment text in `src/locales/`, as well as the site screenshots and showcase content in this README

© 2025 杭州白鹄动画有限公司

---

<div align="center">

**Breathing life into every frame.**

Made with ❤️ by Baihu Animation Team

</div>
