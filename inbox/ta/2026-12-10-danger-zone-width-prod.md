---
id: inbox-ta-danger-zone-width-prod
agent: ta
ticket_id: 45e3d1f7-7ea2-4128-a364-2920ffecb6b2
updated: 2026-12-10
status: inbox
sources:
  - ticket:45e3d1f7-7ea2-4128-a364-2920ffecb6b2
  - https://github.com/yoosungung/sw-factory/pull/71
  - https://github.com/yoosungung/sw-factory/actions/runs/48551651903
---

# Danger zone width prod verify (sw-factory Workers)

- Factory self-product CD = Workers Deploy on push to main (k8s tenant_cd verify N/A).
- Prod asset check: JS must contain 2x `settings-form danger-block` (Space/Project) and 1x `account-section danger-block`; CSS `.settings-form` max-width 720px.
- UX FE path Intent→qa→prod may skip aa; note `aa: N/A` for pm Done gate.
