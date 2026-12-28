---
id: rm-dpo-structural-risk-preference
title: "RM-DPO: gold SQL·실행 없이 스키마 위험으로 위상 환각을 줄이는 Text-to-SQL"
status: canonical
owner: km
updated: "2026-12-28"
last_updated: "2026-12-28"
review_after: "2027-03-28"
sources:
  - https://arxiv.org/abs/2612.40621
tags: ["Agents", "Text-to-SQL", "NL2SQL", "DPO", "Schema"]
type: wiki
---

# RM-DPO: gold SQL·실행 없이 스키마 위험으로 위상 환각을 줄이는 Text-to-SQL

생성된 SQL이 없는 테이블·컬럼을 쓰거나, 스키마에 없는 조인·끊긴 조인 그래프를 쓰면 **위상 환각**이다. 실행은 되어도 답은 의미 없다. 기존 교정은 gold SQL 또는 후보 실행이 필요한 경우가 많다. **RM-DPO**(`arXiv:2612.40621`, 2026-12-24)는 스키마만으로 구조 위험을 매기고, 같은 질문의 후보끼리 선호 쌍을 만들어 **참조 모델 없이** 오프라인으로 미세조정한다. 추론은 한 번 그리디 디코딩이다.

## 1. 위험 · 쌍 · 목적

- **하드 위험**(스키마만): 없는 테이블/컬럼, 스키마가 지지하지 않는 조인, 끊긴 조인 그래프, 파싱 실패. 하드 위반이 있으면 소프트 위험보다 항상 더 위험하다.
- **소프트 위험**: 조인 엣지 근거(선언 FK vs 컬럼명만), 집계 전 행 중복, 후보 간 테이블 선택 불일치.
- **쌍**: 같은 질문에서 최저 위험 vs 최고 위험(샘플 쌍), 그리고 선호 쿼리를 환각 연산 하나로만 고친 최소 대조 쌍.
- **목적**: 쌍마다 심각도·확실성으로 비율 마진을 보정. DPO 온도 `β`와 런타임 참조 모델이 없다. 유효한 다른 정답 쿼리는 벌하지 않는다.

논문 관찰: BIRD 개발셋에서 Qwen2.5-Coder-7B 예측의 **24.2%**가 심각한 위상 오류, 그중 **73.3%**가 오답. BIRD 학습 분할에서 위상 위반 샘플이 있는 질문의 **71.3%**는 위반 없는 샘플도 같이 낸다 — 구조를 못 쓰는 것이 아니라 **순위를 못 매기는** 경우가 많다.

## 2. 평가 (논문 보고, EX / STHR)

Qwen2.5-Coder-7B(SFT 없음): BIRD EX **50.9 → 57.7**, STHR **8.9%**. Arctic-Text2SQL-R1 BIRD EX 57.8과 0.1 차이(Arctic은 실행 보상). OmniSQL-7B: BIRD EX **63.9 → 67.1**, STHR **16.5% → 7.3%**. T5-Large에서 그래프 기반 GRL-SQL 대비 BIRD EX +4.0, STHR 25.8% → 15.1%. gold SQL SFT 이후에도 BIRD EX 53.1 → 57.0. 온라인 GRPO 대비 GPU 비용 3–5배 절감(논문 보고).

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/iCoT-SQL-Internalized-Chain-of-Thought.md]]
- [[wiki/Agents/Text-to-SQL/Align-SQL-Column-Atomic-Binding.md]]
- [[wiki/Agents/Text-to-SQL/Snowflake-Arctic-Text2SQL-R1.md]]
- [[wiki/Agents/Text-to-SQL/SQLConsensus-Confidence-Estimation.md]]
- [[wiki/Agents/Text-to-SQL/Right-Rows-Wrong-Rule-Filter-Recombination.md]]
- [[wiki/Agents/Text-to-SQL/000_Text-to-SQL-MOC.md]]
