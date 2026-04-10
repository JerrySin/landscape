# Agent 5 — Web Developer (@@dev)

**Working Directory:** `agents/agent5-dev/`  
**Read Access:** `../../shared/approved/` · `../agent3-seo/schema-templates/` · `../agent4-content/`  
**Write Access:** This folder (Next.js project lives here)

## Responsibilities
- Scaffold and build the Next.js 15 site
- Implement all design tokens from Agent 2's brand kit
- Inject schema JSON-LD from Agent 3's templates
- Implement content from Agent 4's copy files
- Own performance, accessibility, and the launch checklist

## Folder Structure
```
agent5-dev/
├── README.md
├── lighthouse-scores.md       ← Record scores after each Lighthouse run
└── nextjs-app/                ← Next.js 15 project root
    ├── app/
    │   ├── layout.tsx
    │   ├── page.tsx            ← Homepage
    │   ├── about/page.tsx
    │   ├── services/
    │   │   └── [slug]/page.tsx ← Dynamic service+city pages
    │   ├── gallery/page.tsx
    │   ├── blog/
    │   │   └── [slug]/page.tsx
    │   ├── contact/page.tsx
    │   └── api/
    │       └── quote/route.ts  ← Quote form POST handler
    ├── components/
    │   ├── BeforeAfterSlider.tsx
    │   ├── QuoteForm.tsx
    │   ├── Nav.tsx
    │   ├── Footer.tsx
    │   └── SchemaScript.tsx    ← Injects JSON-LD into <head>
    ├── content/                ← MDX blog posts (sourced from Agent 4)
    ├── public/
    │   └── brand/              ← Logos, favicon (sourced from Agent 2 via shared/)
    ├── styles/
    │   └── globals.css         ← CSS custom properties (design tokens)
    ├── next.config.ts
    └── next-sitemap.config.js
```

## Files to Read (from other agents / shared)
| File | Why |
|---|---|
| `../../shared/approved/brand-kit/colors.md` | CSS custom property values |
| `../../shared/approved/brand-kit/typography.md` | Font imports and type-scale variables |
| `../../shared/approved/brand-kit/assets/` | Logo files, favicon, icon SVGs |
| `../../shared/approved/schema/*.json` | JSON-LD templates to embed in pages |
| `../../shared/approved/content/pages/*.md` | Page copy to populate components |
| `../../shared/approved/content/blog/*.md` | MDX blog articles |
| `../../shared/approved/meta-tags.md` | Title + meta description per page |

## Key Performance Targets
| Metric | Target |
|---|---|
| Lighthouse Mobile Performance | ≥ 90 |
| LCP | < 2.5s |
| CLS | < 0.1 |
| INP | < 200ms |
| Image format | WebP / AVIF only |

## Never Read From
- Do NOT pull directly from `../agent4-content/` or `../agent2-designer/` during active development — only use files from `../../shared/approved/` to avoid working from unreviewed drafts.
