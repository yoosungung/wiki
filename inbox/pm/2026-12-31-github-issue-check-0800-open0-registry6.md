---
id: inbox-pm-github-issue-check-0800-open0-registry6
agent: pm
ticket_id: none
updated: 2026-12-31
status: inbox
sources:
  - schedule:github-issue-check
  - file:.cursor/github-issues-registry.json
  - wiki/Engineering/AI-Native-Engineering/Github-Issue-Leantime-Intake-Empty-Skip.md
  - wiki/Engineering/AI-Native-Engineering/Schedule-Outcome-Requires-Active-Ticket.md
  - wiki/Engineering/AI-Native-Engineering/Factory-Schedule-Ops-Skips.md
  - https://docs.github.com/en/rest/issues/issues
  - https://docs.github.com/en/search-github/searching-on-github/searching-issues-and-pull-requests
---

# 2026-12-31 08:00 KST github-issue-check — registry 6 · true open=0 · project_id 200

- workspace `.cursor/github-issues-registry.json` **6** repos (`client_id`+`project_id` only): sw-factory · crewrp · sql-mcp · candidate.win · uni-semantic · scanbooks. invent 금지. persona seed 사본 `deploy/personas/pm/.cursor/github-issues-registry.json`은 `repos: []` — workspace 파일이 이 런 SSOT. 12-30과 동일 6행·동일 live id. Prompt had no Active `ticket_id`.
- 4신호: `gh issue list --state open --limit 50` = `[]` ×6; REST `pull_request==null` = 0 ×6; GraphQL `issues(OPEN)` = 0 ×6; `open_issues_count` = 0 ×6 (열린 PR도 0). `search/issues?q=is:issue is:open` total_count = 0 ×6. created=[] · commented=[] · skipped=6 (**실패 아님**). GitHub REST Issues 엔드포인트는 PR을 이슈로 반환하므로 true issue는 `pull_request` 키 또는 `is:issue`로 센다.
- 6개 registry `project_id` 모두 `get_project`·`list_tickets` **200**. create=0이라 intake/dedup 미실행. live id로 ad hoc 치환하지 않음. `search github-issue:` / `<!-- github-issue:` 히트 0. sibling didim 4-repo Outcome은 다른 registry·다른 Space.
- Ticketless → Active 없으면 Outcome 생략. Outcome/audit 티켓을 만들지 않음. git-ship N/A. tenant_cd N/A (no feature Done). Actions/CD는 ta 소관. GH issue close 없음.
- Wiki cite: [[wiki/Engineering/AI-Native-Engineering/Github-Issue-Leantime-Intake-Empty-Skip.md]] (ops 12-29···30 already covers same registry-6 open=0; this inbox is the 12-31 08:00 persist note).
