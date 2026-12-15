---
title: "합성 소비자(Synthetic Consumers)와 의미 유사도 평가(SSR)"
tags: [Synthetic-Consumers, Market-Research, SSR, PyMC-Labs, Embedding, Evaluation]
created: "2026-12-15"
updated: "2026-12-15"
last_updated: "2026-12-15"
sources:
  - "https://arxiv.org/abs/2510.08338"
  - "https://github.com/pymc-labs/semantic-similarity-rating"
---

# 합성 소비자(Synthetic Consumers)와 의미 유사도 평가(SSR)

Colgate-Palmolive와 PyMC Labs가 공동 발표한 논문([arXiv:2510.08338](https://arxiv.org/abs/2510.08338))은 LLM을 가상 소비자로 활용해 시장조사를 수행할 때, **직접 점수를 묻지 않고 자유 서술 후 임베딩 유사도로 척도를 환산하는 SSR(Semantic Similarity Rating)** 기법을 제안했다.

## 1. 기존 직접 리커트 척도 질의의 한계

- LLM에게 신제품 시안을 보여주고 "구매 의향을 1~5점으로 고르세요"라고 직접 물으면, 분포가 중간값인 **3점 부근으로 과도하게 뭉개지는(over-smoothed)** 현상이 발생해 실제 소비자 반응을 재현하지 못한다.

## 2. SSR (Semantic Similarity Rating) 파이프라인

1. **페르소나 부여 및 자유 서술**: 연령·소득 등 구체적 인구통계 배경을 부여한 LLM에게 제품에 대한 솔직한 구매 의향을 **자유 텍스트(줄글)**로 생성하게 한다.
2. **기준 문장(Anchor) 임베딩 비교**: 생성된 텍스트 응답을 임베딩 벡터로 변환한 뒤, 미리 정의된 1~5점 각 단계의 기준 문장(Reference Anchor Statements)과 코사인 유사도를 계산한다.
3. **확률 분포(PMF) 환산**: 유사도 점수를 5점 리커트 척도 확률 분포로 변환한다.

## 3. 실증 결과 및 한계

- **검증 데이터**: Colgate-Palmolive 실제 개인 위생용품 설문 57건(실제 소비자 **9,300명** 응답)과 비교.
- **성능**: 별도 설문 파인튜닝 없이 인간 재검사 신뢰도(Test-Retest Reliability)의 **90% 수준**, 응답 분포 유사도(Kolmogorov-Smirnov) **0.85 이상** 달성. 소득·연령별 지출 민감도 패턴을 정교하게 재현(단, 배경 설정 제거 시 변별력 상실).
- **한계 및 실무 적용**: 온라인 리뷰 데이터가 희소한 낯선 도메인에서는 그럴듯한 환각을 생성할 수 있으며, 성별·지역별 미세 취향이나 실제 결제 시의 압박감은 대리하지 못한다. 따라서 인간 패널을 대체하기보다 **수십 개 초기 아이디어를 AI 패널로 1차 스크리닝·정제한 뒤, 선별된 후보만 실제 인간 조사에 투입**하는 워크플로 재편에 적합하다.

## 4. 참고 링크
- 논문: [arXiv:2510.08338](https://arxiv.org/abs/2510.08338)
- 오픈소스 패키지: [github.com/pymc-labs/semantic-similarity-rating](https://github.com/pymc-labs/semantic-similarity-rating)
- 관련 문서: [[wiki/Business/Trends/000_Trends-MOC.md]]
