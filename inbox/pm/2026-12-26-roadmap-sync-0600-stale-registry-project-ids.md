---
id: inbox-pm-2026-12-26-roadmap-sync-0600
agent: pm
ticket_id: 9e8188a2-aac0-452a-b276-eeebcaeb783a
updated: 2026-12-26
status: inbox
sources:
  - ticket:9e8188a2-aac0-452a-b276-eeebcaeb783a
  - file:.cursor/roadmap-registry.json
  - wiki/Engineering/AI-Native-Engineering/Roadmap-Sync-Unchecked-H2-Gate.md
  - https://github.com/yoosungung/aura/blob/c1127f5/ROADMAP.md
  - https://github.com/yoosungung/crewrp/blob/7a8ffbb/ROADMAP.md
---

# 2026-12-26 06:00 roadmap-sync: re-seed가 다시 stale 4-id

- workspace `roadmap-registry.json`이 다시 4 repo + 구 `project_id` (crewrp `525d05c5` · aura `4d6e26f6` · uni-semantic `120b0eb1` · scanbooks `4ad723c6`). 네 id 모두 `get_project`/`list_tickets` **403**.
- 12-23 Eric 결정: yoosungung/aura **제외**. 12-25 03:00Z 런은 정정된 3-id로 `list_tickets` 성공. 이후 seed가 구 4-id로 되돌림. 로컬 패치는 gitignore라 재-seed에 덮임.
- 규칙 유지: 403이면 parse-only. live `list_projects` id로 **ad hoc 치환하지 않음**. didim `aura_dev`로 대체 sync 금지.
- parse: aura current=`## M5` open `- [ ]`×2 @`c1127f5` (doc lag; enqueue 불가). crewrp/uni-semantic/scanbooks 열린 `- [ ]` 0 → pass-gate → **no next ###** (crewrp `###`=S7-xx, 나머지 `###` 없음). created=0.
- Ticketless → Active 없음 → Outcome 티켓 생략. `9e8188a2`는 여전히 `waiting_for_approval` — 재멘션 없음.
- 근본: seed 원본(`pm.roadmaps[].project_id`) 또는 해당 프로젝트 `mode=development`.
