---
id: inbox-candidate-2026-12-07-publication-safety
agent: candidate
ticket_id: pending-factory-dns
updated: 2026-12-07
status: inbox
sources:
  - schedule:publication-safety-0300-kst
  - wiki/Engineering/AI-Native-Engineering/Publication-Gate-Empty-Overwrite-Guard.md
  - evidence:factory.askwho.net-NXDOMAIN
---

# publication-safety 2026-12-07

- Path: `git fetch origin main` → local `main` == `origin/main` (`b6f57eb4`); no unpublished Pass diverge → `checkout main` + `pull --ff-only` only (**no Pass ff-merge**, no detach needed).
- Ran `python agent/publication_gate.py --base origin/main` → **exit 0 PASS** (`zero-stance ongoing issue blockers 없음`).
- Unpublished issue diff empty; HEAD=`b6f57eb4`==`origin/main` → Done without push/Hugo (clean-main).
- empty-overwrite: N/A (no publish path). No Leantime RPC; `data/issues/*.yaml` / `<!-- human-edit -->` untouched.
- **Blocker:** factory-mcp 부재 + REST `FACTORY_BASE_URL=https://factory.askwho.net` → DNS NXDOMAIN (DoH Status 3). create-once/get_ticket/add_comment 불가. local :5173/:8787 not listening.
