---
id: jepa-ttt-persistent-test-time-training
title: "JEPA-TTT: 동역학 변화 환경에서의 잠재 월드 모델 지속적 테스트 타임 학습"
status: canonical
owner: km
updated: "2026-12-24"
last_updated: "2026-12-24"
review_after: "2027-03-24"
related_raw: ["[[2026-12-24-jepa-ttt-persistent-test-time-training.md]]"]
sources:
  - https://arxiv.org/abs/2610.00722
tags: ["Models", "RL", "JEPA", "World-Model", "Test-Time-Training", "Physical-AI", "Planning"]
type: "wiki"
---

# JEPA-TTT: 동역학 변화 환경에서의 잠재 월드 모델 지속적 테스트 타임 학습

사전학습된 행동 조건부(action-conditioned) JEPA 월드 모델은 학습 시점과 다른 물리 동역학(마찰, 질량, 외력 변화 등)이 테스트 시점에 발생하면 자기회귀(autoregressive) 예측 오차가 누적되어 계획(planning) 성능이 급락한다. **JEPA-TTT**(`arXiv:2610.00722`, 2026-09-30 v1 / 2026-12-15 v2)는 시각 인코더와 보상 헤드를 동결한 채 **잠재 동역학 예측기(latent dynamics predictor)**만 테스트 타임 에피소드 전반에 걸쳐 자기지도(self-supervised) 방식으로 지속 업데이트해 이 문제를 해결한다.

## 1. 핵심 아키텍처 및 적응 설계

기존 테스트 타임 학습(TTT)과 달리 목표 이미지(goal image)나 온라인 환경 보상(online environment reward) 없이 동작하며, 에피소드가 끝나도 적응된 가중치를 초기화하지 않고 **지속적으로 누적(persistent)**한다.

| 구성 요소 | 상태 | 역할 |
| :--- | :--- | :--- |
| **시각 인코더 (Visual Encoder)** | 동결 (Frozen) | 사전학습된 잠재 표현 공간 보존 및 표현 붕괴(collapse) 방지 |
| **보상 헤드 (Reward Head)** | 동결 (Frozen) | 원래의 태스크 목적 함수 정합성 유지 |
| **잠재 동역학 예측기 (Dynamics Predictor)** | **적응 (Trainable)** | 변화된 환경 동역학에 맞춰 상태 전이 예측 오차 최소화 |
| **Dense Replay Buffer** | 누적 (Growing) | 모든 시간 오프셋(temporal offset)에서 예측 윈도우를 생성·보존 |

```mermaid
flowchart LR
    OBS["환경 관측·행동 스트림"] --> ENC["시각 인코더 (Frozen)"]
    ENC --> Z["잠재 상태 z_t"]
    Z --> BUF["Dense Replay Buffer (모든 시간 오프셋 윈도우)"]
    BUF -->|"미니배치 샘플링"| PRED["잠재 동역학 예측기 (TTT 업데이트)"]
    PRED -->|"자기지도 예측 오차"| LOSS["Latent Prediction Loss"]
    LOSS --> PRED
    Z --> PLAN["계획기 (Goal Image / 온라인 보상 불필요)"]
    PRED --> PLAN
    RWD["보상 헤드 (Frozen)"] --> PLAN
```

### Dense Replay 전략
- 단일 스텝이나 에피소드 끝단 전이만 사용하는 대신, 수집된 궤적의 **모든 시간 오프셋에서 예측 윈도우를 형성**하여 성장하는 리플레이 버퍼에 저장한다.
- 버퍼에서 미니배치를 무작위 샘플링해 동역학 예측기를 업데이트함으로써, 최근 전이에만 과적합(catastrophic forgetting)되는 현상을 억제하고 다중 스텝 자기회귀 예측 안정성을 확보한다.

## 2. 실험 결과 (4개 연속 제어 환경 × 8개 동역학 변화)

| 지표 | frozen JEPA 대비 변화 | 비고 |
| :--- | :--- | :--- |
| **최고 홀드아웃 계획 점수 (500 에피소드)** | **+153%** | 4개 연속 제어 환경, 8개 동역학 변화 전부에서 개선 |
| **자기회귀 잠재 예측 오차 (평균)** | **-83%** | 적응 이후 잠재 롤아웃 정합성 대폭 회복 |
| **추가 슈퍼비전 요구** | **없음** | 목표 이미지(goal image) 및 온라인 보상 불필요 |

## 3. 실무·구현 설계 시사점

1. **동결 경계 분리**: 인코더와 보상 헤드를 함께 미세조정하면 표현 이동(representation drift)으로 기존 계획 목표와 어긋날 수 있다. 동역학 변화만 발생한 실세계 배포에서는 **전이 모듈(predictor)만 열어두는 것이 안정적**이다.
2. **메모리·지연 예산 관리**: Dense Replay 버퍼는 에피소드가 길어질수록 선형적으로 커지므로, 장시간 운영 로봇/에이전트에서는 **링 버퍼 상한, 리서보아 샘플링 또는 시간 윈도우 스트라이드**를 함께 설계해야 한다.
3. **적응 주기 제어**: 매 스텝 업데이트 대신 에피소드 단위 또는 예측 오차 임계치 초과 시에만 미니배치 업데이트를 트리거하면 제어 루프 지연(예: 50Hz VLA 제어)을 보호할 수 있다.

## 4. 공식 참고 링크

- 논문 원문: [arXiv:2610.00722 (JEPA-TTT)](https://arxiv.org/abs/2610.00722)

## 🔗 관련 문서

- [[wiki/Models/RL/LeWorldModel-JEPA-2026.md]]
- [[wiki/Models/RL/LS-JEPA-Long-Short-Term-Latent-Planning.md]]
- [[wiki/Models/RL/ReWorldModel-Bidirectional-Latent-Planning.md]]
- [[wiki/Models/RL/World-Models-JEPA-LeWorldModel-Generative-Simulation.md]]
- [[wiki/Models/RL/JEPA-LeWorldModel-Next-Gen-World-Model.md]]
- [[wiki/Agents/Robotics-and-VLA/Physical-Intelligence-pi0-Foundation-Model.md]]
- [[wiki/Agents/Robotics-and-VLA/NVIDIA-Physical-AI-GR00T-Cosmos-물리적-AI-혁신.md]]
