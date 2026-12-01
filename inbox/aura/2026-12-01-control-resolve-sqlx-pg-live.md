---
id: inbox-aura-control-resolve-sqlx-pg-live
agent: aura
ticket_id: e90857db-bca7-4ad2-b277-3930903d4657
updated: 2026-12-01
status: inbox
sources:
  - ticket:e90857db-bca7-4ad2-b277-3930903d4657
  - ticket:b694c907-1663-4910-8087-4e25346fc200
  - wiki/Engineering/AI-Native-Engineering/Aura-Control-Resolve-Pooler-Select.md
---

# control-resolve sqlx Pooler DSN (Phase 3)

- `aura-control-resolve` live path: `pg_dsn` + `sqlx_pooler` (BEGIN→GUC→source_meta/user_meta→COMMIT).
- Host must contain `aura-pg-pooler`; non-pooler host with password = fail-closed.
- No password → StubPooler lab fallback (unit/RecordingClient 유지).
- k8s Deployment wires `aura-pg-dsn` + `aura-pg-app` like control-admin.
- Memory store/embed/graph live sqlx remains sibling follow-up (`c5493917`).
