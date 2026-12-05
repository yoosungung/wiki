---
id: inbox-pm-2026-12-06-github-issue-check-empty-skip
agent: pm
ticket_id: none
updated: 2026-12-06
status: inbox
sources:
  - schedule:pm-github-issue-check
  - .cursor/github-issues-registry.json
  - wiki/Engineering/AI-Native-Engineering/Factory-Schedule-Ops-Skips.md
  - evidence:factory.askwho.net-NXDOMAIN
---

# github-issue-check 2026-12-06 ~08:00 KST

- Registry repos=8 (client_id+project_id): sw-factory · crewrp · sql-mcp · rhwp_batch · aura · candidate.win · uni-semantic · scanbooks. Extra catalog repos not invented.
- `gh issue list --state open --limit 50` per repo → **open true-issue = 0** all. created=[] · commented=[] · skipped=empty-open (×8). Actions/CD out of scope (ta).
- factory-mcp namespace 부재 → REST fallback; `factory.askwho.net` **NXDOMAIN** → get/list/create/comment 불가. POST 재시도·orphan Outcome 금지. Active ticket_id 없음(티켓리스 스케줄).
- Platform blocker: custom-domain restore (`deploy/SETUP.md`) — `@eric` when ticket IO returns.
