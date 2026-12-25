# Medonex brand mark: one home

Everything the site renders as a logo lives here. Nothing outside this folder is a
source of the mark, and no database row decides what the logo is.

## What to use where

| File | Use it for |
| --- | --- |
| `medonex-emblem.svg` | The mark anywhere it can be vector: header, drawer, share cards, loaders, any fixed square. It is an **alpha mask** - paint it with `background-color` + `mask-image`, so it takes `currentColor` and is crisp at every density. This is the default. |
| `medonex-mark-tight.png` | Raster fallback for a **fixed box** (an `<img>` in a 24-32px square, canvas `drawImage`, email, PDF). The art fills the canvas, so it renders at the size you ask for. |
| `medonex-mark-tight-light.png` | Same, for dark surfaces. |
| `medonex-mark.png` | The **padded** standard cut: the mark is 296x321 inside a 1024 canvas (about 30%). Only for places that supply their own generous padding, or where the surrounding layout expects breathing room. Never in a fixed square - it renders at 30% of the box, which is how the mark ended up looking tiny in the share card circle. |
| `medonex-mark-light.png` | Same padded cut, lifted toward white for dark surfaces. |
| `medonex-wordmark.svg` | Mark + "Medonex" + tagline lockup, for dark backgrounds (it is light blue). |
| `medonex-wordmark-dark.svg` | The same lockup tuned for light backgrounds. |
| `icons/icon-192.png`, `icons/icon-512.png` | PWA install icon, full-bleed tile. |
| `icons/icon-maskable-192.png`, `icons/icon-maskable-512.png` | Maskable PWA icon. |
| `icons/apple-touch-icon-180.png` | iOS home-screen icon. |
| `favicon-16x16.png`, `favicon-32x32.png`, `favicon-48x48.png` | Browser tab icons. `/favicon.ico` stays at the repo root because browsers request it by convention (it is `src/app/favicon.ico`). |
| `og-image.png` | 1200x630 social/OG image. |
| `loader/medonex-loader-v2*.svg` | The animated loader only. Never as a static logo: the animation starts from zero, so a still render is blank. |

## Rules

1. **Vector first.** If the surface can render SVG (DOM, canvas, PDF), use
   `medonex-emblem.svg` as a mask. It costs nothing to load, is crisp at any
   size, and follows the theme colour.
2. **Tight cut, not standard cut, for raster.** Any `<img>` in a fixed box uses
   `medonex-mark-tight*.png`.
3. **No database logo.** `SiteConfig.logoUrl`, `logoUrlDark`, `faviconUrl` and
   `pwaIconUrl` are no longer read. The row is cleared, not filled - a second
   source for one mark is what let the old artwork survive this long.

## Regenerating

`scripts/build-brand-assets.mjs` and `scripts/build-emblem-mono.mjs` rebuild the
raster cuts and the icon set from the master emblem. Run them here, not by hand,
so the set stays consistent.
