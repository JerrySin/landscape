# Homepage Wireframe Spec
**Agent:** @@designer  
**Version:** 1.0  
**Date:** April 9, 2026  
**Reference files:** `design-system.md`, `positioning-brief.md`, `faq-answers.md`  
**Target URL:** `https://landscapewithstyle.ca/en`

---

## Section 1 — Navigation Bar (Sticky)
**Layout:** Full-width sticky header, 72px height on desktop / 60px on mobile.

| Element | Detail |
|---|---|
| Logo | Left-aligned. Text logo "Landscape with Style" in Outfit 700, `--color-primary` green. |
| Primary Nav Links | Services (dropdown) · Portfolio · About · FAQ · Pricing · Contact |
| Language Toggle | `EN` / `FR` — top-right corner, small, `--text-sm` Inter |
| CTA Button | "Get a Free Estimate" → `--color-primary` green bg, white text, border-radius 4px |
| Mobile | Hamburger menu. CTA remains visible as a fixed pill at screen bottom. |

---

## Section 2 — Hero (Full Bleed)
**Layout:** Full viewport height (100vh) on desktop. Background: full-bleed high-res photo of a completed Ottawa interlock patio + garden at golden hour. Dark overlay at 40% opacity.

| Element | Detail |
|---|---|
| Pre-heading | "Serving Ottawa & Toronto" — `--text-sm`, Cedar Amber `--color-secondary`, uppercase letter-spacing |
| H1 Headline | "Your Backyard, Designed and Built — From First Call to Final Stone." — Outfit 800, white, `--text-hero` |
| Sub-copy | "Premium interlock, garden design, and composite decks. Ottawa winters-tested, built to last 30 years." — Inter 400, white 85% opacity |
| Primary CTA | "Book a Free Consultation" — `--color-secondary` Cedar Amber button, large padding |
| Secondary CTA | "View Our Work ↓" — white ghost button |
| Trust Bar (below CTAs) | Three inline badges: `★ 5.0 Google Reviews` · `✓ Fully Insured & WSIB` · `📍 Ottawa & Toronto` |

---

## Section 3 — Social Proof Strip (Light Gray Background)
**Layout:** Single row, centered, `--color-surface` background. 80px vertical padding.

| Element | Detail |
|---|---|
| Headline | "Trusted by Ottawa & Toronto Homeowners" — Outfit 700 `--text-3xl` |
| Review Count | Large number: "200+ Projects Completed" + "5.0★ Average Rating" |
| Logo row | Google Reviews badge, Houzz badge, WSIB certified |

---

## Section 4 — Services Grid
**Layout:** 2-column on desktop, 1-column on mobile. Each card has a hover lift effect (`transform: translateY(-4px)`).

| Service Card | Image | CTA |
|---|---|---|
| Interlock & Patios | Techo-Bloc herringbone patio | "Learn More →" |
| Garden Design | Native plant garden in bloom | "Learn More →" |
| Composite Decks | Cedar + composite deck with pergola | "Learn More →" |
| Artificial Turf | Pet-friendly turf with cedar border | "Learn More →" |
| Retaining Walls | Interlock retaining wall with steps | "Learn More →" |
| Snow Removal (Ottawa) | Cleared residential driveway | "Get a Quote →" |

**Card anatomy:**
- Full-bleed image (aspect-ratio 4:3)
- Title: Outfit 700 `--text-2xl`
- 1-line description: Inter 400 `--text-base`
- Text link CTA in `--color-primary`

---

## Section 5 — Before & After Slider
**Layout:** Full-width, `--color-neutral-dark` background for contrast. Desktop: 1200px max-width container.

| Element | Detail |
|---|---|
| Heading | "The Transformation You've Been Imagining" — white Outfit 700 |
| Sub-copy | "Here's what our clients started with — and what we delivered." |
| Slider 1 | Overgrown/cracked driveway → Finished herringbone interlock |
| Slider 2 | Dirt patch backyard → Completed patio + garden |
| Slider control | Draggable centre bar. Label: "BEFORE" left, "AFTER" right |

---

## Section 6 — "Our Process" Timeline
**Layout:** Horizontal timeline on desktop (5 steps), vertical accordion on mobile.

| Step | Icon | Title | Body |
|---|---|---|---|
| 1 | 📞 | Free Consultation | We visit your property and assess soil, drainage, and access. No charge. |
| 2 | 🎨 | 3D Design Rendering | You see the exact finished result before a single stone is moved. |
| 3 | 📋 | Transparent Quote | Itemized quote within 48 hours. Every line explained. |
| 4 | 🏗️ | Expert Installation | WSIB-insured crew. Daily progress updates via text. |
| 5 | ✅ | Final Walkthrough | We don't leave until you're 100% satisfied. Written warranty included. |

---

## Section 7 — FAQ Accordion (Top 5 Questions)
**Layout:** White background. Collapsible accordions. Max-width 780px, centered.

Questions sourced from `faq-answers.md` (highest-conversion categories: C — Costs, G — Trust):
1. "Why is the quote I got so much higher than I expected?"
2. "How do I know I won't get ripped off once I pay the deposit?"
3. "Does everyone's interlock heave after one winter?"
4. "Will landscaping add value to my home?"
5. "How long does a project take from start to finish?"

**Bottom CTA:** "Read All 75 FAQs →" link to `/en/faq`

---

## Section 8 — Photo Gallery / Portfolio Strip
**Layout:** Horizontal scrollable gallery on mobile. Masonry 3-col grid on desktop.

- 9 project photos minimum
- Each photo: hover reveals project name + location tag (e.g., "Kanata, Ottawa")
- CTA below: "View Full Portfolio →"

---

## Section 9 — Final CTA Banner
**Layout:** Full-width `--color-primary` (Forest Slate) dark green background.

| Element | Detail |
|---|---|
| Headline | "Ready to Transform Your Outdoor Space?" — Outfit 800, white, `--text-5xl` |
| Sub-copy | "Free site visit. No-obligation quote. Ottawa & Toronto." |
| CTA Button | "Book Your Free Consultation" — Cedar Amber `--color-secondary` button, large |
| Secondary | Phone number link for mobile tap-to-call |

---

## Section 10 — Footer
**Layout:** 4-column on desktop, stacked on mobile. `--color-neutral-dark` background.

| Column | Content |
|---|---|
| Brand | Logo, 1-line brand statement, social icons (Instagram, Houzz) |
| Services | Links: Interlock · Garden Design · Decks · Snow Removal · Turf |
| Locations | Ottawa · Toronto · and surrounding cities |
| Contact | Phone · Email · Business hours · Google Maps embed |
| Bottom strip | © 2026 Landscape with Style · Privacy Policy · `EN` / `FR` toggle |
