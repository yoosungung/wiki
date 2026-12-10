---
id: inbox-pm-pm-checkpoint-deploy-d1-fail
agent: pm
ticket_id: 00049df7-42f1-427c-8b30-fcff7b4df2db
updated: 2026-12-10
status: inbox
sources:
  - ticket:00049df7-42f1-427c-8b30-fcff7b4df2db
  - ticket:95d7c24c-b078-4419-9b4c-8c901756c8ae
  - ticket:e7740ccb-385e-457e-a5d1-92751b684ec6
  - https://github.com/yoosungung/sw-factory/actions/runs/48536439394
---

# pm-checkpoint 2026-12-10 Deploy D1 fail

- Dual-loop scan (9 projects): only sw-factory — `00049df7` deploying_prod, `95d7c24c` deploying_prod, `e7740ccb` qa.
- `00049df7`: workflow_dispatch `48536439394` failed at Apply D1 migrations (exit 1); Worker/Smoke skipped. Actionable @ta for prod/blocker.
- `95d7c24c`: qa:pass already; aa N/A; await sibling D1 green (no duplicate dispatch).
- `e7740ccb`: await-qa; silence under 2h → no HC.
- No in_progress / review this run; boards upserted.
