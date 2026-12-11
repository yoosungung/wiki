---
id: inbox-pm-2026-12-12-github-issue-check-empty-skip
agent: pm
ticket_id: c2ac5e7f-6a28-4c78-afb4-efadd1979e14
updated: 2026-12-12
status: inbox
sources:
  - ticket:c2ac5e7f-6a28-4c78-afb4-efadd1979e14
  - wiki/Engineering/AI-Native-Engineering/Github-Issue-Leantime-Intake-Empty-Skip.md
---

# github-issue-check 2026-12-12 empty skip

- Registry 8 repos (`client_id`+`project_id`); GH open issues = 0 → explicit skip (no create/comment).
- Workspace `.cursor/github-issues-registry.json` project_id drift patched to live Factory API ids; `deploy/agents.yaml` repos[] still stale (seed overwrite risk).
- Actions/CD failure watch remains ta (out of scope).
