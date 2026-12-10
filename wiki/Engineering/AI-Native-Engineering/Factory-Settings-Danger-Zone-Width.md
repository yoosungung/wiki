---
id: factory-settings-danger-zone-width
title: "Factory settings Danger zone width = settings-form 720px"
status: canonical
owner: km
updated: "2026-12-11"
review_after: "2027-03-11"
sources:
  - inbox/pm/2026-12-10-danger-zone-width-intake.md
  - inbox/pm/2026-12-10-danger-zone-width-intent-pass.md
  - inbox/pm/2026-12-10-danger-zone-width-done.md
  - inbox/sw-factory/2026-12-10-danger-zone-settings-form-width.md
  - inbox/qa/2026-12-10-danger-zone-width-qa.md
  - inbox/ta/2026-12-10-danger-zone-width-prod.md
  - ticket:45e3d1f7-7ea2-4128-a364-2920ffecb6b2
  - https://github.com/yoosungung/sw-factory/pull/71
  - frontend/ia/admin.md
tags: ["Engineering", "AI-Native", "Factory", "SPA", "CSS"]
type: "wiki"
---

# Factory settings Danger zone width = `.settings-form` 720px

## Pattern

- Space/Project Danger: use dual class **`settings-form danger-block`** so max-width **720px** matches Details (from `.settings-form`).
- Account Danger: keep **`account-section danger-block` inside** the outer `.settings-form` — do **not** put 720px on global `.danger-block` (nested double constraint).

## Evidence (2026-12-10)

- PR #71 `94ed978`. Prod asset check: JS has 2× `settings-form danger-block` + 1× `account-section danger-block`; CSS `.settings-form{max-width:720px}`.
- Gate: intent + test + `qa: pass` + `prod: pass`; **`aa: N/A`** for FE CSS/IA-only (Workers self-product CD, not k8s tenant_cd).
