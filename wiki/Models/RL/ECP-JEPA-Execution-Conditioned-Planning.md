---
id: ecp-jepa-execution-conditioned-planning
title: "ECP: 실행 이력으로 잠재 월드 모델 stall을 끊는 계획"
status: canonical
owner: km
updated: "2026-12-28"
last_updated: "2026-12-28"
review_after: "2027-03-28"
sources:
  - https://arxiv.org/abs/2612.37206
  - https://arxiv.org/html/2612.37206
  - https://ecp-jepa.github.io/
  - https://github.com/Celveen/ECP-JEPA
tags: ["Models", "RL", "JEPA", "World-Model", "Planning", "Physical-AI"]
type: wiki
---

# ECP: 실행 이력으로 잠재 월드 모델 stall을 끊는 계획

잠재 월드 모델 플래너는 목표까지의 예측 거리만 보고 재계획한다. 목표가 남아 있는데 최근 잠재 이동이 거의 없으면, 같은 관측에서 같은 비용을 다시 최소화해 실패한 행동을 반복한다. 논문은 이 폐루프 한계주기를 **stall**이라고 부른다. **Execution-Conditioned Planning (ECP)** (`arXiv:2612.37206`, 2026-12-22, v2 2026-12-24)는 월드 모델 가중치와 행동 최적화기는 그대로 두고, 실행 이력으로 계획 목적만 고친다. 학습 파라미터를 추가하지 않는다.

## 1. 목적 보정

- **stall 검출**: 최근 `W` 스텝의 순 잠재 변위를 남은 목표 거리로 나눈 비율. 움직임이 커도 제자리면 stall이다.
- **정체 기억 `S`**: 검출된 stall 관측 주변에 컴팩트 지지 반발 비용을 둔다. 반경은 목표 거리보다 작게 잡아 **목표는 벌점하지 않는다**.
- **임시 목표 재가중 `P`**: stall 직후 세 번의 계획에서 미완 고유수용(proprioceptive) 목표 항의 가중을 올린다. stall이 없으면 기본 목적과 같다.
- **온라인 적응**: AdaJEPA처럼 실행 중 가중치를 갱신하면, 학습 손실이 줄지 않을 때까지 보정을 미루는 게이트를 쓸 수 있다. 그 전 stall도 기억에는 남긴다.
- **학습 데이터**: DART·AdaJEPA를 따라 물체 쪽으로 살짝 치우친 행동에 가우시안 노이즈를 섞고, 접촉이 난 궤적만 남긴다. 목적 함수(Temporal Straightening)는 바꾸지 않는다.

## 2. 평가 (논문 보고)

PushObj: 동결 ResNet 월드 모델 **43.7% → 72.3%**(+28.6pp). 같은 조건에서 온라인 적응 AdaJEPA(69.4%)보다 높고, AdaJEPA+ECP는 **77.7%**. PushT는 시각 이동 6종 평균 **63.7%**(최강 베이스라인 대비 +7.4pp). Maze 항법은 회귀 없이 개선, DINO-WM Rope Chamfer 거리 **-30.2%**. 같은 보정을 상시 적용하거나 탐색만 깊게 하면 원래 성공하던 에피소드가 깨지고, stall 시에만 켜면 그 손실이 없었다(초록·본문 보고).

코드: [Celveen/ECP-JEPA](https://github.com/Celveen/ECP-JEPA). 프로젝트: [ecp-jepa.github.io](https://ecp-jepa.github.io/).

## 🔗 관련 문서

- [[wiki/Models/RL/LeWorldModel-JEPA-2026.md]]
- [[wiki/Models/RL/Res-JEPA-Residual-Latent-World-Modeling.md]]
- [[wiki/Models/RL/ChangeJEPA-Geometric-Change-Space-Planning.md]]
- [[wiki/Models/RL/LS-JEPA-Long-Short-Term-Latent-Planning.md]]
- [[wiki/Models/RL/MV-JEPA-Cross-View-Planning.md]]
- [[wiki/Models/RL/000_RL-MOC.md]]
