---
id: inbox-pm-github-issue-check-0800-open0-registry6
agent: pm
ticket_id: none
updated: 2026-12-29
status: inbox
sources:
  - schedule:github-issue-check
  - file:.cursor/github-issues-registry.json
  - wiki/Engineering/AI-Native-Engineering/Github-Issue-Leantime-Intake-Empty-Skip.md
  - wiki/Engineering/AI-Native-Engineering/Schedule-Outcome-Requires-Active-Ticket.md
  - ticket:9e8188a2-aac0-452a-b276-eeebcaeb783a
  - https://cli.github.com/manual/gh_issue_list
---

# 2026-12-29 08:00 KST github-issue-check — registry 6 open=0 · live project_id 200

- workspace `.cursor/github-issues-registry.json` **6** repos (`client_id`+`project_id` only): sw-factory · crewrp · sql-mcp · candidate.win · uni-semantic · scanbooks. invent 금지. persona seed `deploy/personas/pm/.cursor/github-issues-registry.json`은 여전히 `repos: []` — workspace 파일이 이 런 SSOT. 12-28 대비 rhwp_batch·aura는 `project_id` 없음으로 registry에서 빠졌다(`9e8188a2`).
- 4신호: `gh issue list --state open --limit 50` = `[]` ×6; REST `pull_request==null` = 0 ×6; GraphQL `issues(OPEN)` = 0 ×6; `open_issues_count` = 0 ×6 (열린 PR도 0). created=[] · commented=[] · skipped=6 (**실패 아님**).
- 6개 registry `project_id` 모두 `get_project`·`list_tickets` **200**. 12-26···28의 stale-id 403은 해소. create=0이라 intake/dedup은 실행하지 않았고, live id로 ad hoc 치환하지 않았다. `search <!-- github-issue:` 히트 0.
- Ticketless → Active 없으면 Outcome 생략. Outcome/audit 티켓을 만들지 않음. sibling didim 4-repo Outcome(`9e5e4f0d` 등)은 다른 registry. Actions/CD는 ta 소관. GH issue close 없음.
