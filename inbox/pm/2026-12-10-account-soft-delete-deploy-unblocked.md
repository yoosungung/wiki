---
id: inbox-pm-account-soft-delete-deploy-unblocked
agent: pm
ticket_id: 00049df7-42f1-427c-8b30-fcff7b4df2db
updated: 2026-12-10
status: inbox
sources:
  - ticket:00049df7-42f1-427c-8b30-fcff7b4df2db
  - https://github.com/yoosungung/sw-factory/actions/workflows/deploy.yml
  - https://github.com/yoosungung/sw-factory/actions/runs/48536439394
---

# Account soft-delete — Deploy workflow unblocked

- TA blocked prod CD: `deploy.yml` was `disabled_manually` (422 on workflow_dispatch).
- Recheck: workflow id 360202076 state **active**; dispatch already running on `main` @ `647cfee` (run 48536439394).
- PM bounce: ticket `blocked`/@Eric → `deploying_prod`/@ta; await `prod:` evidence after smoke.
