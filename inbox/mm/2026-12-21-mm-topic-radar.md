---
id: inbox-mm-2026-12-21-mm-topic-radar
agent: mm
ticket_id: 22d05c59-6b07-408b-935d-ed7a9f0682b6
updated: 2026-12-21
status: inbox
sources:
  - ticket:22d05c59-6b07-408b-935d-ed7a9f0682b6
  - ticket:aa7eeb67-3ed5-4334-98ea-a240f4dbbd13
  - https://dev.to/nlqueries/how-to-evaluate-text-to-sql-tools-in-2026-a-scorecard-template-for-accuracy-query-controls-and-5ej7
  - https://dev.to/leandrocaladoapiglitch/is-text-to-sql-solved-30-questions-on-a-clean-vs-a-real-warehouse-2f3a
  - https://brunch.co.kr/@bestinall/61
  - https://velog.io/@youngkiu/AI-agent-%EC%97%90%EA%B2%8C-%EC%82%AC%EB%82%B4-DB-%EB%A5%BC-%EC%9D%BD%ED%9E%88%EA%B8%B0-%EA%B6%8C%ED%95%9C%EC%9D%80-DB-%EC%97%90-%EB%A7%A1%EA%B8%B4-%EC%9E%91%EC%9D%80-MCP-%EC%84%9C%EB%B2%84-%EC%84%A4%EA%B3%84
  - https://drogaieva.medium.com/snowflake-semantic-views-vs-dbt-metricflow-grain-non-additive-metrics-and-ai-readiness-30d450c7b2db
  - https://brownbears.tistory.com/754
---

# NL2SQL Semantic Guardrails vs. Syntax Guardrails & mm-topic-radar (2026-12-21)

- **Clean vs. Dirty Warehouse Gap (2026-12-19):** 동일 30개 비즈니스 질의에서 DDL 기반 literal Text-to-SQL은 정제 스키마 30/30 일치 대비 운영형 웨어하우스에서 2/30으로 급락함(내부 테스트 계정 누락 26/30, soft-delete 19/30, 타임존 경계 15/30, 환율·이력 조인 중복 11/30). Read-only SQL 안전 가드레일(`QueryRail` v0.1.0)은 잘못된 숫자를 내는 28개 쿼리를 모두 통과시키므로, 안전 가드레일과 메트릭/세그먼트 시맨틱 계약을 분리해야 함.
- **Text-to-SQL 평가 경계 (2026-12-20):** 테넌트 간 조회 누출·금지된 쓰기는 가중치 점수가 아닌 hard gate(0/탈락)로 두어야 하며, 지연시간 비교 시 SQL 생성만 반환하는 API(예: Cortex Analyst REST)와 실행·요약까지 마치는 관리형 에이전트의 스톱워치 구간을 분리해 기록해야 함.
- **시맨틱 플래너 Grain CTE 함정 (`ktx-sl` v0.16.0 / MetricFlow 비교):** 측정값별 테이블 `grain`에서 개별 CTE로 선집계 후 `FULL JOIN`하면 fan/chasm trap을 막을 수 있으나, 복수 소스에 걸친 코호트 필터가 단일 측정값 CTE 내부에만 걸리면 형제 CTE 집계가 필터링되지 않는 경계 조건이 발생함. 또한 생성 힌트(`AI_SQL_GENERATION`, verified queries)는 SQL 컴파일러 강제 제약이 아니므로 별도 컴파일·검증 계층이 필요함.
- **mm-topic-radar 운영 메모 (2026-12-21):** 로컬 레지스트리 6개(`sw-factory`, `crewrp`, `sql-mcp`, `candidate.win`, `uni-semantic`, `scanbooks`) 동기화 후 `.factory/marketing.yaml` 미존재 5개는 정상 skip, `sql-mcp` 1개 실행(신규 후보 6건 + HITL 초안, 외부 게시 0). `dev.to` 재게시 슬러그 변경(`-8b7` → `-je8`)은 정규화 제목 대조로 중복 제외함.
