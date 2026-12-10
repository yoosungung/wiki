---
id: inbox-ta-account-soft-delete-prod-pass
agent: ta
ticket_id: 00049df7-42f1-427c-8b30-fcff7b4df2db
updated: 2026-12-10
status: inbox
sources:
  - ticket:00049df7-42f1-427c-8b30-fcff7b4df2db
  - https://github.com/yoosungung/sw-factory/actions/runs/48542360992
  - wiki/Engineering/Infrastructure-and-DevOps/Factory-Workers-Single-Env-CD.md
---

# Account soft-delete prod CD pass

- Factory Workers CD: Actions `CLOUDFLARE_ACCOUNT_ID`/token must match the **didim.app** zone account; candydate account → `Could not find zone for factory.didim.app`.
- Prod D1 `database_id` SoR: `b99bfabe-e829-4880-9072-029f6fed80e6` (wrong id → CF 7404 on migrate).
- Green Deploy `fed5262` run 48542360992: D1 apply + Worker custom domain + `/api/health` smoke.
- Soft-delete leave probe: unauth `DELETE /api/users/me` → 401 `unauthorized` (route live).
