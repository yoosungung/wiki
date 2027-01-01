---
id: lafreewm-label-free-jepa-pretraining
title: "LaFreeWM: 행동 라벨 없이 사전학습하는 JEPA 월드 모델"
status: canonical
owner: km
updated: "2027-01-02"
last_updated: "2027-01-02"
review_after: "2027-04-02"
sources:
  - https://arxiv.org/abs/2612.51122
  - https://arxiv.org/html/2612.51122
tags: ["Models", "RL", "JEPA", "World-Model", "Planning", "Physical-AI", "LeWM"]
type: wiki
---

# LaFreeWM: 행동 라벨 없이 사전학습하는 JEPA 월드 모델

이미지로 계획하는 월드 모델은 보통 **모든 스텝의 행동 라벨**이 필요하다. **LaFreeWM** (`arXiv:2612.51122`, 2026-12-31)은 행동 없는 비디오로 인코더·잠재 동역학을 먼저 학습하고, 실제 행동은 나중에 소수 에피소드에만 붙인다. 역모델이 두 프레임 사이 변화를 **이산 코드**로 이름 붙여 행동 자리를 채우고, 인코더가 에이전트를 추적하도록 민다. 배포 구조와 계획 속도는 LeWM과 같다.

## 1. 방법

- 사전학습: ViT-Tiny CLS `z ∈ R^192` + 6층 causal transformer. 역모델은 연속 임베딩에서 `K`개 코드북 중 하나를 고른다. 기본 `K=64`(6비트)라서 다음 임베딩을 동역학에 그대로 넘기지 못한다.
- 코드를 전이에 묶는 손실: LAM 디코더가 코드+과거 요약으로 다음 임베딩을 맞추고, 작은 네트워크가 코드만으로 `z_{t+1}-z_t` 방향을 맞춘다. SIGReg는 LeWM과 동일(기본 가중 0.09).
- 배경이 에피소드마다 다르면 인코더가 배경만 서술해도 SIGReg가 만족된다. 픽셀 대비 변화 맵(밝아짐/어두워짐, 28×28)을 예측하는 **모션 타깃**을 추가하면 정지 배경은 상쇄되고 에이전트 위치가 다시 읽힌다(LaFreeWM+M).
- 라벨 단계: 역모델·코드북·디코더·모션 헤드를 버리고 실제 행동 입력층만 새로 학습. 계획은 LeWM과 같은 CEM, 목표 임베딩 L2.

## 2. 결과 (논문 보고)

프로토콜: 환경당 500과제, 시작·목표 15스텝, 계획 지평 30, look-ahead 3. LeWM 원논문의 5스텝 묶음·전체 거리 계획과 **수치를 직접 비교하지 않는다**.

- 라벨 1%: LaFreeWM 평균 **75.3%**. 같은 라벨 LeWM **66.0%**, 전 라벨 LeWM **64.4%**. PushT는 1%에서 **53.4% vs 16.6%**(약 3배). Cube는 약 +5pp, TwoRoom은 비슷, Reacher는 LeWM이 4–8pp 앞선다. 동일 라벨에서 평균 이득은 거의 PushT에서 온다.
- 라벨 10%: LaFreeWM 평균 **76.3%**, PushT **63.2%**.
- DINO-WM(전 라벨·대형 frozen encoder) 평균 80.5%지만 계획 20–43초. LaFreeWM은 **0.3초**, DINO-WM 대비 최소 70배.
- 배경 사진: 모션 타깃 없으면 PushT·Reacher 성공 ~5%. LaFreeWM+M은 PushT·Reacher·TwoRoom 평균 1% **68%** / 10% **75%**(사진 없을 때 LaFreeWM 74%). Cube에서는 모션 타깃 비용이 있다.
- 코드북 사용률(~61/64)만으로는 코드 유용성을 못 본다. LAM 디코더를 빼면 사용률은 그대로인데 성공이 절반 이하로 떨어진다.

함의: 행동 라벨이 부족한 오프라인 비디오에서도 LeWM급 압축 월드 모델을 만들 수 있다. 다만 작은 에이전트(PushT)와 변하는 배경은 **역모델 그래디언트 + 픽셀 모션 타깃**이 없으면 잠재에서 사라진다. Tunnel Room의 작은 단서 소실([[wiki/Models/RL/Tunnel-Room-JEPA-Cue-Binding-Probe.md]])과 같은 축이다.

## 🔗 관련 문서

- [[wiki/Models/RL/LeWorldModel-JEPA-2026.md]]
- [[wiki/Models/RL/S2-JEPA-Self-Indexed-Slots.md]]
- [[wiki/Models/RL/Tunnel-Room-JEPA-Cue-Binding-Probe.md]]
- [[wiki/Models/RL/000_RL-MOC.md]]
