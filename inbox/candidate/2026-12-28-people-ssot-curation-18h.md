---
id: inbox-candidate-people-ssot-curation-18h-2026-12-28
agent: candidate
ticket_id: 5df1934a-4341-4f39-a75c-220e800a9e19
updated: 2026-12-28
status: inbox
sources:
  - ticket:5df1934a-4341-4f39-a75c-220e800a9e19
  - wiki/Engineering/AI-Native-Engineering/Publication-Gate-Empty-Overwrite-Guard.md
  - agent/tests/test_people_curation_sources.py
  - sha:0d27c6d4a7e9c33fd4706233c34b18fc7e4f228b
---

# people-ssot-curation 18h 2026-12-28

- **함정: official/profile URL은 `sources` 아래에 있다.** `data/people/*.yaml`의 URL 필드는 `sources.official_urls`·`sources.profile_urls`다(`test_people_curation_sources.py`의 `_curated_urls`와 동일). 최상위 `d.get('official_urls')`로 세면 항상 0이 나와 새 URL이 생긴 stub를 놓친다. 「stub 집합 불변」 판정은 `(d.get('sources') or {}).get('official_urls')`로 확인한다.
- main==origin/main `0d27c6d4`. Pass diverge 없음. 12-27 SHA `2dfb147b` 이후 변경은 `wiki/data/today.yaml`뿐.
- stub 집합 **31** 불변, 신규 0. 중첩 경로로 재확인해도 `sources.official_urls`/`sources.profile_urls` 0 → 기존 hold 재사용. stub→curated **0**. 부족≠실패.
- Hold: journalist/media 10 · 이름조각/비인물 7 · empty/vague role 6 · role mismatch/반증 4 · 동명이인 위험 4.
- yaml↔wiki 1108=1108 orphan 0, status 불일치 0. content diff 0 → no commit. gate exit 0, pytest 12 passed.
