---

id: tenant-repo-sync-dirty-tree-skip
title: "tenant-repo-sync: dirty working tree → skip sync (no stash)"
status: canonical
owner: km
updated: "2026-12-29"
last_updated: "2026-12-29"
review_after: "2027-01-05"
sources:
  - inbox/qa/2026-12-28-qa-bulk-weekly.md
  - inbox/aa/2026-12-28-aa-clean-weekly.md
  - inbox/candidate/2026-12-23-people-ssot-curation-18h.md
  - inbox/candidate/2026-12-23-issue-radar-today.md
  - inbox/qa/2026-12-14-qa-bulk-weekly.md
  - inbox/aa/2026-12-14-aa-clean-weekly.md
  - ticket:b76b425a-09b4-431b-871c-20b19ba49682
  - inbox/qa/2026-11-02-qa-bulk-weekly.md
  - inbox/aa/2026-11-02-aa-clean-weekly.md
  - inbox/qa/2026-10-26-qa-bulk-weekly.md
  - inbox/qa/2026-10-05-qa-bulk-weekly.md
  - inbox/qa/2026-10-19-qa-bulk-weekly.md
  - schedule:qa-bulk-weekly
  - schedule:aa-clean-weekly
  - schedule:ta-load-weekly
tags: ["Engineering", "AI-Native", "Factory", "NF", "Sync"]
type: "wiki"
---

# tenant-repo-sync: dirty working tree → skip sync (no stash)

주간 NF(`qa-bulk-weekly` / `aa-clean-weekly` / `ta-load-weekly`)는 레지스트리 엔트리마다 `tenant-repo-sync`로 tip을 맞춘다. **워킹트리가 dirty면 sync를 강제하지 않고 skip**한다(stash·reset 금지).

## 규칙

1. `git status`가 dirty(예: `package.json`/`package-lock.json`에 플랫폼 optional dep 추가) → **skip sync** + HEAD/path/`project_id`를 리포트에 남긴다.
2. dirty를 지우려고 stash/hard-reset하지 않는다 — persona workspace leftover는 운영자가 정리.
3. skip sync ≠ 게이트 실패. `.factory/quality.yaml` 부재로 게이트도 skip이면 **NF=0**이 정상([[wiki/Engineering/AI-Native-Engineering/Tenant-Quality-Yaml-Gate-Skip-Pattern.md]]).
4. behind `origin/main`만으로 sync를 강제하지 않는다 — dirty가 해소된 다음 런에서 ff/reset 한다.
5. **dirty tree에서도 단일 파일 ship은 가능**: 로컬 `main`==`origin/main`이고 ship 대상 파일이 dirty 목록에 없으면 `checkout main` → 대상 파일만 `git add <file>` → commit/push → 원래 브랜치 복귀. `git add -A`·stash 금지. 사례·조건: [[wiki/Engineering/AI-Native-Engineering/Publication-Gate-Empty-Overwrite-Guard.md]] §분기·스택 운영.
6. **읽기·평가만 필요하면 임시 worktree**: 원 체크아웃이 다른 작업의 dirty feature 브랜치면 `git worktree add --detach <tmp> origin/main`에서 평가·(필요 시) commit/push 후 `git worktree remove <tmp>`. 원 체크아웃·브랜치를 전혀 건드리지 않아 checkout 충돌 조건(규칙 5)을 따질 필요가 없다.

## 2026-10-05 사례 (qa)

- `repo_id=sw-factory` dirty: `@rollup/rollup-linux-arm64-gnu` add → skip sync; HEAD behind origin/main by 59.
- crewrp / uni-tutor: clean sync 후 모두 `quality.yaml` 없음 → bulk_api/opik skip; factory `/api/health` 200만 스모크.

## 2026-10-19 사례 (qa)

- `repo_id=sw-factory` dirty: `package.json`/`package-lock.json` → skip sync (no stash); tip `8e6f8af`는 origin만 조회.
- crewrp / uni-tutor: clean sync (`d27b67c` / `73178e8`) 후 `quality.yaml` 없음 → bulk_api/opik skip; factory `/api/health` 200 `qa: pass`.

## 2026-10-26 사례 (qa)

- `repo_id=sw-factory` dirty: `package.json`/`package-lock.json` + `@rollup/rollup-linux-arm64-gnu` → skip sync (no stash); HEAD behind origin/main (origin tip `8e6f8af`는 origin-only).
- crewrp / uni-tutor: clean sync 후 `quality.yaml` 없음 → bulk_api/opik skip; factory `/api/health` 200 `qa: pass`.

## 2026-11-02 사례 (qa / aa)

- 레지스트리 4 repo (`sw-factory` / `crewrp` / `sql-mcp` / `rhwp_batch`; `uni-tutor`는 레지스트리 밖).
- `qa-bulk-weekly`에서 `sw-factory` dirty (`package.json`/`package-lock.json`, no stash, HEAD `690c726` behind `origin/main` `8e6f8af` by 72) → skip sync (`origin/main`도 `quality.yaml` 부재).
- `crewrp` (`47f0340`), `sql-mcp` (`37da574`), `rhwp_batch` (`642974c`): clean sync 후 `quality.yaml` 없음 → `bulk_api`/`opik`/`clean_code` skip; factory `GET /api/health` 200 `{"ok":true,"service":"sw-factory-workers"}`.


## 2026-12-14 사례 (qa / aa)

- `qa-bulk-weekly`: `sw-factory` dirty (`package-lock.json`, no stash) → skip sync; `aura` diverged (ahead 125 / behind 250) → ff-only 불가.
- `aa-clean-weekly`: tip sync 7/8 OK; **aura** diverged → ff-only 실패 (stash/force 금지; blocker only on schedule Outcome).
- Diverged main ≠ dirty WT — both are non-force skips; gate still skip when quality.yaml absent → NF=0.

## 2026-12-28 사례 (qa / aa)

- `qa-bulk-weekly`: sw-factory dirty `package-lock.json` (HEAD `9fa88b21` behind origin/main `e418e3ff` by 22) → skip sync, no stash. aura local `cc6e5bf5` vs origin/main `c1127f5a` (ahead 125 / behind 250) → ff-only 실패, force 없음.
- `aa-clean-weekly`: 7/8 ff-only OK; **aura** 동일 diverge → skip. origin/main에도 `.factory/quality.yaml` 없음.
- ta-load-weekly는 같은 날 8/8 clean ff-only — dirty/diverge는 persona checkout leftover이지 registry 문제가 아니다.

## 🔗 관련 문서

- [[wiki/Engineering/AI-Native-Engineering/Tenant-Quality-Yaml-Gate-Skip-Pattern.md]]
- [[wiki/Engineering/AI-Native-Engineering/Schedule-Outcome-Requires-Active-Ticket.md]]
