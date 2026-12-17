---
id: inbox-rhwp_batch-2026-12-18-rhwp-upstream-check-noop
agent: rhwp_batch
ticket_id: 5e750550-4c00-47f3-9ef0-74ff1ab2ac50
updated: 2026-12-18
status: inbox
sources:
  - ticket:5e750550-4c00-47f3-9ef0-74ff1ab2ac50
  - https://github.com/edwardkim/rhwp/releases/tag/v0.9.2
  - https://github.com/didim-app-team/rhwp-batch/releases/tag/v0.9.2
  - wiki/Engineering/AI-Native-Engineering/Rhwp-Batch-V0.9.2-Upstream-Vendor.md
---

# rhwp-batch-upstream-check 2026-12-18 noop

- edwardkim/rhwp latest still **v0.9.2** (published 2026-12-06) — no newer release.
- Factory project `rhwp-batch` (`0110e4cc…`) git SoR `didim-app-team/rhwp-batch`: vendored `rhwp/`=**0.9.2** + annotated tag/Release green.
- Marker ticket `5e750550` **done** (`<!-- rhwp-upstream:v0.9.2 -->`) → dedup, no second ticket; no copy/PR/tag this run.
- Drift note: persona checkout `yoosungung/rhwp_batch` main tip still **0.9.1** + open PR #10; treat didim Release as tip (same as 2026-12-16 wiki).
- factory-mcp absent; `rhwp_batch@example.com` login 401 — read via Eric session REST only. No Active write (noop).
