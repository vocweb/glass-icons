# Glass Icons — Agent Integration Guide

> **Audience:** AI coding agents integrating the **Glass Icons** set into a user's project.
> This file is a precise, copy-pasteable spec. Follow it literally. For human-oriented prose
> and licensing detail, see [`README.md`](./README.md).

---

## TL;DR for agents

1. Glass Icons is a set of **2,894 static `.svg` files** — no package, no install, no JS runtime.
2. To add it: **copy the icon folders** the user needs (`solid/`, `regular/`, `brands/`) into the
   project's asset directory.
3. To recolor an icon, you **must inline the SVG** and set one CSS variable: `--icon-color`.
4. If you only `<img src>` the file, it renders in its **default color** (recoloring won't work).
5. `brands/` carries **trademark caveats** — do not add it unless the user asked for brand logos.

---

## 1. What this package is

- A flat library of self-contained glassmorphism SVG icons (frosted body, gloss highlight,
  colored glow, soft shadow) — **no border or container**.
- Each file is a complete `<svg viewBox="0 0 256 256">` with the glyph centered.
- The entire glass look is driven by a single base color exposed as `var(--icon-color, <default>)`,
  so changing one CSS variable retints the whole stack.

There is **nothing to build or compile**. The `.svg` files are the deliverable.

## 2. Directory layout & file naming

```
glass-icons/
├── solid/     2,017 icons   gi-solid-<name>.svg
├── regular/     290 icons   gi-regular-<name>.svg
└── brands/      587 icons   gi-brands-<name>.svg
```

File name pattern — **always lowercase, kebab-case**:

```
gi-<style>-<name>.svg
```

| Part      | Allowed values                 | Notes                                  |
|-----------|--------------------------------|----------------------------------------|
| `gi`      | fixed prefix                   | always present                         |
| `<style>` | `solid` · `regular` · `brands` | matches the folder                     |
| `<name>`  | original Font Awesome name     | e.g. `house`, `heart`, `arrow-right`   |

Examples: `gi-solid-house.svg`, `gi-regular-star.svg`, `gi-brands-github.svg`.

### Finding the right icon

- The `<name>` is the **Font Awesome Free** glyph name. If the user asks for "settings", map it to
  the FA name (`gear`) → `gi-solid-gear.svg`.
- Before referencing a file, **verify it exists** (e.g. `ls solid/ | grep <name>`). Do not invent
  names. If a name is missing in one style, it may exist in another (`solid` vs `regular`).
- `solid` is the default/most complete style. `regular` is the outline variant (smaller subset).
  `brands` is logos only.

## 3. Integration steps (do this)

1. Ask/confirm which styles the user needs. Default to copying **`solid/`** only unless they need
   outline (`regular/`) or logos (`brands/`).
2. Copy the chosen folder(s) into the project's assets, e.g. `assets/icons/` or `public/icons/`.
3. Reference icons using **inline SVG** if recoloring is needed (see §4), otherwise `<img>` (§5).

Do **not** add a dependency, package.json entry, or build plugin — none is required.

## 4. Recoloring — inline SVG + `--icon-color` (the only knob)

Recoloring works **only with inline SVG** (the markup lives in the DOM). Set `--icon-color` on the
`<svg>` or any ancestor:

```html
<!-- default color (baked into the file) -->
<span class="icon"><!-- paste contents of gi-solid-bell.svg here --></span>

<!-- recolor to blue -->
<svg style="--icon-color:#3B82F6" viewBox="0 0 256 256">…</svg>

<!-- follow surrounding text color -->
<svg style="--icon-color: currentColor" viewBox="0 0 256 256">…</svg>
```

CSS approach (preferred — keep markup clean):

```css
.icon                     { width: 24px; height: 24px; }   /* size here, NOT font-size */
.icon--danger             { --icon-color: #EF4444; }
.btn:hover .icon          { --icon-color: #ffffff; }
[data-theme="dark"] .icon { --icon-color: #93C5FD; }
```

Rules:
- **Sizing:** these are not font glyphs — `font-size` does nothing. Use `width`/`height`.
- If `--icon-color` is never set, the icon keeps its built-in default color (looks fine as-is).
- The variable retints glow, tint gradient, gloss together — you only ever set one value.

## 5. As an `<img>` (simple, NOT recolorable)

```html
<img src="assets/icons/solid/gi-solid-heart.svg" width="24" height="24" alt="Favorite" />
```

When loaded via `<img>`, `background-image`, or `<use href>` to an external file, the browser
isolates the SVG and **`--icon-color` cannot reach it** → icon shows its default color. Use this
only when recoloring is not needed.

## 6. Framework recipes

### React (inline raw SVG string, color + size as props)

```jsx
export function Icon({ svg, color, size = 24, ...rest }) {
  return (
    <span
      style={{ display: 'inline-flex', width: size, height: size, '--icon-color': color }}
      dangerouslySetInnerHTML={{ __html: svg }}
      {...rest}
    />
  );
}
// <Icon svg={bellSvg} color="#3B82F6" size={28} />
```

With a bundler you can import SVGs as components (SVGR for React, `vite-svg-loader` for Vue) and
pass `style="--icon-color: …"`. For Vue/Svelte/Angular, the same principle holds: **render the SVG
inline**, then set `--icon-color` on it or an ancestor.

## 7. Accessibility (apply per icon)

- **Decorative:** add `aria-hidden="true"`; no text alternative.
- **Meaningful:** add `role="img"` plus a `<title>` inside the SVG, or `aria-label` on the wrapper.

```html
<svg role="img" aria-label="Notifications" viewBox="0 0 256 256">
  <title>Notifications</title> …
</svg>
```

## 8. Native apps (Android / iOS)

CSS variables are web-only — in native apps icons render in their **default color**.
- **Android:** render with an SVG library (AndroidSVG, Coil-SVG) or convert to `VectorDrawable`
  (the soft blur filter may not survive conversion — rasterize to PNG if you need the glow).
- **iOS/SwiftUI:** render with an SVG library (SVGKit, SwiftSVG) or import vector PDFs; the blur
  needs a renderer supporting SVG filter primitives, otherwise rasterize.
- To recolor in native: edit the SVG's base color before bundling, or rasterize per color.

## 9. `brands/` — read before adding

Only add `brands/` when the user explicitly wants brand/company logos. The artwork is CC BY 4.0,
**but the underlying logos are trademarks of their owners**, and many brand guidelines prohibit
restyling a logo (the glass treatment *is* a restyle). When you add `brands/`, surface this caveat
to the user and suggest a disclaimer such as:

> "Brand marks are trademarks of their respective owners; their inclusion does not imply
> endorsement. Restyled brand icons may be subject to each owner's trademark policy."

## 10. Attribution (keep it)

Icon shapes are **modified from Font Awesome Free** (CC BY 4.0, © Fonticons, Inc.). Every `.svg`
already contains an attribution + modification comment at the top — **do not strip it**. When
redistributing, keep a credit line (see `README.md` → *License & attribution*).

---

## Quick decision checklist for the agent

- [ ] Does the user need recoloring/theming? → **inline the SVG**, set `--icon-color`.
- [ ] Static single-color icon, no theming? → `<img src>` is fine.
- [ ] Which styles? → copy only the folders needed (default: `solid/`).
- [ ] Did the user ask for brand logos? → only then add `brands/`, and flag the trademark caveat.
- [ ] Sizing via `width`/`height` (never `font-size`).
- [ ] Verify each `gi-<style>-<name>.svg` file actually exists before referencing it.
- [ ] Add `aria-hidden` (decorative) or a label (meaningful) on every icon.
- [ ] Preserve the attribution comment inside each SVG.
