# DealBrief
**Daily Intelligence Platform · Banking & Capital Advisory**

Built for SS&C Intralinks Account Executives. Helps AEs prepare for client conversations in under five minutes.

---

## Folder Structure

```
dealbrief/
├── index.html               # Single-page application shell
├── README.md
├── .github/
│   └── workflows/
│       └── daily-brief.yml   # Scheduled daily content generation
├── scripts/
│   └── generate-brief.js     # Claude API brief generator (the Daily Intelligence Prompt)
├── docs/
│   └── AUTOMATION.md         # Setup guide for the automated pipeline
├── data/
│   ├── daily.json           # Updated daily — stories, opportunities, market data
│   ├── banks.json           # 28-bank coverage universe (bulge/boutique/middle market)
│   ├── deals.json           # All tracked deals
│   └── resources.json       # Battlecards, templates, playbooks
└── assets/
    ├── css/
    │   └── main.css          # Design system — tokens, components, layout
    └── js/
        ├── app.js            # Application controller — routing, nav, modals
        ├── today.js          # Today page + strict coverage filtering
        ├── pages.js          # Banks, Deals, Resources renderers
        ├── onboarding.js     # First-time setup (28 banks grouped by tier)
        └── utils.js          # Shared helpers
```

---

## How Personalization Works

During onboarding, the rep selects the banks they cover. Those selections drive what they see:

- **Top Stories** — strict filter: only the rep's banks, plus the 1–2 biggest market-wide
  headlines (Fed, regulatory). Everything else is hidden. A context line explains what's shown.
- **Today's Opportunities** — only the rep's banks. No exceptions.
- **Banks page** — only the rep's selected banks appear as tabs.
- Stories tied to a bank carry a `scope: "bank"` tag; macro/regulatory stories carry
  `scope: "market"` and are always eligible to surface.

Edge case handled: a rep covering banks with no news today still sees the market headlines
plus a clear "no bank-specific stories today" message.

---

## Updating Daily Content

To update the daily briefing, edit `data/daily.json`.

Key fields:
- `date` — ISO format, e.g. `"2025-06-20"`
- `edition` — increment by 1 each day
- `lens` — one sentence framing the day's theme
- `ticker` — market data items for the scrolling ticker
- `stories` — up to 5 items; first 3 expand by default
- `opportunities` — 2–3 actionable items tied to specific banks
- `market_snapshot` — indices, bank stocks, macro note
- `talking_point` — single conversation starter with copy button
- `archive` — links to past editions (most recent first)

---

## Hosting on GitHub Pages

1. Push this folder to a GitHub repository
2. Go to Settings → Pages → Source: main branch, root folder
3. Site will be live at `https://[username].github.io/[repo-name]`

---

## Status

**Phase 1 + filtering/automation upgrade — complete**

- [x] Folder structure
- [x] Design system (CSS variables, typography, components)
- [x] Onboarding flow — 28 banks grouped by tier (bulge / boutique / middle market)
- [x] Today page (ticker, stories, opportunities, market snapshot, talking point, archive)
- [x] **Strict coverage filtering** — Today shows only your banks + 1–2 market headlines
- [x] Banks page (tabs, news, deals, talking points per bank)
- [x] Deals page (cards, search, filter by sector/stage/advisor)
- [x] Resources page (card grid)
- [x] Settings panel (edit selections, reset onboarding)
- [x] Outreach draft modal with copy-to-clipboard
- [x] Mobile responsive
- [x] **Automated daily content** — GitHub Action + Claude API (see docs/AUTOMATION.md)

## Phase 2 — Next Steps

- [ ] Archive page that loads past daily.json files
- [ ] Per-bank news/deals populated for all 28 banks (currently 6 are richly seeded)
- [ ] Bookmark/save to localStorage
- [ ] Email digest format from JSON content
- [ ] Industry filtering (currently banks drive filtering; industries are captured but not yet applied)
