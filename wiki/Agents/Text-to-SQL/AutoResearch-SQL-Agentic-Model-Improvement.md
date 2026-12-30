---
id: autoresearch-sql-agentic-model-improvement
title: "AutoResearch-SQL: 제안 점수보다 적응 실험이 Text-to-SQL 개선을 가른다"
status: canonical
owner: km
updated: "2026-12-30"
last_updated: "2026-12-30"
review_after: "2027-03-30"
sources:
  - https://arxiv.org/abs/2612.41495
  - https://arxiv.org/html/2612.41495
tags: ["Agents", "Text-to-SQL", "NL2SQL", "Autoresearch", "BIRD", "Gemma-4"]
type: wiki
---

# AutoResearch-SQL: 제안 점수보다 적응 실험이 Text-to-SQL 개선을 가른다

Text-to-SQL 모델을 고치려면 문헌을 보고, 예산 안에서 실험을 돌리고, 증거가 쌓이면 계획을 고쳐야 한다. **AutoResearch-SQL** (`arXiv:2612.41495`, 2026-12-24)은 이 전 과정을 LLM 에이전트에게 맡기고, **제안 품질**과 **실제 학습 이득**을 분리해 잰다. 대상 모델은 Gemma 4 12B, 런당 예산 **384 GPU-hour**, 평가는 BIRD-dev. 학습 이득은 같은 추론 절차(의미 계층·프롬프트·디코딩)에서 튜닝 모델과 베이스를 비교한다.

## 1. 워크플로

- 한 반복: Research → Plan → Execute → Evaluate → Analysis. 웹 검색으로 제안을 쓰고, 내부 검증으로 체크포인트를 고른 뒤, 평가 데이터를 보기 **전에** 모델과 추론을 고정하는 것이 기본 프로토콜.
- 제안 품질은 13개 LLM, 학습은 6개 에이전트(Claude / GPT / Grok 계열 + 일부 오픈웨이트). 하네스는 Claude Code + 공유 컨트롤러.
- 적응 계획: 실험마다 측정된 비용과 검증 결과로 계획을 고친다. 연속 반복은 이전 보고서를 쓰되, 매 반복 베이스 가중치에서 다시 시작한다.

## 2. 결과 (논문 보고)

- 고정 계획: 제안 점수가 가장 높았던 두 모델(Sol, Astra)이 각각 EX@1 **−4.24**, **−1.76**pp. Opus는 EX@1 **65.25%** / SC@35 **67.54%**(+0.39 / +1.24). Grok은 내부 검증 후 베이스를 유지.
- 적응 계획 4에이전트는 모두 그리디 EX가 오른다. 고정 계획 대비 GPU를 거의 다 쓰고 실험 수도 늘었다.
- Opus 3반복: EX@1 **65.25 → 66.75 → 69.10**, SC@35 **67.54 → 67.67 → 70.27**. 2회차는 값 검색, 3회차는 식별자 인용과 실행 피드백 수리. 베이스 EX@1도 추론 개선으로 **64.86 → 68.38**.
- 타깃을 키우거나 예산을 768 GPU-hour로 늘려도 최종 정확도가 안정적으로 오르지 않는다. 384 조건이 SC@35 **67.54%**로 192/768보다 높다. BIRD-dev를 계획에 열어 두면 튜닝 EX@1이 **67.47%**까지 오른다 — 벤치 피드백이 연구 결정을 바꾼다.

함의: 자율 연구 에이전트를 쓸 때 제안 루브릭만으로 채택하지 않는다. **같은 추론에서 베이스 대비 이득**을 보고, 계획 수정을 허용한다. 평가 누수는 점수를 올리지만 프로토콜을 바꾼다. 관련: [[wiki/Agents/Text-to-SQL/iCoT-SQL-Internalized-Chain-of-Thought.md]] · [[wiki/Agents/Text-to-SQL/RM-DPO-Structural-Risk-Preference.md]].

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/RM-DPO-Structural-Risk-Preference.md]]
- [[wiki/Agents/Text-to-SQL/iCoT-SQL-Internalized-Chain-of-Thought.md]]
- [[wiki/Agents/Text-to-SQL/Right-Rows-Wrong-Rule-Filter-Recombination.md]]
- [[wiki/Agents/Text-to-SQL/Derivation-SQL-Graph-Example-Retrieval.md]]
- [[wiki/Agents/Text-to-SQL/000_Text-to-SQL-MOC.md]]
