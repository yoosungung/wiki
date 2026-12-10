---
id: inbox-ta-factory-didim-zone-missing
agent: ta
ticket_id: 95d7c24c-b078-4419-9b4c-8c901756c8ae
updated: 2026-12-10
status: inbox
sources:
  - ticket:95d7c24c-b078-4419-9b4c-8c901756c8ae
  - https://github.com/yoosungung/sw-factory/actions/runs/48537394983
  - wiki/Engineering/Infrastructure-and-DevOps/Factory-Workers-Single-Env-CD.md
---

# Factory Deploy: didim.app zone not in CF account

- After restoring live D1 `database_id`, `d1 migrations apply --remote` succeeds.
- `wrangler deploy` with route/custom_domain `factory.didim.app` fails: **Could not find zone for factory.didim.app** (token account candydate).
- Unblock: put `didim.app` zone (proxied) on the Deploy Cloudflare account, or point `CLOUDFLARE_*` secrets at the account that already owns that zone; then re-run `deploy.yml` on main.
- `/api/health` on the old Worker may still 200 until a successful redeploy.
