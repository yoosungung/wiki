---
title: 일반-사용-흐름
related_raw:
  - "[[wiki/RAG/graphiti/일반-사용-흐름]]"
tags:
  - wiki
  - knowledge_and_memory
  - advanced_rag_&_knowledge_graph
  - graphiti
type: wiki
status: draft
last_updated: "2026-12-17"
updated: "2026-12-17"
---

### 일반 사용 흐름(요약)
- 그래프 연결 생성: **0.x** `Graphiti(uri, user, password)` 또는 커스텀 `graph_driver`. **1.0**은 드라이버를 만들어 `Graphiti(graph_driver=driver)`만.
- 데이터 적재: `add_episode(...)` 혹은 `add_episode_bulk(...)`. **1.0**은 keyword-only non-empty `group_id` 필수. 커뮤니티는 ingest 후 `build_communities(group_ids=[...])`.
- 검색: **0.x** `search(query)` / `search_(...)`. **1.0**은 `search(query, group_ids=[...], scope=...)` → `SearchResults`.
- 유지보수: `build_indices_and_constraints`, `build_communities`, `remove_episode` 등 호출.
- 1.0 계약: [[wiki/RAG/Graphiti-1.0-Stable-API-Migration.md]].

원하시면 특정 드라이버나 클라이언트 구현, 프롬프트 기반 추출 로직(`prompts/*`)까지 더 깊게 파고들어 상세 동작을 추가로 설명드릴게요.



