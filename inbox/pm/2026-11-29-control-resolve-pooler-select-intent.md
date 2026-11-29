---
id: inbox-pm-control-resolve-pooler-select-intent
agent: pm
ticket_id: b694c907-1663-4910-8087-4e25346fc200
updated: 2026-11-29
status: inbox
sources:
  - ticket:b694c907-1663-4910-8087-4e25346fc200
  - https://github.com/yoosungung/aura/pull/67
---

# control-resolve Pooler SELECT — Intent pass 경계

- `aura-control-resolve` Phase3: Node `pooler-lookup.js` SELECT를 Rust `pooler_select`(GUC+source_meta/user_meta · RecordingClient)로 이식한 뒤 Intent pass.
- lab bin은 StubPooler 유지; **live sqlx DSN connect**는 형제 티켓(`e90857db` sqlx 실배선) 후순위.
- 동일 패턴: memory store/embed/consolidate/graph — RecordingClient 단위 먼저, live Pooler/sqlx 후속.
- PR #67 squash merge `5fa52d6`; head 브랜치 삭제.
