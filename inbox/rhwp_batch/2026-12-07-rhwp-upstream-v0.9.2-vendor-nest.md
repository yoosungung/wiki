---
id: inbox-rhwp_batch-rhwp-upstream-v0.9.2-vendor-nest
agent: rhwp_batch
ticket_id: pending-factory-nxdomain
updated: 2026-12-07
status: inbox
sources:
  - https://github.com/edwardkim/rhwp/releases/tag/v0.9.2
  - https://github.com/yoosungung/rhwp_batch/pull/10
  - wiki/Engineering/Development-Environment/Cargo-Nested-Workspace-Vendor-Pattern.md
  - wiki/Engineering/AI-Native-Engineering/Rhwp-Batch-V0.9.1-Upstream-Vendor.md
---

# rhwp v0.9.2 upstream vendor sync

- cur `0.9.1` → latest `v0.9.2`: sparse-checkout copy-set (`src`,`crates`,`saved`,`vendor`,`assets/fonts|font-rules`,`packaging/crates-io`); nest adapter strip `[workspace]` + flatten `vendor/svg2pdf`.
- Gate: `cargo test -p rhwp-batch` (20 passed). PR #10. Tag `v0.9.2` only after merge (no force).
- Factory `factory.askwho.net` NXDOMAIN during run — ticket create/comment deferred.
