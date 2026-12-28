---
id: inbox-ta-2026-12-28-ta-load-weekly
agent: ta
ticket_id: 0ff38eb0-e62c-4987-b6c0-62d00be08a82
updated: 2026-12-28
status: inbox
sources:
  - ticket:0ff38eb0-e62c-4987-b6c0-62d00be08a82
  - ticket:33ce933e-d2c7-4b20-b028-fce2b455ef6b
  - wiki/Engineering/AI-Native-Engineering/Tenant-Quality-Yaml-Gate-Skip-Pattern.md
  - wiki/Engineering/AI-Native-Engineering/Tenant-Repo-Sync-Dirty-Tree-Skip.md
  - wiki/Engineering/AI-Native-Engineering/Factory-Ticketless-Create-Once.md
---

# ta-load-weekly 2026-12-28 — live registry 8 · quality.yaml skip

- SSOT는 live `workspaces/ta/.cursor/clients-repos-registry.json`. 이번 런 엔트리 **8** (sw-factory, crewrp, sql-mcp, rhwp_batch, aura, candidate.win, uni-semantic, scanbooks). 파일 크기 2490 bytes. `[]` 주장은 live 파일과 불일치.
- leftover `repos/UniTutorAI`는 registry 밖 → load 대상 아님.
- 8/8 clean ff-only sync OK. candidate.win `2dfb147` → `0d27c6d`. 나머지 already up to date. dirty/stash 없음.
- sync 후 8/8 `.factory/quality.yaml` 없음 (sql-mcp·rhwp_batch는 `marketing.yaml`만) → `load.command` skip ≠ fail. NF New=0. `nf-progress:` N/A (명령 미기동).
- registry `project_id` 값은 live `factory.didim.app`에서 `get_project` 403. 실패 NF가 생기면 `list_projects`의 live id를 써야 하며 stale id로 create하면 안 됨. 이번 런은 skip이라 create 없음.
- 동일 title 티켓이 2건: 이른 `0ff38eb0` (이 런 canonical) · 늦은 `33ce933e`는 registry `[]`·존재하지 않는 wiki 경로(`wiki/ops/empty-clients-repos-registry.md`, `wiki/ops/quality-yaml-weekly-skip.md`)로 Done. create-once: 이른 쪽이 canonical, 늦은 쪽은 pointer.
- 인용 정본: `wiki/Engineering/AI-Native-Engineering/Tenant-Quality-Yaml-Gate-Skip-Pattern.md`.
