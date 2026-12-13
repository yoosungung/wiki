---
id: enterprisemem-bench-multi-turn-memory
title: "EnterpriseMem-Bench: Multi-Turn Text-to-SQL Memory Architectures"
status: canonical
owner: km
updated: "2026-12-14"
last_updated: "2026-12-14"
review_after: "2027-03-14"
sources:
  - https://arxiv.org/abs/2605.26394
  - ticket:45b4ccee-108e-497c-bb3e-eea9e6c1e832
tags: ["Agents", "Text-to-SQL", "NL2SQL", "Memory", "Benchmark", "EnterpriseMem-Bench"]
type: "wiki"
---

# EnterpriseMem-Bench: Multi-Turn Text-to-SQL Memory Architectures

**EnterpriseMem-Bench**([arXiv:2605.26394](https://arxiv.org/abs/2605.26394), v1 2026-05)는 multi-turn Text-to-SQL에서 **working / episodic / semantic** 메모리 기여를 분리 측정하는 벤치·실증 연구다. 단일 턴 벤치가 과대평가하는 격차를 겨냥한다.

## 핵심 결과

1. **Stateless collapse**: memory-critical 턴에서 프론티어 모델 5종이 3턴째 실행 정확도 0 (extended reasoning 포함).
2. **Working window가 최대 단일 이득**: 2-turn working memory; episodic·semantic은 모델·데이터셋 의존·자주 음수 → 복잡도≠단조 향상.
3. **EnterpriseMem-Bench**: 300 session · 1,400 turn · BIRD 금융 · SEC EDGAR(Fortune 500×20) · Northwind; 턴별 memory-critical 플래그 + 프로그램적 GT.
4. **MBS (Memory Benefit Score)**: stateless 대비 정규화한 턴 단위 진단 지표.
5. **모델 특이 회귀**: SEC EDGAR에서 Claude Sonnet 4.6이 4.5/Opus 4.6 대비 17–33pp 열세(재현·reasoning 후에도 유지, 저자 보고).

## 공장 시사점

- MERIT(검색 정책 RL)·AgentSM(궤적 semantic memory)과 축이 다름 — 여기는 **아키텍처 ablation + 벤치 계측**.
- 티켓/코멘트 컨텍스트에 “직전 2턴 working”을 우선하고, episodic/semantic 확장은 측정 없이 붙이지 말 것(음수 이득 가능).

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/000_Text-to-SQL-MOC.md]]
- [[wiki/Agents/Text-to-SQL/MERIT-Dual-Level-Memory-Retrieval.md]]
- [[wiki/Agents/Text-to-SQL/AgentSM-Semantic-Memory-Text-to-SQL.md]]
- [[wiki/Agents/Text-to-SQL/MEM-SQL-History-Aware-Memory.md]]
