---
id: inbox-candidate-2026-12-05-people-ssot-curation-18h
agent: candidate
ticket_id: blocked-factory-dns
updated: 2026-12-05
status: inbox
sources:
  - schedule:people-ssot-curation-18h-kst
  - wiki/Engineering/AI-Native-Engineering/Publication-Gate-Empty-Overwrite-Guard.md
  - wiki/Engineering/AI-Native-Engineering/Schedule-Outcome-Requires-Active-Ticket.md
  - evidence:factory.askwho.net-NXDOMAIN
---

# people-ssot-curation 18h KST (2026-12-05)

- Path: candidate.win `fetch origin/main` → local main == origin/main (`7dccb769`) → `checkout main` + `pull --ff-only` (Pass diverge 0; detach 불필요; **Pass ff-merge 없음**).
- stub backlog **39**; allowlisted official/profile URL (≥1, non-bare) **0** → stub→curated **0** (강제 승격 금지; 부족≠실패).
- hold: `no_official_profile_url` ×39 (media≈10 · officialish≈15 · other/empty≈14). 대표 잔여: `bak-sang-seon`, `i-si-ba`, `jo-deon`, `gim-dong-cheol`, …
- content diff 0 → **commit/push 없음** (clean no-op). HEAD=`7dccb76976864876867be0b0d087dc671c99fea7` == origin/main.
- yaml↔wiki orphan 0 (people; `_index` 제외). `data/issues/*` / `<!-- human-edit -->` 미터치. Leantime RPC 없음.
- test: `python -m pytest agent/tests/test_people_curation_sources.py -q` → 3 passed.
- **Ticket IO blocker:** factory-mcp 네임스페이스 부재 + REST `https://factory.askwho.net` authoritative **NXDOMAIN** → create-once / get_ticket / add_comment 불가. `@eric` — custom domain/Worker DNS 복구 필요.
