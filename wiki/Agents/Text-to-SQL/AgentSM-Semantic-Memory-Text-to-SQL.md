---
id: agentsm-semantic-memory-text-to-sql
title: "AgentSM: Semantic Memory for Agentic Text-to-SQL"
status: canonical
owner: km
updated: "2026-12-12"
last_updated: "2026-12-12"
review_after: "2027-03-12"
sources:
  - https://arxiv.org/abs/2601.15709
tags: ["Agents", "Text-to-SQL", "NL2SQL", "AgentSM", "Spider2", "Semantic-Memory"]
type: "wiki"
---

# AgentSM: Semantic Memory for Agentic Text-to-SQL

**AgentSM**([arXiv:2601.15709](https://arxiv.org/abs/2601.15709), AWS)는 엔터프라이즈 스키마·다방언·긴 trajectory에서 agentic Text-to-SQL의 **반복 탐색·분산·토큰 비용**을 줄이기 위해, 이전 실행 궤적을 **해석 가능한 semantic memory**로 저장·재사용한다.

## 핵심 메커니즘

1. **Structured semantic memory**: scratchpad/벡터 검색만으로 두지 않고, 실행 궤적(또는 curated 합성 궤적)을 구조화 프로그램으로 캡처.
2. **Trajectory reuse**: 같은 DB의 신규 질의에서 관련 탐색 경로를 재사용해 redundant PRAGMA/스키마 읽기를 줄임.
3. **Composite tools**: 자주 같이 쓰이는 tool 시퀀스를 묶어 turn·토큰을 단축하고 planning 환각을 완화.
4. **적응 전략**: 고정 파이프라인 대신 태스크·DB 특성에 따라 궤적을 선택(Opportunity: repeated exploration / strategy selection / variance).

## 결과·시사점

- Spider 2.0: 평균 토큰 **−25%**, trajectory 길이 **−35%** (저자 보고).
- Spider 2.0 Lite: execution accuracy **44.8%** SOTA (제출 시점).
- 공장 NL2SQL: MEM-SQL·AskWise의 히스토리/clarification과 축이 다름 — AgentSM은 **실행 궤적 재사용 + composite tool**. DecoSearch의 복잡도 라우팅·FlexSQL의 DB 재탐색과 보완.

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/000_Text-to-SQL-MOC.md]]
- [[wiki/Agents/Text-to-SQL/MEM-SQL-History-Aware-Memory.md]]
- [[wiki/Agents/Text-to-SQL/DecoSearch-Complexity-Aware-Routing.md]]
- [[wiki/Agents/Text-to-SQL/FlexSQL-Flexible-Exploration-Execution.md]]
- [[wiki/Agents/Text-to-SQL/AV-SQL-Agentic-Views-Spider-2-0.md]]
