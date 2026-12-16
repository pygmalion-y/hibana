<h1 align="center">
  <picture>
    <img src="./hibana.svg" alt="hibana" title="hibana">
  </picture>
</h1>

<p align="center">
  <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>
</p>

> “If our voice were loud enough to threaten the fireworks, there might still be a chance to make a difference—but in truth, our voice is so faint that only those who listen closely can hear it.”

*hibana* (火花), literally “spark”, is an abrupt and grandiose premeditation. At the end of January 2012, I was staring out over Victoria Harbour from a window beside Nathan Road. The crowd below surged forward, evaporating the damp chill in the drizzle. Fireworks kept blooming, and everyone seemed caught in an infectious ecstasy. I have a habit of moving myself to emotion. I am drawn to old things in dim light, the sky turning from violet to indigo at dusk, the rust beneath an old house's drainpipe, the rehearsed unpredictability of cool, wet weather, and the sudden current that runs through you unannounced. When the final firework rose, the crowd gave its breath to that climbing point of light. I am obsessed with that silence—it satisfies an eager, almost certain, yet unrealistic expectation. When it burst, everyone was illuminated in a single brilliant instant, finding their own reflection in the spark.

*hibana* is a proof of presence. Born of personal motives, it is both my externalization and my reflection. It is an open-source sans-serif typeface committed to supporting languages worldwide. First released in the spring of 2020 in a single weight (**450 SubMedium**, sitting between Regular and Medium), it features relatively wide proportions. Its name comes from Naoki Matayoshi's novella *Hibana*, winner of the 153rd Akutagawa Prize.

## How to Use

Download packaged builds from [Releases](https://github.com/pygmalion-y/hibana/releases), or grab individual files directly from this repository. You can also preview the typeface in [`Specimen.pdf`](./Specimen.pdf).

| Use case | Files | Notes |
| :--- | :--- | :--- |
| **Desktop** | [`Hibana-45SubMedium.otf`](./Hibana-45SubMedium.otf) | Install via Font Book (macOS) or Fonts (Windows / Linux) |
| **Web** | [`Hibana-45SubMedium.woff2`](./Hibana-45SubMedium.woff2), [`Hibana-45SubMedium.woff`](./Hibana-45SubMedium.woff) | Self-hosted web fonts (`woff2` primary, `woff` fallback) |
| **Source** | [`Hibana-45 SubMedium.ufo`](./Hibana-45%20SubMedium.ufo), [`hibana.glyphspackage`](./hibana.glyphspackage), [`hibana.glyphs`](./hibana.glyphs) | Open in Glyphs, RoboFont, or FontForge to build derivatives |
| **Specimen** | [`Specimen.pdf`](./Specimen.pdf) | Character set and layout preview |

### Web

Host the `.woff2` and `.woff` files on your server and declare the font face in CSS:

```css
@font-face {
  font-family: 'Hibana 45 SubMedium';
  src: url('Hibana-45SubMedium.woff2') format('woff2'),
       url('Hibana-45SubMedium.woff') format('woff');
  font-weight: 450;
  font-style: normal;
  font-display: swap;
}

body {
  font-family: 'Hibana 45 SubMedium', sans-serif;
}
```

*Note: `450` matches the 45 SubMedium weight; if your setup only maps standard 100-step weights, `500` works as a fallback.*

## License

*hibana* is released under the **[SIL Open Font License 1.1](./LICENSE.md)**. In short: use, modify, and share freely—just do not sell the font files by themselves.

### Permitted

- **Personal & commercial use** — websites, logos, branding, print, and client work.
- **Modification** — add glyphs, refine curves, adjust metrics, or extend language coverage.
- **Embedding & bundling** — embed in websites, PDFs, and apps, or bundle with open-source and commercial software.
- **Redistribution** — share original or modified versions freely.

### Conditions

- **No standalone resale** — font files (original or modified) cannot be sold by themselves, though you may sell designs or software that use or bundle them.
- **Keep the license notice** — include the copyright notice and [`LICENSE.md`](./LICENSE.md) whenever redistributing or bundling the font.
- **Stay under OFL 1.1** — any modified version of the font must also be released under the SIL Open Font License 1.1.
- **No implied endorsement** — do not use the author's name to promote or endorse modified versions without permission.

<details>
<summary>Frequently Asked Questions</summary>

**Can I use hibana on a commercial website or in client logo work?**  
Yes. Commercial use is completely free, and you are free to sell design work created with the font.

**Can I bundle it inside a paid app or commercial software?**  
Yes, as long as the font is bundled as part of the product rather than sold standalone, and the license notice is included.

**Can I modify the font and publish my version in an open-source project?**  
Yes. Keep the original copyright notice and release your modified font under the SIL Open Font License 1.1.

**Can I sell a font pack containing hibana?**  
No. The font files themselves cannot be sold on their own, whether original or modified.

</details>
