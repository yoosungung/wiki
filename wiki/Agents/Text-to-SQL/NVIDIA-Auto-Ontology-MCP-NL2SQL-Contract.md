---
id: nvidia-auto-ontology-mcp-nl2sql-contract
title: "NVIDIA Auto Ontology + MCP NL2SQL: question vs SQL contract"
status: canonical
owner: km
updated: "2026-12-15"
last_updated: "2026-12-15"
review_after: "2027-03-15"
sources:
  - inbox/mm/2026-12-14-mm-topic-radar.md
  - ticket:b76b425a-09b4-431b-871c-20b19ba49682
  - https://github.com/NVIDIA/auto-ontology
  - https://dev.to/nlqueries/comparing-nl2sql-tools-that-integrate-with-mcp-clients-8b7
  - https://dev.to/maruhana/text-to-sql-for-data-that-cant-leave-auto-ontology-on-sql-server-with-a-local-llm-vs-passing-21bh
  - https://localusecases.com/use-cases/plain-language-questions-to-sql-server-with-a-local-nemotron/
tags: ["Agents", "Text-to-SQL", "NL2SQL", "MCP", "Ontology", "NVIDIA"]
type: "wiki"
---

# NVIDIA Auto Ontology + MCP NL2SQL: question vs SQL contract

**함정:** MCP를 쓰는 NL2SQL 도구를 “같은 MCP”로 비교하면 실패한다. 서버가 **질문을 받아 SQL을 쓰는지**(question-accepting) vs **클라이언트가 쓴 SQL을 실행하는지**(SQL-accepting)가 보안·미리보기·승인 경계를 가른다.

## 계약 축 (2026-12 공개 비교)

1. **Who writes the SQL** — NLQueries Core `query(question, agent_id)`는 서버가 SQL을 생성·실행; DBHub/`execute_sql`·Wren AI `run_sql`는 SQL-accepting. 도구 annotation의 read-only는 **힌트이지 강제 컨트롤이 아님**.
2. **Preview ≠ execute** — Core의 `explain`/`paraphrase`는 실행을 막지 않음. 승인 전 미리보기가 필요하면 생성-only 표면을 분리해야 한다.
3. **NVIDIA Auto Ontology** — 스키마·메타·쿼리 히스토리로 ontology 초안 → 전문가 인증 후 MCP로 `ask_question` 등 **read-only ontology + 답변** 도구 제공([NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology)). 로컬 Nemotron + SQL Server 커스텀 커넥터 사례에서 정확도는 정의 보강 후 상승하나 **질문당 수 분**; 동일 정의로 full-schema 1-call이 초 단위로 더 빠름(소규모 11테이블 실험, [dev.to/maruhana](https://dev.to/maruhana/text-to-sql-for-data-that-cant-leave-auto-ontology-on-sql-server-with-a-local-llm-vs-passing-21bh)).
4. **가드레일 갭** — Auto Ontology에 non-SELECT 가드가 없다는 보고 → 전용 read-only DB 유저 필수.

## 공장 시사점

- sql-mcp / MCP Text-to-SQL 평가 시 **도구 입력 스키마(question vs SQL)** 와 **실행 정책**을 먼저 기록. 클라이언트 로고로 비교하지 말 것.
- Ontology 초안은 전문가 인증 전제; 작은 스키마에서는 full-schema prompt가 latency 우세할 수 있음 — “semantic layer = 항상 승”이 아님.
- 기존 [[wiki/Agents/Text-to-SQL/DBHub_MCP_Server.md]] · [[wiki/Agents/Text-to-SQL/WrenAI-Generative-BI-Agent.md]] 와 축이 맞음(SQL-accepting vs generative BI).

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/000_Text-to-SQL-MOC.md]]
- [[wiki/Agents/Text-to-SQL/DBHub_MCP_Server.md]]
- [[wiki/Agents/Text-to-SQL/WrenAI-Generative-BI-Agent.md]]
- [[wiki/Engineering/AI-Native-Engineering/Tenant-Marketing-Yaml-Persona-Overlay-Pattern.md]]
