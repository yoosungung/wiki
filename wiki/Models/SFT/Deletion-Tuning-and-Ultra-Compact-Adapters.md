---
title: "Deletion Tuning 및 초소형 어댑터 (GCMP) 기반 사후학습"
tags: [SFT, Post-Training, Deletion-Tuning, GCMP, Continual-Learning, LoRA]
created: "2026-12-15"
updated: "2026-12-15"
last_updated: "2026-12-15"
sources:
  - "https://arxiv.org/abs/2611.10866"
  - "https://github.com/agentic-learning-ai-lab/deleting-weights"
  - "https://huggingface.co/blog/thousandml/cq-gcmp-4bit-finetuning"
  - "https://github.com/thousandml/training-factory"
---

# Deletion Tuning 및 초소형 어댑터 (GCMP) 기반 사후학습

가중치 값을 수정하거나 새로운 저랭크 행렬을 더하는 기존 LoRA/SFT/RL 방식과 달리, **가중치의 극소수만 0으로 삭제(Bitmask)**하거나 **초소형 어댑터**로 풀 파인튜닝에 필적하는 성능과 망각 억제(Continual Learning)를 달성하는 기법들이다.

## 1. Deletion Tuning (가중치 삭제 기반 사후학습)

- **논문**: *The Surprising Effectiveness of Deleting Weights in LLM Post-Training* ([arXiv:2611.10866](https://arxiv.org/abs/2611.10866))
- **코드**: [agentic-learning-ai-lab/deleting-weights](https://github.com/agentic-learning-ai-lab/deleting-weights) (GRPO, SFT, On-Policy Self-Distillation 지원)

### 작동 원리
1. MLP Gate Projection의 각 가중치마다 학습 가능한 점수(trainable score)를 부여한다.
2. 각 가중치에 $\sigma(\text{score})$를 곱하며, 학습이 진행됨에 따라 시그모이드가 날카로워져 최종적으로 **이진 유지/삭제 스위치(0 또는 1)**로 수렴한다.
3. 전체 파라미터 중 **0.05% 미만**만 0으로 마스킹하며, 학습된 결과물은 **압축된 비트마스크(bitmask)** 형태로 저장되어 RL용 rank-1 LoRA보다도 작다.

### 성능 및 트레이드오프
- **성능**: Llama 3 8B 기준 GSM8K가 **60.3% → 83.6%**로 상승(풀 파인튜닝 83.2% 상회). Qwen2.5 14B 및 Qwen3-30B-A3B 수학 태스크에서도 풀 파인튜닝과 동등한 성능을 보였다(단, 초소형 모델에서는 효과가 상대적으로 약함).
- **망각 저항성**: 기존 LoRA/GCMP가 TruthfulQA에서 약 2.5점 하락한 반면, Deletion Tuning은 베이스 모델 대비 **1점 이내**의 차이만 보여 **지속 학습(Continual Learning)**에 유리하다.
- **학습 메모리**: Gate 가중치당 스코어를 유지해야 하므로 학습 중 메모리 사용량은 LoRA(저렴)와 풀 파인튜닝(고가)의 중간 수준이다.

## 2. GCMP (4-bit 초소형 LoRA 대체 어댑터)

- **공개**: ThousandML ([블로그](https://huggingface.co/blog/thousandml/cq-gcmp-4bit-finetuning) / [GitHub: thousandml/training-factory](https://github.com/thousandml/training-factory))
- **특징**: LoRA `r=32` 대비 **55배 작은 어댑터** 크기.
  - Qwen3.8-27B 기준 학습 파라미터를 ~159M에서 **2.9M**으로 축소(어댑터 크기 ~320 MB → **~11 MB**).
  - GSM8K, MMLU, SQuAD 등 9개 벤치마크에서 LoRA와 동등한 성능을 기록하면서 학습 메모리도 소폭 절감한다.

## 3. 관련 문서
- [[wiki/Models/SFT/000_SFT-MOC.md]]
- [[wiki/Models/RL/000_RL-MOC.md]]
