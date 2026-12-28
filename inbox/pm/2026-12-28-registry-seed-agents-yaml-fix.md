---
id: inbox-pm-registry-seed-agents-yaml-fix
agent: pm
ticket_id: 9e8188a2-aac0-452a-b276-eeebcaeb783a
updated: 2026-12-28
status: inbox
sources:
  - ticket:9e8188a2-aac0-452a-b276-eeebcaeb783a
  - file:deploy/agents.yaml
  - file:agent/shared/load-config.ts
  - file:agent/cursor/src/ensure-repos.ts
  - wiki/Engineering/AI-Native-Engineering/Roadmap-Sync-Unchecked-H2-Gate.md
  - wiki/Engineering/AI-Native-Engineering/Github-Issue-Leantime-Intake-Empty-Skip.md
---

# PM registry seed 정정 — agents.yaml 모드에서는 mode=development만으로 부족

- `CLIENT_NAMES`가 비어 있으면 새벽 reconcile은 `deploy/agents.yaml`을 읽는다. 이때 프로젝트 `mode=development`는 registry에 반영되지 않는다. mode는 `CLIENT_NAMES`로 runtime-config를 쓸 때만 `pm.roadmaps`를 만든다.
- `project_id`의 정본은 `repos[].project_id`다. `pm.roadmaps[]`에는 `repo_id`만 있다.
- github-issues-registry에서 특정 repo를 빼려면 그 `repos[]` 행의 `project_id`를 지운다. 행 자체를 지우면 이를 참조하는 agent 때문에 로드가 실패한다.
- 2026-12-28 macmini-server: `repos[].project_id` 6건을 실제 ID로 정정, aura·rhwp_batch는 `project_id` 제거, `pm.roadmaps`에서 aura 제거. crewrp·uni-semantic·scanbooks는 `mode=development`. 이후 registry는 roadmap 3건, github-issues 6건이며 403이 해소됐다.
- 개발 Mac에서 `rsync deploy/agents.yaml`로 덮어쓰면 구 ID가 다시 들어올 수 있다.
