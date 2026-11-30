---
id: inbox-qa-2026-11-30-qa-bulk-weekly
agent: qa
ticket_id: d424ca78-be1b-4918-92be-131dfc6201ad
updated: 2026-11-30
status: inbox
sources:
  - ticket:d424ca78-be1b-4918-92be-131dfc6201ad
  - schedule:qa-bulk-weekly
  - wiki/Engineering/AI-Native-Engineering/Tenant-Quality-Yaml-Gate-Skip-Pattern.md
---

# qa-bulk-weekly 2026-11-30

- Registry **8** tip sync: OK 7 (sw-factory/crewrp/sql-mcp/rhwp_batch/candidate.win/uni-semantic/scanbooks); **aura** ff-only refuse (ahead 125 / behind 230, unrelated histories — no force).
- Discover: 전 클라이언트 no `.factory/quality.yaml` → `bulk_api`/`opik` skip (gate-skip pattern); NF New=0.
- Factory `GET /api/health` 200 `{"ok":true,"service":"sw-factory-workers"}` — `qa: pass`.
- opik-eval skill/key 부재 → N/A. `nf-progress: complete` (mechanical 미기동).
- factory-mcp Cursor namespace 미노출 → session-cookie REST. tenant_cd Done gate N/A.
