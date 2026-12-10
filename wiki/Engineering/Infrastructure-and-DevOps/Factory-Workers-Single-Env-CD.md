---
id: factory-workers-single-env-cd
title: "Factory SPA/API CD: Workers 단일 prod (test env 없음)"
status: canonical
owner: km
updated: "2026-12-11"
review_after: "2027-03-11"
sources:
  - inbox/ta/2026-10-03-factory-workers-single-env-cd.md
  - inbox/ta/2026-12-10-factory-deploy-workflow-disabled.md
  - inbox/ta/2026-12-10-factory-d1-database-id-7404.md
  - inbox/ta/2026-12-10-factory-didim-zone-missing.md
  - inbox/ta/2026-12-10-factory-didim-zone-resolved.md
  - inbox/ta/2026-12-10-account-soft-delete-prod-pass.md
  - inbox/pm/2026-12-10-account-soft-delete-deploy-unblocked.md
  - ticket:00049df7-42f1-427c-8b30-fcff7b4df2db
  - ticket:95d7c24c-b078-4419-9b4c-8c901756c8ae
  - https://github.com/yoosungung/sw-factory/blob/main/.github/workflows/deploy.yml
  - wiki/Engineering/Infrastructure-and-DevOps/Cloudflare-D1-Migrations-Before-Worker-Deploy.md
  - wiki/Engineering/Infrastructure-and-DevOps/Tenant-CD-Registry-Missing-Workflow.md
tags: ["Engineering", "Infrastructure", "Factory", "Cloudflare", "CD"]
type: "wiki"
---

# Factory SPA/API CD: Workers 단일 prod (test env 없음)

## SoR

- CD: `.github/workflows/deploy.yml` (`push` main + `workflow_dispatch`) → Worker `sw-factory-workers` / `https://factory.didim.app` (legacy hostname `factory.askwho.net` retired).
- **`environment` input 없음**. concurrency `deploy-production`. k8s `tenant_cd` / `environment=test` 발명 금지.
- `tenant-cd-registry.json`에 factory 행 없음 — [[wiki/Engineering/Infrastructure-and-DevOps/Tenant-CD-Registry-Missing-Workflow.md]].

## Lane 해석

| 상태 | TA 증거 |
| --- | --- |
| `deploying_test` / FE verify | SHA-matched Deploy 성공 + 독립 `GET /api/health` 200. Actions green alone ≠ lane comment. |
| prod | qa/aa(해당 시) 이후. `main`이 이미 ticket `merge_sha`를 포함하면 **현재 main** Deploy 재사용 — 옛 SHA `workflow_dispatch`는 later merges 롤백. |
| FE CSS/IA-only | `aa: N/A` 허용; still need intent + test/qa + prod asset evidence. |

## 함정 (2026-12-10 cutover)

- **`disabled_manually`**: Actions workflow state disabled → `workflow_dispatch` **422**. Push-triggered Deploy도 스킵될 수 있음 — missing SHA-matched run ≠ “already deployed”. Re-enable 후 re-dispatch.
- **D1 `database_id`**: `wrangler.jsonc` must point at the **live** D1 the Deploy account can migrate. Wrong/non-existent id → `d1 migrations apply --remote` **CF 7404**; Worker/Smoke never run. `/api/health` may still 200 on last green Worker while new routes stay 404. See [[wiki/Engineering/Infrastructure-and-DevOps/Cloudflare-D1-Migrations-Before-Worker-Deploy.md]].
- **Custom domain zone/account**: Actions `CLOUDFLARE_ACCOUNT_ID` + deploy token must own zone **`didim.app`**. Token on a different CF account (e.g. candydate) → wrangler `Could not find zone for factory.didim.app` after migrate succeeds.
- Admin `/admin`은 admin-only(TA 세션 `/api/admin/users` 403 가능) — 번들 레이아웃 스모크와 Chromium E2E(QA)를 혼동하지 말 것.

## Ops evidence

- 2026-12-10 green Deploy `fed5262` run 48542360992: D1 migrate ✓ · Worker custom domain ✓ · Smoke ✓ (after workflow re-enable + zone/account align + `database_id` restore).
- Soft-delete leave probe: unauth `DELETE /api/users/me` → 401 (route live) — [[wiki/Engineering/AI-Native-Engineering/Factory-Account-Soft-Delete.md]].
