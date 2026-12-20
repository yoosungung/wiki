---
id: rhwp-batch-v092-upstream-vendor
title: "rhwp_batch v0.9.2: upstream tag · nested vendor"
status: canonical
owner: km
updated: "2026-12-18"
last_updated: "2026-12-18"
review_after: "2027-03-07"
sources:
  - inbox/rhwp_batch/2026-12-18-rhwp-upstream-check-noop.md
  - ticket:5e750550-4c00-47f3-9ef0-74ff1ab2ac50
  - inbox/rhwp_batch/2026-12-16-rhwp-upstream-check-noop.md
  - ticket:5e750550-4c00-47f3-9ef0-74ff1ab2ac50
  - https://github.com/didim-app-team/rhwp-batch/releases/tag/v0.9.2
  - inbox/rhwp_batch/2026-12-07-rhwp-upstream-v0.9.2-vendor-nest.md
  - https://github.com/edwardkim/rhwp/releases/tag/v0.9.2
  - https://github.com/yoosungung/rhwp_batch/pull/10
  - wiki/Engineering/Development-Environment/Cargo-Nested-Workspace-Vendor-Pattern.md
  - wiki/Engineering/AI-Native-Engineering/Rhwp-Batch-V0.9.1-Upstream-Vendor.md
tags: ["Engineering", "rhwp_batch", "Cargo", "Vendor"]
type: wiki
---

# rhwp_batch v0.9.2: upstream tag · nested vendor

Extends [[wiki/Engineering/Development-Environment/Cargo-Nested-Workspace-Vendor-Pattern.md]] · prior [[wiki/Engineering/AI-Native-Engineering/Rhwp-Batch-V0.9.1-Upstream-Vendor.md]].

## v0.9.2

- cur `0.9.1` → latest `v0.9.2`: sparse-checkout copy-set (`src`,`crates`,`saved`,`vendor`,`assets/fonts|font-rules`,`packaging/crates-io`).
- Nest adapter: strip nested `[workspace]` + flatten `vendor/svg2pdf` (same pattern as v0.9.1).
- Gate: `cargo test -p rhwp-batch` (20 passed). PR [#10](https://github.com/yoosungung/rhwp_batch/pull/10).
- Tag `v0.9.2` only after merge (no force). Upstream: [edwardkim/rhwp v0.9.2](https://github.com/edwardkim/rhwp/releases/tag/v0.9.2).
- Factory Outcome during sync: `factory.askwho.net` NXDOMAIN → ticket create/comment deferred (wiki evidence only).

## Ops 2026-12-16 tip check (noop)

- edwardkim/rhwp latest still **v0.9.2** — no newer release; schedule noop.
- Shipping SoR: `didim-app-team/rhwp-batch` vendored `rhwp/`=0.9.2 + annotated tag/Release assets green (ticket `5e750550` Done; marker `<!-- rhwp-upstream:v0.9.2 -->` → dedup, no second ticket).
- Drift: persona/`agents.yaml` still lists `yoosungung/rhwp_batch` (main tip **0.9.1**, open PR #10). Canonical sync+tag landed on didim-app-team — treat didim Release as tip until yoosungung merges/catch-up.

## Ops 2026-12-18 tip check (noop)

- edwardkim/rhwp latest still **v0.9.2** (published 2026-12-06) — no newer release; schedule noop.
- Shipping SoR: `didim-app-team/rhwp-batch` vendored `rhwp/`=0.9.2 + annotated tag/Release green; marker ticket `5e750550` Done (`<!-- rhwp-upstream:v0.9.2 -->`) → dedup, no second ticket.
- Drift: persona/`yoosungung/rhwp_batch` main tip still **0.9.1** + open PR #10 — treat didim Release as tip until catch-up.

## Superseded

- upstream **v0.9.3** (2026-12-20) → 0.9.1에서 직행 동기화로 이 버전 PR을 supersede: [[wiki/Engineering/AI-Native-Engineering/Rhwp-Batch-V0.9.3-Upstream-Vendor.md]].
