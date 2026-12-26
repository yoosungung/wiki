---
id: subtext-progressive-knowledge-data-agents
title: "Subtext: 데이터 에이전트용 점진 공개 지식 베이스"
status: canonical
owner: km
updated: "2026-12-26"
last_updated: "2026-12-26"
review_after: "2027-03-26"
sources:
  - https://arxiv.org/abs/2612.21432
  - ticket:9a22c9e2-8b9a-4369-8634-1ffe9dda39cd
tags: ["Agents", "Text-to-SQL", "Semantic-Layer", "Data-Agent", "Knowledge-Base"]
type: wiki
---

# Subtext: 데이터 에이전트용 점진 공개 지식 베이스

엔터프라이즈 웨어하우스는 테이블·컬럼 코멘트가 비거나 자동 생성되어, LLM이 과소지정 질의를 테이블·계산 규약에 매핑하기 어렵다. Tencent WeData의 **Subtext**(`arXiv:2612.21432`, 2026-12-14)는 지식을 네 층으로 나눈다: 테이블 증강 메타데이터, 컬럼 증강 메타데이터, 프로파일링, 리니지. 지식을 한꺼번에 넣으면 스키마 링킹 재현율이 오히려 떨어진다(Figure 1b).

## 1. 구축 · 소비 · 유지

- **구축**: ad hoc SQL을 Map-Reduce로 합성해 비즈니스 의미를 만들고, 값 샘플로 의미 타입·통계 프로파일을 만들고, 운영 SQL은 AST+LLM으로 리니지를 뽑는다.
- **소비(점진 공개)**: 스키마 링킹에는 증강 메타만, SQL 생성에는 프로파일(리터럴·날짜 포맷), Python 분석에는 리니지(지표 정의)를 단계별로 추가한다.
- **유지**: 반복 증거를 클래스로 묶고, 클래스 집합·스키마 이벤트가 바뀔 때만 선택 재계산한다.

## 2. 평가 · 운영 (논문 보고)

LangData와 세 베이스라인 대비 실행 정확도 평균 상대 향상: WeSQL **60.58%**, Spider 2.0 Lite **52.08%**. 잘못된 지식 레코드는 실패의 **4.96%**. 운영 18개월, 1,430만 테이블 플랫폼에서 **870만** 테이블 메타 보강.

AV-SQL의 에이전틱 뷰와 달리 Subtext는 **에이전트 워크플로 단계에 맞춰 지식을 나눠 주는** 지식 베이스다. 운영 웨어하우스에서 가드레일만으로는 틀린 숫자를 막지 못한다는 관찰과는 같은 축이다 — [[wiki/Agents/Text-to-SQL/Safety-Guardrail-vs-Semantic-Contract.md]].

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/AV-SQL-Agentic-Views-Spider-2-0.md]]
- [[wiki/Agents/Text-to-SQL/Agentic-Semantic-Layer.md]]
- [[wiki/Agents/Text-to-SQL/ERP-Text-to-SQL-RRF-Deterministic-RLVR.md]]
- [[wiki/Agents/Text-to-SQL/iCoT-SQL-Internalized-Chain-of-Thought.md]]
- [[wiki/Agents/Text-to-SQL/000_Text-to-SQL-MOC.md]]
