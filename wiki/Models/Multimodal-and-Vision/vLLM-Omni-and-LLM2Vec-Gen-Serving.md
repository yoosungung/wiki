---
title: "vLLM-Omni, LLM2Vec-Gen 및 Vision Intern 소형 비전 탐지기 패턴"
tags: [Multimodal, vLLM-Omni, LLM2Vec-Gen, Embeddings, Object-Detection, Vision]
created: "2026-12-15"
updated: "2026-12-15"
last_updated: "2026-12-15"
---

# vLLM-Omni, LLM2Vec-Gen 및 Vision Intern 소형 비전 탐지기 패턴

멀티모달 서빙 인프라, 생성형 임베딩, 그리고 비용 효율적인 비전 파이프라인 구축을 위한 3가지 아키텍처 패턴을 정리한다.

## 1. `vLLM-Omni`: 옴니 모달리티 및 이종 모델 서빙 엔진
- **배경**: 기존 vLLM은 텍스트 자기회귀(AR) 모델에 최적화되어 있으나, 텍스트·이미지·비디오·오디오를 동시 처리/생성하고 **Diffusion Transformer (DiT)** 등 병렬 생성 모델을 결합한 옴니 에이전트 수요가 증가했다.
- **`OmniStage` 추상화**: 단일 요청이 여러 이종 모델 컴포넌트(Qwen-Omni, Qwen-Image 등)를 호출하는 파이프라인을 선언적으로 구성하고, **파이프라인드 스테이지 실행(Pipelined Stage Execution)**으로 연산을 중첩해 유휴 시간을 제거한다.

## 2. `LLM2Vec-Gen`: 응답 기반 생성형 임베딩
- **기존 한계**: 입력 중심 인코더(`Input -> Vector`)는 표현이 다르고 의도가 같은 문장("I feel extremely angry" vs "I'm furious right now")을 임베딩 공간에서 멀리 배치하기 쉽다.
- **핵심 아이디어**: 입력 원문 대신 **LLM이 생성할 예상 응답을 임베딩으로 표현**한다(`Query -> LLM Response Semantics -> Embedding`). 응답에는 의도·추론·안전 정렬이 응축되므로 유사 질의가 자연스럽게 군집화된다.
- **성과**: MTEB 자기지도(Self-supervised) 성능 **+9.3%** 향상 및 임베딩을 텍스트로 디코딩해 해석 가능.

## 3. Vision Intern 패턴: 프론티어 VLM 대신 USD 6 전용 탐지기 학습
- **문제**: 프레임마다 객체 탐지·키포인트·OCR을 프론티어 LLM/VLM에 직접 맡기면 비용과 지연이 폭증한다.
- **패턴**: 프론티어 에이전트를 **라벨링·VLM-as-a-Judge·학습 파이프라인 오케스트레이터**로만 사용해 **약 USD 6** 비용으로 소형 전용 비전 탐지기/OCR 도구를 end-to-end 학습시키고, 런타임에는 에이전트가 이 경량 도구를 Tool Call로 호출한다.

## 4. 관련 문서
- [[wiki/Models/Multimodal-and-Vision/000_Multimodal-and-Vision-MOC.md]]
- [[wiki/Models/Optimization-and-Serving/000_Optimization-and-Serving-MOC.md]]
