# Contributing to *hibana*

Contributions—whether new language coverage, glyph refinements, kerning improvements, or OpenType feature fixes—are welcome under the **[SIL Open Font License 1.1](./OFL.txt)**.

## Editing the Sources

Source files live in [`sources/`](./sources/):

- [`sources/hibana.glyphspackage`](./sources/hibana.glyphspackage) — Glyphs source package
- [`sources/Hibana-Regular.ufo`](./sources/Hibana-Regular.ufo) — Unified Font Object (compatible with RoboFont, FontForge, and Glyphs)
- [`sources/config.yaml`](./sources/config.yaml) — `gftools builder` configuration

## Building Reproducibly

```sh
gftools builder sources/config.yaml
```

## Pull Request Guidelines

1. Keep edits focused (e.g., a single script extension, kerning pass, or feature fix).
2. Rebuild binaries via `gftools builder sources/config.yaml` only when requested or clearly scoped in your PR.
3. Add your name to [`CONTRIBUTORS.txt`](./CONTRIBUTORS.txt) if you would like to be credited.
4. All contributions are licensed under the SIL Open Font License 1.1.
