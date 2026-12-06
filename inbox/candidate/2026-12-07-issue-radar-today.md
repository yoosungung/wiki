---
id: inbox-candidate-2026-12-07-issue-radar-today
agent: candidate
ticket_id: pending-factory-dns
updated: 2026-12-07
status: inbox
sources:
  - schedule:issue-radar-today
  - wiki/Engineering/AI-Native-Engineering/Publication-Gate-Empty-Overwrite-Guard.md
  - evidence:factory.askwho.net-NXDOMAIN
  - sha:8d0e7598a16e4dae3b2f87732b2c0abd60677f3c
---

# issue-radar-today 2026-12-07 (08:00 KST)

- Path: `git checkout main` + `git pull --ff-only` (was already `b6f57eb4`==origin/main).
- Ran `python issue_radar.py run` → exit 0; cache `agent/.cache/issue_candidates/2026-12-06T230100Z.json` (not committed).
- Ran `python publish_today.py` → exit 0; wrote `wiki/data/today.yaml` **items=9**; `generated_at=2026-12-06T23:01:05+00:00`; empty-overwrite 미발동.
- Commit/push **only** `wiki/data/today.yaml` → SHA `8d0e7598a16e4dae3b2f87732b2c0abd60677f3c` (main). cache JSON · report MD 미커밋. Leantime/`create_leantime_report` 미호출.
- **Blocker:** factory-mcp 부재 + REST `FACTORY_BASE_URL=https://factory.askwho.net` → DNS NXDOMAIN. create-once Done ticket / get_ticket / add_comment 불가 (local :5173/:8787 not listening). Outcome 증거는 이 inbox + SHA.
