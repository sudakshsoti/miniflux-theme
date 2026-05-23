# Handover — two unresolved theme.css issues

Branch: `feat/phosphor-icons`. Working file: `/Users/sudakshsoti/dev/miniflux-theme/theme.css`. Other recent fixes (header gap → space-between distribution, orphan pipe separator, chip restyle) all landed correctly.

---

## Issue 1 — Mark-as-read buttons won't right-align

### Symptom

On the Unread / History pages, the two chips `Mark this page as read` and `Mark all as read` should sit at the **right edge** of the band below the global header. They currently stay **left-aligned**, against every attempt so far.

### What we know works

The buttons **do** receive the chip styling (border, padding, gap, label visible). That confirms they live inside `.page-header` somewhere (the selectors at `theme.css:361–376` match them), and that `.icon-label { display: inline }` is applying. So the *button-level* rules are fine. Only the **container's `justify-content`** is the unknown.

### What we tried (none worked)

All of these are currently in `theme.css` and none of them are repositioning the chips:

```css
.page-header > div.page-button-group,
.page-header .page-button-group,
.page-header > div:has(> button.page-button)         /* line ~327 */

.page-header:has(> button.page-button)               /* line ~341 */

.page-header:has(> form.page-header-action-form)     /* line ~353 */

.page-header > nav:has(form.page-header-action-form) /* line ~362 */

.page-header > ul:has(form.page-header-action-form),
.page-header > div:has(form.page-header-action-form) /* line ~365 */
```

Each sets `display: flex !important; justify-content: flex-end !important; width: 100% !important;`. Zero visible effect.

### Most likely diagnosis

We've been **guessing the DOM**. None of `> button.page-button`, `> form.page-header-action-form`, `> nav:has(form…)`, `> ul:has(form…)`, `> div:has(form…)` matched — which means the actual wrapper is something we haven't enumerated, OR the forms/buttons are nested one level deeper than `:has(> …)` expects.

### First action in the next chat

**Inspect the DOM**. Either:

1. Ask Sudaksh to right-click → Inspect on the `Mark this page as read` button and paste the parent chain up to `.page-header`, or
2. Use `curl -s -b "<cookie>" http://miniflux-host/unread | grep -A 5 "page-header-action-form"` if creds are available.

Once the actual structure is known, this is a one-line fix — write the correct `:has()` selector (or direct selector) for whatever the real parent of the two buttons is.

### Selectors to remove once the real fix lands

The four "belt-and-braces" guess rules at `theme.css:327–379` are noise once the real container is known. Collapse them down to one rule targeting the actual element.

---

## Issue 2 — Header items don't visually align with the stroke below

### Symptom

Sudaksh: "it needs a tiny bit more space to match the stroke below". The global header's nav row (`.header nav > ul`) currently has `Unread` flush at the viewport's left edge and `Logout` flush at the right. The horizontal divider below the article entry (`hr`/`border-bottom` on entry cards) sits a touch inset from those edges. He wants the header items to **match that inset**.

### What we tried

Added `padding: 0.6rem 0.5rem !important` to `.header` (`theme.css:115–122`). User reports no visible difference.

### Most likely diagnosis

Two possibilities:

1. **Body padding asymmetry**: `body { padding: 0 1.25rem; max-width: 780px; margin: 0 auto }` (`theme.css:83–93`) governs the content gutter. But `.page-content, main { max-width: none !important }` (`theme.css:429`) breaks the max-width for the article column, so the article content's effective inset comes from somewhere else (likely a wrapper Miniflux ships). The header is sitting at one inset, the article content at another. They need to be reconciled — probably by either (a) putting the header in the same gutter wrapper as the article, or (b) measuring the article's actual left offset and matching it on `.header`.

2. **Per-element padding doesn't change the inset of the items**: `padding: 0.6rem 0.5rem` on `.header` pushes items in **from the `.header` element's edge**, but the stroke (`border-bottom` on `.header`) is at the SAME edge as the items' new offset — so visually nothing shifts relative to the stroke. To make items inset *from* the stroke, the stroke needs to extend further (or use a longer-than-element background gradient) OR the stroke needs to be a separate element below the nav at the content gutter width.

### First action in the next chat

Have Sudaksh send a screenshot annotated with the exact pixel offset he wants between header items and the article content's left edge. Then either:

- Wrap `.header nav` in a container that matches the article's `max-width` / `margin: 0 auto`, OR
- Re-do the stroke as a separate `<hr>`-like rule below `.header` with the same gutter as article content, dropping `border-bottom` from `.header`.

This is a layout-architecture call, not a one-line tweak.

---

## Reproduction state

Latest screenshot (Image #5, 2026-05-23 22:49): the header is correctly space-between distributed across one line (Unread at left edge, Logout at right edge), Logout no longer wraps to a second line, but the mark-as-read chips remain left-aligned and the header inset is unchanged from where it started.

All other theme work from this branch is shipped: header gap (now space-between with 1rem floor), orphan `|` separator (suppressed via `:has(+ .item-meta-info-reading-time)`), full-chip mark-as-read styling with labels visible.

## Files to look at first in the next chat

- `theme.css:309–396` — all mark-as-read flex-container attempts. The actual DOM for these buttons must be inspected before adding another guess.
- `theme.css:115–157` — header nav block, including the new `space-between` distribution and the failed inset attempt.
- `theme.css:83–93` — body padding/max-width that controls the page gutter.
