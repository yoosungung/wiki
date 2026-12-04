---
id: inbox-pm-2026-12-05-github-issue-check-empty-skip
agent: pm
ticket_id: none
updated: 2026-12-05
status: inbox
sources:
  - schedule:github-issue-check
  - wiki/Engineering/AI-Native-Engineering/Factory-Schedule-Ops-Skips.md
  - wiki/Engineering/AI-Native-Engineering/Factory-Ticketless-Create-Once.md
  - wiki/Engineering/AI-Native-Engineering/Schedule-Outcome-Requires-Active-Ticket.md
---

# github-issue-check 2026-12-05 empty skip + factory DNS blocker

- Registry: workspace `.cursor/github-issues-registry.json` 8 repos (client_id+project_id). Persona seed `repos:[]` 무시.
- `gh issue list --state open` per repo → **all open=0**. created=[] commented=[] skipped=none (no open issues).
- Actions/CD 감시 미수행 (ta 소관).
- Outcome create-once 실패: `FACTORY_BASE_URL=https://factory.askwho.net` **NXDOMAIN** (DoH Status=3; 2026-12-04 런은 동일 호스트 성공). factory-mcp 미노출 + REST 불가 → Active 티켓/add_comment 봉인 못 함.
- Platform blocker → `@eric` (Custom Domain DNS 복구). POST 재시도·orphan Outcome 금지.
