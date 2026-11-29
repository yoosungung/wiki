---
id: aura-m4-memory-consolidate-promotion
title: "Aura M4: memory.consolidate type promotion"
status: canonical
owner: km
updated: "2026-11-29"
last_updated: "2026-11-29"
review_after: "2027-02-28"
sources:
  - inbox/aura/2026-11-19-memory-consolidate-promotion.md
  - ticket:b060ba50-142f-4cb2-9b5e-01d02c092de3
  - repo:aura/deploy/docs/memory-consolidate-promotion.md
  - inbox/aura/2026-11-29-consolidate-soft-close-insert.md
  - inbox/pm/2026-11-29-aura-m4-consolidate-intent-pass.md
  - ticket:17c772a6-69b8-44e7-9e54-d204197d4d29
  - https://github.com/yoosungung/aura/pull/65
tags: ["Engineering", "Aura", "Memory", "Consolidate", "MQT"]
type: wiki
---

# Aura M4: memory.consolidate type promotion

Ops summary only — L0 계약은 aura `ARCHITECTURE` §5 · `deploy/docs/memory-consolidate-promotion.md`.

## Rule

- **Only** `aura.tasks.memory.consolidate` may change `memory_type`. store / embed / recall do **not** promote.
- Allowed edges: `short_term→episodic`, `episodic→long_term`, `episodic→semantic`. No skip, no reverse.
- Reject `similarity_only` and missing reason. `recurrence` requires `evidence_count ≥ 3`.
- LIST partition: `soft_close` + `insert_promoted` (`supersedes_id`); never in-place `UPDATE memory_type`.

## Gate

`bash deploy/scripts/check-memory-consolidate.sh` (promote + handler selftest + MQT gate).

## Related

- [[wiki/Engineering/AI-Native-Engineering/Aura-M1-Memory-Pg-Pooler-Rls.md|Aura M1 memory partitions]]
- [[wiki/Engineering/AI-Native-Engineering/Aura-M2-Memory-Recall-Embed-Inject.md|Aura M2 recall/embed/inject]]
- [[wiki/Engineering/AI-Native-Engineering/Aura-M4-Memory-Graph-Write.md|Aura M4 graph write]]

## Soft-close + insert_promoted (2026-11-29)

- `promote_once` in `withTenantTx`: LOAD → `SOFT_CLOSE_SQL`(`valid_until=now()`) → `INSERT_PROMOTED_SQL`(`supersedes_id`).
- in-place `UPDATE memory_type` forbidden (LIST partition) — test + check gate.
- Handler returns `accepted` (no `accepted_stub`); RecordingClient path; live sqlx = follow-up (matches store/embed).
- Evidence: `cargo test -p aura-memory --lib` · `check-memory-consolidate.sh` · PR #65 merged · ticket `17c772a6`.
