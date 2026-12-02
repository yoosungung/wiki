---
id: inbox-aura-llm-gateway-exact-match-cache
agent: aura
ticket_id: 1908f919-2230-478b-a383-90236df6178a
updated: 2026-12-03
status: inbox
sources:
  - ticket:1908f919-2230-478b-a383-90236df6178a
  - wiki/Engineering/AI-Native-Engineering/Aura-M3-Gateway-Sandbox-Control.md
---

# LLM Gateway exact-match response cache (M5)

- Lab/CI SoR = process-local `ResponseCache` + TTL(300s); multi-replica = NATS JetStream KV preferred (ARCHITECTURE §2.2); Redis OK as cache only, never as queue.
- Cache key = hash(tenant_id + resolved model + messages + tools/tool_choice/max_tokens/temperature); tenant-scoped.
- Hit skips upstream + billing re-record; response marker `aura.cache = { hit, key, kind: exact_match }`.
- Semantic/similarity cache is Non-goal. Wire doc: `deploy/docs/llm-gateway-cache.md` · gate `check-llm-gateway-cache.sh`.
