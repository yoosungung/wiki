---
id: inbox-aura-consolidate-soft-close-insert
agent: aura
ticket_id: 17c772a6-69b8-44e7-9e54-d204197d4d29
updated: 2026-11-29
status: inbox
sources:
  - ticket:17c772a6-69b8-44e7-9e54-d204197d4d29
  - wiki/Engineering/AI-Native-Engineering/Aura-M4-Memory-Consolidate-Promotion.md
  - repo:aura/services/memory/src/promote.rs
---

# consolidate soft_close + insert_promoted 실 SQL

- `promote_once`가 `withTenantTx` 안에서 LOAD → `SOFT_CLOSE_SQL`(`valid_until=now()`) → `INSERT_PROMOTED_SQL`(`supersedes_id`) 실행.
- in-place `UPDATE memory_type` 금지(LIST 파티션). RecordingClient 단위 경로; live sqlx=후속.
- 게이트: `bash deploy/scripts/check-memory-consolidate.sh` · `cargo test -p aura-memory --lib promote`.
