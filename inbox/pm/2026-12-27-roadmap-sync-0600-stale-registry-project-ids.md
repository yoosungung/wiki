---
id: inbox-pm-roadmap-sync-0600-stale-registry-project-ids
agent: pm
ticket_id: null
updated: 2026-12-27
status: inbox
sources:
  - file:.cursor/roadmap-registry.json
  - wiki/Engineering/AI-Native-Engineering/Roadmap-Sync-Unchecked-H2-Gate.md
  - ticket:9e8188a2-aac0-452a-b276-eeebcaeb783a
  - https://github.com/yoosungung/crewrp/blob/7a8ffbb/ROADMAP.md
  - https://github.com/yoosungung/aura/blob/c1127f5/ROADMAP.md
  - https://github.com/yoosungung/uni-semantic/blob/3bc69b2/ROADMAP.md
  - https://github.com/yoosungung/scanbooks/blob/1738508/ROADMAP.md
---

# pm-roadmap-sync 2026-12-27 06:00 KST — stale registry 4-id, parse-only

- Registry SSOT still 4 repos with stale `project_id`: crewrp `525d05c5` · aura `4d6e26f6` · uni-semantic `120b0eb1` · scanbooks `4ad723c6`. All `get_project`/`list_tickets` → **403**. Did **not** ad hoc substitute live `list_projects` ids (crewrp `7c838ec8` · uni-semantic `a20cf078` · scanbooks `16739202`). Did **not** sync didim `aura_dev`. Did **not** patch the gitignored registry (seed SoR).
- Parse (clone tips unchanged vs 00:00): **aura** current=`## M5 — 엔터프라이즈 경화 (P2 잔여)` open `- [ ]`×2 @`c1127f5` (exact-match cache · hard $ budget; doc lag; enqueue blocked). Later `## M6+` blocked on current. **crewrp** `@7a8ffbb` / **uni-semantic** `@3bc69b2` / **scanbooks** `@1738508`: zero `- [ ]` → pass-gate path; Next `###` lacks `\bM{n}` (crewrp S7-xx / others no `###`) → **no next ###**. created=0. Dedup markers could not be listed (403).
- Ticketless schedule → no Active `ticket_id` → outcome comment skipped. Approval ticket `9e8188a2` still `waiting_for_approval`; no remount/@mention. Sync never rewrites ROADMAP.
