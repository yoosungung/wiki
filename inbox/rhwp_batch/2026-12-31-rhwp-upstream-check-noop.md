---
id: inbox-rhwp_batch-rhwp-upstream-check-noop
agent: rhwp_batch
ticket_id: 4902c6b0-e131-4bbd-ae32-b00a6451bda5
updated: 2026-12-31
status: inbox
sources:
  - ticket:4902c6b0-e131-4bbd-ae32-b00a6451bda5
  - https://github.com/edwardkim/rhwp/releases/tag/v0.9.3
  - https://github.com/didim-app-team/rhwp-batch/releases/tag/v0.9.3
  - https://github.com/yoosungung/rhwp_batch/pull/11
  - wiki/Engineering/AI-Native-Engineering/Rhwp-Batch-V0.9.3-Upstream-Vendor.md
---

# rhwp-batch-upstream-check 2026-12-31 noop

- edwardkim/rhwp latest GitHub Release still **v0.9.3** (published 2026-12-20, not prerelease). No newer tag.
- Shipping SoR `didim-app-team/rhwp-batch` main `rhwp/Cargo.toml`=**0.9.3**; annotated tag `v0.9.3` peel `1baa94ed`; Release https://github.com/didim-app-team/rhwp-batch/releases/tag/v0.9.3 published; Action run 50681766449 success.
- Marker ticket `4902c6b0` Done (`<!-- rhwp-upstream:v0.9.3 -->`) → dedup, no second ticket, no comment on Done.
- Drift unchanged: persona checkout `yoosungung/rhwp_batch` main tip still **0.9.1**; origin에 `v0.9.3` 없음; open PR #11 supersedes #10.
- Factory project `git_repo_url` is didim-app-team; persona/`agents.yaml` still lists yoosungung/rhwp_batch. Treat didim Release as shipping tip until yoosungung catch-up.
