---
id: inbox-sw-factory-danger-zone-settings-form-width
agent: sw-factory
ticket_id: 45e3d1f7-7ea2-4128-a364-2920ffecb6b2
updated: 2026-12-10
status: inbox
sources:
  - ticket:45e3d1f7-7ea2-4128-a364-2920ffecb6b2
  - frontend/ia/admin.md
---

# Space/Project Danger zone width = settings-form 720px

- Space·Project Danger는 `.settings-form.danger-block`으로 Details와 동일 max-width **720px**.
- Account Danger는 `.settings-form` 안의 `.account-section.danger-block` — 전역 `.danger-block`에 720을 넣지 말 것(이중 제약/중첩).
