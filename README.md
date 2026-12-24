# AGY Shachi Noir Themes

<p align="center">
  <strong>Ten atmospheric Dark Wuxia &amp; Sumi-e native theme worlds (9 Dark + 1 Light) for Google Antigravity App (<code>v2.42.0+</code>)</strong><br/>
  <sub>Zero Electron/CDP patching · 1600×900 Seamless Animated WebP · Feathered-Ink &amp; Snow-Veil Chat Columns · 100% WCAG AA</sub>
</p>

<p align="center">
  <a href="#the-ten-worlds">Preview</a> ·
  <a href="#installation">Installation</a> ·
  <a href="#readable-chat-experience">Chat Mode</a> ·
  <a href="#palette-specification">Palettes</a> ·
  <a href="#中文说明">中文说明</a>
</p>

![AGY Shachi Noir Themes — Ten Worlds Showcase](docs/screenshots/hero-showcase.jpg)

---

## Highlights

- **100% Native Plugin Architecture** — Built strictly on Google Antigravity's official `plugin.json` + JSONC theme schema (`~/.gemini/config/plugins/`). Zero binary patching, zero CDP injection, update-safe.
- **10 Distinct Color & World Signatures (9 Dark + 1 Light)** — From blizzard cast-iron fortresses, rainy lantern towns, volcanic blade foundries, and twilight wisteria cloisters to a photorealistic winter snow-and-crimson-plum Light Mode (`戏梦山庄 · Ximeng Snow`).
- **1600×900 Living Animated WebP Wallpapers** — Every world ships with a 40-frame seamless 4-second animated `home.webp` loop (snowfall, crimson plum petals, breathing furnace gates, slanted night rain, drifting fireflies, molten forge sparks, wisteria mist, and brazier embers), keeping all 10 worlds lightweight (~6.2 MiB of total media).
- **Harmonized Surface Integration** — Every world's `sidebar`, `background`, `card`, and translucent borders are pixel-calibrated to its scene's edge tones so the UI melts seamlessly into the artwork.
- **Feathered `chatColumn` Readability** — Dedicated side-flank `chat.webp` backdrops paired with a bell-curve feathered SVG veil (`0% → 66% → 0%` Dark / `0% → 78% → 0%` Light) and `0.85px` non-scaling architectural corner ticks (`prefers-reduced-motion` supported).
- **WCAG AA Verified Across All 130 Token Pairs** — Every body text, card, sidebar, button, inline code, link, status, and Prism syntax comment pairing passes full contrast checks (`5.16:1` – `16.01:1`) with high prose-to-code RGB separation (`>= 84.9`).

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

## The Ten Worlds

### 01 · 杀气塔 · Shachi Tower *(Dark)*
Cast-iron gunmetal (`#1B1E23`), weathered steel sidebar (`#1F2329`), and furnace copper accents (`#E08C5A`). Animated snowfall, chasm mist drift, and five asynchronously breathing furnace gates.

![Shachi Tower — Home](docs/screenshots/shachi-tower-home.jpg)

### 02 · 戏梦山庄 · Ximeng Snow *(Light · New in v2.0)*
Photorealistic five-plane snowbound mountain manor with gnarled crimson winter plum blossoms (`#E8EDF2` crisp snow-white · `#DDE4EC` cool frost sidebar · `#A62933` vermilion plum). Animated gentle snowfall and drifting crimson petals over natural snowdrifts that merge cleanly into Light Mode's bottom fade.

![Ximeng Snow — Home](docs/screenshots/ximeng-snow-home.jpg)

### 03 · 庞镇 · Pangzhen *(Dark)*
High-altitude mountain overlook across terraced tiled roofs and winding lantern rivers (`#131C26` slate-indigo · `#F0AE64` warm lantern amber). Animated night rain, valley fog, and shimmering street lanterns.

![Pangzhen — Home](docs/screenshots/pangzhen-home.jpg)

### 04 · 血夜残寺 · Ruined Shrine *(Dark)*
Wet temple stone-slate (`#15191F`) anchored by a single distant dim cinnabar lantern (`#DC6E6E`) and drifting maple leaves under a storm moon.

![Ruined Shrine — Home](docs/screenshots/ruined-shrine-home.jpg)

### 05 · 月下墨篁 · Moonlit Bamboo *(Dark)*
Five-plane deep gorge Chinese sumi-e night landscape (`#192222` smoked ink-jade · `#8BD1AB` celadon firefly glow) with animated mist, pearl-moon pulse, and hovering golden fireflies.

![Moonlit Bamboo — Home](docs/screenshots/moonlit-bamboo-home.jpg)

### 06 · 心湖 · Heart Lake *(Dark)*
Dusty peach-rose sunset over a wooden pier and misty lotus lake (`#221914` smoked bronze · `#EAA66E` sunset gold · `#E2A4AC` lotus rose). Animated water shimmer and drifting sunlit motes.

![Heart Lake — Home](docs/screenshots/heart-lake-home.jpg)

### 07 · 丝线巨树 · Threadbound Banyan *(Dark)*
Distant mirror-lake pewter atmosphere (`#212A2C`) framed by hanging silver silk curtains, accented with crisp moon-mirror cyan (`#76CAD4`) and champagne silk gold (`#E5C07E`) for clear prose-to-code separation.

![Threadbound Banyan — Home](docs/screenshots/threadbound-banyan-home.jpg)

### 08 · 正道大营 · Mandate Camp *(Dark · New in v2.0)*
Multi-tiered cliffside military stronghold with watchtowers, weathered timber palisades, suspension bridges, and tattered martial pennants (`#1C1D18` smoky olive-charcoal · `#E0B458` burnished dusk gold · `#E48D7B` banner vermilion). Animated rising brazier sparks and valley mist.

![Mandate Camp — Home](docs/screenshots/mandate-camp-home.jpg)

### 09 · 紫藤云廊 · Violet Cloister *(Dark · New in v2.0)*
Nine-bend elevated carved-timber cloister on mossy stone arches winding across a misty mountain canyon draped in cascading wisteria (`#1D1826` twilight aubergine · `#CE9EF6` moon-lavender · `#ECC182` lantern gold). Animated falling wisteria petals, canyon fog drift, and breathing gallery lanterns.

![Violet Cloister — Home](docs/screenshots/violet-pavilion-home.jpg)

### 10 · 万刃古炉 · Blade Foundry *(Dark · New in v2.0)*
Monumental subterranean volcanic blade foundry featuring a triple dragon-mouth bronze blast-furnace pouring incandescent molten steel waterfalls alongside sword-lined stone stairs (`#191310` obsidian-mahogany · `#F39D46` molten gold · `#F07B68` forge ember). Animated rising golden sparks and breathing furnace cascades.

![Blade Foundry — Home](docs/screenshots/blade-foundry-home.jpg)

---

## Readable Chat Experience

Long coding sessions stay effortless in both **Dark** and **Light** modes thanks to a **3-layer wallpaper stack**: crisp side-flank `chat.webp` artwork + a bell-curve feathered `chatColumn` SVG veil that cradles prose and syntax-highlighted code blocks while keeping both atmospheric flanks alive.

| 戏梦山庄 · Ximeng Snow (Light Chat) | 万刃古炉 · Blade Foundry (Dark Chat) |
|---|---|
| ![Ximeng Snow Chat](docs/screenshots/ximeng-snow-chat.jpg) | ![Blade Foundry Chat](docs/screenshots/blade-foundry-chat.jpg) |

| 杀气塔 · Shachi Tower (Dark Chat) | 丝线巨树 · Threadbound Banyan (Dark Chat) |
|---|---|
| ![Shachi Tower Chat](docs/screenshots/shachi-tower-chat.jpg) | ![Threadbound Banyan Chat](docs/screenshots/threadbound-banyan-chat.jpg) |

---

## Palette Specification

| Preset | ID | Mode | Background | Sidebar | Card | Primary | Code | Link | Min WCAG AA |
|---|---|---|---|---|---|---|---|---|---|
| **杀气塔 · Shachi Tower** | `shachi-tower` | Dark | `#1B1E23` | `#1F2329` | `#262B32` | `#E08C5A` | `#F2B98C` | `#92C2E0` | `5.60:1` |
| **戏梦山庄 · Ximeng Snow** | `ximeng-snow` | Light | `#E8EDF2` | `#DDE4EC` | `#F5F8FB` | `#A62933` | `#96232D` | `#225A80` | `5.16:1` |
| **庞镇 · Pangzhen** | `pangzhen` | Dark | `#131C26` | `#141F2B` | `#1D2937` | `#F0AE64` | `#F6C88B` | `#8DC5EB` | `5.72:1` |
| **血夜残寺 · Ruined Shrine** | `ruined-shrine` | Dark | `#15191F` | `#161B21` | `#1F262E` | `#DC6E6E` | `#F49D9D` | `#96BCD6` | `5.87:1` |
| **月下墨篁 · Moonlit Bamboo** | `moonlit-bamboo` | Dark | `#192222` | `#1B2626` | `#233030` | `#8BD1AB` | `#A2E6C0` | `#8BC7CE` | `5.51:1` |
| **心湖 · Heart Lake** | `heart-lake` | Dark | `#221914` | `#281D17` | `#31241C` | `#EAA66E` | `#F6C89A` | `#E2A4AC` | `5.89:1` |
| **丝线巨树 · Threadbound Banyan** | `threadbound-banyan` | Dark | `#212A2C` | `#232D30` | `#2C383B` | `#76CAD4` | `#98E3EC` | `#E5C07E` | `5.40:1` |
| **正道大营 · Mandate Camp** | `mandate-camp` | Dark | `#1C1D18` | `#22241E` | `#2B2D26` | `#E0B458` | `#F0C66E` | `#E48D7B` | `5.44:1` |
| **紫藤云廊 · Violet Cloister** | `violet-pavilion` | Dark | `#1D1826` | `#221C2C` | `#2B2437` | `#CE9EF6` | `#C992FF` | `#ECC182` | `5.35:1` |
| **万刃古炉 · Blade Foundry** | `blade-foundry` | Dark | `#191310` | `#1E1713` | `#2A201B` | `#F39D46` | `#FFB463` | `#F07B68` | `5.86:1` |

---

## 中文说明

**AGY Shachi Noir Themes** 是一套面向 **Google Antigravity 桌面端（`v2.42.0+`）** 的暗黑武侠 × 水墨机关风原生主题插件包，`v2.0.0` 完整收录 **10 套独立世界观（9 套深色 + 1 套浅色）**：**杀气塔、戏梦山庄（寒雪红梅 Light）、庞镇、血夜残寺、月下墨篁、心湖、丝线巨树、正道大营、紫藤云廊、万刃古炉**。

- **零侵入原生插件**：不修改客户端核心文件、不走 CDP/DOM 注入，版本升级无兼容负担。
- **全套 `1600×900` 循环动态 `.webp`**：每套主题内置 40 帧无缝慢速循环动效（飘雪落梅、炉火呼吸、夜雨灯河、孤灯飘枫、深谷萤火、湖面碎光、镜湖银丝、烽火火星、紫藤花瓣、熔金铸渊），十套总媒体仅 ~6.2 MiB。
- **羽化墨纱 / 雪纱阅读栏**：对话界面采用侧翼底图 + 钟形羽化 `chatColumn.svg`（中央柔化托底、左右边缘渐隐到透明，支持系统减弱动态效果），深浅双模式都能长时间舒适阅读。
- **130 项 WCAG AA 全校验**：正文、卡片、侧栏、主按钮、行内代码、链接与代码注释均通过对比度校验（最低 `5.16:1`）。

### 快速安装

```bash
git clone https://github.com/Blacstar7/agy-shachi-noir-themes.git ~/.gemini/config/plugins/agy-shachi-noir-themes
```

安装后在 Antigravity 中进入 **Plugins → AGY Shachi Noir Themes → Themes** 点击对应卡片的 **Apply**，或随时在 **Settings → Appearance → Preset** 切换。

---

## License & Tribute Notice

- **License:** Theme JSON configurations, SVG frames, and documentation are released under the [MIT License](LICENSE).
- **Unofficial Fan Tribute:** Created independently as a non-commercial aesthetic tribute inspired by eastern dark wuxia, sumi-e ink wash, subterranean blade foundries, and snowy mountain estates. Not affiliated with, endorsed by, or containing extracted assets from S-GAME or Google.
