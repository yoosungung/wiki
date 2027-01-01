---
id: s2-jepa-self-indexed-slots
title: "S²-JEPA: 순서 있는 키포인트 슬롯으로 재구성 없이 객체 정체성을 묶는다"
status: canonical
owner: km
updated: "2027-01-01"
last_updated: "2027-01-01"
review_after: "2027-04-01"
sources:
  - https://arxiv.org/abs/2612.48468
  - https://arxiv.org/html/2612.48468
tags: ["Models", "RL", "JEPA", "World-Model", "Planning", "Physical-AI", "LeWM"]
type: wiki
---

# S²-JEPA: 순서 있는 키포인트 슬롯으로 재구성 없이 객체 정체성을 묶는다

LeWM 계열 JEPA는 장면을 **단일 벡터**로 압축한다. 그러면 플래너가 개별 물체까지의 거리나 국소 정렬을 잠재에서 직접 읽기 어렵다. 기존 슬롯·키포인트 모델은 픽셀 디코더, 시간 트래커, 또는 대형 사전학습 백본으로 정체성을 유지한다. **S²-JEPA** (`arXiv:2612.48468`, 2026-12-30)는 프레임을 **순서 있는 키포인트 슬롯**으로 독립 인코딩하고, 인덱스 정렬 예측 손실과 Stacked SIGReg만으로 슬롯 `n`이 같은 물리 개체에 붙게 만든다. 디코더·트래커·사전학습 특징을 쓰지 않는다.

## 1. 방법

- 각 슬롯은 위치 `p_n ∈ [-1,1]²`와 작은 외형 특징 `f_n`이다. 기본 `N=16`.
- 예측 손실은 매칭 없이 **예측 슬롯 n ↔ 다음 프레임 슬롯 n**만 비교한다. 같은 인덱스가 같은 내용을 따라가는 해가 가장 싸다.
- Stacked SIGReg는 한 프레임의 슬롯 집합 전체를 **한 샘플**로 정규화해, 슬롯이 배경에 고정되거나 한 점으로 붕괴하는 해를 막는다.
- 계획 비용은 상상 롤아웃과 목표 이미지의 **같은 인덱스 슬롯 거리**다. 외형 특징은 기본 비용에서 빼서 목표 재채색에 둔감하게 만든다.

## 2. 결과 (논문 보고)

- Balls2D: 2·4·5개 원판에서 슬롯 정체성 `R²=1.00`. 8스텝 앞 위치 오차가 모든 베이스라인과 등속 외삽보다 낮다. LeWM 단일 벡터의 다중 물체 푸시 성공은 랜덤 정책 근처이고, S²-JEPA는 사전학습 없이 DINO-WM 계획 성공에 맞먹으며 C-JEPA를 앞선다.
- LeWM 벤치마크 4과제(Two-Room, Reacher, PushT, OGBench Cube): 전체 성공은 베이스라인과 비슷하다. from-scratch 중 평균 성공 최고는 Delta-JEPA. S²-JEPA는 **LeWM과 맞먹으면서 파라미터는 약 1/5**, 계획 시간은 더 짧다.
- PushT 전체 레시피: 성공 **82.6%**. 에이전트/블록 슬롯 `R²=0.99/0.87`. SIGReg 제거 시 3.2%, Chamfer 예측 손실 시 7.2%. 목표 슬롯 인덱스를 섞으면 7.5%.
- 목표 재채색: from-scratch 단일 벡터는 성공을 대부분 잃고, S²-JEPA는 Two-Room을 거의 유지하고 PushT 대부분을 지킨다. Reacher의 가는 팔은 키포인트가 색을 따라가 from-scratch 모델이 모두 실패한다. 사전학습 DINO-WM이 가장 강건하다.
- 실제 PushT 영상: 엔드이펙터 추적 `R²=0.91`. Berkeley UR5에서도 그리퍼·페이로드에 슬롯이 붙는다.

함의: LeWM의 학습·CEM 골격은 유지한 채 **잠재를 순서 있는 슬롯으로 바꾸면**, 다중 물체와 외형 변화에서 단일 벡터 실패를 줄일 수 있다. Tunnel Room이 보여 준 “작은 단서 소실”([[wiki/Models/RL/Tunnel-Room-JEPA-Cue-Binding-Probe.md]])과 달리, 여기서 병목은 **객체 분리와 인덱스 정렬**이다. 위치만 읽는 비용은 PushT 방향·Reacher 다관절처럼 접촉·자세가 목표인 과제에서 약하다.

## 🔗 관련 문서

- [[wiki/Models/RL/LeWorldModel-JEPA-2026.md]]
- [[wiki/Models/RL/Tunnel-Room-JEPA-Cue-Binding-Probe.md]]
- [[wiki/Models/RL/JEPA-Last-Exam-Decision-Relevant-Distinctions.md]]
- [[wiki/Models/RL/LaFreeWM-Label-Free-JEPA-Pretraining.md]]
- [[wiki/Models/RL/000_RL-MOC.md]]
