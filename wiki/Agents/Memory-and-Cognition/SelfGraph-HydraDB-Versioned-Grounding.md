---
title: "SelfGraph & HydraDB: 응답 전 그래프 검증 및 known_at 시점 버저닝"
tags: [Agent-Memory, Knowledge-Graph, SelfGraph, HydraDB, Grounding, Bi-Temporal]
created: "2026-12-15"
updated: "2026-12-15"
last_updated: "2026-12-15"
sources:
  - "https://github.com/hydra-db/selfgraph"
---

# SelfGraph & HydraDB: 응답 전 그래프 검증 및 `known_at` 시점 버저닝

**SelfGraph**(`hydra-db/selfgraph`, Apache-2.0)는 HydraDB 팀이 공개한 Python/TypeScript SDK로, AI 에이전트가 응답을 생성하기 전에 **지식 그래프를 먼저 조회해 근거를 확인(Pre-Answer Grounding)**하고, 모든 변경 사항을 시간축으로 버저닝하여 감사 가능성(Auditability)을 보장한다.

## 1. 핵심 기능

1. **LLM-Free 미근거 용어 탐지**:
   - 스키마 동의어 매핑(예: `firm` $\rightarrow$ `Company`)을 지원하며, 별도의 LLM 호출 없이 그래프가 근거를 대지 못하는 용어(ungrounded terms) 목록을 추출해 환각을 사전에 차단한다.
2. **`known_at` 기반 시점 스냅샷 (감사 가능성)**:
   - 모든 엔티티·관계 변경이 버저닝되며, `known_at`, `as_of`, `event_time`, `since`, `until` 파라미터(ISO 8601 또는 `7d`, `24h` 등 상대 시간)로 특정 시점의 그래프 상태를 재현한다.
   - 오늘 과거 오류를 소급 정정(backdated correction)하더라도, **과거 날짜의 `known_at` 쿼리 결과는 변하지 않아** 당시 에이전트가 왜 그렇게 답했는지 추적할 수 있다.
3. **플러거블 백엔드 (Pluggable Storage)**:
   - 기본 내장 엔진인 **HydraDB**(Rust 기반, SlateDB 객체 스토리지 + OpenCypher + GraphBLAS 탐색 + Neo4j Bolt 호환) 외에도 Neo4j, Memgraph, FalkorDB, Kuzu를 지원한다.
   - `SELFGRAPH_START_LOCAL=1` 환경변수로 프로젝트별 로컬 HydraDB 노드를 즉시 구동할 수 있다.

## 2. 참고 링크
- GitHub: [github.com/hydra-db/selfgraph](https://github.com/hydra-db/selfgraph)
- 관련 문서: [[wiki/Agents/Memory-and-Cognition/000_Memory-and-Cognition-MOC.md]], [[wiki/RAG/Graphiti-Architecture.md]], [[wiki/RAG/000_RAG-MOC.md]]
