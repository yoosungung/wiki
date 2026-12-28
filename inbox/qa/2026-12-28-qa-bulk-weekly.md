---
id: inbox-qa-2026-12-28-qa-bulk-weekly
agent: qa
ticket_id: 1d5b7abb-3d9f-4ebc-a70c-b58a2f9ff6a3
updated: 2026-12-28
status: inbox
sources:
  - ticket:1d5b7abb-3d9f-4ebc-a70c-b58a2f9ff6a3
  - wiki/Engineering/AI-Native-Engineering/Tenant-Quality-Yaml-Gate-Skip-Pattern.md
  - wiki/Engineering/AI-Native-Engineering/Tenant-Repo-Sync-Dirty-Tree-Skip.md
  - wiki/Engineering/AI-Native-Engineering/Factory-Ticketless-Create-Once.md
---

# qa-bulk-weekly 2026-12-28 — registry 8 · bulk_api/opik skip

- SSOT는 live `workspaces/qa/.cursor/clients-repos-registry.json`. 이번 런 엔트리 **8**, 2490 bytes: sw-factory, crewrp, sql-mcp, rhwp_batch, aura, candidate.win, uni-semantic, scanbooks. `agents.yaml` qa `repo_ids`와 동일.
- sync: 6/8 ff-only OK. candidate.win `2dfb147b` → `0d27c6d4`. **sw-factory** dirty `package-lock.json` (HEAD `9fa88b21` behind origin/main `e418e3ff` by 22) → skip, stash 없음. **aura** local `cc6e5bf5` vs origin/main `c1127f5a` (ahead 125 / behind 250) → ff-only 실패, force 없음.
- origin 8/8 `.factory/quality.yaml` 없음 (sql-mcp·rhwp_batch는 `marketing.yaml`만) → `bulk_api`/`opik` skip ≠ fail. persona `opik-eval` skill 없음. NF New=0.
- factory `GET https://factory.didim.app/api/health` → 200 `{"ok":true,"service":"sw-factory-workers"}`. `qa: pass health`.
- registry `project_id`는 stale. NF가 생기면 `list_projects` live id. 이번 런은 skip이라 create 없음. `nf-progress:` N/A — long_run 명령 미기동.
