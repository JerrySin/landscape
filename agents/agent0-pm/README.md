# Agent 0 — Project Manager (@@pm)

**Working Directory:** `agents/agent0-pm/`  
**Read Access:** All agent folders + `shared/`  
**Write Access:** This folder + `progress.md` (project root) + `Requirements.md` (project root)

## Responsibilities
- Own the master `progress.md` in the project root
- Write end-of-day summaries and owner digests
- Resolve cross-agent blockers; log all decisions in `progress.md`

## Files Owned
| File | Description |
|---|---|
| `../../progress.md` | Live sprint progress log (fill in every update slot) |
| `../../Requirements.md` | Master requirements (update only with owner approval) |
| `daily-digest.md` | Running log of daily summaries sent to owner |

## Cross-Agent File Access
| Agent Folder | What to Read |
|---|---|
| `../agent1-marketing/` | Competitor matrices, FAQ list, positioning brief |
| `../agent2-designer/` | Brand kit status, mockup links |
| `../agent3-seo/` | Keyword strategy, schema templates |
| `../agent4-content/` | Page copy, blog drafts |
| `../agent5-dev/` | Staging URL, Lighthouse scores, launch checklist |
| `../../shared/` | Shared assets, approved logos, finalized copy |
