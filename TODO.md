# Theme polish backlog

Open items after the v3 audit. Tier-prefixed; rough effort estimate in parens.

## P3 — Polish round

### Layout & spacing

- ✅ ~~Mobile expanded MENU separator~~ — hairline above first `<li>` of expanded ul
- ✅ ~~Fieldset section breaks~~ — centred 60% `::before` hairline (renders below legend rather than above; reads as editorial section opener)
- ✅ ~~Mobile body padding~~ — dropped 1rem override, body keeps 1.25rem across viewports

### Typography & colour

- [ ] **Lift the inline date separator to `--fg-tertiary`.** The `·` dots in entry-meta are currently `var(--fg-tertiary)` already (verified). Confirm the in-line `1 hour ago · 1 minute read` middle dot uses the same — Miniflux template uses a plain `·` character that inherits `--fg-secondary`. Consider wrapping or styling via `entry-reading-time::before { content: "·"; color: var(--fg-tertiary); padding: 0 0.5rem }` (10 min).
- [ ] **MENU toggle still reads as a label, not a control.** Mono uppercase tracked. Either add a thin chip outline (`border: 1px solid var(--border-subtle); border-radius: 6px; padding: 0.25rem 0.75rem`) or live with the chevron-rotation alone — current state has chevron rotation only (5–15 min depending on choice).

### Action-chip system

- [ ] **Five contexts, one chip style.** Mark-as-read (right-aligned, destructive bulk), page sub-nav (left, primary nav), entry actions (left, per-item primary), Settings `Update` (standalone form submit), Feeds Refresh (form button mixed with anchor chips). All look identical. Consider two visual variants:
  - **Ghost chip** (current): for nav and per-item actions.
  - **Primary chip** (filled): for the one canonical submit on each form (`Update`, `Login`, `Subscribe`).
  - Map by role, not by element type. Sketch first, decide on naming before coding (60–90 min).

## Stale artefacts

- [ ] **Delete or rewrite `HANDOVER.md`.** Both issues it tracks are resolved and its line-number references no longer match. Either remove or convert to a "Issues resolved in 2026-05 audit" note for the branch history (5 min).
- [ ] **Delete `audit/` screenshots from the working tree after sign-off.** They're disposable artefacts from the Playwright verification pass; not worth checking into git. The captures in `audit/v3-*.png` are the latest reference set if you want to keep them (1 min).

## Long-running improvements

- [ ] **Comment block at the top of `theme.css` listing `:has()` dependencies.** Several rules now depend on `:has()` (mobile MENU collapse, history/starred read-state restoration, mark-as-read alignment discriminator, source/category eyebrow placement). Browser floor: Safari 15.4+, Firefox 121+, Chrome 105+. Worth a one-screen note so anyone reading the file knows the cost of removing the dependency (5 min).
- [ ] **Codify the data-attribute toggle convention.** The earlier star-state bug came from assuming `data-toggle-starred="state"`. The actual convention is `data-toggle-<thing>="true"` (presence flag) + `data-value="<state>"` (semantic state). Add a comment next to the existing star/read toggle rules (3 min).
- [ ] **Custom CSS textarea is now 1213 lines and growing.** Consider extracting tokens, mobile rules, and component blocks into stable sections separated by a consistent `/* === FOO === */` banner, and add a table-of-contents at the top so jumping around with grep stays cheap. Re-paste workflow still requires the whole file (~38 KB), so no real benefit from splitting into multiple files — it's a single Custom-CSS field in Miniflux (15 min).

## Out of scope (Miniflux template limitations)

These would need upstream changes or JS injection — not pursuable from CSS:

- Bitmap favicons next to feed/source names render fuzzy against Phosphor Regular. Constrain to 14×14 instead of 16×16 to reduce the resolution gap, but they'll always look like screenshots vs vectors.
- Feed-counter parens `( 8 / 2374 )` can't be stripped purely with CSS without losing the numbers (the visible spans are interleaved with `.sr-only` and CSS can't selectively rewrite text content).
- Verbose action labels like "Refresh all feeds in the background" — Miniflux ships these; would need JS substitution.

## Done in v3

Reference list of what shipped during the audit/fix pass. No action needed.

- ✅ Starred-state icon uses `--accent`
- ✅ Mark-as-read right-align scoped to `/unread` only (via `[data-action="markPageAsRead"]`)
- ✅ Entry meta collapsed to one row with mid-dot separators
- ✅ Feed-card counter inline with title in mono/tabular
- ✅ Long source-name ellipsis on mobile
- ✅ Chevron rotates on MENU expand
- ✅ Mark-as-read chips fill the row on mobile
- ✅ Pagination opacity removed
- ✅ Mono font on Custom CSS / JS / filter-rule textareas
- ✅ Header inset aligned with article column edge
- ✅ Mobile MENU honours `aria-expanded`
- ✅ Form `accent-color` brings checkboxes/radios into palette
- ✅ `--fg-secondary` L lifted 0.62 → 0.66 for APCA Lc ~62
- ✅ Mobile entry-title letter-spacing -0.012em
