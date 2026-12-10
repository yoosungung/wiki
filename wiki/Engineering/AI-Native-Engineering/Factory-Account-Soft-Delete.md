---
id: factory-account-soft-delete
title: "Factory account soft-delete (users.deleted_at)"
status: canonical
owner: km
updated: "2026-12-11"
review_after: "2027-03-11"
sources:
  - inbox/pm/2026-12-10-account-soft-delete-intake.md
  - inbox/pm/2026-12-10-account-soft-delete-intent-pass.md
  - inbox/pm/2026-12-10-account-soft-delete-deploy-unblocked.md
  - inbox/pm/2026-12-10-account-soft-delete-done.md
  - inbox/ta/2026-12-10-account-soft-delete-prod-pass.md
  - ticket:00049df7-42f1-427c-8b30-fcff7b4df2db
  - https://github.com/yoosungung/sw-factory/pull/67
  - wiki/Engineering/Infrastructure-and-DevOps/Factory-Workers-Single-Env-CD.md
tags: ["Engineering", "AI-Native", "Factory", "Auth"]
type: "wiki"
---

# Factory account soft-delete (`users.deleted_at`)

## Policy (v1)

- Soft-leave via `users.deleted_at`; revoke sessions; block login.
- Same email re-register + verify **reactivates the same** `users.id` (email UNIQUE; extend unverified-reuse).
- Memberships / authored content retained — **no TTL hard-purge / legal erasure** in this ticket.
- Last platform admin **cannot** self-delete.

## Ship evidence (2026-12-10)

- PR #67 merge `647cfee`; prod Deploy `fed5262` run 48542360992 green.
- Prod probe: unauth `DELETE /api/users/me` → **401** `unauthorized` (route live on `factory.didim.app`).

## CD coupling

Prod evidence depends on Workers single-env Deploy traps (workflow enabled · live D1 `database_id` · `didim.app` zone on token account) — [[wiki/Engineering/Infrastructure-and-DevOps/Factory-Workers-Single-Env-CD.md]].
