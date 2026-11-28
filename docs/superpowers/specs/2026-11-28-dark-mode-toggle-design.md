# Dark Mode Toggle — Design

**Date:** 2026-11-28
**Status:** Approved 2026-11-28
**Size:** Small change

## Intent

Visitors read this portfolio in low light and on dark-OS machines. Add a
persistent light/dark toggle that preserves the monograph's warm editorial
character instead of swapping in a generic black theme. This is a theme layer,
not a redesign.

## Goals

- One visible, keyboard-operable toggle. Both themes fully legible.
- First visit follows `prefers-color-scheme`; an explicit click persists in
  `localStorage` and wins from then on.
- No flash of the wrong theme on load.
- Visitors with JavaScript disabled still get OS dark mode.
- Print/PDF export stays on the light theme.
- Zero build steps, no new dependencies.

## Non-goals

- Redesigning layout, type, or spacing.
- Theming the `prototypes/` comparison pages.
- Multiple accent themes or a theme picker beyond light/dark.
- Animated theme transitions beyond a short color fade.

## Anti-goals

- Pure-black "OLED" dark mode that loses the parchment feel.
- A toggle that flickers on first paint or depends on a cookie.
- A second stylesheet that doubles maintenance.

## Constraints

- Hand-written HTML/CSS/vanilla JS, static files on Vercel.
- Body text and interactive labels meet WCAG AA (4.5:1) in both themes.
- Existing `--mono-*` token system is the seam; hardcoded colors move into it.
- `@media print` must remain legible on paper.

## Approaches Considered

1. **`[data-theme]` plus a duplicated dark token block.** Explicit and
   universally understood, but the same 20 values are written twice (once for
   the attribute, once for the no-JS media query) and can drift.
2. **`light-dark()` with `color-scheme` (chosen).** Each token is declared once
   as `light-dark(<light>, <dark>)`; `color-scheme` selects the pair. Native
   form controls and scrollbars follow automatically, no-JS works through a
   media query, and print forces light with one declaration. Baseline since
   2024, safe in 2026 browsers.
3. **System-only, no toggle.** Rejected: the request is a toggle.
4. **Separate `dark.css` loaded conditionally.** Rejected: doubles maintenance
   and risks a flash before the alternate sheet applies.

## Chosen Design

### Palette

Light values are the current tokens. Dark is a warm charcoal family, not black.

| Token | Light | Dark |
|---|---|---|
| `--mono-bg` | `#fcfbf9` | `#171412` |
| `--mono-surface` | `#ffffff` | `#1e1a17` |
| `--mono-surface-card` | `#f8f6f0` | `#241f1b` |
| `--mono-surface-hover` | `#f4efe4` | `#2b2521` |
| `--mono-ink` | `#191715` | `#f2ede4` |
| `--mono-ink-light` | `#4a463f` | `#d3cabc` |
| `--mono-ink-muted` | `#6e685f` | `#a79c8e` |
| `--mono-border` | `#e6e1d6` | `#3b342c` |
| `--mono-border-strong` | `#191715` | `#e8e1d5` |
| `--mono-accent` | `#b43e2b` | `#e68570` |
| `--mono-accent-soft` | `#fbf0ee` | `#3a221d` |
| `--mono-accent-hover` | `#963121` | `#f09b88` |
| `--mono-secondary-accent` | `#234739` | `#8fc3ad` |
| `--mono-secondary-soft` | `#edf5f1` | `#1e3029` |
| `--mono-on-ink` | `#ffffff` | `#171412` |
| `--mono-on-accent` | `#ffffff` | `#171412` |

Additional tokens absorb the current hardcoded values: `--mono-scrollbar`,
`--mono-scrollbar-hover`, `--mono-shadow`, `--mono-accent-ring`,
`--mono-status-dot`, `--mono-status-ring`, `--mono-status-text`,
`--mono-success-bg`, `--mono-success-border`, `--mono-success-text`.

### Behavior

- Inline `<head>` script (before stylesheets) reads `localStorage.theme`; if
  absent, it reads `prefers-color-scheme`; it sets `data-theme` on `<html>`.
- `color-scheme` is `light` by default and `dark` under
  `[data-theme="dark"]`. A media query applies dark when no `data-theme` is
  present, covering JS-off visitors.
- `app.js` wires the button: flips `data-theme`, saves the choice, updates
  `aria-pressed` and the tooltip, and follows live OS changes only while no
  explicit choice is stored.
- The button is `hidden` in the HTML and revealed by JS so JS-off visitors
  never see a dead control.
- `@media print` sets `color-scheme: light` and hides the toggle.

### Toggle

- Location: right end of `.availability-right`, beside the timezone and SLA
  pills. One control only; the strip already wraps on narrow screens.
- Markup: `<button class="theme-toggle" id="themeToggle" type="button"
  aria-pressed="false" hidden>` with a sun and a moon SVG; CSS shows sun in
  light, moon in dark.
- Styling: 4px radius, surface background, border token, `currentColor` icons,
  same footprint as the existing pills.

### Accessibility

- Real `<button>`, reachable by Tab, activated by Enter/Space.
- Stable `aria-label="Dark mode"`; `aria-pressed` reflects dark mode. The
  `title` names the next action ("Switch to light theme" / "Switch to dark
  theme"). Keeping the accessible name constant is the recommended toggle
  pattern; the pressed state carries the on/off meaning.
- Focus uses the existing accent ring.
- Color is never the only signal: the icon and tooltip change.

## Files Touched

- `index.html` — head script, toggle markup.
- `style.css` — token declarations, `color-scheme` rules, hardcoded colors
  replaced with tokens, toggle styles, print rule.
- `app.js` — toggle behavior and persistence.
- This document.

## Verification

- Light and dark screenshots at 1280px and 390px.
- Toggle with keyboard only; confirm label and `aria-pressed` update.
- Reload after choosing dark → no flash, stays dark.
- Clear storage with dark OS → lands dark; choose light → stays light.
- Disable JS → OS dark applies, toggle is not shown.
- Print preview → light, toggle absent.
- Contrast spot-check on body text, muted text, accent links, and buttons.
