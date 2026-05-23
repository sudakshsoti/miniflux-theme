# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

Custom CSS + JS theme for [Miniflux](https://miniflux.app/) RSS reader. Two files, no build step:
- `theme.css` — paste into Miniflux Settings > Custom CSS
- `theme.js` (optional) — paste into Miniflux Settings > Custom JavaScript; replaces every Miniflux icon with Phosphor Icons Regular

## Setup

1. Paste `theme.css` into **Miniflux Settings > Custom CSS**
2. Set **External font hosts** to: `fonts.googleapis.com fonts.gstatic.com` (for the free fallback fonts)
3. **Optional (for the full commercial-font experience):** upload the WOFF2 files in `fonts/` to the Caddy webroot at `/static/fonts/`. Without these, the theme falls back to Inter + JetBrains Mono from Google Fonts — still cohesive, no manual setup required.
4. **Optional (Phosphor icons):** paste `theme.js` into **Miniflux Settings > Custom JavaScript**. No external dependencies or host permissions required.

## Architecture

### theme.css

Structure:
1. **Google Fonts `@import`** — Inter + JetBrains Mono, lazy-loaded only when the primary self-hosted fonts are missing
2. **`@font-face`** declarations for self-hosted National 2 (body) and Berkeley Mono (mono), served by Caddy at `/static/fonts/`
3. **Design tokens** in `:root` CSS variables (OKLCH-based, dark editorial palette)
4. **Component styles** — base, header, pagination, feed list, article view, forms, etc.

All styling uses CSS variables defined in `:root`. To change colors, only edit the token block. The rest of the file references `var(--token)`.

### theme.js (optional)

A single IIFE with no dependencies. Three moving parts:

1. **`PH` object** — 35 Miniflux sprite IDs mapped to Phosphor Regular SVG path-data strings (256×256 viewBox, `fill="currentColor"`). The `unstar` entry uses the Phosphor fill variant so a starred entry shows a filled star.
2. **`installTemplates()`** — runs immediately on script evaluation. For each sprite ID, finds the matching `<template id="icon-NAME">` in the DOM (created by Miniflux's server-side render) and replaces its content with a Phosphor SVG. This is the primary hook: Miniflux's own `setIconAndLabelElement()` clones from these templates on every toggle, so all subsequent state changes automatically use Phosphor.
3. **`sweepSubtree(root)` + `MutationObserver`** — a one-time sweep on `DOMContentLoaded` fixes the initial server-rendered `<svg class="icon"><use href="...#icon-NAME"/></svg>` elements. The observer handles any dynamic additions (AJAX navigation, template clones that bypass the `installTemplates` path). The observer disconnects during its own DOM writes to prevent re-entry loops.

## Color System

Editorial dark palette built in OKLCH (warm-neutral hue ~75–85):

| Token | Value | Role |
|-------|-------|------|
| `--bg-base` | `oklch(0.16 0.006 75)` | page background |
| `--bg-card` | `oklch(0.20 0.006 75)` | cards / containers |
| `--bg-elevated` | `oklch(0.23 0.006 75)` | hover / current item |
| `--fg-primary` | `oklch(0.95 0.008 85)` | body text |
| `--fg-secondary` | `oklch(0.62 0.008 85)` | meta text |
| `--accent` | `oklch(0.74 0.13 70)` | warm amber accent (hover only) |

## Typography

Two-tier system: a commercial primary the maintainer ships with, and a Google Fonts fallback that kicks in if the WOFF2s are missing.

- **Body + UI:** `National 2` (Klim, self-hosted) → `Inter` (Google) → system sans. Weights: 400 + italic, 500, 700 + italic
- **Code/mono:** `Berkeley Mono` (Berkeley Graphics, self-hosted) → `JetBrains Mono` (Google) → `ui-monospace` → system mono. Weights: 400, 700
- Variables: `--font-body` for everything text, `--font-mono` for code + tabular counters

Inter is the closest free analogue for National 2 — same neo-grotesque genealogy, similar x-height, comparable optical weight at small sizes. JetBrains Mono is the closest free analogue for Berkeley Mono — both are designed-as-display monospaces with similar widths and a comparable "designed object" feel.

## Key CSS Patterns

- **All overrides use `!important`** — Miniflux's built-in styles are aggressive and require it
- **Action buttons** ("Mark as read", "Star") are `<button>` elements inside `.item-meta-icons`, not `<a>` links — target both `a` and `button` selectors
- **Category tags** use outline chip style (`border: 1px solid var(--accent)`) with transparent background. They must not show `:visited` state
- **Keyboard-highlighted entry** (`.item.current-item`) uses neutral `--accent-bg` elevation + left accent border
- Hidden elements: `(+)` subscribe link, external article links in meta, top pagination

## Miniflux HTML Reference

Templates are Go templates embedded in the miniflux/v2 binary. Key structures:
- Entry list items: `<article class="item">` with `<header class="item-header">` and `<div class="item-meta">`
- Action buttons: `<button>` inside `<ul class="item-meta-icons">` with `data-toggle-status` / `data-toggle-starred` attributes
- Category tags: `<span class="category"><a href="...">`
- Unread counters: `.unread-counter-wrapper` / `.counter`
- Current item (keyboard nav): `.item.current-item`

### Icon / sprite system (load-bearing for theme.js)

Miniflux renders icons via an SVG sprite and `<template>` elements:

**Initial server render** (every icon in the app):
```html
<svg class="icon" aria-hidden="true">
  <use href="/static/bin/sprite.svg?v=…#icon-NAME"/>
</svg>
<span class="icon-label">Visible label</span>
```

**Client-side re-render on toggle** (`setIconAndLabelElement` in `app.js`):
1. Wipes button content (`setButtonToLoadingState` → blank during XHR)
2. Clones from `<template id="icon-NAME">` in the DOM
3. Appends the clone + a new `.icon-label` span

The full sprite ID list (35 entries): `about`, `add-category`, `add-feed`, `api`, `categories`, `chevron-down`, `comment`, `delete`, `edit`, `entries`, `external-link`, `feed-export`, `feed-import`, `feeds`, `history`, `home`, `logout`, `mark-all-as-read`, `mark-page-as-read`, `read`, `refresh`, `save`, `scraper`, `search`, `sessions`, `settings`, `share`, `show-all-entries`, `show-unread-entries`, `star`, `third-party-services`, `unread`, `unstar`, `up`, `users`.

**Toggle button data attributes** (action buttons in `.item-meta-icons` and `.entry-actions`):
- `data-toggle-status` with `data-value="read"` (current state: unread, shows `icon-read`) or `data-value="unread"` (current state: read, shows `icon-unread`)
- `data-toggle-starred` with `data-value="star"` (not starred, shows `icon-star`) or `data-value="unstar"` (starred, shows `icon-unstar`)
- `data-fetch-content-entry` — fetch original content → `icon-scraper`
- `data-action="save"` — save to read-later integration → `icon-save`

## Documentation Lookups (Context7)

Use Context7 MCP to fetch current documentation whenever the user asks about a library, framework, SDK, API, CLI tool, or cloud service -- even well-known ones like React, Next.js, Prisma, Express, Tailwind, Django, or Spring Boot. This includes API syntax, configuration, version migration, library-specific debugging, setup instructions, and CLI tool usage. Use even when you think you know the answer -- your training data may not reflect recent changes. Prefer this over web search for library docs.

Do not use for: refactoring, writing scripts from scratch, debugging business logic, code review, or general programming concepts.

### Steps

1. Always start with `resolve-library-id` using the library name and the user's question, unless the user provides an exact library ID in `/org/project` format
2. Pick the best match (ID format: `/org/project`) by: exact name match, description relevance, code snippet count, source reputation (High/Medium preferred), and benchmark score (higher is better). If results don't look right, try alternate names or queries (e.g., "next.js" not "nextjs", or rephrase the question). Use version-specific IDs when the user mentions a version
3. `query-docs` with the selected library ID and the user's full question (not single words)
4. Answer using the fetched docs
