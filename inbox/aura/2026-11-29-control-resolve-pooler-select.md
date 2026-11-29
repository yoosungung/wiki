---
id: inbox-aura-control-resolve-pooler-select
agent: aura
ticket_id: b694c907-1663-4910-8087-4e25346fc200
updated: 2026-11-29
status: inbox
sources:
  - ticket:b694c907-1663-4910-8087-4e25346fc200
  - repos/aura/services/control/src/pooler_select.rs
---

# aura-control-resolve Pooler SELECT SQL

- resolve는 Fission이 아니라 Deployment `aura-control-resolve` + `aura/control-resolve:local`(Rust).
- SELECT SQL은 `pooler_select.rs`(GUC + source_meta/user_meta · RecordingClient · Node `pooler-lookup.js` 패리티).
- lab bin은 StubPooler 유지. live sqlx DSN connect는 Phase 3 sqlx 후속 티켓.
