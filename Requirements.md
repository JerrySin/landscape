# Project Requirements: landscapewithstyle.ca

**Domain:** landscapewithstyle.ca  
**Domain Expiry:** October 18, 2027  
**Date:** April 2026  
**Target Markets:** Ottawa (NCR) & Toronto (GTA)

---

## Project Overview

Build a modern, high-performance landscaping company website that outcompetes existing top players in both the Ottawa and Toronto markets. The site must serve as the primary lead-generation engine, establish brand authority, and deliver a superior user experience on all devices. Based on competitive analysis, the biggest opportunities lie in technical superiority (Core Web Vitals), superior mobile UX, educational content, and strong local SEO — all areas where current market leaders fall short.

---

## Project Folder Structure

Each agent works in their own folder under `agents/`. All agents can **read** from any other agent's folder and from `shared/`. The `shared/approved/` folder is the **single source of truth** that the developer reads from — only approved files go there.

```
landscapewithstyle.ca/
├── Requirements.md                     ← Master requirements (this file)
├── progress.md                         ← Live sprint progress log (Agent 0 owns)
│
├── agents/
│   ├── agent0-pm/                      ← Project Manager
│   │   ├── README.md                   ← Role, access rules, files owned
│   │   └── daily-digest.md             ← Daily owner summary
│   │
│   ├── agent1-marketing/               ← Marketing Analyst
│   │   ├── README.md
│   │   ├── competitor-matrix-ottawa.md
│   │   ├── competitor-matrix-toronto.md
│   │   ├── faq-master-list.md
│   │   └── positioning-brief.md
│   │
│   ├── agent2-designer/                ← Designer
│   │   ├── README.md
│   │   ├── brand-kit/
│   │   │   ├── colors.md
│   │   │   ├── typography.md
│   │   │   └── assets/                 ← Logos, favicon, icons, OG image
│   │   └── mockups/
│   │       ├── option-a-figma/
│   │       └── option-b-lovable/
│   │
│   ├── agent3-seo/                     ← SEO Specialist
│   │   ├── README.md
│   │   ├── keyword-strategy.md
│   │   ├── gbp-optimization-checklist.md
│   │   └── schema-templates/
│   │       ├── local-business.json
│   │       ├── faq-page.json
│   │       ├── service.json
│   │       └── breadcrumb.json
│   │
│   ├── agent4-content/                 ← Content Writer
│   │   ├── README.md
│   │   ├── pages/
│   │   │   ├── homepage.md
│   │   │   ├── about.md
│   │   │   ├── contact.md
│   │   │   ├── meta-tags.md
│   │   │   └── services/
│   │   │       ├── hardscaping.md
│   │   │       ├── lawn-care.md
│   │   │       ├── garden-design.md
│   │   │       ├── snow-removal.md
│   │   │       ├── water-features.md
│   │   │       └── decks-fences.md
│   │   └── blog/
│   │       ├── interlock-cost-ottawa.md
│   │       ├── planting-zone-5b-ottawa.md
│   │       ├── techo-bloc-vs-permacon.md
│   │       ├── lawn-care-timeline-toronto.md
│   │       └── choose-landscaper-toronto.md
│   │
│   └── agent5-dev/                     ← Web Developer
│       ├── README.md
│       ├── lighthouse-scores.md
│       └── nextjs-app/                 ← Next.js 15 project
│
├── shared/                             ← Cross-agent handoff zone
│   ├── README.md                       ← Access rules
│   └── approved/                       ← Source of truth for Agent 5
│       ├── brand-kit/                  ← Finalized from Agent 2
│       ├── schema/                     ← Finalized from Agent 3
│       ├── content/                    ← Finalized from Agent 4
│       └── meta-tags.md                ← Finalized from Agents 3 + 4
│
└── CompetitionAnalysis/                ← Pre-existing research (read-only)
    ├── Ottawa.md
    └── Toronto.md
```

### Cross-Agent Read/Write Rules

| Agent | Own Folder (Write) | Can Read From |
|---|---|---|
| Agent 0 — PM (@@pm) | `agents/agent0-pm/` + `progress.md` + `Requirements.md` | All agent folders, `shared/` |
| Agent 1 — Marketing (@@marketing) | `agents/agent1-marketing/` | `agent3-seo/`, `CompetitionAnalysis/`, `shared/` |
| Agent 2 — Designer (@@designer) | `agents/agent2-designer/` | `agent1-marketing/positioning-brief.md`, `agent3-seo/keyword-strategy.md`, `shared/` |
| Agent 3 — SEO (@@seo) | `agents/agent3-seo/` + `shared/approved/schema/` | `agent1-marketing/`, `agent4-content/`, `agent5-dev/`, `shared/` |
| Agent 4 — Content (@@content) | `agents/agent4-content/` + `shared/approved/content/` | `agent1-marketing/`, `agent3-seo/keyword-strategy.md`, `shared/approved/` |
| Agent 5 — Developer (@@dev) | `agents/agent5-dev/` | `shared/approved/` **only** (never raw drafts) |

### Communication Convention

To address specific agents in the conversation, the owner will use the `@@` prefix followed by the agent's nickname:

| Agent | Nickname / Handle |
|---|---|
| **Agent 0: Project Manager** | `@@pm` |
| **Agent 1: Marketing Analyst** | `@@marketing` |
| **Agent 2: Designer** | `@@designer` |
| **Agent 3: SEO Specialist** | `@@seo` |
| **Agent 4: Content Writer** | `@@content` |
| **Agent 5: Web Developer** | `@@dev` |

> ⚠️ **Rule:** Only Agent 0 (PM) approves files to be promoted from an agent's folder into `shared/approved/`. Agent 5 reads exclusively from `shared/approved/` to avoid building against unreviewed drafts.

**Verification & Quality Gate — @@pm Mandatory Rules:**

> These rules apply to ALL deliverables from ALL agents at ALL times.

| Rule | Detail |
|---|---|
| **No speculation** | Do not write, infer, or publish any data that has not been verified against a live source (real website, real Google search result, real government page). Mark all unverified data clearly as `[UNVERIFIED]`. |
| **Source citation required** | Every fact in a competitor matrix, keyword list, or FAQ must include a source: URL visited + date. No source = file is rejected. |
| **Verification gate before approval** | @@pm will not promote any file to `shared/approved/` unless it passes verification: the key facts have been confirmed against real, live sources. |
| **Broken URLs = blocked deliverable** | If a competitor list contains URLs that return 4xx/5xx errors, the file is sent back to @@marketing for correction before approval. |
| **Incremental saves required** | Long research tasks (competitor analysis, keyword research) must be saved to intermediate files per category. Do not accumulate all research into one large unsaved session — save after each category is complete. |

**Compute Cost Control — @@pm Mandatory Rules:**

> Every browser session, web search, and AI generation step has a cost. Waste is not acceptable.

| Rule | Detail |
|---|---|
| **One task per browser session** | Each browser subagent handles exactly one category or one search query family. Do not chain multiple unrelated searches in one session. |
| **Save immediately after each session** | Write results to disk the moment a browser session completes. If the session is interrupted, results already written are preserved. |
| **No redundant searches** | Before starting any search, check existing files in `agents/agent1-marketing/` and `CompetitionAnalysis/`. Do not re-research already-documented information. |
| **Incremental file pattern** | Research files follow the pattern: `search-[market]-[category].md` (e.g., `search-ottawa-landscaping.md`). Final consolidated files are produced only after all category files are complete. |
| **Screenshot before scroll** | In browser sessions, always take a screenshot before scrolling. This ensures partial data is captured even if the session drops mid-scroll. |
| **Report compute use** | @@pm includes a "Compute Used" line in each hourly progress entry: number of browser sessions, web fetches, and file writes consumed that hour. |

---

## Agent 0 — Project Manager (@@pm)

**Responsibilities:**
- Own the end-to-end project timeline and ensure all agents are aligned.
- Run daily asynchronous standups: each agent posts a brief summary of what they did, what's next, and any blockers.
- Send client (owner) a daily progress digest each evening; escalate decisions that require owner input.
- Maintain a master task tracker (e.g., Notion or GitHub Projects) visible to all agents.
- Define and enforce the Definition of Done (DoD) for each deliverable before handoff.
- Resolve cross-agent dependencies (e.g., SEO keywords must be finalized before Content Writing begins; Design tokens must be finalized before Development begins).

**Reporting Cadence:**
- **Day 1:** Progress report every **1 hour** (high-frequency kickoff to surface blockers early)
- **Day 2–5:** Progress report every **3 hours**
- All reports logged to `progress.md` in the project root

**5-Day Sprint Timeline:**
| Day | Phase | Owners | Morning Goals (by noon) | End-of-Day Milestone |
|---|---|---|---|---|
| **Day 1** | Research & Strategy | Marketing Analyst + SEO Specialist | Top 10 competitor lists (Ottawa + Toronto) drafted; GA4 / GSC accounts created | 40 FAQ questions finalized; keyword strategy v1 complete; brand brief started |
| **Day 2** | Brand & Design | Designer (+ all agents review) | Color palette, typography, and logo concepts drafted | 2 homepage mockups delivered (Figma + Lovable); before/after slider layout defined |
| **Day 3** | Content Creation | Content Writer + SEO Specialist | Homepage, About, and all Services page copy written with keywords | All page copy complete; 5 priority blog/FAQ articles drafted |
| **Day 4** | Development | Web Developer | Next.js project scaffolded; all pages and routes implemented; forms wired | Staging URL live on Vercel; Lighthouse mobile ≥ 90; schema JSON-LD injected |
| **Day 5** | QA, SEO & Launch | All Agents | GSC verified, sitemap submitted, GA4 events validated in DebugView | Site live on `landscapewithstyle.ca` via Cloudflare + Vercel; launch checklist 100% |

---

## Agent 1 — Marketing Analyst (@@marketing)

**Responsibilities:**
- Conduct market research on the landscaping business in Ottawa and Toronto.
- Generate a ranked list of Top 10 competitors in each city (Ottawa & Toronto separately), including:
  - Primary service focus
  - Estimated review count and average rating
  - Notable strengths and weaknesses
  - Technology and UX observations
- Generate a list of the Top 40 questions people commonly ask about landscaping in Ottawa and Toronto (for FAQ page content and Google Business Profile Q&A).
- Identify market positioning gaps that landscapewithstyle.ca can own.

**Key Findings from Competitive Analysis (already completed):**

*Ottawa Market:*
- Less digitally saturated than Toronto — a clear opportunity for technical SEO dominance.
- Top competitors excel at niche domination (e.g., Best Green Hedges — hedges only), trust signals (Landscape Ontario logos), and year-round revenue via snow removal.
- Weaknesses: poor mobile UX, billing/admin failures leading to negative reviews, lack of educational content about frost-resistant materials and Zone 5b planting.

*Toronto Market:*
- Highly competitive and saturated. Top players invest in drone footage, 3D renderings, and Google Ads.
- Top competitors win on visual storytelling ("sell an outdoor lifestyle") and automated review collection via CRMs like Jobber or LMN.
- Weaknesses: heavy JavaScript causing poor Core Web Vitals scores, communication breakdown after deposits, and generic thin content with no local neighborhood specificity.

**Deliverables:**
- `competitor-matrix-ottawa.md` — full competitor breakdown
- `competitor-matrix-toronto.md` — full competitor breakdown
- `faq-master-list.md` — 40+ questions, tagged by city and service category
- `positioning-brief.md` — recommended market position and differentiators

**Additional Task — Competitor Image Collection:**
- While researching each competitor website, **download and save their project photos** to the shared local image library at `competitor-images/` in the project root.
- File naming convention: `[competitor-slug]_[sequence].jpg` (e.g., `me-contracting_01.jpg`)
- Categorise each image into the correct subfolder:
  - `competitor-images/hardscaping/interlock-driveways/`
  - `competitor-images/hardscaping/patios/`
  - `competitor-images/hardscaping/retaining-walls/`
  - `competitor-images/hardscaping/stone-steps/`
  - `competitor-images/lawn-care/`
  - `competitor-images/garden-design/native-plants/`
  - `competitor-images/garden-design/planting-beds/`
  - `competitor-images/water-features/ponds/`
  - `competitor-images/water-features/fountains/`
  - `competitor-images/decks-fences/decks/`
  - `competitor-images/decks-fences/fences/`
  - `competitor-images/snow-removal/`
  - `competitor-images/before-after/` ← highest priority; great for the slider
- Log every saved image in `competitor-images/_index.md` with: filename, category, source URL, competitor name, market (Ottawa/Toronto), and any notes.
- **Purpose:** Visual benchmarking for Agent 2 (@@designer); future reference for photography art direction. Do NOT use these images on the website.

**Incremental Search Protocol (MANDATORY — per @@pm cost control rules):**

All research must follow a **search-by-category, save-immediately** workflow. Never accumulate multiple search categories into one browser session.

```
Step 1 → Open browser → Search ONE keyword category → Save to ONE file → Close
Step 2 → Open browser → Search NEXT keyword category → Save to NEXT file → Close
...
Final → Open saved files → Consolidate into competitor-matrix-[market].md
```

File naming convention for intermediate search files:

| File | Keyword Used | Market |
|---|---|---|
| `search-ottawa-landscaping.md` | `landscaping company Ottawa` | Ottawa |
| `search-ottawa-interlock.md` | `interlock driveway Ottawa contractor` | Ottawa |
| `search-ottawa-snow.md` | `snow removal Ottawa residential` | Ottawa |
| `search-toronto-landscaping.md` | `landscaping company Toronto` | Toronto |
| `search-toronto-interlock.md` | `interlocking patio Toronto contractor` | Toronto |
| `search-toronto-decks.md` | `deck builder Toronto composite` | Toronto |

Each intermediate file must contain:
- Search query used, date, time
- Google Maps Local Pack results (top 3): name, URL, rating, review count
- Organic results (top 10): name + URL
- Screenshot timestamp reference
- Source: `[VERIFIED — Google Search, live, April X 2026]`

**Consolidation** into `competitor-matrix-[market].md` only happens after ALL category files for that market are complete.

**Browser Scrolling Rule:** When Google Maps is visible, **never scroll in the center** — use `Page Down` key or scroll at the far right edge of the viewport only.


---

## Agent 2 — Designer (@@designer)

**Responsibilities:**
- Develop a complete brand identity and visual design system for landscapewithstyle.ca.
- Design options must reflect a **premium, modern, nature-forward aesthetic** that feels significantly more elevated than competitor sites.

**Brand Identity Deliverables:**
- Color palette (primary, secondary, neutrals, and semantic colors like success/warning)
- Typography system (recommend pairing from Google Fonts — e.g., a serif display font for headings + clean sans-serif for body)
- Logo (horizontal and stacked variants, light and dark versions)
- Favicon and social sharing image (OG image template)
- Icon set (service icons for: Hardscaping, Lawn Care, Garden Design, Snow Removal, Water Features, etc.)
- Photography art direction guide (what types of shots to capture/commission)

**UI Design Deliverables:**
- Design 2 options on each of the following platforms: **Figma**, **Lovable**, and/or **Google Stitch**
- Each design option must include:
  - Homepage (hero, services overview, about teaser, testimonials, CTA)
  - Services page (individual service layout)
  - Gallery page (before/after slider layout — see below)
  - Contact / Quote Request page (multi-step form)
  - Blog / FAQ article page template

**Key UX Requirements:**
- **Before/After Slider Component:** Use a draggable image reveal slider (e.g., `img-comparison-slider` web component or a custom CSS/JS implementation) to showcase transformation projects. This is a high-conversion visual element.
- **Mobile-First:** All designs must be validated at 375px, 390px (iPhone), and 428px widths before being considered complete.
- **Large tap targets:** All interactive elements must be minimum 44×44px (WCAG 2.1 AA).
- **Click-to-Call:** Phone number must be `<a href="tel:+1...">` everywhere it appears — a common failure point in competitor sites.
- **Trust signal placement:** Landscape Ontario logo, BBB badge, and Google review star rating must appear above the fold on desktop and within the first scroll on mobile.

---

## Agent 3 — SEO Specialist (@@seo)

**Responsibilities:**
- Set up and validate all SEO tooling and tracking infrastructure.
- Produce a comprehensive keyword strategy for both Ottawa and Toronto markets.

**Tool Setup:**
- Google Analytics 4 (GA4) — configure with conversion events: `generate_lead`, `phone_call_click`, `form_submission`, `scroll_depth_75`
- Google Search Console (GSC) — verify domain, submit sitemap, monitor Core Web Vitals in CrUX report
- Google Business Profile (GBP) — optimize for both service areas; set up Q&A with top FAQs pre-populated
- Ahrefs or Semrush — for ongoing keyword tracking and backlink monitoring
- Google PageSpeed Insights / Lighthouse — establish a baseline score target: **≥90 on mobile Performance**

**Keyword Strategy:**
- Primary keywords (high intent, transactional):
  - `[service] Ottawa` / `[service] Toronto` — e.g., "interlock driveway installation Ottawa"
  - `[service] near me` — capture proximity-based mobile searches
  - `[brand material] installer` — e.g., "Techo-Bloc installer Ottawa", "Permacon stone Ottawa" (Ottawa-specific competitor gap)
  - Micro-neighborhood targeting for Toronto — e.g., "interlock driveway Bridle Path", "landscaping Oakville"
- Secondary keywords (informational, for blog/FAQ content):
  - "best time to plant in Zone 5b Ottawa"
  - "Ottawa interlock permit requirements"
  - "frost-heave resistant interlock"
  - "how to choose a landscaper Ottawa"
- Long-tail / voice search:
  - "how much does a patio cost in Ottawa 2026"
  - "do I need a permit for a deck in Toronto"

**Schema Markup Requirements (pass to Web Developer):**
- `LocalBusiness` schema with `serviceArea` array covering Ottawa postal codes and Toronto neighborhoods
- `FAQPage` schema on all FAQ content pages
- `Service` schema on each individual service page
- `Review` / `AggregateRating` schema where reviews are displayed
- `BreadcrumbList` schema on all inner pages
- `ImageObject` schema on portfolio gallery images (with copyright info)

**Deliverables:**
- `keyword-strategy.xlsx` — full keyword list with volume, difficulty, and target page mapping
- `schema-templates.json` — ready-to-embed JSON-LD blocks for the developer
- `gbp-optimization-checklist.md`

---

## Agent 4 — Content Writer (@@content)

**Responsibilities:**
- Write all website copy and blog/FAQ content, integrating the keywords provided by the SEO Specialist.
- All content must be written from the perspective of a trusted local expert — not generic marketing copy.

**Page Copy:**
- **Homepage:** Hero headline + subheadline, services overview blurbs (6–8 services), "Why Choose Us" section, about teaser, testimonial section intros, CTA sections
- **About Page:** Company story, team bios (if applicable), values section
- **Services Pages** (one per service):
  - Hardscaping (Interlock, Patios, Driveways, Retaining Walls)
  - Lawn Care & Maintenance
  - Garden Design & Planting
  - Snow Removal (Ottawa-specific lead capture before winter)
  - Water Features & Pond Installation
  - Decks & Fences
  - Commercial Landscaping (optional)
- **Contact / Quote Page:** Intro copy explaining the quoting process and what to expect

**Blog / FAQ Content (40+ topics):**
- Address the top 40 questions from Agent 1's research
- Each article: minimum 800 words, structured with H2/H3 headings, a clear conclusion, and a CTA ("Get a free quote")
- Include city-specific details (Ottawa Zone 5b, permit requirements, seasonal timing)
- Example priority articles:
  - "How Much Does an Interlock Driveway Cost in Ottawa in 2026?"
  - "Best Native Plants for Ottawa Gardens (Zone 5b Guide)"
  - "The Complete Guide to Techo-Bloc vs. Permacon for Ottawa Winters"
  - "When to Start Lawn Care in Toronto: A Month-by-Month Guide"
  - "How to Choose a Landscaping Company in Toronto (Without Getting Burned)"

**Content Standards:**
- Avoid generic stock phrases ("We are passionate about landscaping")
- Use specific local references (street/neighborhood names, material brands sold in Ottawa/Toronto)
- Each page must have a unique, keyword-optimized `<title>` tag and `<meta description>` — coordinate with SEO Specialist
- Tone: approachable expert — knowledgeable, warm, not corporate

---

## Agent 5 — Web Developer (@@dev)

**Responsibilities:**
- Build a fast, accessible, SEO-friendly website using the approved design from Agent 2.
- Act as the technical implementer for all SEO requirements from Agent 3.

### Tech Stack

| Layer | Technology | Rationale |
|---|---|---|
| Framework | **Next.js 15** (App Router) | Static generation for Core Web Vitals superiority; see Toronto analysis — competitors lose rankings due to heavy WordPress/JS |
| Styling | **Vanilla CSS** + CSS custom properties (design tokens) | Full control, no framework overhead |
| Deployment | **Vercel** | Zero-config Next.js deployment, edge network, preview URLs per PR |
| CDN / Security | **Cloudflare** (proxy in front of Vercel) | DDoS protection, caching, WAF, SSL |
| CMS | **Contentlayer** + MDX, or **Sanity.io** | Allow non-technical edits to blog posts and service pages |
| Forms | **Resend** (email) + custom API route | Handle quote request form submissions; no external form SaaS |
| Analytics | **Google Analytics 4** via `@next/third-parties` | Privacy-compliant, lazy-loaded — does not impact LCP |
| Image Optimization | **Next.js `<Image>`** component | Automatic WebP/AVIF, responsive `srcset`, lazy loading |
| Maps | **Google Maps Embed API** | Show service areas on contact page |

### Performance Requirements

- **Lighthouse Mobile Performance Score: ≥ 90** (non-negotiable — this is the primary competitive advantage over image-heavy competitor sites)
- **LCP (Largest Contentful Paint): < 2.5s** on mobile
- **CLS (Cumulative Layout Shift): < 0.1**
- **INP (Interaction to Next Paint): < 200ms**
- All images must be served in **WebP or AVIF** format via Next.js Image component
- Hero image must use `priority` prop (no lazy loading for above-the-fold content)
- No render-blocking third-party scripts; GA4 and any chat widgets must load after `onLoad`

### Site Architecture & URL Structure

```
/                              → Homepage
/services/                     → Services Overview
/services/interlock-ottawa/    → Individual service+city landing pages
/services/lawn-care-toronto/
/services/snow-removal-ottawa/ → (Ottawa-specific seasonal page)
/about/
/gallery/                      → Portfolio / before-after showcase
/blog/                         → Blog index
/blog/[slug]/                  → Individual blog/FAQ posts
/contact/                      → Quote request form
/privacy-policy/
/sitemap.xml                   → Auto-generated by Next.js
/robots.txt
```

> **Programmatic SEO:** Generate individual landing pages for each `[service]-[city/neighborhood]` combination using Next.js dynamic routes. This targets the micro-neighborhood keyword gap identified in the Toronto analysis (e.g., `/services/interlock-driveway-bridle-path`).

### SEO Technical Implementation

- **JSON-LD Schema:** Inject schema from `schema-templates.json` (provided by SEO Specialist) using `<Script type="application/ld+json">` in the `<head>` of each relevant page
- **`<head>` metadata:** Use Next.js `generateMetadata()` per page (unique `title`, `description`, `canonical`, `og:*`, `twitter:*` tags)
- **`sitemap.xml`:** Auto-generate using `next-sitemap` or Next.js built-in sitemap generation; include all static and dynamic pages
- **`robots.txt`:** Allow all crawlers; disallow `/api/` routes
- **Canonical tags:** Every page must have a self-referencing canonical to prevent duplicate content issues
- **Breadcrumbs:** Implement `<nav aria-label="breadcrumb">` on all inner pages, matching `BreadcrumbList` schema
- **Core Web Vitals monitoring:** Connect to GSC in production; run Lighthouse CI on every Vercel deployment via GitHub Actions

### Key UI Components (Technical Specs)

**Before/After Slider:**
- Use the `img-comparison-slider` web component (`npm install img-comparison-slider`) or a custom implementation with the CSS `clip-path` technique
- Must work with mouse drag AND touch swipe
- Lazy-load both images using `loading="lazy"` on the non-priority slider
- Include `aria-label` attributes for accessibility

**Multi-Step Quote Form:**
- Steps: (1) Service type → (2) City / Postal Code → (3) Budget range → (4) Contact info
- Use React state (no external form library required unless complexity warrants it)
- Budget range options (per Toronto analysis — used for lead qualification): `< $5,000` / `$5k–$15k` / `$15k–$30k` / `$30k–$60k` / `$60k+`
- On submit: POST to a Next.js API route → send via Resend to owner's email → show success state
- Client-side validation only (no full page reload); use `aria-invalid` and `aria-describedby` for error states

**Click-to-Call:**
- Every instance of the phone number must be wrapped in `<a href="tel:+1XXXXXXXXXX">` — this is a confirmed failure point on competitor sites
- Track `phone_call_click` event in GA4 on every click

**Google Business Profile Review Widget:**
- Embed aggregate rating and recent reviews above the fold
- Use structured data (`AggregateRating` schema) to expose star rating to Google

### Accessibility Requirements (WCAG 2.1 AA)
- Minimum contrast ratio: 4.5:1 for normal text, 3:1 for large text
- All images must have descriptive `alt` text (coordinate with Content Writer)
- Keyboard navigable — all interactive elements reachable via `Tab`, operable via `Enter`/`Space`
- Skip-to-content link as first focusable element on each page
- `lang="en"` on `<html>` (or `lang="fr"` for any French-language pages if bilingual support is added)

### Development Workflow
- **Repository:** GitHub (private repo)
- **Branching:** `main` (production) → `develop` → `feature/*` branches per feature
- **CI/CD:** Vercel automatically deploys `main` to production and `develop` to a preview URL
- **Lighthouse CI:** Run on every PR via GitHub Actions; PR fails if mobile Performance score drops below 85
- **Environment Variables:** Store API keys (GA4 Measurement ID, Resend API key, Google Maps API key) in Vercel environment variables — never commit to repo

### Hosting & Infrastructure

```
User → Cloudflare (proxy, WAF, caching) → Vercel Edge Network → Next.js App
```

- **Cloudflare:** Set up as proxy (orange cloud) for the `landscapewithstyle.ca` domain
  - Enable "Auto Minify" for JS/CSS/HTML
  - Set cache TTL for static assets to 1 year (`Cache-Control: public, max-age=31536000, immutable`)
  - Enable "Always Use HTTPS" and HSTS
  - Configure Page Rules to redirect `www` → apex domain (or vice versa, pick one and be consistent)
- **Vercel:** 
  - Add custom domain `landscapewithstyle.ca` via Vercel dashboard
  - Set `NEXT_PUBLIC_` environment variables for client-side config
  - Enable Vercel Analytics for Web Vitals field data (real user monitoring)

### Deliverables & Launch Checklist
- [ ] Staging URL live on Vercel preview (share with all agents for review)
- [ ] All pages passing Lighthouse ≥ 90 mobile Performance
- [ ] All Schema JSON-LD validated via Google's Rich Results Test
- [ ] GA4 events firing correctly (verify in DebugView)
- [ ] GSC domain property verified, sitemap submitted
- [ ] `robots.txt` allowing crawl of all public pages
- [ ] Contact form sending emails successfully
- [ ] Before/After slider working on iOS Safari and Android Chrome
- [ ] All phone numbers click-to-call verified on mobile
- [ ] 404 page and error.tsx implemented
- [ ] Privacy Policy page live (required for GA4 and any remarketing)
- [ ] Cloudflare proxy active, SSL/TLS set to "Full (Strict)"

---

## Competitive Differentiation Summary

Based on the Ottawa and Toronto competitive analysis, the following are the **primary opportunities** this site should exploit:

| Opportunity | Competitor Gap | Our Advantage |
|---|---|---|
| Core Web Vitals | Most competitors score poorly on mobile due to image-heavy WordPress sites | Next.js static generation + Next.js Image = superior Lighthouse score → higher ranking |
| Mobile UX | Many top-10 sites have desktop-designed layouts, small tap targets, non-clickable phone numbers | Mobile-first build, 44px tap targets, tel: links everywhere |
| Educational Content | Almost no competitor explains Zone 5b considerations, permit requirements, or material comparisons | Deep-dive blog/FAQ content establishes topical authority |
| Micro-neighborhood SEO | Most competitors target city-level only (e.g., "landscaping Toronto") | Programmatic pages for specific neighborhoods in GTA capture long-tail traffic |
| Niche material pages | No competitor has dedicated pages for "Techo-Bloc Ottawa" or "Permacon installer" | Distinct landing pages per material brand capture high-intent bottom-of-funnel searches |
| Admin/Communication | #1 complaint in reviews across both markets is poor communication post-deposit | Automated email/SMS updates via CRM integration (Jobber or LMN) to proactively reduce churn |
| Trust signals above fold | Trust badges (BBB, Landscape Ontario) often buried or missing | Prominent placement in header/hero; review widget above fold |
| Lead qualification | Most forms are single-step contact forms | Multi-step form with budget qualifier filters serious leads from tire-kickers |

---

## Future Considerations (Post-Launch)

- **Bilingual support (French/English):** Ottawa has a significant French-speaking population. A `/fr/` route with translated content could be a meaningful differentiator.
- **Online quoting tool:** A dynamic pricing estimator (e.g., "Enter your driveway dimensions → get a ballpark range") could significantly increase time-on-site and lead quality.
- **Client portal:** Log in to view project status, invoices, and photos — addresses the #1 review complaint about post-deposit communication drop-off.
- **Seasonal landing pages:** Dedicated "Snow Removal Ottawa 2026–2027" page published in August each year to capture early seasonal search intent.
- **Google Ads integration:** Once organic rankings build (3–6 months), layer in Smart Bidding campaigns for high-value commercial terms.
- **CRM integration:** Jobber or LMN for automated quote follow-ups, review request SMS after job completion, and recurring maintenance reminders — directly addressing the review-farming advantage that top Toronto competitors have.
- **Video content:** Drone footage of completed projects; embed on service pages with `loading="lazy"` via YouTube embed to avoid impacting LCP.

---

## Agent 6 — Sales Consultant (@@sales)

**Working Directory:** `agents/agent6-sales/`

**Responsibilities:**
- Develop pre-sales consultation scripts: initial inquiry → site visit → objection handling → closing
- Create residential and commercial quote templates
- Create an internal pricing guide (ranges per service category)
- Create company introduction and service menu for in-person sales

**Key Principles (based on competitor weakness analysis):**
- The #1 complaint in both Ottawa and Toronto markets is **poor communication after the deposit** — scripts must set clear expectations on timeline, milestones, and follow-up
- Build trust early by proactively offering insurance certificates and Landscape Ontario membership
- Use **value-based objection handling** — never race to the bottom on price; redirect to material quality, warranty, and long-term durability
- Multi-step quote form on the website (built by @@dev) pre-qualifies leads by budget range before they reach @@sales, filtering out low-budget tire-kickers

**Deliverables:**
| File | Description | Due |
|---|---|---|
| `consultation-scripts/01-initial-inquiry.md` | Phone + email first-contact scripts | Day 3 |
| `consultation-scripts/02-site-visit.md` | On-site consultation playbook | Day 3 |
| `consultation-scripts/03-objection-handling.md` | Responses to 8 common objections | Day 4 |
| `consultation-scripts/04-closing.md` | Closing script — asking for the business | Day 4 |
| `quote-templates/quote-residential.md` | Residential project quote template | Day 4 |
| `quote-templates/quote-commercial.md` | Commercial project quote template | Day 4 |
| `quote-templates/pricing-guide.md` | Internal price ranges per service | Day 4 |
| `sales-materials/company-intro.md` | 1-page company introduction (leave-behind) | Day 5 |
| `sales-materials/service-menu.md` | Service menu with pricing tiers | Day 5 |

**Cross-Agent Dependencies:**
- Reads `@@marketing`'s `positioning-brief.md` and `faq-master-list.md` to align scripts with brand voice and common customer questions
- Reads competitor matrices to build specific objection responses (e.g., "I got a cheaper quote")
- Reads `@@content`'s page copy for consistent messaging tone
- Finalized sales materials are copied to `shared/approved/sales/` by @@pm for future use