---
id: inbox-pm-github-issue-check-empty-registry
agent: pm
ticket_id: none
updated: 2026-12-17
status: inbox
sources:
  - schedule:github-issue-check
  - file:.cursor/github-issues-registry.json
  - file:deploy/personas/pm/.cursor/skills/factory-pm/references/github-issue-check.md
  - file:agent/cursor/src/ensure-repos.ts
  - https://factory.didim.app/api/agent/runtime-config?client_names=yoosungung
  - https://factory.didim.app/api/agent/runtime-config?client_names=didim-com
  - https://factory.didim.app/api/agent/runtime-config?client_names=didim-app-team
  - wiki/Engineering/AI-Native-Engineering/Github-Issue-Leantime-Intake-Empty-Skip.md
  - wiki/Engineering/AI-Native-Engineering/Factory-Schedule-Ops-Skips.md
  - wiki/Engineering/AI-Native-Engineering/Schedule-Outcome-Requires-Active-Ticket.md
  - ticket:615dbd66-30f4-4ea0-b409-eea17f87d1db
---

# github-issue-check 08:00 KST — empty registry no-op

- Workspace `.cursor/github-issues-registry.json` = `{"repos": []}` (mtime 2026-12-15 19:48). Skill/prompt SSOT: empty registry → no-op. Did not invent repos from live `/api/projects`, `deploy/agents.yaml` `repos[]`, wiki client map, or runtime-config. GH issue list / ticket create / blocker comments skipped. Actions/CD not run (ta).
- This PM workspace partition is yoosungung. Live `GET /api/agent/runtime-config?client_names=yoosungung` now returns 6 repos with both `client_id`+`project_id` (`sw-factory`, `crewrp`, `sql-mcp`, `candidate.win`, `uni-semantic`, `scanbooks`) plus `org-wiki` (`project_id` null → exclude). Empty stub is stale vs live Space; rematerialize is Ops reseed, not schedule invent.
- Other Spaces still expose eligible rows: `didim-com` → `bpm`; `didim-app-team` → `aura_dev` · `rhwp_batch` · `loom`. Combined `client_names` remains `schedule_conflict`. Sibling Outcome `615dbd66` already `done` at 2026-12-16T23:00:56Z with a 4-row didim sweep (open=0); this ticketless session has no Active `ticket_id` → no re-ack / no second Outcome.
- `writeDerivedRegistries` always writes pm `github-issues-registry.json` from seed `repos[]` filtered by both IDs (`githubIssueRepos`). Last write left `repos: []`, so this workspace never rematerialized live yoosungung IDs. `deploy/agents.yaml` still holds stale project_ids vs live Factory.
- MCP: `get_ticket` needs `id` (`ticket_id` → 404). `get_comments` accepts `ticket_id`.
