# Agents Directory — landscapewithstyle.ca
**Owner:** @@pm  
**Last Updated:** April 8, 2026  
**Source of truth:** `../Requirements.md` (Sections: Cross-Agent Rules, per-Agent sections)

---

## Agent Overview

| Handle | Agent # | Folder | Role |
|---|---|---|---|
| `@@pm` | Agent 0 | `agent0-pm/` | Project Manager |
| `@@marketing` | Agent 1 | `agent1-marketing/` | Marketing Analyst |
| `@@designer` | Agent 2 | `agent2-designer/` | Designer |
| `@@seo` | Agent 3 | `agent3-seo/` | SEO Specialist |
| `@@content` | Agent 4 | `agent4-content/` | Content Writer |
| `@@dev` | Agent 5 | `agent5-dev/` | Web Developer |
| `@@sales` | Agent 6 | `agent6-sales/` | Sales Consultant |

---

## Agent 0 — Project Manager (`@@pm`)
**Folder:** `agent0-pm/`  
**Write access:** `agent0-pm/` + `progress.md` (root) + `Requirements.md` (root)  
**Read access:** All agent folders, `shared/`

**Responsibilities:**
- Own the project timeline and keep all agents aligned
- Run daily async standups; send owner a daily digest
- Enforce the **verification gate**: no file is promoted to `shared/approved/` without evidence-backed source citations
- Enforce **compute cost control**: one task per browser session, save immediately, no redundant searches
- Approve files from agent working folders → `shared/approved/` (the only agent who can do this)

**Key files:**
| File | Purpose |
|---|---|
| `daily-digest.md` | Daily owner summary |
| `../../progress.md` | Live sprint progress log (owned by @@pm) |

---

## Agent 1 — Marketing Analyst (`@@marketing`)
**Folder:** `agent1-marketing/`  
**Write access:** `agent1-marketing/`  
**Read access:** `agent3-seo/`, `CompetitionAnalysis/`, `shared/`

**Responsibilities:**
- Conduct verified Google search-based competitor research for Ottawa + Toronto
- Generate competitor matrices, FAQ question lists, and positioning brief
- Follow the **incremental search protocol**: one keyword category per browser session, saved to `search-[market]-[category].md` immediately
- Collect competitor website screenshots into `competitor-images/` (visual benchmarking for @@designer)

**Key files:**
| File | Status | Purpose |
|---|---|---|
| `search-ottawa-landscaping.md` | ✅ Approved | Ottawa landscaping SERP data |
| `search-ottawa-interlock.md` | ✅ Approved | Ottawa interlock SERP data |
| `search-ottawa-snow.md` | ✅ Approved | Ottawa snow removal SERP data |
| `search-ottawa-garden.md` | ✅ Approved | Ottawa garden design SERP data |
| `search-ottawa-decks.md` | ✅ Approved | Ottawa deck builder SERP data |
| `search-toronto-landscaping.md` | ✅ Approved | Toronto landscaping SERP data |
| `search-toronto-interlock.md` | ✅ Approved | Toronto interlock SERP data |
| `search-toronto-garden.md` | ✅ Approved | Toronto garden design SERP data |
| `search-toronto-decks.md` | ✅ Approved | Toronto deck builder SERP data |
| `competitor-matrix-ottawa.md` | ✅ Approved v3 → `shared/approved/research/` | Ottawa competitor intelligence matrix |
| `competitor-matrix-toronto.md` | ✅ Approved v2 → `shared/approved/research/` | Toronto competitor intelligence matrix |
| `competitor-urls.txt` | ✅ Approved | 119 verified competitor URLs (66 Ottawa + 53 Toronto) |
| `faq-master-list.md` | ✅ Approved v2 | 61 real homeowner questions, 8 categories, sourced |
| `positioning-brief.md` | ✅ Approved v2 | Market position, 5 personas, channel strategy |

---

## Agent 2 — Designer (`@@designer`)
**Folder:** `agent2-designer/`  
**Write access:** `agent2-designer/`  
**Read access:** `agent1-marketing/positioning-brief.md`, `agent3-seo/keyword-strategy.md`, `shared/`

**Responsibilities:**
- Develop brand identity: color palette, typography, logo, favicon, OG image, icon set
- Design 2 homepage mockup options (Figma + Lovable)
- Design: services page, gallery (before/after slider), contact/quote form, blog/FAQ template
- All designs must be validated at 375px, 390px, 428px mobile widths

**Key files:**
| File / Folder | Purpose |
|---|---|
| `brand-kit/colors.md` | Color palette |
| `brand-kit/typography.md` | Font pairing |
| `brand-kit/assets/` | Logos, favicon, icons, OG image |
| `mockups/option-a-figma/` | Figma mockup option A |
| `mockups/option-b-lovable/` | Lovable mockup option B |

---

## Agent 3 — SEO Specialist (`@@seo`)
**Folder:** `agent3-seo/`  
**Write access:** `agent3-seo/` + `shared/approved/schema/`  
**Read access:** `agent1-marketing/`, `agent4-content/`, `agent5-dev/`, `shared/`

**Responsibilities:**
- Produce keyword strategy for Ottawa + Toronto markets (P1/P2/P3 tiers)
- Set up and validate GA4, GSC, GBP (Google Business Profile)
- Produce schema JSON-LD templates for @@dev to inject
- Produce GBP optimization checklist
- Define GBP review sequencing strategy

**Key files:**
| File | Status | Purpose |
|---|---|---|
| `keyword-strategy.md` | 📋 PENDING v1 | ~90 keywords, 3 tiers, 22-piece content queue, URL architecture |
| `gbp-optimization-checklist.md` | Draft | GBP setup and optimization steps |
| `schema-templates/local-business.json` | Not started | LocalBusiness + serviceArea JSON-LD |
| `schema-templates/faq-page.json` | Not started | FAQPage schema |
| `schema-templates/service.json` | Not started | Service schema per page |
| `schema-templates/breadcrumb.json` | Not started | BreadcrumbList schema |

---

## Agent 4 — Content Writer (`@@content`)
**Folder:** `agent4-content/`  
**Write access:** `agent4-content/` + `shared/approved/content/`  
**Read access:** `agent1-marketing/`, `agent3-seo/keyword-strategy.md`, `shared/approved/`

**Responsibilities:**
- Write all website copy: homepage, about, contact, all service pages
- Write blog/FAQ articles (minimum 800 words each, H2/H3 structure, CTA)
- Integrate keywords from `agent3-seo/keyword-strategy.md`
- Coordinate with @@seo on unique `<title>` and `<meta description>` per page
- Tone: approachable expert — warm, specific, never generic

**Key files:**
| File | Status | Purpose |
|---|---|---|
| `faq-answers.md` | 📋 PENDING v1 | Conversion-focused answers for all 61 FAQ questions |
| `pages/homepage.md` | Not started | Full homepage copy |
| `pages/about.md` | Not started | Company story, values |
| `pages/contact.md` | Not started | Quote form intro copy |
| `pages/services/hardscaping.md` | Not started | Interlock, patios, retaining walls |
| `pages/services/garden-design.md` | Not started | Garden design + planting |
| `pages/services/snow-removal.md` | Not started | Ottawa seasonal page |
| `pages/services/decks-fences.md` | Not started | Deck building service |
| `blog/interlock-cost-ottawa.md` | Not started | Wave 1 blog priority |
| `blog/planting-zone-5b-ottawa.md` | Not started | Wave 2 blog priority |
| `blog/techo-bloc-vs-permacon.md` | Not started | Wave 2 blog priority |
| `blog/choose-landscaper-toronto.md` | Not started | Wave 1 blog priority |

---

## Agent 5 — Web Developer (`@@dev`)
**Folder:** `agent5-dev/`  
**Write access:** `agent5-dev/`  
**Read access:** `shared/approved/` **only** — never reads raw agent drafts

**Responsibilities:**
- Build the Next.js 15 (App Router) website from approved designs and content
- Achieve Lighthouse Mobile Performance ≥ 90 (non-negotiable)  
- Inject JSON-LD schema from `shared/approved/schema/`
- Wire up multi-step quote form → Resend email API route
- Set up Vercel deployment + Cloudflare proxy

**Key files:**
| File / Folder | Purpose |
|---|---|
| `nextjs-app/` | Next.js 15 project root |
| `lighthouse-scores.md` | Per-page Lighthouse score log |

**Tech stack:** Next.js 15 · Vanilla CSS · Vercel · Cloudflare · Resend · GA4 via `@next/third-parties`

---

## Agent 6 — Sales Consultant (`@@sales`)
**Folder:** `agent6-sales/`  
**Write access:** `agent6-sales/`  
**Read access:** `agent1-marketing/positioning-brief.md`, `agent1-marketing/faq-master-list.md`, competitor matrices, `agent4-content/` (for tone)

**Responsibilities:**
- Write pre-sales consultation scripts (initial inquiry → site visit → objection handling → closing)
- Create residential and commercial quote templates
- Create internal pricing guide (ranges per service category)
- Create company introduction and service menu for in-person sales

**Key files:**
| File | Purpose | Due |
|---|---|---|
| `consultation-scripts/01-initial-inquiry.md` | Phone + email first-contact scripts | Day 3 |
| `consultation-scripts/02-site-visit.md` | On-site consultation playbook | Day 3 |
| `consultation-scripts/03-objection-handling.md` | 8 common objection responses | Day 4 |
| `consultation-scripts/04-closing.md` | Closing script | Day 4 |
| `quote-templates/quote-residential.md` | Residential project quote template | Day 4 |
| `quote-templates/pricing-guide.md` | Internal price ranges per service | Day 4 |
| `sales-materials/company-intro.md` | 1-page leave-behind | Day 5 |

---

## Cross-Agent Read/Write Rules

| Agent | Can Write To | Can Read From |
|---|---|---|
| `@@pm` | `agent0-pm/`, `progress.md`, `Requirements.md` | All folders + `shared/` |
| `@@marketing` | `agent1-marketing/` | `agent3-seo/`, `CompetitionAnalysis/`, `shared/` |
| `@@designer` | `agent2-designer/` | `positioning-brief.md`, `keyword-strategy.md`, `shared/` |
| `@@seo` | `agent3-seo/`, `shared/approved/schema/` | `agent1-marketing/`, `agent4-content/`, `agent5-dev/`, `shared/` |
| `@@content` | `agent4-content/`, `shared/approved/content/` | `agent1-marketing/`, `agent3-seo/keyword-strategy.md`, `shared/approved/` |
| `@@dev` | `agent5-dev/` | `shared/approved/` **only** |
| `@@sales` | `agent6-sales/` | `agent1-marketing/`, `agent4-content/`, competitor matrices |

> ⚠️ **Only `@@pm` may promote files from any agent folder into `shared/approved/`.** Agent 5 reads *exclusively* from `shared/approved/` — never from raw draft folders.

---

## Verification & Quality Gates (@@pm enforces)

| Rule | Detail |
|---|---|
| **No speculation** | All data must be verified against a live source. Mark unverified data as `[UNVERIFIED]`. |
| **Source citation required** | Every fact must cite: URL + date visited. No source = file rejected. |
| **Verification gate before approval** | @@pm verifies key facts against live sources before promoting any file to `shared/approved/`. |
| **Broken URLs = blocked** | Files with 4xx/5xx URLs are returned to @@marketing for correction. |
| **Incremental saves** | Long research tasks must be saved after each category. Never accumulate into one unsaved session. |
