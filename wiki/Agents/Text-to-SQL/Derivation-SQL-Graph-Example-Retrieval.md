---
id: derivation-sql-graph-example-retrieval
title: "Derivation-SQL: SQL 유도 그래프로 few-shot을 고르면 토큰이 절반이다"
status: canonical
owner: km
updated: "2026-12-31"
last_updated: "2026-12-31"
review_after: "2027-03-31"
sources:
  - https://arxiv.org/abs/2612.46600
  - https://arxiv.org/html/2612.46600
tags: ["Agents", "Text-to-SQL", "NL2SQL", "Few-shot", "BIRD", "Spider"]
type: wiki
---

# Derivation-SQL: SQL 유도 그래프로 few-shot을 고르면 토큰이 절반이다

Text-to-SQL few-shot은 질문 의미 유사도로 예시를 고르는 경우가 많다. 질문 문장이 비슷해도 SQL이 서로의 확장일 수 있고, 반대로 SQL이 유도 관계가 없어도 질문이 가까울 수 있다. 구조 기반 검색은 먼저 SQL을 생성해야 해서 추론 비용이 붙는다. **Derivation-SQL** (`arXiv:2612.46600`, 2026-12-29, HKBU)은 학습 SQL을 서브쿼리로 분해해 **유도 그래프(DG)**를 만들고, 질문만으로 같은 공간에 매핑하는 **DGE**로 구조적으로 가까운 예시를 고른다.

## 1. 방법

- SQL 연산을 역실행 순으로 벗겨 유효 서브쿼리를 만들고, “한 연산 추가로 얻어진다”는 유향 간선으로 DG를 잇는다. 질문이 없는 노드에는 LLM이 질문을 생성한다. few-shot 후보 풀이 커진다.
- DGE는 텍스트·SQL·하이브리드 세 뷰로 노드를 인코딩한다. 온라인에서는 사용자 질문만 공유 인코더(all-MiniLM-L6-v2)로 넣고 ANNS로 검색한다. 예측 SQL을 먼저 만들지 않는다.
- 검색된 예시와 스키마 링킹을 프롬프트에 넣어 ICL로 SQL을 생성한다. LLM은 교체 가능하다.

## 2. 결과 (논문 보고)

- BIRD-Dev GPT-4o: Easy/Moderate/Challenging/All EX **77.08 / 66.16 / 64.14 / 72.56**, 토큰 **11.38K**, 비용 **USD 0.031**/문항. 저자들은 이보다 EX가 높은 베이스라인이 토큰을 **최소 2배** 쓴다고 적는다. DeepEye-SQL보다 약간 낮지만 토큰은 약 절반.
- Gemini-2.5-pro All EX **71.64**, Gemini-2.5-flash **65.78**, Qwen3-Coder-30B **63.89**.
- Spider-Test: ICL 베이스라인과 근접. Gemini-2.5-pro가 ICL 중 DeepEye-SQL·MCS-SQL에 조금 못 미친다.
- Gemini-2.5-flash SDS ablation: 전체 BIRD **71.1** / Spider **85.48**. few-shot 제거 시 −2.99 / −2.97. DGE를 BERT로 바꾸면 −2.66 / −1.65. 예시 수는 BIRD-SDS에서 **3**이 균형점.

함의: few-shot 검색을 질문 임베딩만으로 두지 말고, **SQL 유도 관계**를 오프라인 그래프에 심어 두면 온라인 비용 없이 예시 품질이 오른다. 벤치 EX만 보지 말고 토큰·비용을 같이 본다. 관련: [[wiki/Agents/Text-to-SQL/AutoResearch-SQL-Agentic-Model-Improvement.md]] · [[wiki/Agents/Text-to-SQL/Right-Rows-Wrong-Rule-Filter-Recombination.md]].

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/AutoResearch-SQL-Agentic-Model-Improvement.md]]
- [[wiki/Agents/Text-to-SQL/iCoT-SQL-Internalized-Chain-of-Thought.md]]
- [[wiki/Agents/Text-to-SQL/RM-DPO-Structural-Risk-Preference.md]]
- [[wiki/Agents/Text-to-SQL/000_Text-to-SQL-MOC.md]]
