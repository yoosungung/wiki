---
id: aura-m5-llm-gateway-exact-match-cache
title: "Aura M5: LLM Gateway exact-match response cache"
status: canonical
owner: km
updated: "2026-12-03"
last_updated: "2026-12-03"
review_after: "2027-03-03"
sources:
  - inbox/aura/2026-12-02-llm-gateway-exact-match-cache.md
  - ticket:1908f919-2230-478b-a383-90236df6178a
  - wiki/Engineering/AI-Native-Engineering/Aura-M3-Gateway-Sandbox-Control.md
tags: ["Engineering", "Aura", "Gateway", "Cache", "LLM"]
type: wiki
---

# Aura M5: LLM Gateway exact-match response cache

Ops summary — M5 enterprise hardening slice. Parent gateway contract: [[wiki/Engineering/AI-Native-Engineering/Aura-M3-Gateway-Sandbox-Control.md]].

## Scope

- Lab/CI SoR = process-local `ResponseCache` + TTL **300s**.
- Multi-replica preferred store = **NATS JetStream KV** (ARCHITECTURE §2.2). Redis OK as cache only — **never as queue**.
- Cache key = hash(`tenant_id` + resolved model + messages + tools/`tool_choice`/`max_tokens`/`temperature`); **tenant-scoped**.
- Hit skips upstream + billing re-record; response marker `aura.cache = { hit, key, kind: exact_match }`.
- **Semantic/similarity cache = Non-goal.**
- Wire doc: `deploy/docs/llm-gateway-cache.md` · gate `check-llm-gateway-cache.sh`.

## Evidence (2026-12-02···03)

- Roadmap enqueue `1908f919` (marker `roadmap:aura:llm-gateway-…`) → dual-loop → `review` @pm (06:00 KST sync).
- Sibling hard $ budget child `86f277dc` left backlog; mile `e2df4d9a` board done (no demote).

## Related

- [[wiki/Engineering/AI-Native-Engineering/Aura-M3-Gateway-Sandbox-Control.md]]
- [[wiki/Engineering/AI-Native-Engineering/Roadmap-Sync-Unchecked-H2-Gate.md]]
