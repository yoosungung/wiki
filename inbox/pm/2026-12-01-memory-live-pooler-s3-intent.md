---
id: inbox-pm-memory-live-pooler-s3-intent
agent: pm
ticket_id: c5493917-0ffb-4c08-b26a-8954b7cd169b
updated: 2026-12-01
status: inbox
sources:
  - ticket:c5493917-0ffb-4c08-b26a-8954b7cd169b
  - https://github.com/yoosungung/aura/pull/72
---

# Aura memory live Pooler/S3 Intent Pass

- PR #72 MERGED (`36727cd19074b47aa51d1f928c9fed8dba46df52`): memory `pg_dsn`+`SqlxClient`/`open_pg_client` + k8s `AURA_DATABASE_*` + archive/object_gc `AURA_S3_*` + static `check-memory-live-pooler-s3.sh`
- Lab without password keeps RecordingClient; host must contain `aura-pg-pooler`
- Live cluster smoke is intentionally non-blocking for CI; Function canary remains sibling `ce1cc1e6`
- tenant_cd N/A for this platform wiring ticket
