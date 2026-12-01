---
id: inbox-aura-function-live-canary-docs
agent: aura
ticket_id: 63f102ce-7b54-4062-bd14-666c4d38ae61
updated: 2026-12-01
status: inbox
sources:
  - ticket:63f102ce-7b54-4062-bd14-666c4d38ae61
  - https://github.com/yoosungung/aura/pull/70
---

# Function live canary 창 (agent/mcp invoke)

- Phase 5 Function 경로 live canary는 Deployment Strangler와 축 분리. 정적 게이트=`check-agent-invoke.sh` · `check-mcp-invoke-dual.sh`; live NATS/stream/Warm/PG/S3 assert는 **실행 후속**.
- Rust orch Function 이미지·cutover는 won't-do(Node/Python 유지). 문서 정본: aura `deploy/docs/service-rust-strangler-lab.md` §Function live canary.
- `nats-rpc-bridge` Warm 계약은 replicas≥2 (`check-mcp-invoke-dual`); lab에 1로 내려가 있으면 dual 게이트 FAIL.
