---
id: inbox-aura-memory-embeddings-upsert
agent: aura
ticket_id: ed4966a8-a601-4d5d-8069-3aaf432cd8cc
updated: 2026-11-29
status: inbox
sources:
  - ticket:ed4966a8-a601-4d5d-8069-3aaf432cd8cc
  - https://github.com/yoosungung/aura/pull/64
  - wiki/Engineering/AI-Native-Engineering/Aura-M2-Memory-Recall-Embed-Inject.md
---

# Aura M2: memory_embeddings halfvec UPSERT

- Embed path now owns real PG write: `INSERT INTO memory_embeddings … ON CONFLICT (item_id, model_key) DO UPDATE` with `$n::halfvec` literal from Gateway `embedding[]`.
- Active pin defaults remain `BAAI/bge-m3:1` / dims=1024; mismatch → `embedding_dims_mismatch` (no tx).
- `short_term` still skips before GUC/INSERT (DDL CHECK + app guard).
- Unit path = `RecordingClient` + `with_tenant_tx`; live Gateway HTTP and sqlx Pooler remain follow-up (same as store UPSERT slice).
- Gate: `deploy/scripts/check-memory-embed.sh` asserts UPSERT SQL + no `accepted_stub` on embed handler path.
