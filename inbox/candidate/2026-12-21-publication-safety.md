---
id: inbox-candidate-2026-12-21-publication-safety
agent: candidate
ticket_id: bfe86a0b-d620-4cf2-aa83-1afbb8a5e5d8
updated: 2026-12-21
status: inbox
sources:
  - ticket:bfe86a0b-d620-4cf2-aa83-1afbb8a5e5d8
  - sha:9ed7bcd8a1c2a196e4ca51fe707928a697659156
---

# publication-safety 2026-12-21 — PASS clean-main

- local main == origin/main (0/0 diverge) → detach 불필요, `pull --ff-only` = up to date.
- `publication_gate.py --base origin/main` exit 0: zero-stance ongoing issue blockers 없음.
- HEAD=origin/main(9ed7bcd8), unpublished diff 없음 → push·Hugo 스킵, Done (clean-main 규칙 재확인).
- 함정: factory MCP `create_ticket`은 `{project_id, body:{...}}` 래퍼 필수 — top-level 필드는 400, `id` 키는 403. `get_comments`는 `ticket_id` 키(`id`는 404).
