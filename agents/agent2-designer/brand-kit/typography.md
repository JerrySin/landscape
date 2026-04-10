# Typography — landscapewithstyle.ca
> **Agent:** Agent 2 — Designer  
> **Version:** 1.0  
> **Status:** ✅ Complete — based on design-system.md

## Font Pairing
| Role | Font Name | Google Fonts URL | Weights |
|---|---|---|---|
| Display / Headings | **Outfit** | `https://fonts.google.com/specimen/Outfit` | 600, 700, 800 |
| Body / UI | **Inter** | `https://fonts.google.com/specimen/Inter` | 400, 500, 600 |
| Monospace (optional) | **JetBrains Mono** | `https://fonts.google.com/specimen/JetBrains+Mono` | 400 — for code/specs only |

### Google Fonts `<link>` embed (place in `<head>`)
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Outfit:wght@600;700;800&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
```

## Type Scale (rem-based)
| Token | Size | Line Height | Weight | Font | Usage |
|---|---|---|---|---|---|
| `--text-xs` | 0.75rem | 1rem | 400 | Inter | Labels, captions, legal fine print |
| `--text-sm` | 0.875rem | 1.25rem | 400 | Inter | Secondary body, form hints |
| `--text-base` | 1rem | 1.5rem | 400 | Inter | Standard body text |
| `--text-lg` | 1.125rem | 1.75rem | 500 | Inter | Lead paragraphs, service card body |
| `--text-xl` | 1.25rem | 1.75rem | 600 | Inter | Section subheadings (H4/H5) |
| `--text-2xl` | 1.5rem | 2rem | 700 | Outfit | Card titles, FAQ question labels |
| `--text-3xl` | 1.875rem | 2.25rem | 700 | Outfit | H3 section headings |
| `--text-4xl` | 2.25rem | 2.5rem | 700 | Outfit | H2 page section titles |
| `--text-5xl` | 3rem | 1.1 | 800 | Outfit | H1 / Hero headline (desktop) |
| `--text-hero` | 3.75rem | 1.05 | 800 | Outfit | Full-bleed hero on large screens |

## Responsive Scaling Rules
- **Mobile H1:** `--text-4xl` (2.25rem) — scale down to prevent line wrapping.
- **Tablet H1:** `--text-5xl` (3rem)
- **Desktop H1:** `--text-hero` (3.75rem) — only on full-bleed hero sections.
- **Line length:** Max `65ch` for body text paragraphs (readability baseline).

## Notes
- Outfit is structured and geometric — use it exclusively for headings to maintain authority and brand consistency.
- Never mix Outfit and Inter at the same hierarchy level (e.g., don't use Outfit for body copy alongside Inter headings).
- Cedar Amber (`--color-secondary`) can be used for `.text-highlight` spans within Outfit headings for visual emphasis.
