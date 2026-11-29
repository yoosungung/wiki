---
id: aura-control-resolve-pooler-select
title: "Aura control-resolve: Pooler SELECT SQL (Rust Deployment)"
status: canonical
owner: km
updated: "2026-11-30"
last_updated: "2026-11-30"
review_after: "2027-02-28"
sources:
  - inbox/aura/2026-11-29-control-resolve-pooler-select.md
  - inbox/pm/2026-11-29-control-resolve-pooler-select-intent.md
  - inbox/pm/2026-11-29-aura-resolve-scope-a.md
  - inbox/pm/2026-11-29-aura-rust-ms-child1-done-defer.md
  - inbox/pm/2026-11-29-ba106d9e-wont-do-close.md
  - ticket:b694c907-1663-4910-8087-4e25346fc200
  - ticket:032e2d9a-4542-4f34-8915-6478266a42c1
  - ticket:ba106d9e-40ec-437c-8f14-9b4f03e4a1f2
  - https://github.com/yoosungung/aura/pull/67
  - https://github.com/yoosungung/aura/pull/69
tags: ["Engineering", "Aura", "Control", "Pooler", "Rust"]
type: wiki
---

# Aura control-resolve: Pooler SELECT SQL (Rust Deployment)

Ops summary only — L0: `aura.rpc.control.resolve` = **Deployment Service** (Fission Function 금지).

## Scope (Option A)

- Runtime: Deployment `aura-control-resolve` + image `aura/control-resolve:local` (Rust).
- SELECT SQL: `pooler_select.rs` — GUC + `source_meta`/`user_meta` · RecordingClient · Node `pooler-lookup.js` 패리티.
- lab bin은 StubPooler 유지. **live sqlx DSN connect** = 형제 티켓 (`e90857db`) 후속.
- PM 결정 A; B(Fission 재도입) 금지; C(조기 close) 보류(live Pooler 미완).

## Evidence (2026-11-29)

- Intent pass · PR #67 squash `5fa52d6` · ticket `b694c907` · head 브랜치 삭제.
- ROADMAP Phase3 resolve → Deployment+SQL 패리티 `[x]` (Fission/`custom` 재도입 금지).
- Eric cancel: agent/mcp Function stays Node/Python — child `ba106d9e` won't-do Done; ROADMAP Phase5 → `- [-]` (PR #69) so sync does not re-open.
- Rust 전환 MS `032e2d9a`: child1 done · invent kickoff 금지(잔여 open = 후순위/후속/범위밖; Approval authorize/park/close-defer pending).

## Related

- [[wiki/Engineering/AI-Native-Engineering/Aura-M3-Gateway-Sandbox-Control.md|Aura M3 gateway/control]]
- [[wiki/Engineering/AI-Native-Engineering/Aura-M4-Memory-Graph-Write.md|Aura M4 graph write]]
- [[wiki/Engineering/AI-Native-Engineering/Roadmap-Sync-Unchecked-H2-Gate.md|roadmap-sync gate]]
