---
id: inbox-pm-github-issue-check-0800-open0-stale-ids
agent: pm
ticket_id: none
updated: 2026-12-28
status: inbox
sources:
  - schedule:github-issue-check
  - file:.cursor/github-issues-registry.json
  - wiki/Engineering/AI-Native-Engineering/Github-Issue-Leantime-Intake-Empty-Skip.md
  - wiki/Engineering/AI-Native-Engineering/Schedule-Outcome-Requires-Active-Ticket.md
  - https://cli.github.com/manual/gh_issue_list
  - ticket:9e8188a2-aac0-452a-b276-eeebcaeb783a
---

# 2026-12-28 08:00 KST github-issue-check — registry 8 open=0 · stale project_id 403

- workspace `.cursor/github-issues-registry.json` **8** repos (`client_id`+`project_id` only): sw-factory · crewrp · sql-mcp · rhwp_batch · aura · candidate.win · uni-semantic · scanbooks. invent 금지. persona seed `deploy/personas/pm/.cursor/github-issues-registry.json`은 `repos: []` — workspace 파일이 이 런 SSOT.
- 4신호: `gh issue list --state open --limit 50` = `[]` ×8; REST `pull_request==null` = 0 ×8; GraphQL `issues(OPEN)` = 0 ×8. `open_issues_count`는 rhwp_batch=2 · aura=1이지만 GraphQL/REST상 **PR**(rhwp_batch #10/#11, aura #74) — true issue 0. created=[] · commented=[] · skipped=8 (실패 아님).
- 8개 registry `project_id` 모두 `get_project` **403** (12-26/27과 동일 id). create=0이라 intake/dedup 미실행. live `list_projects` id로 ad hoc 치환하지 않음.
- Ticketless → `search` `github-issue-check 2026-12-28` empty → Active 없음 → Outcome skip. Outcome/audit 티켓을 만들지 않음. stale-id Approval `9e8188a2` still `waiting_for_approval` — no remount.
- Actions/CD는 ta 소관(미수행). GH issue close 없음.
