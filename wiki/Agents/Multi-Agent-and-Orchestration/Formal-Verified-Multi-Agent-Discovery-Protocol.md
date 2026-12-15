---
title: "형식 검증 기반 멀티 에이전트 자율 발견 프로토콜 (Google Quantum Discovery)"
tags: [Multi-Agent, Formal-Verification, Lean, Collective-Intelligence, Autonomous-Agents]
created: "2026-12-15"
updated: "2026-12-15"
last_updated: "2026-12-15"
sources:
  - "https://arxiv.org/abs/2611.09822"
---

# 형식 검증 기반 멀티 에이전트 자율 발견 프로토콜 (Google Quantum Discovery)

Google DeepMind와 Google Quantum AI가 발표한 *"Discovering formally verified quantum programs with AI"*([arXiv:2611.09822](https://arxiv.org/abs/2611.09822))는 인간이 **Lean 증명 보조기**로 문제와 채점 기준을 명세하고, 다수의 **이종 AI 에이전트 팀**이 인간 개입 없이 자율 협업하여 기존 인간 설계 최고 알고리즘을 **2.5배~290배** 능가하는 양자 프로그램을 발견한 사례다.

## 1. 시스템 구조: 명세-탐색-결정론적 검증 분리

1. **사람 (Architect)**: Lean으로 문제 명세(Specification)와 리소스 비용 채점 기준을 고정한다.
2. **AI 에이전트 (Gemini 4 등)**: Lean 코드의 빈칸(`sorry`)을 프로그램과 수학적 증명으로 채운다.
3. **외부 검증기 (Lean Kernel)**: 고정된 명세와 대조하여 **정확성과 리소스 비용을 기계적으로 판정**한다.

## 2. 부록 C: 멀티 에이전트 협업 5대 원칙 (Multi-Agent Orchestration)

양자역학 도메인 외에도 범용 멀티 에이전트 시스템(MAS) 설계에 즉시 적용 가능한 협업 규칙이다.

1. **팀의 이질성 유지 (No Homogenization)**: 프레임워크, 모델, 프롬프트, 분업 방식을 팀마다 다르게 구성하여 탐색 공간의 다양성을 확보한다.
2. **실패의 자산화 (Negative Knowledge Wiki)**: "이 길은 막혔다"는 실패 기록과 반례(Counterexample)를 공유 위키에 남겨 타 팀의 중복 시행착오를 즉시 차단한다.
3. **공유 위키 등재 문턱 (Quality Gate)**: 검증기를 통과하고 기존 대비 **비용을 5% 이상 절감**한 결과만 공유 위키에 등재하여 공유 지식이 잡음(Noise)으로 오염되는 것을 방지한다.
4. **보고 금지, 학회형 대화 (Peer-Review Conference)**: 에이전트 팀들이 4시간마다 자율 학회를 열되, 자기 현황 보고는 금지하고 **반드시 타 팀의 글에 질문·비평·후속 아이디어 제안으로 응답**한다. (실제 비용 절감의 **39%**가 팀 간 공유 및 타 팀 제안 개량에서 발생)
5. **말과 결과의 분리 (Verifier-Backed Trust)**: 검증을 통과하지 못한 주장은 어떠한 가중치도 갖지 못하며, 신뢰를 사람이 아니라 검증 구조가 강제한다.

## 3. 정량적 성과 요약
- **양자 산술(Quantum Arithmetic)**: 최대 **290x** 개선
- **핵융합 물리 시뮬레이션**: **12x** 개선
- **광화학(Photochemistry)**: **8x** 개선
- **약물 대사 시뮬레이션**: **2.5x** 개선
- **Grover 병렬 탐색**: 라운드 수 최대 **2.57x** 단축

## 4. 관련 문서
- [[wiki/Agents/Multi-Agent-and-Orchestration/000_Multi-Agent-and-Orchestration-MOC.md]]
- [[wiki/Agents/Self-Evolving/000_Self-Evolving-MOC.md]]
- [[wiki/Engineering/AI-Native-Engineering/Problem-Reduction-Formal-Verification-Lean.md]]
