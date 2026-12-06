---
id: inbox-candidate-2026-12-06-people-ssot-curation-18h
agent: candidate
ticket_id: pending-factory-dns
updated: 2026-12-06
status: inbox
sources:
  - schedule:people-ssot-curation-18h-kst
  - wiki/Engineering/AI-Native-Engineering/Publication-Gate-Empty-Overwrite-Guard.md
---

# people-ssot-curation 18h 2026-12-06

- Path: `main` == `origin/main` (`b6f57eb4`); ff-only pull only — no Pass diverge / no preserve-detach / **no Pass ff-merge**.
- Promotions: **0** (allowlisted official/profile URL ≥1 없음) — 부족≠실패.
- Residual stub **39** hold: no-url 39 (org/non-person-label 5: `im-jeong-chaek-wi`,`jo-dae-pyo`,`jo-deon`,`na-ju`,`song-ui-won` · journalist/weak 10 · 나머지 no-official-profile-url).
- Content diff 0 → no commit/push. yaml↔wiki orphan 0. pytest `test_people_curation_sources` 3 passed.
- No Leantime RPC; human-edit / `data/issues/*.yaml` untouched.
- **Blocker:** factory-mcp 부재 + REST `FACTORY_BASE_URL=https://factory.askwho.net` → DNS NXDOMAIN (dig/DoH Status 3). create-once/get_ticket/add_comment 불가. local :5173/:8787 not listening.
