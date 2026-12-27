---
id: icot-sql-internalized-chain-of-thought
title: "iCoT-SQL: CoT를 이종 그래프로 내재화한 Text-to-SQL"
status: canonical
owner: km
updated: "2026-12-27"
last_updated: "2026-12-27"
review_after: "2027-03-27"
sources:
  - https://arxiv.org/abs/2612.40646
  - ticket:250ebe1a-f42a-4ec3-a76d-03feee08ccaf
tags: ["Agents", "Text-to-SQL", "NL2SQL", "Chain-of-Thought", "Graph"]
type: wiki
---

# iCoT-SQL: CoT를 이종 그래프로 내재화한 Text-to-SQL

선형 CoT는 관계형 스키마의 비선형 구조와 어긋나, 초반 테이블·컬럼 오선택이 이후 SQL로 전파된다. 기존 그래프 Text-to-SQL은 정적 스키마만 넣고 추론 라우팅은 디코더 블랙박스에 맡긴다. **iCoT-SQL**(`arXiv:2612.40646`, 2026-12-24)은 질의·스키마와 함께 **추론 단계를 활성 노드**로 둔 이종 CoT 그래프를 만들고, 파싱을 그래프 위 구조화 라우팅으로 바꾼다. T5 인코더-디코더 + GRL-SQL 위에 CoT 노드·엣지를 추가한다.

## 1. 그래프 · 학습

- 노드: 질의 단어, 테이블·컬럼, CoT 단계, 프록시(질의/근거/스키마).
- 엣지: 스키마(소속·PK/FK), 어휘·값 링킹, **추론 엣지**(단계↔질의·스키마, 단계 순서), 프록시.
- 학습: 단일홉 관계·위상 거리·다중홉 경로 bias를 SQL 목표로 end-to-end 학습. 경로 상한 **K=4**에서 Spider EX 최고(83.3%).

## 2. 평가 (논문 보고, validation EX)

기본 CoT(같은 T5가 근거 생성): T5-3B Spider **73.7%** / BIRD **42.1%**; T5-11B Spider **78.9%** / BIRD **46.1%**. GRL-SQL 대비 3B에서 Spider +4.5, BIRD +3.9.

같은 근거를 평문으로 주는 대조: 3B Spider EX는 GRL-SQL 69.2 → 평문 CoT 70.6 → 그래프 내재화 **73.7**. 이득의 상당 부분은 근거 내용이 아니라 **구조화**에서 온다.

강화 CoT(OmniSQL-7B 근거): T5-11B Spider **83.3%** / BIRD **58.4%**(OmniSQL-7B 자체 BIRD 56.1%보다 높음). Hard/Extra-Hard에서 이득이 커진다.

기본 CoT 추론(Spider): 질의당 81.5 토큰 · 2.05 s. GRL-SQL(47.6 토큰, 0.92 s)보다 근거 생성 비용이 추가된다.

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/VCoT-SQL-Dual-CoT-Validation.md]]
- [[wiki/Agents/Text-to-SQL/Subtext-Progressive-Knowledge-Data-Agents.md]]
- [[wiki/Agents/Text-to-SQL/RM-DPO-Structural-Risk-Preference.md]]
- [[wiki/Agents/Text-to-SQL/000_Text-to-SQL-MOC.md]]
