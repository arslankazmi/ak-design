# ak-design — Arslan Kazmi design system

A tiny, dependency-free design system: a **token contract** (`contract.md`) plus a base/component
layer, with **swappable themes**. Consumed by the portfolio, project docs pages, and the
`ak:docs-page` skill so everything shares one visual identity while keeping room for distinct looks.

- **Themes** — `catalog` (the project-catalog / portfolio look, shipping) and `personal`
  (placeholder for a new personal site; same token names, different values).
- **Base** — `base/{fonts,reset,typography,components}.css`; components are namespaced `ds-`.
- **Build** — `node build.mjs` bundles `base/* + themes/<t>.css` → `dist/<t>.css` (self-contained).

## Use it

```html
<!-- hosted (auto-updates on deploy) -->
<link rel="stylesheet" href="https://arslankazmi.github.io/ak-design/dist/catalog.css" />
```

Or inline a `dist/<theme>.css` bundle into a single-file page (what `ak:docs-page` does), then add
a per-project accent override:

```css
:root { --accent: #f0c75e; --accent-2: #c9a441; } /* example per-project override */
```

## Add or edit a theme

1. Copy `themes/catalog.css` to `themes/<name>.css` and change the values (keep every token in
   `contract.md`).
2. `node build.mjs` → regenerates `dist/`.
3. Commit. Pages serves `dist/<name>.css` for consumers to link or inline.

`dist/` is generated — never edit it by hand. See `index.html` (served on Pages) for a live
showcase of the tokens and components under each theme.
