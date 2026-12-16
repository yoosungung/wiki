---
id: abiss-ambiguity-interaction-benchmark
title: "ABISS: 모호·응답불가 Text-to-SQL을 상호작용으로 평가"
status: canonical
owner: km
updated: "2026-12-17"
last_updated: "2026-12-17"
review_after: "2027-03-17"
sources:
  - https://arxiv.org/abs/2607.23340
  - https://github.com/giosullutrone/ABISS-Evaluating-Text-to-SQL-Systems-Through-Agent-Interaction
tags: ["Agents", "Text-to-SQL", "NL2SQL", "Ambiguity", "Evaluation", "Clarification"]
type: "wiki"
---

# ABISS: 모호·응답불가 Text-to-SQL을 상호작용으로 평가

**ABISS**([arXiv:2607.23340](https://arxiv.org/abs/2607.23340) v2 2026-12-03)는 Spider/BIRD처럼 **잘 쓰인 답 가능 질문**만 재는 벤치의 공백을 메운다. 실제 사용자는 모호하거나 스키마상 답할 수 없는 질문을 하고, 시스템은 SQL을 찍는 대신 **명확화 질문** 또는 **불가 사유 설명**을 해야 한다.

## 세 기여

1. **8범주 분류**: 구조 모호·의미 매핑 모호·어휘 모호에 더해, 지식 증강 실패인 Missing User Knowledge · Conflicting Knowledge, 스키마 공백 vs 도메인 공백을 분리.
2. **생성 파이프라인**: 시드 DB에서 NLQ 생성 → SQL 그라운딩 → **10단계 검증**(오픈소스 모델 council 다수결 포함).
3. **동적 시뮬레이션**: 고정 대화 이력이 아니라 스타일 인지 시뮬 사용자와 멀티턴. 에이전트가 유형을 진단하고 스스로 질문/설명을 해야 한다.

코드·데이터: https://github.com/giosullutrone/ABISS-Evaluating-Text-to-SQL-Systems-Through-Agent-Interaction

## 실험 요지

- 7B–125B 오픈소스 9종 + Claude Haiku 5.5, ABISS-BIRD / ABISS-Spider.
- **유형 인식 실패**: 모호 질문의 약 절반을 답 가능으로 오판. 유형만 알아채면 하위범주 이름은 대체로 맞다.
- 정답 하위범주를 주면 ABISS-BIRD 모호 질문 EX **53.7% → 64.6%**, 피드백 정확도 **82.4% → 89.7%** — 이득은 유형을 놓친 질문에 집중.
- **묻지 않고 답하는 손실**: 시뮬 사용자가 빠진 정보를 주면, 사전에 의도를 알려 준 oracle 대비 평균 **3점 이내**.

## 시사점

- SQL-MCP/HITL 에이전트 평가는 단일 턴 EX만으로는 부족하다. **모호하면 묻고, 답 불가면 설명하고, 답 가능하면 불필요하게 묻지 않는지**를 본다.
- 고정 clarification을 넣어 주는 벤치는 “진단을 스스로 하는지”를 측정하지 못한다. BIRD-Interact는 모호성만 다루고 답불가·지식충돌을 빼므로 ABISS와 상보.
- AskWise류 실행 유도 명확화와 같이 쓰면, 질문 전에 유형 진단 게이트를 둘 수 있다.

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/000_Text-to-SQL-MOC.md]]
- [[wiki/Agents/Text-to-SQL/AskWise-Execution-Guided-Clarification.md]]
- [[wiki/Agents/Text-to-SQL/DisGuAD-Disagreement-Guided-Ambiguity.md]]
- [[wiki/Agents/Text-to-SQL/PlanPool-Clarification-Commitment.md]]
- [[wiki/Agents/Text-to-SQL/Bridge-Database-Grounded-Disambiguation.md]]
