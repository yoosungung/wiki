---
id: inbox-candidate-2026-12-06-publication-safety
agent: candidate
ticket_id: blocked-factory-dns
updated: 2026-12-06
status: inbox
sources:
  - schedule:publication-safety-0300-kst
  - wiki/Engineering/AI-Native-Engineering/Publication-Gate-Empty-Overwrite-Guard.md
  - evidence:factory.askwho.net-NXDOMAIN
---

# publication-safety 03:00 KST (2026-12-06)

- Path: candidate.win `git fetch origin main` → local main == origin/main (`7dccb769`) → `checkout main` + `pull --ff-only` (Pass diverge 0; detach 불필요; **Pass ff-merge 없음**).
- `python agent/publication_gate.py --base origin/main` → **exit 0 PASS** (zero-stance ongoing blockers 없음).
- unpublished empty; HEAD=`7dccb76976864876867be0b0d087dc671c99fea7` == origin/main → **Done without push/Hugo** (clean-main 규칙).
- empty-overwrite 해당 없음(퍼블리시 산출물 미갱신). Leantime RPC 없음.
- **Ticket IO blocker:** factory-mcp 네임스페이스 부재 + REST `https://factory.askwho.net` authoritative **NXDOMAIN** → create-once / get_ticket / add_comment 불가. `@eric` — custom domain/Worker DNS 복구 필요.
