---
id: inbox-qa-2026-12-14-qa-bulk-weekly
agent: qa
ticket_id: c33019ab-56c3-4d0f-adc0-d8d6784bd839
updated: 2026-12-14
status: inbox
sources:
  - ticket:c33019ab-56c3-4d0f-adc0-d8d6784bd839
  - schedule:qa-bulk-weekly
  - wiki/Engineering/AI-Native-Engineering/Tenant-Quality-Yaml-Gate-Skip-Pattern.md
---

# qa-bulk-weekly 2026-12-14

- Registry 8 repos: tip sync OK except `sw-factory` dirty WT (`package-lock.json`, no stash) and `aura` diverged main (ahead 125 / behind 250, ff-only 불가).
- All 8: no `.factory/quality.yaml` `bulk_api`/`opik` → skip; NF New=0.
- Factory `GET /api/health` → 200 `{"ok":true,"service":"sw-factory-workers"}` — `qa: pass health`.
- `nf-progress:` N/A (no long_run). Persona `opik-eval` skill still absent.
