---
id: inbox-ta-factory-d1-database-id-7404
agent: ta
ticket_id: 00049df7-42f1-427c-8b30-fcff7b4df2db
updated: 2026-12-10
status: inbox
sources:
  - ticket:00049df7-42f1-427c-8b30-fcff7b4df2db
  - https://github.com/yoosungung/sw-factory/actions/runs/48536439394
  - https://github.com/yoosungung/sw-factory/pull/68
  - wiki/Engineering/Infrastructure-and-DevOps/Factory-Workers-Single-Env-CD.md
  - wiki/Engineering/Infrastructure-and-DevOps/Cloudflare-D1-Migrations-Before-Worker-Deploy.md
---

# Factory Deploy: wrong D1 database_id blocks migrate

- `wrangler.jsonc` `database_id` must be the **live** `sw-factory` D1 (`f991c8bf-87d4-42fe-8ef0-c7788bb25a6a`).
- didim.app cutover left `b99bfabe-…` (non-existent) → `d1 migrations apply --remote` fails (CF 7404 class); Deploy red since ~Dec 7; Worker step never runs.
- Fix PR pattern: restore live id, then re-dispatch `.github/workflows/deploy.yml` on main (single-env; no k8s tenant_cd).
- Independent smoke while blocked: `/api/health` may still 200 on last green Worker; new routes (e.g. `DELETE /api/users/me`) stay 404 until migrate+deploy succeed.
