---
title: "SLM 프로덕션 도입 패턴, HF DecisionPipeline, Ammu 1.0 가드레일 및 TOON"
tags: [SLM, Decision-Model, Guardrail, TOON, Optimization-and-Serving]
created: "2026-12-15"
updated: "2026-12-15"
last_updated: "2026-12-15"
sources:
  - "https://github.com/toon-format/toon-python"
---

# SLM 프로덕션 도입 패턴, HF DecisionPipeline, Ammu 1.0 가드레일 및 TOON

프론티어 LLM의 비용·지연·스키마 이탈 문제를 해결하기 위해 프로덕션 파이프라인에 **Decision Model**, **경량 SLM 라우팅**, **인코더 기반 가드레일**, **토큰 절감 포맷(TOON)**을 결합하는 실무 패턴 모음이다.

## 1. Hugging Face `DecisionPipeline` (`AutoModelForDecision`)
- 토큰 단위 텍스트 생성(JSON 파싱/Constrained Decoding 오버헤드) 대신, 주어진 상태(State)에 대해 사전 정의된 선택지 확률 분포를 직접 출력한다.
- **3가지 프리미티브**: `choice`(다지선다), `score`(서열 척도 점수), `noul`(명제 참/거짓 확률).
- 일반 분류 헤드(클래스 고정)와 달리 동일 상태에 대해 명명된 여러 질문을 동적으로 평가할 수 있다. (참고: [[wiki/Agents/Frameworks/TypeSafe-Jev-System-One-Decision-Architecture.md]])

## 2. 프로덕션 SLM 도입 3대 아키텍처 패턴 (Distil Labs)
1. **Handoff (선두 필터링)**: 소형 모델이 1차 응대를 전담하고, 역량 밖의 요청만 명시적 Tool Call로 프론티어 모델에 에스컬레이션한다.
2. **Skill (도구 위임)**: 프론티어 모델이 계획·의사결정을 유지하되, 좁고 정형화된 작업은 엄격한 출력 계약을 가진 소형 모델을 도구(Tool)로 호출한다.
3. **Stage Swap (고정 파이프라인 치환)**: 비에이전트형 고정 워크플로(추출 $\rightarrow$ 분류 $\rightarrow$ 생성) 중 특정 단계만 아키텍처 변경 없이 소형 모델로 교체한다.

## 3. Ammu 1.0: Off-Topic 가드레일 전용 경량 인코더
- **목적**: 오프토픽(주제 이탈) 질의를 LLM 호출 전에 차단해 비용·지연을 절감한다.
- **아키텍처**: ModernBERT(Ettin Encoders) 기반 4종 크기 — `base` (150M), `small` (68M), `tiny` (32M), `nano` (17M), CPU 실행 가능.
- **성능**: 336개 도메인 합성 데이터셋 학습으로 **91.56% Macro F1** 달성(DeepSeek V4 Flash 81.95%, GPT-6-Luna 79.12% 상회).

## 4. TOON (Token-Oriented Object Notation)
- **목적**: 평면(Flat)/테이블형 구조화 데이터를 LLM 프롬프트로 입출력할 때 JSON 대비 **토큰 30~60% 절감**.
- **문법**: 객체마다 키와 중괄호 `{}`·따옴표를 반복하지 않고 헤더에 키를 한 번만 선언한다.
  ```text
  users[2]{id,name,role}:
  1,Alice,admin
  2,Bob,user
  ```
- **설치 및 적용 경계**: `pip install toon_format` ([github.com/toon-format/toon-python](https://github.com/toon-format/toon-python)). 깊게 중첩된(Deeply Nested) 데이터나 일반 API/스토리지 저장에는 JSON을 유지한다.

## 5. 관련 문서
- [[wiki/Models/Optimization-and-Serving/000_Optimization-and-Serving-MOC.md]]
- [[wiki/Agents/Frameworks/TypeSafe-Jev-System-One-Decision-Architecture.md]]
