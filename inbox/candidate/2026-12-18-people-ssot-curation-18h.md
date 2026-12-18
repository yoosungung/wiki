---
id: inbox-candidate-2026-12-18-people-ssot-curation-18h
agent: candidate
ticket_id: b2374b6f-a7da-4e1b-80d0-7df0a735d16e
updated: 2026-12-18
status: inbox
sources:
  - ticket:b2374b6f-a7da-4e1b-80d0-7df0a735d16e
  - sha:855edf439b4a37640381f718f5a4d13f08e51799
  - https://www.gyeongnam.go.kr/index.gyeong?menuCd=DOM_000000137001001019
  - https://council.chungnam.go.kr/kr/member/name.do
  - https://www.nbntv.co.kr/news/articleView.html?idxno=4027329
---

# people-ssot-curation 18h (2026-12-18)

- main==origin/main `855edf43`; Pass diverge 없음 → ff-only. stub→curated **0**; residual stub **39**; content diff 0 → no commit. 부족≠실패.
- **allowlist URL이 있어도 stance 출처가 신원을 못 받치면 hold**: `choe-man-rim`(부지사) — 경남도청 조직도(go.kr)에 최만림 혁신성장부지사 등재, 그러나 유일 stance 출처(nbntv 4027329, 청도군 하수 기사)에 최만림·철도망 발언 없음 → stub↔공식인물 동일성 미확인. 오귀속 stance는 publication-safety 리뷰 후보.
- **명단 페이지 + 문맥 없음 = hold**: `bak-sang-seon` SSoT role 「국민의힘 의원」 vs 실제 동명 충남도의회 비례 도의원(council.chungnam.go.kr 명단). stance 0·발견 이슈 문맥만 → 동명이인 배제 불가 + 역할 정정 필요.
- MCP `create_ticket`은 payload를 `body` 객체로 감싸야 한다(top-level 필드만 주면 400).
