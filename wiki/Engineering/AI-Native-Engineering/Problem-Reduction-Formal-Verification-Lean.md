---
title: "문제 환원(Reduction) 기반 형식 검증: RTL/C에서 Lean 증명으로"
tags: [Formal-Verification, Lean, RTL, Verilog, Harmonic, Aristotle, AI-Native-Engineering]
created: "2026-12-15"
updated: "2026-12-15"
last_updated: "2026-12-15"
sources:
  - "https://www.eetimes.com/"
  - "https://harmonic.fun/"
---

# 문제 환원(Reduction) 기반 형식 검증: RTL/C에서 Lean 증명으로

LLM은 학습 데이터가 희소한 Verilog/RTL 같은 하드웨어 기술 언어에서는 서툴지만, 종료 조건(통과/실패)이 명확하고 커널이 결정론적으로 판정하는 **Lean 명제 증명**에는 매우 강한 성능을 보인다. 이를 이용해 원시 문제를 AI가 잘 푸는 형식 명제로 변환하는 **환원(Reduction) 아키텍처**가 산업계 실무에 도입되고 있다.

## 1. 환원 파이프라인 (Harmonic Aristotle 사례)

- **기존 한계**: 시뮬레이션은 실행한 케이스의 버그만 찾고, 상태 공간 탐색(Model Checking)은 사이클 깊이가 깊어지면 상태 폭발(State Explosion)로 한계에 부딪힌다.
- **환원 구조**:
  $$\text{문제 A (RTL이 스펙을 만족하는가?)} \xrightarrow{\text{컴파일러 환원 } f} \text{문제 B (Lean 명제 } f(\text{RTL}, \text{Spec})\text{ 증명)}$$
- **Harmonic `Aristotle`**: C, Verilog, Rust 코드를 Lean 명제로 변환하고, 수학 AI 에이전트 루프가 Lean 커널의 결정론적 피드백을 받으며 증명을 수행한다.
- **Tensordyne 실증**: 1,200만 게이트 이상·수백 개의 동시 상태 머신을 가진 AI 칩 블록에 적용해 **리셋 후 100,000~110,000 사이클 깊이**의 메모리 초기화 버그를 발견했다.

## 2. 엔지니어링 시사점 및 조건

1. **역할 이동**: 사람의 리뷰 대상이 '코드 리뷰'에서 **'스펙(명제) 리뷰'**로 이동한다. 스펙 자체가 틀리면 잘못된 설계도 증명을 통과한다.
2. **환원기($f$)의 신뢰성**: Verilog/C를 Lean으로 변환하는 컴파일러 $f$의 정합성이 전체 신뢰의 기반이다.
3. **탐색과 검증의 분리 (최적화 문제 적용)**: 레이아웃 배치·라우팅(Layout/DRC)처럼 최적화가 필요한 문제는 **ILP/SAT/AI 탐색이 후보 해를 생성**하고, **Lean 명제가 제약 조건 및 하한을 증명**하는 이원화 구조가 유효하다.

## 3. 관련 문서
- [[wiki/Engineering/AI-Native-Engineering/000_AI-Native-Engineering-MOC.md]]
- [[wiki/Agents/Multi-Agent-and-Orchestration/Formal-Verified-Multi-Agent-Discovery-Protocol.md]]
