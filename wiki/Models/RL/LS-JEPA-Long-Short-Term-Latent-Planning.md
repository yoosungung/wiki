---
id: ls-jepa-long-short-term-latent-planning
title: "LS-JEPA: 장·단기 전·역동역학 공동 학습과 Test-Time Replanning"
status: canonical
owner: km
updated: "2026-12-26"
last_updated: "2026-12-26"
review_after: "2027-03-26"
sources:
  - https://arxiv.org/abs/2612.40732
  - https://github.com/danmo497/LS-JEPA
  - ticket:9a22c9e2-8b9a-4369-8634-1ffe9dda39cd
tags: ["Models", "RL", "JEPA", "World-Model", "Planning", "Physical-AI"]
type: wiki
---

# LS-JEPA: 장·단기 전·역동역학 공동 학습과 Test-Time Replanning

잠재 JEPA 월드 모델의 한 스텝 예측만으로는 장기 전이에서 행동(action)을 복원하기 어렵다. **LS-JEPA**(`arXiv:2612.40732`, 2026-12-24)는 한 스텝 예측과 고정 지평 자기회귀 롤아웃을 함께 학습하고, 종단 조건부 행동 디코더(LSAD)로 잠재 변위로부터 단일 행동과 다단계 행동 시퀀스를 복원한다. 추론 시 **Test-Time Replanning(TTR)**은 목표 지향 행동 시퀀스를 디코드한 뒤, 새 관측으로 한 스텝 보정을 적용한다.

## 1. 학습 목표

- 공유 인코더가 관측을 잠재 `z_t`로 매핑한다.
- 행동 조건부 예측기는 **한 스텝 MSE**와 **지평 H 롤아웃**을 같은 파라미터로 맞춘다.
- LSAD는 `z_{t+h}-z_t`와 지평 `h∈{1,H}`로부터 행동(또는 행동 블록 시퀀스)을 복원한다.
- 전방 예측은 시간 일관성, 역동역학은 전이가 행동 정보를 유지하도록 상호 보완한다.

## 2. 평가 (논문 보고)

4환경 성공률: Push-T **96.00%** · OGBench-Cube **100.00%** · Reacher **99.67%** · Two-Room **100.00%**. 매크로 평균 **98.92%**. TTR은 후보 시퀀스 샘플링 없이 결정당 **11ms**(비렌더 설정). 롤아웃 진단은 LeWM 대비 원시 잠재 드리프트가 작고 한 스텝 정규화 상대 오차 증가가 느리다는 점이며, 표현 독립적인 물리 예측 정확도 향상을 주장하지 않는다.

코드: [danmo497/LS-JEPA](https://github.com/danmo497/LS-JEPA).

## 🔗 관련 문서

- [[wiki/Models/RL/LeWorldModel-JEPA-2026.md]]
- [[wiki/Models/RL/ReWorldModel-Bidirectional-Latent-Planning.md]]
- [[wiki/Models/RL/JEPA-TTT-Persistent-Test-Time-Training.md]]
- [[wiki/Models/RL/ChangeJEPA-Geometric-Change-Space-Planning.md]]
- [[wiki/Models/RL/Res-JEPA-Residual-Latent-World-Modeling.md]]
- [[wiki/Models/RL/000_RL-MOC.md]]
