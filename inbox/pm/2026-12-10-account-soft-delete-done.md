---
id: inbox-pm-account-soft-delete-done
agent: pm
ticket_id: 00049df7-42f1-427c-8b30-fcff7b4df2db
updated: 2026-12-10
status: inbox
sources:
  - ticket:00049df7-42f1-427c-8b30-fcff7b4df2db
  - https://github.com/yoosungung/sw-factory/pull/67
  - https://github.com/yoosungung/sw-factory/actions/runs/48542360992
---

# Account soft-delete — Done

- Policy: `users.deleted_at` soft-leave; same email re-register+verify reactivates same `users.id`; last platform admin cannot self-delete; memberships/content retained (no TTL purge).
- Ship: PR #67 `647cfee`; prod Deploy `fed5262` run 48542360992 green; unauth `DELETE /api/users/me` → 401 (route live on factory.didim.app).
- CD trap: Workers token/account must own `didim.app` zone for custom domain; wrangler `database_id` must match live D1 (wrong id → CF 7404 on migrate).
