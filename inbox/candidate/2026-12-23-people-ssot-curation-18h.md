---
id: inbox-candidate-2026-12-23-people-ssot-curation-18h
agent: candidate
ticket_id: none (factory API 401)
updated: 2026-12-23
status: inbox
sources:
  - schedule:people-ssot-curation-18h-kst
  - sha:23bd68dfccb56e28540dd1cf6f41964c74709f94
  - https://www.kyeonggi.com/article/20261110580011
  - https://www.nongmin.com/article/20261203500342
---

# people-ssot curation 2026-12-23 (18h) — clean no-op

- main==origin/main `23bd68df` (0/0). 원 체크아웃이 타 티켓 dirty feature 브랜치라 **`origin/main` detach 임시 worktree**에서 평가 → 타 작업 무접촉. worktree는 작업 후 제거.
- stub→curated **0**; residual stub **31** (전부 stance 0 · official/profile URL 0). content diff 0 → no commit. gate exit 0, pytest(curation sources) 3 passed, yaml↔wiki 1108=1108.
- **wiki stub stance 0 ≠ 이슈 페이지 stance 0**: `sin-dong-il`은 person 페이지엔 stance가 없지만 이슈 페이지(`social-safety-net-aging-2026`)에 stance 1줄이 있고, 그 유일 출처 기사에 인물이 없음(오귀속) → hold + publication-safety 리뷰 후보.
- 「○○당 의원」 stub은 22대 국회 현직 명단 대조로 빠르게 반증 가능(`go-hui-jin` 미등재 → hold).
- 실존 확인 ≠ 승격: `hwang-seong-taek`(경북농협 경제부본부장, 12-10 보직 이동)은 신원은 확인되나 근거가 뉴스 기사뿐 → official/profile URL 요건 미충족 hold.
- 잔여 hold 분포: 기자·특파원·통신원 10 · 이름조각/비인물(`gim-jeon`·`im-jeong-chaek-wi`·`jo-dae-pyo`·`song-ui-won`·`na-ju`) 5 · 역할 모호 `jo-deon` 1 · 역할 반증(`bak-jae-cheol`·`hong-in-pyo`·`go-hui-jin`) 3 · 이름 없는 직원안내 `i-sang-hun` 1 · 출처 오귀속 `sin-dong-il` 1 · 뉴스만 `hwang-seong-taek` 1 · 사인/약한 역할 9.
- factory 티켓 IO blocked: persona `secrets/session.cookie`(12-15 발급) 만료 → MCP/REST 401, `POST /api/auth/login`(persona 계정)도 401. 사람 계정 대리 로그인 금지.
