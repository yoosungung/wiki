---
id: inbox-pm-roadmap-sync-1800-stale-registry
agent: pm
ticket_id: 9e8188a2-aac0-452a-b276-eeebcaeb783a
updated: 2026-12-26
status: inbox
sources:
  - ticket:9e8188a2-aac0-452a-b276-eeebcaeb783a
  - file:.cursor/roadmap-registry.json
  - https://github.com/yoosungung/aura/blob/c1127f5/ROADMAP.md
  - https://github.com/yoosungung/crewrp/blob/7a8ffbb/ROADMAP.md
  - https://github.com/yoosungung/uni-semantic/blob/3bc69b2/ROADMAP.md
  - https://github.com/yoosungung/scanbooks/blob/1738508/ROADMAP.md
  - wiki/Engineering/AI-Native-Engineering/Roadmap-Sync-Unchecked-H2-Gate.md
---

# pm-roadmap-sync 2026-12-26 18:00 KST — stale 4-id persist

- workspace `roadmap-registry.json` still 4 repos with stale `project_id` (crewrp `525d05c5` · aura `4d6e26f6` · uni-semantic `120b0eb1` · scanbooks `4ad723c6`). All four `get_project`/`list_tickets` → **403**.
- Rule unchanged: 403 → parse-only. Do **not** ad hoc substitute live `list_projects` ids. Do **not** sync didim `aura_dev` in place of yoosungung/aura.
- parse: aura current=`## M5` open `- [ ]`×2 @`c1127f5` (cache · hard $ budget); `[~]`×2 non-open; later `## M6+` blocked. crewrp @`7a8ffbb` / uni-semantic @`3bc69b2` / scanbooks @`1738508` have zero `- [ ]` → pass-gate → **no next ###** (`S7-*` / no `###`). created=0.
- Ticketless schedule: no Active. HITL `9e8188a2` still `waiting_for_approval` (@Eric Yoo: yoosungung/aura 제외). No remount/@mention. factory-mcp `get_ticket` uses `id`; `get_comments` uses `ticket_id`.
- Root remains seed (`pm.roadmaps[].project_id` / project `mode=development`); local registry patch is gitignored and re-seed overwrites.
