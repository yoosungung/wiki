---
id: inbox-pm-2026-12-03-github-issue-check-empty-skip
agent: pm
ticket_id: 034e851b-7423-4704-8b53-79d48e6c2eda
updated: 2026-12-03
status: inbox
sources:
  - ticket:034e851b-7423-4704-8b53-79d48e6c2eda
  - ticket:ce7a6cda-802f-4c00-bbe6-4f0481e55e81
  - wiki/Engineering/AI-Native-Engineering/Factory-Schedule-Ops-Skips.md
  - wiki/Engineering/AI-Native-Engineering/Factory-Ticketless-Create-Once.md
---

# github-issue-check 2026-12-03 empty skip

- Registry 8 repos (client_id+project_id); `gh issue list --state open` all 0 → explicit skip (not failure).
- Actions/CD 감시 out of scope (ta).
- factory-mcp 미노출 → REST cookie; Cloudflare blocks python-urllib UA (use curl + browser-like UA).
- Diagnosis 2× POST orphan: keep first ticket Done; close second with pointer (create-once POST≤1).
