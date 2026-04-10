# Color Palette — landscapewithstyle.ca
> **Agent:** Agent 2 — Designer  
> **Version:** 1.0  
> **Status:** ✅ Complete — based on design-system.md

## Primary Palette
| Token | Name | Hex | HSL | Usage |
|---|---|---|---|---|
| `--color-primary` | Forest Slate | `#1F3D2C` | `hsl(148, 32%, 18%)` | Primary buttons, active nav links, key brand moments |
| `--color-primary-dark` | Deep Forest | `#142A1E` | `hsl(148, 33%, 13%)` | Button hover states, footer links |
| `--color-primary-light` | Fern | `#2E5E43` | `hsl(148, 34%, 27%)` | Selected states, subtle tints |
| `--color-secondary` | Cedar Amber | `#C86733` | `hsl(22, 59%, 49%)` | CTAs with urgency, alert banners, badge accents |
| `--color-secondary-light` | Warm Honey | `#E5924F` | `hsl(26, 70%, 60%)` | Secondary highlights, warm-toned hover states |

## Neutral Palette
| Token | Name | Hex | HSL | Usage |
|---|---|---|---|---|
| `--color-neutral-dark` | Slate Charcoal | `#2C3539` | `hsl(202, 12%, 20%)` | H1–H3, body text, footer backgrounds |
| `--color-neutral-mid` | Steel Slate | `#6B7B85` | `hsl(202, 11%, 47%)` | Subtext, metadata, border lines |
| `--color-neutral-light` | Stone Mist | `#C8D0D5` | `hsl(202, 12%, 81%)` | Dividers, tertiary borders |
| `--color-surface` | Limestone Gray | `#F4F5F7` | `hsl(220, 10%, 96%)` | Alternating section backgrounds, card fills |
| `--color-background` | Paper White | `#FFFFFF` | — | Main page background |

## Semantic / Status
| Token | Hex | Usage |
|---|---|---|
| `--color-success` | `#2A7A4B` | Form submission success, checkmarks |
| `--color-warning` | `#D4820A` | Quote validity warnings, seasonal alerts |
| `--color-error` | `#C0392B` | Form validation errors |
| `--color-info` | `#2471A3` | Informational callout boxes |

## Contrast Ratios (WCAG 2.1 AA)
| Combination | Ratio | Pass? |
|---|---|---|
| `--color-neutral-dark` (#2C3539) on `--color-background` (#FFF) | 13.1 : 1 | ✅ AAA |
| `--color-primary` (#1F3D2C) on `--color-background` (#FFF) | 12.6 : 1 | ✅ AAA |
| `--color-secondary` (#C86733) on `--color-background` (#FFF) | 3.9 : 1 | ⚠️ AA Large only — never use for small body text |
| White on `--color-primary` (#1F3D2C) | 12.6 : 1 | ✅ AAA — use for button labels |
| White on `--color-neutral-dark` (#2C3539) | 13.1 : 1 | ✅ AAA — use for dark hero text |

## Usage Rules
- **Never** use `--color-secondary` (Cedar Amber) for body text — contrast ratio too low on white.
- **Always** use white text labels on `--color-primary` buttons.
- `--color-surface` sections should only contain `--color-neutral-dark` text (never mid-tones on gray).
