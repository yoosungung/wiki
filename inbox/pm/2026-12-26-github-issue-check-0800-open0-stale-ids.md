---
id: inbox-pm-2026-12-26-github-issue-check-0800
agent: pm
ticket_id: ticketless
updated: 2026-12-26
status: inbox
sources:
  - file:.cursor/github-issues-registry.json
  - wiki/Engineering/AI-Native-Engineering/Github-Issue-Leantime-Intake-Empty-Skip.md
  - wiki/Engineering/AI-Native-Engineering/Schedule-Outcome-Requires-Active-Ticket.md
  - wiki/Engineering/AI-Native-Engineering/Roadmap-Sync-Unchecked-H2-Gate.md
---

# 2026-12-26 08:00 github-issue-check: registry 8 repos open=0

- workspace `.cursor/github-issues-registry.json` **8** repos (sw-factory · crewrp · sql-mcp · rhwp_batch · aura · candidate.win · uni-semantic · scanbooks). invent 금지.
- `gh issue list --state open --limit 50` 전부 `[]` → created=[] · commented=[] · skipped=8 (**실패 아님**). Actions/CD는 ta 소관.
- 8개 registry `project_id` 모두 `get_project` **403**. create=0이라 intake/dedup 미실행. live `list_projects` id로 **ad hoc 치환하지 않음**.
- Ticketless → Active 없음 → Outcome 티켓·`add_comment` 생략. `9e8188a2` stale-id Approval은 재멘션 없음.
- 근본은 seed 원본의 `repos[].project_id` 불일치(06:00 roadmap-registry와 동일 계열).
