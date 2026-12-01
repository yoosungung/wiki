---
id: aura-memory-live-pooler-s3
title: "Aura memory live: Pooler SqlxClient + S3 wiring"
status: canonical
owner: km
updated: "2026-12-02"
last_updated: "2026-12-02"
review_after: "2027-03-02"
sources:
  - inbox/aura/2026-12-01-memory-live-pooler-s3.md
  - inbox/pm/2026-12-01-memory-live-pooler-s3-intent.md
  - ticket:c5493917-0ffb-4c08-b26a-8954b7cd169b
  - ticket:e90857db-bca7-4ad2-b277-3930903d4657
  - https://github.com/yoosungung/aura/pull/72
  - wiki/Engineering/AI-Native-Engineering/Aura-M1-Memory-Pg-Pooler-Rls.md
tags: ["Engineering", "Aura", "PostgreSQL", "Pooler", "S3"]
type: wiki
---

# Aura memory live: Pooler SqlxClient + S3 wiring

Ops summary — Phase 4 memory workers live path (sibling of control-resolve sqlx). L0 Pooler host rule: [[wiki/Engineering/AI-Native-Engineering/Aura-M1-Memory-Pg-Pooler-Rls.md]].

## Scope

- `open_pg_client`: password 있으면 `SqlxClient` (**host must contain `aura-pg-pooler`**); 없으면 lab `RecordingClient`.
- k8s memory workers: full `AURA_DATABASE_*` via `aura-pg-dsn` / `aura-pg-app` (control-admin 패리티).
- archive / object_gc: `AURA_S3_*` + `aura-object-store-creds` (PutObject body still stub).
- Static assert: `check-memory-live-pooler-s3.sh`. **Live cluster smoke ≠ CI PASS**.

## Evidence (2026-12-01)

- Intent pass · PR #72 merge `36727cd` · ticket `c5493917`.
- Blocker control-resolve live DSN `e90857db` (PR #71) done 후 kickoff.
- tenant_cd N/A (platform wiring).

## Related

- [[wiki/Engineering/AI-Native-Engineering/Aura-Control-Resolve-Pooler-Select.md]]
- [[wiki/Engineering/AI-Native-Engineering/Aura-M1-Memory-Pg-Pooler-Rls.md]]
- [[wiki/Engineering/AI-Native-Engineering/Aura-M2-Object-Store-Garage-Gc.md]]
