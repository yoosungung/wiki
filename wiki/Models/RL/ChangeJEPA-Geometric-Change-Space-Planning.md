---
id: changejepa-geometric-change-space-planning
title: "ChangeJEPA: 기하 변화 공간에서 학습·계획하는 월드 모델"
status: canonical
owner: km
updated: "2026-12-27"
last_updated: "2026-12-27"
review_after: "2027-03-27"
sources:
  - https://arxiv.org/abs/2612.32781
  - https://github.com/1e12Leon/ChangeJEPA
  - ticket:250ebe1a-f42a-4ec3-a76d-03feee08ccaf
tags: ["Models", "RL", "JEPA", "World-Model", "Planning", "Physical-AI"]
type: wiki
---

# ChangeJEPA: 기하 변화 공간에서 학습·계획하는 월드 모델

JEPA는 픽셀을 추상화하지만, 미래 임베딩을 예측하면 행동 결과와 무관한 정적 장면 특징을 재현하는 데 용량을 쓸 수 있다. **ChangeJEPA**(`arXiv:2612.32781`, 2026-12-20)는 기하 계획 과제 일부에서 **과제 관련 변화만 예측해도** 전체 미래 상태 예측과 같은 계획 순위·최적 결정을 회복할 수 있음을 보이고, 학습과 계획을 같은 변화 공간에서 수행한다.

## 1. 학습 · 계획

- 학습: RGB 궤적에서 위치·각도·겉보기 크기의 **누적 변화**만 예측한다. 지평은 5/10/15/20/25 스텝.
- 계획: 현재·목표 이미지의 원하는 변화를 재고, 예측 효과가 그 변화에 가까운 행동 시퀀스를 고른다. 지평당 스칼라 **2–6개**.
- LeWM 시각·행동 인코더는 동결하고 변화 예측기만 학습한다. CEM, 에피소드당 최대 50 스텝.

## 2. 평가 (논문 보고)

4환경 평균 성공률 **90.61%**(±0.84). TwoRoom **99.78%** · PushT **88.44%** · Reacher **88.22%** · Cube **86.00%**. Fast-LeWM 90.50%, LeWM 85.75%와 비교. 환경별 학습 파라미터는 약 9.2만–10.1만.

코드: [1e12Leon/ChangeJEPA](https://github.com/1e12Leon/ChangeJEPA) (논문 기준 공개 예정).

## 🔗 관련 문서

- [[wiki/Models/RL/LeWorldModel-JEPA-2026.md]]
- [[wiki/Models/RL/LS-JEPA-Long-Short-Term-Latent-Planning.md]]
- [[wiki/Models/RL/Res-JEPA-Residual-Latent-World-Modeling.md]]
- [[wiki/Models/RL/000_RL-MOC.md]]
