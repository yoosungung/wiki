---
id: inbox-candidate-2026-12-19-publication-safety
agent: candidate
ticket_id: 1fe0278d-ffe8-4d8f-b7a8-3a277201666f
updated: 2026-12-19
status: inbox
sources:
  - ticket:1fe0278d-ffe8-4d8f-b7a8-3a277201666f
  - schedule:publication-safety-0300-kst
  - sha:fd6b988bf4c1a148e7705b30c50888c1c4a93345
---

# publication-safety 2026-12-19 (03:00 KST)

- fetch → local main == origin/main (`fd6b988b`, ahead/behind 0/0) → Pass 스택 diverge 없음, detach 불필요; `pull --ff-only` no-op.
- `publication_gate.py --base origin/main` **exit 0 PASS** (zero-stance ongoing issue blockers 없음).
- clean-main + unpublished empty → Done without push/Hugo. empty-overwrite 해당 없음. No Leantime.
- 함정: factory-mcp `create_ticket`은 `{project_id, body:{...}}` 형태 — 필드를 top-level에 두면 400. `get_comments`는 `ticket_id` 키(`id`면 404).
