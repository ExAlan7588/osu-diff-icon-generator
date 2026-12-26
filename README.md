**English** | [繁體中文](README.zh-TW.md)

# osu! Difficulty Icon Generator

**[Open the generator →](https://exalan7588.github.io/osu-diff-icon-generator/)**

A single-file, offline-capable web tool that generates osu! difficulty icons for all four game modes — osu!, osu!taiko, osu!catch and osu!mania — using the official osu-web icon glyphs and the official star-rating colour gradient. Includes the grey `NA` (no difficulty) icon.

![Preview](docs/screenshot-en.png)

## Features

- **Four game modes** — osu!, osu!taiko, osu!catch, osu!mania.
- **Three sources** — Star Rating (generated gradient), Tier (official wiki icons) or **hiderikzki icons** (pre-rendered hosted 16 / 32 px icons, 0.1★ steps).
- **Source: Star Rating** — type a rating (0.00–9.00+), use the slider, or **click / drag directly on the spectrum bar**. Colours follow osu-web's `getDiffColour()`; `< 0.1★` renders the grey `#AAAAAA` NA icon, `≥ 9★` is black `#000000`. Downloaded PNGs need an image host before they can be pasted on the forum.
- **Source: Tier** — Easy / Normal / Hard / Insane / Expert / Expert+ / NA, one click each; links use the official 16×16 wiki PNGs.
- **Source: hiderikzki icons** — 0.1–9.0 in 0.1★ steps from [hiderikzki/osu-difficulty-icons](https://github.com/hiderikzki/osu-difficulty-icons) (GPL-3.0), in 16 px or 32 px (`@2x`). The icon is hotlinked from their GitHub, so the copied BBCode / URL works on the forum without an image host. (No grey NA icon; use the Tier source for NA.)
- **Custom colour override** — any hex colour (generated sources only).
- **Export** — transparent PNG at 16 / 32 / 64 / 128 / 256 / 512 px (hiderikzki source: 16 / 32 px), or a ZIP containing all seven tiers (generated sources).
- **Forum helpers** — copy BBCode or image URL: official wiki links for Tier / NA, hiderikzki raw links for the hiderikzki source. Generated star-gradient icons have no official link.
- **Bilingual UI** — 繁體中文 / English toggle, remembered in `localStorage`.
- **Zero dependencies** — no build step, no tracking; generated sources work offline, and the hiderikzki source simply loads icons from GitHub.

## Usage

- **Online:** <https://exalan7588.github.io/osu-diff-icon-generator/>
- **Offline:** download [`index.html`](index.html) and open it in any modern browser (double-click).
- **Posting on the osu! forum:** Tier / NA icons and the hiderikzki source give copy-ready BBCode / URLs. Icons generated from the Star Rating source must be uploaded to an image host first (or pick the hiderikzki source for already-hosted star-gradient icons).

## Tier colours and ranges

| Tier | Colour | Star range |
| --- | --- | --- |
| Easy | `#4EBFFF` | 0.0 – 1.99★ |
| Normal | `#66FF91` | 2.0 – 2.69★ |
| Hard | `#F7E85D` | 2.7 – 3.99★ |
| Insane | `#FF7E68` | 4.0 – 5.29★ |
| Expert | `#FE3C71` | 5.3 – 6.49★ |
| Expert+ | `#6662DD` | 6.5★ and above |
| NA (no difficulty) | `#AAAAAA` | `< 0.1★` (and unrated maps) |

Star-rating colours use osu-web's `getDiffColour()`: domain `[0.1, 1.25, 2, 2.5, 3.3, 4.2, 4.9, 5.8, 6.7, 7.7, 9]`, stops `#4290FB`, `#4FC0FF`, `#4FFFD5`, `#7CFF4F`, `#F6F05C`, `#FF8068`, `#FF4E6F`, `#C645B8`, `#6563DE`, `#18158E`, `#000000`, interpolated in RGB with gamma 2.2. `< 0.1★` → `#AAAAAA`, `≥ 9★` → `#000000`.

## Hosting on GitHub Pages

This repository is served directly from the `main` branch root, with `index.html` as the entry point.

To re-enable it on another fork: **Settings → Pages → Build and deployment** → Source **Deploy from a branch** → Branch **`main`** / **`/ (root)`**.

## Sources

- [beatmap-helper.ts](https://github.com/ppy/osu-web/blob/master/resources/js/utils/beatmap-helper.ts) — `getDiffColour()` formula (osu-web)
- [extra.svg](https://github.com/ppy/osu-web/blob/master/resources/fonts/extra/extra.svg) — `mode-osu`, `mode-taiko`, `mode-ctb`, `mode-mania` vector glyphs (osu-web)
- [spectrum.svg](https://github.com/ppy/osu-wiki/blob/master/wiki/shared/star-rating/spectrum.svg) — star-rating spectrum reference (osu! wiki)
- [wiki diff PNG](https://github.com/ppy/osu-wiki/tree/master/wiki/shared/diff) — official 16×16 tier icons (osu! wiki)
- [osu-resources](https://github.com/ppy/osu-resources) — osu! artwork
- [hiderikzki/osu-difficulty-icons](https://github.com/hiderikzki/osu-difficulty-icons) — pre-rendered star-gradient icons for the optional hiderikzki source (hotlinked from GitHub, GPL-3.0)

## AI disclosure

This project was built with AI assistance: the code, icon rendering, colour lookup logic, UI text and README were largely drafted by an AI coding agent, then reviewed and published by the repository owner.

## License

- **Original code** in this repository (UI, canvas rendering and export logic in `index.html`) is licensed under the [MIT License](LICENSE).
- **Embedded third-party assets are not covered by MIT:**
  - osu! icon glyphs (`mode-*`) from [ppy/osu-web](https://github.com/ppy/osu-web) — AGPL-3.0-or-later.
  - Tier colours, the star-rating colour table / spectrum and the official 16×16 icons from the [osu! wiki](https://github.com/ppy/osu-wiki) and [ppy/osu-resources](https://github.com/ppy/osu-resources) — [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Keep attribution and use them non-commercially.
  - hiderikzki icons are not included in this repository; the page only links to / fetches them at runtime from [hiderikzki/osu-difficulty-icons](https://github.com/hiderikzki/osu-difficulty-icons) (GPL-3.0).
- osu! is a trademark of ppy Pty Ltd. This is a fan-made tool and is not affiliated with or endorsed by ppy.
