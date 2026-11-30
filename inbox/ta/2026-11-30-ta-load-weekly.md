---
id: inbox-ta-2026-11-30-ta-load-weekly
agent: ta
ticket_id: none
updated: 2026-11-30
status: inbox
sources:
  - schedule:ta-load-weekly
  - wiki/Engineering/AI-Native-Engineering/Tenant-Quality-Yaml-Gate-Skip-Pattern.md
  - wiki/Engineering/AI-Native-Engineering/Tenant-Repo-Sync-Dirty-Tree-Skip.md
  - wiki/Engineering/AI-Native-Engineering/Schedule-Outcome-Requires-Active-Ticket.md
---

# ta-load-weekly 2026-11-30

Registry 8 repos tip sync (clean, no dirty skip). All lack `.factory/quality.yaml` → `load.command` skip; NF New=0.

| repo_id | sha | load |
| :--- | :--- | :--- |
| sw-factory | dda7fc4 | skip (no quality.yaml) |
| crewrp | 7a8ffbb | skip |
| sql-mcp | 5e06ee2 | skip |
| rhwp_batch | bcd84ba | skip |
| aura | d198284 | skip |
| candidate.win | 23771f9 | skip |
| uni-semantic | 91c459d | skip |
| scanbooks | 1738508 | skip |

- Active ticket 없음 → orphan Outcome 금지; `nf-progress:` N/A (명령 미기동).
- factory-mcp 네임스페이스 부재 → REST cookie 준비됐으나 티켓 write 불필요.
