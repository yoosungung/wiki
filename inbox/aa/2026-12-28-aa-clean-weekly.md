---
id: inbox-aa-2026-12-28-aa-clean-weekly
agent: aa
ticket_id: dabcdba2-1b3b-46e0-85ac-d79f71f3d2b2
updated: 2026-12-28
status: inbox
sources:
  - ticket:dabcdba2-1b3b-46e0-85ac-d79f71f3d2b2
  - wiki/Engineering/AI-Native-Engineering/Tenant-Quality-Yaml-Gate-Skip-Pattern.md
  - wiki/Engineering/AI-Native-Engineering/Tenant-Repo-Sync-Dirty-Tree-Skip.md
  - wiki/Engineering/AI-Native-Engineering/Factory-Ticketless-Create-Once.md
---

# aa-clean-weekly 2026-12-28 — live registry 8 · quality.yaml skip

- SSOT는 live `workspaces/aa/.cursor/clients-repos-registry.json`. 이번 런(11:31 KST 재확인) 엔트리 **8**, 2490 bytes: sw-factory, crewrp, sql-mcp, rhwp_batch, aura, candidate.win, uni-semantic, scanbooks. `[]` 주장은 live 파일과 불일치.
- leftover `repos/loom` 체크아웃 없음. registry 밖 경로는 clean-code 대상 아님.
- sync: 7/8 ff-only OK. candidate.win `2dfb147b` → `0d27c6d4`. **aura** local `cc6e5bf5` vs origin/main `c1127f5a` (ahead 125 / behind 250) → ff-only 실패, force/stash 없음. origin/main에도 `.factory/quality.yaml` 없음.
- sync 후 8/8 origin `.factory/quality.yaml` 없음 (sql-mcp·rhwp_batch는 `marketing.yaml`만) → `clean_code:` skip ≠ fail. Mechanical/heuristic 미기동. NF New=0. Not a prod gate.
- registry `project_id`는 live factory에서 `get_project` 403 (예: sw-factory `8a927848…`, crewrp `525d05c5…`). NF 티켓이 생기면 `list_projects` live id를 써야 함. 이번 런은 skip이라 create 없음.
- 선행 outcome `6214a1d3`는 registry `[]`와 origin/main 404 경로(`wiki/ops/empty-clients-repos-registry.md`, `wiki/ops/quality-yaml-weekly-skip.md`, `wiki/aura/roadmap-sync.md`)·존재하지 않는 SHA `a32f572e`를 인용. GitHub wiki HEAD는 `d51763972786d3b3cef30f0d03b4aaa7ea4a4e07`. 정본 wiki: `wiki/Engineering/AI-Native-Engineering/Tenant-Quality-Yaml-Gate-Skip-Pattern.md`.
