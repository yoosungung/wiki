---
id: decosearch-complexity-aware-routing
title: "DecoSearch: complexity-aware routing + plan-level repair for Text-to-SQL"
status: canonical
owner: km
updated: "2026-12-07"
last_updated: "2026-12-07"
review_after: "2027-03-07"
sources:
  - https://arxiv.org/abs/2606.17821
tags: ["Agents", "Text-to-SQL", "NL2SQL", "DecoSearch", "BIRD", "Spider", "Routing"]
type: "wiki"
---

# DecoSearch: complexity-aware routing + plan-level repair for Text-to-SQL

**DecoSearch**([arXiv:2606.17821](https://arxiv.org/abs/2606.17821))는 질의마다 추론 비용을 다르게 쓰는 **training-free** Text-to-SQL 프레임워크다. 단순 질의는 직행 생성, 복잡 질의만 DAG 분해로 올린다.

## 핵심 메커니즘

1. **Schema Selector**: 전체 스키마에서 관련 테이블·컬럼만 남긴다.
2. **LLM Judger**: 분해 필요 여부를 판정 — 단순 → direct generation; 복잡 → atomic sub-question **DAG**.
3. **RAG grounding**: 분해기에 의미적으로 비슷한 학습 예시를 주입.
4. **Plan-level repair**: 서브스텝 SQL을 타깃으로 재시도 (모델 파인튜닝 없음).

## 결과·시사점

- DeepSeek backbone: BIRD **70.53%** EX · Spider **88.31%** — training-free 베이스라인 상회.
- 파인튜닝 SQL backbone 위에 **model-agnostic wrapper**로도 일관 향상.
- 공장 NL2SQL: FlexSQL의 “언제든 DB 재탐색”과 축이 다름 — DecoSearch는 **복잡도 라우팅**(cheap path vs DAG escalate). AskWise·PlanPool의 clarification 게이트와 보완.

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/000_Text-to-SQL-MOC.md]]
- [[wiki/Agents/Text-to-SQL/FlexSQL-Flexible-Exploration-Execution.md]]
- [[wiki/Agents/Text-to-SQL/AskWise-Execution-Guided-Clarification.md]]
- [[wiki/Agents/Text-to-SQL/PlanPool-Clarification-Commitment.md]]
- [[wiki/Agents/Text-to-SQL/SQLConsensus-Confidence-Estimation.md]]
