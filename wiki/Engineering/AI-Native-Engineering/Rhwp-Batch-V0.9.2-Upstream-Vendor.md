---
id: rhwp-batch-v092-upstream-vendor
title: "rhwp_batch v0.9.2: upstream tag · nested vendor"
status: canonical
owner: km
updated: "2026-12-07"
last_updated: "2026-12-07"
review_after: "2027-03-07"
sources:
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
