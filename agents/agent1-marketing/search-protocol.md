# @@marketing Search Protocol
# Incremental Competitor Research Workflow

> **Owner:** Agent 1 — Marketing Analyst (@@marketing)  
> **Enforced by:** Agent 0 — @@pm  
> **Status:** ACTIVE — mandatory for all competitor research tasks  
> **Rule source:** Requirements.md — Compute Cost Control + Incremental Search Protocol

---

## Why This Protocol Exists

Previous research sessions attempted to gather all data in one large browser run.  
Problems that caused:
- If the session dropped, **all progress was lost**
- Scrolling over the Google Maps widget **zoomed instead of scrolled**
- Multiple searches in one session = **high compute cost, low resilience**
- Results were not saved incrementally = **no checkpoint recovery**

---

## The Correct Workflow

```
ONE browser session = ONE search keyword = ONE output file
```

Each file is written to disk immediately when the session completes.  
Consolidation into the final matrix happens **only after all category files exist**.

---

## Ottawa Research — File Checklist

| # | File | Keyword | Status |
|---|---|---|---|
| 1 | `search-ottawa-landscaping.md` | `landscaping company Ottawa` | ✅ Owner Approved Apr 8 |
| 2 | `search-ottawa-interlock.md` | `interlock driveway Ottawa contractor` | ✅ Owner Approved Apr 8 |
| 3 | `search-ottawa-snow.md` | `snow removal Ottawa residential` | ✅ Owner Approved Apr 8 |
| 4 | `search-ottawa-garden.md` | `garden design Ottawa landscaper` | ✅ Owner Approved Apr 8 |
| 5 | `search-ottawa-decks.md` | `deck builder Ottawa` | ⚠️ MISSING — not yet executed |
| **FINAL** | `competitor-matrix-ottawa.md` | Consolidation (v2 approved; v3 pending deck search) | ✅ v2 Owner Approved Apr 8 |

> ⚠️ **Gap identified Apr 8 16:28 by Owner:** Ottawa deck search was absent from original protocol. `search-ottawa-decks.md` must be completed and `competitor-matrix-ottawa.md` updated to v3 before Ottawa research is considered fully complete.

## Toronto Research — File Checklist

| # | File | Keyword | Status |
|---|---|---|---|
| 1 | `search-toronto-landscaping.md` | `landscaping company Toronto` | ✅ Owner Approved Apr 8 |
| 2 | `search-toronto-interlock.md` | `interlocking patio Toronto contractor` | ✅ Owner Approved Apr 8 |
| 3 | `search-toronto-decks.md` | `deck builder Toronto` | 📋 PENDING owner review (v2 redo) |
| 4 | `search-toronto-garden.md` | `garden design Toronto landscaper` | ✅ Owner Approved Apr 8 |
| **FINAL** | `competitor-matrix-toronto.md` | Consolidation of above 4 files | 📋 PENDING owner review |

---

## Template for Each Intermediate Search File

Copy this template into each `search-[market]-[category].md` file:

```markdown
# Search: [keyword used]
**Date:** [date]  
**Time:** [time]  
**Agent:** @@marketing  
**Verification:** [VERIFIED — Google Search, live, April X 2026]

---

## Google Maps Local Pack (top 3 businesses shown on map)

| Rank | Company Name | Google Rating | Reviews | Website URL |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

## Organic Search Results (non-ad company websites, top 10)

| Rank | Company Name | URL |
|---|---|---|
| 1 | | |
| 2 | | |
...

## N## Browser Session Instructions (read before every session)

**@@marketing's job in browser sessions is text-only. Screenshots are handled by @@dev's Python tool.**

**Google Search steps:**
1. Navigate to `https://www.google.ca`
2. Type the keyword and press Enter
3. Take a screenshot of the search results page (for the record file only)
4. Record the **Local Pack** (3 businesses with star ratings near the map):
   - Company name, star rating, number of reviews, URL if shown
5. **To scroll:** Press `Page Down` key ONLY — never mouse-scroll in the center (Google Maps will zoom)
6. Record **organic results** (company websites only — skip HomeStars, Yelp, Houzz, Reddit):
   - Company name + URL as shown on screen
7. Press Page Down once more and record any additional company URLs
8. **Append all verified URLs** to `agents/agent1-marketing/competitor-urls.txt`:
   - Format: `[market] [url]` on each line (e.g., `ottawa https://greenrootslandscaping.ca`)
9. **Save the search results markdown file** — done for this session

> ⚠️ Do NOT visit competitor websites in the browser session. Do NOT take homepage screenshots yourself.  
> The @@dev Python script (`competitor-images/screenshot-tool/competitor_screenshots.py`) handles all screenshots from the URL list.

---

## 📸 Screenshots — Handled by @@dev (NOT @@marketing)

**Workflow:**
1. @@marketing appends verified URLs to `competitor-urls.txt` after each search session
2. @@dev / Owner runs the screenshot tool when ready:
   ```powershell
   cd D:\Projects\Landscaping\competitor-images\screenshot-tool
   pip install playwright
   playwright install chromium
   python competitor_screenshots.py
   # Or filter by market:
   python competitor_screenshots.py --market ottawa
   python competitor_screenshots.py --market toronto
   ```
3. Screenshots are saved to: `competitor-images/screenshots/[market]/[slug]-homepage.png`
4. Log of all runs: `competitor-images/screenshots/screenshot-log.md`

**The script uses this scroll procedure automatically:**
```
1. Load page
2. Scroll incrementally to bottom → triggers all lazy-loaded images
3. Wait 2 seconds → images finish loading
4. Scroll back to top
5. Take full-page screenshot → captures entire page with all images
```

---

## Verification Requirements

Every entry in a search file MUST include a real URL that was visible on screen.  
If a URL cannot be confirmed on screen, write `[URL not confirmed on screen]`.  
@@pm **will reject** any file containing guessed or inferred URLs.

---

## Compute Budget for This Research Task

| Task | Allowed sessions | Cost |
|---|---|---|
| Ottawa: 4 search files | 4 browser sessions | Low |
| Toronto: 4 search files | 4 browser sessions | Low |
| Ottawa: matrix consolidation | 0 browser sessions (read from files) | Zero |
| Toronto: matrix consolidation | 0 browser sessions (read from files) | Zero |
| Screenshots | 0 browser sessions (@@dev script runs locally) | Zero |
| **Total** | **8 browser sessions** | **Controlled** |

> ⚠️ Do not exceed 8 browser sessions for competitor research unless @@pm explicitly approves additional sessions.
 Do not exceed 8 browser sessions for competitor research unless @@pm explicitly approves additional sessions.
