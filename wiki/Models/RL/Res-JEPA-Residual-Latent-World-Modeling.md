---
id: res-jepa-residual-latent-world-modeling
title: "Res-JEPA: 잔차 잠재 동역학으로 시각 목표 계획"
status: canonical
owner: km
updated: "2026-12-27"
last_updated: "2026-12-27"
review_after: "2027-03-27"
sources:
  - https://arxiv.org/abs/2612.30832
  - ticket:250ebe1a-f42a-4ec3-a76d-03feee08ccaf
tags: ["Models", "RL", "JEPA", "World-Model", "Planning", "Physical-AI"]
type: wiki
---

# Res-JEPA: 잔차 잠재 동역학으로 시각 목표 계획

잠재 월드 모델은 흔히 미래 잠재 전체 `z_{t+T}`를 예측한다. 배경·외형은 거의 그대로인데 과제 진행을 가르는 행동 유발 변화가 그 안에 섞인다. **Res-JEPA**(`arXiv:2612.30832`, 2026-12-18)는 현재 표현을 유지하고 행동 조건부 잠재 잔차만 예측한다: `ẑ_{t+T} = z_t + Δẑ_t`.

## 1. 학습 목표

- **잔차 동역학**: 인과 Transformer 예측기가 T스텝 잔차를 낸다. ViT-Tiny, 잠재 192차원.
- **Dual-Residual Action Grounding**: 관측 잠재 차이와 예측 잔차 양쪽에서 실행 행동을 복원한다(Delta-JEPA의 잠재차 디코딩을 잔차로 확장).
- **Vision-Driven Dual-Level Physical Grounding**: 관측 잠재는 물리 상태, 예측 잔차는 물리 상태 변화로 감독. 특권 정보 없이 시각(필요 시 깊이)에서 목표를 만든다. 보조 감독은 학습에만 적용.

## 2. 평가 (논문 보고)

4벤치 평균 **92.20%**. OGBench-Cube **95.40%**(Delta-JEPA 대비 +16.13pp) · Push-T **89.40%** · Reacher **84.00%** · Two-Room **100.00%**. Delta-JEPA 대비 평균 +4.78pp, LeWM 대비 +12.82pp. 잔차만 바꾸고 PRAG·PTG를 빼면 Direct 예측과 비슷하다(89.00% vs 88.80%) — 잔차 이득은 예측 잔차 감독과 함께일 때 크다.

## 🔗 관련 문서

- [[wiki/Models/RL/LeWorldModel-JEPA-2026.md]]
- [[wiki/Models/RL/ChangeJEPA-Geometric-Change-Space-Planning.md]]
- [[wiki/Models/RL/LS-JEPA-Long-Short-Term-Latent-Planning.md]]
- [[wiki/Models/RL/ECP-JEPA-Execution-Conditioned-Planning.md]]
- [[wiki/Models/RL/000_RL-MOC.md]]
