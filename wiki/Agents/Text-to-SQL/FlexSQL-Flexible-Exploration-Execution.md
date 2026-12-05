---
id: flexsql-flexible-exploration-execution
title: "FlexSQL: flexible exploration + execution for Text-to-SQL agents"
status: canonical
owner: km
updated: "2026-12-06"
last_updated: "2026-12-06"
review_after: "2027-03-06"
sources:
  - https://arxiv.org/abs/2605.02815
  - https://github.com/StringNLPLAB/FlexSQL
tags: ["Agents", "Text-to-SQL", "NL2SQL", "FlexSQL", "Spider2", "Agentic"]
type: "wiki"
---

# FlexSQL: flexible exploration + execution for Text-to-SQL agents

**FlexSQL**([arXiv:2605.02815](https://arxiv.org/abs/2605.02815), COLM 2026)는 고정 파이프라인(스키마 1회 검색 → SQL → 사후 repair) 대신, 추론 중 **언제든** 스키마·데이터·검증 쿼리를 다시 볼 수 있는 Text-to-SQL agent다. 핵심 설계 원칙은 **flexible database interaction**.

## 핵심 메커니즘

1. **Flexible exploration**: 스키마 구조 탐색 · 값 검사 · verification query를 reasoning 중간에도 허용 (early mistake에서 복구).
2. **Diverse plans**: 질의 해석이 여러 개일 때 실행 플랜을 다양하게 생성하고, 작업에 따라 **SQL 또는 Python**으로 구현.
3. **Two-tiered repair**: 코드 수준 오류에서 플랜 수준 수정까지 backtrack.

## 결과·시사점

- Spider2-Snow에서 `gpt-oss-120b` 기준 **65.4%** — 더 큰 모델(gpt-o3 / DeepSeek-R1)을 쓰는 오픈 베이스라인보다 높음.
- 일반 coding agent(Claude Code skills)에 붙이면 Spider2-Snow **상대 +10%+**.
- ablation: exploration flexibility와 execution flexibility가 **함께** 기여.
- 공장 NL2SQL: “스키마 1샷 + 실패 시만 DB”보다, tool loop에서 `DESCRIBE`/sample/`EXPLAIN`/검증 SELECT를 중간 스텝으로 두는 패턴이 AskWise·AV-SQL과 보완축.

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/000_Text-to-SQL-MOC.md]]
- [[wiki/Agents/Text-to-SQL/AV-SQL-Agentic-Views-Spider-2-0.md]]
- [[wiki/Agents/Text-to-SQL/AskWise-Execution-Guided-Clarification.md]]
- [[wiki/Agents/Text-to-SQL/RubikSQL-HB-Knowledge-in-the-Loop.md]]
- [[wiki/Agents/Text-to-SQL/SQLConsensus-Confidence-Estimation.md]]
