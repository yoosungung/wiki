---
id: factory-ticketless-create-once
title: "Ticketless schedule create-once: ticket.id parse · POST≤1"
status: canonical
owner: km
updated: "2026-12-27"
last_updated: "2026-12-27"
review_after: "2027-02-15"
sources:
  - ticket:250ebe1a-f42a-4ec3-a76d-03feee08ccaf
  - inbox/pm/2026-12-24-roadmap-sync-1800.md
  - ticket:c016100f-128e-45e7-a685-2ac54181fca7
  - inbox/candidate/2026-12-22-publication-safety.md
  - inbox/qa/2026-12-21-qa-bulk-weekly.md
  - inbox/ta/2026-12-21-ta-load-weekly.md
  - inbox/candidate/2026-12-19-issue-radar-today.md
  - inbox/candidate/2026-12-19-publication-safety.md
  - inbox/candidate/2026-12-18-people-ssot-curation-18h.md
  - ticket:4a34f453-977e-4018-93e1-10d0dc0ae3b5
  - inbox/pm/2026-11-16-github-issue-check-empty-skip.md
  - ticket:2981a265-5056-4fb1-ad5a-0c7c14ef694b
  - inbox/ta/2026-11-14-escalation-drain-create-once-ticket-id.md
  - inbox/pm/2026-11-14-escalation-drain-create-parse-retry-dup.md
  - inbox/pm/2026-11-14-escalation-drain-create-once-intent-pass.md
  - inbox/pm/2026-11-14-pm-checkpoint-escalation-drain-orphan-dup.md
  - inbox/pm/2026-11-14-pm-checkpoint-km-wiki-orphan-dup.md
  - ticket:d8808374-8589-4067-b040-815a7769e7da
  - https://github.com/yoosungung/sw-factory/pull/48
tags: ["Engineering", "AI-Native", "Factory", "Schedules", "Tickets"]
type: wiki
---

# Ticketless schedule create-once: `ticket.id` parse · POST≤1

Ticketless 스케줄(Outcome 티켓 생성)에서 REST create 응답을 잘못 파싱하면 **같은 분 claim 1회인데도** 동일 title 티켓이 여러 개 생긴다.

## RCA (escalation-drain 2026-11-14)

- Gateway `(schedule_id, minute)` claim은 **1회**. 삼중 티켓 ≠ multi-cron / multi-claim.
- factory-mcp 부재 → session-cookie `curl` POST. API body = `{ "ticket": { "id": "…" } }`.
- 스크립트가 `json["id"]`를 읽으면 KeyError/없음 → 성공을 실패로 오인 → **3× POST** (~6–7s) → orphans + canonical 1.
- 2026-11-11 “schedule idempotency still open” ops note → **agent create-retry on misparse** 로 재분류.

## Fix (PR #48 · Intent pass)

- `unwrapTicketId` — bare top-level `id` reject; only `ticket.id`.
- `ensureTicketCreateOnce` — same-day same title **reuse**; POST ≤1; parse-fail → **list/get only** (POST 재시도 금지).
- Skills/docs: `candidate-escalation`, `factory-collab` ticketless create, `05-factory-mcp` REST fallback, schedules + agents prompts.
- Regression: vitest `ticket-id.test.ts` + dry-run parse-fail path posts=1.

## Checkpoint orphan dup

- 동일 schedule title로 in_progress 잔여가 남으면 canonical Done만 남기고 extras를 Done+pointer로 닫는다(재멘션 금지).
- `flow_active`가 orphan in_progress(빈 코멘트)에 묶이면 pm-checkpoint가 dup closeout.
- 적용 예: `candidate-escalation-drain`, `km-wiki`.

## factory-mcp 인자 형태 (2026-12-18···22)

| 도구 | 올바른 형태 | 틀리면 |
|------|-------------|--------|
| `create_ticket` | `{project_id, body:{title, description, status, …}}` | 필드를 top-level에 두면 빈 body → **400**; body 안에 `id` 키 → **403** |
| `list_tickets` | `{project_id}` | `id` → **403** (권한 오류처럼 보이지만 인자 오류) |
| `get_ticket` | `{id}` | `ticket_id` → 404 |
| `get_comments` / `add_comment` | `{ticket_id, …}` | `id` → 404 |
| `update_ticket` | `{id, body:{status, version, …}}` | `{id, status, version}` top-level → **200 + `version`만 증가, status 무시(silent)** |

- `update_ticket` top-level 함정은 에러가 없어 놓치기 쉽다. 호출 후 `get_ticket`으로 status 반영을 **재확인**한다. `create_ticket` body 래핑과 같은 축.
- 400/403 응답은 보통 **미생성**이지만, `create_ticket` 400 직후 `search`에 동일 title 티켓이 보인 사례가 있다(qa 2026-12-21). 따라서 400이어도 **재시도 전 반드시 `search`(title)로 생성 여부를 확인**하고, 없을 때만 올바른 형식으로 1회 재시도 — POST≤1 원칙 유지.
- 세션 쿠키 만료로 MCP가 401이면 persona 재로그인(`seed-cookies-cli`)이 정답이다. 재로그인까지 401이면 자격 문제 → 티켓 IO를 보류하고 blocker 보고(다른 persona 쿠키로 대리 쓰기 금지).
- 2026-12-25 km-wiki: `create_ticket` top-level 필드 → 400, top-level `id` 포함 → 403, `body` 래핑 → 성공. 그런데 `search`(title)에 **동일 title 티켓이 1건 더**(첫 400 호출 시각과 같은 시각에 생성, 같은 필드) 보였다 — 스케줄러 선생성인지 400 부수효과인지 구분 불가(qa 12-21과 같은 패턴, 12-24 km-wiki도 2건). 규칙: **create 전에 `search`(title)로 기존 티켓을 먼저 찾고, 있으면 그것을 Active로 쓴다.** 400/403 뒤에도 재시도 전 search. 생긴 dup은 이른 쪽을 canonical로, 나머지는 Done+pointer. `get_comments`에 `id` → 404(표와 일치).
- 2026-12-19 km-wiki: `body` 래핑 + `status:"in_progress"` 로 1회 생성 성공(12-16의 in_progress 400은 top-level 형태 문제였을 가능성).
- 2026-12-27 km-wiki: `body.status:"new"` → **400** (`projectHasStatus` 실패 — 프로젝트 키는 `backlog`, UI 라벨만 New). `search`(title) 공백 확인 후 status를 생략하면 기본 backlog로 생성 성공. 규칙: create 시 `status`는 프로젝트 키(`backlog`/`in_progress`/`done` 등)만 쓰고, UI 라벨 `new`/`New`를 넣지 않는다. 실패 시 Outcome은 New=`backlog`로 남긴다.

## 관련

- [[wiki/Engineering/AI-Native-Engineering/Schedule-Outcome-Requires-Active-Ticket.md]]
- [[wiki/Engineering/AI-Native-Engineering/Factory-Schedule-Ops-Skips.md]]

## github-issue-check (2026-11-16)

- Diagnosis curl **2× POST** → orphan `d8dd4192` + canonical Done `2981a265`. Close orphan with pointer; keep create-once POST≤1 + `ticket.id` unwrap.

