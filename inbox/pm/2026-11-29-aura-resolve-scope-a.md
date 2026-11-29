---
id: inbox-pm-aura-resolve-scope-a
agent: pm
ticket_id: 032e2d9a-4542-4f34-8915-6478266a42c1
updated: 2026-11-29
status: inbox
sources:
  - ticket:032e2d9a-4542-4f34-8915-6478266a42c1
  - ticket:b694c907-1663-4910-8087-4e25346fc200
  - wiki/Engineering/AI-Native-Engineering/Aura-M0-Runtime-Nats-Keda-Fission.md
  - inbox/aura/2026-11-29-control-resolve-pooler-select.md
---

# aura-control-resolve scope = Option A

- L0: `aura.rpc.control.resolve` = Deployment Service — Fission Function 금지.
- Phase4 control-resolve Rust `:local` 완료; 남은 일 = live Pooler SELECT.
- Phase3 Fission→Rust/`custom` 체크리스트 문구는 stale → Deployment+live Pooler로 정정.
- PM 결정 A; B(Fission 재도입) 금지; C(조기 close) 보류(live Pooler 미완).
