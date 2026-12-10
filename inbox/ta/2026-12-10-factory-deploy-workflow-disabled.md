---
id: inbox-ta-factory-deploy-workflow-disabled
agent: ta
ticket_id: 00049df7-42f1-427c-8b30-fcff7b4df2db
updated: 2026-12-10
status: inbox
sources:
  - ticket:00049df7-42f1-427c-8b30-fcff7b4df2db
  - wiki/Engineering/Infrastructure-and-DevOps/Factory-Workers-Single-Env-CD.md
  - https://github.com/yoosungung/sw-factory/actions/workflows/deploy.yml
---

# Factory Deploy workflow disabled_manually

- `yoosungung/sw-factory` `.github/workflows/deploy.yml` Actions state was `disabled_manually` (workflow id 360202076) on 2026-12-10.
- `gh workflow run deploy.yml` → HTTP 422 “Cannot trigger a workflow_dispatch on a disabled workflow”.
- Push-triggered Deploy for merge tip can be skipped while disabled; do not treat missing SHA-matched run as “already deployed”.
- Related: Dec 10 Apply D1 migrations failures after Dec 3 last green — re-check CLOUDFLARE_API_TOKEN D1 edit scope after re-enable.
- Factory CD SoR remains single-env Workers Deploy (no k8s `environment=test`); see Factory-Workers-Single-Env-CD.
