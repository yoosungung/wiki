---
title: "AI 에이전트 6대 실패 패턴(MAST) 및 모델 패밀리별 프롬프트 민감도"
tags: [Agent-Evaluations, Failure-Modes, MAST, Prompt-Engineering, Robustness]
created: "2026-12-15"
updated: "2026-12-15"
last_updated: "2026-12-15"
---

# AI 에이전트 6대 실패 패턴(MAST) 및 모델 패밀리별 프롬프트 민감도

프로덕션 AI 에이전트 구축 시 반복적으로 발생하는 6가지 구조적 실패 모드와, LLM 세대·패밀리 교체 시 프롬프트 기법(PET)을 그대로 이식하면 안 되는 실증 근거를 정리한다.

## 1. AI 에이전트 6대 실패 모드

1. **도구 환각 및 연쇄 오류 (Tool Hallucination & Cascading Errors)**: 잘못된 도구/시점 선택 또는 잘못된 JSON·누락 파라미터·조작된 인자 전달.
2. **컨텍스트 과부하 및 상충 지시 (Context Overload & Conflicting Instructions)**: 평면 텍스트 창에 지시·도구 명세·API 응답·다중 에이전트 신호가 누적되며 상호 모순 발생.
3. **멀티 에이전트 협업 붕괴 (MAST 1,642 실행 트레이스 분석)**:
   - *정보 은닉(Information Withholding)*: 에이전트 A가 핵심 사실을 B에게 전달하지 않아 B가 반복 실패.
   - *무한 핸드오프 루프(Infinite Handoff Loops)*: 두 에이전트가 태스크를 서로 넘기며 토큰만 소진.
   - *역할 침범(Role Violations)*: 타 에이전트 영역 침범 또는 공유 컨텍스트 임의 초기화.
4. **해피 패스 함정 (The Happy Path Trap)**: 의미를 바꾸지 않고 **지시 문장만 패러프레이징(재표현)**해도 에이전트 통과율이 **96.9% $\rightarrow$ 88.1%**로 하락.
5. **가짜 완료 (Fake Completion)**: 코드 컴파일 성공이나 `HTTP 200` 같은 부분 성공 신호만 보고 실제 목표 달성 전 조기 종료.
6. **메모리 오염 (Memory Poisoning)**: 영속 메모리에 실패 시도·환각 출력·오류 도구 결과를 필터링 없이 저장해 이후 세션마다 잘못된 접근을 자신 있게 재사용하는 누적 장애.

## 2. 모델 패밀리·세대별 프롬프트 기법(PET) 전이 한계

GPT-3.5/4o, Qwen2/2.5 7B, Mistral-7B/Large 대상 5대 기법(Zero-Shot, Few-Shot, CoT, CCoT, PoT) 비교 연구 결과:
- **최신 GPT 계열**: 지시 이행 및 추론 스캐폴드가 모델 내부에 내재화되면서 구조화된 프롬프팅(CoT 등)의 한계 이득이 감소하거나 **음의 이득**까지 관측됨.
- **Qwen 계열**: 여전히 Few-Shot과 Contrastive CoT(CCoT)에서 큰 폭의 성능 향상 유지.
- **Mistral 계열**: CCoT는 지속 이득을 보이나 CoT와 PoT의 효과는 감쇠.
- **원칙**: 프롬프트 전략은 모델 패밀리·세대 교체 시 무수정 이식하지 말고 **타깃 모델군별로 재검증·적응**해야 한다.

## 3. 관련 문서
- [[wiki/Agents/Evaluations/000_Evaluations-MOC.md]]
- [[wiki/Engineering/Prompt-Engineering/000_Prompt-Engineering-MOC.md]]
