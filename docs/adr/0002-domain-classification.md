# ADR-0002: Financial Protection 도메인 분류

- 상태: 채택
- 결정일: 2026-12-12

## 배경

기존 분류안은 생명보험, 손해보험, 전세보증을 같은 단계에 배치했다. 생명보험과 손해보험은 보험업의 하위 업종인 반면, 전세보증은 별도 보증상품 영역이므로 분류 기준이 일관되지 않았다.

SGI서울보증만 보험회사 목록에 두고 HUG·HF를 제외하면 전세보증 시장을 균형 있게 다루기도 어렵다.

## 결정

최상위 제품 영역을 Financial Protection으로 정의하고 하위에 Insurance와 Guarantee를 둔다.

```text
Financial Protection
├── Insurance
│   ├── Life Insurance
│   └── Non-Life Insurance
└── Guarantee
    └── Housing Guarantee
        ├── HUG
        ├── HF
        └── SGI
```

Insurance의 손해보험 범위는 개인이 가입할 수 있는 상품을 취급하는 회사로 한정한다. 기업보험 전용 회사와 재보험 전업사는 초기 범위에서 제외한다.

Housing Guarantee에는 HUG의 전세보증금반환보증, HF의 전세지킴보증, SGI의 전세금보장신용보험을 포함한다.

## 데이터 관리 결정

- 생명·손해보험사는 `insurers`에서 관리한다.
- HUG·HF·SGI는 `guarantee_providers`에서 관리한다.
- SGI는 법적으로 보험회사이지만 이 프로젝트에서는 Housing Guarantee 도메인 제공기관으로만 등록해 중복을 피한다.
- 보험약관과 보증규정·보증상품 문서는 서로 다른 문서 유형 및 처리 규칙을 갖는다.

## 초기 후보 규모

- 생명보험사: 22개
- 개인보험 취급 손해보험사: 17개
- 전세보증 제공기관: 3개
- 합계: 보험회사 39개 + 보증기관 3개

이 숫자는 프로젝트 초기 후보 목록이며 전체 인허가 모집단의 확정 통계가 아니다.

## 결과

- 보험회사와 보증기관을 별도 마스터 테이블로 관리한다.
- 서비스 메뉴와 검색 필터는 Insurance / Guarantee로 구분한다.
- 향후 다른 개인 보증상품을 추가해도 Insurance 데이터 모델을 오염시키지 않는다.
