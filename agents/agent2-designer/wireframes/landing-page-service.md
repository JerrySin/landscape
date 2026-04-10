# Paid Landing Page Wireframe — Interlock Ottawa
**Agent:** @@designer  
**Version:** 2.0 — Converted to Dedicated Paid Landing Page (no-nav, single CTA)  
**Date:** April 9, 2026  
**Target URL:** `https://landscapewithstyle.ca/lp/interlock-ottawa`  
**Traffic source:** Google Ads (Primary) · Google LSA (Secondary)  
**Persona:** Persona 3 — "The Ottawa Upgrade Homeowner"  
**SEO counterpart:** `/en/ottawa/interlock` (separate page, full nav, content-rich)

> **Design rule:** This page has ONE goal — get the visitor to fill out the quote form. Remove everything that competes with that goal.

---

## ❌ What This Page Does NOT Have
- No top navigation bar
- No footer navigation links
- No blog links / "Learn More" links to other pages
- No social media icons (exit points)
- No before/after sliders (distraction)
- No FAQ accordion (sends user into research mode, not action mode)

## ✅ What This Page DOES Have
- Logo only (not clickable — no home link)
- Phone number (click-to-call) — top right
- Single conversion action: **"Get a Free Estimate"** form
- Trust signals woven around the form, not replacing it

---

## Page Layout
**Max-width:** 1100px centered. Two-column on desktop (Left: copy + trust · Right: form). Single column on mobile.

---

## Section 1 — Minimal Header
**Height:** 64px. No sticky behaviour. Background: white with 1px bottom border.

| Element | Detail |
|---|---|
| Logo (left) | Wordmark only. `--color-primary`. NOT a link. |
| Phone (right) | "☎ Call Now: (613) XXX-XXXX" — `--color-secondary` Cedar Amber, tap-to-call on mobile |

---

## Section 2 — Hero Copy (Left Column)
**Layout:** Left column (55% width on desktop).

| Element | Detail |
|---|---|
| Pre-heading badge | "Ottawa's Interlock Specialists" — `--color-secondary`, uppercase `--text-sm` |
| H1 | "Get Your Free Interlock Estimate — No Pressure, No Obligation." — Outfit 800, `--text-5xl` |
| Sub-copy | "We serve Kanata, Barrhaven, Orleans, Manotick, and the Glebe. Our HPB base system is built specifically for Ottawa winters. No heaving. Guaranteed." |
| Hero image | Full-bleed before/after split image (static, not slider). Shows cracked driveway LEFT, finished herringbone RIGHT. Caption: "Real Ottawa project — Kanata, 2025." |

### Trust Signals Block (below hero copy)
Four inline checkmarks — keep concise:
- ✓ Free, no-obligation site visit
- ✓ Written quote within 48 hours
- ✓ Milestone payments — never pay all upfront
- ✓ WSIB insured · 5-year workmanship warranty

### Social proof — single review (below trust signals)
> ★★★★★ *"They transformed our crumbling asphalt into a stunning herringbone driveway. The base they put in is bulletproof — this is the second winter and not a single stone has moved."*  
> — **Michael T., Kanata**

---

## Section 3 — Quote Form (Right Column)
**Layout:** Right column (45% width). Sticky on desktop (stays in view as user scrolls left column). White card with `box-shadow`. Border-radius: 8px.

**Form header:**
> ### Get Your Free Estimate
> "Tell us about your project. We'll contact you within 24 hours."

### Form Fields (single screen — no multi-step on landing page)

| Field | Type | Label | Required? |
|---|---|---|---|
| Full name | Text | "Your name" | Yes |
| Phone | Tel | "Best phone number" | Yes |
| Email | Email | "Email address" | Yes |
| Service needed | Select | Driveway / Patio / Walkway / Steps / Not sure | Yes |
| Approximate size | Radio | Under 300 sqft / 300–600 sqft / 600 sqft+ / Not sure | No |
| Project timing | Radio | ASAP / Spring 2026 / Summer 2026 / Just exploring | No |
| Notes | Textarea (3 rows) | "Anything else we should know? (optional)" | No |

**Submit CTA:** Full-width button, `--color-secondary` Cedar Amber  
Label: **"Get My Free Estimate →"**  
Sub-label below button: `🔒 Your info is never shared. No spam.`

---

## Section 4 — Why Us (Narrow strip, below hero + form)
**Layout:** Full-width. 3-column icon grid. `--color-surface` gray background.

| Icon | Title | Body |
|---|---|---|
| 🏗️ | Engineered for Ottawa Winters | HPB bedding + proper grading = zero heave. We explain every step. |
| 📋 | Transparent, Itemized Quotes | You see every line — excavation, disposal, base, material, labour. No surprises. |
| 💬 | Your PM Texts You Daily | Progress photos and daily updates so you're never left wondering. |

---

## Section 5 — Project Gallery (3 photos only)
**Layout:** 3 equal-width photos. No hover effects. No captions except neighbourhood tag.  
Caption style: "Kanata · Completed Spring 2025"

*Purpose: Visual proof, not a portfolio. Keep it tight.*

---

## Section 6 — Final CTA Strip
**Layout:** Full-width. `--color-primary` dark green background.

| Element | Detail |
|---|---|
| Headline | "Ready to get started?" — Outfit 700, white |
| CTA | "Get My Free Estimate →" — Cedar Amber button (repeat of form above, scrolls to form anchor `#quote-form`) |
| Phone | "Or call: (613) XXX-XXXX" — white, tap-to-call |

---

## Section 7 — Minimal Footer
**Height:** 48px. Dark background. White `--text-xs` text only.

`© 2026 Landscape with Style · Privacy Policy · Not sure? Call us: (613) XXX-XXXX`

No service links. No nav. No social icons.

---

## Tracking & Analytics
| Item | Value |
|---|---|
| GA4 Conversion Event | `generate_lead` fired on form submit |
| UTM Parameters | `?utm_source=google&utm_medium=cpc&utm_campaign=interlock-ott&utm_content=lp-v1` |
| Google Ads "Thank You" redirect | `/lp/interlock-ottawa/thank-you` — separate page for conversion tracking |
| Call tracking | Dynamic number insertion (DNI) via CallRail or similar |
