---
title: "VPO (Vector Policy Optimization): 다양성 보존 다중 후보 RL"
tags: [RL, VPO, GRPO, Test-Time-Compute, Diversity, Lexicase-Selection]
created: "2026-12-15"
updated: "2026-12-15"
last_updated: "2026-12-15"
sources:
  - "https://arxiv.org/abs/2605.22817"
  - "https://github.com/ryanboldi/vpo"
---

# VPO (Vector Policy Optimization): 다양성 보존 다중 후보 RL

**Vector Policy Optimization (VPO)**는 MIT와 Sakana AI 연구진이 NeurIPS 2026에서 발표한 강화학습 사후학습(RL Post-Training) 기법이다. 기존 스칼라 보상 기반 RL([[wiki/Models/RL/DeepSeek-R1-GRPO-Implementation.md|GRPO]] 등)이 단일 정답에 확률을 집중시켜 출력 다양성이 붕괴되는 문제를 해결하기 위해, 유전 알고리즘의 **Lexicase Selection** 원리를 도입하여 테스트 타임 탐색(Test-Time Search) 성능을 극대화한다.

## 1. 핵심 메커니즘 (2단계)

1. **연속 생성 (Multi-Answer Rollout)**:
   - 프롬프트당 1개의 답만 생성하는 대신, 단일 출력 컨텍스트 내에서 **서로 다른 전략을 가진 $K$개(예: 3개)의 답안**을 연달아 생성한다.
   - 2번·3번 답안 생성 시 직전 답안을 컨텍스트로 직접 참조하므로 의도적으로 다른 공략법을 시도할 수 있다.
2. **벡터 보상 + 난수 심플렉스 가중치 (Randomized Scalarization)**:
   - 컴파일러, 단위 테스트 통과 여부, 도구 호출 세부 항목 등 검증기(Verifier)가 산출한 **다차원 벡터 보상**을 고정 비율로 평균 내지 않는다.
   - 대신 합이 1이 되는 난수 가중치 벡터 100개를 샘플링하고, 각 가중치 조합마다 $K$개 답안 중 **최고점($\max$)**을 취한 뒤 평균을 계산한다.
   - 단순 내적 연산이므로 추가 연산 오버헤드는 전체 학습 시간의 **약 0.01%** 수준에 불과하다.
   - 3개 답안이 모두 동일할 경우 최고점 포트폴리오 이점이 사라져 점수가 낮아지므로, 모델은 1번(A 조건 특화), 2번(B 조건 특화), 3번(C 조건 특화)처럼 **파레토 프론티어(Pareto Frontier) 상에 분산된 포트폴리오**를 출력하도록 유도된다.

## 2. 주요 실험 결과

| 벤치마크 / 도메인 | 비교 지표 | GRPO (기존) | VPO (제안) | 비고 |
| :--- | :--- | :---: | :---: | :--- |
| **MuSiQue** (멀티홉 추론) | 3개 샘플 중 고유 보상 벡터 비율 | 10.8% | **85.3%** | 베이스 모델 45.4% 대비 급상승 |
| **MuSiQue** (멀티홉 추론) | 최종 정확도 (`F1@30`) | 0.447 | **0.678** | +23.1%p 향상 |
| **LiveCodeBench** (279문항) | `pass@30` (Qwen2.5-Coder-7B) | ~50% | **~63%** | 샘플링 온도 1.5 / 3배 롤아웃 GRPO 상회 |
| **OpenEvolve** (최고난도 32문항) | 200회 진화 탐색 해결 수 | 0 / 32 | **4 / 32** | 미완성 엣지 케이스 전략 보존 효과 |

## 3. 적용 경계 및 한계 (When NOT to Use)

- **단발성 응답(`pass@1`) 불리**: 확률 질량을 여러 전략으로 분산시키고 한 번에 여러 후보를 생성하므로 지연 시간(Latency)이 증가하며, 첫 번째 답안 단독 정확도는 GRPO보다 낮다.
- **고상관 보상 환경 무효**: 일반 대화 선호도(예: UltraFeedback, 세부 지표 간 상관계수 ~0.95)처럼 보상 차원들이 함께 오르내리는 환경에서는 스칼라 보상과 실질적으로 동일하여 GRPO를 이기지 못한다.
- **전제 조건**: 추론 시점에 다수 후보를 검증할 수 있는 **결정론적 검증기(Verifier: 컴파일러, 테스트 러너, 샌드박스)**가 존재하는 환경에서만 유효하다.

## 4. 참고 및 구현 링크
- 논문: [arXiv:2605.22817](https://arxiv.org/abs/2605.22817)
- 공식 코드: [github.com/ryanboldi/vpo](https://github.com/ryanboldi/vpo)
- 관련 문서: [[wiki/Models/RL/DeepSeek-R1-GRPO-Implementation.md]], [[wiki/Models/RL/000_RL-MOC.md]]
