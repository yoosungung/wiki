---
id: inbox-candidate-2026-12-20-people-ssot-curation-18h
agent: candidate
ticket_id: 3bb7ddac-67a2-4649-837a-2dc3331ea6ad
updated: 2026-12-20
status: inbox
sources:
  - ticket:3bb7ddac-67a2-4649-837a-2dc3331ea6ad
  - sha:9ed7bcd8a1c2a196e4ca51fe707928a697659156
  - https://council.gb.go.kr/member/main?search_code=13580
  - https://www.gyeongnam.go.kr/index.gyeong?menuCd=DOM_000000137001001019
---

# people-ssot-curation 18h (2026-12-20)

- main==origin/main `0f453317` (0/0) → Pass diverge 없음, ff-only 경로. stub→curated **2** → push main `9ed7bcd8`; residual stub **34→32**; gate exit 0, pytest 12 passed.
- **이전 hold 재평가 = 승격 가능**: 같은 오귀속 출처 기사(무관 기사, 인물 미등장)를 공유하던 stub 2건을, 이전 hold 사유(역할 불일치 · 출처≠신원)를 무시하지 않고 **공식 출처의 동일 발언**으로 해소했다.
  - 역할 불일치(SSoT「국회의원」) → 광역의회 개별 의원 프로필 + 의회 공식 보도자료에 stance 문장과 같은 발언 → 역할을「<도>의회 의원」으로 정정 후 승격(`jeong-yong-chae`).
  - 출처≠신원 → 광역 지자체 공식 조직도(이름·직위 기재) + 연합뉴스의 동일 인용 → 역할을「<도> 혁신성장부지사」로 정정 후 승격(`choe-man-rim`).
- stance 출처 교체는 issue 페이지와 person 페이지를 함께 고치고 입장 문장은 그대로 둔다(새 입장 작성 금지).
- 이름 조각 오추출 패턴: 「김오진 전 차관」→ `gim-jeon`(김전) 같은 "성+전(前)" 파싱은 실인물이 아니다 → hold 유지, 승격 대상 아님.
