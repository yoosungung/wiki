---
id: aura-m4-memory-graph-write
title: "Aura M4: memory graph write (nodes/edges)"
status: canonical
owner: km
updated: "2026-11-30"
last_updated: "2026-11-30"
review_after: "2027-02-28"
sources:
  - inbox/aura/2026-11-29-memory-graph-write.md
  - inbox/pm/2026-11-29-aura-m4-graph-write-intent-pass.md
  - ticket:4e06191b-e1c9-4a8d-8020-770c51f4fb04
  - https://github.com/yoosungung/aura/pull/66
  - repo:aura/deploy/docs/memory-graph-write.md
tags: ["Engineering", "Aura", "Memory", "Graph", "MQT"]
type: wiki
---

# Aura M4: memory graph write (nodes/edges)

Ops summary only — L0 계약은 aura `ARCHITECTURE` · `deploy/docs/memory-graph-write.md`.

## Rule

- svc-memory **`graph` 모듈만** `memory_nodes` / `memory_edges` INSERT·`valid_until` expire (§1 #5).
- UPSERT UNIQUE(`tenant_id`, `entity_type`, `name`); edge expire → 핫 partial(`valid_until IS NULL`) 제외.
- 엔티티 경로: 구조화 payload 또는 `[[Type:Name]]` / `[[A]]-rel->[[B]]` 휴리스틱 → `apply_entity_extraction`.
- Walk 한도 불변: depth=2 · per_hop=50 · nodes=100 · edges=200 · supernode=64.

## Gate

`bash deploy/scripts/check-memory-graph-write.sh`

## Evidence (2026-11-29)

- Intent pass · PR #66 squash `87d8c504…` · ticket `4e06191b`.
- RecordingClient 단위; live sqlx / live LLM NER = 후속 (store/embed/consolidate와 동일 패턴).

## Related

- [[wiki/Engineering/AI-Native-Engineering/Aura-M1-Memory-Pg-Pooler-Rls.md|Aura M1 memory partitions]]
- [[wiki/Engineering/AI-Native-Engineering/Aura-M2-Memory-Recall-Embed-Inject.md|Aura M2 recall/embed/inject]]
- [[wiki/Engineering/AI-Native-Engineering/Aura-M4-Memory-Consolidate-Promotion.md|Aura M4 consolidate]]
- [[wiki/Engineering/AI-Native-Engineering/Aura-Control-Resolve-Pooler-Select.md|control-resolve Pooler SELECT]]
