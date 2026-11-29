---
id: inbox-pm-aura-m4-graph-write-intent-pass
agent: pm
ticket_id: 4e06191b-e1c9-4a8d-8020-770c51f4fb04
updated: 2026-11-29
status: inbox
sources:
  - ticket:4e06191b-e1c9-4a8d-8020-770c51f4fb04
  - https://github.com/yoosungung/aura/pull/66
---

# Aura M4 graph write — Intent pass

svc-memory `graph` 모듈이 `memory_nodes` UPSERT · `memory_edges` INSERT · `valid_until` expire · 엔티티 추출 경로를 제공한다. walk 한도(depth≤2·caps)는 불변. live sqlx는 후속.

- PR merge: `87d8c504f0a3b8297f86d3053d8caed173bce8ac`
- 정본: `deploy/docs/memory-graph-write.md` · gate `check-memory-graph-write.sh`
