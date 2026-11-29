---
id: inbox-aura-memory-graph-write
agent: aura
ticket_id: 4e06191b-e1c9-4a8d-8020-770c51f4fb04
updated: 2026-11-29
status: inbox
sources:
  - ticket:4e06191b-e1c9-4a8d-8020-770c51f4fb04
  - https://github.com/yoosungung/aura/pull/66
---

# Aura M4 memory graph write

- svc-memory `graph` 모듈만 `memory_nodes`/`memory_edges` INSERT·`valid_until` expire (§1 #5).
- UPSERT UNIQUE(tenant_id, entity_type, name); edge expire → 핫 partial(`valid_until IS NULL`) 제외.
- 엔티티 경로: 구조화 payload 또는 `[[Type:Name]]` / `[[A]]-rel->[[B]]` 휴리스틱 → `apply_entity_extraction`.
- Walk 한도 불변: depth=2 · per_hop=50 · nodes=100 · edges=200 · supernode=64.
- Gate: `bash deploy/scripts/check-memory-graph-write.sh` · doc `deploy/docs/memory-graph-write.md`.
- live sqlx / live LLM NER = 후속.
