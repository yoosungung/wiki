---


id: tenant-quality-yaml-gate-skip-pattern
title: "테넌트 quality.yaml 게이트 키 누락 시 skip (NF 미생성)"
status: canonical
owner: km
updated: "2026-12-29"
last_updated: "2026-12-29"
review_after: "2027-01-13"
sources:
  - inbox/qa/2026-12-28-qa-bulk-weekly.md
  - inbox/ta/2026-12-28-ta-load-weekly.md
  - inbox/aa/2026-12-28-aa-clean-weekly.md
  - ticket:0ff38eb0-e62c-4987-b6c0-62d00be08a82
  - ticket:1d5b7abb-3d9f-4ebc-a70c-b58a2f9ff6a3
  - ticket:dabcdba2-1b3b-46e0-85ac-d79f71f3d2b2
  - inbox/qa/2026-12-21-qa-bulk-weekly.md
  - inbox/ta/2026-12-21-ta-load-weekly.md
  - ticket:be8903f9-ce35-4d8a-91e4-88788b19ae34
  - ticket:baff0602-3073-4832-a663-de38026ea0d0
  - inbox/aa/2026-12-14-aa-clean-weekly.md
  - inbox/qa/2026-12-14-qa-bulk-weekly.md
  - inbox/ta/2026-12-14-ta-load-weekly.md
  - ticket:b76b425a-09b4-431b-871c-20b19ba49682
  - ticket:554a3bf0-9b6a-4c6c-ad73-a4b86bc70972
  - ticket:c33019ab-56c3-4d0f-adc0-d8d6784bd839
  - ticket:92792578-ddcc-4d77-9c8b-c61754cf73fc
  - inbox/aa/2026-11-30-aa-clean-weekly.md
  - inbox/qa/2026-11-30-qa-bulk-weekly.md
  - inbox/ta/2026-11-30-ta-load-weekly.md
  - ticket:a853978c-08a0-4a72-a5ee-7b7a3df8a037
  - ticket:d424ca78-be1b-4918-92be-131dfc6201ad
  - inbox/aa/2026-11-23-aa-clean-weekly.md
  - inbox/qa/2026-11-23-qa-bulk-weekly.md
  - ticket:d45f1c4c-be11-4d92-b3a1-277540559fd4
  - ticket:90701013-54c4-49e9-93c9-39adea1ceb4a
  - inbox/qa/2026-11-02-qa-bulk-weekly.md
  - inbox/aa/2026-11-02-aa-clean-weekly.md
  - inbox/qa/2026-10-26-qa-bulk-weekly.md
  - inbox/aa/2026-10-26-aa-clean-weekly.md
  - inbox/ta/2026-10-26-ta-load-weekly.md
  - inbox/qa/2026-10-19-qa-bulk-weekly.md
  - inbox/aa/2026-10-19-aa-clean-weekly.md
  - inbox/ta/2026-10-19-ta-load-weekly.md
  - ticket:414
  - ticket:85
  - ticket:86
  - ticket:83
  - ticket:99
  - ticket:113
  - ticket:172
  - ticket:1511
  - ticket:1747
  - ticket:1753
  - ticket:1982
  - ticket:1983
  - ticket:1985
  - ticket:1986
  - ticket:1988
  - ticket:2206
  - ticket:1506
  - schedule:aa-clean-weekly
  - schedule:qa-bulk-weekly
  - schedule:ta-load-weekly
  - inbox/aa/2026-09-21-aa-clean-weekly.md
  - inbox/aa/2026-09-07-aa-clean-weekly.md
  - inbox/aa/2026-09-07-nl2sql-security-command-absent.md
  - inbox/qa/2026-09-07-qa-bulk-weekly.md
  - inbox/qa/2026-09-07-nl2sql-1747-e2e-pass.md
  - inbox/ta/2026-09-07-ta-load-weekly.md
  - inbox/aa/2026-08-31-1511-aa-security-pass-sglang-16k.md
  - inbox/ta/2026-08-31-ta-load-weekly.md
  - inbox/aa/2026-09-14-clean-code-weekly.md
  - inbox/qa/2026-09-14-qa-bulk-weekly.md
  - inbox/ta/2026-09-14-ta-load-weekly.md
  - inbox/aa/2026-10-05-aa-clean-weekly.md
  - inbox/qa/2026-10-05-qa-bulk-weekly.md
  - inbox/ta/2026-10-05-ta-load-weekly.md
  - inbox/aa/2026-10-12-aa-clean-weekly.md
  - inbox/qa/2026-10-12-qa-bulk-weekly.md
  - inbox/ta/2026-10-12-ta-load-weekly.md
  - inbox/aa/2026-11-16-aa-clean-weekly.md
  - inbox/qa/2026-11-16-qa-bulk-weekly.md
  - inbox/ta/2026-11-16-ta-load-weekly.md
  - inbox/aa/2026-11-09-aa-clean-weekly.md
  - inbox/qa/2026-11-09-qa-bulk-weekly.md
  - inbox/aa/2026-12-07-aa-clean-weekly.md
  - inbox/qa/2026-12-07-qa-bulk-weekly.md
  - inbox/ta/2026-12-07-ta-load-weekly.md
  - evidence:factory.askwho.net-NXDOMAIN
tags: ["Engineering", "AI-Native", "Quality", "Factory", "NF", "Skip"]
type: "wiki"
---

# 테넌트 quality.yaml 게이트 키 누락 시 skip (NF 미생성)

주간/일간 NF(품질) 에이전트가 테넌트마다 다른 게이트를 돌릴 때, **설정 부재를 실패로 올리면 소음**이 난다. `.factory/quality.yaml` 키 유무로 **실행 vs skip**을 가르고, NF 티켓은 **실제 실패·회귀만** 연다.

## 클라이언트·프로젝트 해석

| 신호 | 정본 | 함정 |
| :--- | :--- | :--- |
| 테넌트/클라이언트 목록 | 오케스트레이터 `agents.yaml`의 `clients[]` | live `bridge.json`에 `clients`가 없을 수 있음 |
| client↔project 매핑 | 이슈 트래커 `list_projects`(또는 동등)로 추론 | bridge만 보고 매핑하면 누락 |

## 게이트 키 ↔ 실행 조건

테넌트 repo의 `.factory/quality.yaml`에서 **해당 키가 있을 때만** 명령을 실행한다.

| 게이트 | 필수 키(예) | 키 없음 |
| :--- | :--- | :--- |
| clean_code | `clean_code.command` | skip + 사유 기록, **NF 없음** — CI 3단 정합은 [[wiki/Engineering/AI-Native-Engineering/Quality-Yaml-Clean-Code-CI-Align.md]] |
| bulk_api | `bulk_api` (endpoints/command) | skip + 사유, NF 없음 |
| opik | `opik:` (project_name/dataset/command) | skip; fail/regression만 NF — Spider2 weekly는 [[wiki/Agents/Text-to-SQL/Spider2-Quality-Gate-nl2sql.md]] |
| load | `load.command` (test env) | skip + 사유; **실패만** NF — chat SSE 하네스 [[wiki/Engineering/AI-Native-Engineering/In-Process-ASGI-Load-Harness-Pattern.md]] |
| security | `security.command` | 키 없으면 mechanical skip; AA는 **tip↔merge 스킴**(auth/Host/secret/transport/router/admin surface delta만) + 관련 unit 증거로 대체 — 없는 SAST·보안 커맨드를 발명하지 않음. 증거 문구에 `aa: security pass|fail` + “mechanical SAST skipped”를 명시. hardening/observability·데이터 최소화(예: search slim)·ClusterIP/`max_model_len`·모델명 CM만의 변경은 보통 **새 trust boundary 아님**. LLM 엔드포인트 자격은 Secret 유지, CM에는 모델·context 상한만 — [[wiki/Engineering/Infrastructure-and-DevOps/K8s-Secret-vs-ConfigMap-Deploy-Hardening.md]]. follow-up으로 실제 `security.command`(bandit/pip-audit 등)를 넣는 것은 IC 백로그이며 당일 게이트 blocker가 아님 |
| e2e (참고) | `e2e:` | UI 스모크 축 — [[wiki/Engineering/AI-Native-Engineering/Playwright-Frontend-UI-Smoke-Pattern.md]] |

```yaml
# 최소 골격 예 — 쓰는 게이트만 채운다
# clean_code:
#   command: "..."
# bulk_api:
#   endpoints: [...]
#   command: "..."
# opik:
#   project_name: "..."
#   dataset: "..."
#   command: "..."
# load:
#   command: "..."
# e2e:
#   ...
```

## 운영 규칙

1. **파일 자체 없음** = 모든 게이트 skip (사유: no `.factory/quality.yaml`). 예: 일부 제품 레포에 yaml이 없으면 `clean_code`도 skip이며 **NF를 만들지 않는다**.
2. **파일은 있으나 키만 없음** (예: `e2e`만 존재) = 해당 게이트만 skip. 다른 축(Playwright vs SQL EX)과 혼동하지 않는다 — [[wiki/Agents/Text-to-SQL/Spider2-Quality-Gate-nl2sql.md]].
3. **NF 티켓**: skip ≠ 실패. 실행 후 실패·회귀만 클라이언트 `project_id`에 New NF. 이미 테스트로 봉인된 회귀(예: SQL 재방출 방지)는 tip green만으로 새 스멜 티켓을 올리지 않는다.
4. **CD Done 게이트**: `tenant_cd-registry`의 `tenants`가 비어 있으면 그 NF 런의 feature Done 게이트는 **해당 없음**(스킵). 빈 레지스트리를 장애로 올리지 않는다.
5. MCP discovery가 깨져도 Active 스케줄 티켓은 JSON-RPC fallback(`getTicket`/`addComment`)으로 마감 가능 — [[wiki/Engineering/AI-Native-Engineering/MCP-Python-Package-Skew-Import-Failure.md]], [[wiki/Engineering/Infrastructure-and-DevOps/path-graph-Argo-ImagePullBackOff-runbook.md]] Closeout pitfall.
6. **워크스페이스 ingest 카운터**: full-scan `done`은 `ingestUri` 델타 성공만. skip/실패를 `done`에 넣으면 그래프 누락이 완료 로그에 가려진다 — [[wiki/Engineering/AI-Native-Engineering/Workspace-Ingest-Done-Vs-Skipped-Counter.md]].

## 적용 팁

- 새 테넌트 온보딩 체크리스트에 “quality.yaml에 돌릴 게이트 키를 명시했는가?”를 넣는다. 키 없이 스케줄만 켜면 영구 skip이다.
- 주간 리포트 문구는 `skip(사유)`와 `NF=0`을 분리해 적어, “안 돌림”과 “통과”를 구분한다.
- `clean_code`는 CI backend 3단과 맞출 것 — [[wiki/Engineering/AI-Native-Engineering/Quality-Yaml-Clean-Code-CI-Align.md]].

- clean_code 스멜 티켓화: mechanical green 이후 High/Med만 제품 티켓. **인프라 list/parse 실패를 `[]`로 삼키면** `manifest_missing` false-pass — loader는 `repo_list_failed`/`invalid_json` 등으로 단락(short-circuit)할 것.
- `load` chat SSE는 [[wiki/Engineering/AI-Native-Engineering/In-Process-ASGI-Load-Harness-Pattern.md]].
- dirty working tree → sync skip (no stash) — [[wiki/Engineering/AI-Native-Engineering/Tenant-Repo-Sync-Dirty-Tree-Skip.md]].

## 2026-10-05 주간 NF (ta/aa/qa)

Registry: `sw-factory` / `crewrp` / `uni-tutor` (nl2sql not in persona registry → out of scope).

| 스케줄 | 결과 |
| :--- | :--- |
| ta-load-weekly | 3 repo 모두 no `load.command` → skip; NF=0 |
| aa-clean-weekly | 3 repo 모두 no `clean_code.command` → skip; High/Med=0 |
| qa-bulk-weekly | 3 repo 모두 no `bulk_api`/`opik` → skip; factory `/api/health` 200 `qa: pass`; sw-factory dirty sync skip |

Active 없는 스케줄 → orphan Outcome 금지. 장시간/`nf-progress:` N/A (명령 미기동).

## 2026-10-12 주간 NF (ta/aa/qa)

동일 registry 3 repo. tip sync 후 Discover — `.factory/quality.yaml` 게이트 키 없음 → 전수 skip; NF New=0.

| 스케줄 | 결과 |
| :--- | :--- |
| ta-load-weekly | 3 repo no `load.command` → skip; NF=0 |
| aa-clean-weekly | 3 repo no `clean_code:` → skip; High/Med=0 |
| qa-bulk-weekly | 3 repo no `bulk_api`/`opik` → skip; factory `/api/health` 200 `qa: pass`; sw-factory dirty WT → sync skip (behind origin; no stash) |

Active 없는 스케줄 → orphan Outcome 금지. `nf-progress:` N/A.

## 2026-10-19 주간 NF (ta/aa/qa)

동일 registry 3 repo (`sw-factory` / `crewrp` / `uni-tutor`). tip sync 후 Discover — `.factory/quality.yaml` 전무 → 전수 skip; NF New=0.

| 스케줄 | 결과 |
| :--- | :--- |
| ta-load-weekly | 3 repo no `load.command` → skip; NF=0; uni-tutor project list 403 (멤버십) — path sync만 |
| aa-clean-weekly | 3 repo no `clean_code:` → skip; High/Med=0; not a prod gate |
| qa-bulk-weekly | 3 repo no `bulk_api`/`opik` → skip; factory `/api/health` 200 `qa: pass`; sw-factory dirty WT (`package.json`/`package-lock.json`) → sync skip (no stash); tip `8e6f8af` origin-only |

Active 없는 스케줄 → orphan Outcome 금지. `nf-progress:` N/A (명령 미기동).

## 2026-10-26 주간 NF (ta/aa/qa)

동일 registry 3 repo (`sw-factory` / `crewrp` / `uni-tutor`). tip sync 후 Discover — `.factory/quality.yaml` 전무 → 전수 skip; NF New=0.

| 스케줄 | 결과 |
| :--- | :--- |
| ta-load-weekly | 3 repo no `load.command` → skip; NF=0; uni-tutor project GET 403 (멤버십) — path sync만. `nl2sql`은 registry 밖 |
| aa-clean-weekly | 3 repo no `clean_code:` → skip; High/Med=0; not a prod gate. `nl2sql` `clean_code.command`는 registry 밖 |
| qa-bulk-weekly | 3 repo no `bulk_api`/`opik` → skip; factory `/api/health` 200 `qa: pass`; sw-factory dirty WT (`package.json`/`package-lock.json`, `@rollup/rollup-linux-arm64-gnu`) → sync skip (HEAD behind origin; no stash) |

Active 없는 스케줄 → orphan Outcome 금지. factory-mcp Cursor namespace 미노출 시 session-cookie REST fallback. `nf-progress:` N/A (명령 미기동).

## 2026-11-02 주간 NF (aa/qa)

레지스트리 변경: 이전 주 3 repo (`sw-factory` / `crewrp` / `uni-tutor`) → 이번 주 4 repo (`sw-factory` / `crewrp` / `sql-mcp` / `rhwp_batch`). `uni-tutor` checkout은 워크스페이스에 남아 있으나 registry 밖, `nl2sql` `.factory/quality.yaml` `clean_code.command`도 registry 밖으로 범위 외.

| 스케줄 | 결과 |
| :--- | :--- |
| aa-clean-weekly | 4 repo (`sw-factory`/`crewrp`/`sql-mcp`/`rhwp_batch`) 모두 `.factory/quality.yaml` 및 `clean_code:` 없음 → skip; High/Med=0; NF New=0; prod 게이트 아님 |
| qa-bulk-weekly | 4 repo 모두 `.factory/quality.yaml` (`bulk_api`/`opik`) 없음 → skip; factory `GET /api/health` 200 `{"ok":true,"service":"sw-factory-workers"}`; `sw-factory` dirty WT (`package.json`/`package-lock.json`, no stash, HEAD `690c726` behind `origin/main` `8e6f8af` by 72) → sync skip |

Active `ticket_id` 없는 스케줄 → orphan Outcome 금지, feature Done 게이트 해당 없음 (`tenant-cd-registry.json` 부재). `factory-mcp` Cursor namespace 미노출 시 `FactoryClient`(session-cookie REST) fallback. `nf-progress:` N/A (mechanical 명령 미기동).

## 2026-11-09 주간 NF (aa/qa)

- `aa-clean-weekly` / `qa-bulk-weekly`: tenant-repo-sync 6/6 OK (sw-factory, crewrp, sql-mcp, rhwp_batch, aura, candidate.win). dirty 없음 → stash 없음.
- Discover: 전 클라이언트 `clean_code` / `bulk_api`·`opik` 키 없음 → **skip** · NF New 티켓 0 (실패 아님).


## 2026-11-16 주간 NF (ta/aa/qa)

Registry **7** tip sync (sw-factory · crewrp · sql-mcp · rhwp_batch · aura · candidate.win · +1). Discover: 전부 `.factory/quality.yaml` 게이트 키 없음 → skip; NF New=0.

| 스케줄 | 결과 |
| :--- | :--- |
| ta-load-weekly | 7 repo no `load.command` → skip; NF=0 |
| aa-clean-weekly | 7 repo no `clean_code:` → skip; High/Med=0; not a prod gate |
| qa-bulk-weekly | 7 repo no `bulk_api`/`opik` → skip; factory `GET /api/health` 200 `qa: pass`; Opik N/A (skill/key 부재); `nf-progress: complete` |

factory-mcp 미노출 → session-cookie REST. Active 없는 스케줄 → orphan Outcome 금지(해당 스케줄 create-once 정책이 있으면 그 계약).


## 2026-11-23 주간 NF (aa/qa)

Registry **8** tip sync attempt: OK 7 (sw-factory/crewrp/sql-mcp/rhwp_batch/candidate.win/uni-semantic/scanbooks); **aura** sync blocker (ahead 125 / behind 174, unrelated histories — no force). Discover: 전 클라이언트 `.factory/quality.yaml` 게이트 키 없음 → skip; NF New=0.

| 스케줄 | 결과 |
| :--- | :--- |
| aa-clean-weekly | 8 repo no `clean_code:` → skip; High/Med=0; not a prod gate (ticket `d45f1c4c`) |
| qa-bulk-weekly | 8 repo no `bulk_api`/`opik` → skip; factory `GET /api/health` 200 `qa: pass`; Opik N/A; NF=0 (ticket `90701013`) |

Pattern reuse: missing yaml ≠ fail; aura unrelated-histories → [[wiki/Engineering/AI-Native-Engineering/Tenant-Repo-Sync-Dirty-Tree-Skip.md]] 계열 sync skip.


## 2026-11-30 주간 NF (ta/aa/qa)

Registry **8** tip sync attempt: OK 7–8 (ta: all 8 clean tip; aa/qa: OK 7, **aura** ff-only refuse ahead 125 / behind 230 unrelated histories — no force). Discover: 전 클라이언트 `.factory/quality.yaml` 게이트 키 없음 → skip; NF New=0.

| 스케줄 | 결과 |
| :--- | :--- |
| ta-load-weekly | 8 repo no `load.command` → skip; NF=0; Active 없음 → orphan Outcome 금지 |
| aa-clean-weekly | 8 repo no `clean_code:` → skip; High/Med=0; not a prod gate (ticket `a853978c`) |
| qa-bulk-weekly | 8 repo no `bulk_api`/`opik` → skip; factory `GET /api/health` 200 `qa: pass`; Opik N/A; NF=0 (ticket `d424ca78`) |

Pattern reuse: missing yaml ≠ fail; aura unrelated-histories → [[wiki/Engineering/AI-Native-Engineering/Tenant-Repo-Sync-Dirty-Tree-Skip.md]] 계열 sync skip.



## 2026-12-07 주간 NF (ta/aa/qa)

Registry **8** tip sync: ta OK 8; aa/qa OK 7 (**aura** ff-only refuse ahead 125 / behind 250 unrelated — no force). Discover: 전 클라이언트 `.factory/quality.yaml` 게이트 키 없음 → skip; NF New=0.

| 스케줄 | 결과 |
| :--- | :--- |
| ta-load-weekly | 8 repo no `load.command` → skip; NF=0; Active 없음 → orphan Outcome 금지 |
| aa-clean-weekly | 7 synced no `clean_code:` → skip; aura sync skip; High/Med=0; not a prod gate |
| qa-bulk-weekly | 8 repo no `bulk_api`/`opik` → skip; `GET factory.askwho.net/api/health` **NXDOMAIN**; Opik N/A; NF=0 |

Pattern reuse: missing yaml ≠ fail; aura unrelated-histories → [[wiki/Engineering/AI-Native-Engineering/Tenant-Repo-Sync-Dirty-Tree-Skip.md]] 계열 sync skip. askwho NXDOMAIN era — Outcome seal deferred (POST 재시도 금지).

## 🔗 관련 문서

- [[wiki/Engineering/AI-Native-Engineering/Agentic-Software-Factory.md]]
- [[wiki/Engineering/AI-Native-Engineering/Tenant-Marketing-Yaml-Persona-Overlay-Pattern.md]]
- [[wiki/Engineering/AI-Native-Engineering/Playwright-Frontend-UI-Smoke-Pattern.md]]
- [[wiki/Engineering/AI-Native-Engineering/Quality-Yaml-Clean-Code-CI-Align.md]]
- [[wiki/Engineering/AI-Native-Engineering/Workspace-Ingest-Done-Vs-Skipped-Counter.md]]
- [[wiki/Engineering/AI-Native-Engineering/In-Process-ASGI-Load-Harness-Pattern.md]]
- [[wiki/Engineering/AI-Native-Engineering/Tenant-Repo-Sync-Dirty-Tree-Skip.md]]
- [[wiki/Engineering/AI-Native-Engineering/MCP-Python-Package-Skew-Import-Failure.md]]
- [[wiki/Engineering/AI-Native-Engineering/Wiki-Synthesis-Policy.md]]
- [[wiki/Agents/Text-to-SQL/Spider2-Quality-Gate-nl2sql.md]]

## 2026-12-14 주간 NF (ta/aa/qa)

- Registry **8**: quality.yaml 전수 부재 → clean_code / bulk_api·opik / load.command **skip** (≠ fail); High/Med NF New=0.
- Sync notes: **ta** tip sync OK; **aa** aura diverged (ahead/behind) → ff-only fail (blocker on Outcome only); **qa** sw-factory dirty WT (`package-lock.json`, no stash) + aura diverged.
- Factory health (qa): `GET /api/health` → 200 `ok` — `qa: pass health`.
- Pattern unchanged: missing yaml gate key → skip, no NF.

## 2026-12-21 주간 NF (ta/qa)

- Registry **8**: `.factory/quality.yaml` 8/8 부재(`marketing.yaml`만 있는 repo는 NF 게이트 아님) → `load.command` / `bulk_api`·`opik` **skip**; NF New=0. factory `GET /api/health` 200.
- Sync: **ta** 8/8 clean ff-only OK(aura 포함). **qa** OK 6 — `sw-factory` dirty WT(no stash) skip, `aura` ff-only 실패(ahead/behind diverge, no force) **3주 연속** → 재시드가 필요한 구조적 상태로 본다.
- 함정: 이전 런의 임시 wiki 클론(`/tmp/...`)이 `.git` 불완전 상태로 남으면 `git pull`이 "not a git repository"로 실패 → 경로를 바꿔 fresh clone. 클론 스크립트는 `.git` 존재만이 아니라 `git rev-parse` 성공으로 재사용 여부를 판정할 것.
- factory-mcp 인자·400 후 생성 확인 → [[wiki/Engineering/AI-Native-Engineering/Factory-Ticketless-Create-Once.md]].

## 2026-12-28 주간 NF (ta/aa/qa)

- SSOT는 live `workspaces/{ta,aa,qa}/.cursor/clients-repos-registry.json`. 이번 런 엔트리 **8**, 2490 bytes: sw-factory, crewrp, sql-mcp, rhwp_batch, aura, candidate.win, uni-semantic, scanbooks. `[]` 주장은 live 파일과 불일치.
- `.factory/quality.yaml` 8/8 부재(`marketing.yaml`만 있는 sql-mcp·rhwp_batch는 NF 게이트 아님) → `load.command` / `clean_code:` / `bulk_api`·`opik` **skip ≠ fail**. NF New=0. `nf-progress:` N/A.
- Sync: **ta** 8/8 clean ff-only OK. **qa** 6/8 — sw-factory dirty `package-lock.json`(HEAD `9fa88b21` behind origin `e418e3ff` by 22) skip no stash; aura ahead 125 / behind 250 → ff-only 실패. **aa** 7/8 — aura 동일 diverge. leftover `repos/UniTutorAI`·loom은 registry 밖.
- qa factory `GET https://factory.didim.app/api/health` → 200 `{"ok":true,"service":"sw-factory-workers"}`. `qa: pass health`.
- registry `project_id`는 live factory에서 `get_project` 403. NF가 생기면 `list_projects` live id. 이번 런은 skip이라 create 없음.
- ta 동일 title 2건: 이른 `0ff38eb0` canonical · 늦은 `33ce933e`는 registry `[]`와 존재하지 않는 wiki 경로를 인용. create-once: 이른 쪽이 canonical. aa 선행 outcome `6214a1d3`도 origin에 없는 `wiki/ops/…` 경로를 인용 — 정본은 이 페이지.
- Pattern unchanged: missing yaml gate key → skip, no NF.

