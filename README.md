<h1 align="center">
  <img src="./hibana.svg" alt="hibana" title="hibana">
</h1>

<p align="center">
  <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>
</p>

> “If our voices were loud enough to threaten the fireworks, perhaps we could change something, but in reality our voices are pitifully small; only those who truly want to listen can hear them.”

*hibana* (火花), literally “spark”, is an abrupt and grandiose premeditation. At the end of January 2012, I was staring out over Victoria Harbour from a window beside Nathan Road. The crowd below surged forward, evaporating the damp chill in the drizzle. Fireworks kept blooming, and everyone seemed caught in an infectious ecstasy. I have a habit of moving myself to emotion. I am drawn to old things in dim light, the sky turning from violet to indigo at dusk, the rust beneath an old house's drainpipe, the rehearsed unpredictability of cool, wet weather, and the sudden current that runs through you unannounced. When the final firework rose, the crowd held its breath for that rising ball of fire. I am obsessed with that silence—it satisfies an eager, almost certain, yet unrealistic expectation. When it burst, everyone was illuminated in a single brilliant instant, finding their own reflection in the spark.

*hibana* is a proof of presence. Designed from this selfish impulse, it is both my externalization and my reflection. It is an open-source sans-serif typeface committed to supporting languages worldwide. First released in the spring of 2020 in a single weight (**Regular**, optically tuned around a sub-medium weight between Regular and Medium), it features relatively wide proportions. Its name comes from Naoki Matayoshi's novella *Hibana*, winner of the 153rd Akutagawa Prize.

## Features

Explore interactive previews of these highlights on the [Hibana typeface page](https://pygmalion.xyz/typefaces/hibana#typeface-section-highlights).

- **Multilingual script coverage** — Broad support for **Latin Extended**, **Cyrillic**, and **Greek**, keeping tone, rhythm, and wide proportions consistent across writing systems.
- **Localized forms** — Language-specific alternates for **Romanian & Moldovan** (comma-accented `Ș/ș`, `Ț/ț`), **Bulgarian & Serbian Cyrillic**, and **Turkic languages** (Azerbaijani, Crimean Tatar, Kazakh, Tatar, Turkish).
- **Stylistic flexibility** — Four stylistic sets (`ss01`–`ss04`) offering single-storey `a` and `g`, a bisecting `Q`, and kinetic alternates for `a, e, g, s, G, S` without disrupting text color.
- **True Small Caps** — Dedicated small-cap glyphs across Latin, Cyrillic, and Greek via OpenType (`smcp`, `c2sc`), plus a standalone [`HibanaSC-Regular.ttf`](./fonts/ttf/HibanaSC-Regular.ttf) for environments without OpenType support.
- **Rich ligatures** — Standard `f`-ligatures alongside an extensive set of discretionary ligatures (`Th`, `Qu`, `Qy`, `ct`, `st`, `fb`, `fk`, `ft`, and more) for smoother joining behavior, plus historical long-`s` (`ſ`) ligatures.
- **Figures & contextual time** — Proportional and tabular lining/oldstyle figures, slashed zero, arbitrary fractions, superscripts/subscripts, ordinals, and a contextual colon (`calt`) that optically centers between digits (e.g., `09:41:07`).
- **Case-sensitive & fullwidth punctuation** — Uppercase-tuned diacritics and lining forms (`case`), plus fullwidth punctuation (`fwid`) for cleaner alignment alongside CJK text.

### OpenType Features

| Tag | Feature | Details |
| :--- | :--- | :--- |
| `locl` | Localized Forms | Bulgarian & Serbian Cyrillic, Romanian & Moldovan, and Turkic (`AZE`, `CRT`, `KAZ`, `TAT`, `TRK`) forms |
| `ss01` | Single-Storey `a` | Alternate single-storey Latin `a` (with diacritics) and Cyrillic `а` |
| `ss02` | Kinetic `a, e, g, s, G, S` | Expressive alternate letterforms for `a`, `e`, `g`, `s`, `G`, `S` and accented variants |
| `ss03` | Bisecting `Q` | Alternate uppercase `Q` with a bisecting tail |
| `ss04` | Single-Storey `g` | Alternate single-storey `g` and accented variants |
| `smcp` / `c2sc` | Small Caps | Lowercase and uppercase to true Small Caps (Latin, Cyrillic, Greek) |
| `liga` / `dlig` / `hlig` | Ligatures | Standard (`fi`, `fl`, `ff`, `ffi`, `ffl`), discretionary (`Th`, `Qu`, `ct`, `st`, extended `f`-pairs), and historical (`ſ`) ligatures |
| `calt` | Contextual Alternates | Vertically centered colon between figures for timestamps and ratios (e.g., `09:41:07`) |
| `lnum` / `onum` / `pnum` / `tnum` | Figure Styles | Lining, oldstyle, proportional, and tabular numerals |
| `zero` / `frac` / `sups` / `subs` / `ordn` | Numeric & Scientific | Slashed zero, arbitrary fractions, superscripts, subscripts/inferiors (`sinf`), and ordinals |
| `case` / `fwid` | Case & Fullwidth | Case-sensitive accents/figures and fullwidth punctuation |

## How to Use

Download packaged builds from [Releases](https://github.com/pygmalion-y/hibana/releases), or grab individual files directly from this repository. You can also preview the typeface in [`Specimen.pdf`](./Specimen.pdf).

| Use case | Files | Notes |
| :--- | :--- | :--- |
| **Desktop** | [`fonts/ttf/Hibana-Regular.ttf`](./fonts/ttf/Hibana-Regular.ttf), [`fonts/otf/Hibana-Regular.otf`](./fonts/otf/Hibana-Regular.otf) | Install via Font Book (macOS) or Fonts (Windows / Linux); [`HibanaSC-Regular.ttf`](./fonts/ttf/HibanaSC-Regular.ttf) provides standalone Small Caps |
| **Web** | [`fonts/webfonts/Hibana-Regular.woff2`](./fonts/webfonts/Hibana-Regular.woff2), [`fonts/webfonts/Hibana-Regular.woff`](./fonts/webfonts/Hibana-Regular.woff) | Self-hosted web fonts (`woff2` primary, `woff` fallback), or use via [Fontsource](https://fontsource.org/fonts/hibana) (`@fontsource/hibana`) |
| **Source** | [`sources/hibana.glyphspackage`](./sources/hibana.glyphspackage), [`sources/Hibana-Regular.ufo`](./sources/Hibana-Regular.ufo), [`sources/config.yaml`](./sources/config.yaml) | Build reproducibly with `gftools builder sources/config.yaml` or open in Glyphs / RoboFont / FontForge |
| **Specimen** | [`Specimen.pdf`](./Specimen.pdf) | Character set and layout preview |

### Web

#### Via Fontsource

*hibana* is available on [Fontsource](https://fontsource.org/fonts/hibana) ([npm](https://www.npmjs.com/package/@fontsource/hibana)); standalone Small Caps is also available as [`@fontsource/hibana-sc`](https://fontsource.org/fonts/hibana-sc).

Install the package:

```sh
npm install @fontsource/hibana
```

Import once in your application's entry file:

```js
import '@fontsource/hibana';
```

Or load the stylesheet directly via jsDelivr CDN:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/hibana@6.0.1/index.css" />
```

Apply the font family in CSS:

```css
body {
  font-family: 'Hibana', sans-serif;
  font-weight: 400;
  font-style: normal;
}
```

#### Self-Hosted

Host the `.woff2` and `.woff` files on your server and declare the font face in CSS:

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

## License

*hibana* is released under the **[SIL Open Font License 1.1](./OFL.txt)**. In short: use, modify, and share freely—just do not sell the font files by themselves.

### Permitted

- **Personal & commercial use** — websites, logos, branding, print, and client work.
- **Modification** — add glyphs, refine curves, adjust metrics, or extend language coverage.
- **Embedding & bundling** — embed in websites, PDFs, and apps, or bundle with open-source and commercial software.
- **Redistribution** — share original or modified versions freely.

### Conditions

- **No standalone resale** — font files (original or modified) cannot be sold by themselves, though you may sell designs or software that use or bundle them.
- **Keep the license notice** — include the copyright notice and [`OFL.txt`](./OFL.txt) whenever redistributing or bundling the font.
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
