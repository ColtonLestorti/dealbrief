# DealBrief
**Daily Intelligence Platform · Banking & Capital Advisory**

Built for SS&C Intralinks Account Executives. Helps AEs prepare for client conversations in under five minutes.

---

## Folder Structure

```
dealbrief/
├── index.html               # Single-page application shell
├── README.md
├── data/
│   ├── daily.json           # Updated daily — stories, opportunities, market data
│   ├── banks.json           # Bank profiles, news, deals, talking points
│   ├── deals.json           # All tracked deals
│   └── resources.json       # Battlecards, templates, playbooks
└── assets/
    ├── css/
    │   └── main.css          # Design system — tokens, components, layout
    └── js/
        ├── app.js            # Application controller — routing, nav, modals
        ├── today.js          # Today page renderer
        ├── pages.js          # Banks, Deals, Resources renderers
        ├── onboarding.js     # First-time setup flow
        └── utils.js          # Shared helpers
```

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

## Phase 1 Complete

- [x] Folder structure
- [x] Design system (CSS variables, typography, components)
- [x] Onboarding flow (3-step, localStorage)
- [x] Today page (ticker, stories, opportunities, market snapshot, talking point, archive)
- [x] Banks page (tabs, news, deals, talking points per bank)
- [x] Deals page (cards, search, filter by sector/stage/advisor)
- [x] Resources page (card grid)
- [x] Settings panel (edit selections, reset onboarding)
- [x] Outreach draft modal with copy-to-clipboard
- [x] Personalization (YOUR BANK badge, sorted by user's selections)
- [x] Mobile responsive

## Phase 2 — Next Steps

- [ ] Archive page with past daily.json files
- [ ] Tag filtering on Today stories
- [ ] Bookmark/save to localStorage
- [ ] Email digest format from JSON content
- [ ] Automation: GitHub Action to generate daily.json from intelligence prompt
