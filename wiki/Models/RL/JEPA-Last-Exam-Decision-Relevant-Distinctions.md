---
id: jepa-last-exam-decision-relevant-distinctions
title: "JEPA's Last Exam: 월드 모델이 결정에 필요한 구분을 남기는지 쌍으로 잰다"
status: canonical
owner: km
updated: "2027-01-01"
last_updated: "2027-01-01"
review_after: "2027-04-01"
sources:
  - https://arxiv.org/abs/2612.45727
  - https://arxiv.org/html/2612.45727
  - https://github.com/openhe-hub/jepa-le
tags: ["Models", "RL", "JEPA", "World-Model", "Evaluation", "Physical-AI"]
type: wiki
---

# JEPA's Last Exam: 월드 모델이 결정에 필요한 구분을 남기는지 쌍으로 잰다

표현 공간에서 미래를 맞히는 JEPA는 예측에 불필요한 세부를 버려도 된다. 결정은 **버려진 세부가 두 결과를 가를 때** 실패한다. 평균 예측 오차나 단일 정확도는, 모델이 증거를 못 봤는지와 보고도 같은 쪽을 골랐는지를 가르지 못한다. **JEPA's Last Exam (JLE)** (`arXiv:2612.45727`, 2026-12-29, NYU Abu Dhabi)는 같은 두 후보에 **반대 정답**을 요구하는 결정 쌍으로, 상태·이력·행동·재사용·목표·위험의 여섯 질문을 여섯 도메인에서 잰다. 기록 1,300건·시뮬레이터 분기, 체크포인트 36개.

## 1. 방법

- 단위는 후보를 공유하고 정답이 반대인 **결정 쌍**이다. 점수가 증거에 반응하는 정도와, 그 점수가 만드는 결정을 분리한다.
- 예측, 관측 이력, 점수 기준을 하나씩 바꿔 구분이 어디서 사라지는지 찾는다.
- 선택적으로 이력 없는 기준 점수를 빼, 예측은 그대로 두고 결정만 보정할 수 있는지 본다.

## 2. 결과 (논문 보고)

- 질문마다 순위가 바뀐다. native score에서 V-JEPA 2.1 g는 시간 주기(cadence)에서 V-JEPA 2 g보다 **19.1점 뒤지고**, 변화 위치에서는 **48.7점 앞선다**. 여섯 도메인 모두에서 순서가 뒤집힌다. 위치 이점은 입력 크기를 맞추거나 마지막 프레임만 줘도 남아, 예측이 아니라 표현·읽기에 있다.
- 반응은 맞는데 결정은 틀린다. cadence에서 예측기 10개 중 8개가 쌍의 **79.7–92.4%**에서 점수를 올바른 방향으로 움직이지만, 두 질문을 모두 맞힌 비율은 **5.0–27.7%**뿐이다. 둘 다 틀린 경우는 약 1% 이하 — 실패는 반전이 아니라 **고정 선호**다.
- 점수 보정은 일부만 고친다. 이력 없는 보정은 DINO-Foresight를 이후 기록 1,063건에서 **+20.6점** 올리지만 V-JEPA 2 g는 **−5.1점**. V-JEPA 2 g의 cadence 우위는 19.9점에서 5.9점으로 줄어, 그 차이의 상당 부분이 선호다.
- 단순 이미지 변화 대조군이 평균 cadence에서는 모든 예측기를 이기지만, 예측기 10개 중 9개는 그 대조군이 놓치는 쌍에서도 증거를 갖는다.

함의: 월드 모델을 한 숫자로 줄이지 말고, **결정에 필요한 구분이 남았는지·쓰였는지·보정 가능한지**를 나눠 본다. Tunnel Room([[wiki/Models/RL/Tunnel-Room-JEPA-Cue-Binding-Probe.md]])이 LeWM에서 목적지 단서 소실을 보인 것과 같은 축이다. S²-JEPA처럼 슬롯을 쓰는 모델도, 계획 성공만으로는 이 진단을 대체하지 못한다.

## 🔗 관련 문서

- [[wiki/Models/RL/Tunnel-Room-JEPA-Cue-Binding-Probe.md]]
- [[wiki/Models/RL/S2-JEPA-Self-Indexed-Slots.md]]
- [[wiki/Models/RL/LeWorldModel-JEPA-2026.md]]
- [[wiki/Models/RL/000_RL-MOC.md]]
