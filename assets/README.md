# Brand assets

| File | What it is |
|---|---|
| `monogram.svg` | The AK monogram. Ink-black "A", cerulean "K", magenta dot. Use as a header mark or footer sign-off. |
| `stamp.svg` | Rubber-stamp version of the monogram. Cerulean, distressed, rotated `-6°`. Use as a featured-card "approval" mark or about-page accent. |
| `heart-pin.svg` | Pixel-art heart in the **Zelda** life-meter style (magenta, dark outline, shine pixel, transparent background). Use sparingly: "favorites" page, an essay the author personally likes. |
| `asterism.svg` | Three-glyph divider (`✻ ✺ ✻`) in purple. Section break inside long-form text. |
| `favicon.svg` | 32×32 favicon, cerulean square with AK in cream. |
| `logo-ak.png` | **TARDIS emblem** (the alternate logo) — a Doctor Who-style police-box mark with **A** and **K** set inside the box silhouette under the roof + lamp beacon. Ink `#15131c`, transparent background, ~559×1003. |
| `logo-ak-blue.png` | Same emblem in police-box blue (cerulean `#1f7fb4`). The preferred color treatment. |
| `logo-ak-reversed.png` | Same emblem in cream `#faf6ee` for use on dark/ink backgrounds. |

### Logo usage

- The TARDIS mark is the **alternate** logo — playful, for personality moments
  (about page, footer, merch, a 404). The plain `monogram.svg` remains the
  default everyday mark.
- Lockup: set `ARSLAN` and `KAZMI` (Lexend Deca 800, uppercase) flanking the
  emblem, Doctor Who-style. See `preview/brand-tardis-logo.html`.
- PNGs are pre-colored (ink / blue / cream) with transparent backgrounds —
  pick the variant that suits the ground rather than recoloring in CSS.

## Iconography

No in-house icon set is shipped. Use **Lucide** from CDN:

```html
<script src="https://unpkg.com/lucide@latest/dist/umd/lucide.min.js"></script>
<i data-lucide="arrow-right"></i>
<script>lucide.createIcons();</script>
```

Stroke `1.75px`, color `currentColor`, default size `20px`.

**Flag:** Lucide is a substitution — no specific icon family was in the brief.
Swap if you have a preference (Phosphor, Heroicons, hand-drawn).
