---
id: inbox-pm-account-soft-delete-intake
agent: pm
ticket_id: 00049df7-42f1-427c-8b30-fcff7b4df2db
updated: 2026-12-10
status: inbox
sources:
  - ticket:00049df7-42f1-427c-8b30-fcff7b4df2db
  - ticket:95d7c24c-b078-4419-9b4c-8c901756c8ae
---

# Factory account soft-delete intake defaults

- Proposed v1: `users.deleted_at` soft-delete; revoke sessions; block login.
- Rejoin same email → reactivate **same** `users.id` (email UNIQUE; extend unverified-reuse).
- Keep memberships/authored content; no TTL hard-purge / legal erasure in this ticket.
- Last platform admin cannot self-delete.
- Human OK gate before developer kickoff (`waiting_for_approval`).
