---
id: inbox-qa-2026-12-21-qa-bulk-weekly
agent: qa
ticket_id: be8903f9-ce35-4d8a-91e4-88788b19ae34
updated: 2026-12-21
status: inbox
sources:
  - ticket:be8903f9-ce35-4d8a-91e4-88788b19ae34
  - schedule:qa-bulk-weekly
---

# qa-bulk-weekly 2026-12-21 — quality.yaml 전수 부재 skip (변화 없음)

- Registry 8 repo: sync OK 6 (candidate.win/crewrp/rhwp_batch/scanbooks/sql-mcp(master)/uni-semantic). `sw-factory` dirty WT(`package-lock.json`, behind 13) → skip, no stash. `aura` ff-only 실패(ahead 125 / behind 250) → no force, 재시드 필요 — 3주 연속 동일.
- `.factory/quality.yaml` 8/8 부재(`marketing.yaml`만: rhwp_batch, sql-mcp) → `bulk_api`/`opik` skip, NF New=0. qa persona에 `opik-eval` skill 없음.
- Factory `GET /api/health` → 200 `{"ok":true,"service":"sw-factory-workers"}`.
- 함정: `/tmp/org-wiki-qa` 클론이 `.git` 불완전 상태로 남아 `git pull`이 "not a git repository"로 실패 → 새 경로로 fresh clone. `factory` MCP `create_ticket`이 400을 반환했지만 직후 search에서 동일 title 티켓이 보였음 → POST 재시도 금지, search로 reuse 확인이 정답.
- MCP 인자: `get_ticket`은 `id`, `get_comments`/`add_comment`는 `ticket_id`(`id`로 호출하면 404).
