---
id: kwaisql-preference-optimized-selection
title: "KwaiSQL: preference-optimized selection for Text-to-SQL"
status: canonical
owner: km
updated: "2026-12-01"
last_updated: "2026-12-01"
review_after: "2027-03-01"
sources:
  - https://arxiv.org/abs/2611.37106
tags: ["Agents", "Text-to-SQL", "NL2SQL", "Preference", "DPO", "Selection"]
type: "wiki"
---

# KwaiSQL: preference-optimized selection for Text-to-SQL

**KwaiSQL**([arXiv:2611.37106](https://arxiv.org/abs/2611.37106), 2026-11)는 Text-to-SQL에서 **후보 생성**과 **후보 선택**을 같은 모델이 맡을 때, 선택 학습이 생성 품질도 끌어올리는지 검증한다. 두 과제 모두 “SQL이 질문을 얼마나 충실히 표현하는가”를 판단하므로, 후보 비교가 생성 감독 신호가 될 수 있다.

## 핵심 메커니즘

1. **Shared generator/selector**: tool-using generator를 execution reward(GRPO)로 올린 뒤, 후보 A/B **preference(DPO)** 로 selection을 학습하고 같은 체크포인트를 양쪽 역할에 재사용.
2. **Selection → generation transfer**: selection 목적함수가 후보 풀 자체를 바꿔, selection 전 generation-only pass@16도 상승.
3. **Numbers (BIRD Dev)**: tool base EX 70.14% → GRPO 73.33% → shared DPO gen+select **74.67% EX**. Generation-only pass@16: base+tools 80.77 → +GRPO 81.79 → +A/B DPO **82.83**.
4. **Open checkpoint**: Hugging Face `Kwai-AutoSQL/Kwai-AutoSQL-27B`.

## 시사점

- PlanPool/AskWise/Bridge가 **clarification·모호성** 축이라면, KwaiSQL은 **multi-candidate selection 학습이 generation coverage 천장**을 올리는 축.
- 공장 NL2SQL: “실행 보상으로 생성 → HITL/자동 A/B 선택 preference를 같은 모델에 되먹임” 패턴으로 재사용 가능. SchemaGate ACL·Truejoin MCP 게이트웨이 등 후보 축소 레이어와 직교.

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/000_Text-to-SQL-MOC.md]]
- [[wiki/Agents/Text-to-SQL/PlanPool-Clarification-Commitment.md]]
- [[wiki/Agents/Text-to-SQL/AskWise-Execution-Guided-Clarification.md]]
- [[wiki/Agents/Text-to-SQL/GRPO-for-T2SQL.md]]
- [[wiki/Agents/Text-to-SQL/Arctic-Text2SQL-R1-Reinforcement-Learning.md]]
