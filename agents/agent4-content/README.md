# Agent 4 — Content Writer (@@content)

**Working Directory:** `agents/agent4-content/`  
**Read Access:** `../agent1-marketing/` · `../agent3-seo/keyword-strategy.md` · `../../shared/approved/`  
**Write Access:** This folder + `../../shared/approved/content/` (once copy is approved)

## Responsibilities
- Write all page copy integrated with keywords from Agent 3
- Write 5 priority blog/FAQ articles
- Write `<title>` and `<meta description>` for each page (in coordination with Agent 3)
- Write descriptive `alt` text for all images

## Folder Structure
```
agent4-content/
├── README.md
├── pages/
│   ├── homepage.md
│   ├── about.md
│   ├── contact.md
│   ├── services/
│   │   ├── hardscaping.md
│   │   ├── lawn-care.md
│   │   ├── garden-design.md
│   │   ├── snow-removal.md      ← Ottawa-focused
│   │   ├── water-features.md
│   │   └── decks-fences.md
│   └── meta-tags.md             ← title + meta description for every page
└── blog/
    ├── interlock-cost-ottawa.md
    ├── planting-zone-5b-ottawa.md
    ├── techo-bloc-vs-permacon.md
    ├── lawn-care-timeline-toronto.md
    └── choose-landscaper-toronto.md
```

## Files to Read (from other agents)
| File | Why |
|---|---|
| `../agent3-seo/keyword-strategy.md` | Integrate exact-match and LSI keywords naturally into copy |
| `../agent1-marketing/faq-master-list.md` | Blog topics + FAQ sections on service pages |
| `../agent1-marketing/positioning-brief.md` | Tone, messaging, and audience to write for |
| `../../shared/approved/meta-tags.md` | Master list of approved titles and meta descriptions |

## Handoff to Developer
When copy is complete, copy finalized files to:  
`../../shared/approved/content/`  
Agent 5 reads from `shared/approved/content/` to populate the CMS / MDX files.

## Content Standards
- Minimum 800 words per blog article
- Each page: unique `<title>` (50–60 chars) and `<meta description>` (140–160 chars)
- Use specific local references — Ottawa street names, Zone 5b, GTA neighborhoods
- No generic stock phrases ("We are passionate about...")
- Tone: approachable expert — knowledgeable, warm, not corporate
- Every page ends with a CTA ("Get a free quote →")
