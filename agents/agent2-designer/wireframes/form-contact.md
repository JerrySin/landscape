# Contact Form Wireframe
**Agent:** @@designer  
**Version:** 1.0  
**Date:** April 9, 2026  
**URL:** `https://landscapewithstyle.ca/en/contact`  
**Purpose:** A lightweight contact point for general enquiries, partnership requests, and returning clients. Distinct from the quote form — simpler, faster, lower commitment.

---

## When to Use Contact vs. Quote Form
| Scenario | Form to Use |
|---|---|
| "I want a price for my new patio" | → **Quote Form** (`/en/get-a-quote`) |
| "I have a question before I book" | → **Contact Form** (this page) |
| "I'm a supplier / media / partnership" | → **Contact Form** |
| "I'm a returning client with a followup" | → **Contact Form** |

The Contact page CTA should always offer both paths:
> "Ready for pricing? **Get a Free Estimate →**"  
> "Just have a question? Use the form below."

---

## Page Layout
**Layout:** Two-column on desktop. Left: form. Right: contact details card + map. Single column on mobile.

---

## Left: Contact Form

### All fields (single-step — no pagination needed)

| Field | Type | Placeholder / Label | Required? |
|---|---|---|---|
| Full name | Text | "Your name" | Yes |
| Email | Email | "Your email address" | Yes |
| Phone | Tel | "Phone number (optional)" | No |
| Subject / Reason | Select dropdown | "What's this about?" | Yes |
| Message | Textarea (6 rows) | "Your message…" | Yes |

**Subject dropdown options:**
- General question about a service
- Question about an existing project
- Partnership / Supplier inquiry
- Media / Press inquiry
- Other

**Reassurance note below form:**
> 🔒 "We respond to all messages within 1 business day. Your information is never shared."

**Submit CTA:** "Send Message" — `--color-primary` Forest Slate green button, full width

---

## Right: Contact Details Card
**Layout:** Rounded card, `--color-surface` gray background.

| Element | Detail |
|---|---|
| Heading | "Reach Us Directly" |
| Phone | Click-to-call link, listed prominently |
| Email | `info@landscapewithstyle.ca` — mailto link |
| Hours | Mon–Fri: 8:00am – 6:00pm · Sat: 9:00am – 3:00pm |
| Locations | Ottawa Office + Toronto Office (two addresses) |
| Language note | "Nous parlons également français." (We also speak French) — `--text-sm` italic |
| Google Maps embed | Interactive embed, Ottawa location default |

---

## Success State (Post-Submit)
| Element | Detail |
|---|---|
| Icon | Envelope animation (send) in `--color-primary` green |
| Heading | "Message Sent!" |
| Body | "Thank you for reaching out. We'll reply within 1 business day." |
| Soft CTA | "While you wait, explore our recent projects →" |

---

## Error & Validation States
- Same pattern as `form-quote.md`: inline, on-blur, plain English.
- Textarea minimum: 10 characters. Message: "Please tell us a bit more so we can help you."

---

## Mobile Considerations
- Map collapses to a static image with "Open in Google Maps" link on mobile.
- Click-to-call phone number is a large, thumb-friendly tap target (min 48px height).
- Contact details card stacks below the form on mobile.

---

## Page-Level Meta
| Element | Value |
|---|---|
| **Title Tag** | `Contact Us — Landscape with Style Ottawa & Toronto` |
| **Meta Description** | "Questions about our landscaping services? Contact our Ottawa or Toronto team. We respond within 1 business day." |
| **Schema** | `ContactPage` type + `LocalBusiness` nested |
