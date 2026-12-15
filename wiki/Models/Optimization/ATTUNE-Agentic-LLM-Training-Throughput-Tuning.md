---
title: "ATTUNE: 에이전틱 LLM 학습 처리량(Throughput) 자동 튜닝"
tags: [Optimization, LLM-Training, ATTUNE, Throughput, Coding-Agent]
created: "2026-12-15"
updated: "2026-12-15"
last_updated: "2026-12-15"
sources:
  - "https://github.com/amazon-science/attune"
---

# ATTUNE: 에이전틱 LLM 학습 처리량(Throughput) 자동 튜닝

**ATTUNE**(`amazon-science/attune`)은 Amazon Science가 공개한 프레임워크로, 고정된 탐색 공간(Fixed knob space)만 탐색하는 기존 오토튜너의 한계를 넘어 **코딩 에이전트가 GPU-hour 예산 내에서 LLM 학습 레시피를 자율 프로파일링·튜닝**한다.

## 1. 핵심 메커니즘

- **Skill-Guided Single-Lever Tuning**: 과거 튜닝 캠페인의 탐색 규칙·스크립트·교훈이 담긴 스킬(Skill)을 바탕으로, 매 실행을 진단하고 한 번에 하나의 레버(GPU 분할, 메모리-연산 트레이드오프, 커널/통신 오버랩 등)를 조정한다.
- **정합성 게이트 (Correctness Gate)**: 기존 오토튜너가 잡 실행 여부만 확인해 학습 동작을 몰래 망가뜨리는 문제를 막기 위해, 처리량 개선과 동시에 학습 정합성을 검증한다.

## 2. 주요 벤치마크 성과

- **Amazon 프로덕션 사후학습(H100, H200, B200 클러스터)**: 평균 **1.7x** 처리량 향상.
- **NVIDIA AutoModel 공식 벤치마크 레시피 대비**: 4개 레시피에서 **6~17%** 추가 향상.
- **비적합 환경(Hold-out) 모델**: 타 하드웨어용 레시피를 다른 환경에 이식할 때 최대 **2.6x** (MiniMax-M2) 향상.
- **동일 GPU-hour 예산 비교**: Bayesian Optimization, Random Search, OptiCo를 상회(GLM-4.5에서 차선책 대비 **4배 이상** 개선). 스킬 없는 동일 코딩 에이전트는 실행의 절반이 실패했다.

## 3. 참고 링크
- GitHub: [github.com/amazon-science/attune](https://github.com/amazon-science/attune)
- 관련 문서: [[wiki/Models/Optimization/000_Optimization-MOC.md]]
