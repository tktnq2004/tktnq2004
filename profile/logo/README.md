# Logo

A Q drawn as a ring with a short diagonal tail, on a rounded tile. It is the portfolio favicon (`assets/favicon.svg`), used the same way on the GitHub profile.

| File | Use |
|---|---|
| `logo.svg` | Default, same as the favicon. Follows the viewer's theme: dark tile in light mode, light tile in dark mode. |
| `logo-dark-tile.svg` | Dark tile, light Q. For light backgrounds, avatars and print. |
| `logo-light-tile.svg` | Light tile, dark Q. For dark backgrounds. |
| `mark-black.svg` | The Q alone in black, no tile (one-colour use). |
| `mark-white.svg` | The Q alone in white, on dark or photo backgrounds. |

## Colours

| Theme | Tile | Q |
|---|---|---|
| Light | `#171717` | `#fbfbfa` |
| Dark | `#ededec` | `#111111` |

## Rules

- Drawn on a 32-unit grid: ring radius 7, tail from (18.5, 19) to (23.5, 24), stroke 2.6 with round ends, tile corner radius 7.
- Keep clear space around the tile of at least a quarter of its width.
- Do not stretch, rotate, outline, add shadows, or recolour outside the two pairs above.

The profile browser draws the mark in code (`mark()` in `profile/worker/src/render.js`). Change both together.
