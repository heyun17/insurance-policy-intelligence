# 데이터 모델 초안

- 상태: 개념 모델
- 저장소 후보: PostgreSQL
- 원칙: 보험사, 상품, 판매기간, 약관 문서, 문서 버전을 서로 다른 개념으로 관리한다.

## 1. 모델링 원칙

1. 상품명만으로 상품을 식별하지 않는다. 보험사 내부 상품코드와 출처 식별자를 함께 사용한다.
2. 동일 상품의 판매기간 변경과 약관 문서 개정을 구분한다.
3. 하나의 상품 버전에 여러 약관 문서(주계약 및 특약)가 연결될 수 있다.
4. 동일한 약관 파일이 여러 상품/판매기간에서 참조될 수 있으므로 파일 객체와 문서 관계를 분리한다.
5. 모든 추출 텍스트와 청크는 원본 페이지로 역추적할 수 있어야 한다.
6. 날짜·상품코드 등 원천 데이터가 불완전할 수 있으므로 원천값과 정규화값을 함께 보존한다.

## 2. 핵심 엔터티

### insurers
보험회사 마스터. 프로젝트 초기 후보는 개인보험을 취급하는 생명보험사 22개와 손해보험사 17개다. SGI서울보증은 Housing Guarantee 도메인으로 분리하므로 이 테이블에 중복 등록하지 않는다.

| 필드 | 설명 |
|---|---|
| insurer_id | 내부 PK |
| legal_name | 법인명 |
| display_name | 표시명 |
| insurer_type | LIFE / NON_LIFE |
| business_status | ACTIVE / SUSPENDED / EXITED 등 |
| official_homepage_url | 공식 홈페이지 |
| effective_from / effective_to | 회사 정보 유효기간 |

재보험사는 대상에서 제외한다. 외국계 보험사의 국내 지점 등 법적 형태는 공식 인허가 자료를 기준으로 별도 분류한다.

### guarantee_providers
HUG, HF, SGI 등 보증기관 마스터. 보험회사와 법적 성격이 다르므로 insurers와 분리한다.

| 필드 | 설명 |
|---|---|
| provider_id | 내부 PK |
| provider_type | PUBLIC_HOUSING_GUARANTEE / PUBLIC_HOUSING_FINANCE / PRIVATE_GUARANTEE_INSURER |
| legal_name | 기관 또는 법인명 |
| display_name | 표시명 |
| official_homepage_url | 공식 홈페이지 |
| status | ACTIVE / INACTIVE 등 |

### guarantee_products
전세보증 등 보증상품의 논리적 식별자.

| 필드 | 설명 |
|---|---|
| guarantee_product_id | 내부 PK |
| provider_id | 보증기관 FK |
| product_name | 상품명 |
| guarantee_type | 보증 유형 |
| effective_from / effective_to | 상품 기준 유효기간 |

### guarantee_documents
보증규정, 상품설명서, 업무방법, 보증료 기준, 신청·이행 절차 등 보증 도메인 문서.

| 필드 | 설명 |
|---|---|
| guarantee_document_id | 내부 PK |
| provider_id | 보증기관 FK |
| guarantee_product_id | 관련 보증상품 FK(선택) |
| document_type | REGULATION / PRODUCT_GUIDE / FEE_STANDARD / CLAIM_PROCESS / NOTICE |
| document_title | 문서명 |
| source_url | 공식 원문 URL |
| effective_from / effective_to | 문서 유효기간 |
| version_hash | 문서 버전 식별자 |

### source_endpoints
보험사별 공식 공시 출처 및 수집 설정.

| 필드 | 설명 |
|---|---|
| source_id | 내부 PK |
| insurer_id | 보험사 FK |
| source_type | PRODUCT_DISCLOSURE / POLICY_DOCUMENT / NOTICE |
| source_url | 공식 URL |
| collection_mode | API / HTTP / CHANGE_MONITOR / MANUAL |
| access_status | AVAILABLE / RESTRICTED / ERROR / UNKNOWN |
| terms_review_status | 이용조건 검토 상태 |
| check_interval | 점검 주기 |
| last_checked_at | 마지막 점검 시각 |

### collection_runs
수집 실행 이력.

| 필드 | 설명 |
|---|---|
| run_id | 실행 PK |
| source_id | 출처 FK |
| started_at / finished_at | 실행 시간 |
| status | SUCCESS / PARTIAL / FAILED |
| items_discovered | 발견 항목 수 |
| items_downloaded | 다운로드 수 |
| error_code / error_message | 오류 정보 |

### products
보험상품의 논리적 식별자.

| 필드 | 설명 |
|---|---|
| product_id | 내부 PK |
| insurer_id | 보험사 FK |
| source_product_code | 원천 상품코드 |
| product_name | 상품명 |
| product_category | 정규화 상품 분류 |
| product_type_raw | 원천 상품 유형 |
| first_seen_at | 최초 발견 시각 |

상품코드가 없거나 변경되는 경우를 대비해 원천 URL, 상품명, 보험사, 판매기간을 이용한 매칭 이력 테이블을 둔다.

### product_terms
상품의 판매/공시 적용 버전.

| 필드 | 설명 |
|---|---|
| product_term_id | PK |
| product_id | 상품 FK |
| sales_start_date | 판매 시작일 |
| sales_end_date | 판매 종료일 |
| source_effective_date | 공시상 적용일 |
| source_product_identifier | 원천 식별자 |
| status | ON_SALE / DISCONTINUED / UNKNOWN |

판매기간은 약관 개정일과 같은 개념이 아니다.

### policy_documents
논리적인 약관 문서.

| 필드 | 설명 |
|---|---|
| policy_document_id | PK |
| insurer_id | 보험사 FK |
| document_title | 문서명 |
| document_type | MAIN_POLICY / RIDER / SUMMARY / OTHER |
| source_document_id | 원천 문서 식별자 |
| canonical_source_url | 공식 원문 URL |

### document_versions
실제 확보한 문서 버전 및 파일 객체.

| 필드 | 설명 |
|---|---|
| document_version_id | PK |
| policy_document_id | 논리 문서 FK |
| product_term_id | 연결된 상품 판매 버전(확정 가능한 경우) |
| source_revision_date | 원천 개정일 |
| collected_at | 확보 시각 |
| source_url | 다운로드 원문 URL |
| object_storage_key | 원본 저장 위치 |
| sha256 | 파일 해시 |
| page_count | 페이지 수 |
| file_status | VALID / CORRUPT / ENCRYPTED / REVIEW |
| acquisition_method | AUTO / MANUAL |

동일한 SHA-256 파일은 물리 파일 저장을 중복하지 않을 수 있지만, 문서별 출처 및 연결 관계는 보존한다.

### collection_events
변경 감지 이벤트.

| 필드 | 설명 |
|---|---|
| event_id | PK |
| source_id | 출처 FK |
| product_id | 관련 상품(알려진 경우) |
| event_type | 신규/개정 의심/판매 종료/출처 변경 등 |
| detected_at | 감지 시각 |
| evidence | 변경 근거(JSON) |
| status | NEW / NOTIFIED / RESOLVED / FALSE_POSITIVE |

### processing_jobs
문서 처리 단계별 상태.

| 필드 | 설명 |
|---|---|
| job_id | PK |
| document_version_id | 문서 버전 FK |
| stage | VALIDATE / METADATA / PARSE / STRUCTURE / INDEX / EVALUATE |
| status | PENDING / RUNNING / SUCCEEDED / FAILED |
| attempt_count | 시도 횟수 |
| processor_version | 처리 코드/모델 버전 |
| artifact_key | 산출물 저장 위치 |
| error_detail | 실패 정보 |

### policy_sections
구조화된 약관 조항.

| 필드 | 설명 |
|---|---|
| section_id | PK |
| document_version_id | 문서 버전 FK |
| parent_section_id | 상위 조항 FK |
| section_type | CHAPTER / ARTICLE / CLAUSE / RIDER / TABLE / APPENDIX |
| section_number | 조항 번호 |
| heading | 제목 |
| text | 추출 텍스트 |
| page_start / page_end | 원문 페이지 |
| extraction_confidence | 추출 신뢰도 |

### rag_chunks
검색용 청크 메타데이터.

| 필드 | 설명 |
|---|---|
| chunk_id | PK |
| section_id | 조항 FK |
| document_version_id | 문서 버전 FK |
| chunk_index | 문서 내 순서 |
| content | 청크 텍스트 |
| page_start / page_end | 원문 페이지 |
| embedding_model | 임베딩 모델 식별자 |
| index_version | 인덱스 버전 |

벡터 자체는 OpenSearch에 저장할 수 있으며 PostgreSQL에는 검색 결과를 원문으로 연결하는 메타데이터를 보관한다.

### evaluation_cases / evaluation_runs
검색·답변 평가 질문, 정답 근거, 모델·인덱스별 평가 결과를 관리한다.

## 3. 관계 요약

```text
insurers
  ├── source_endpoints
  │     ├── collection_runs
  │     └── collection_events
  │
  └── products
        └── product_terms
              └── document_versions
                    └── policy_documents
                    └── processing_jobs
                    └── policy_sections
                          └── rag_chunks
```

실제 FK 관계에서는 document_versions가 policy_documents와 product_terms를 참조한다. 한 문서가 여러 상품 버전에 연결되는 사례가 확인되면 별도 연결 테이블로 확장한다.

## 4. 구현 전 검증할 사항

- 보험사별 상품코드의 안정성과 유일성
- 주계약/특약이 별도 PDF인지 하나의 PDF인지
- 상품 판매기간과 약관 적용일의 관계
- 하나의 약관이 여러 상품에 공통 적용되는 사례
- 상품명 변경 및 상품코드 재사용 사례
- 과거 약관 보존 기간과 공개 범위
- 원천 데이터의 날짜·식별자 누락 처리


## 5. 도메인 경계

Insurance와 Guarantee는 공통 수집 실행·파일 저장·처리 이력 인프라를 재사용할 수 있지만, 제공기관·상품 엔터티와 문서 유형은 분리한다.

- Insurance: insurers → products → product_terms → policy_documents → document_versions
- Guarantee: guarantee_providers → guarantee_products → guarantee_documents

보증 문서도 공통 파일 저장소 및 처리 이력과 연결할 수 있다. 단, 보증규정의 조항 구조를 보험약관 조항과 동일하다고 가정하지 않는다.
