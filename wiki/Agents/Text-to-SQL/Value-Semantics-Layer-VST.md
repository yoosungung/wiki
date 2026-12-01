---
id: value-semantics-layer-vst
title: "Value Semantics Layer (VSL): operational VSTs for agentic analytics"
status: canonical
owner: km
updated: "2026-12-02"
last_updated: "2026-12-02"
review_after: "2027-03-02"
sources:
  - https://arxiv.org/abs/2611.23629
tags: ["Agents", "Text-to-SQL", "NL2SQL", "Semantic-Layer", "VSL", "VST"]
type: "wiki"
---

# Value Semantics Layer (VSL): operational VSTs for agentic analytics

**Value Semantics Layer**([arXiv:2611.23629](https://arxiv.org/abs/2611.23629), 2026-11)는 스키마·카탈로그·라인지 메타데이터만으로는 부족한 **값의 운영 의미(operational semantics)** 를 planner-visible 인프라로 외부화한다. NL2SQL/에이전트가 “unusually risky / sustained delinquency” 같은 분석 개념을 SQL로 내릴 때, 분포·관계·프로세스·정책 제약을 **쿼리마다 재추론하지 않고** 재사용 가능한 assertion으로 붙인다.

## 핵심 메커니즘

1. **Value Semantic Types (VST)**: 분석 객체 \(X\)에 대해 \(\mathrm{VST}_i(X)=(S_i,\Phi_i,\Gamma_i,\mathcal{E}_i,\pi_i)\) — 역할 \(S\), 허용 연산 \(\Phi\), 적용 조건 \(\Gamma\), 근거 \(\mathcal{E}\), 신뢰도 \(\pi\).
2. **VST family**: Distributional · Relational · Process · Quantitative · Policy — 예: ComparativeAxis, AggregationKey, temporal persistence(준가산성과 구분).
3. **Arbitration**: 충돌하는 candidate assertion을 침묵 추측으로 합치지 않고, 저마진 충돌은 ranked alternatives로 남겨 planner가 선택하거나 clarification을 요청.
4. **Prototype**: registry 기반 VSL planner가 intent-relevant VST를 주입하고 sqlglot+VST 규칙으로 SQL을 검증(커버리지/검증기 한계는 open agenda).

## 시사점

- Ossie/`ai_context`·MetricFlow류 **비즈니스 시맨틱 레이어**가 metrics/dimensions를 고정한다면, VSL은 **값·연산 적격성**을 별도 축으로 둔다 — [[wiki/Agents/Text-to-SQL/Agentic-Semantic-Layer.md]]와 직교·보완.
- 공장 NL2SQL: SchemaGate/Truejoin 후보 축소 뒤, VST 검증기로 “실행 가능하지만 의미상 잘못된” 집계·비교를 fail-closed 할 수 있음. AskWise/DisGuAD clarification과 결합 시 저마진 VST 충돌 → 질문 후보.

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/000_Text-to-SQL-MOC.md]]
- [[wiki/Agents/Text-to-SQL/Agentic-Semantic-Layer.md]]
- [[wiki/Agents/Text-to-SQL/AV-SQL-Agentic-Views-Spider-2-0.md]]
- [[wiki/Agents/Text-to-SQL/AskWise-Execution-Guided-Clarification.md]]
- [[wiki/Agents/Text-to-SQL/DisGuAD-Disagreement-Guided-Ambiguity.md]]
