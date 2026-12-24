---
id: erp-text-to-sql-rrf-deterministic-rlvr
title: "대규모 ERP Text-to-SQL: 하이브리드 RRF 검색 · 결정론적 SQL 컴파일 · GRPO RLVR"
status: canonical
owner: km
updated: "2026-12-24"
last_updated: "2026-12-24"
review_after: "2027-03-24"
related_raw: ["[[2026-12-24-erp-text-to-sql-rrf-rlvr.md]]"]
sources:
  - https://arxiv.org/abs/2612.28376
tags: ["Agents", "Text-to-SQL", "NL2SQL", "ERP", "RRF", "GRPO", "RLVR", "SLM"]
type: "wiki"
---

# 대규모 ERP Text-to-SQL: 하이브리드 RRF 검색 · 결정론적 SQL 컴파일 · GRPO RLVR

대규모 엔터프라이즈 ERP 데이터베이스(예: 2개 기능 모듈, 68개 테이블, 1,078개 컬럼)는 테이블 간 연결이 조밀하고 도메인 약어·암묵적 비즈니스 규칙이 많아 단순 프롬프트 기반 Text-to-SQL로는 안정적인 운영 정확도를 얻기 어렵다. `arXiv:2612.28376`(2026-12-17)은 **SME 검증 스키마 저장소 + 하이브리드 검색(BM25+bge-m3 RRF) + 결정론적 SQL 컴파일 + 소형 모델(`Qwen2.5-3B-Instruct`) LoRA/GRPO RLVR**의 4단계 파이프라인으로, 호스팅 프런티어 LLM과 대등한 운영 지표를 사내 로컬 모델로 달성하는 패턴을 제시한다.

## 1. 4단계 아키텍처

| 단계 | 핵심 구성 | 설계 의도 |
| :--- | :--- | :--- |
| **1. 스키마·어휘 수집** | ERP 설계 문서 인제스트 → SME 검토 스키마·비즈니스 어휘 저장소 | 스키마에 드러나지 않는 도메인 용어·규칙을 명시적 자산으로 고정 |
| **2. 하이브리드 검색** | `BM25` + `BAAI/bge-m3` 밀집 임베딩 → **RRF (Reciprocal Rank Fusion)** | 정확한 컬럼명/코드 매칭과 의미적 유사도 검색을 동시 확보 |
| **3. 런타임 추론** | 모듈 탐지 → 모호성 해소 → 구조화 의도(structured intent) 생성 → **결정론적 SQL 컴파일** → 검증 | 모델이 SQL 문자열을 직접 자유 생성하지 않고, **기본 리비전 시퀀스 필터** 같은 비유도(non-derivable) 비즈니스 규칙을 컴파일러가 강제 |
| **4. 로컬 SLM 학습** | `Qwen2.5-3B-Instruct` + LoRA SFT → **GRPO 기반 RLVR** | 사내 스키마·질의 데이터의 외부 유출 없이 저비용(`USD 1–2` 수준, 무료 티어 GPU 크레딧)으로 도메인 특화 정렬 |

```mermaid
flowchart LR
    DOC["ERP 설계 문서 + SME 검토"] --> STORE["스키마·비즈니스 어휘 저장소"]
    Q["사용자 질의"] --> HYB["하이브리드 검색 (BM25 + bge-m3, RRF)"]
    STORE --> HYB
    HYB --> MOD["모듈 탐지 · 모호성 해소"]
    MOD --> INT["SLM 구조화 의도 생성 (Qwen2.5-3B + LoRA/GRPO)"]
    INT --> COMP["결정론적 SQL 컴파일러 (필수 비즈니스 규칙 주입)"]
    COMP --> VAL["SQL 검증 및 실행"]
```

## 2. 핵심 구현 패턴: 자유 SQL 생성 대신 "구조화 의도 + 결정론적 컴파일"

프롬프트에 규칙을 적어두는 방식은 모델이 규칙을 누락해도 통과할 수 있다([[wiki/Agents/Text-to-SQL/Safety-Guardrail-vs-Semantic-Contract.md]]). 반면 이 아키텍처는 모델의 출력을 **구조화 의도(JSON/IR)**로 제한하고, 기본 리비전 시퀀스 필터 등 반드시 지켜야 하는 규칙은 컴파일러 단계에서 코드로 주입한다.

- **검색 계층 RRF 결합**:
  $$\text{RRF}(d) = \sum_{r \in \{\text{BM25},\, \text{bge-m3}\}} \frac{1}{k + \text{rank}_r(d)}$$
  일반적으로 `k = 60`을 기본값으로 두고 어휘 매칭(`BM25`)과 다국어/도메인 임베딩(`bge-m3`)의 순위를 융합한다.

## 3. 평가 결과 및 비용

50문항 홀드아웃 평가셋 기준(2회 독립 RLVR 실행):

| 지표 | 결과 | 비고 |
| :--- | :--- | :--- |
| **테이블 선택 정확도** | **92%** | 호스팅 프런티어 LLM 베이스라인과 대등 |
| **비즈니스 규칙 준수율** | **98%** | 결정론적 SQL 컴파일러로 비유도 규칙 강제 |
| **RLVR 학습 보상 변화** | `~1.27` (SFT 직후) → **`> 2.2`** | GRPO 검증 가능 보상(RLVR) 기반 향상 |
| **총 학습 비용** | **약 USD 1–2** | 무료 티어 GPU 크레딧 범위, 완전 온프레미스 배포 가능 |

> [!NOTE]
> 홀드아웃 표본이 50문항으로 비교적 작으므로, 사내 도입 시에는 [[wiki/Agents/Text-to-SQL/Safety-Guardrail-vs-Semantic-Contract.md]]의 평가 기준(독립 holdout ≥100문항, hard gate 분리, tuning set 격리)으로 확대 검증하는 것이 안전하다.

## 4. 공식 참고 링크

- 논문 원문: [arXiv:2612.28376 (AI-Powered Text-to-SQL System for Large Databases)](https://arxiv.org/abs/2612.28376)

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/Safety-Guardrail-vs-Semantic-Contract.md]]
- [[wiki/Agents/Text-to-SQL/GRPO-for-T2SQL.md]]
- [[wiki/Agents/Text-to-SQL/Agentic-Semantic-Layer.md]]
- [[wiki/Agents/Text-to-SQL/AV-SQL-Agentic-Views-Spider-2-0.md]]
- [[wiki/Models/RL/RTS-Reliable-Text-to-SQL-GRPO-Alignment.md]]
- [[wiki/Models/RL/DeepSeek-R1-GRPO-Implementation.md]]
