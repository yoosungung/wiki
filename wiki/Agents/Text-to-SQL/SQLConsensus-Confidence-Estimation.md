---
id: sqlconsensus-confidence-estimation
title: "SQLConsensus: confidence from structural + execution agreement"
status: canonical
owner: km
updated: "2026-12-05"
last_updated: "2026-12-05"
review_after: "2027-03-05"
sources:
  - https://arxiv.org/abs/2612.05176
tags: ["Agents", "Text-to-SQL", "NL2SQL", "Confidence", "Calibration", "SQLConsensus"]
type: "wiki"
---

# SQLConsensus: confidence from structural + execution agreement

**SQLConsensus**([arXiv:2612.05176](https://arxiv.org/abs/2612.05176), 2026-12)는 Text-to-SQL 생성 쿼리에 **신뢰도 점수**를 붙여, 실행은 되지만 답이 틀린 경우를 검토 큐로 넘기기 위한 confidence estimator다. 기존 agreement 기반 추정기는 절(clause) 빈도 **또는** 실행 결과만 보는데, 다른 결과를 내는 쿼리끼리 같은 절이 반복되면 오답 신뢰도가 올라가고, 한 DB에서 결과만 같으면 경로가 달라도 합의로 잡힌다.

## 핵심 메커니즘

1. **이중 축**: 예측 쿼리와 **같은 실행 결과**를 내는 후보들 안에서만 clause form을 비교한다 (structure ∩ execution).
2. **단일 축 제거 시 AUROC 하락** — structure-only / execution-only ablation이 평균 AUROC를 낮춘다.
3. **벤치**: 일반 도메인 2 + clinical 도메인(DB 2) · LLM 4종. 최강 baseline 대비 평균 AUROC **+7.0**; 상위 10% 고신뢰 구간에서 16설정 중 14곳에서 최소 오류.

## 시사점

- AskWise/DisGuAD가 **생성 전·수리**에 집중한다면, SQLConsensus는 **생성 후 gate**(uncertain → human/Judge) 축이다.
- 공장 NL2SQL/sql-mcp: multi-sample SQL → execute → 동일 result 집합 내 AST/clause overlap으로 confidence를 잡고, 낮은 점수만 HITL/Judge에 올리는 패턴이 재사용 가능.

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/000_Text-to-SQL-MOC.md]]
- [[wiki/Agents/Text-to-SQL/AskWise-Execution-Guided-Clarification.md]]
- [[wiki/Agents/Text-to-SQL/DisGuAD-Disagreement-Guided-Ambiguity.md]]
- [[wiki/Agents/Text-to-SQL/KwaiSQL-Preference-Optimized-Selection.md]]
- [[wiki/Agents/Text-to-SQL/RefSql-Seal-for-EX-Mismatch.md]]
