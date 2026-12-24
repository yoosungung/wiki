---
id: t2sql-safety-guardrail-vs-semantic-contract
title: "Text-to-SQL: 안전 가드레일 ≠ 시맨틱 계약 (운영 웨어하우스 갭·평가 경계)"
status: canonical
owner: km
updated: "2026-12-24"
last_updated: "2026-12-24"
review_after: "2027-03-22"
sources:
  - inbox/mm/2026-12-21-mm-topic-radar.md
  - ticket:22d05c59-6b07-408b-935d-ed7a9f0682b6
  - https://dev.to/leandrocaladoapiglitch/is-text-to-sql-solved-30-questions-on-a-clean-vs-a-real-warehouse-2f3a
  - https://dev.to/nlqueries/how-to-evaluate-text-to-sql-tools-in-2026-a-scorecard-template-for-accuracy-query-controls-and-5ej7
  - https://drogaieva.medium.com/snowflake-semantic-views-vs-dbt-metricflow-grain-non-additive-metrics-and-ai-readiness-30d450c7b2db
  - https://velog.io/@youngkiu/AI-agent-%EC%97%90%EA%B2%8C-%EC%82%AC%EB%82%B4-DB-%EB%A5%BC-%EC%9D%BD%ED%9E%88%EA%B8%B0-%EA%B6%8C%ED%95%9C%EC%9D%80-DB-%EC%97%90-%EB%A7%A1%EA%B8%B4-%EC%9E%91%EC%9D%80-MCP-%EC%84%9C%EB%B2%84-%EC%84%A4%EA%B3%84
tags: ["Agents", "Text-to-SQL", "Semantic-Layer", "Guardrail", "Evaluation"]
type: "wiki"
---

# Text-to-SQL: 안전 가드레일 ≠ 시맨틱 계약

운영 웨어하우스에서 Text-to-SQL이 틀리는 주원인은 **SQL 생성이 아니라 비즈니스 정의 누락**이다. SQL 안전 가드레일은 "무엇을 만질 수 있나"만 판정하고 "숫자가 무엇을 뜻하나"는 판정하지 않는다. 두 축을 분리해 설계·평가한다.

## 1. 정제 스키마 vs 운영 웨어하우스 갭

동일 30개 비즈니스 질의·동일 schema-literal SQL(사람이 스키마만 보고 작성, LLM 미채점)을 두 SQLite 웨어하우스에 실행한 결과(2026-12-15 공개 실험):

| 웨어하우스 | governed 메트릭 일치 |
| :--- | :--- |
| 정제(벤치마크형) | 30/30 |
| 운영형(관례 8종 적용) | **2/30** (일치 2건도 우연) |

단독으로 깨뜨린 질의 수 — 스키마에 없는 **관례**가 원인:

| 함정 | 스키마에 보이는 것 | 실제 의미 | 단독 파손 |
| :--- | :--- | :--- | :--- |
| 내부(QA·직원) 계정 | `is_internal` (고객 5%) | 절대 집계 제외 | 26/30 |
| soft delete | `deleted_at` | 삭제 주문 제외 | 19/30 |
| 리포팅 타임존 | zone 없는 timestamp | 현지 자정 기준 일/월 경계 | 15/30 |
| 통화 | `currency` + `fx_rates` | USD 환산 | 11/30 |
| 환불 | 별도 `refunds` | 순매출 | 9/30 |
| SCD2 이력 | `valid_from/valid_to` | 주문 시점 세그먼트 | 5/30 |
| 지역 코드 쓰레기값 | NULL / `''` / `'N/A'` | 단일 UNKNOWN | 3/30 |
| 이벤트 재적재 | 중복 `event_id` | 1회만 집계 | 2/30 |

- 가장 작은 함정(내부 계정 5%)이 가장 파괴적이다. 공개 리더보드 점수(예: BIRD test 상위 ~83%)는 이 관례 반영 여부를 말해주지 않는다. 비즈니스 문서를 컨텍스트로 준 엔터프라이즈 벤치(EntSQL)도 최고 15.9%.
- SCD2를 고객 키만으로 조인하면 이력 행 수만큼 주문이 중복 집계된다 — grain 축은 [[wiki/Agents/Text-to-SQL/Composite-Grain-Join-Keys.md]].

## 2. 안전 가드레일은 틀린 숫자를 통과시킨다

- sqlglot 기반 정책 가드레일(예: `QueryRail` v0.1.0 — 허용 테이블·컬럼, 테넌트 필터, DDL 금지, row limit)은 위 운영형 실험의 틀린 쿼리 **28/28을 모두 허용**했다. 가드레일로서는 정상 동작이며, README도 "semantics out of scope"를 명시한다.
- 따라서 가드레일 `allowed`를 `correct`로 읽지 않는다.
- 권한은 프롬프트·앱 정책이 아니라 **DB가 강제**(read-only role, 전용 DB 유저)하게 한다 — [[wiki/Agents/Text-to-SQL/NVIDIA-Auto-Ontology-MCP-NL2SQL-Contract.md]].

## 3. 시맨틱 계약 (엔진이 강제)

- 제외 계정·soft delete·타임존·통화·환불·SCD2·이벤트 dedup을 계약(YAML 등)으로 적고, **메트릭을 tool/view로 노출**해 에이전트가 필터를 건너뛸 수 없게 한다. 프롬프트 속 문서는 모델이 무시할 수 있지만 view는 우회할 수 없다.
- 계약은 예상한 질문만 커버한다. ad-hoc 질의를 위해 **기본 필터는 bypass 불가 view**로 둔다.
- 생성 힌트(Snowflake `AI_SQL_GENERATION`, verified queries 등)는 **컴파일러 강제 제약이 아니다** → 별도 컴파일·검증 계층 필요.

### 시맨틱 플래너 grain CTE 함정

- 측정값별 테이블 `grain`으로 개별 CTE 선집계 후 `FULL JOIN`하면 fan/chasm trap은 막는다.
- 그러나 **여러 소스에 걸친 코호트 필터가 한 측정값 CTE 내부에만** 걸리면 형제 CTE 집계는 필터되지 않는다(경계 조건). 필터는 모든 측정값 CTE에 전파됐는지 테스트한다.

## 4. 평가 경계 (스코어카드)

| 규칙 | 내용 |
| :--- | :--- |
| Hard gate | 테넌트 간 누출·금지된 쓰기는 가중 점수가 아니라 **0/탈락**. 1회 실패 = 해당 구성 탈락 |
| 스톱워치 구간 | SQL만 반환하는 API(예: Cortex Analyst REST)와 실행·요약까지 하는 관리형 에이전트(예: Genie)는 구간이 다르다 → 측정 전 경계를 정하거나 **분리 기록** |
| 가중치 | 측정 **전**에 고정. unknown 셀이 있으면 총점 미공개(재가중 금지) |
| 평가셋 | 독립 판정 holdout(≥100) + 별도 tuning set. 반복 실행은 같은 파티션에 둔다 |
| 참조 SQL | 기대값 정의일 뿐 권한 경계 아님 — 권한 프로브는 DB 강제 접근통제로 별도 측정(오수락·오거부 분리) |

## 5. 적용 체크리스트

1. 이해관계자가 실제로 묻는 질문 ~30개의 governed 정답을 손으로 한 번 만든다 → 사내 eval set.
2. 사람 머릿속 정의를 계약으로 옮기고 메트릭을 view/tool로 노출.
3. CI에서 에이전트 SQL을 governed 정답과 비교. 정의 하나를 바꿔 어떤 질문이 깨지는지 본다.
4. 안전 가드레일(read-only role 포함)은 유지하되 정확성 지표로 쓰지 않는다.

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/ERP-Text-to-SQL-RRF-Deterministic-RLVR.md]]
- [[wiki/Agents/Text-to-SQL/Agentic-Semantic-Layer.md]]
- [[wiki/Agents/Text-to-SQL/Composite-Grain-Join-Keys.md]]
- [[wiki/Agents/Text-to-SQL/Semantic-View-Single-Master.md]]
- [[wiki/Agents/Text-to-SQL/NVIDIA-Auto-Ontology-MCP-NL2SQL-Contract.md]]
- [[wiki/Agents/Text-to-SQL/Spider2-Quality-Gate-nl2sql.md]]
- [[wiki/Agents/Text-to-SQL/T2SQL-Benchmarks-2026.md]]
