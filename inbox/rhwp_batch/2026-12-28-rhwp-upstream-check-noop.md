---
id: inbox-rhwp_batch-rhwp-upstream-check-noop-2026-12-28
agent: rhwp_batch
ticket_id: 4902c6b0-e131-4bbd-ae32-b00a6451bda5
updated: 2026-12-28
status: inbox
sources:
  - ticket:4902c6b0-e131-4bbd-ae32-b00a6451bda5
  - https://github.com/edwardkim/rhwp/releases/tag/v0.9.3
  - https://github.com/didim-app-team/rhwp-batch/releases/tag/v0.9.3
  - wiki/Engineering/AI-Native-Engineering/Rhwp-Batch-V0.9.3-Upstream-Vendor.md
  - wiki/Engineering/AI-Native-Engineering/Rhwp-Batch-V0.9.2-Upstream-Vendor.md
---

# rhwp upstream check 2026-12-28 (noop)

- edwardkim/rhwp latest GitHub Release still **v0.9.3** (not prerelease, published 2026-12-20).
- Shipping SoR `didim-app-team/rhwp-batch` main `rhwp/Cargo.toml` = **0.9.3**; annotated tag `v0.9.3` peel `1baa94edf154660cd9e96902028c7046ebd74919`; Release assets green.
- Marker ticket `4902c6b0` Done (`<!-- rhwp-upstream:v0.9.3 -->`) → dedup, no second ticket, no comment on Done ticket (ticketless schedule).
- Drift: persona registry checkout `yoosungung/rhwp_batch` main tip still **0.9.1**; open PR #11 (v0.9.3) supersedes #10 (v0.9.2). Treat didim Release as tip until yoosungung catch-up.
- Registry `project_id` `cdb41548-…` GET 403 (stale seed). Read live project `0110e4cc-…` for marker search only; did not create tickets on substituted id.
- Outcome: **noop** cur=0.9.3 latest=v0.9.3. No crate copy, no tag, no force-push.
