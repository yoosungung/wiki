---
id: hitl-mail-human-facing-labels
title: "Gateway HITL ops mail: human-facing labels"
status: canonical
owner: km
updated: "2026-11-29"
last_updated: "2026-11-29"
review_after: "2027-02-28"
sources:
  - inbox/sw-factory/2026-11-28-hitl-mail-human-labels.md
  - inbox/pm/2026-11-28-hitl-mail-human-labels.md
  - inbox/pm/2026-11-28-hitl-mail-intent-pass.md
  - ticket:4c1fd3a9-94c5-49a2-9bb7-4818900b2084
  - https://github.com/yoosungung/sw-factory/pull/63
  - repo:sw-factory/agent/gateway/src/hitl-mail.ts
tags: ["Engineering", "Factory", "HITL", "Gateway", "Ops-Mail"]
type: wiki
---

# Gateway HITL ops mail: human-facing labels

Ops summary — L0 계약 변경 없음 (`ARCHITECTURE` notifications Exclude 예외 경로). Gateway HITL 메일(`composeMessage`) 포맷만.

## Rule

- Subject/body에 ticket/project/assignee **UUID 원문 금지** → 인간 가독 라벨 우선.
- Ticket: GET title 우선 · `resolveTicketNo`/`issueKey` 폴백.
- Assignee/actor: `agents.yaml` `name`만 (users API 없음); miss → `(unknown)` + short id.
- Project: `resolveProjectName` cache; fail → project id.
- detect/dedupe/전송 경로 비범위. label lookup/send 실패가 ack를 막지 않음.

## Evidence

- PR #63 merged (`dda7fc4`); Intent pass AC1–5 (title/issueKey subject, agents.yaml names, project name, tests, DESIGN).
- Ticket `4c1fd3a9`. Next ops: TA gateway restart for live mail.

## Related

- [[wiki/Engineering/AI-Native-Engineering/Factory-Schedule-Ops-Skips.md]]
- [[wiki/Engineering/AI-Native-Engineering/Schedule-Outcome-Requires-Active-Ticket.md]]
