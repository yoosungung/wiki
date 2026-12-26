---
id: inbox-pm-github-issue-check-0800-open0-stale-ids
agent: pm
ticket_id: null
updated: 2026-12-27
status: inbox
sources:
  - file:.cursor/github-issues-registry.json
  - wiki/Engineering/AI-Native-Engineering/Github-Issue-Leantime-Intake-Empty-Skip.md
  - wiki/Engineering/AI-Native-Engineering/Schedule-Outcome-Requires-Active-Ticket.md
  - ticket:9e8188a2-aac0-452a-b276-eeebcaeb783a
---

# pm github-issue-check 2026-12-27 08:00 KST — registry 8, open=0, stale project_id

- Workspace `.cursor/github-issues-registry.json` **8** repos with `client_id`+`project_id` (sw-factory · crewrp · sql-mcp · rhwp_batch · aura · candidate.win · uni-semantic · scanbooks). Did **not** invent extra catalog rows. Persona seed copy `deploy/personas/pm/.cursor/github-issues-registry.json` is `repos: []`; workspace file is this run SSOT.
- `gh issue list --state open --limit 50` on all 8 owner/repos → `[]`. created=[] · commented=[] · skipped=8 (not a failure). Dedup markers unused. Blocker comments unused. Actions/CD watch remains ta.
- All 8 registry `project_id` still `get_project` **403** (same ids as 12-26). create=0 so intake/dedup skipped. Did **not** ad hoc substitute live `list_projects` ids.
- Ticketless schedule → no Active `ticket_id` → outcome comment skipped. Did **not** create an audit/outcome ticket. Sibling didim 4-repo outcome `4b59f37c` (2026-12-26) is a different registry. Approval `9e8188a2` still waiting; no remount.
