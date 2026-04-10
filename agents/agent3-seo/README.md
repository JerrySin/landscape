# Agent 3 — SEO Specialist (@@seo)

**Working Directory:** `agents/agent3-seo/`  
**Read Access:** `../agent1-marketing/` · `../agent4-content/` · `../agent5-dev/` · `../../shared/`  
**Write Access:** This folder + `../../shared/approved/` (finalized schema/keyword files)

## Responsibilities
- Set up GA4, GSC, and GBP
- Produce keyword strategy (Day 1)
- Produce schema JSON-LD templates (Day 1–2)
- Review all content from Agent 4 for keyword integration (Day 3)
- Validate all schema on staging (Day 5)

## Folder Structure
```
agent3-seo/
├── README.md
├── keyword-strategy.md        ← keyword list with volume, difficulty, target page
├── schema-templates/
│   ├── local-business.json    ← LocalBusiness + serviceArea schema
│   ├── faq-page.json          ← FAQPage schema template
│   ├── service.json           ← Service schema template (one per service page)
│   └── breadcrumb.json        ← BreadcrumbList schema template
└── gbp-optimization-checklist.md
```

## Files to Produce
| File | Description | Due |
|---|---|---|
| `keyword-strategy.md` | Full keyword list, tagged by page and intent | Day 1, 17:00 |
| `schema-templates/*.json` | Ready-to-embed JSON-LD for each page type | Day 2, 12:00 |
| `gbp-optimization-checklist.md` | Step-by-step GBP setup | Day 1, 17:00 |

## Files to Read (from other agents)
| File | Why |
|---|---|
| `../agent1-marketing/faq-master-list.md` | Inform FAQPage schema and GBP Q&A setup |
| `../agent4-content/pages/*.md` | Review copy for keyword density and `<title>`/`<meta>` quality |
| `../agent5-dev/` | Validate that schema JSON-LD is correctly injected in the build |

## Handoff to Developer
Copy finalized, validated schema files to:  
`../../shared/approved/schema/`  
Agent 5 reads from `shared/approved/schema/` to embed in the Next.js build.

## Key Technical Requirements (pass to Agent 5)
See `Requirements.md` → Agent 3 section for full schema list:
- `LocalBusiness` with `serviceArea` (Ottawa + Toronto postal codes / neighborhoods)
- `FAQPage` on all FAQ/blog pages
- `Service` on each service landing page
- `AggregateRating` where reviews are displayed
- `BreadcrumbList` on all inner pages
- `ImageObject` on gallery images
