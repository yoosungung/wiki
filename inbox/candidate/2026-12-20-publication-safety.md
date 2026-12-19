---
id: inbox-candidate-2026-12-20-publication-safety
agent: candidate
ticket_id: 50cca6c7-cb93-456d-b4c8-1a8943c13d49
updated: 2026-12-20
status: inbox
sources:
  - ticket:50cca6c7-cb93-456d-b4c8-1a8943c13d49
  - schedule:publication-safety-0300-kst
  - sha:d63c142b2470ad2d7d9a8be34208d5f5760172d1
---

# publication-safety 2026-12-20

- fetch → local `main`==`origin/main` (`d63c142b`, 0/0, clean) → diverge 없음, detach 불필요 → `pull --ff-only` no-op.
- `publication_gate.py --base origin/main` **exit 0 PASS** (zero-stance ongoing blockers 없음). unpublished diff empty → Done without push/Hugo. empty-overwrite 해당 없음.
- factory-mcp 함정: `create_ticket`은 필드를 `body` 객체 안에 넣어야 한다(top-level 필드 → 400, 미생성). `get_comments`는 `ticket_id` 키(`id` → 404).
