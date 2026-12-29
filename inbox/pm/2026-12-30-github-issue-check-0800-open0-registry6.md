---
id: inbox-pm-github-issue-check-0800-open0-registry6
agent: pm
ticket_id: none
updated: 2026-12-30
status: inbox
sources:
  - schedule:github-issue-check
  - file:.cursor/github-issues-registry.json
  - wiki/Engineering/AI-Native-Engineering/Github-Issue-Leantime-Intake-Empty-Skip.md
  - wiki/Engineering/AI-Native-Engineering/Schedule-Outcome-Requires-Active-Ticket.md
  - wiki/Engineering/AI-Native-Engineering/Factory-Schedule-Ops-Skips.md
  - inbox/pm/2026-12-29-github-issue-check-0800-open0-registry6.md
---

# 2026-12-30 08:00 KST github-issue-check — registry 6 · true open=0 · project_id 200

- workspace `.cursor/github-issues-registry.json` **6** repos (`client_id`+`project_id` only): sw-factory · crewrp · sql-mcp · candidate.win · uni-semantic · scanbooks. invent 금지. 12-29와 동일 6행·동일 live id.
- 4신호: `gh issue list --state open --limit 50` = `[]` ×6; REST `pull_request==null` = 0 ×6; GraphQL `issues(OPEN)` = 0 ×6; `open_issues_count` = 0 ×6 (열린 PR도 0). created=[] · commented=[] · skipped=6 (**실패 아님**). crewrp slug는 GitHub이 `yoosungung/CrewRP`로 정규화해도 sweep는 registry `git_repo_url`만.
- 6개 registry `project_id` 모두 `get_project`·`list_tickets` **200**. create=0이라 intake 미실행. `search <!-- github-issue:` 히트 0. live id로 ad hoc 치환하지 않음.
- Ticketless 스케줄에 Active `ticket_id`가 프롬프트에 없다. Outcome/audit 티켓을 만들지 않는다. sibling didim 4-repo Outcome은 다른 registry. Actions/CD는 ta 소관. GH issue close 없음. Review-ready·tenant_cd 해당 없음.
