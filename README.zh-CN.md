<div align="center">

<h1>
  <img src="./hibana.svg" alt="hibana — 开源多语种无衬线字体" title="hibana" />
</h1>

**一款开源、较宽字宽的无衬线字体，支持拉丁扩展、西里尔文与希腊文。**

1,480 个字形 · 真正的小型大写字母 · 4 组风格集（`ss01`–`ss04`）· 26 项 OpenType 特性 · SIL OFL 1.1（个人与商业免费使用）。

[![GitHub release](https://img.shields.io/github/v/release/pygmalion-y/hibana?style=flat&color=18181b)](https://github.com/pygmalion-y/hibana/releases)
[![Fontsource](https://img.shields.io/npm/v/%40fontsource%2Fhibana?label=fontsource&style=flat&color=18181b)](https://fontsource.org/fonts/hibana)
[![npm downloads](https://img.shields.io/npm/dm/%40fontsource%2Fhibana?style=flat&color=18181b)](https://www.npmjs.com/package/@fontsource/hibana)
[![License: SIL OFL 1.1](https://img.shields.io/badge/License-SIL%20OFL%201.1-18181b.svg)](./OFL.txt)
[![GitHub stars](https://img.shields.io/github/stars/pygmalion-y/hibana?style=flat&color=18181b)](https://github.com/pygmalion-y/hibana/stargazers)

[English](./README.md) · **简体中文**

[字样预览](#字样预览) · [缘起](#缘起) · [字体特性](#字体特性) · [OpenType 特性](#opentype-特性一览) · [使用方式](#使用方式) · [开源协议](#开源协议) · [常见问题](#常见问题)

</div>

---

## 字样预览

<p align="center">
  <img src="./screenshots/specimen-showcase.png" alt="hibana 字体样张：展示拉丁扩展、西里尔文、希腊文、较宽比例、数字时间冒号与连字" width="100%" />
</p>

> **在线交互试打：** 前往 [hibana 字体展示页](https://pygmalion.xyz/typefaces/hibana#typeface-section-highlights) 实时测试风格集、连字与字形轮廓，或查看 [`Specimen.pdf`](./Specimen.pdf)。

### 规格速览

| 项目 | 详情 |
| --- | --- |
| **风格与字重** | 较宽字宽无衬线体 · **Regular**（视觉介于 Regular 与 Medium 之间）+ 独立小型大写字母（`HibanaSC-Regular`） |
| **字形与语种** | **1,480 个字形**（743 个 Unicode 码位）· 拉丁扩展、西里尔文、希腊文 |
| **OpenType 特性** | `locl`、`ss01`–`ss04`、`smcp`、`c2sc`、`liga`、`dlig`、`hlig`、`calt`、`lnum`、`onum`、`pnum`、`tnum`、`zero`、`frac`、`sups`、`subs`、`sinf`、`ordn`、`case`、`fwid` |
| **提供格式** | 桌面端（`OTF`、`TTF`）、网页端（`WOFF2`、`WOFF`、Fontsource `@fontsource/hibana`）、源文件（`.glyphspackage`、`.ufo`） |
| **开源协议** | [SIL Open Font License 1.1](./OFL.txt) — 个人、出版与商业项目均可免费使用 |

## 适用场景

- **多语种编辑与网页排版** — 在拉丁扩展、西里尔文与希腊文混排中保持统一的宽比例与视觉节奏，内置罗马尼亚语、摩尔多瓦语、保加利亚语、塞尔维亚语及突厥语系本地化字形（`locl`）。
- **品牌设计、UI 与中西文混排** — 偏中粗的光学字重、自动垂直居中的时间冒号（`09:41:07`）以及全角标点（`fwid`），与中文、日文、韩文搭配时更协调。
- **商业与开源软件项目** — 支持桌面安装、自托管 Web 字体或通过 `@fontsource/hibana` 一键引入，零授权费用。

## 缘起

> “如果我们的声音大得足以威胁到烟火，或许还有可能改变什么结果，但实际上我们的声音小得可怜，只有认真想听的人才听得见。”

hibana 火花，是突然而宏大的预谋。二〇一二年一月末，我在弥敦道旁的窗边，盯着维港出神。街上的人潮向前涌动，不断蒸发着细雨里的阴冷温度。烟花轮番上演，人群仿佛陷入易感的狂喜。我有一种自我感动的能力。我喜欢昏暗光线中的古旧事物，喜欢黄昏时天空逐渐变黑，喜欢老房子排水管底下的锈迹，也喜欢铺垫好的不出意外，潮湿阴冷的空气，和不经意间的毛骨悚然。当最后一发烟花升起时，人群将呼吸留给了那截上升中的火球。我沉迷于这种沉默，它满足了呼之欲出的热切和不切实际的期待。爆炸时，每个人都在灿烂的一瞬间被点亮，又在那片火花中找到自己的倒影。

hibana 是一份在场证明。它即出于这种私心设计，是我的外化，也是我的倒影。它是开源的无衬线体，致力于支持世界上的所有语言。它在二〇二〇年春发布，目前提供单一常规字重（**Regular**，视觉上介于常规体与中粗体之间），并具有相对较宽的字宽。名称源于又吉直树（Naoki Matayoshi）的同名中篇小说《火花》，该作获得了第 153 回芥川龙之介赏。

## 字体特性

你可以在 [hibana 字体展示页](https://pygmalion.xyz/typefaces/hibana#typeface-section-highlights) 交互式预览以下特性。

- **多语种字符覆盖** — 广泛支持 **拉丁扩展（Latin Extended）**、**西里尔文（Cyrillic）** 与 **希腊文（Greek）**，在多语言混排时保持统一的视觉气质与较宽的字形比例。
- **本地化字形** — 内置语言专属字形替换，支持 **罗马尼亚语与摩尔多瓦语**（下逗号重音 `Ș/ș`、`Ț/ț`）、**保加利亚语与塞尔维亚语西里尔文**，以及 **突厥语系**（土耳其语、阿塞拜疆语、哈萨克语、鞑靼语、克里米亚鞑靼语）。
- **风格组合切换** — 提供四组风格集（`ss01`–`ss04`），可在不破坏整体版面灰度的前提下切换单层 `a`、单层 `g`、贯通尾 `Q` 以及更具动感的 `a, e, g, s, G, S` 变体。
- **真正的小型大写字母** — 通过 OpenType（`smcp`、`c2sc`）覆盖拉丁、西里尔与希腊字母，并额外提供独立字体文件 [`HibanaSC-Regular.ttf`](./fonts/ttf/HibanaSC-Regular.ttf)，方便在不支持 OpenType 特性的环境中使用。
- **丰富的连字设计** — 除标准 `f` 连字外，还提供大量自由连字（`Th`、`Qu`、`Qy`、`ct`、`st`、`fb`、`fk`、`ft` 等）以优化字符衔接，同时支持历史长 `s`（`ſ`）连字。
- **完整数字系统与时间冒号** — 支持比例/等宽的齐线数字与老式数字、斜线零、任意分数、上下标及序数；通过上下文替换（`calt`），数字间的冒号会自动垂直居中对齐（如 `09:41:07`）。
- **大写敏感与全角标点** — 针对大写字母优化重音与齐线数字（`case`），并提供全角标点（`fwid`），便于与中日韩文字协调混排。

### OpenType 特性一览

| 标签 | 特性 | 说明 |
| :--- | :--- | :--- |
| `locl` | 本地化字形 | 保加利亚语与塞尔维亚语西里尔文、罗马尼亚语与摩尔多瓦语、突厥语系（`AZE`、`CRT`、`KAZ`、`TAT`、`TRK`）专属字形 |
| `ss01` | 单层 `a` | 拉丁单层 `a`（含重音变体）及西里尔字母 `а` |
| `ss02` | 动感 `a, e, g, s, G, S` | 更具流动感的 `a`、`e`、`g`、`s`、`G`、`S` 及重音变体 |
| `ss03` | 贯通尾 `Q` | 尾巴贯穿字怀的大写 `Q` 变体 |
| `ss04` | 单层 `g` | 单层 `g` 及重音变体 |
| `smcp` / `c2sc` | 小型大写字母 | 小写及大写字母转换为小型大写字母（支持拉丁、西里尔、希腊文） |
| `liga` / `dlig` / `hlig` | 连字 | 标准连字（`fi`、`fl`、`ff`、`ffi`、`ffl`）、自由连字（`Th`、`Qu`、`ct`、`st` 及扩展 `f` 组合）与历史长 `s`（`ſ`）连字 |
| `calt` | 上下文替换 | 数字间的冒号自动居中，优化时间与比例排版（如 `09:41:07`） |
| `lnum` / `onum` / `pnum` / `tnum` | 数字样式 | 齐线数字、老式数字、比例数字与等宽表格数字 |
| `zero` / `frac` / `sups` / `subs` / `ordn` | 特殊数字与科学符号 | 斜线零、任意分数、上标、下标/科学下标（`sinf`）与序数 |
| `case` / `fwid` | 大写敏感与全角标点 | 大写专用重音/齐线形式与全角标点符号 |

## 使用方式

你可以前往 [Releases 发布页](https://github.com/pygmalion-y/hibana/releases) 下载打包版本，或直接从本仓库获取所需文件。

| 使用场景 | 文件 | 说明 |
| :--- | :--- | :--- |
| **桌面端** | [`fonts/ttf/Hibana-Regular.ttf`](./fonts/ttf/Hibana-Regular.ttf)、[`fonts/otf/Hibana-Regular.otf`](./fonts/otf/Hibana-Regular.otf) | 下载后直接安装至系统字体库（macOS / Windows / Linux）；[`HibanaSC-Regular.ttf`](./fonts/ttf/HibanaSC-Regular.ttf) 为独立小型大写字母版本 |
| **网页端** | [`fonts/webfonts/Hibana-Regular.woff2`](./fonts/webfonts/Hibana-Regular.woff2)、[`fonts/webfonts/Hibana-Regular.woff`](./fonts/webfonts/Hibana-Regular.woff) | 自托管 Web 字体（优先使用 `woff2`，`woff` 作为回退），或通过 [Fontsource](https://fontsource.org/fonts/hibana) 使用（`@fontsource/hibana`） |
| **源文件 / 二次创作** | [`sources/hibana.glyphspackage`](./sources/hibana.glyphspackage)、[`sources/Hibana-Regular.ufo`](./sources/Hibana-Regular.ufo)、[`sources/config.yaml`](./sources/config.yaml) | 可运行 `gftools builder sources/config.yaml` 一键构建，或导入 Glyphs / RoboFont / FontForge 修改 |
| **字样预览** | [`Specimen.pdf`](./Specimen.pdf) | 字符集与排版效果预览 |

### 网页使用

#### 通过 Fontsource（推荐）

hibana 已上架 [Fontsource](https://fontsource.org/fonts/hibana)（[npm](https://www.npmjs.com/package/@fontsource/hibana)），独立小型大写字母版本亦提供 [`@fontsource/hibana-sc`](https://fontsource.org/fonts/hibana-sc)。

```sh
npm install @fontsource/hibana
```

在项目入口文件中引入一次：

```js
import '@fontsource/hibana';
```

或直接通过 jsDelivr CDN 引入样式表：

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/hibana@6.0.1/index.css" />
```

在 CSS 中应用字体（可按需开启风格集与等宽数字）：

```css
body {
  font-family: 'Hibana', sans-serif;
  font-weight: 400;
  font-style: normal;
  /* 可选：开启单层 a/g、贯通尾 Q 或等宽数字 */
  font-feature-settings: "ss01" 0, "ss03" 0, "tnum" 1;
}
```

<details>
<summary><strong>自托管 <code>@font-face</code></strong></summary>

将 `.woff2` 与 `.woff` 文件部署至你的服务器，并在 CSS 中声明：

```css
@font-face {
  font-family: 'Hibana';
  src: url('Hibana-Regular.woff2') format('woff2'),
       url('Hibana-Regular.woff') format('woff');
  font-weight: 400;
  font-style: normal;
  font-display: swap;
}
```

</details>

## 开源协议

hibana 采用 **[SIL Open Font License 1.1](./OFL.txt)** 协议发布。简而言之：你可以自由使用、修改和分享，但不得将字体文件本身单独售卖。

| 允许 | 条件 |
| :--- | :--- |
| **个人与商业使用** — 可免费用于网站、Logo、品牌设计、印刷品及客户商业项目 | **禁止单独售卖字体文件** — 无论是原版还是修改版，均不可单独出售字体文件本身 |
| **自由修改** — 可增补字符、调整字形曲线、优化间距或扩展多语言支持 | **保留版权与协议声明** — 再次分发或打包时须保留版权声明及 [`OFL.txt`](./OFL.txt) |
| **嵌入与打包** — 可嵌入网页、PDF、App，或随开源及商业软件打包分发 | **衍生版本延续 OFL 1.1** — 修改版本须继续以 SIL OFL 1.1 协议发布 |
| **自由分发** — 可分享原版或你的修改版本 | **不得暗示作者背书** — 未经许可不得使用原作者名义为修改版本背书 |

## 常见问题

**可以用于公司网站或商业客户 Logo 设计吗？**
可以，在 SIL OFL 1.1 协议下商业使用完全免费，你也可以正常出售使用该字体完成的设计作品。

**可以打包进付费 App 或商业软件中吗？**
可以。只要字体是作为产品的一部分打包（而非单独出售字体文件），并保留 [`OFL.txt`](./OFL.txt) 声明即可。

**修改后可以发布到自己的开源项目里吗？**
可以，保留原版权声明并继续以 SIL Open Font License 1.1 协议发布即可。

**可以把字体打包成字体合集单独售卖吗？**
不可以。字体文件本身（无论原版或修改版）都不得单独售卖。

**如何在网页中启用小型大写字母或风格集（`ss01`–`ss04`）？**
使用 `font-variant-caps: small-caps;`（或在不支持 OpenType 的场景下引入 `@fontsource/hibana-sc`），风格集可通过 `font-feature-settings: "ss01" 1, "ss04" 1;` 按需开启。

**如何从源文件构建 hibana？**
克隆仓库后执行 `gftools builder sources/config.yaml` 即可复现构建（详见 [CONTRIBUTING.md](./CONTRIBUTING.md)）。

## 致谢与链接

- **在线交互展示：** [pygmalion.xyz/typefaces/hibana](https://pygmalion.xyz/typefaces/hibana#typeface-section-highlights)
- **作者与贡献者：** [AUTHORS.txt](./AUTHORS.txt) · [CONTRIBUTORS.txt](./CONTRIBUTORS.txt) · [CONTRIBUTING.md](./CONTRIBUTING.md)
- **开源协议：** [SIL Open Font License 1.1](./OFL.txt)
