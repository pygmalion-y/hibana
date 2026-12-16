<h1 align="center">
  <picture>
    <img src="./hibana.svg" alt="hibana" title="hibana">
  </picture>
</h1>

<p align="center">
  <a href="./README.md">English</a> · <strong>简体中文</strong>
</p>

> “如果我们的声音大得足以威胁到烟火，或许还有可能改变什么结果，但实际上我们的声音小得可怜，只有认真想听的人才听得见。”

hibana 火花，是突然而宏大的预谋。二〇一二年一月末，我在弥敦道旁的窗边，盯着维港出神。街上的人潮向前涌动，不断蒸发着细雨里的阴冷温度。烟花轮番上演，人群仿佛陷入易感的狂喜。我有一种自我感动的能力。我喜欢昏暗光线中的古旧事物，喜欢黄昏时天空逐渐变黑，喜欢老房子排水管底下的锈迹，也喜欢铺垫好的不出意外，潮湿阴冷的空气，和不经意间的毛骨悚然。当最后一发烟花升起时，人群将呼吸留给了那截上升中的火球。我沉迷于这种沉默，它满足了呼之欲出的热切和不切实际的期待。爆炸时，每个人都在灿烂的一瞬间被点亮，又在那片火花中找到自己的倒影。

hibana 是一份在场证明。它即出于这种私心设计，是我的外化，也是我的倒影。它是开源的无衬线体，致力于支持世界上的所有语言。它在二〇二〇年春发布，目前提供单一常规字重（**Regular**，视觉上介于常规体与中粗体之间），并具有相对较宽的字宽。名称源于又吉直树（Naoki Matayoshi）的同名中篇小说《火花》，该作获得了第 153 回芥川龙之介赏。

## 使用方式

你可以前往 [Releases 发布页](https://github.com/pygmalion-y/hibana/releases) 下载打包版本，或直接从本仓库获取所需文件。如需预览字体效果，可查看附带的 [`Specimen.pdf`](./Specimen.pdf) 字样。

| 使用场景 | 文件 | 说明 |
| :--- | :--- | :--- |
| **桌面端** | [`fonts/ttf/Hibana-Regular.ttf`](./fonts/ttf/Hibana-Regular.ttf)、[`fonts/otf/Hibana-Regular.otf`](./fonts/otf/Hibana-Regular.otf) | 下载后直接安装至系统字体库（macOS / Windows / Linux）；[`HibanaSC-Regular.ttf`](./fonts/ttf/HibanaSC-Regular.ttf) 为独立小型大写字母版本 |
| **网页端** | [`fonts/webfonts/Hibana-Regular.woff2`](./fonts/webfonts/Hibana-Regular.woff2)、[`fonts/webfonts/Hibana-Regular.woff`](./fonts/webfonts/Hibana-Regular.woff) | 自托管 Web 字体（优先使用 `woff2`，`woff` 作为回退） |
| **源文件 / 二次创作** | [`sources/hibana.glyphspackage`](./sources/hibana.glyphspackage)、[`sources/Hibana-Regular.ufo`](./sources/Hibana-Regular.ufo)、[`sources/config.yaml`](./sources/config.yaml) | 可运行 `gftools builder sources/config.yaml` 一键构建，或导入 Glyphs / RoboFont / FontForge 修改 |
| **字样预览** | [`Specimen.pdf`](./Specimen.pdf) | 字符集与排版效果预览 |

### 网页使用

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

body {
  font-family: 'Hibana', sans-serif;
}
```

## 开源协议

hibana 采用 **[SIL Open Font License 1.1](./OFL.txt)**（亦见 [`LICENSE.md`](./LICENSE.md)）协议发布。简而言之：你可以自由使用、修改和分享，但不得将字体文件本身单独售卖。

### 允许

- **个人与商业使用** — 可免费用于网站、Logo、品牌设计、印刷品及客户商业项目。
- **自由修改** — 可增补字符、调整字形曲线、优化间距或扩展多语言支持。
- **嵌入与打包** — 可嵌入网页、PDF、App，或随开源及商业软件一同打包分发。
- **自由分发** — 可分享原版或你的修改版本。

### 条件

- **禁止单独售卖字体文件** — 无论是原版还是修改后的字体文件，均不可单独出售；但可以出售使用该字体创作的设计作品或打包了该字体的软件。
- **保留版权与协议声明** — 再次分发或打包字体时，须一并保留版权声明及 [`LICENSE.md`](./LICENSE.md) 协议文本。
- **衍生版本延续 OFL 1.1** — 任何基于本字体修改的版本都必须继续采用 SIL Open Font License 1.1 协议发布。
- **不得暗示作者背书** — 未经许可，不得使用原作者名义为修改版本做宣传或背书。

<details>
<summary>常见问题</summary>

**可以用于公司网站或商业客户 Logo 设计吗？**  
可以，商业使用完全免费，你也可以正常出售使用该字体完成的设计作品。

**可以打包进付费 App 或商业软件中吗？**  
可以。只要字体是作为产品的一部分打包（而非单独出售字体文件），并保留协议声明即可。

**修改后可以发布到自己的开源项目里吗？**  
可以，保留原版权声明并继续以 SIL Open Font License 1.1 协议发布即可。

**可以把字体打包成字体合集单独售卖吗？**  
不可以。字体文件本身（无论原版或修改版）都不得单独售卖。

</details>
