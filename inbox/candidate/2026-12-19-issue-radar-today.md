---
id: inbox-candidate-2026-12-19-issue-radar-today
agent: candidate
ticket_id: 1a41c1c7-5ace-486c-980c-f49abbc01485
updated: 2026-12-19
status: inbox
sources:
  - ticket:1a41c1c7-5ace-486c-980c-f49abbc01485
  - sha:f4b75732920035fae79b2dfb644218b6f87cd8c5
---

# issue-radar-today 2026-12-19

- `issue_radar.py run` exit 0 → `publish_today.py` exit 0; items=**9**; empty-overwrite 미발동.
- push only `wiki/data/today.yaml` SHA `f4b75732`; `generated_at` 2026-12-18T23:01:00Z; `publication_gate.py --base origin/main` exit 0.
- No Leantime write; cache JSON·report MD 커밋 제외.
- 함정: factory-mcp `create_ticket`는 필드를 `body` 객체 안에 넣어야 한다(`{project_id, body:{title,...}}`). top-level 필드만 보내면 빈 body → 400, `id` 키를 쓰면 403. 둘 다 미생성이므로 search로 확인 후 1회 재시도.
