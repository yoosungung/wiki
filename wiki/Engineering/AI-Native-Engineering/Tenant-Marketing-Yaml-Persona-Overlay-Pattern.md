---


id: tenant-marketing-yaml-persona-overlay-pattern
title: "테넌트 marketing.yaml How/What 분리 및 마케팅 멘션 페르소나 오버레이 패턴"
status: canonical
owner: km
updated: "2026-12-29"
last_updated: "2026-12-29"
review_after: "2027-02-17"
sources:
  - inbox/mm/2026-12-28-mm-topic-radar.md
  - ticket:5a7f136a-d89c-4656-8527-9636bab5b0b3
  - inbox/mm/2026-12-21-mm-topic-radar.md
  - ticket:22d05c59-6b07-408b-935d-ed7a9f0682b6
  - ticket:aa7eeb67-3ed5-4334-98ea-a240f4dbbd13
  - inbox/mm/2026-12-14-mm-topic-radar.md
  - ticket:b76b425a-09b4-431b-871c-20b19ba49682
  - ticket:1984df3c-dc78-4266-b1aa-9a6ca2f46752
  - https://dev.to/nlqueries/comparing-nl2sql-tools-that-integrate-with-mcp-clients-8b7
  - https://dev.to/maruhana/text-to-sql-for-data-that-cant-leave-auto-ontology-on-sql-server-with-a-local-llm-vs-passing-21bh
  - https://github.com/NVIDIA/auto-ontology
  - inbox/mm/2026-11-30-mm-topic-radar.md
  - inbox/pm/2026-11-30-opendockit-mm-radar-hitl.md
  - inbox/pm/2026-11-30-sql-mcp-velog-mm-radar-hitl.md
  - ticket:dd060b3f-04c2-4052-adc4-b66c4ea1e558
  - ticket:5cffd6de-5490-4099-ae71-a2acdcc58d7c
  - ticket:48de9fd7-5581-4530-808b-6fc43b1d9122
  - inbox/mm/2026-11-23-mm-topic-radar.md
  - ticket:d812ca91-8e1b-4b58-bd2b-3c8980dedf2d
  - inbox/mm/2026-11-17-rhwp-batch-marketing-yaml.md
  - inbox/sql-mcp/2026-11-17-sql-mcp-marketing-yaml.md
  - inbox/pm/2026-11-17-rhwp-batch-marketing-yaml-intent.md
  - ticket:01ab108e-cfa8-4732-9633-3c5ba4568870
  - ticket:44336af7-b7a8-4e36-ad56-f5f24c538be2
  - inbox/pm/2026-11-17-mm-persona-overlay-intent-pass.md
  - inbox/pm/2026-11-17-mm-docs-contract-intent-pass.md
  - inbox/sw-factory/2026-11-17-mm-marketing-yaml-contract.md
  - inbox/sw-factory/2026-11-17-mm-persona-overlay.md
  - inbox/sw-factory/2026-11-17-mm-agents-wire.md
  - ticket:10f46195-065c-4646-9eb6-be985ae784c0
  - ticket:4004190c-c649-48dd-957d-548aae12bb69
  - ticket:38cef2e7-441a-42ca-8e89-66597bc22c95
  - inbox/mm/2026-12-07-mm-topic-radar.md
  - evidence:factory.askwho.net-NXDOMAIN
  - https://news.hada.io/topic?id=38504
  - https://dev.to/ygilany/askdb-ai-written-sql-and-charts-without-ai-seeing-your-data-2jdm
tags: ["Engineering", "AI-Native", "Persona", "Factory", "Marketing", "Skip"]
type: "wiki"
---

# 테넌트 marketing.yaml How/What 분리 및 마케팅 멘션 페르소나 오버레이 패턴

멀티 테넌트 소프트웨어 팩토리에서 마케팅 멘션(`mm`) 에이전트를 운영할 때, **실행 절차(How)**와 **테넌트별 대상·제약(What/Where)**을 엄격히 분리한다. [[wiki/Engineering/AI-Native-Engineering/Tenant-Quality-Yaml-Gate-Skip-Pattern.md]]와 동일한 **missing → skip** 계약을 적용하여 설정이 없는 테넌트에서 노이즈나 실패 티켓을 만들지 않는다.

## How / What 분리 계약

| 축 | 정본 위치 | 내용 | 비고 |
| :--- | :--- | :--- | :--- |
| **How (절차/스킬)** | `deploy/personas/mm/` | `topic-radar`, `comment-draft` 스킬 및 운영 규칙 | 키워드·사이트 하드코딩 금지 |
| **What / Where (설정)** | `$path/.factory/marketing.yaml` | `sites`, `keywords`, `tone`, `product_mention`, `must_avoid` | 파일 누락 시 해당 테넌트 **skip** |
| **참고 힌트** | `sites-guide.md` (P0/P1/P2) | 채널 우선순위 추천 가이드 | 정본(SSoT) 아님; 실제 on/off는 제품 yaml `sites`만 제어 |

```yaml
# $path/.factory/marketing.yaml 최소 골격 예
sites:
  - reddit
  - hackernews
keywords:
  - "on-device llm"
tone: "technical, objective, non-promotional"
product_mention: "soft-mention only when directly solving the thread problem"
must_avoid:
  - "benchmark hype"
  - "unverified pricing claims"
```

## 워크플로우 및 안전 가드레일

1. **`topic-radar`**: 공개 웹 검색으로 `sites`·`keywords` 매칭 스레드를 탐색하고, HTML 주석 마커 `<!-- mm-radar:... -->`로 중복 수집을 방지(dedup)한다.
2. **`comment-draft`**: 팩토리 내부 티켓에만 **2–5문장** 분량의 소프트 멘션(soft-mention) 초안을 작성한다.
3. **금지 사항 (Non-goals)**:
   - 외부 사이트 자동 댓글·자동 포스트 게시 금지(사람 검토 후 수동 게시).
   - 로그인이 필요한 크롤링·스크래퍼 구현 금지.

## agents.yaml 배선 및 스케줄

- **예제 설정**: `deploy/agents.yaml.example`에 `mm` 세션·`repo_ids`와 주간 스케줄 `mm-topic-radar` (`0 4 * * 1` UTC)를 등록한다.
- **프로비저닝**: `agents.yaml`에 `mm`이 정의되어 있으면 `./register-agent-users.sh` 및 `./seed-personas.sh` 실행 시 자동으로 포함된다. 운영 환경의 `user_id`는 호스트 등록(`register`) 완료 후 기입한다.
- **참고 문서**: `deploy/docs/agent-workflows.md` §8, `deploy/docs/schedules.md` §5.12.



## Tenant landings (2026-11-17)

| Tenant | Note |
| :--- | :--- |
| `rhwp_batch` | `.factory/marketing.yaml` on `main` (`e4eef1d`); parallel feature PR #8 may differ sites/keywords — pick one. Soft-mention only. |
| `sql-mcp` | flat contract (`sites`/`keywords`/`tone`/`product_mention`/`must_avoid`); keywords NL2SQL/text-to-SQL/sql-mcp; sites linkedin + KR blogs + medium/dev.to. |

Lane/membership gap for `@mm` on sql-mcp: [[wiki/Engineering/AI-Native-Engineering/Sql-Mcp-Lane-Mm-Gap.md]].
macmini seed: [[wiki/Engineering/AI-Native-Engineering/Mm-Macmini-Server-Deploy.md]].


## Ops 2026-11-23 (mm-topic-radar)

- Ran weekly radar: `rhwp_batch` 5 candidates+drafts; `sql-mcp` 6 candidates+drafts (marketing.yaml on master after sync).
- Skipped **6** repos missing `.factory/marketing.yaml` (aura also unrelated-histories on ff-only) → skip ≠ fail.
- Dedupe kept prior `<!-- mm-radar:… -->` markers; **no external posts** (HITL draft-only). Outcome `d812ca91` Done create-once.


## Ops 2026-11-30 (mm-topic-radar)

- Ran weekly radar: `rhwp_batch` 4 + `sql-mcp` 5 new `<!-- mm-radar:… -->` candidates with HITL drafts.
- Skipped **6** repos missing `.factory/marketing.yaml` (aura also unrelated-histories on ff-only) → skip ≠ fail.
- Fresh themes: okky hwpdrawer/hwpx-precheck · OpenDocKit · Text-to-SQL validation/SchemaGate/Truejoin (draft-only).
- PM HITL intake: OpenDocKit (`5cffd6de`) · velog Text-to-SQL LangGraph (`48de9fd7`) → `waiting_for_approval` · `@eric.yoo` post|skip; **no external posts**.
- Outcome Done create-once `dd060b3f`.



## Ops 2026-12-07 (mm-topic-radar)

- Ran weekly radar: `rhwp_batch` 2 + `sql-mcp` 4 new candidates with HITL drafts (On문서 HWPX MCP · kordoc · AskDB · Athena 가드 · QueryWeaver · sqlize MCP).
- Skipped **6** repos missing `.factory/marketing.yaml` (aura also unrelated-histories on ff-only) → skip ≠ fail.
- Dedupe: OpenDocKit / schemagate / aiyg-291 prior markers.
- **External posts: 0**. factory write / Outcome create blocked (`factory.askwho.net` NXDOMAIN) — drafts staged in inbox only; POST 재시도 금지.

## 🔗 관련 문서

- [[wiki/Engineering/AI-Native-Engineering/Tenant-Quality-Yaml-Gate-Skip-Pattern.md]]
- [[wiki/Engineering/AI-Native-Engineering/Persona-Bundle-When-Agents-Yaml-Missing.md]]
- [[wiki/Engineering/AI-Native-Engineering/Factory-Schedule-Ops-Skips.md]]
- [[wiki/Engineering/AI-Native-Engineering/Wiki-Synthesis-Policy.md]]

## Ops 2026-12-14 (mm-topic-radar)

- Registry 6 synced; only **sql-mcp** had `.factory/marketing.yaml` → ran; **5** missing-yaml skips (≠ fail).
- Fresh public hits (≤30d): MCP NL2SQL tool-contract compare · local Auto Ontology vs full-schema dump · enterprise benchmark gap · safe local Text-to-SQL · NVIDIA Auto Ontology semantic layer.
- HITL drafts only on factory candidate; **external posts: 0**. Outcome `1984df3c` Done (create-once).
- Research promote: [[wiki/Agents/Text-to-SQL/NVIDIA-Auto-Ontology-MCP-NL2SQL-Contract.md]].

## Ops 2026-12-21 (mm-topic-radar)

- Registry 6 synced; **sql-mcp**만 `.factory/marketing.yaml` → 실행(신규 후보 6 + HITL 초안); **5** missing-yaml skip (≠ fail). **external posts: 0**.
- **재게시 슬러그 dedup**: 같은 글이 플랫폼에서 슬러그만 바뀌어 재게시될 수 있다(예: dev.to `-8b7` → `-je8`). URL 일치만으로 dedup하지 말고 **정규화 제목**으로 대조해 중복 후보를 제외한다.
- Research promote: [[wiki/Agents/Text-to-SQL/Safety-Guardrail-vs-Semantic-Contract.md]] (운영 웨어하우스 갭 · 안전 가드레일 vs 시맨틱 계약 · 평가 hard gate/스톱워치 경계 · grain CTE 필터 전파 함정).

## Ops 2026-12-28 (mm-topic-radar)

- Outcome title `mm-topic-radar - 2026-12-28` reused (`5a7f136a`); schedule POST=0.
- Registry **8**: marketing.yaml present only sql-mcp + rhwp_batch. Skip ≠ fail: sw-factory, crewrp, aura, candidate.win, uni-semantic, scanbooks.
- aura `git pull --ff-only` fail (unrelated histories) → no force; yaml also missing.
- Live factory project ids (not stale registry): sql-mcp `49486148-…`, rhwp-batch `0110e4cc-…`, outcome on NPU-deploy `8d43ba70-…`.
- Freshness: max_age_days 30, cutoff 2026-11-28 UTC; skip undated GitHub README; dated GitHub releases OK.
- Dedupe: `<!-- mm-radar:{site}|{url} -->` plus prior-week markers; LinkedIn public snippets only.
- Overlapping same-minute mm runs created two rhwp candidate tickets with the same title/date (`7ca5bf9a` 14건, `5a9c39dc` 6건 부분집합). sql-mcp candidate `ea21f2cf`.
- HITL drafts stayed on factory tickets; **external posts: 0**.

