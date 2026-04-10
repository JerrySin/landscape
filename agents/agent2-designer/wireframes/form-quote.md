# Quote Request Form Wireframe
**Agent:** @@designer  
**Version:** 1.0  
**Date:** April 9, 2026  
**URL:** `https://landscapewithstyle.ca/en/get-a-quote`  
**Purpose:** Convert mid-funnel visitors (Persona 1 + 3) into qualified leads. The form must reduce anxiety, not add to it. Every field must have a clear reason for existing.

---

## Design Principles for This Form
1.  **No wall of fields.** Never more than 4 fields visible at once. Use a multi-step format.
2.  **Progress bar** at the top — tells the homeowner "you're almost done."
3.  **Reassurance copy** beside or below each step — counteract the #1 fear: "Will I get spammed?"
4.  **No asterisk-only required markers** — label them: "Required so we can reach you."

---

## Page Layout
**Layout:** Full page. Two-column on desktop (form left, sidebar right). Single column on mobile.

### Left: Form Area

#### Step Indicator
```
Step 1 of 3  ●──────○──────○
"Tell us about your project"
```

---

### Step 1 — Project Info

| Field | Type | Placeholder / Label | Required? | Note |
|---|---|---|---|---|
| Service needed | Multi-select tiles (not dropdown) | Interlock / Garden / Deck / Turf / Snow / Other | Yes | Visual icon tiles feel less clinical |
| Project location | Text input + City auto-complete | "Street & City (e.g., Kanata, Ottawa)" | Yes | Validates we serve this area |
| Approximate size | Radio button | Under 200 sqft / 200–500 sqft / 500 sqft+ / Not sure | No | Helps qualify lead tier |
| Project timing | Radio button | ASAP / This Spring / This Summer / Just Planning | No | Segments urgency |

**Step 1 CTA:** "Next: Your Property →" — `--color-primary` green button, full width

---

### Step 2 — Property Details

| Field | Type | Placeholder / Label | Required? | Note |
|---|---|---|---|---|
| Current surface | Radio tiles | Lawn / Asphalt / Old interlock / Bare dirt / Other | No | Helps estimate demolition |
| Slope / Grade | Radio | Flat / Slight slope / Steep slope / Not sure | No | Affects drainage planning |
| Notes / Vision | Textarea | "Describe your project (or share a photo link)" | No | Open field; shows we listen |
| Photo upload | File input (optional) | "Upload a photo (optional)" — max 10MB | No | Accept: jpg, png, heic |

**Step 2 CTA:** "Next: Your Contact Info →" — full width

---

### Step 3 — Contact Info

| Field | Type | Placeholder / Label | Required? | Note |
|---|---|---|---|---|
| Full name | Text | "Your name" | Yes | — |
| Phone | Tel | "Best phone number" | Yes | Primary contact — we call within 24hrs |
| Email | Email | "Email address" | Yes | For written quote delivery |
| Preferred contact method | Radio | Call / Text / Email | No | Respect their preference |
| How did you hear about us? | Select | Google / Instagram / Friend / Houzz / Other | No | Attribution tracking |

**Reassurance note below fields:**
> 🔒 "We never share your information. You'll hear from us within 24 hours — not a call centre."

**Step 3 CTA:** "Submit & Get My Free Estimate" — `--color-secondary` Cedar Amber, full width, large

---

### Right Sidebar (Desktop only)
**Layout:** Sticky sidebar, 320px wide. Stays visible as user scrolls through steps.

| Element | Detail |
|---|---|
| Heading | "Why Homeowners Choose Us" |
| Trust check 1 | ✓ Free, no-obligation site visit |
| Trust check 2 | ✓ Written 48-hour itemized quote |
| Trust check 3 | ✓ Milestone-based payment — never pay all upfront |
| Trust check 4 | ✓ WSIB insured + 5-year workmanship warranty |
| Review snippet | One 5-star Google review excerpt + name + neighbourhood |
| Badge row | Google Reviews logo · WSIB logo · Houzz logo |

---

## Success State (Post-Submit)
**Layout:** Replace form with a full-area success card.

| Element | Detail |
|---|---|
| Icon | Large green checkmark animation |
| Heading | "We've Received Your Request!" — Outfit 700 |
| Body | "Expect a call or text from us within 24 business hours to confirm your site visit details." |
| Next step hint | "In the meantime, browse our portfolio for design inspiration." |
| CTA | "View Our Portfolio →" — primary green button |

---

## Validation & Error States
- Inline validation on blur (not on submit-only).
- Error style: red border (`--color-error` `#C0392B`) + inline message below field.
- Error message example: "Please enter a valid Canadian phone number."
- All error messages written in plain English — no technical jargon.

---

## Mobile Considerations
- Steps rendered full-screen (one step at a time, no scrolling between steps).
- "Back" button top-left of each step.
- File upload replaced with "Take a Photo" trigger on iOS/Android.
- Sticky "Step X of 3" progress indicator at top, CTA button at bottom.
