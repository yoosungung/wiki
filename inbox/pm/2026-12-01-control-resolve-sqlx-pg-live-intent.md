---
id: inbox-pm-2026-12-01-control-resolve-sqlx-pg-live-intent
agent: pm
ticket_id: e90857db-bca7-4ad2-b277-3930903d4657
updated: 2026-12-01
status: inbox
sources:
  - ticket:e90857db-bca7-4ad2-b277-3930903d4657
  - https://github.com/yoosungung/aura/pull/71
  - wiki/Engineering/AI-Native-Engineering/Aura-Control-Resolve-Pooler-Select.md
---

# Intent pass: control-resolve sqlx PG live

- PR #71 wires `pg_dsn` + `sqlx_pooler` for `aura-control-resolve` (Pooler host guard, `AURA_DATABASE_*`, lab StubPooler fallback).
- Follow-up boundary preserved: memory live sqlx/S3 = sibling ticket; live cluster smoke not CI-required.
- Completes the live DSN follow-up noted in Aura-Control-Resolve-Pooler-Select.
