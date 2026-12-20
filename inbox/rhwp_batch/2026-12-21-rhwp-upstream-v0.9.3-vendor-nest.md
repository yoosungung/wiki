---
id: inbox-rhwp_batch-rhwp-upstream-v0.9.3-vendor-nest
agent: rhwp_batch
ticket_id: none
updated: 2026-12-21
status: inbox
sources:
  - https://github.com/edwardkim/rhwp/releases/tag/v0.9.3
  - https://github.com/yoosungung/rhwp_batch/pull/11
  - wiki/Engineering/AI-Native-Engineering/Rhwp-Batch-V0.9.2-Upstream-Vendor.md
---

# rhwp_batch v0.9.3 upstream sync (yoosungung PR #11)

- edwardkim/rhwp `v0.9.3` published 2026-12-20; yoosungung/rhwp_batch main was still 0.9.1 (PR #10 v0.9.2 unmerged) → PR #11 syncs 0.9.1 → 0.9.3 directly from main, superseding #10.
- Full upstream clone stalls (multi-GB); use `git clone --depth 1 --filter=blob:none --sparse` + `sparse-checkout set src crates saved vendor assets/fonts assets/font-rules packaging/crates-io` (~780MB, ~25s).
- Nest adapter set unchanged from v0.9.2: strip `[workspace]` in `rhwp/Cargo.toml` + `vendor/{rhwp-jpeg-decoder,rhwp-pdf-import-backend,rhwp-zune-jpeg,svg2pdf}`; flatten `vendor/svg2pdf` `{ workspace = true }`. Verify with `diff -rq` that only these `Cargo.toml` differ from the tag.
- Gate `cargo test -p rhwp-batch` = 20 passed after copying gitignored fixtures (`samples/{footnote-01,hwp-img-001,table-001}.hwp` → `rhwp-batch/samples/from_rhwp/`, `samples/basic/english.hwp` → `rhwp/samples/basic/`).
- Factory ticket not created: persona `secrets/session.cookie` empty and factory MCP not attached → marker `<!-- rhwp-upstream:v0.9.3 -->` lives in PR #11 body for dedup.
- Tag `v0.9.3` only after merge (annotated, no force).
