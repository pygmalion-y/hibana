<div align="center">

<h1>
  <img src="./hibana.svg" alt="hibana — Open-source multilingual sans-serif typeface" title="hibana" />
</h1>

**An open-source, wide-proportioned sans-serif typeface for Latin Extended, Cyrillic, and Greek.**

1,480 glyphs · True Small Caps · 4 Stylistic Sets (`ss01`–`ss04`) · 26 OpenType features · SIL OFL 1.1 (free for personal & commercial use).

[![GitHub release](https://img.shields.io/github/v/release/pygmalion-y/hibana?style=flat&color=18181b)](https://github.com/pygmalion-y/hibana/releases)
[![Fontsource](https://img.shields.io/npm/v/%40fontsource%2Fhibana?label=fontsource&style=flat&color=18181b)](https://fontsource.org/fonts/hibana)
[![npm downloads](https://img.shields.io/npm/dm/%40fontsource%2Fhibana?style=flat&color=18181b)](https://www.npmjs.com/package/@fontsource/hibana)
[![License: SIL OFL 1.1](https://img.shields.io/badge/License-SIL%20OFL%201.1-18181b.svg)](./OFL.txt)
[![GitHub stars](https://img.shields.io/github/stars/pygmalion-y/hibana?style=flat&color=18181b)](https://github.com/pygmalion-y/hibana/stargazers)

**English** · [简体中文](./README.zh-CN.md)

[Specimen](#specimen) · [Story](#story) · [Features](#features) · [OpenType](#opentype-features) · [How to Use](#how-to-use) · [License](#license) · [FAQ](#faq)

</div>

---

## Specimen

<p align="center">
  <img src="./screenshots/specimen-showcase.png" alt="hibana typeface specimen showing Latin Extended, Cyrillic, Greek, wide proportions, contextual numerals, and ligatures" width="100%" />
</p>

> **Interactive preview:** Test live typing, stylistic sets, and glyph outlines on the [Hibana typeface page](https://pygmalion.xyz/typefaces/hibana#typeface-section-highlights), or open [`Specimen.pdf`](./Specimen.pdf).

### At a Glance

| Spec | Details |
| --- | --- |
| **Style & Weight** | Wide-proportioned sans-serif · **Regular** (optically tuned sub-medium) + standalone **Small Caps** (`HibanaSC-Regular`) |
| **Glyphs & Scripts** | **1,480 glyphs** (743 Unicode codepoints) · Latin Extended, Cyrillic, Greek |
| **OpenType Features** | `locl`, `ss01`–`ss04`, `smcp`, `c2sc`, `liga`, `dlig`, `hlig`, `calt`, `lnum`, `onum`, `pnum`, `tnum`, `zero`, `frac`, `sups`, `subs`, `sinf`, `ordn`, `case`, `fwid` |
| **Formats** | Desktop (`OTF`, `TTF`), Web (`WOFF2`, `WOFF`, Fontsource `@fontsource/hibana`), Open Sources (`.glyphspackage`, `.ufo`) |
| **License** | [SIL Open Font License 1.1](./OFL.txt) — Free for personal, editorial, and commercial projects |

## Built For

- **Multilingual editorial & web typography** — Unified wide proportions and optical rhythm across Latin Extended, Cyrillic, and Greek, with localized forms (`locl`) for Romanian, Moldovan, Bulgarian, Serbian, and Turkic languages.
- **Branding, UI & CJK-Latin pairing** — Sub-medium optical weight, contextual centered time colons (`09:41:07`), and fullwidth punctuation (`fwid`) that align cleanly alongside Chinese, Japanese, and Korean text.
- **Commercial & open-source products** — Ready for desktop design, self-hosted web apps, or one-command npm install via `@fontsource/hibana` with zero licensing fees.

## Story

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

Download packaged builds from [Releases](https://github.com/pygmalion-y/hibana/releases), or grab individual files directly from this repository.

| Use case | Files | Notes |
| :--- | :--- | :--- |
| **Desktop** | [`fonts/ttf/Hibana-Regular.ttf`](./fonts/ttf/Hibana-Regular.ttf), [`fonts/otf/Hibana-Regular.otf`](./fonts/otf/Hibana-Regular.otf) | Install via Font Book (macOS) or Fonts (Windows / Linux); [`HibanaSC-Regular.ttf`](./fonts/ttf/HibanaSC-Regular.ttf) provides standalone Small Caps |
| **Web** | [`fonts/webfonts/Hibana-Regular.woff2`](./fonts/webfonts/Hibana-Regular.woff2), [`fonts/webfonts/Hibana-Regular.woff`](./fonts/webfonts/Hibana-Regular.woff) | Self-hosted web fonts (`woff2` primary, `woff` fallback), or use via [Fontsource](https://fontsource.org/fonts/hibana) (`@fontsource/hibana`) |
| **Source** | [`sources/hibana.glyphspackage`](./sources/hibana.glyphspackage), [`sources/Hibana-Regular.ufo`](./sources/Hibana-Regular.ufo), [`sources/config.yaml`](./sources/config.yaml) | Build reproducibly with `gftools builder sources/config.yaml` or open in Glyphs / RoboFont / FontForge |
| **Specimen** | [`Specimen.pdf`](./Specimen.pdf) | Character set and layout preview |

### Web

#### Via Fontsource (Recommended)

*hibana* is available on [Fontsource](https://fontsource.org/fonts/hibana) ([npm](https://www.npmjs.com/package/@fontsource/hibana)); standalone Small Caps is also available as [`@fontsource/hibana-sc`](https://fontsource.org/fonts/hibana-sc).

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

Apply the font family (and optional OpenType stylistic sets) in CSS:

```css
body {
  font-family: 'Hibana', sans-serif;
  font-weight: 400;
  font-style: normal;
  /* Optional: enable single-storey a/g, bisecting Q, or tabular numerals */
  font-feature-settings: "ss01" 0, "ss03" 0, "tnum" 1;
}
```

<details>
<summary><strong>Self-Hosted <code>@font-face</code></strong></summary>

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

</details>

## License

*hibana* is released under the **[SIL Open Font License 1.1](./OFL.txt)**. In short: use, modify, and share freely—just do not sell the font files by themselves.

| Permitted | Conditions |
| :--- | :--- |
| **Personal & commercial use** — websites, logos, branding, print, and client work | **No standalone resale** — original or modified font files cannot be sold by themselves |
| **Modification** — add glyphs, refine curves, adjust metrics, or extend scripts | **Keep the license notice** — include the copyright notice and [`OFL.txt`](./OFL.txt) when redistributing |
| **Embedding & bundling** — embed in websites, PDFs, apps, or commercial software | **Stay under OFL 1.1** — derivative fonts must also be released under SIL OFL 1.1 |
| **Redistribution** — share original or modified versions freely | **No implied endorsement** — do not use the author's name to endorse modified versions |

## FAQ

**Can I use hibana on a commercial website or in client logo work?**
Yes. Commercial use is completely free under SIL OFL 1.1, and you are free to sell design work created with the font.

**Can I bundle it inside a paid app or commercial software?**
Yes, as long as the font is bundled as part of the product rather than sold standalone, and [`OFL.txt`](./OFL.txt) is included.

**Can I modify the font and publish my version in an open-source project?**
Yes. Keep the original copyright notice and release your modified font under the SIL Open Font License 1.1.

**Can I sell a font pack containing hibana?**
No. The font files themselves cannot be sold on their own, whether original or modified.

**How do I enable Small Caps or Stylistic Sets (`ss01`–`ss04`) on the web?**
Use `font-variant-caps: small-caps;` (or load `@fontsource/hibana-sc` for apps without OpenType support) and `font-feature-settings: "ss01" 1, "ss04" 1;` for stylistic alternates.

**How do I build hibana from source?**
Clone the repository and run `gftools builder sources/config.yaml` (see [CONTRIBUTING.md](./CONTRIBUTING.md)).

## Credits & Links

- **Interactive Showcase:** [pygmalion.xyz/typefaces/hibana](https://pygmalion.xyz/typefaces/hibana#typeface-section-highlights)
- **Authors & Contributors:** [AUTHORS.txt](./AUTHORS.txt) · [CONTRIBUTORS.txt](./CONTRIBUTORS.txt) · [CONTRIBUTING.md](./CONTRIBUTING.md)
- **License:** [SIL Open Font License 1.1](./OFL.txt)
