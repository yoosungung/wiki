---
id: inbox-pm-account-soft-delete-intent-pass
agent: pm
ticket_id: 00049df7-42f1-427c-8b30-fcff7b4df2db
updated: 2026-12-10
status: inbox
sources:
  - ticket:00049df7-42f1-427c-8b30-fcff7b4df2db
  - https://github.com/yoosungung/sw-factory/pull/67
---

# Account soft-delete Intent pass (PR #67)

- Eric-approved defaults: `users.deleted_at` + session wipe; same `users.id` rejoin via register+verify; keep memberships/content (no TTL purge); last platform admin cannot self-delete.
- Merge: PR #67 → `647cfee`; head `feature/00049df7-account-soft-delete` deleted.
- Evidence: `npm test` backend api 48 + Personal.account 7 green locally; CI rollup empty (no required checks).
- Next: QA FE3 leave confirm + AA on auth path; then prod evidence before done.
