---
id: tunnel-room-jepa-cue-binding-probe
title: "Tunnel Room: JEPA 월드 모델이 위치는 살리고 목적지 단서는 잃는다"
status: canonical
owner: km
updated: "2026-12-30"
last_updated: "2026-12-30"
review_after: "2027-03-30"
sources:
  - https://arxiv.org/abs/2612.42557
  - https://arxiv.org/html/2612.42557
  - https://yashdagade.github.io/jepa_features/
  - https://github.com/YashDagade/jepa_features
tags: ["Models", "RL", "JEPA", "World-Model", "Planning", "Physical-AI", "LeWM"]
type: wiki
---

# Tunnel Room: JEPA 월드 모델이 위치는 살리고 목적지 단서는 잃는다

JEPA는 예측에 불필요한 시각 세부를 잠재에서 버리려 한다. 그런데 **시각적으로 작은 단서**가 행동의 결과를 가르면, 그 세부를 버려도 예측 손실은 거의 안 움직인다. **Tunnel Room** (`arXiv:2612.42557`, 2026-12-26)은 허브와 두 잎 방을 쌍 터널로 잇고, 색·모양 같은 작은 단서가 **어느 목적지로 텔레포트되는지**를 정하게 만든다. 대상은 LeWorldModel(LeWM)이다. 터널이 **어디에 있는지**와 **어디로 이어지는지**가 분리된다.

## 1. 벤치마크

- 에이전트는 허브에서 출발해 잎 방의 목표로 간다. 터널에 들어가면 단서가 가리키는 짝 끝점으로 이동한다. 위치와 단서 배정이 에피소드마다 바뀌므로, 가장 가까운 입구가 틀린 목적지일 수 있다.
- Color(녹/주황), Shape(삼각/마름), Palette(녹/청) 세 변형이 같은 항해를 공유한다. 본문은 Color.
- LeWM은 전문가 궤적 10,000개로 학습. 주 설정은 역동역학(IDM) 보조 목표 + 학습된 공간 `8×8` 집계. 이 수정은 위치 추정과 계획을 크게 올린다. 단서 비대칭 자체는 CLS 복제에서도 남는다.

## 2. 표현·계획 (논문 보고)

- 선형 프로브: 터널 **위치** 평균 MAE **3.83px**, `R²=0.934`. 같은 좌표를 **색으로** 식별하면 MAE **27.40px**, `R²=0.224`. MLP도 위치 `R²=0.885` vs 단서 `0.273`.
- 분리 디코더 재구성은 방 기하와 터널 위치는 남기고, 녹/주황 표지는 두 색의 평균 쪽으로 뭉갠다.
- 계획: 올바른 터널이 가장 가까우면(R1) CEM **80%** / GD **64%**. 올바른 터널이 더 멀면(R2) CEM **16%** / GD **52%**. R2에서 CEM은 Color의 **88%**에서 더 가까운 **틀린** 터널에 먼저 들어간다.
- 색을 맞바꾼 쌍 세계에서, 텔레포트 이후 관측 표현은 크게 갈라지지만 예측 표현은 가깝게 남는다. 모델이 단서 변화를 전혀 못 보는 것은 아니나, 그 차이를 목적지 예측으로 약하게만 전달한다.

함의: 계획 성공만 보면 “위치를 잘 배운 모델”이 단서 바인딩 실패를 가릴 수 있다. LeWM 계열을 평가할 때 **결정에 필요한 작은 단서**를 위치와 따로 프로브한다. 후속 계획 기법과 구별: [[wiki/Models/RL/MV-JEPA-Cross-View-Planning.md]]는 관측 조건 불일치, [[wiki/Models/RL/ECP-JEPA-Execution-Conditioned-Planning.md]]는 stall.

## 🔗 관련 문서

- [[wiki/Models/RL/LeWorldModel-JEPA-2026.md]]
- [[wiki/Models/RL/MV-JEPA-Cross-View-Planning.md]]
- [[wiki/Models/RL/ECP-JEPA-Execution-Conditioned-Planning.md]]
- [[wiki/Models/RL/ST-JEPA-Temporal-Scene-Trajectory-Driving.md]]
- [[wiki/Models/RL/000_RL-MOC.md]]
