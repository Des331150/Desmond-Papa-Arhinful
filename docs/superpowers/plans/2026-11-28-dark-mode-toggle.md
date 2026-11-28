# Dark Mode Toggle Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a persistent, OS-aware light/dark theme toggle to the live portfolio without changing its warm editorial character.

**Architecture:** Every color becomes a `--mono-*` custom property declared once with `light-dark()`. `color-scheme` on `<html>` selects the pair, so native controls follow, JS-off visitors get OS dark through a media query, and print forces light. A pre-paint inline script sets `data-theme`; `app.js` wires the toggle and persists an explicit choice in `localStorage`.

**Tech Stack:** Hand-written HTML5, CSS3 (`light-dark()`, `color-scheme`), vanilla ES6. No build step, no dependencies.

**Spec:** `docs/superpowers/specs/2026-11-28-dark-mode-toggle-design.md`

## Global Constraints

- Zero build dependencies: no `npm install`, no framework, no bundler.
- Only the root site (`index.html`, `style.css`, `app.js`). Leave `prototypes/` and `shared/` untouched.
- `data-theme` values are exactly `light` and `dark`. Storage key is exactly `theme`.
- Body text and interactive labels meet WCAG AA (4.5:1) in both themes.
- Print/PDF export is always light and never shows the toggle.
- No flash of the wrong theme on load.

## Review Focus

- **Storage throws** (private mode, blocked cookies): the toggle must still flip for the current page view and no uncaught error may reach the console.
- **JavaScript disabled with a dark OS:** the page renders dark and the toggle is absent, never a visible dead control.
- **Print from a dark theme:** output is light and the toggle is hidden.
- **OS theme changes while the page is open:** with no stored choice the page follows; with a stored choice it does not.
- **Keyboard and screen reader:** Tab reaches the toggle, Enter/Space flips it, and `aria-pressed` plus the tooltip stay in sync.
- **Reload after choosing dark:** no flash of cream before the dark palette applies.

---

### Task 1: Theme tokens and `color-scheme` foundation

**Files:**
- Modify: `style.css:3-20` (the `:root` token block)
- Modify: `style.css` hardcoded color sites listed in Step 3

**Interfaces:**
- Consumes: nothing.
- Produces: custom properties `--mono-bg`, `--mono-surface`, `--mono-surface-card`, `--mono-surface-hover`, `--mono-ink`, `--mono-ink-light`, `--mono-ink-muted`, `--mono-border`, `--mono-border-strong`, `--mono-accent`, `--mono-accent-soft`, `--mono-accent-hover`, `--mono-secondary-accent`, `--mono-secondary-soft`, `--mono-on-ink`, `--mono-on-accent`, `--mono-scrollbar`, `--mono-scrollbar-hover`, `--mono-shadow`, `--mono-accent-ring`, `--mono-status-dot`, `--mono-status-ring`, `--mono-status-text`, `--mono-success-bg`, `--mono-success-border`, `--mono-success-text`. Task 2 uses these names and introduces none.

- [ ] **Step 1: Replace the `:root` token block in `style.css`**

Replace lines 3-20 with:

```css
:root {
  color-scheme: light;

  --mono-bg: light-dark(#fcfbf9, #171412);
  --mono-surface: light-dark(#ffffff, #1e1a17);
  --mono-surface-card: light-dark(#f8f6f0, #241f1b);
  --mono-surface-hover: light-dark(#f4efe4, #2b2521);
  --mono-ink: light-dark(#191715, #f2ede4);
  --mono-ink-light: light-dark(#4a463f, #d3cabc);
  --mono-ink-muted: light-dark(#6e685f, #a79c8e);
  --mono-border: light-dark(#e6e1d6, #3b342c);
  --mono-border-strong: light-dark(#191715, #e8e1d5);
  --mono-accent: light-dark(#b43e2b, #e68570); /* Terracotta vermillion */
  --mono-accent-soft: light-dark(#fbf0ee, #3a221d);
  --mono-accent-hover: light-dark(#963121, #f09b88);
  --mono-secondary-accent: light-dark(#234739, #8fc3ad); /* Deep spruce green */
  --mono-secondary-soft: light-dark(#edf5f1, #1e3029);
  --mono-on-ink: light-dark(#ffffff, #171412);
  --mono-on-accent: light-dark(#ffffff, #171412);
  --mono-scrollbar: light-dark(#d8d2c4, #4a4239);
  --mono-scrollbar-hover: light-dark(#bab2a0, #5d5348);
  --mono-shadow: light-dark(rgba(25, 23, 21, 0.04), rgba(0, 0, 0, 0.4));
  --mono-accent-ring: light-dark(rgba(180, 62, 43, 0.22), rgba(230, 133, 112, 0.28));
  --mono-status-dot: light-dark(#15803d, #4ade80);
  --mono-status-ring: light-dark(rgba(21, 128, 61, 0.15), rgba(74, 222, 128, 0.22));
  --mono-status-text: light-dark(#14532d, #9ae6b4);
  --mono-success-bg: light-dark(#edf7ed, #1c2f22);
  --mono-success-border: light-dark(#c8e6c9, #33543c);
  --mono-success-text: light-dark(#1e4620, #b9e0c3);

  --mono-serif: "Newsreader", "Charter", "Bitstream Charter", "Sitka Text", Cambria, Georgia, serif;
  --mono-sans: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", sans-serif;
  --mono-code: ui-monospace, "SF Mono", Menlo, Consolas, monospace;
}
```

- [ ] **Step 2: Add the theme selectors immediately after the `:root` block**

```css
:root[data-theme="dark"] {
  color-scheme: dark;
}

/* No-JS fallback: with no data-theme attribute, follow the OS. */
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    color-scheme: dark;
  }
}
```

- [ ] **Step 3: Replace the hardcoded colors outside `:root`**

| Selector / block | Old | New |
|---|---|---|
| `::selection` | `color: #ffffff;` | `color: var(--mono-on-accent);` |
| `::-webkit-scrollbar-thumb` | `background: #d8d2c4;` | `background: var(--mono-scrollbar);` |
| `::-webkit-scrollbar-thumb:hover` | `background: #bab2a0;` | `background: var(--mono-scrollbar-hover);` |
| `.status-pulse-dot` | `background-color: #15803d;` | `background-color: var(--mono-status-dot);` |
| `.status-pulse-dot` | `box-shadow: 0 0 0 3px rgba(21, 128, 61, 0.15);` | `box-shadow: 0 0 0 3px var(--mono-status-ring);` |
| `.availability-status` | `color: #14532d;` | `color: var(--mono-status-text);` |
| `.btn-quick-copy:hover` | `background: #f4efe4;` | `background: var(--mono-surface-hover);` |
| `.nav-cta` | `color: #ffffff;` | `color: var(--mono-on-ink);` |
| `.access-tile` | `box-shadow: 0 2px 8px rgba(25, 23, 21, 0.03);` | `box-shadow: 0 2px 8px var(--mono-shadow);` |
| `.service-card:hover` | `box-shadow: 0 6px 20px rgba(25, 23, 21, 0.05);` | `box-shadow: 0 6px 20px var(--mono-shadow);` |
| `.spread-prose p` | `color: #38342f;` | `color: var(--mono-ink-light);` |
| `@keyframes booking-pulse` | `rgba(180, 62, 43, 0.22)` (three occurrences) | `var(--mono-accent-ring)` |
| `.direct-contact-card` | `box-shadow: 0 4px 16px rgba(25, 23, 21, 0.03);` | `box-shadow: 0 4px 16px var(--mono-shadow);` |
| `.btn-copy-address` | `color: #ffffff;` | `color: var(--mono-on-ink);` |
| `.calendar-booking-btn:hover` | `color: #ffffff;` | `color: var(--mono-on-ink);` |
| `.scoping-generator-card` | `box-shadow: 0 4px 16px rgba(25, 23, 21, 0.03);` | `box-shadow: 0 4px 16px var(--mono-shadow);` |
| `.field-wrap input, select, textarea` | `background: #ffffff;` | `background: var(--mono-surface);` |
| `.btn-generate-brief` | `color: #ffffff;` | `color: var(--mono-on-ink);` |
| `.feedback-alert` | `background: #edf7ed;` | `background: var(--mono-success-bg);` |
| `.feedback-alert` | `border: 1px solid #c8e6c9;` | `border: 1px solid var(--mono-success-border);` |
| `.feedback-alert` | `color: #1e4620;` | `color: var(--mono-success-text);` |

Leave the `@media print` values (`#ffffff`, `#000000`, `#ccc`) as they are; print is forced light in Task 2.

- [ ] **Step 4: Verify no stray hardcoded colors remain**

Run: `grep -nE '#[0-9a-fA-F]{3,8}|rgba?\(' style.css`
Expected: every match is inside the `:root` token block (the `light-dark()` arguments) or inside `@media print`. No selector body still carries a literal color.

- [ ] **Step 5: Verify the light theme is visually unchanged**

Run: `python3 -m http.server 8000` in the repo root, open `http://localhost:8000/`.
Expected: the cream parchment look, terracotta accents, cards, and form fields match the pre-change site. The dark palette is not visible yet.

- [ ] **Step 6: Verify the dark tokens resolve**

In the browser console run: `document.documentElement.dataset.theme = 'dark'`.
Expected: warm charcoal background `#171412`, warm off-white text, dark cards, salmon accent links, light rules. No pure-black surfaces and no unreadable muted text. Then run `delete document.documentElement.dataset.theme` to return to light.

- [ ] **Step 7: Commit**

```bash
git add style.css
git commit -m "feat: add light-dark color tokens and color-scheme foundation"
```

---

### Task 2: Toggle control, persistence, and print rules

**Files:**
- Modify: `index.html:4-8` (head)
- Modify: `index.html` `.availability-right` block (around lines 19-22)
- Modify: `style.css` after the `.tz-pill, .sla-pill` rule
- Modify: `style.css` `@media print` block
- Modify: `app.js:1-10` (start of the `DOMContentLoaded` callback)

**Interfaces:**
- Consumes: all `--mono-*` tokens from Task 1.
- Produces: `#themeToggle` button, `data-theme` attribute on `<html>`, and `localStorage.theme` holding `"light"` or `"dark"`.

- [ ] **Step 1: Add the pre-paint theme script to `index.html`**

Insert after the viewport meta and before the first stylesheet link:

```html
  <!-- Set the theme before first paint so there is no flash of the wrong palette. -->
  <script>
    (function () {
      var stored = null;
      try {
        stored = localStorage.getItem('theme');
      } catch (err) {
        stored = null;
      }
      var prefersDark = window.matchMedia && window.matchMedia('(prefers-color-scheme: dark)').matches;
      var theme = stored === 'light' || stored === 'dark' ? stored : (prefersDark ? 'dark' : 'light');
      document.documentElement.setAttribute('data-theme', theme);
    })();
  </script>
```

- [ ] **Step 2: Add the toggle button to `.availability-right`**

Insert after the `.sla-pill` span:

```html
        <button class="theme-toggle" id="themeToggle" type="button" aria-label="Dark mode" aria-pressed="false" title="Switch to dark theme" hidden>
          <svg class="theme-icon theme-icon-sun" viewBox="0 0 16 16" width="13" height="13" fill="none" stroke="currentColor" stroke-width="1.3" aria-hidden="true">
            <circle cx="8" cy="8" r="3.2"/>
            <path d="M8 1.2v1.4M8 13.4v1.4M1.2 8h1.4M13.4 8h1.4M3.2 3.2l1 1M11.8 11.8l1 1M12.8 3.2l-1 1M4.2 11.8l-1 1"/>
          </svg>
          <svg class="theme-icon theme-icon-moon" viewBox="0 0 16 16" width="13" height="13" fill="none" stroke="currentColor" stroke-width="1.3" aria-hidden="true">
            <path d="M13.2 9.6A5.4 5.4 0 0 1 6.4 2.8a5.4 5.4 0 1 0 6.8 6.8Z"/>
          </svg>
        </button>
```

- [ ] **Step 3: Add the toggle styles in `style.css`**

Insert after the `.tz-pill, .sla-pill` rule:

```css
.theme-toggle {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 26px;
  height: 22px;
  padding: 0;
  background: var(--mono-surface);
  border: 1px solid var(--mono-border);
  border-radius: 4px;
  color: var(--mono-ink-muted);
  transition: color 0.15s ease, border-color 0.15s ease, background 0.15s ease;
}

/* JS reveals the control; a dead button never shows when scripting is off. */
.theme-toggle[hidden] {
  display: none;
}

.theme-toggle:hover {
  color: var(--mono-ink);
  border-color: var(--mono-border-strong);
}

.theme-icon {
  display: block;
}

.theme-icon-moon {
  display: none;
}

:root[data-theme="dark"] .theme-icon-sun {
  display: none;
}

:root[data-theme="dark"] .theme-icon-moon {
  display: block;
}
```

- [ ] **Step 4: Wire the toggle in `app.js`**

Insert at the start of the `DOMContentLoaded` callback, before the clipboard helper:

```js
  // 0. Theme toggle. index.html sets the initial data-theme before paint;
  // this wires the control and remembers an explicit choice.
  const themeToggle = document.getElementById('themeToggle');
  if (themeToggle) {
    const rootElement = document.documentElement;
    const systemDark = window.matchMedia('(prefers-color-scheme: dark)');

    function readStoredTheme() {
      try {
        const stored = localStorage.getItem('theme');
        return stored === 'light' || stored === 'dark' ? stored : null;
      } catch (err) {
        return null;
      }
    }

    function applyTheme(theme) {
      const isDark = theme === 'dark';
      rootElement.setAttribute('data-theme', theme);
      themeToggle.setAttribute('aria-pressed', String(isDark));
      themeToggle.title = isDark ? 'Switch to light theme' : 'Switch to dark theme';
    }

    applyTheme(rootElement.getAttribute('data-theme') === 'dark' ? 'dark' : 'light');
    themeToggle.hidden = false;

    themeToggle.addEventListener('click', () => {
      const next = rootElement.getAttribute('data-theme') === 'dark' ? 'light' : 'dark';
      applyTheme(next);
      try {
        localStorage.setItem('theme', next);
      } catch (err) {
        // Storage can be unavailable (private mode, blocked cookies).
        // The toggle still works for this page view.
      }
    });

    // Follow live OS changes only while the visitor has not made a choice.
    const onSystemThemeChange = (event) => {
      if (readStoredTheme()) return;
      applyTheme(event.matches ? 'dark' : 'light');
    };

    if (systemDark.addEventListener) {
      systemDark.addEventListener('change', onSystemThemeChange);
    } else if (systemDark.addListener) {
      systemDark.addListener(onSystemThemeChange);
    }
  }
```

- [ ] **Step 5: Add print rules**

Inside `@media print`, add at the top:

```css
  :root {
    color-scheme: light !important;
  }
  .theme-toggle {
    display: none !important;
  }
```

- [ ] **Step 6: Check the JavaScript parses**

Run: `node --check app.js`
Expected: no output and exit code 0.

- [ ] **Step 7: Verify in the browser**

Serve the site (`python3 -m http.server 8000`) and open `http://localhost:8000/`.

- [ ] **Step 7a:** Click the toggle. Expected: the palette flips, the icon changes, `document.documentElement.dataset.theme` flips, `aria-pressed` flips, and `localStorage.theme` holds the new value.
- [ ] **Step 7b:** Reload while dark. Expected: the page paints dark with no cream flash.
- [ ] **Step 7c:** Tab to the toggle and press Enter, then Space. Expected: both flip the theme; the focus ring is the accent color; the tooltip names the next action.
- [ ] **Step 7d:** Clear `localStorage`, emulate a dark OS, reload, then change the OS theme while the page is open. Expected: the page follows the OS. Then click the toggle, change the OS theme again. Expected: the explicit choice wins.
- [ ] **Step 7e:** Disable JavaScript and reload with a dark OS. Expected: the page is dark and the toggle is not visible.
- [ ] **Step 7f:** Block `localStorage` (or override `localStorage.getItem` to throw in the console) and click the toggle. Expected: the theme still flips and no uncaught error appears.
- [ ] **Step 7g:** Print preview while dark. Expected: white paper, dark text, no toggle.

- [ ] **Step 8: Commit**

```bash
git add index.html style.css app.js
git commit -m "feat: add persistent dark mode toggle"
```

---

### Task 3: Documentation and final QA

**Files:**
- Modify: `PRODUCT.md` (Capabilities and Constraints)
- Modify: `docs/superpowers/specs/2026-11-28-dark-mode-toggle-design.md` (status only, if needed)
- Add: this plan

**Interfaces:**
- Consumes: the shipped toggle from Task 2.
- Produces: no code.

- [ ] **Step 1: Record the capability in `PRODUCT.md`**

Add to the **Capabilities and Constraints** list:

```markdown
- **Theme:** a light/dark toggle in the availability strip. The first visit follows
  `prefers-color-scheme`; an explicit choice persists in `localStorage`. Print export
  is always light.
```

- [ ] **Step 2: Run the final static checks**

```bash
node --check app.js
grep -nE '#[0-9a-fA-F]{3,8}|rgba?\(' style.css
git diff --stat
```

Expected: `node --check` passes, color literals appear only in the `:root` token block and `@media print`, and the diff touches only the four intended files.

- [ ] **Step 3: Repeat the Task 2 Step 7 checklist once on the committed tree**

Expected: all seven checks pass with no regressions.

- [ ] **Step 4: Commit**

```bash
git add PRODUCT.md docs/superpowers/specs/2026-11-28-dark-mode-toggle-design.md docs/superpowers/plans/2026-11-28-dark-mode-toggle.md
git commit -m "docs: record the dark mode toggle"
```
