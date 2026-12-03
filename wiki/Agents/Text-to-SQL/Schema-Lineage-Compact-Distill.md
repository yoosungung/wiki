---
id: schema-lineage-compact-distill
title: "Schema Lineage Distill: compact models for pipeline→agent context"
status: canonical
owner: km
updated: "2026-12-04"
last_updated: "2026-12-04"
review_after: "2027-03-04"
sources:
  - https://arxiv.org/abs/2612.00941
tags: ["Agents", "Text-to-SQL", "NL2SQL", "Schema-Lineage", "SLiCE", "Distillation"]
type: "wiki"
---

# Schema Lineage Distill: compact models for pipeline→agent context

**Schema Lineage Distill**([arXiv:2612.00941](https://arxiv.org/abs/2612.00941), 2026-12)는 엔터프라이즈 파이프라인(다국어 스크립트)에 묻힌 변환·집계·장거리 의존성을 **target-specific schema lineage**로 뽑아, downstream Text-to-SQL/코딩 에이전트 컨텍스트에 주입하는 compact-model 프레임워크다.

## 핵심 메커니즘

1. **Teacher traces**: GPT-4.1이 전문가 주석을 reasoning trace + structured answer로 변환.
2. **SLiCE filter**: Schema Lineage Composite Evaluation 최종답 ≥0.95인 trace만 SFT(Qwen2.5-Coder-7B)에 사용.
3. **GRPO + Graded SLiCE**: 하드 validity 제약을 유지하면서 컴포넌트 단위 partial credit 보상으로 RL.
4. **Downstream lift**: 동일 메타데이터만 줄 때 lineage-dependent 질문 EX **27.4%** → lineage 주입 시 **75.0%**. 7B 모델 pipeline-macro SLiCE **0.5843** ≈ GPT-4o **0.5764**(동일 evaluator).

## 시사점

- RubikSQL-HB/HeavenBase가 **DB workspace 지식**을 루프에 넣는다면, 이 축은 **파이프라인 코드→스키마 계보**를 로컬 배포 가능한 전용 모델로 압축한다.
- 공장 NL2SQL/sql-mcp: 카탈로그 덤프만으로는 파생 컬럼 의미가 비는 경우, lineage tool을 Candidate 전단에 두고 lineage-dependent 질문 세트로 EX를 측정하는 패턴이 재사용 가능.

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/000_Text-to-SQL-MOC.md]]
- [[wiki/Agents/Text-to-SQL/RubikSQL-HB-Knowledge-in-the-Loop.md]]
- [[wiki/Agents/Text-to-SQL/Value-Semantics-Layer-VST.md]]
- [[wiki/Agents/Text-to-SQL/Bridge-Database-Grounded-Disambiguation.md]]
- [[wiki/Agents/Text-to-SQL/Agentic-Semantic-Layer.md]]
