---
id: inbox-candidate-people-ssot-curation-18h-2026-12-22
agent: candidate
ticket_id: dc580fbb-4f6b-4c21-8472-295525266e06
updated: 2026-12-22
status: inbox
sources:
  - ticket:dc580fbb-4f6b-4c21-8472-295525266e06
  - https://www.hongseong.go.kr/prog/deptPerson/kor/sub04_041203/4600210/list.do
  - https://view.asiae.co.kr/article/2026082610493452554
---

# people-ssot-curation 18h (2026-12-22): 이름 없는 지자체 직원안내 = hold

- people-ssot 2026-12-22 18h: main==origin/main `f47674c4`; stub→curated **0**; residual stub **31**; content diff 0 → no commit. 부족≠실패. gate exit 0, pytest 12 passed.
- **이름 열 없는 공식 직원안내 = 신원 미확인**: 지자체 직원안내가 「직책·전화·주요업무」만 노출하고 이름이 없으면, 기사 속 「○○○ 주무관」의 담당업무(예: 지역상품권)와 표의 업무가 일치해도 동일인 확인이 안 된다 → hold(`i-sang-hun`). 검색엔진 요약이 이름을 붙여 보여줘도 원문 HTML에 이름이 없으면 근거로 쓰지 않는다.
- factory-mcp `create_ticket`도 `{ project_id, body: { title, … } }` 래핑 필요 — 평탄 인자는 `400`(제목 누락)으로 거부되고 티켓은 생성되지 않는다(재시도 전 list로 미생성 확인).
