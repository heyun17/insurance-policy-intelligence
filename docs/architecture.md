# 시스템 아키텍처

- 상태: 초안
- 범위: 국내 개인보험 및 전세보증, 개인 보험계약 분석
- 목적: 보험사별 수집 방식의 차이를 격리하고, 문서 처리와 RAG 영역을 독립적으로 운영

## 1. 아키텍처 원칙

1. 보험사별 수집 어댑터와 공통 처리 파이프라인을 분리한다.
2. 수집 방식은 자동 다운로드, 변경 감지 후 수동 확보 등 보험사별로 다를 수 있다.
3. 수동 다운로드는 수집의 마지막 수단일 뿐, 등록 이후 검증·분류·파싱·인덱싱은 자동화한다.
4. 원본 문서와 파생 데이터를 분리하고 원본은 불변으로 보관한다.
5. 각 단계는 독립 실행·재시작이 가능해야 한다.
6. Airflow는 작업 의존성과 실행을 조정하며, 실제 업무 로직은 독립 Python 모듈/API로 둔다.
7. 웹사이트 접근 정책, 이용약관, 저작권 및 접근통제를 준수한다.

## 2. 논리 아키텍처

```text
                   Insurance Company Websites
                              |
                    Insurer Source Adapters
                              |
              +---------------+----------------+
              |                                |
       Automated Collection             Change Monitoring
              |                                |
       Download / Fetch                 Change Event
              |                                |
              |                         Notification
              |                                |
              |                       Human downloads from
              |                       official source page
              |                                |
              |                         Intake Directory
              +---------------+----------------+
                              |
                       Document Intake
                              |
                    Validation & Deduplication
                              |
                     Immutable Raw Storage
                              |
                   Metadata Resolution/Linking
                              |
                    PDF Parsing / OCR Routing
                              |
                    Policy Structure Extraction
                              |
                    Chunking & Embedding
                              |
                  PostgreSQL + OpenSearch
                              |
                      Retrieval Evaluation
                              |
                         FastAPI / RAG
                              |
                       User-facing Search
```

## 3. 계층별 책임

### 3.1 Source Registry

보험사와 공시실 출처를 관리한다.

- 보험사 식별자, 법인명, 표시명, 생명/손해 구분
- 공식 홈페이지 및 상품공시실 URL
- 출처별 수집 방식과 점검 주기
- 접근 상태 및 마지막 성공 시각
- 적용 중인 이용조건·접근 제약 메모

보험사 목록은 고정 배열로 코드에 박지 않고 데이터로 관리한다. 회사명 변경, 합병, 영업 상태 변경을 이력으로 남긴다.

### 3.2 Insurer Adapters

보험사별로 다른 HTML, 검색 방식, 파일 링크 규칙을 공통 인터페이스로 감싼다.

초기 인터페이스 후보:
- `check_source()`
- `discover_products()`
- `discover_documents()`
- `download_document()`
- `detect_changes()`

어댑터가 제공하지 못하는 기능은 명시적으로 `unsupported`를 반환한다. 접근통제 우회 로직을 구현하지 않는다.

### 3.3 Change Detection & Notification

변경 감지는 단순 홈페이지 전체 해시가 아니라 의미 있는 공시 데이터에 적용한다.

가능한 신호:
- 상품 목록 및 상품 상세의 구조화된 내용
- 공시 게시물 식별자·등록일
- 약관 문서 링크 및 파일명
- HTTP ETag / Last-Modified (서버가 제공하는 경우)
- 다운로드된 문서의 SHA-256

변경 이벤트는 신규 상품, 신규 약관, 개정 의심, 판매 종료, 출처 구조 변경, 수집 오류로 분류한다. 단순 페이지 디자인 변경은 약관 개정으로 오인하지 않도록 한다.

### 3.4 Document Intake

자동 수집 파일과 사람이 공식 홈페이지에서 다운로드한 파일을 동일한 등록 절차로 받는다.

수동 파일은 감시 폴더 또는 업로드 UI/API로 등록한다. 파일명만으로 상품을 확정하지 않고, 보험사·상품·판매기간·문서유형 매칭 결과를 검증한다. 매칭이 불확실하면 검토 대기 상태로 둔다.

### 3.5 Processing

문서 처리는 단계별 산출물을 저장한다.

- 파일 무결성 및 PDF 여부 검증
- 메타데이터 추출 및 기존 상품과 연결
- 페이지별 텍스트·표·이미지 추출
- OCR 필요 여부 판정
- 조항·특약·별표 구조화
- 청킹 및 임베딩

파서나 모델을 변경해도 원본에서 다시 처리할 수 있도록 처리 버전과 도구 버전을 기록한다.

### 3.6 Storage

- PostgreSQL: 보험사, 출처, 상품, 판매 버전, 문서 버전, 수집 및 처리 이력
- Object Storage: 원본 PDF, 파싱 산출물, OCR 결과, 평가 리포트
- OpenSearch: 키워드/벡터 검색 인덱스
- 비밀정보: 환경변수 또는 Secret Manager. 저장소에 커밋하지 않는다.

### 3.7 Orchestration

Apache Airflow 채택을 확정한다. 공개 문서 파이프라인에서 다음을 담당한다.
- 정기 출처 점검
- 변경 이벤트 후 수집 작업 실행
- 문서 처리 단계 의존성 관리
- 재시도 및 실패 알림
- 백필 및 재처리 실행

Airflow DAG 안에 크롤링·파싱·임베딩의 핵심 로직을 직접 누적하지 않는다. 모듈/API를 호출하고 실행 상태를 기록한다.

## 4. 장애 격리

| 장애 | 영향 범위 | 대응 |
|---|---|---|
| 특정 보험사 사이트 구조 변경 | 해당 어댑터 | 어댑터 수정, 다른 보험사 수집은 계속 |
| PDF 다운로드 실패 | 해당 문서 | 재시도 또는 변경 알림 후 수동 확보 |
| PDF 손상/암호화 | 해당 문서 | 격리 및 검토 |
| OCR 실패 | 해당 문서/페이지 | 대체 파서 또는 검토 큐 |
| 임베딩 실패 | 해당 문서/배치 | 파싱 산출물부터 재시작 |
| OpenSearch 장애 | 검색 서비스 | 인덱싱 대기열 유지 후 재처리 |

## 5. 배포 아키텍처

초기에는 Docker Compose 기반 개발환경으로 시작한다. 클라우드 배포 시 API, 워커, Airflow, PostgreSQL, OpenSearch, 오브젝트 스토리지의 자원 요구량과 비용을 측정한 뒤 AWS 구성요소를 결정한다.

Kubernetes는 필수 구성으로 미리 넣지 않는다. 실제 확장·격리 요구가 확인될 때 도입 여부를 결정한다.

## 6. 미확정 사항

- 이벤트 전달 방식(초기 DB 기반 작업 큐 또는 메시지 브로커)
- 원본·파생 파일의 최종 스토리지 구성
- PDF 파서 및 OCR 조합
- 임베딩 모델과 벡터 검색 설정
- 알림 채널
- 클라우드 배포 토폴로지

## 7. 개인 보험계약 분석 경로

브라우저에서 PDF.js로 암호화된 증권/가입설계서를 열고 필요한 필드만 추출한다. 사용자 확인 후 허용된 계약 정보만 FastAPI로 전송한다. 원본 PDF, 비밀번호 및 불필요한 식별정보는 서버에 전달하지 않는다. 공개 약관 버전 매칭 → RAG 검색 → 검증된 규칙 기반 계산 → 근거 표시 순으로 처리한다. 개인 요청은 Airflow 및 공용 문서 저장소와 분리한다. 상세: [개인 보험계약 분석](personal-policy-analysis.md).
