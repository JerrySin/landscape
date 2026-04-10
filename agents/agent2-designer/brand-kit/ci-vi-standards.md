# Corporate Identity & Visual Identity Standards
**Brand:** Landscape with Style  
**Agent:** @@designer  
**Version:** 1.0 — Production Draft  
**Date:** April 9, 2026  
**Standard:** Industry-level CI/VI for digital and print delivery

---

## Part 1 — Corporate Identity (CI)

### 1.1 Brand Purpose
> "We transform outdoor spaces into precise, lasting extensions of the home — built with engineering integrity and delivered with honest craftsmanship."

### 1.2 Brand Personality
| Dimension | Expression |
|---|---|
| **Competence** | We engineer, not just install. Spec sheets, base systems, written warranties. |
| **Warmth** | We talk like neighbours, not salespeople. Transparent quotes. Text updates. |
| **Precision** | Every number means something. HPB depth, WSIB cert number, linear footage. |
| **Patience** | We educate before we sell. FAQs, process walkthroughs, no pressure CTAs. |

### 1.3 Voice & Tone Charter
| Context | Tone | Example |
|---|---|---|
| Website headings | Confident, declarative | "Built to Outlast 30 Ottawa Winters." |
| Body copy | Expert-neighbour, plain language | "We use HPB because stone dust shifts. Here's what that means for you." |
| Quote forms | Reassuring, frictionless | "No pressure. We'll reach you within 24 hours — not a call centre." |
| Error messages | Helpful, non-blaming | "Please enter a valid Canadian phone number." |
| Social captions | Warm, project-proud | "Another Kanata driveway done right. Client texted us 6 months later — zero movement." |

### 1.4 Naming Conventions
| Usage | Form | Notes |
|---|---|---|
| Full legal name | Landscape with Style Inc. | For contracts, invoices |
| Brand name (marketing) | Landscape with Style | No "Inc." in all marketing use |
| Short brand reference | LwS | Internal documents only; never on client-facing material |
| Domain | landscapewithstyle.ca | Lowercase; `.ca` TLD enforces Canadian-first identity |
| Tagline (optional) | "Precision. Craft. Outdoors." | May appear beneath logo on print; optional in digital |

---

## Part 2 — Visual Identity (VI)

### 2.1 Logo System

#### Available Files (all in `brand-kit/logo/`)
| File | Format | Use Case |
|---|---|---|
| `logo-horizontal.svg` | SVG (editable) | Website header, email signatures, digital-first |
| `logo-horizontal-reversed.svg` | SVG (editable) | Dark hero sections, footer, dark print |
| `logo-stacked.svg` | SVG (editable) | Business cards, square print, social avatars |
| `logo-icon.svg` | SVG (editable) | Social profile picture, app icon, embroidery |
| `favicon.svg` | SVG (editable) | Browser tab — direct SVG favicon |
| `og-image-template.svg` | SVG (editable) | Social share image — export as 1200×630 PNG |

#### Logo Elements
```
[ DIAMOND MARK ] + [ WORDMARK ]
      ↑                  ↑
  Icon mark         "LANDSCAPE"  (Outfit 700, letter-spacing 3)
  Geometric          ─────────  (Cedar Amber 2px rule)
  diamond paver       "WITH STYLE" (Inter 400, letter-spacing 6)
  + Amber apex
    node (growth)
```

**Icon mark anatomy:**
- Outer diamond: represents the precision of interlock stone work (structured, geometric)
- Inner diamond: represents the finished product (depth, layers, craftsmanship)
- Cedar Amber apex node: represents a plant shoot — the intersection of hard and soft landscaping; also represents the "starting point" of growth

#### 2.2 Logo Clear Space
- Minimum clear space = **½ × height of the diamond mark** on all sides
- Never place the logo closer than this to any edge, other element, or image

#### 2.3 Minimum Sizes
| Usage | Minimum Width |
|---|---|
| Digital (horizontal) | 160px |
| Print (horizontal) | 40mm |
| Icon mark only | 24px / 8mm |
| Favicon | 16px |

#### 2.4 Logo Usage Rules
**✅ Allowed:**
- Forest Slate green (`#1F3D2C`) on white / Paper White background
- White reversed version on Forest Slate / dark photo backgrounds
- Single-colour black version (`#000000`) for legal documents / embossing
- Single-colour white for screen printing on dark garments

**❌ Forbidden:**
- Do NOT recolour the logo (e.g., blue, red, grey wordmark)
- Do NOT stretch, rotate, or distort any element
- Do NOT place on a busy photo without a dark overlay (min 40% opacity)
- Do NOT use the wordmark without the icon mark (or vice versa) unless using the icon-only lockup for social/favicon
- Do NOT outline or add a drop shadow
- Do NOT use the full wordmark at sizes below 160px wide

---

### 2.5 Colour System

#### Primary Palette
| Swatch | Token | Name | Hex | Pantone (closest) | CMYK | RGB |
|---|---|---|---|---|---|---|
| 🟩 | `--color-primary` | Forest Slate | `#1F3D2C` | PMS 350 C | C:73 M:43 Y:72 K:48 | R:31 G:61 B:44 |
| 🟫 | `--color-secondary` | Cedar Amber | `#C86733` | PMS 7585 C | C:10 M:62 Y:90 K:3 | R:200 G:103 B:51 |
| ⬛ | `--color-neutral-dark` | Slate Charcoal | `#2C3539` | PMS Cool Gray 11 C | C:67 M:55 Y:52 K:32 | R:44 G:53 B:57 |

#### Secondary Palette
| Token | Name | Hex | Usage |
|---|---|---|---|
| `--color-primary-light` | Fern | `#2E5E43` | Selected states, subtle tints |
| `--color-neutral-mid` | Steel Slate | `#6B7B85` | Subtext, captions |
| `--color-neutral-light` | Stone Mist | `#C8D0D5` | Borders, dividers |
| `--color-surface` | Limestone | `#F4F5F7` | Card fills, alternating sections |
| `--color-background` | Paper White | `#FFFFFF` | Main background |

#### Colour Usage Law
1. **Forest Slate** is the primary brand. Use it for the logo, buttons, and dominant text.
2. **Cedar Amber** is used *sparingly* for CTAs, highlights, and the amber rule/dot in the logo mark. It must never overwhelm.
3. **Never use Cedar Amber as body text on white** — contrast ratio 3.9:1 fails WCAG AA for small text.
4. **Proportions:** Forest Slate ≈ 60% · Neutral/White ≈ 35% · Cedar Amber ≈ 5%

---

### 2.6 Typography System

#### Font Pairing
| Role | Font | Weights | Source |
|---|---|---|---|
| Headings (H1–H3) | **Outfit** | 600, 700, 800 | Google Fonts |
| Body / UI | **Inter** | 400, 500, 600 | Google Fonts |
| Captions / Legal | Inter | 400 | Google Fonts |

#### Google Fonts Embed
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Outfit:wght@600;700;800&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
```

#### CSS Custom Property Scale
```css
:root {
  /* Fonts */
  --font-heading: 'Outfit', 'Montserrat', sans-serif;
  --font-body:    'Inter', 'Roboto', sans-serif;

  /* Type scale */
  --text-xs:   0.75rem;    /* 12px — labels, legal */
  --text-sm:   0.875rem;   /* 14px — secondary body */
  --text-base: 1rem;       /* 16px — body */
  --text-lg:   1.125rem;   /* 18px — lead paragraphs */
  --text-xl:   1.25rem;    /* 20px — H4/H5 */
  --text-2xl:  1.5rem;     /* 24px — card titles, FAQ labels */
  --text-3xl:  1.875rem;   /* 30px — H3 */
  --text-4xl:  2.25rem;    /* 36px — H2 */
  --text-5xl:  3rem;       /* 48px — H1 */
  --text-hero: 3.75rem;    /* 60px — Hero H1 desktop-only */

  /* Colours */
  --color-primary:       #1F3D2C;
  --color-primary-dark:  #142A1E;
  --color-primary-light: #2E5E43;
  --color-secondary:     #C86733;
  --color-secondary-light: #E5924F;
  --color-neutral-dark:  #2C3539;
  --color-neutral-mid:   #6B7B85;
  --color-neutral-light: #C8D0D5;
  --color-surface:       #F4F5F7;
  --color-background:    #FFFFFF;

  /* Semantic */
  --color-success: #2A7A4B;
  --color-warning: #D4820A;
  --color-error:   #C0392B;
}
```

---

### 2.7 Iconography
- **Style:** Line icons, 2px stroke, rounded end caps. Geometric, not hand-drawn.
- **Size grid:** 24×24px base (scale to 16, 32, 48 as needed)
- **Colour:** `--color-neutral-dark` for UI icons. `--color-primary` for feature/service icons.
- **Library recommendation:** [Phosphor Icons](https://phosphoricons.com/) — MIT licence, consistent with brand geometry
- **Custom service icons** (min. 6 required): Interlock · Garden Design · Decks · Snow Removal · Turf · Retaining Walls

---

### 2.8 Photography Style Guide
| Principle | Execution |
|---|---|
| **Hero images** | Wide, golden-hour or overcast even light. No midday harsh shadows. |
| **Project shots** | Finished state only (not process shots for hero). Always show the full space. |
| **Before photos** | Allowed in Before/After pairs only. Never in hero or cards. |
| **People** | Crew shots allowed. Must wear branded PPE (hard hat, vest). No stock photo people. |
| **Colour grading** | Slightly warm grade (Lightroom Temp +100–200K). Greens lifted slightly. Never oversaturated. |
| **Aspect ratios** | Hero: 16:9 or 21:9 · Cards: 4:3 · Social: 1:1 · Before/After: 3:2 pair |
| **File format** | Source: RAW/TIFF. Web delivery: WebP (Next.js `<Image>` handles this automatically). |
| **Avoid** | Drone shots of incomplete work · stock photo generic lawns · lens flare · filters |

---

### 2.9 Print Applications

#### Business Card (standard 3.5" × 2")
- Front: Logo (horizontal) + tagline on Forest Slate green background
- Back: Employee name (Outfit 700) + title (Inter 400) · Phone · Email on white
- Finish: Soft-touch matte laminate + Cedar Amber spot UV on logo mark

#### Letterhead (8.5" × 11")
- Header: Logo horizontal top-left, thin Cedar Amber rule beneath
- Body: Inter 400, 10.5pt, `--color-neutral-dark`
- Footer: Address · Phone · Email · Website in `--text-xs`

#### Vehicle Signage (van/truck)
- Both doors: Large stacked logo (Forest Slate on white), website URL, phone number
- Rear: "LANDSCAPE WITH STYLE" full-width wordmark in Forest Slate with amber accent rule
- No cluttered graphics — let the work on the logo breathe

---

### 2.10 Digital Applications

| Surface | Logo Variant | Notes |
|---|---|---|
| Website header (light) | Horizontal (`logo-horizontal.svg`) | Max-height: 48px |
| Website footer (dark) | Horizontal reversed (`logo-horizontal-reversed.svg`) | Max-height: 40px |
| Email signature | Stacked PNG (exported from SVG) | Max-width: 160px |
| Instagram profile | Icon only (`logo-icon.svg`) | 500×500px PNG, green bg |
| Houzz profile | Stacked (`logo-stacked.svg`) | Exported as 400×400 PNG |
| Google Business Profile | Stacked PNG | Min 720×720px |
| Browser tab | `favicon.svg` | Also provide `favicon.ico` for legacy |
| Social sharing | `og-image-template.svg` → 1200×630 PNG | Per-page variant available |

---

## Part 3 — File Delivery Index

### Source Files (editable SVG)
```
brand-kit/
├── logo/
│   ├── logo-horizontal.svg          ← Primary digital logo
│   ├── logo-horizontal-reversed.svg ← Dark bg version
│   ├── logo-stacked.svg             ← Print / square format
│   ├── logo-icon.svg                ← Icon mark only
│   ├── favicon.svg                  ← Browser favicon
│   └── og-image-template.svg        ← Social share (1200×630)
├── colors.md                        ← Token spec + WCAG ratios
├── typography.md                    ← Font pairing + type scale
└── ci-vi-standards.md               ← This document
```

### Required Exports (to be produced by @@developer or designer tool)
| Export | Size | Format | Destination |
|---|---|---|---|
| `favicon.ico` | 16×16, 32×32 (multi) | ICO | `/public/favicon.ico` |
| `logo-horizontal.png` | 480×80 @2× | PNG (transparent) | Email, docs |
| `logo-stacked.png` | 400×360 @2× | PNG (transparent) | GBP, Houzz |
| `logo-icon.png` | 1000×1000 | PNG (green bg) | Instagram, social |
| `og-image.png` | 1200×630 | PNG | `/public/og-image.png` |
| `apple-touch-icon.png` | 180×180 | PNG (green bg) | `/public/apple-touch-icon.png` |
