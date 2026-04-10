# Shared Folder

This folder is the **cross-agent handoff zone**. All agents can read from here.  
Only approved, finalized files go here — do not commit drafts.

## Folder Structure
```
shared/
├── README.md
├── approved/
│   ├── brand-kit/
│   │   ├── colors.md          ← Finalized color tokens (from Agent 2)
│   │   ├── typography.md      ← Finalized type scale (from Agent 2)
│   │   └── assets/            ← Logo files, favicon, OG image, icons (from Agent 2)
│   ├── schema/
│   │   ├── local-business.json
│   │   ├── faq-page.json
│   │   ├── service.json
│   │   └── breadcrumb.json    ← Finalized JSON-LD templates (from Agent 3)
│   ├── content/
│   │   ├── pages/             ← Approved page copy MDX files (from Agent 4)
│   │   └── blog/              ← Approved blog/FAQ articles (from Agent 4)
│   └── meta-tags.md           ← Approved title + meta descriptions (Agents 3 + 4)
└── drafts/                    ← (Optional) Cross-agent WIP files — clearly marked DRAFT
```

## Rules
1. **Only Agent 0 (PM) approves files to move from drafts → approved/**.
2. Files in `approved/` are treated as source of truth by the developer (Agent 5).
3. Never overwrite an approved file without flagging Agent 0 first.
4. Use `drafts/` for cross-agent collaboration before approval.
