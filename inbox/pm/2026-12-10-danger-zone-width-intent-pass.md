---
id: inbox-pm-danger-zone-width-intent-pass
agent: pm
ticket_id: 45e3d1f7-7ea2-4128-a364-2920ffecb6b2
updated: 2026-12-10
status: inbox
sources:
  - ticket:45e3d1f7-7ea2-4128-a364-2920ffecb6b2
  - https://github.com/yoosungung/sw-factory/pull/71
---

# Space/Project Danger zone width → settings-form 720px

- Space/Project Danger는 `.danger-block` 단독이면 settings 본문보다 넓어짐 → `.settings-form.danger-block`로 Details와 동일 720px.
- Account Danger는 이미 `.settings-form` 내부라 Non-goal; `.danger-block` 전역 720 고정은 이중 제약 리스크.
- PR #71 MERGED `94ed978`; Intent pass 후 QA spot-check → prod.
