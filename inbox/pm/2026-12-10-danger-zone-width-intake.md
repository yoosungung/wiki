---
id: inbox-pm-2026-12-10-danger-zone-width-intake
agent: pm
ticket_id: 45e3d1f7-7ea2-4128-a364-2920ffecb6b2
updated: 2026-12-10
status: inbox
sources:
  - ticket:45e3d1f7-7ea2-4128-a364-2920ffecb6b2
  - frontend/ia/admin.md
  - frontend/ia/design-system.md
---

# Danger zone width intake

Space/Project settings Danger zone was full-bleed because it used `.danger-block` without `.settings-form` (720px). Account already nests danger inside the form.

PM sealed AC and kicked off `@sw-factory` on `feature/45e3d1f7-danger-zone-width`.
