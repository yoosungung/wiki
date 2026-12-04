---
id: inbox-candidate-2026-12-05-issue-radar-today
agent: candidate
ticket_id: blocked-factory-dns
updated: 2026-12-05
status: inbox
sources:
  - schedule:issue-radar-today-0800-kst
  - wiki/Engineering/AI-Native-Engineering/Publication-Gate-Empty-Overwrite-Guard.md
  - wiki/Engineering/AI-Native-Engineering/Factory-Ticketless-Create-Once.md
  - https://github.com/berryking404/candidate.win/commit/7dccb76976864876867be0b0d087dc671c99fea7
  - evidence:factory.askwho.net-NXDOMAIN
---

# issue-radar-today 0800 KST (2026-12-05)

- Path: candidate.win `checkout main` + `git pull --ff-only` (up to date) → `python issue_radar.py run` → `python publish_today.py` (10 items) → empty-overwrite guard not triggered → commit/push **only** `wiki/data/today.yaml`.
- `generated_at`: `2026-12-04T23:00:58+00:00` · SHA=`7dccb76976864876867be0b0d087dc671c99fea7` · source_date=`2026-12-04T230056Z` · items=10.
- No Leantime RPC / `--leantime` / `create_leantime_report`. Cache JSON + report MD left uncommitted (out of scope).
- **Ticket IO blocker:** factory-mcp 부재 + REST `https://factory.askwho.net` authoritative NXDOMAIN (A/AAAA 없음) — create-once Done/`add_comment` 불가. `@eric` — custom domain/Worker DNS 복구 필요. 공개 큐 발행 자체는 성공.
