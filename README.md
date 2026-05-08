# Responsive Sidebar Mockup

A vanilla HTML/CSS/JS mockup of a responsive document-viewer interface, modelled on the [HathiTrust](https://www.hathitrust.org/) book viewer. It demonstrates a sidebar that adapts to screen size, a top bar with independent menu and search controls, and a floating page-indicator pinned to the bottom of the viewport.

The single-file demo lives in `sidebar-mockup.html`.

## What it does

The interface has four interactive regions, each with independent state:

1. **Hamburger button** (top-left) — opens a site-wide navigation dropdown. Nothing to do with the sidebar.
2. **Search button** (top-right) — opens a search panel with scope tabs and a query field. Also nothing to do with the sidebar.
3. **Sidebar** — document-specific options (about, download, jump-to-section, share). Has its own toggle that takes two forms depending on viewport.
4. **Floating page indicator** — pinned to the bottom of the viewport, shows current page, an annotation slot, prev/next navigation, and a dismiss button.

Keeping the three header regions independent matters. An earlier iteration of this mockup conflated "hamburger" with "sidebar toggle," which is wrong: in HathiTrust they're different controls with different jobs.

## Responsive sidebar pattern

This is the core technique worth understanding. The sidebar uses **the same DOM at every breakpoint**, with CSS deciding what "open" means per viewport.

- **Desktop (≥721px):** layout is a 2-column CSS grid. Sidebar takes a fixed `--sidebar-w` (320px), content fills the rest. "Closed" collapses the sidebar column to `0` via a class on the wrapper. A floating circular toggle sits on the seam between sidebar and content.
- **Mobile (≤720px):** layout collapses to a single column. The sidebar becomes a `48px` dark "Options" bar at the top, and tapping it expands the sidebar's `max-height` downward to push content below. The desktop floating toggle is hidden.

A single boolean (`sidebar-open` / `sidebar-closed` class on the layout wrapper) drives both states. The JS `setSidebar(open)` function checks the viewport via a `matchMedia` query and applies the correct class. When the viewport crosses the breakpoint, state resets to that breakpoint's natural default (open on desktop, closed on mobile).

### Why not `<details>`?

An earlier attempt used `<details>` and forced it open on desktop via CSS. That works but has problems:

- The "open by default on desktop, closed by default on mobile" behaviour fights the element's built-in semantics.
- You inherit the browser's default disclosure triangle and have to override it.
- The user's open/closed state is owned by the element, making it harder to coordinate with other UI (e.g. a separate desktop toggle button on the seam).

The CSS-grid + class-toggle approach is cleaner because the layout engine defines what "open" means per breakpoint, and JS just flips a boolean.

## App-shell scrolling

To prevent iOS rubber-band scrolling on the body, the layout uses an app-shell pattern:

- `html, body { height: 100%; overflow: hidden; }` — body never scrolls.
- A `.app` flex column sized to `100dvh` holds the topbar (fixed height) and the layout (fills remaining space).
- The `.layout` itself is the scroll container, with `overflow-y: auto` and `overscroll-behavior: contain` so scroll doesn't propagate past its boundaries.
- `100dvh` (dynamic viewport height) is used instead of `100vh` to handle iOS Safari's URL bar correctly.

Side effect: pull-to-refresh is disabled. That's usually what you want in a reader/viewer app.

## Floating page indicator

A pill-shaped card pinned to `bottom: 0` with `env(safe-area-inset-bottom)` padding for iOS home-bar clearance. The wrapper uses `pointer-events: none` so clicks pass through to the page underneath; only the pill itself receives clicks.

The indicator carries:

- Prev/next arrow buttons (disabled at boundaries).
- A page-number label ("Page 15 of 370").
- An optional annotation slot (e.g. a section name), separated by a thin divider. Hidden under 480px to keep the card compact on phones.
- A dismiss × button.

Data lives in a simple `pageState` object — `current`, `total`, and an `annotations` map keyed by page number — easy to wire to a real backend or router.

## Theming

All colours are tokenised at `:root` and intentionally neutral. The single semantic colour is `--accent` (default `#1a1a1a`), used for:

- The mobile Options bar.
- The desktop sidebar toggle button.
- The floating page indicator's background.
- The active scope tab in the search panel.
- The search submit button.
- Focus rings.

To brand it, override `--accent` (and any of the other tokens) in your own stylesheet. The body font is also `system-ui` so typography stays neutral.

Other tokens worth knowing:

| Token | Purpose |
|---|---|
| `--bg`, `--panel`, `--ink`, `--muted`, `--line` | Surface and text colours |
| `--accent` | The single semantic colour |
| `--shadow-sm`, `--shadow-md`, `--shadow-lg` | Elevation |
| `--sidebar-w` | Desktop sidebar width (320px) |
| `--header-h` | Top bar height (56px) |
| `--bar-h` | Mobile Options bar height (48px) |
| `--radius` | Standard corner radius |

## Header dropdowns

Site-menu and search panels are mutually exclusive — opening one closes the other. Both close on outside-click or Esc. The search panel auto-focuses its input when opened.

A possible future change: on desktop, replace the search button with an inline search field in the top bar. The state machine doesn't need to change — only the markup at the `min-width: 721px` breakpoint.

## Accessibility notes

- All toggles use `aria-expanded` and `aria-controls`.
- The sidebar uses `aria-label="Document options"`; the site menu uses `role="menu"`; the search panel uses `role="dialog"`.
- The page indicator uses `role="status"` and `aria-live="polite"` so page changes are announced.
- Esc closes header dropdowns. Could be extended to also close the sidebar on mobile.
- All interactive elements have visible focus rings via `:focus-visible` and `outline: 2px solid var(--accent)`.

## Browser support

Uses a few modern CSS features:

- `:has()` selector — for swapping the desktop toggle's position when the sidebar is closed. Falls back gracefully (the button is still functional, just doesn't slide).
- `100dvh` — dynamic viewport height. Fallback to `100vh` is fine, just less smooth on iOS Safari.
- `env(safe-area-inset-bottom)` — iOS home-bar clearance. Defaults to `0` elsewhere.
- `overscroll-behavior` — supported everywhere except very old Safari.

No build step, no dependencies — just open `sidebar-mockup.html` in a browser.

## Things to try next

- Inline search field on desktop instead of dropdown (mentioned above).
- Persist sidebar state per breakpoint in `localStorage` instead of resetting on viewport change.
- Replace the page indicator's prev/next with keyboard shortcuts (arrow keys).
- Swipe-to-dismiss on the page indicator for mobile.
- Annotation popovers anchored to specific pages, opened from the indicator.
