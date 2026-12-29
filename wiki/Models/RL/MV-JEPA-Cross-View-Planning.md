---
id: mv-jepa-cross-view-planning
title: "MV-JEPA: 관측 조건이 어긋나도 계획하는 교차 뷰 월드 모델"
status: canonical
owner: km
updated: "2026-12-29"
last_updated: "2026-12-29"
review_after: "2027-03-29"
sources:
  - https://arxiv.org/abs/2612.39254
  - https://arxiv.org/html/2612.39254
tags: ["Models", "RL", "JEPA", "World-Model", "Planning", "Physical-AI"]
type: wiki
---

# MV-JEPA: 관측 조건이 어긋나도 계획하는 교차 뷰 월드 모델

목표 조건부 계획은 현재 관측과 목표 이미지가 카메라 자세나 배경만 달라도 실패할 수 있다. 월드 모델이 두 관측 조건을 학습 중에 봤어도, 각 뷰의 예측을 **같은 뷰의 다음 상태**에만 맞추면 뷰를 가로지르는 잠재 거리를 직접 제약하지 않는다. **MV-JEPA** (`arXiv:2612.39254`, 2026-12-23)는 동기화된 여러 뷰로 **교차 뷰 예측**을 학습한다. 계획 시점에는 현재 뷰 하나와 목표 이미지 하나만 있으면 된다. 검색·비디오 검색용으로 같은 이름을 쓰는 다른 MV-JEPA(`arXiv:2611.25172`)와는 별개다.

## 1. 교차 뷰 예측

- 궤적마다 `N`개의 동기화 뷰와 한 행동 열이 있다. 뷰 `i`에서 한 번의 행동 조건부 예측을 내고, 그 예측을 **모든 뷰**의 다음 상태 표현에 맞춘다(자기 뷰 포함). `N²`개 쌍의 MSE를 합친다.
- 이 손실은 **합의 예측 항**(각 예측을 뷰 평균 목표로)과 **쌍 정렬 항**(같은 세계 상태의 뷰 간 표현 차이, 가중 1)으로 정확히 분해된다. 별도 정렬 하이퍼파라미터가 없다.
- 정렬 항은 목표를 통과하는 그래디언트로만 인코더를 움직인다. 목표에 stop-gradient를 걸면 정렬 기여가 사라진다.
- 정규화는 LeWM과 같은 SIGReg. 계획기는 바꾸지 않는다 — 예측 잠재와 목표 잠재의 거리로 행동을 고른다.

## 2. 평가 (논문 보고)

세 시뮬 환경(FourRoom 배경 · Push-T 배경 · Cube 카메라 자세), 환경×용량×시드 18조합.

- 불일치 조건 평균 성공: LeWM **1.2%**, 두 뷰 학습+같은 뷰 목표만(Aug) **0.6%**, MV-JEPA **28.6%**. 일치 조건에서 MV-JEPA는 **27.4%**.
- Aug 대비 불일치 이득 **+28.00pp**(18/18 승). 일치 조건 이득은 +4.00pp로 유의하지 않음.
- 같은 뷰만 맞추는 Aug는 각 일치 조건에서 23.4%인데 조건이 어긋나면 0.6% — 조건별로만 평가하면 이 실패를 놓친다.
- Cube `D=192`는 일치 조건에서도 성공이 낮다. 세 뷰 Cube 실험은 단일 시드 탐색.

LeWM 계열 후속: [[wiki/Models/RL/LeWorldModel-JEPA-2026.md]] · [[wiki/Models/RL/ECP-JEPA-Execution-Conditioned-Planning.md]] · [[wiki/Models/RL/ChangeJEPA-Geometric-Change-Space-Planning.md]].

## 🔗 관련 문서

- [[wiki/Models/RL/LeWorldModel-JEPA-2026.md]]
- [[wiki/Models/RL/ECP-JEPA-Execution-Conditioned-Planning.md]]
- [[wiki/Models/RL/LS-JEPA-Long-Short-Term-Latent-Planning.md]]
- [[wiki/Models/RL/Tunnel-Room-JEPA-Cue-Binding-Probe.md]]
- [[wiki/Models/RL/000_RL-MOC.md]]
