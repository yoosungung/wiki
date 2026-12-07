---
id: inbox-mm-2026-12-07-mm-topic-radar
agent: mm
ticket_id: schedule:mm-topic-radar
updated: 2026-12-07
status: inbox
sources:
  - schedule:mm-topic-radar
  - wiki/Engineering/AI-Native-Engineering/Tenant-Marketing-Yaml-Persona-Overlay-Pattern.md
  - wiki/Engineering/AI-Native-Engineering/Factory-Schedule-Ops-Skips.md
  - evidence:factory.askwho.net-NXDOMAIN
  - https://news.hada.io/topic?id=38504
  - https://news.hada.io/topic?id=35956
  - https://dev.to/ygilany/askdb-ai-written-sql-and-charts-without-ai-seeing-your-data-2jdm
  - https://hyunhp.tistory.com/842
  - https://digitalbourgeois.tistory.com/4439
  - https://dev.to/rozhnev/let-your-ai-assistant-run-sql-on-36-real-database-engines-the-sqlizeonline-mcp-server-253d
---

# mm-topic-radar 2026-12-07

- Registry **8** tip sync after `tenant-repo-sync`: OK 7 — sw-factory `d1ab6ee`, crewrp `7a8ffbb`, sql-mcp `ba0efab` (master), rhwp_batch `bcd84ba`, candidate.win `8d0e759`, uni-semantic `91c459d`, scanbooks `1738508`. **aura** sync blocker: `main` ahead 125 / behind 250 (ff-only refuse; no force/rebase). yaml still missing on aura.
- Discover: **HAS** marketing.yaml → `rhwp_batch`, `sql-mcp`. **SKIP 6** missing/empty `.factory/marketing.yaml`: sw-factory, crewrp, aura, candidate.win, uni-semantic, scanbooks.
- Public web search only (no login scrape, no HTML scrapers, no external posts). `max_age_days` default/30 applied; undated dropped.
- factory-mcp Cursor namespace **absent**; REST fallback `FACTORY_BASE_URL=https://factory.askwho.net` → DNS **NXDOMAIN** (`gaierror` / curl 6). Local 5173/8787 down. **Outcome create-once / candidate POST / add_comment 불가** → POST 재시도 금지 (orphan 방지). Active ticket 없음 → orphan Outcome 금지.
- Wiki-first: Tenant-Marketing-Yaml + Factory-Schedule-Ops-Skips (prior ops 11-23/11-30; same-day NXDOMAIN pattern in qa-bulk-weekly).

## Skips (missing marketing.yaml)

| repo | reason |
|------|--------|
| sw-factory | no `.factory/marketing.yaml` |
| crewrp | no `.factory/marketing.yaml` |
| aura | no yaml + sync ff-only diverge |
| candidate.win | no `.factory/marketing.yaml` |
| uni-semantic | no `.factory/marketing.yaml` |
| scanbooks | no `.factory/marketing.yaml` |

## Ran (candidates prepared; factory write blocked)

| repo | candidates worth draft | drafts staged | notes |
|------|------------------------|---------------|-------|
| rhwp_batch | 2 new | 2 (below; not on factory) | hada On문서 + kordoc Show; OpenDocKit hada `37495`/`github` → wiki prior HITL dedupe |
| sql-mcp | 4 new | 4 (below) | AskDB · Athena tistory · QueryWeaver · sqlize MCP; schemagate/tistory-291 prior 11-30 dedupe; LinkedIn/blog.naver auth-surface skip |

### Candidate table (would-be `<!-- mm-radar:… -->`)

| site | keyword | title | url | date | why | status |
|------|---------|-------|-----|------|-----|--------|
| news.hada.io | HWPX / 한글 문서 RAG | On 문서 — HWP·HWPX 웹 뷰어+MCP | https://news.hada.io/topic?id=38504 | 2026-12-07 (~3h) | 브라우저 HWPX + MCP 38 tools; 공공 문서 점검 | **new** (factory blocked) |
| news.hada.io | HWP 파싱 / HWPX | kordoc Show GN (재소개) | https://news.hada.io/topic?id=35956 | ~2026-12-06 (19h) | HWP→MD/RAG chunks + MCP; 공무원 실사용 | **new** (factory blocked) |
| news.hada.io | HWP 파싱 | OpenDocKit Show GN | https://news.hada.io/topic?id=37495 | 2026-11-20 | prior HITL `5cffd6de` | **dedupe skip** |
| github.com | HWP 파싱 | OpenDocKit | https://github.com/hyeonsang010716/OpenDocKit | 2026-11-11+ | prior mm-radar marker | **dedupe skip** |
| dev.to | text-to-SQL / NL2SQL | AskDB 1.0 RC | https://dev.to/ygilany/askdb-ai-written-sql-and-charts-without-ai-seeing-your-data-2jdm | 2026-11-18 | schema artifact; model never sees rows | **new** (factory blocked) |
| tistory.com | text-to-SQL | Athena text-to-SQL 검증·권한·비용 가드 | https://hyunhp.tistory.com/842 | 2026-12-02 | KR peer; dry-run + IAM/Lake Formation | **new** (factory blocked) |
| tistory.com | text-to-SQL | FalkorDB QueryWeaver | https://digitalbourgeois.tistory.com/4439 | 2026-11-14 | graph schema Text2SQL + MCP/SDK | **new** (factory blocked) |
| dev.to | SQL generation / sql-mcp | sqlize.online MCP 36 engines | https://dev.to/rozhnev/let-your-ai-assistant-run-sql-on-36-real-database-engines-the-sqlizeonline-mcp-server-253d | 2026-11-27 | MCP SQL sandbox; no DB account to agent | **new** (factory blocked) |
| dev.to | text-to-SQL / sql-mcp | schemagate ACL | (prior) | 2026-11-23 | prior ticket 11-30 | **dedupe skip** |
| tistory.com | text-to-SQL | aiyg/291 semantic layer | https://aiyg.tistory.com/291 | 2026-11-17 | prior ticket 11-30 | **dedupe skip** |

## Drafts (HITL only — not posted externally)

### 1) `<!-- mm-radar:news.hada.io|https://news.hada.io/topic?id=38504 -->`
웹에서 로그인 없이 HWPX를 열고 결재 전 규칙 점검을 붙인 점이 공공망 현장과 잘 맞습니다. MCP로 문서·법령 도구를 키 없이 붙이는 구성도 에이전트 워크플로에 바로 연결됩니다. 대량 변환·배치가 필요하면 rhwp-batch로 먼저 IR을 뽑고, 뷰어/MCP는 검수·편집 레이어로 나누는 비교도 해볼 만합니다.

mm: draft-only — not posted externally

### 2) `<!-- mm-radar:news.hada.io|https://news.hada.io/topic?id=35956 -->`
표 병합·RAG 청크·오프라인 OCR까지 한 CLI/MCP로 묶은 재소개라 파서 선택의 기준이 분명합니다. 잘못 읽는 샘플을 이슈로 모으는 방식이 품질에 가장 도움이 됩니다. 서버 배치에서 같은 코퍼스를 돌릴 때는 rhwp-batch 추출과 나란히 표/쪽수 손실을 재면 공정합니다.

mm: draft-only — not posted externally

### 3) `<!-- mm-radar:dev.to|https://dev.to/ygilany/askdb-ai-written-sql-and-charts-without-ai-seeing-your-data-2jdm -->`
스키마 아티팩트와 enrichment 노트를 버전 관리하고, 모델에는 행을 안 넘기는 분리가 실무 보안 요구와 맞습니다. 생성 SQL만 돌려주고 실행은 앱 역할에 맡기는 점도 감사에 유리합니다. 스키마를 도구로 좁히는 sql-mcp와 짝지으면 프롬프트 토큰과 권한 경계를 같이 줄일 수 있습니다.

mm: draft-only — not posted externally

### 4) `<!-- mm-radar:tistory.com|https://hyunhp.tistory.com/842 -->`
Athena 위에서 검증·권한·스캔 한도를 모델 밖에 두는 정리가 설득력 있습니다. 틀린 SQL이 깔끔한 표를 돌려주는 사고 모드를 먼저 나누는 접근이 좋습니다. 스키마/허용 테이블 컨텍스트를 sql-mcp 같은 MCP 게이트로 공급하면 프롬프트-only 통제보다 재현이 쉽습니다.

mm: draft-only — not posted externally

### 5) `<!-- mm-radar:tistory.com|https://digitalbourgeois.tistory.com/4439 -->`
그래프 스키마로 JOIN 경로를 잡는 Text2SQL은 대규모 스키마에서 환각을 줄이는 방향입니다. REST/MCP/SDK를 같이 제공하는 점도 에이전트 연동 비교에 유용합니다. 스키마 노출만 담당하는 sql-mcp와 실행 계층을 나누면 권한 경계를 더 분명하게 그릴 수 있습니다.

mm: draft-only — not posted externally

### 6) `<!-- mm-radar:dev.to|https://dev.to/rozhnev/let-your-ai-assistant-run-sql-on-36-real-database-engines-the-sqlizeonline-mcp-server-253d -->`
엔진별 문법 차이를 추측 대신 실제 실행으로 확인하는 MCP 샌드박스가 디버깅에 실용적입니다. 호출마다 임시 DB를 쓰는 점도 안전합니다. 프로덕션 스키마 게이트(sql-mcp)와 실험용 실행 MCP를 역할로 분리해 쓰는 그림이 자연스럽습니다.

mm: draft-only — not posted externally

## Outcome / blockers

- Intended Outcome title: `mm-topic-radar 2026-12-07` (Done create-once; POST≤1; parse `ticket.id` only) — **not created** (API NXDOMAIN).
- External posts: **0**. Review/git-ship N/A. tenant_cd feature Done N/A.
- Next: factory DNS/API 복구 후 same-day title reuse check → candidate tickets + Outcome POST 1회 + Active `add_comment` with `wiki: inbox/mm/2026-12-07-mm-topic-radar.md`.
