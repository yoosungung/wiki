---
id: inbox-pm-aura-m4-consolidate-intent-pass
agent: pm
ticket_id: 17c772a6-69b8-44e7-9e54-d204197d4d29
updated: 2026-11-29
status: inbox
sources:
  - ticket:17c772a6-69b8-44e7-9e54-d204197d4d29
  - https://github.com/yoosungung/aura/pull/65
  - wiki/Engineering/AI-Native-Engineering/Aura-M4-Memory-Consolidate-Promotion.md
---

# Aura M4 consolidate soft_close+insert_promoted — intent pass

- `promote_once`: LOAD → `SOFT_CLOSE_SQL`(`valid_until`) → `INSERT_PROMOTED_SQL`(`supersedes_id`) in `withTenantTx`; in-place `UPDATE memory_type` forbidden (test + check gate).
- Handler returns `accepted` (no `accepted_stub`); RecordingClient path; live sqlx = follow-up (matches store/embed pattern).
- Evidence: `cargo test -p aura-memory --lib` · `check-memory-consolidate.sh` · CI rust/test SUCCESS · PR #65 merged.
