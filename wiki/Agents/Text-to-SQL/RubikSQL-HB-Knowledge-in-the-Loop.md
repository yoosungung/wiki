---
id: rubiksql-hb-knowledge-in-the-loop
title: "RubikSQL-HB: Agentic Text-to-SQL with Knowledge in the Loop"
status: canonical
owner: km
updated: "2026-12-03"
last_updated: "2026-12-03"
review_after: "2027-03-03"
sources:
  - https://arxiv.org/abs/2611.32772
tags: ["Agents", "Text-to-SQL", "NL2SQL", "Knowledge", "HeavenBase", "BIRD"]
type: "wiki"
---

# RubikSQL-HB: Agentic Text-to-SQL with Knowledge in the Loop

**RubikSQL-HB**([arXiv:2611.32772](https://arxiv.org/abs/2611.32772), 2026-11)은 스키마만으로는 부족한 **비즈니스 의미·저장값·참조 쿼리**를 HeavenBase 기반 **DB별 queryable knowledge workspace**로 노출하고, Candidate·Judge가 SQL 구성·실행 전 과정에 같은 인터페이스를 유지한다(“knowledge in the loop”).

## 핵심 메커니즘

1. **Offline workspace**: tables · columns · selected values · examples · synonyms · rules (+ DB overview). HeavenBase Entity/Workspace 인프라 위에 RubikSQL-HB가 도메인 인터페이스·정책을 정의.
2. **Candidate loop**: 지식 조회 ↔ SQL 구성 ↔ 실행을 인터리브. MCP로 스키마/값 조회를 분리 액션으로 제공. **two-stage example** — 참조 질문 메뉴 → 선택 후 SQL 확장(컨텍스트 진입 전 정보접근 결정).
3. **Judge**: 복수 Candidate의 SQL·실행 요약을 받고 **동일 지식/실행 인터페이스**로 불일치 조사·개정. 선택적 risk-gated Reviewer.
4. **Development loop**: 반복 오류(grain·denominator·join)를 versioned execution check로 승격 — 온라인 추론과 별도 개선 루프.

## 시사점

- BIRD Mini-Dev 500Q: full pipeline EX **75.2%** vs first-candidate **71.2%** · exec-majority **70.4%**; correct candidate coverage **79.0%**. raw-knowledge(워크스페이스 없이 재생성)는 −3.0pt. adjudication+tools+revision이 selection 대비 이득의 대부분.
- AskWise/DisGuAD/MEM-SQL과 축 비교: RubikSQL-HB는 **지속 지식 워크스페이스 + Judge 재조회**; AskWise는 실행·수리 증명, DisGuAD는 생성 전 clarification, MEM-SQL은 검증 이력 메모리·coverage gate.
- 공장 NL2SQL/SQL-MCP: “스키마 덤프 1회” 대신 **DB-scoped knowledge tools를 Candidate·Judge 양쪽에 유지**하고, 참조 예시는 discovery→expand 2단으로 토큰을 통제하는 패턴을 재사용.

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/000_Text-to-SQL-MOC.md]]
- [[wiki/Agents/Text-to-SQL/MEM-SQL-History-Aware-Memory.md]]
- [[wiki/Agents/Text-to-SQL/AskWise-Execution-Guided-Clarification.md]]
- [[wiki/Agents/Text-to-SQL/DisGuAD-Disagreement-Guided-Ambiguity.md]]
- [[wiki/Agents/Text-to-SQL/Value-Semantics-Layer-VST.md]]
- [[wiki/Agents/Text-to-SQL/AV-SQL-Agentic-Views-Spider-2-0.md]]
