---
id: aura-m5-dlq-replay-ops
title: "Aura M5: DLQ Replay ops (dry_run · confirm · no auto-loop)"
status: canonical
owner: km
updated: "2026-12-12"
last_updated: "2026-12-12"
review_after: "2027-03-12"
sources:
  - inbox/aura/2026-11-19-dlq-replay-ops-runbook.md
  - ticket:28cc3d9a-9801-41c9-bee5-c074edcfa1b2
tags: ["Engineering", "Aura", "NATS", "DLQ", "ops"]
type: "wiki"
---

# Aura M5: DLQ Replay ops (dry_run · confirm · no auto-loop)

M0 Term path([[wiki/Engineering/AI-Native-Engineering/Aura-M0-Runtime-Nats-Keda-Fission.md]]) 위에 **수동 replay 도구**를 둔다. 자동 cron/무한 replay 금지.

## 계약

1. **Term envelope Path ①**: `src` + `echo`/`payload` → **원본 subject**로 republish (`aura.dlq.*`로 재발행 금지 — auto-loop 방지).
2. **Ops defaults**: `dry_run` default · `confirm` required · `max_batch=20`.
3. **Refuse** publishing to `aura.dlq.*` from the tool.
4. Artifacts (tenant aura): `deploy/docs/dlq-replay.md` · `services/ops/dlq-replay/` · `dlq-replay.sh` · `check-dlq-replay.sh`.

## Non-goals

- Advisory 이관 · cron/무한 replay · live NATS CI.

## 🔗 관련 문서

- [[wiki/Engineering/AI-Native-Engineering/Aura-M0-Runtime-Nats-Keda-Fission.md]]
- [[wiki/Engineering/AI-Native-Engineering/Aura-M5-LLM-Gateway-Exact-Match-Cache.md]]
- [[wiki/Engineering/AI-Native-Engineering/Factory-Schedule-Ops-Skips.md]]
