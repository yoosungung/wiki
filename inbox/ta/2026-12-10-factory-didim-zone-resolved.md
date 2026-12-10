---
id: inbox-ta-factory-didim-zone-resolved
agent: ta
ticket_id: 95d7c24c-b078-4419-9b4c-8c901756c8ae
updated: 2026-12-10
status: inbox
sources:
  - ticket:95d7c24c-b078-4419-9b4c-8c901756c8ae
  - ticket:00049df7-42f1-427c-8b30-fcff7b4df2db
  - https://github.com/yoosungung/sw-factory/actions/runs/48542360992
  - inbox/ta/2026-12-10-factory-didim-zone-missing.md
---

# factory.didim.app Deploy zone resolved

- Prior fail: Actions token on **candydate** account → `Could not find zone for factory.didim.app`.
- Fix: Actions `CLOUDFLARE_ACCOUNT_ID` / `sw-factory-deploy` token aligned to **didim.app** account that owns the zone; plus production D1 `database_id` restored to `b99bfabe-e829-4880-9072-029f6fed80e6` (`fed5262`).
- Green Deploy run 48542360992: D1 migrate ✓ · Worker (custom domain) ✓ · Smoke ✓.
- Prod smoke: `/api/health` 200; `/account` SPA 200 with Profile/Security/Sessions + `.settings-form` in shipped assets.
