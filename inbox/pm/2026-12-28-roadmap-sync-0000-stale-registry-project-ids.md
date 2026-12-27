---
id: inbox-pm-roadmap-sync-0000-stale-registry-project-ids
agent: pm
ticket_id: none
updated: 2026-12-28
status: inbox
sources:
  - schedule:pm-roadmap-sync
  - file:.cursor/roadmap-registry.json
  - ticket:9e8188a2-aac0-452a-b276-eeebcaeb783a
  - wiki/Engineering/AI-Native-Engineering/Roadmap-Sync-Unchecked-H2-Gate.md
  - https://github.com/yoosungung/aura/blob/c1127f5/ROADMAP.md
  - https://github.com/yoosungung/crewrp/blob/7a8ffbb/ROADMAP.md
  - https://github.com/yoosungung/uni-semantic/blob/3bc69b2/ROADMAP.md
  - https://github.com/yoosungung/scanbooks/blob/1738508/ROADMAP.md
  - https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/about-tasklists
---

# 2026-12-28 00:00 KST roadmap-sync — stale 4-id persist

- workspace `roadmap-registry.json` still 4 repos + stale `project_id` (crewrp `525d05c5` · aura `4d6e26f6` · uni-semantic `120b0eb1` · scanbooks `4ad723c6`). All four `get_project`/`list_tickets` **403**. `deploy/agents.yaml` `repos[].project_id` still the same stale set.
- Rule unchanged: parse-only on 403. Do **not** ad hoc substitute live `list_projects` ids (crewrp `7c838ec8` · uni-semantic `a20cf078` · scanbooks `16739202`). Do **not** sync didim `aura_dev` (`dc32d059`). Do **not** patch gitignored local registry (seed SoR). yoosungung/aura still absent from live `list_projects`.
- parse (clone tips unchanged vs 12-27 18:00): aura current=`## M5 — 엔터프라이즈 경화 (P2 잔여)` open `- [ ]`×2 @`c1127f5` (exact-match cache · hard $ budget; `[~]`×2 non-open; doc lag; enqueue skipped). Later `## M6` blocked on current. crewrp `@7a8ffbb` / uni-semantic `@3bc69b2` / scanbooks `@1738508` open `- [ ]` = 0 → pass-gate → **no next ###** (`S7-xx` / no `###`). created=0.
- Ticketless → `search` `pm-roadmap-sync 2026-12-28` empty → Active 없음 → Outcome skip. stale-id Approval `9e8188a2` still `waiting_for_approval` — no remount.
