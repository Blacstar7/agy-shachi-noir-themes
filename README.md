# AGY Shachi Noir Themes

<p align="center">
  <strong>Six atmospheric Dark Wuxia &amp; Sumi-e native theme worlds for Google Antigravity App (<code>v2.42.0+</code>)</strong><br/>
  <sub>Zero Electron/CDP patching · 1600×900 Seamless Animated WebP · Feathered-Ink Chat Reading Columns · 100% WCAG AA</sub>
</p>

<p align="center">
  <a href="#the-six-worlds">Preview</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#readable-chat-experience">Chat Mode</a> ·
  <a href="#palette-specification">Palettes</a> ·
  <a href="#中文说明">中文说明</a>
</p>

![Shachi Noir Themes — Six Worlds Showcase](docs/screenshots/hero-showcase.jpg)

---

## Highlights

- **100% Native Plugin Architecture** — Built strictly on Google Antigravity's official `plugin.json` + JSONC theme schema (`~/.gemini/config/plugins/`). Zero binary patching, zero CDP injection, update-safe.
- **1600×900 Living Animated WebP Wallpapers** — Each world includes a 40-frame seamless 4-second animated `home.webp` loop (snowfall, breathing furnace gates, slanted rain, twinkling street lanterns, drifting fireflies, water ripples, and gossamer motes), keeping the entire 6-world pack lightweight (~3.7 MiB of theme media).
- **Harmonized Surface Integration** — Every world's `sidebar`, `background`, `card`, and hairline borders are pixel-calibrated to its scene's natural edge tone so the UI melts seamlessly into the artwork.
- **Feathered-Ink `chatColumn` Readability** — Dedicated darkened `chat.webp` backdrops paired with a bell-curve feathered SVG veil (`0% → 66% → 0%`) and `0.85px` non-scaling architectural corner ticks (`prefers-reduced-motion` supported).
- **WCAG AA Verified Across All 66 Token Pairs** — Every body text, card, sidebar, button, inline code, link, status, and Prism syntax comment pairing passes full contrast checks (`5.40:1` – `15.42:1`).

---

## Installation

### Option 1: Antigravity CLI (Recommended)

```bash
agy plugin install https://github.com/Blacstar7/agy-shachi-noir-themes
```

### Option 2: Git Clone into Global Plugins

```bash
git clone https://github.com/Blacstar7/agy-shachi-noir-themes.git ~/.gemini/config/plugins/agy-shachi-noir-themes
```

### Apply a Theme

1. Open **Plugins → AGY Shachi Noir Themes → Themes** in Antigravity Desktop and click **Apply** on any preset.
2. Switch worlds or revert to `Default` anytime under **Settings → Appearance → Preset**.

---

## The Six Worlds

### 01 · 杀气塔 · Shachi Tower
Cast-iron gunmetal (`#1B1E23`), weathered steel sidebar (`#1F2329`), and furnace copper accents (`#E08C5A`). Animated snowfall, chasm mist drift, and five asynchronously breathing furnace gates.

![Shachi Tower — Home](docs/screenshots/shachi-tower-home.jpg)

### 02 · 庞镇 · Pangzhen
High-altitude mountain overlook across terraced tiled roofs and winding lantern rivers (`#131C26` slate-indigo · `#F0AE64` warm lantern amber). Animated night rain, valley fog, and shimmering street lanterns.

![Pangzhen — Home](docs/screenshots/pangzhen-home.jpg)

### 03 · 血夜残寺 · Ruined Shrine
Wet temple stone-slate (`#15191F`) anchored by a single distant dim cinnabar lantern (`#DC6E6E`) and drifting maple leaves under a storm moon.

![Ruined Shrine — Home](docs/screenshots/ruined-shrine-home.jpg)

### 04 · 月下墨篁 · Moonlit Bamboo
Five-plane deep gorge Chinese sumi-e night landscape (`#192222` smoked ink-jade · `#8BD1AB` celadon firefly glow) with animated mist, pearl-moon pulse, and hovering golden fireflies.

![Moonlit Bamboo — Home](docs/screenshots/moonlit-bamboo-home.jpg)

### 05 · 心湖 · Heart Lake
Dusty peach-rose sunset over a wooden pier and misty lotus lake (`#221914` smoked bronze · `#EAA66E` sunset gold · `#E2A4AC` lotus rose). Animated water shimmer and drifting sunlit motes.

![Heart Lake — Home](docs/screenshots/heart-lake-home.jpg)

### 06 · 丝线巨树 · Threadbound Banyan
Distant mirror-lake pewter atmosphere (`#212A2C`) framed by hanging silver silk curtains, accented with crisp moon-mirror cyan (`#76CAD4`) and champagne silk gold (`#E5C07E`) for clear prose-to-code separation.

![Threadbound Banyan — Home](docs/screenshots/threadbound-banyan-home.jpg)

---

## Readable Chat Experience

Long coding sessions stay effortless thanks to a **3-layer wallpaper stack**: darkened side-flank `chat.webp` artwork + a bell-curve feathered `chatColumn` SVG veil that cradles prose and syntax-highlighted code blocks while keeping both atmospheric flanks alive.

| Shachi Tower (Chat) | Threadbound Banyan (Chat) |
|---|---|
| ![Shachi Tower Chat](docs/screenshots/shachi-tower-chat.jpg) | ![Threadbound Banyan Chat](docs/screenshots/threadbound-banyan-chat.jpg) |

![Heart Lake Chat](docs/screenshots/heart-lake-chat.jpg)

---

## Palette Specification

| Preset | ID | Background | Sidebar | Card | Primary | Code | Link | Min WCAG AA |
|---|---|---|---|---|---|---|---|---|
| **杀气塔 · Shachi Tower** | `shachi-tower` | `#1B1E23` | `#1F2329` | `#262B32` | `#E08C5A` | `#F2B98C` | `#92C2E0` | `5.60:1` |
| **庞镇 · Pangzhen** | `pangzhen` | `#131C26` | `#141F2B` | `#1D2937` | `#F0AE64` | `#F6C88B` | `#8DC5EB` | `5.72:1` |
| **血夜残寺 · Ruined Shrine** | `ruined-shrine` | `#15191F` | `#161B21` | `#1F262E` | `#DC6E6E` | `#F49D9D` | `#96BCD6` | `5.87:1` |
| **月下墨篁 · Moonlit Bamboo** | `moonlit-bamboo` | `#192222` | `#1B2626` | `#233030` | `#8BD1AB` | `#A2E6C0` | `#8BC7CE` | `5.51:1` |
| **心湖 · Heart Lake** | `heart-lake` | `#221914` | `#281D17` | `#31241C` | `#EAA66E` | `#F6C89A` | `#E2A4AC` | `5.89:1` |
| **丝线巨树 · Threadbound Banyan** | `threadbound-banyan` | `#212A2C` | `#232D30` | `#2C383B` | `#76CAD4` | `#98E3EC` | `#E5C07E` | `5.40:1` |

---

## 中文说明

**AGY Shachi Noir Themes** 是一套面向 **Google Antigravity 桌面端（`v2.42.0+`）** 的暗黑武侠 × 水墨机关风原生主题插件包，共收录 6 套独立世界观：**杀气塔、庞镇、血夜残寺、月下墨篁、心湖、丝线巨树**。

- **零侵入原生插件**：不修改客户端核心文件、不走 CDP/DOM 注入，版本升级无兼容负担。
- **全套 `1600×900` 循环动态 `.webp`**：每套主题内置 40 帧无缝慢速循环动效（飘雪、炉火呼吸、夜雨灯河、孤灯飘枫、深谷萤火、湖面碎光、镜湖银丝）。
- **羽化墨纱阅读栏**：对话界面采用暗场侧翼底图 + 钟形羽化墨纱 `chatColumn.svg`（中央柔化托底、左右边缘渐隐到透明，并支持系统减弱动态效果），保证长对话和代码块清晰不花眼。
- **66 项 WCAG AA 全校验**：正文、卡片、侧栏、主按钮、行内代码、链接与代码注释均通过对比度校验（最低 `5.40:1`）。

### 快速安装

```bash
git clone https://github.com/Blacstar7/agy-shachi-noir-themes.git ~/.gemini/config/plugins/agy-shachi-noir-themes
```

安装后在 Antigravity 中进入 **Plugins → AGY Shachi Noir Themes → Themes** 点击对应卡片的 **Apply**，或随时在 **Settings → Appearance → Preset** 切换。

---

## License & Tribute Notice

- **License:** Theme JSON configurations, SVG frames, and documentation are released under the [MIT License](LICENSE).
- **Unofficial Fan Tribute:** Created independently as a non-commercial aesthetic tribute inspired by eastern dark wuxia, sumi-e ink wash, and industrial fortress atmospheres. Not affiliated with, endorsed by, or containing extracted assets from S-GAME or Google.
