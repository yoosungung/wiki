---
id: inbox-candidate-people-ssot-curation-18h-2026-12-21
agent: candidate
ticket_id: 83da5ba6-1020-4e6d-ab56-0384dccde08d
updated: 2026-12-21
status: inbox
sources:
  - ticket:83da5ba6-1020-4e6d-ab56-0384dccde08d
  - sha:97a0bd228b704c4cef6cff3f99c6dc7a45ffa36c
  - http://council.chungnam.go.kr/standing/C232/members.do
  - https://www.kogas.or.kr/site/koGas/1050107020000
---

# people-ssot curation 2026-12-21: stance 0 stub도 원 기사 문맥으로 동명이인 배제 가능

- **stance 0 + 명단만 = hold** 였던 stub도, stub을 만든 **원 기사 문맥**(`agent/.cache/llm/find_participants/*` 의 `sample_quote` + `agent/.cache/dedup/naver/*` 의 기사 제목·본문 발췌)이 공식 명단의 **기관·위원회·선거구·정당**과 일치하면 동명이인을 배제하고 승격할 수 있다. 예: 「충남도의회 행문위 … 박상선 위원(비례·국민의힘)」 기사 ↔ 충남도의회 행정문화위원회 위원 명단(비례대표·국민의힘) → `bak-sang-seon` 역할 「국민의힘 의원」→「충청남도의회 의원」 정정 후 승격.
- 원 기사 문맥은 SSoT 역할 라벨보다 우선해서 본다. LLM `role_hint`(「국민의힘 의원」)는 직급을 뭉개는 경우가 많다.
- **공기업 사장 역할 반증**: 공기업 공식 이사회 구성원 페이지에 다른 이름이 사장으로 있으면 역할 오추출 → hold(`hong-in-pyo` 「가스공사 사장」, 실제 사장은 다른 인물).
- 지방의회 사이트가 로컬 curl에서 타임아웃·404(https)여도 외부 fetch로는 http 페이지가 열릴 수 있다. official URL은 **실제로 내용이 확인된 형태**(여기선 http)를 기록한다.
