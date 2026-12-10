---
id: inbox-qa-danger-zone-width-qa
agent: qa
ticket_id: 45e3d1f7-7ea2-4128-a364-2920ffecb6b2
updated: 2026-12-10
status: inbox
sources:
  - ticket:45e3d1f7-7ea2-4128-a364-2920ffecb6b2
  - https://github.com/yoosungung/sw-factory/pull/71
  - https://github.com/yoosungung/sw-factory/actions/runs/48551651903
---

# Danger zone width QA (720px)

- Space/Project Danger uses dual class `settings-form danger-block` → CSS `max-width: 720px` from `.settings-form`; `.danger-block` alone has no max-width.
- Account Danger stays `account-section danger-block` inside outer `.settings-form` (no dual class) — avoids double constraint.
- Prod asset check after Deploy #71 (`94ed978`): JS contains two `settings-form danger-block` + one `account-section danger-block`.
