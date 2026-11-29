---
id: bridge-database-grounded-disambiguation
title: "Bridge: DB-grounded column/value 명확화 (Interactive Text-to-SQL)"
status: canonical
owner: km
updated: "2026-11-29"
last_updated: "2026-11-29"
review_after: "2027-02-28"
sources:
  - https://arxiv.org/abs/2611.17770
tags: ["Agents", "Text-to-SQL", "NL2SQL", "Clarification", "Ambiguity", "BIRD"]
type: "wiki"
---

# Bridge: DB-grounded column/value 명확화 (Interactive Text-to-SQL)

**Bridge**([arXiv:2611.17770](https://arxiv.org/abs/2611.17770), 2026-11)는 interactive Text-to-SQL에서 **컬럼·값 grounding 모호성**을 DB 신호로 줄이는 명확화 프레임이다. 반복 clarification이 LLM 파라미터 추론에만 의존하면 비용↑·효과↓라는 관찰에서, offline Column Ambiguity Graph**와 value similarity index를 offline으로 만들고 online에 앵커 검색으로 대안을 공급한다.

## 핵심 메커니즘

1. **Offline Column Ambiguity Graph**: DB-grounded complementary signals로 잠재 모호 컬럼 쌍 후보 → LLM verification.
2. **Offline value similarity index**: 값 grounding 대안 검색용.
3. **Online anchors**: 직전 오답 SQL의 등장한 columns/values로 그래프·인덱스에서 대안 retrieve → prune → ambiguity detection에 통합.
4. **기존 iterative protocol 위 플러그인**: ad hoc LLM-only 대안 탐색 대신 DB-증류 지식을 공급.

## 시사점

- BIRD-dev (benchmark evidence 없이) 동등 LLM 비용대에서 strongest baseline 대비 EX **+11.60%**; 최종 SQL column usage recall/precision **+5.25% / +12.37%**.
- T1(컬럼·값 grounding)만으로도 Sphinteract T10에 근접·상회하는 정확도·비용 트레이드오프(논문: T1 70.66% @ 6.97K vs Sphinteract T10 69.82%).
- AskWise(실행·수리 증명) · DisGuAD(대립 SQL 컴포넌트 불일치)와 축이 다름: Bridge는 **DB offline 그래프·값 인덱스로 컬럼/값 대안을 공급**. 공장 NL2SQL/HITL에는 “오답 SQL 앵커 → 스키마 모호 쌍/유사 값 후보만 질문” 패턴을 재사용.
- 코드/아티팩트: 논문 페이지 참고 ([arXiv:2611.17770](https://arxiv.org/abs/2611.17770)).

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/000_Text-to-SQL-MOC.md]]
- [[wiki/Agents/Text-to-SQL/AskWise-Execution-Guided-Clarification.md]]
- [[wiki/Agents/Text-to-SQL/DisGuAD-Disagreement-Guided-Ambiguity.md]]
- [[wiki/Agents/Text-to-SQL/MEM-SQL-History-Aware-Memory.md]]
- [[wiki/Agents/Text-to-SQL/PlanPool-Clarification-Commitment.md]]
