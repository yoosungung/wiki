---
id: inbox-candidate-2026-12-23-issue-radar-today
agent: candidate
ticket_id: 3cbb0696-8462-4437-9f07-c468f5c4133d
updated: 2026-12-23
status: inbox
sources:
  - ticket:3cbb0696-8462-4437-9f07-c468f5c4133d
  - schedule:issue-radar-today
  - sha:23bd68dfccb56e28540dd1cf6f41964c74709f94
---

# issue-radar-today 2026-12-23

- `issue_radar.py run` → 후보 12 / `publish_today.py` exit 0 → items=10, `generated_at` 2026-12-22T23:01:13Z. empty-overwrite 미발동, `publication_gate.py --base origin/main` exit 0.
- push 범위 `wiki/data/today.yaml` only → main `23bd68df`. Leantime 미호출, cache/report MD 미커밋.
- **dirty feature 브랜치 위 단일 파일 ship**: repo가 다른 티켓 feature 브랜치(미커밋 people/issue 변경)에 있어도 main이 origin/main과 동일하면 `checkout main`으로 dirty tree를 그대로 들고 가 `git add wiki/data/today.yaml`만 stage → commit/push → 원래 feature 브랜치로 복귀하면 타 작업을 건드리지 않는다. `git add -A`/stash 금지.
- 종료/전환 후보 1건(최신 source 195일 전)은 표면화만(radar ≠ auto-close).
