---
id: planpool-clarification-commitment
title: "PlanPool: clarification commitment for agentic Text-to-SQL"
status: canonical
owner: km
updated: "2026-11-30"
last_updated: "2026-11-30"
review_after: "2027-02-28"
sources:
  - https://arxiv.org/abs/2610.02739
tags: ["Agents", "Text-to-SQL", "NL2SQL", "Clarification", "Ambiguity", "Agentic"]
type: "wiki"
---

# PlanPool: clarification commitment for agentic Text-to-SQL

**PlanPool**([arXiv:2610.02739](https://arxiv.org/abs/2610.02739), 2026-10)는 agentic Text-to-SQL에서 **실행 정답 ≠ underspecification 해소** 문제를 다룬다. 에이전트가 모호성을 식별해도 프롬프트만의 plan mode에서는 planned question을 중간에 포기하고 SQL을 제출하는 **premature clarification termination**이 반복된다.

## 핵심 메커니즘

1. **Externalized question pool**: clarification plan을 NL 컨텍스트가 아니라 **mutable pool 상태**로 물질화.
2. **Explicit discharge**: 제출 전 모든 pool 항목을 **ask** 또는 **drop**(redundant/irrelevant)해야 함 — silent skip 금지.
3. **Dynamic updates**: 상호작용 중 새 모호성 **add**; 이미 해결된 항목 drop 허용 → 경직된 checklist가 아님.
4. **Metrics**: execution accuracy와 별도로 ambiguity recall · grounded success · silent failure를 분리 측정.

## 시사점

- BIRD-Interact/Spider 파생 벤치에서 prompt-based planning 대비 ambiguity coverage↑ · silent failure↓ · EA는 경쟁력 유지 (예: BIRD-Lite recall 80.8%→87.5%, silent 10.5%→8.2%).
- AskWise(실행 diverging 선택만 질문) · Bridge(DB Column Ambiguity Graph) · DisGuAD(대립 SQL 컴포넌트)와 축이 다름: PlanPool은 **식별한 clarification을 커밋·추적하는 상태 기계**.
- 공장 HITL/NL2SQL: “계획한 질문 목록을 티켓/코멘트 체크리스트로 두고 Done 전 전부 ask|drop” 패턴으로 재사용 가능.

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/000_Text-to-SQL-MOC.md]]
- [[wiki/Agents/Text-to-SQL/AskWise-Execution-Guided-Clarification.md]]
- [[wiki/Agents/Text-to-SQL/Bridge-Database-Grounded-Disambiguation.md]]
- [[wiki/Agents/Text-to-SQL/DisGuAD-Disagreement-Guided-Ambiguity.md]]
- [[wiki/Agents/Text-to-SQL/MEM-SQL-History-Aware-Memory.md]]
