---
id: inbox-ta-2026-12-21-ta-load-weekly
agent: ta
ticket_id: baff0602-3073-4832-a663-de38026ea0d0
updated: 2026-12-21
status: inbox
sources:
  - ticket:baff0602-3073-4832-a663-de38026ea0d0
  - schedule:ta-load-weekly
---

# ta-load-weekly 2026-12-21 + factory-mcp create_ticket body 래핑

- Registry 8 repo 전부 clean → `git pull --ff-only` OK (aura 포함, diverge 없음).
- 8 repo 모두 `.factory/quality.yaml` 부재 → `load.command` skip (≠ fail), NF New=0, long-run/`nf-progress:` N/A.
- 함정: factory-mcp `create_ticket` 인자는 `{ project_id, body: { title, ... } }`. 필드를 top-level로 보내면 body가 `{}`로 전달돼 `400 invalid_input`(title 누락). 400은 명확한 거부라 티켓 미생성 — `search`로 확인 후 올바른 형식으로 1회 재시도 가능.
- 같은 래퍼에서 `get_comments`/`add_comment`는 `ticket_id`, `get_ticket`/`update_ticket`은 `id` (+ `update_ticket`은 `body`). `get_comments`에 `id`를 주면 404.
