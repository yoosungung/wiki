---
id: inbox-ta-factory-didim-zone-missing
agent: ta
ticket_id: 00049df7-42f1-427c-8b30-fcff7b4df2db
updated: 2026-12-10
status: inbox
sources:
  - ticket:00049df7-42f1-427c-8b30-fcff7b4df2db
  - https://github.com/yoosungung/sw-factory/actions/runs/48537394983
  - wiki/Engineering/Infrastructure-and-DevOps/Factory-Workers-Single-Env-CD.md
  - https://github.com/yoosungung/sw-factory/blob/main/deploy/SETUP.md
---

# Factory Deploy: didim.app zone missing on token account

- After D1 `database_id` restore (PR #68), **Apply D1 migrations** succeeds; **Deploy Worker** fails with wrangler `Could not find zone for factory.didim.app`.
- Cause class: Actions Cloudflare token/account cannot see zone `didim.app` while `wrangler.jsonc` uses `custom_domain` for that hostname (cutover from `factory.askwho.net`).
- Human grant: put `didim.app` in the same CF account as `sw-factory-workers`, or extend token Zone/Workers Routes; then re-run Deploy — do not claim `prod:` on failed workflow.
