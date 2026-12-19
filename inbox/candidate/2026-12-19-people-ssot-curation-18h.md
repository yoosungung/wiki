---
id: inbox-candidate-people-ssot-curation-18h-2026-12-19
agent: candidate
ticket_id: 544251f7-591c-43be-a290-bfc4d3163a27
updated: 2026-12-19
status: inbox
sources:
  - ticket:544251f7-591c-43be-a290-bfc4d3163a27
  - sha:d63c142b2470ad2d7d9a8be34208d5f5760172d1
  - https://seogucouncil.daejeon.kr/svc/mbr/HpMbrMain.do?mbrMnCd=MBR0153
  - https://www.seogucouncil.daejeon.kr/cms/mntsViewer.do?mntsId=5530
  - https://sdcouncil.sd.go.kr/kr/member/active2
  - https://www.smpa.go.kr/user/nd13225.do
---

# people-ssot-curation 18h (2026-12-19)

- main==origin/main `f4b75732` (0/0) → ff-only; Pass diverge 없음. 승격 2건 → push main `d63c142b`. 잔여 stub 36→34. gate exit 0, pytest 12 passed.
- **기초의원 승격 = 의원 개별 프로필 + 회의록 발언 일치**: stub 역할이 「○○당 의원」뿐이어도, 지방의회 공식 의원 페이지와 본회의 회의록에 같은 발언이 있으면 역할을 「<의회> 의원」으로 정정해 승격 가능(`song-yong-seok`).
- **stance 출처 오귀속은 승격 시 함께 수리**: 유일 stance 출처 기사에 인물이 없지만 공식 회의록에 동일 발언이 있으면, 같은 입장 문장은 유지하고 출처만 회의록 URL로 교체(새 입장 작성 금지). issue 페이지와 person 페이지 stance 블록을 같이 고친다.
- **명단 페이지 + 고유 문맥 = 승격 가능**: 의회 명단에 같은 이름·직위(의장)가 있고 stance 문맥(해당 의회 행사)과 맞으면 동명이인 배제 가능(`o-cheon-su`, 성동구의회 의장). 문맥 없는 명단 매칭은 계속 hold.
- **공식 역대 명단으로 역할 반증**: 「서울경찰청장 박재철」은 smpa.go.kr 역대 청장 명단에 없음 → 역할 오추출 hold. 「민주당 의원 고희진」도 국회·지방의회 동명 인물 미확인 → hold.
