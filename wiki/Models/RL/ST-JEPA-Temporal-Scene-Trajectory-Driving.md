---
id: st-jepa-temporal-scene-trajectory-driving
title: "ST-JEPA: 계획 토큰을 인코더에 넣고 JEPA로 자율주행 표현을 학습한다"
status: canonical
owner: km
updated: "2026-12-31"
last_updated: "2026-12-31"
review_after: "2027-03-31"
sources:
  - https://arxiv.org/abs/2612.45081
  - https://arxiv.org/html/2612.45081
tags: ["Models", "RL", "JEPA", "World-Model", "Autonomous-Driving", "Physical-AI", "V-JEPA"]
type: wiki
---

# ST-JEPA: 계획 토큰을 인코더에 넣고 JEPA로 자율주행 표현을 학습한다

ViT 기반 E2E 주행 플래너는 궤적 질의를 시각 특징 추출 **이후**에만 넣는 경우가 많다. 그러면 계획 의도가 인코딩 중의 표현 학습과 섞이지 않는다. 압축 토큰 변형은 장면 토큰을 궤적·점수 목표로만 맞추고, 잠재 표현 자체에는 자기지도가 없다. **ST-JEPA** (`arXiv:2612.45081`, 2026-12-28, ICLR 2027 수락 표기)는 DrivoR 플래너 인터페이스를 유지한 채, 장면·궤적 토큰을 백본 안에 넣고 JEPA 두 경로로 그 병목을 보강한다.

## 1. 방법

- 카메라마다 장면 토큰과 ego 조건 궤적 토큰을 패치와 함께 **첫 블록 앞**에 붙인다. 선택된 깊이에서 같은 카메라의 토큰을 여러 프레임에 걸쳐 temporal global-register attention으로 갱신한 뒤 원래 위치로 되돌린다. 플래너는 최신 프레임 토큰만 쓴다.
- 학습 전용 online JEPA: 마스크된 관측에서 장면·궤적 토큰을 예측하고, 타깃은 마스크 없는 입력의 EMA teacher. 추론 시 teacher·predictor는 제거한다.
- 주행 영상 V-JEPA 2 분기: 시공간 잠재를 장면 토큰으로 투영·집계해 플래너 메모리에 융합. 이 분기는 추론에도 남는다. 저해상도 시각 프롬프트는 두 JEPA 경로의 사전학습에 쓴다.
- 궤적 decoder·scorer와 계획 손실은 DrivoR과 같다. 바뀌는 것은 표현 구성과 JEPA 감독뿐이다.

## 2. 결과 (논문 보고)

- NAVSIM-v1 navtest: 85k **94.85** PDMS · 103k **95.37** PDMS. 보고된 DrivoR 대비 +1.72 / +1.67.
- NAVSIM-v2 Test: **91.8** EPDMS (DrivoR 90.5, +1.3). NC·DAC·DDC·EP·TTC에서 비교 방법 중 최고.
- HUGSIM 345 시나리오 zero-shot: RC-Avg **51.9** · HD-Avg **43.9** (DrivoR 49.8 / 35.7).
- 85k 누적 ablation: 재현 DrivoR **92.75** → temporal attention 93.23 → 궤적 토큰 93.55 → online token JEPA 94.08 → 주행 영상 JEPA **94.85**. in-backbone fusion이 post-backbone concat(93.01)보다 낫고, 토큰 타깃이 패치 타깃보다 낫다. 주행 도메인 V-JEPA가 일반 ViT-L(+0.05)·일반 V-JEPA(+0.07)보다 크다(+0.57, 프롬프트 포함 +0.77).

함의: 계획 토큰을 인코더에 넣고, 그 병목에 JEPA 자기지도를 직접 걸면 압축 표현의 시간·계획 정렬이 오른다. LeWM 계열 잠재 계획([[wiki/Models/RL/Tunnel-Room-JEPA-Cue-Binding-Probe.md]])과 달리, 여기서 JEPA는 **E2E 주행 표현**의 학습 신호다.

## 🔗 관련 문서

- [[wiki/Models/RL/LeWorldModel-JEPA-2026.md]]
- [[wiki/Models/RL/Tunnel-Room-JEPA-Cue-Binding-Probe.md]]
- [[wiki/Models/RL/000_RL-MOC.md]]
- [[wiki/Agents/Robotics-and-VLA/000_Robotics-and-VLA-MOC.md]]
