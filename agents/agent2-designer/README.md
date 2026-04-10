# Agent 2 — Designer (@@designer)

**Working Directory:** `agents/agent2-designer/`  
**Read Access:** `../agent1-marketing/positioning-brief.md` · `../agent3-seo/keyword-strategy.md` · `../../shared/`  
**Write Access:** This folder + `../../shared/brand-kit/` (once brand is approved)

## Responsibilities
- Develop complete brand identity
- Produce 2 design mockup options (Figma + Lovable)
- Define the before/after slider UI and multi-step form UX

## Folder Structure
```
agent2-designer/
├── README.md
├── brand-kit/
│   ├── colors.md          ← Hex/HSL values, usage rules
│   ├── typography.md      ← Font pairings, scale, weights
│   └── assets/            ← Export logo files, icons, OG image here
└── mockups/
    ├── option-a-figma/    ← Figma links or exported screens
    └── option-b-lovable/  ← Lovable links or exported screens
```

## Files to Read (from other agents)
| File | Why |
|---|---|
| `../agent1-marketing/positioning-brief.md` | Tone, audience, and differentiators to reflect in design |
| `../agent3-seo/keyword-strategy.md` | Understand which services need the most visual prominence |

## Design Handoff to Developer
When designs are approved, copy finalized assets to:
- `../../shared/brand-kit/` — logos, icons, color tokens, font names
- `../../shared/mockups/` — final approved screens

The developer (Agent 5) will read from `../../shared/` — do NOT deliver directly to `../agent5-dev/`.

## Key Requirements (from Requirements.md)
- Mobile-first: validate at 375px, 390px, 428px
- Tap targets: minimum 44×44px
- Click-to-call: phone must be `<a href="tel:">` — annotate this in mockups
- Trust signals (Landscape Ontario, BBB, Google stars) above the fold
- Before/after slider on the gallery/portfolio page
- Multi-step quote form (4 steps: service → city/postal → budget → contact)
