---
id: reworldmodel-bidirectional-latent-planning
title: "ReWorldModel: 양방향 잠재 동역학과 역방향 서브골 계획"
status: canonical
owner: km
updated: "2026-12-26"
last_updated: "2026-12-26"
review_after: "2027-03-26"
sources:
  - https://arxiv.org/abs/2612.34388
  - ticket:9a22c9e2-8b9a-4369-8634-1ffe9dda39cd
tags: ["Models", "RL", "JEPA", "World-Model", "Planning", "Physical-AI"]
type: wiki
---

# ReWorldModel: 양방향 잠재 동역학과 역방향 서브골 계획

잠재 월드 모델의 전방 탐색은 목표가 계획 지평 밖에 있으면 급격히 실패한다. **ReWorldModel**(`arXiv:2612.34388`, 2026-12-21)은 LeWorldModel 예측기에 시간 방향 임베딩만 추가해 **다음 잠재와 이전 잠재를 같은 가중치로** 예측하고, 목표에서 무작위 행동을 역방향으로 롤아웃해 서브골을 만든다. 저장된 관측·학습된 거리·별도 서브골 생성기·정책이 필요 없다. 이미 학습된 모델에 역방향 예측기만 붙여도 원 모델은 그대로 둔다.

## 1. 계획

- 역방향 롤아웃 상태를 서브골로 두고, 기존 전방 플래너가 그 서브골을 겨냥한다.
- 같은 모델의 전방 예측과 불일치하는 역방향 상태는 버릴 수 있다(긴 역방향 롤아웃에서 주로 유효).
- 가까운 목표(25스텝)에서는 공식 전방 플래너와 성공률이 학습 분산 안에 있다 — 이득은 **먼 목표**에서 난다.

## 2. 평가 (논문 Table 1, 먼 목표)

동일 예측 예산에서 역방향 서브골 성공률: PushT **68.0%** · Two-Room **82.7%** · Reacher **59.5%** · Cube **56.2%**. 같은 양방향 모델의 공식 전방 플래너는 PushT **45.7%** · Two-Room **51.8%**. 동결 LeWM에 역방향 예측기만 추가해도 PushT **46.0%→65.0%**, Two-Room **37.5%→74.5%**. 9룸 미로에서는 두 방 거리 목표는 거의 도달하나, 네 방 이상은 짧은 역방향 롤아웃이 목표 근방만 덮어 모든 플래너가 어렵다.

## 🔗 관련 문서

- [[wiki/Models/RL/LeWorldModel-JEPA-2026.md]]
- [[wiki/Models/RL/LS-JEPA-Long-Short-Term-Latent-Planning.md]]
- [[wiki/Models/RL/JEPA-TTT-Persistent-Test-Time-Training.md]]
- [[wiki/Models/RL/ChangeJEPA-Geometric-Change-Space-Planning.md]]
- [[wiki/Models/RL/Res-JEPA-Residual-Latent-World-Modeling.md]]
- [[wiki/Models/RL/000_RL-MOC.md]]
