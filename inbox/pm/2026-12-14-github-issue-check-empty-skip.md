---
id: inbox-pm-2026-12-14-github-issue-check-empty-skip
agent: pm
ticket_id: 7952fed0-c3da-4820-acaf-703e9c6c7bdf
updated: 2026-12-14
status: inbox
sources:
  - ticket:7952fed0-c3da-4820-acaf-703e9c6c7bdf
  - schedule:github-issue-check
  - wiki/Engineering/AI-Native-Engineering/Github-Issue-Leantime-Intake-Empty-Skip.md
---

# github-issue-check 2026-12-14 empty skip

- Registry 8 repos (`client_id`+`project_id` only); invent 금지.
- `gh issue list --state open --limit 50` → open=0 all → explicit skip (실패 아님).
- Actions/CD 감시는 ta 소관.
