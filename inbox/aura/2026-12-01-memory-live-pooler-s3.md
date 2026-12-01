---
id: inbox-aura-memory-live-pooler-s3
agent: aura
ticket_id: c5493917-0ffb-4c08-b26a-8954b7cd169b
updated: 2026-12-01
status: inbox
sources:
  - ticket:c5493917-0ffb-4c08-b26a-8954b7cd169b
  - ticket:e90857db-bca7-4ad2-b277-3930903d4657
  - wiki/Engineering/AI-Native-Engineering/Aura-M1-Memory-Pg-Pooler-Rls.md
  - https://github.com/yoosungung/aura/pull/72
---

# memory live Pooler/S3 (Phase 4)

- `open_pg_client`: password → `SqlxClient` (Pooler host only); else `RecordingClient` lab.
- k8s memory workers: full `AURA_DATABASE_*` via `aura-pg-dsn`/`aura-pg-app`.
- archive/object_gc: `AURA_S3_*` + `aura-object-store-creds` (PutObject body still stub).
- Static assert: `check-memory-live-pooler-s3.sh`. Live cluster smoke ≠ CI PASS.
