# Editorial — a Miniflux theme

A dark, editorial reading theme for [Miniflux](https://miniflux.app/). Built around a calm warm-neutral palette in OKLCH, a real typographic hierarchy, and the restraint of a good print magazine. Two files — `theme.css` for the full visual treatment, and an optional `theme.js` that replaces every Miniflux icon with [Phosphor Icons](https://phosphoricons.com/) — no build step.

![Editorial theme — article view](screenshots/article.png)

## Why this theme

Most Miniflux themes recolour the default and stop there. This one treats the reader as a typographic system:

- **A genuine reading experience.** Body text is set at a comfortable measure and rhythm, with a brighter "lede" text colour that sits below pure white so long articles never glare.
- **Hierarchy that actually ranks.** In the article view, attention flows title → source → metadata → body. The headline is the brightest element, the feed byline is the clear second rank, and dates, tags and links recede into one quiet band.
- **OKLCH colour throughout.** The palette is perceptually even along the lightness axis, so contrast steps feel consistent instead of muddy. Change one token block and the whole theme follows.
- **Tabular figures, letterspaced kickers, optical spacing.** Counters use tabular numerals, category tags read as small letterspaced kickers, and the keyboard-highlighted entry gets a left accent border instead of a heavy fill.
- **Works out of the box.** No font files to install. It loads Inter and JetBrains Mono from Google Fonts automatically. If you own the commercial primaries, drop them in and the theme upgrades itself.

## Quick start

1. Open Miniflux and go to **Settings → Custom CSS**.
2. Paste the full contents of [`theme.css`](theme.css).
3. Go to **Settings → Integrations → trusted external font hosts** (or the **External font hosts** field) and add:
   ```
   fonts.googleapis.com fonts.gstatic.com
   ```
4. Save. That's it. The theme runs on Inter (body and UI) and JetBrains Mono (code and counters), loaded from Google Fonts.
5. **(Optional) Phosphor icons.** Open **Settings → Custom JavaScript**, paste the full contents of [`theme.js`](theme.js), save. Every icon across the app — entry actions, header nav, settings, feed list — switches to Phosphor Regular. Skip this step and Miniflux's default sprite is used; the CSS theme works either way.

## Typography

The theme uses a two-tier font strategy. It ships referencing two commercial primaries, and falls back to close free analogues if those are not present, so a fork is always cohesive without any setup.

| Role | Primary (self-hosted) | Free fallback (Google Fonts) |
|------|----------------------|------------------------------|
| Body and UI | National 2 (Klim Type Foundry) | Inter |
| Code and counters | Berkeley Mono (Berkeley Graphics) | JetBrains Mono |

Inter is the closest free analogue to National 2: same neo-grotesque genealogy, similar x-height, comparable optical weight at small sizes. JetBrains Mono mirrors Berkeley Mono as a designed-as-display monospace with a similar width and "designed object" feel.

### Using the commercial fonts (optional)

If you have licensed **National 2** and **Berkeley Mono**, you can run the full intended experience. These font files are not distributed with this repository, by licence and on principle. Provide your own:

1. Export WOFF2 files for these weights and name them as the `@font-face` block in `theme.css` expects:
   - `national2-regular.woff2`, `national2-regular-italic.woff2`, `national2-medium.woff2`, `national2-bold.woff2`, `national2-bold-italic.woff2`
   - `berkeley-mono-regular.woff2`, `berkeley-mono-bold.woff2`
2. Serve them at `/static/fonts/` (for a self-hosted Miniflux behind Caddy, place them in the webroot at that path).
3. The `@font-face` declarations pick them up automatically and the Google Fonts fallback drops away.

To use entirely different fonts, edit the `@font-face` block and the `--font-body` / `--font-mono` tokens in `:root`. Nothing else references font names directly.

## Colour system

A warm-neutral dark palette (hue roughly 75–85 in OKLCH). Every colour is a token in `:root`; edit the token block and the rest of the file follows.

| Token | Value | Role |
|-------|-------|------|
| `--bg-base` | `oklch(0.20 0.006 75)` | page background |
| `--bg-card` | `oklch(0.24 0.006 75)` | cards and containers |
| `--bg-elevated` | `oklch(0.27 0.006 75)` | hover and current item |
| `--fg-primary` | `oklch(0.95 0.008 85)` | headings and key text |
| `--fg-lede` | `oklch(0.84 0.010 85)` | body copy and bylines |
| `--fg-secondary` | `oklch(0.62 0.008 85)` | metadata |
| `--fg-tertiary` | `oklch(0.42 0.006 85)` | underlines, markers |
| `--accent` | `oklch(0.74 0.13 70)` | warm amber, hover only |

The accent is deliberately reserved for hover and selection, so the resting page stays neutral and the colour means something when it appears.

## What it covers

![Editorial theme — article list](screenshots/list.png)

The theme styles the whole Miniflux surface, not just the article view:

- Article (entry) view with the full hierarchy treatment and a constrained reading measure
- Article list with optical spacing, read-state dimming, and inline action buttons
- Header navigation and unread counters with tabular figures
- Category and feed list pages
- Letterspaced category tags as kickers
- Keyboard navigation highlight (current item)
- Forms, inputs, settings tables, the keyboard-shortcuts overlay, and pagination
- A responsive mobile layout

## Customising

Everything is driven by CSS custom properties in the `:root` block at the top of `theme.css`. To retheme:

- **Colours:** edit the token table above. Keep the lightness (first OKLCH value) steps roughly where they are to preserve contrast.
- **Fonts:** edit `--font-body`, `--font-mono`, and the `@font-face` block.
- **Reading measure:** the article column is capped at `44rem` on `article.entry`, with body paragraphs at `38em`.

All overrides use `!important` because Miniflux's built-in styles are aggressive and require it.

## Icons

`theme.js` replaces all 35 Miniflux sprite icons with [Phosphor Icons](https://phosphoricons.com/) Regular weight. The SVG path data is inlined — no CDN call, no external host to whitelist.

The swap works in two passes: it overrides Miniflux's `<template id="icon-NAME">` elements so the app's own toggle code clones Phosphor on every state change (read/unread, star/unstar), then does a one-time sweep of the initial server-rendered icons. A MutationObserver catches anything that loads dynamically.

Phosphor is by Helena Zhang and Tobias Fried, MIT licensed.

## Compatibility

- Built against current Miniflux (v2). The selectors track Miniflux's template class names.
- Requires a browser with OKLCH and `color-mix()` support (all evergreen browsers since 2023).
- `theme.js` requires no special permissions; `theme.css` makes one optional request to Google Fonts for the free fallback fonts.

## Contributing

Issues and pull requests welcome. If you fork it for a different palette or font pairing, a screenshot in the issue is appreciated.

## Licence and credits

The theme CSS is released under the MIT Licence (see [`LICENSE`](LICENSE)).

The commercial fonts it can optionally use are **not** included and are **not** covered by that licence:

- **National 2** is a trademark of [Klim Type Foundry](https://klim.co.nz/). Licence one from Klim to use it.
- **Berkeley Mono** is from [Berkeley Graphics](https://berkeleygraphics.com/). Licence one from them to use it.

The bundled fallbacks, [Inter](https://rsms.me/inter/) by Rasmus Andersson and [JetBrains Mono](https://www.jetbrains.com/lp/mono/), are open source under the SIL Open Font License and load from Google Fonts.
