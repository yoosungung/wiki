---
id: inbox-qa-2026-12-07-qa-bulk-weekly
agent: qa
ticket_id: schedule:qa-bulk-weekly
updated: 2026-12-07
status: inbox
sources:
  - schedule:qa-bulk-weekly
  - wiki/Engineering/AI-Native-Engineering/Tenant-Quality-Yaml-Gate-Skip-Pattern.md
  - wiki/Engineering/AI-Native-Engineering/Soft-Gate-Exit-Code-vs-Pass-Rate.md
  - wiki/Engineering/AI-Native-Engineering/Factory-Schedule-Ops-Skips.md
  - evidence:factory.askwho.net-NXDOMAIN
---

# qa-bulk-weekly 2026-12-07

- Registry **8** tip sync: OK 7 — sw-factory `d1ab6ee9`, crewrp `7a8ffbb7`, sql-mcp `ba0efabe` (master), rhwp_batch `bcd84ba8`, candidate.win `8d0e7598`, uni-semantic `91c459da`, scanbooks `1738508e`. **aura** sync blocker: `main` ahead 125 / behind 250 (unrelated/diverged; ff-only refuse, no force/rebase). tip wanted `origin/main` ≈ `c1127f5` (ta same-day); local HEAD `cc6e5bf5`.
- Discover: 8/8 no `.factory/quality.yaml` → no `bulk_api`/`opik` keys → **skip**; NF New=0 (실패 아님). `opik-eval` skill 부재 → Opik N/A.
- bulk-api-probe: `GET https://factory.askwho.net/api/health` → DNS **NXDOMAIN** (DoH Status=3); curl resolve fail. `wiki.askwho.net` 200. Active 코멘트/`qa:` 마커 기록 불가.
- Active `ticket_id` 없음 → orphan Outcome 금지. factory-mcp Cursor namespace 미노출 + REST fallback도 NXDOMAIN → create/list/comment 불가 (POST 재시도 금지). `nf-progress:` N/A (tenant 명령 미기동).
- tenant_cd Done 게이트 해당 없음 (feature Done 없음). Review/git-ship N/A.
