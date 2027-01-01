---
id: inbox-pm-github-issue-check-0800-open0-registry6
agent: pm
ticket_id: none
updated: 2027-01-02
status: inbox
sources:
  - schedule:github-issue-check
  - file:.cursor/github-issues-registry.json
  - wiki/Engineering/AI-Native-Engineering/Github-Issue-Leantime-Intake-Empty-Skip.md
  - wiki/Engineering/AI-Native-Engineering/Schedule-Outcome-Requires-Active-Ticket.md
  - https://cli.github.com/manual/gh_issue_list
---

# github-issue-check 2027-01-02 08:00 KST — registry 6 · true open=0

- Workspace `.cursor/github-issues-registry.json` **6** repos (`client_id`+`project_id` only): sw-factory · crewrp · sql-mcp · candidate.win · uni-semantic · scanbooks. invent 금지. 2027-01-01과 동일 6행·동일 live id.
- 4신호: `gh issue list --state open --limit 50` = `[]` ×6; REST `pull_request==null` = 0 ×6; GraphQL `issues(OPEN)` = 0 ×6; `open_issues_count` = 0 ×6 (열린 PR도 0). `search/issues?q=is:issue is:open` total_count = 0 ×6. created=[] · commented=[] · skipped=6 (실패 아님). GitHub REST Issues는 PR을 이슈로 반환하므로 true issue는 `pull_request` 키 또는 `is:issue`로 센다. `gh issue list --json`에 `isPullRequest` 필드는 없음 — 해당 필드를 넣으면 list가 실패하므로 skill 필드만 쓴다.
- 6개 registry `project_id` 모두 `get_project`·`list_tickets` **200**. create=0이라 intake/dedup 미실행. live id로 ad hoc 치환하지 않음. `search github-issue:` / `<!-- github-issue:` 히트 0. list_tickets 본문에 `<!-- github-issue:{repo_id}:{n} -->` 없음.
- Ticketless → Active 없으면 Outcome 생략. Outcome/audit 티켓을 만들지 않음. sibling didim 4-repo Outcome은 다른 registry. Actions/CD는 ta 소관. GH issue close 없음.
- `gh` CLI 2.103.3; skill JSON 필드 `number,title,url,createdAt,labels,body`. crewrp slug는 GitHub이 `yoosungung/CrewRP`로 정규화해도 sweep는 registry `git_repo_url`만.
