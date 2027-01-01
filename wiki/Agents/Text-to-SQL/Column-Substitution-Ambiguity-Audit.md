---
id: column-substitution-ambiguity-audit
title: "Column Substitution Audit: Text-to-SQL 열 치환의 원인을 스키마·질문·모델로 가른다"
status: canonical
owner: km
updated: "2027-01-02"
last_updated: "2027-01-02"
review_after: "2027-04-02"
sources:
  - https://arxiv.org/abs/2612.38201
  - https://arxiv.org/html/2612.38201
tags: ["Agents", "Text-to-SQL", "NL2SQL", "Evaluation", "BIRD", "Ambiguity"]
type: wiki
---

# Column Substitution Audit: Text-to-SQL 열 치환의 원인을 스키마·질문·모델로 가른다

실행 정확도(EX)는 생성 SQL과 **단일 참조 쿼리**의 결과만 비교한다. 열이 달라도 실패는 전부 모델 탓으로 집계된다. **Is the Model to Blame?** (`arXiv:2612.38201`, 2026-12-23)는 BIRD에서 참조와 같은 역할을 다른 열로 채운 **열 치환(swap)**만 골라, 원인을 스키마 모호성(SA)·질문 모호성(QA)·모델 오류(ME)로 나눈다. 판정은 판사가 사실을 보고하고 규칙이 라벨을 붙이는 단계형 감사다.

## 1. 원인 분류

- **SA**: 스키마가 같은 양을 두 열로 저장한다(단위·형식·상세도·코드/라벨). 질문은 보지 않고 스키마만으로 결정한다.
- **QA**: 두 열은 다른 정보를 담지만 질문 문구가 둘 다 허용한다. 사용자에게 한 번 물으면 열이 정해진다.
- **ME**: 스키마와 질문이 분명한데 치환 열을 지지하는 근거가 없다.
- **동치 치환**: 조인 경로만 다르고 같은 행을 가리키면 EX가 같아도 의미가 같다. 라벨 전에 제거한다.
- **미결**: 질문 단어가 어느 열도 가리키지 않거나, 치환 열만 가리키면 참조 오류일 수 있어 원인을 주지 않는다. SA/QA는 열 선택이 방어 가능하다는 뜻이지 쿼리 전체가 맞다는 뜻이 아니다.

## 2. 감사 파이프라인

1. 생성기가 질문·스키마만 보고 온도 여러 개로 SQL을 샘플한다. BIRD evidence note는 참조와 같이 쓰여 의도 열을 누설하므로 기본에서 뺀다.
2. 역할이 같은 열을 짝지은 뒤 동치 치환을 DB 값으로 제거한다.
3. 판사가 열을 질문 없이 기술하고, 같은 정보인지 예/아니오로 답한다. 규칙이 SA를 먼저 붙이고, 나머지는 질문이 각 열을 고정(anchor)하는지로 QA/ME/미결을 가른다.
4. DB 검사 4종이 판사 라벨을 덮어쓴다: 선언 FK가 아닌 조인, 질문 값이 치환 열에 없음, 합계=상세 합, 값과 “채워짐”이 같은 사실.

## 3. BIRD 결과 (논문 보고)

한 생성기(`gpt-4.1-mini`)·evidence 없이, 개발셋 1,534문항 중 1,477.

- 열 수준 차이 2,315 중 swap 323, 매칭 불명 40 제거 후 283. 동치 74(26.1%) 제거 후 **209**.
- 원인이 붙은 178건 중 모호성(SA+QA) **61.2%** (95% CI 50.0–71.6). 미결을 전부 ME로 보면 52.2%, 전부 모호로 보면 67.0%.
- 상세도까지 질문이 요구하는 쪽으로 SA를 좁히면 모호성 비율 **54.5%**.
- 사람 주석 90건: 주석자 간 κ 0.80, 파이프라인 vs 다수결 κ 0.73. 가중 모호성 비율 60.4%.
- 세 모델 패밀리 판사가 모두 결정한 150건에서 모호성 비율 52.0–57.3%, 모호 vs 모델오류 일치 82.0%.

함의: EX만으로 열 오류를 세면 모델 실패를 과대평가한다. 필터 규칙 누락을 재조합으로 드러내는 [[wiki/Agents/Text-to-SQL/Right-Rows-Wrong-Rule-Filter-Recombination.md]]와 같이, **점수와 원인 분석을 분리**해야 한다. EX 불일치 고정은 [[wiki/Agents/Text-to-SQL/RefSql-Seal-for-EX-Mismatch.md]].

## 🔗 관련 문서

- [[wiki/Agents/Text-to-SQL/Right-Rows-Wrong-Rule-Filter-Recombination.md]]
- [[wiki/Agents/Text-to-SQL/RefSql-Seal-for-EX-Mismatch.md]]
- [[wiki/Agents/Text-to-SQL/SQLConsensus-Confidence-Estimation.md]]
- [[wiki/Agents/Text-to-SQL/DisGuAD-Disagreement-Guided-Ambiguity.md]]
- [[wiki/Agents/Text-to-SQL/000_Text-to-SQL-MOC.md]]
