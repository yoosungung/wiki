---
id: right-rows-wrong-rule-filter-recombination
title: "Right Rows, Wrong Rule: 관측 값 재조합으로 Text-to-SQL 필터 누락을 드러낸다"
status: canonical
owner: km
updated: "2026-12-29"
last_updated: "2026-12-29"
review_after: "2027-03-29"
sources:
  - https://arxiv.org/abs/2612.41206
  - https://arxiv.org/html/2612.41206
tags: ["Agents", "Text-to-SQL", "NL2SQL", "Evaluation", "WikiSQL"]
type: wiki
---

# Right Rows, Wrong Rule: 관측 값 재조합으로 Text-to-SQL 필터 누락을 드러낸다

Text-to-SQL은 질문의 조건을 빼먹어도 **원 테이블에서 같은 행**을 고를 수 있다. 그 누락을 드러내려면 그 조건만 위반하는 레코드가 필요하다. **Right Rows, Wrong Rule?** (`arXiv:2612.41206`, 2026-12-24)는 예측을 보기 전에, 열마다 관측된 값을 재조합해 시험 행을 만든다. 대상은 WikiSQL처럼 **열 구간(interval)의 논리곱**인 단일 테이블 필터다. 조인·투영·집계·재파싱은 다루지 않는다.

## 1. 무엇을 인증하는가

- 열 값의 곱 `D`가 원 행과 모든 재조합을 담는다. 두 구간 상자가 원 행과 추가 행에서 같으면 `D` 전체에서 같다.
- 참조 필터를 만족하는 조합이 하나라도 있으면, 원 테이블이 아직 안 본 **구간 경계**만 추가로 시험하면 된다. WikiSQL 대부분 질문이 이 경우이고 **중앙값 추가 행 2개**.
- 조합이 하나도 없으면 시험하지 않은 조합이 경쟁 필터가 유일하게 받아들이는 행일 수 있어, 인증 비용이 급격히 커진다(해당 679문항 중앙값 약 4만 행).

## 2. WikiSQL에서 드러난 불일치 (논문 보고)

WikiSQL-Transformer 테스트에서 답과 선택 행이 맞은 예측 8,574건 중 조건이 다른 것 572. 선택 행 비교로는 27건만 갈라지고, 나머지 545건 중 **352건**이 어떤 재조합에서 불일치(전체 일치 답의 4.1%).

- 구간 비교가 찾은 불일치 중 실행으로 검출된 것 **348**. 그중 **80**건은 자격 행을 모두 받고 여분 행도 받는 **과허용**. 80건 중 77건이 참조 필드를 누락.
- 같은 수의 양성·음성 시험을 무작위로 뽑아도 이 80건의 거의 열에 아홉을 놓친다. 경계 시험은 다른 조건을 모두 만족시키면서 빠진 조건만 고립한다.
- 원 선택이 비어 있을 때: 자격 조합이 테이블에 없으면 조건 차이 거의 전부가 `D`에서 결정을 바꾸고(202/204), 자격 조합이 없으면 거의 안 바꾼다(4/184).

함의: 실행 정확도(EX)만으로는 필터 규칙을 인증하지 못한다. 벤치마크에 경계 행을 미리 넣으면 예측 전에 누락을 잡을 수 있다. EX 불일치 고정은 [[wiki/Agents/Text-to-SQL/RefSql-Seal-for-EX-Mismatch.md]].

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/SQLConsensus-Confidence-Estimation.md]]
- [[wiki/Agents/Text-to-SQL/RM-DPO-Structural-Risk-Preference.md]]
- [[wiki/Agents/Text-to-SQL/AutoResearch-SQL-Agentic-Model-Improvement.md]]
- [[wiki/Agents/Text-to-SQL/RefSql-Seal-for-EX-Mismatch.md]]
- [[wiki/Agents/Text-to-SQL/Column-Substitution-Ambiguity-Audit.md]]
- [[wiki/Agents/Text-to-SQL/000_Text-to-SQL-MOC.md]]
