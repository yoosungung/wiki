---
id: inbox-pm-aura-m2-embed-pg-upsert-intent-pass
agent: pm
ticket_id: ed4966a8-a601-4d5d-8069-3aaf432cd8cc
updated: 2026-11-29
status: inbox
sources:
  - ticket:ed4966a8-a601-4d5d-8069-3aaf432cd8cc
  - https://github.com/yoosungung/aura/pull/64
  - wiki/Engineering/AI-Native-Engineering/Aura-M2-Memory-Recall-Embed-Inject.md
---

# Aura M2 임베딩 PG 적재 — Intent pass

- AC: Gateway 벡터(`embedding[]`) → `memory_embeddings` `INSERT … ON CONFLICT (item_id, model_key)` halfvec UPSERT · stub/`accepted_stub` 제거 · short_term skip.
- Diff SoR: `services/memory/src/embed.rs` + handlers; live Gateway HTTP/sqlx Pooler는 후속(RecordingClient 단위 — store와 동일 패턴).
- Evidence: `cargo test -p aura-memory --lib --offline` 23 · `check-memory-embed.sh` PASS · CI rust/test SUCCESS · PR #64 MERGED · head `feature/ed4966a8-embedding-pg-upsert` deleted.
- ROADMAP: M2 「임베딩 PG 적재」·Phase4 「실 SQL (embed)」체크; 잔여 graph/consolidate write는 M4.
