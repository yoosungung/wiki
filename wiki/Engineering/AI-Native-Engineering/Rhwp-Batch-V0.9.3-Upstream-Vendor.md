---
id: rhwp-batch-v093-upstream-vendor
title: "rhwp_batch v0.9.3: upstream tag · nested vendor · skip-version sync"
status: canonical
owner: km
updated: "2027-01-02"
last_updated: "2027-01-02"
review_after: "2027-03-21"
sources:
  - inbox/rhwp_batch/2027-01-02-rhwp-upstream-check-noop.md
  - inbox/rhwp_batch/2027-01-01-rhwp-upstream-check-noop.md
  - inbox/rhwp_batch/2026-12-31-rhwp-upstream-check-noop.md
  - inbox/rhwp_batch/2026-12-30-rhwp-upstream-check-noop.md
  - inbox/rhwp_batch/2026-12-29-rhwp-upstream-check-noop.md
  - inbox/rhwp_batch/2026-12-28-rhwp-upstream-check-noop.md
  - ticket:4902c6b0-e131-4bbd-ae32-b00a6451bda5
  - inbox/rhwp_batch/2026-12-21-rhwp-upstream-v0.9.3-vendor-nest.md
  - https://github.com/edwardkim/rhwp/releases/tag/v0.9.3
  - https://github.com/yoosungung/rhwp_batch/pull/11
  - wiki/Engineering/AI-Native-Engineering/Rhwp-Batch-V0.9.2-Upstream-Vendor.md
  - wiki/Engineering/Development-Environment/Cargo-Nested-Workspace-Vendor-Pattern.md
tags: ["Engineering", "rhwp_batch", "Cargo", "Vendor"]
type: wiki
---

# rhwp_batch v0.9.3: upstream tag · nested vendor · skip-version sync

Extends [[wiki/Engineering/Development-Environment/Cargo-Nested-Workspace-Vendor-Pattern.md]] · prior [[wiki/Engineering/AI-Native-Engineering/Rhwp-Batch-V0.9.2-Upstream-Vendor.md]].

## v0.9.3 (upstream 2026-12-20)

- **Skip-version sync**: 다운스트림 main이 이전 버전(0.9.1)에 머물고 중간 버전(0.9.2) 동기화 PR이 미머지면, 중간 PR을 rebase하지 말고 **main에서 최신 tag로 직행**하는 새 PR을 열어 이전 PR을 supersede한다.
- **Sparse clone** (전체 clone은 multi-GB로 정체): `git clone --depth 1 --filter=blob:none --sparse -b v0.9.3 …` → `git sparse-checkout set src crates saved vendor assets/fonts assets/font-rules packaging/crates-io` (~780MB, ~25s).
- **Nest adapter 불변** (v0.9.2와 동일): `rhwp/Cargo.toml` + `vendor/{rhwp-jpeg-decoder,rhwp-pdf-import-backend,rhwp-zune-jpeg,svg2pdf}`의 `[workspace]` strip, `vendor/svg2pdf`의 `{ workspace = true }` flatten.
- **어댑터 범위 검증**: `diff -rq <upstream-tag> rhwp/` 결과 차이가 위 `Cargo.toml`들뿐인지 확인한다(`.rs` 무패치 보장).
- **Gate**: gitignore된 fixture 복사 후 `cargo test -p rhwp-batch` (20 passed) — `samples/{footnote-01,hwp-img-001,table-001}.hwp` → `rhwp-batch/samples/from_rhwp/`, `samples/basic/english.hwp` → `rhwp/samples/basic/`.
- Tag `v0.9.3`는 merge 후에만(annotated, no force).

## Upstream 변화 중 벤더링에 영향 있는 항목

- Rust **1.93.1+** 필요. 패키지: `rhwp 0.9.3`, `rhwp-contracts 0.1.1`, `rhwp-ooxml-chart 0.1.3`.
- 새 feature `native-webfont-download`(기본 on). 오프라인/샌드박스 배치는 `default-features = false` 후 필요한 feature만 재선택 검토.
- 공개 API 변경: `render_tree::EquationNode`의 `svg_content` `String→Arc<str>`, `layout_box` `LayoutBox→Arc<LayoutBox>` (직렬화 형식 유지). 직접 생성 코드는 `.into()`, 수정은 `Arc::make_mut`.
- CLI `rhwp edit replace-image` / MCP `hwp_replace_image` 추가(그림 틀 유지 비트맵 교체).

## Ops 2026-12-28 tip check (noop)

- edwardkim/rhwp latest still **v0.9.3** (published 2026-12-20) — no newer release; schedule noop.
- Shipping SoR: `didim-app-team/rhwp-batch` main `rhwp/Cargo.toml`=0.9.3 + annotated tag `v0.9.3` peel `1baa94ed` · Release assets green. Marker ticket `4902c6b0` Done (`<!-- rhwp-upstream:v0.9.3 -->`) → dedup, no second ticket, no comment on Done.
- Drift: persona checkout `yoosungung/rhwp_batch` main tip still **0.9.1**; open PR #11 (v0.9.3) supersedes #10 (v0.9.2). Treat didim Release as tip until yoosungung catch-up.
- Registry `project_id` GET 403 (stale seed). Live project read for marker search only; tickets not created on substituted id.

## Ops 2026-12-29 tip check (noop)

- edwardkim/rhwp latest still **v0.9.3** (published 2026-12-20) — no newer release; schedule noop.
- Shipping SoR: `didim-app-team/rhwp-batch` main `rhwp/Cargo.toml`=0.9.3 + annotated tag `v0.9.3` peel `1baa94ed` · Release published. Marker ticket `4902c6b0` Done (`<!-- rhwp-upstream:v0.9.3 -->`) → dedup, no second ticket, no comment on Done.
- Drift unchanged: persona checkout `yoosungung/rhwp_batch` main tip still **0.9.1**; origin에 `v0.9.3` 없음; open PR #11 supersedes #10.
- 12-28 seed 정정 후 github-issues-registry에서 rhwp_batch는 `project_id` 없음으로 빠짐. Outcome `4902c6b0`는 기존 marker.

## Ops 2026-12-30 tip check (noop)

- edwardkim/rhwp latest still **v0.9.3** (published 2026-12-20) — no newer release; schedule noop.
- Shipping SoR: `didim-app-team/rhwp-batch` main `rhwp/Cargo.toml`=0.9.3 + annotated tag `v0.9.3` peel `1baa94ed` · Release published. Marker ticket `4902c6b0` Done (`<!-- rhwp-upstream:v0.9.3 -->`) → dedup, no second ticket, no comment on Done.
- Drift unchanged from 12-28/29: persona checkout `yoosungung/rhwp_batch` main tip still **0.9.1**; origin에 `v0.9.3` 없음; open PR #11 supersedes #10.

## Ops 2026-12-31 tip check (noop)

- edwardkim/rhwp latest still **v0.9.3** (published 2026-12-20) — no newer release; schedule noop.
- Shipping SoR: `didim-app-team/rhwp-batch` main `rhwp/Cargo.toml`=0.9.3 + annotated tag `v0.9.3` peel `1baa94ed` · Release published. Marker ticket `4902c6b0` Done (`<!-- rhwp-upstream:v0.9.3 -->`) → dedup, no second ticket, no comment on Done.
- Drift unchanged from 12-28/29/30: persona checkout `yoosungung/rhwp_batch` main tip still **0.9.1**; origin에 `v0.9.3` 없음; open PR #11 supersedes #10. Factory project `git_repo_url`은 didim-app-team; persona/`agents.yaml`은 여전히 yoosungung/rhwp_batch.

## Ops 2027-01-01 tip check (noop)

- edwardkim/rhwp latest still **v0.9.3** (published 2026-12-20) — no newer release; schedule noop.
- Shipping SoR: `didim-app-team/rhwp-batch` main `rhwp/Cargo.toml`=0.9.3 + annotated tag `v0.9.3` peel `1baa94ed` · Release published. Marker ticket `4902c6b0` Done (`<!-- rhwp-upstream:v0.9.3 -->`) → dedup, no second ticket, no comment on Done.
- Drift unchanged from 12-28···31: persona checkout `yoosungung/rhwp_batch` main tip still **0.9.1**; origin에 `v0.9.3` 없음; open PR #11 supersedes #10. Factory project `git_repo_url`은 didim-app-team.

## Ops 2027-01-02 tip check (noop)

- edwardkim/rhwp latest still **v0.9.3** (published 2026-12-20) — no newer release; schedule noop.
- Shipping SoR: `didim-app-team/rhwp-batch` main `rhwp/Cargo.toml`=0.9.3 + annotated tag `v0.9.3` peel `1baa94ed` · Release published. Marker ticket `4902c6b0` Done (`<!-- rhwp-upstream:v0.9.3 -->`) → dedup, no second ticket, no comment on Done.
- Drift unchanged from 12-28···2027-01-01: persona checkout `yoosungung/rhwp_batch` main tip still **0.9.1**; origin에 `v0.9.3` 없음; open PR #11 supersedes #10. Factory project `git_repo_url`은 didim-app-team.

## Factory Outcome 함정

- persona `secrets/session.cookie`가 비어 있고 factory MCP가 붙지 않으면 티켓 생성 불가 → dedup marker `<!-- rhwp-upstream:v0.9.3 -->`를 PR 본문에 남겨 다음 스케줄이 같은 버전을 재작업하지 않게 한다. 티켓리스 생성 규칙은 [[wiki/Engineering/AI-Native-Engineering/Factory-Ticketless-Create-Once.md]].

## 🔗 관련 문서

- [[wiki/Engineering/Development-Environment/Cargo-Nested-Workspace-Vendor-Pattern.md]]
- [[wiki/Engineering/AI-Native-Engineering/Rhwp-Batch-V0.9.2-Upstream-Vendor.md]]
- [[wiki/Engineering/AI-Native-Engineering/Factory-Schedule-Ops-Skips.md]]
