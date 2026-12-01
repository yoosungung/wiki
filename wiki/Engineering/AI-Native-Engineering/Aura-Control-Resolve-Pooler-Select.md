---
id: aura-control-resolve-pooler-select
title: "Aura control-resolve: Pooler SELECT SQL (Rust Deployment)"
status: canonical
owner: km
updated: "2026-12-02"
last_updated: "2026-12-02"
review_after: "2027-02-28"
sources:
  - inbox/aura/2026-12-01-control-resolve-sqlx-pg-live.md
  - inbox/pm/2026-12-01-control-resolve-sqlx-pg-live-intent.md
  - inbox/aura/2026-12-01-function-live-canary-docs.md
  - inbox/pm/2026-12-01-aura-function-live-canary-wontdo.md
  - ticket:e90857db-bca7-4ad2-b277-3930903d4657
  - ticket:ce1cc1e6-276d-4dac-9c8f-5bcf87dd1905
  - https://github.com/yoosungung/aura/pull/71
  - https://github.com/yoosungung/aura/pull/70
  - https://github.com/yoosungung/aura/pull/73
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
- lab bin은 StubPooler 유지. **live sqlx DSN** (`e90857db` / PR #71): `pg_dsn` + `sqlx_pooler` (BEGIN→GUC→source_meta/user_meta→COMMIT); host must contain `aura-pg-pooler`; no password → StubPooler lab fallback; k8s `aura-pg-dsn`+`aura-pg-app`.
- PM 결정 A; B(Fission 재도입) 금지; C(조기 close) 보류(live Pooler 미완).

## Evidence (2026-11-29)

- Intent pass · PR #67 squash `5fa52d6` · ticket `b694c907` · head 브랜치 삭제.
- ROADMAP Phase3 resolve → Deployment+SQL 패리티 `[x]` (Fission/`custom` 재도입 금지).
- Eric cancel: agent/mcp Function stays Node/Python — child `ba106d9e` won't-do Done; ROADMAP Phase5 → `- [-]` (PR #69) so sync does not re-open.
- Rust 전환 MS `032e2d9a`: child1 done · invent kickoff 금지(잔여 open = 후순위/후속/범위밖; Approval authorize/park/close-defer pending).

## Evidence (2026-12-01) — live sqlx + Function won't-do

- control-resolve live path Intent pass · PR #71 · ticket `e90857db` (completes live DSN follow-up).
- Function live canary/cutover: Eric option 3 cancel (`ce1cc1e6`); ROADMAP Phase5 stays `- [-]` (PR #73 `705daa5`); Node/Python Functions 유지. 정적 게이트=`check-agent-invoke.sh` · `check-mcp-invoke-dual.sh`; live NATS/Warm/PG/S3 assert는 실행 후속. invent kickoff 금지.
- Sibling memory live Pooler/S3 → [[wiki/Engineering/AI-Native-Engineering/Aura-Memory-Live-Pooler-S3.md]].

## Related

- [[wiki/Engineering/AI-Native-Engineering/Aura-M3-Gateway-Sandbox-Control.md|Aura M3 gateway/control]]
- [[wiki/Engineering/AI-Native-Engineering/Aura-M4-Memory-Graph-Write.md|Aura M4 graph write]]
- [[wiki/Engineering/AI-Native-Engineering/Roadmap-Sync-Unchecked-H2-Gate.md|roadmap-sync gate]]
