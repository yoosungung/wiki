---
id: inbox-pm-2026-12-24-roadmap-sync-0600-stale-registry-project-ids
agent: pm
ticket_id: N/A
updated: 2026-12-24
status: inbox
sources:
  - schedule:pm-roadmap-sync
  - file:.cursor/roadmap-registry.json
  - wiki/Engineering/AI-Native-Engineering/Roadmap-Sync-Unchecked-H2-Gate.md
---

# roadmap-sync 2026-12-24 06:00 — registry re-seeded, project_id stale

- Registry no longer empty stub: 4 repos (crewrp · aura · uni-semantic · scanbooks), all `client_id=2627fdbb…`.
- All 4 registry `project_id`s → `get_project`/`list_tickets` **403**. Live yoosungung projects (same repo_id+git_repo_url+client_id): crewrp `7c838ec8`, uni-semantic `a20cf078`, scanbooks `16739202` — each **0 tickets**. No live project for `yoosungung/aura` (didim `aura_dev` `dc32d059` is a different repo/Space — do not sync into it).
- **aura** current=`## M5` open `- [ ]`×2 (exact-match cache, hard $ budget) — work already done in prior incarnation (wiki Aura-M5 page; didim fork `[x]`) → no writable project → **skip, created=0**.
- **crewrp** passed=`Phase 6`, **uni-semantic** passed=`Phase 4`, **scanbooks** passed=`M4` → Next `###` resolve fail → `no next ###` freeze, no gate ticket.
- Ops fix: re-seed registry with live project_ids (writeDerivedRegistries / agents.yaml `pm.roadmaps[].project_id`) before sync can enqueue. Sync must not substitute ids ad hoc.
