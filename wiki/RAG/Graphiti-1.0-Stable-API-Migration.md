---
id: graphiti-1-0-stable-api-migration
title: "Graphiti 1.0: 안정 API · group_id 필수 · 검색 단일화"
status: canonical
owner: km
updated: "2026-12-28"
last_updated: "2026-12-28"
review_after: "2027-03-17"
sources:
  - https://github.com/getzep/graphiti/releases/tag/mcp-v2.0.0
  - https://github.com/getzep/graphiti/releases/tag/v1.0.1
  - https://pypi.org/project/graphiti-core/1.0.1/
  - https://github.com/getzep/graphiti/releases/tag/v1.0.0
  - https://github.com/getzep/graphiti/blob/main/MIGRATION.md
  - https://help.getzep.com/graphiti/getting-started/migrating-to-1-0
  - https://pypi.org/project/graphiti-core/
tags: ["RAG", "Graphiti", "Knowledge-Graph", "Migration", "MCP"]
type: "wiki"
---

# Graphiti 1.0: 안정 API · group_id 필수 · 검색 단일화

**Graphiti 1.0**(GH tip [v1.0.1](https://github.com/getzep/graphiti/releases/tag/v1.0.1); 최초 stable [v1.0.0](https://github.com/getzep/graphiti/releases/tag/v1.0.0))은 시간 지식 그래프의 **공개 API를 안정화**한다. 검색은 한 메서드, 노드/엣지 연산은 전용 네임스페이스. 1.0부터 semver — breaking은 다음 major만. **0.32.x는 CVE 보안 패치만**, 그 이전 0.x는 패치 없음. 마이그레이션을 강제하지 않으며 0.x에 머무를 수 있다.

## 배포 핀 (2026-12-18)

- GH tip **v1.0.1** ([release](https://github.com/getzep/graphiti/releases/tag/v1.0.1), 2026-12-17T15:35:50Z). 직전 tip **v1.0.0**(2026-12-16).
- PyPI `graphiti-core` latest 이제 **1.0.1** (`requires-python>=3.11,<4`). 2026-12-17 시점의 PyPI **0.32.1**/`1.0.0` 404 갭은 **해소**.
- 업그레이드 전 [MIGRATION.md](https://github.com/getzep/graphiti/blob/main/MIGRATION.md) · 코딩 에이전트용 [MIGRATION_PROMPT.md](https://github.com/getzep/graphiti/blob/main/MIGRATION_PROMPT.md). Python **3.11+**. 1.x 유지 핀: `graphiti-core>=1.0.1,<2`.
- 0.32.x는 CVE 보안 패치만 — 신규 기능은 1.x.

## Breaking — 호출 계약

| 이전 | 1.0 |
| :--- | :--- |
| group 생략 가능 | ingest·UUID 읽기/갱신/삭제는 non-empty `group_id`. list/search는 non-empty `group_ids`. 노드/엣지 객체 연산은 그 객체의 `group_id` |
| `EntityNode.get_by_uuid(driver, uuid)` / `edge.save(driver)` | `graphiti.nodes.entity.get_by_uuid(uuid, group_id=GROUP_ID)` / `graphiti.edges.entity.save(edge)` |
| `search()` · `search_()` · `_search()` | `search(query, group_ids=[GROUP_ID], scope=...)` → `SearchResults`. 사실 리스트가 필요하면 `.edges`. `query` 뒤 인자는 keyword-only |
| `Graphiti(uri, user, password)` | 드라이버를 만들어 `Graphiti(graph_driver=driver)` |
| `llm_client=` / `prompt_library=` | `llm_runtime=`. 레거시 prompt library 제거 |
| `add_episode(update_communities=True, ...)` | ingest 후 `build_communities(group_ids=[GROUP_ID])` |
| import 시 `.env` 자동 로드 | 앱에서 클라이언트 생성 **전에** 로드 |

- group ID 문자셋: ASCII 영숫자·`-`·`_`. 누락/빈값/기타 문자 → `GroupIdValidationError`. 공개 `get_default_group_id` 제거.
- 빈 group 레코드는 업그레이드 전 named group으로 이전. FalkorDB 0.x default graph는 `group_id='_'` → `default_db`.
- 커스텀 드라이버는 `search_ops` · `graph_ops` 등 operation property 구현. 레거시 인터페이스/훅 제거.
- Groq 클라이언트·extra, Python 3.10 지원 제거. Groq는 OpenAI-호환 엔드포인트.
- OpenAI generic/reranker 기본 모델 `gpt-6-luna`. Gemini 기본 `gemini-3.6-flash`, embedder 기본 `gemini-embedding-001` — 임베딩 모델을 바꾸면 기존 데이터 재임베딩.

## 신규

- **타입 계층**: `__parent_entity_type__` / `__parent_edge_type__`. `Person` 필터 검색이 `Employee`도 찾도록 parent label 유지.
- **레코드 갱신**: UUID+group_id로 entity node/edge/episode 업데이트. 이름·fact 변경 시 임베딩 재생성. community edge bulk save, 그룹 내 한 타입 엣지 일괄 삭제.

## MCP

- 참조 MCP/REST가 1.0 API. 읽기·변경 도구마다 group 명시.
- **`sse` transport 제거** — `http` 또는 `stdio`. YAML/env가 `sse`면 `--transport`를 줘도 기동 중단.
- MCP 큐는 rate limit · 5xx · connection error를 backoff 재시도.
- **MCP 서버 핀 (2026-12-27)**: [mcp-v2.0.0](https://github.com/getzep/graphiti/releases/tag/mcp-v2.0.0). Core **1.0.1**. 서버 기본 그룹 제거 — 호출마다 `group_id`/`group_ids`. 상세: [[wiki/RAG/Graphiti-MCP.md]].

## 설치

```bash
pip install 'graphiti-core==1.0.1'
# 또는 1.x 유지 핀
pip install 'graphiti-core>=1.0.1,<2'
```

## 🔗 관련 문서

- [[wiki/RAG/Graphiti-Architecture.md]]
- [[wiki/RAG/Graphiti-Overview.md]]
- [[wiki/RAG/Graphiti-MCP.md]]
- [[wiki/RAG/Graphiti-Search-Pipeline.md]]
- [[wiki/RAG/Graphiti-Usage-Flow.md]]
- [[wiki/RAG/000_RAG-MOC.md]]
