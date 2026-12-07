---
id: inbox-ta-2026-12-07-ta-load-weekly
agent: ta
ticket_id: schedule:ta-load-weekly
updated: 2026-12-07
status: inbox
sources:
  - schedule:ta-load-weekly
  - wiki/Engineering/AI-Native-Engineering/Tenant-Quality-Yaml-Gate-Skip-Pattern.md
---

# ta-load-weekly 2026-12-07

- Registry **8** tip sync OK (dirty 없음, ff-only): sw-factory `d1ab6ee9`, crewrp `7a8ffbb7`, sql-mcp `ba0efabe` (master), rhwp_batch `bcd84ba8`, aura `c1127f5a`, candidate.win `8d0e7598`, uni-semantic `91c459da`, scanbooks `1738508e`.
- Discover: 8/8 no `.factory/quality.yaml` (no `load.command`) → **skip**; NF New=0 (실패 아님).
- Active `ticket_id` 없음 → orphan Outcome 금지. `nf-progress:` N/A (명령 미기동).
- factory-mcp Cursor namespace 미노출; REST fallback도 `FACTORY_BASE_URL=https://factory.askwho.net` **NXDOMAIN** (DoH Status=3) — Active 코멘트/티켓 쓰기 불가. `wiki.askwho.net`은 정상. Custom Domain DNS 공백 가능 — deploy SETUP Custom Domain 점검 후보.
