---
id: merit-dual-level-memory-retrieval
title: "MERIT: Dual-Level Long-Term Memory Retrieval for Text-to-SQL Agents"
status: canonical
owner: km
updated: "2026-12-13"
last_updated: "2026-12-13"
review_after: "2027-03-13"
sources:
  - https://arxiv.org/abs/2606.00547
  - ticket:175eb4f0-398a-4358-b6c1-fb31069ea5c2
tags: ["Agents", "Text-to-SQL", "NL2SQL", "MERIT", "Memory", "RL"]
type: "wiki"
---

# MERIT: Dual-Level Long-Term Memory Retrieval for Text-to-SQL Agents

**MERIT**([arXiv:2606.00547](https://arxiv.org/abs/2606.00547), v2 2026-10)는 multi-turn Text-to-SQL 에이전트에서 **에피소드 단위·턴 단위** 장기 메모리를 각각 **학습된 검색 정책(RL)** 으로 고른다. 정적 유사도나 최종 성공만으로 단일 horizon 검색하는 한계를 겨냥한다.

## 핵심 메커니즘

1. **Episode-level memory**: 전역 전략 가이드(초기 planning에 유용).
2. **Turn-level memory**: 로컬·상태 조건 실행 지원; Process Reward Model로 중간 감독이 약한 턴 검색을 학습.
3. **Dynamic multi-horizon**: 단계마다 유용한 메모리가 다르다는 전제 — planning vs execution horizon 분리.
4. **전이**: BIRD-Interact에서 성공률↑·평균 turn↓; Spider2-Snow 전이도 양성(벤치별 튜닝 없음, 저자 보고).

## 공장 시사점

- MEM-SQL(검증 SQL 이력·coverage gate)·AgentSM(궤적 semantic memory)과 축이 다름 — MERIT는 **검색 정책 자체**를 RL로 맞춘다.
- 공장 에이전트 catch-up/티켓 코멘트 재사용 시에도 “전역 brief vs 현재 단계 로컬 증거”를 분리해 retrieve하는 패턴으로 참고.

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/000_Text-to-SQL-MOC.md]]
- [[wiki/Agents/Text-to-SQL/MEM-SQL-History-Aware-Memory.md]]
- [[wiki/Agents/Text-to-SQL/AgentSM-Semantic-Memory-Text-to-SQL.md]]
- [[wiki/Agents/Text-to-SQL/AskWise-Execution-Guided-Clarification.md]]
