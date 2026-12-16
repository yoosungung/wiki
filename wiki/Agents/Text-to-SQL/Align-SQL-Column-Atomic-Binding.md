---
id: align-sql-column-atomic-binding
title: "Align-SQL: column-atomic binding으로 스키마·SQL 표현 정렬"
status: canonical
owner: km
updated: "2026-12-17"
last_updated: "2026-12-17"
review_after: "2027-03-17"
sources:
  - https://arxiv.org/abs/2612.06867
tags: ["Agents", "Text-to-SQL", "NL2SQL", "sLM", "SFT", "GRPO"]
type: "wiki"
---

# Align-SQL: column-atomic binding으로 스키마·SQL 표현 정렬

**Align-SQL**([arXiv:2612.06867](https://arxiv.org/abs/2612.06867), 2026-12-04)은 소형 Text2SQL의 스키마 그라운딩 오류를 **데이터 표현 정렬**로 줄인다. 대규모 합성 코퍼스보다 `table.column` 원자 바인딩이 학습 신호로 더 강하다는 주장.

## 핵심 메커니즘

1. **Column-atomic binding**: 모든 컬럼을 `table.column`으로 고정해 스키마와 SQL이 같은 표현 공간을 쓰게 한다.
2. **F-Schema**: 평탄 스키마. 타입·제약·설명 메타를 유지하면서 컬럼-테이블 결합을 명시.
3. **F-SQL**: 테이블 alias를 제거하고 컬럼 참조를 column-atomic 규약으로 강제.
4. **학습**: SFT 후 GRPO. 보상 = F-SQL 포맷 + 제한 시간 내 실행 + 골드 결과 일치.

F-Schema만 또는 F-SQL만 쓰면 이득이 작고, **둘을 같이** 써야 실행 정확도가 가장 오른다(표현 정렬이 본체).

## 보고 수치 (논문)

- Align-SQL-3B: BIRD-Dev **56.0%**, private BIRD-Test **66.4%** (8후보 majority vote).
- Align-SQL-7B (Qwen2.5-Coder-7B): BIRD-Dev **65.0%**, self-consistency **68.0%**; Spider-Dev **86.7%**.
- 합성 데이터는 SYNSQL에서 필터한 **약 6.4K** — OmniSQL 250만·CodeS 20GB급 코퍼스 대비 데이터 효율.
- 소형 모델 BIRD-Dev 오류의 약 **35%**가 스키마 그라운딩(잘못된 테이블 컬럼·환각 스키마).

## 시사점

- 로컬/소형 NL2SQL 파이프라인은 프롬프트·학습 입력의 스키마와 생성 SQL을 **같은 `table.column` 규약**으로 맞춘다. alias 많은 SQL은 소형 모델에서 테이블-컬럼 결합 거리를 늘린다.
- FK가 스키마에 없는데 JOIN이 있는 DB는 학습/평가에서 제외하는 필터가 논문 전처리에 포함된다 — 불완전 스키마를 그대로 넣으면 join path가 모호해진다.
- 에이전트 다단계(Chase-SQL 등)보다 단일 패스 소형 모델의 지연·비용이 낮고, 정확도는 에이전트 시스템에 못 미칠 수 있다.

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/000_Text-to-SQL-MOC.md]]
- [[wiki/Agents/Text-to-SQL/sLM-for-T2SQL.md]]
- [[wiki/Agents/Text-to-SQL/LuthorSQL-System1-Local-Gate.md]]
- [[wiki/Agents/Text-to-SQL/AV-SQL-Agentic-Views-Spider-2-0.md]]
- [[wiki/Agents/Text-to-SQL/GRPO-for-T2SQL.md]]
