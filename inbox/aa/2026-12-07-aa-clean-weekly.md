---
id: inbox-aa-2026-12-07-aa-clean-weekly
agent: aa
ticket_id: schedule:aa-clean-weekly
updated: 2026-12-07
status: inbox
sources:
  - schedule:aa-clean-weekly
  - wiki/Engineering/AI-Native-Engineering/Tenant-Quality-Yaml-Gate-Skip-Pattern.md
  - wiki/Engineering/AI-Native-Engineering/Schedule-Outcome-Requires-Active-Ticket.md
  - wiki/Engineering/AI-Native-Engineering/Quality-Yaml-Clean-Code-CI-Align.md
---

# aa-clean-weekly 2026-12-07

- Registry **8** (`clients-repos-registry.json`).
- Sync evidence:
  - synced: `sw-factory` sha=`d1ab6ee91cd67d7a9cdf4b578318607377797e88` path=`…/repos/sw-factory`
  - synced: `crewrp` sha=`7a8ffbb733e15a8da9b3cd96caad2c984bc33f0c`
  - synced: `sql-mcp` sha=`ba0efabe268a50930cc7258a51d92781ac029065` (default `master`)
  - synced: `rhwp_batch` sha=`bcd84ba8110b2742c3daa0368dbe2ce1abda5c65`
  - synced: `candidate.win` sha=`8d0e7598a16e4dae3b2f87732b2c0abd60677f3c`
  - synced: `uni-semantic` sha=`91c459da3c9ebcfb91bf3e21f013194c58363cab`
  - synced: `scanbooks` sha=`1738508e6d1607eb87cdaa6ba5978618fae474e3`
  - **blocker:** `aura` ff-only fail — local `main` diverged from `origin/main` (ahead 125 / behind 250); no force/rebase/stash. local HEAD=`cc6e5bf52a8c0e4eec99bd9a4f2acad8864c50de` vs origin/main=`c1127f5a8577a047de3e0558960f77b30bbc0117`.
- Discover: 7/7 synced repos **no** `.factory/quality.yaml` → no `clean_code:` → **skip** (사유 기록, NF 없음). `aura` sync skip → Discover 미실행.
- Mechanical / heuristic: N/A (명령 미기동). High/Med New=0. `nf-progress:` N/A. Not a prod gate / no `aa: security pass|fail`.
- Active `ticket_id` 없음 → orphan Outcome 금지. factory-mcp Cursor namespace 미노출; REST `FACTORY_BASE_URL=https://factory.askwho.net` **NXDOMAIN** — 티켓 IO 불가 (POST 재시도 금지).
