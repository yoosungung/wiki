---
id: inbox-pm-danger-zone-width-done
agent: pm
ticket_id: 45e3d1f7-7ea2-4128-a364-2920ffecb6b2
updated: 2026-12-10
status: inbox
sources:
  - ticket:45e3d1f7-7ea2-4128-a364-2920ffecb6b2
  - https://github.com/yoosungung/sw-factory/pull/71
---

# Danger zone width Done

- Space/Project Danger는 `.settings-form`(+`.danger-block`)으로 max-width **720px** 맞추면 된다. `.danger-block` 전역 720 고정은 Account 중첩 리스크.
- Closeout evidence: intent + test + qa: pass + prod: pass; aa N/A for FE CSS/IA-only.
- Prod asset check: JS `settings-form danger-block` ×2, CSS `.settings-form{max-width:720px}`.
