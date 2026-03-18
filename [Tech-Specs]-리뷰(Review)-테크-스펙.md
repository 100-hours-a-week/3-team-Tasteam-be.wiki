## 문서 메타 정보

| 항목 | 내용 |
| --- | --- |
| 문서 제목 | 리뷰(Review) 도메인 테크 스펙 |
| 문서 목적 | 리뷰 도메인의 요구사항·정책·데이터 모델·AI 연계·API 계약을 정의하여 구현·리뷰·테스트의 기준 문서로 활용한다. |
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.01.16 |
| 최종 수정일 | 2026.01.17 |
| 문서 버전 | **v1.2** |

---

## [1] 배경 (Background)

### [1-1] 프로젝트 목표 (Objective)

### 기능적 목표 (Functional Objectives)

- **음식점에 대한 사용자 리뷰 작성 및 조회 제공**
    - 리뷰는 음식점에 종속된 사용자 생성 데이터이다.
    - 리뷰 조회는 **비회원(PUBLIC)** 에게도 허용된다.
- **그룹 단위 맥락을 포함한 리뷰 데이터 관리**
    - 모든 리뷰는 반드시 **groupId**를 가진다.
    - 서브그룹(subgroup)은 선택적 맥락으로, 그룹 단위 조회가 가능해야 한다.
- **음식점 상세 화면을 위한 리뷰 조회 구조 확보**
    - 음식점 상세 조회 시 리뷰는 **Read-only 조합 데이터**로 결합된다.
    - 리뷰 데이터는 조회 시점 기준 스냅샷으로 제공된다.
- **리뷰 기반 AI 분석 및 추천 파이프라인 연계**
    - 리뷰 데이터는 음식점 단위 AI 요약 및 경향성 분석의 입력 데이터로 활용된다.
    - AI 분석은 비동기/배치 방식으로 수행되며, 결과는 조회 가능해야 한다.

---

### 비기능적 목표 (Non-Functional Objectives)

- **KR-1 (성능)**
    - 음식점 리뷰 목록 조회 API
        
        `GET /api/v1/restaurants/{restaurantId}/reviews`
        
        p95 응답 시간은 TBD ms 이하를 유지한다.
        
- **KR-2 (안정성)**
    - 리뷰 조회/작성 API의 5xx 에러 비율을 TBD% 이하로 유지한다.
    - AI 분석 지연/실패가 리뷰 생성·조회 API에 전파되지 않도록 격리한다.
- **KR-3 (운영 가시성)**
    - 리뷰 생성/삭제/조회 API의 4xx 에러 분포를 지속적으로 관측한다.
    - 리뷰 AI 분석 실패·지연 건수를 별도 지표로 수집한다.

> ※ 성능 및 안정성 임계값(TBD)은 운영 환경과 부하 테스트 결과를 기준으로 확정한다.
> 

---

## [1-2] 문제 정의 (Problem)

- **리뷰 데이터의 관계 복잡성**
    - 리뷰는 음식점, 사용자, 그룹, 서브그룹과 동시에 연관된다.
    - 명확한 규칙 없이 구현할 경우 조회/권한 로직이 분산될 위험이 있다.
- **조회 중심 도메인과의 결합 문제**
    - 리뷰는 음식점 상세 화면의 핵심 구성 요소로,
        
        조회 성능과 정합성에 직접적인 영향을 미친다.
        
- **상태·권한 기반 접근 제어의 필요성**
    - 삭제된 리뷰, 삭제된 음식점의 리뷰는
        
        사용자 조회와 내부 분석 조회에서 다르게 취급되어야 한다.
        
- **AI 분석 연계 시점의 불명확성**
    - 리뷰 수 증가에 따라 AI 분석을 언제, 어떻게 트리거할지
        
        도메인 차원의 기준이 필요하다.
        

---

## [1-3] 가설 (Hypothesis)

- 리뷰를 **음식점에 종속된 독립적인 쓰기 도메인**으로 정의하고,
    
    조회 시에는 **Read-only 조합 데이터**로 취급하면
    
    음식점 도메인의 조회 책임과 리뷰 도메인의 변경을 분리할 수 있다.
    
- 리뷰 접근 권한을
    
    **조회(PUBLIC) / 삭제(AUTHOR, ADMIN)** 로 고정하고
    
    리뷰 수정은 허용하지 않으면,
    
    상태 관리 및 접근 제어 로직을 단순화할 수 있다.
    
- 리뷰 AI 분석을
    
    **시간 단위 배치 → 리뷰 N개 트리거 이벤트**로 점진적으로 확장하면,
    
    초기 구현 복잡도를 낮추면서도 확장 가능성을 확보할 수 있다.
    
- 음식점·사용자·그룹 삭제 시 리뷰 처리 정책을 명시하면,
    
    데이터 보존성과 사용자 노출 정책을 동시에 만족할 수 있다.
    

---

## [2] 목표가 아닌 것 (Non-goals)

- 리뷰 수정 기능 (삭제 후 재작성만 허용)
- 리뷰 AI 분석 **로직 자체**
- 리뷰 신고/차단(BLOCKED/HIDDEN) 정책
- 리뷰 추천/비추천 집계 로직
- 이미지 업로드(S3, presigned URL) 처리
- 리뷰 데이터의 물리 삭제(hard delete)

---

## [3] 설계 및 기술 자료 (Architecture and Technical Documentation)

### [3-1] 리뷰 도메인 모델 개요

**도메인 책임 범위**

- 리뷰의 생성·조회·삭제
- 리뷰 내용, 추천 여부, 키워드, 이미지 메타데이터 관리
- 그룹/서브그룹 맥락 유지
- 리뷰 기반 AI 분석 연계 이벤트 발행 및 결과 조회

**조회 특성**

- 리뷰 도메인은 음식점 상세 화면에서 반복 호출되는 **Read-heavy 도메인**이다.
- 리뷰 작성은 상대적으로 빈도가 낮다.

**도메인 간 의존성**

- Restaurant 도메인은 핵심 기준(Fact) 도메인으로, 음식점의 식별·상태·조회 규약을 책임진다.
- Review 도메인은 Restaurant를 읽기 전용으로 참조하며, 반드시 하나의 Restaurant에 종속된다.
- 음식점 찜(Favorite) 도메인은 Member 또는 SubGroup 맥락에서 Restaurant를 참조 대상으로 사용한다.
- Restaurant 도메인은 Review나 Favorite의 생성·삭제·상태 변경에 관여하지 않는다.
- Group / SubGroup / Member는 음식점을 소유하지 않으며, 리뷰·찜을 통해서만 간접적으로 연결된다.

```mermaid
flowchart LR
    Review -->|belongs to| Restaurant
    Member -->|favorites| Restaurant
    Member -->|writes| Review

    SubGroup -->|belongs to| Group
    SubGroup -->|favorites| Restaurant

%% 레이어/역할 기반 색상
classDef layerClient fill:#E3F2FD,stroke:#1D4ED8,color:#0F172A,stroke-width:1.2px;
classDef layerApi fill:#ECFDF3,stroke:#16A34A,color:#0F172A,stroke-width:1.2px;
classDef layerService fill:#FFF7ED,stroke:#EA580C,color:#0F172A,stroke-width:1.2px;
classDef layerData fill:#FEF2F2,stroke:#DC2626,color:#0F172A,stroke-width:1.2px;
classDef layerExternal fill:#F8FAFC,stroke:#475569,color:#0F172A,stroke-width:1.2px;
classDef layerDecision fill:#FFF1F2,stroke:#E11D48,color:#0F172A,stroke-width:1.2px;
classDef layerCore fill:#F1F5F9,stroke:#334155,color:#0F172A,stroke-width:1.2px;
class Member,SubGroup layerClient;
class Group,Review layerService;
class Restaurant layerExternal;

linkStyle default stroke:#64748B,stroke-width:1.1px;
```

**외부 모듈 간 의존성**

- 리뷰 도메인은 외부 시스템과의 결합을 최소화하기 위해 이벤트 기반 비동기 연계를 기본 원칙으로 한다.

```mermaid
flowchart LR
    subgraph Domains["Core Domains"]
        Restaurant[Restaurant Domain]
        Review[Review Domain]
    end

    subgraph Async["Async Infrastructure"]
        MQ[Message Queue]
        Batch[Batch / Scheduler]
    end

    subgraph External["External Systems"]
        AI[AI Analysis Server]
    end

    %% Event publishing
    Review -->|ReviewCreatedEvent| MQ

    %% Async consumption
    MQ --> AI

    %% Result updates
    AI -->|리뷰 분석 업데이트| Restaurant

    %% Batch jobs
    Batch --> AI

%% 레이어/역할 기반 색상
classDef layerClient fill:#E3F2FD,stroke:#1D4ED8,color:#0F172A,stroke-width:1.2px;
classDef layerApi fill:#ECFDF3,stroke:#16A34A,color:#0F172A,stroke-width:1.2px;
classDef layerService fill:#FFF7ED,stroke:#EA580C,color:#0F172A,stroke-width:1.2px;
classDef layerData fill:#FEF2F2,stroke:#DC2626,color:#0F172A,stroke-width:1.2px;
classDef layerExternal fill:#F8FAFC,stroke:#475569,color:#0F172A,stroke-width:1.2px;
classDef layerDecision fill:#FFF1F2,stroke:#E11D48,color:#0F172A,stroke-width:1.2px;
classDef layerCore fill:#F1F5F9,stroke:#334155,color:#0F172A,stroke-width:1.2px;
class Review layerClient;
class AI,Batch layerService;
class MQ layerData;
class Restaurant layerExternal;

%% 서브그래프 강조
style Domains fill:#EFF6FF,stroke:#2563EB,stroke-width:1px,color:#0F172A;
style Async fill:#F0FDF4,stroke:#16A34A,stroke-width:1px,color:#0F172A;
style External fill:#FFF7ED,stroke:#EA580C,stroke-width:1px,color:#0F172A;

linkStyle default stroke:#64748B,stroke-width:1.1px;
```

---

### [3-2] 리뷰 상태 모델

| 상태 | 설명 |
| --- | --- |
| ACTIVE | 정상적으로 노출되는 리뷰 |
| DELETED | 작성자 또는 관리자에 의해 삭제된 리뷰 |
- DELETED 리뷰는 사용자 조회 대상에서 제외된다.
- 내부 분석/통계 목적 조회는 가능하다.

---

### [3-3] 리뷰 접근 제어 및 정책

### [3-3-1] 리뷰 조회

- **PUBLIC (비회원 포함)** 조회 가능
- 조회 조건
    - 리뷰 상태: ACTIVE
    - 음식점 상태: ACTIVE
- 음식점 삭제 시
    - 사용자 API: 리뷰 조회 불가
    - 내부 분석 API: 조회 가능

---

### [3-3-2] 리뷰 삭제

- 삭제 권한
    - 리뷰 작성자 (AUTHOR)
    - 관리자 (ADMIN)
- 삭제 방식
    - `deleted_at` 기반 소프트 삭제
    - 멱등 처리

---

### [3-3-3] 리뷰 수정

- 리뷰 수정은 **허용하지 않는다.**
- 수정이 필요한 경우 삭제 후 재작성한다.

---

### [3-4] 그룹 / 서브그룹 관계 정책

- 모든 리뷰는 **groupId 필수**
- `subgroupId`는 선택 (NULL 허용)

### 조회 정책

- 그룹 단위 조회
    - 해당 그룹의 모든 리뷰 (서브그룹 포함)
- 서브그룹 단위 조회
    - 해당 서브그룹 리뷰만 조회

---

### [3-5] 연관 엔티티 삭제 시 리뷰 처리 정책

| 삭제 대상 | 리뷰 처리 |
| --- | --- |
| 음식점 | 사용자 조회 제외, 내부 분석 조회 유지 |
| 사용자 | 리뷰 소프트 삭제 |
| 그룹 | 그룹 소속 리뷰 소프트 삭제 |
| 서브그룹 | 리뷰 유지, `subgroupId = NULL` |

---

### [3-6] 리뷰 AI 분석 연계 설계

### [3-6-1] 단계별 전략

- **1단계 (초기)**
    - 시간 단위 배치 작업으로
        
        음식점 단위 리뷰 요약/경향성 분석 수행
        
- **2단계 (확장)**
    - 리뷰 N개 생성 시
        
        `ReviewCreatedEvent` 기반 분석 트리거
        

---

### [3-6-2] 리뷰 도메인의 책임

- 리뷰 생성 시 이벤트 발행
- AI 분석 결과 저장 및 조회 반영
- AI 분석 실패가 리뷰 생성/조회에 영향 주지 않도록 격리

---

### [3-7] 데이터베이스 스키마(ERD)

```mermaid
erDiagram
    Review ||--o{ ReviewImage : has
    Review ||--o{ ReviewKeyword : mapped_by
    ReviewKeyword }o--|| Keyword : refers_to
```

---

### [3-8] 테이블 정의서

### [3-7-6] **review**

테이블 정의

- [ERD]-테이블-정의서#review

역할

- 음식점에 대해 **그룹/하위 그룹 맥락에서 작성되는 사용자 리뷰의 핵심 엔티티**
- 리뷰 본문, 추천 여부, 소속 관계(음식점·그룹·하위그룹)를 관리한다.

핵심 구현 전제

- 모든 리뷰는 반드시 하나의 `restaurant`와 하나의 `group`에 종속된다.
- `subgroup_id`는 선택적이며, 그룹 단위 리뷰는 `NULL`을 허용한다.
- 사용자 조회 시에는 항상 `deleted_at IS NULL` 조건을 적용한다.
- 삭제된 음식점의 리뷰는 **사용자에게 노출되지 않지만**, 내부 분석용 조회는 가능하다.
- 리뷰 수정은 허용하지 않으며, 삭제만 가능하다.

삭제 정책

- `deleted_at` 기반 **Soft Delete**
- 리뷰 삭제 시:
    - 사용자 조회 대상에서 즉시 제외된다.
    - 키워드/이미지 매핑 데이터는 연쇄적으로 정리된다(하위 테이블 정책 참조).

조회 규칙

- 음식점 상세 화면:
    - `restaurant_id` 기준 최신순(`created_at DESC`) 조회
- 그룹/하위 그룹 맥락 조회:
    - `group_id` 또는 `subgroup_id` 기준 최신순 조회
- 모든 조회 쿼리는 **Partial Index 사용을 전제**로 한다.

인덱스 사용 규칙

- 다음 Partial Index를 반드시 활용한다.
    - `(restaurant_id, created_at DESC) WHERE deleted_at IS NULL`
    - `(group_id, created_at DESC) WHERE deleted_at IS NULL`
    - `(subgroup_id, created_at DESC) WHERE deleted_at IS NULL`
- 인덱스 조건과 불일치하는 쿼리는 허용하지 않는다.

설계 근거

- 내용 없는 키워드 중심 리뷰를 허용하기 위해 `content`는 NULL 가능
- 리뷰는 항상 그룹 맥락을 가지므로 `group_id`는 필수
- 하위 그룹 참여가 선택적인 서비스 특성을 반영해 `subgroup_id`는 NULL 허용
- Soft Delete를 통해 사용자 노출과 내부 분석 요구를 분리한다.

---

### [3-7-7] **review_keyword**

테이블 정의

- [ERD]-테이블-정의서#review_keyword

역할

- 리뷰와 키워드 간의 **다대다(M:N) 관계를 표현하는 매핑 테이블**
- 리뷰에 선택된 키워드 집합을 관리한다.

핵심 구현 전제

- 하나의 리뷰에는 동일한 키워드를 **중복 매핑할 수 없다**.
- 이 테이블은 **순수 매핑 테이블**이며, 독립적인 상태를 가지지 않는다.
- 리뷰 삭제 시 매핑 데이터는 함께 제거된다.

삭제 정책

- `review` 삭제 시 **연쇄 물리 삭제**
- 별도의 Soft Delete 정책은 적용하지 않는다.

조회 규칙

- 리뷰 상세 조회 시:
    - `review_id` 기준 키워드 목록 조회
- 키워드 기반 분석 시:
    - `keyword_id` 기준 리뷰 집계 가능

인덱스 사용 규칙

- 다음 복합 UNIQUE 인덱스를 사용한다.
    - `UNIQUE (review_id, keyword_id)`
- 중복 키워드 매핑 시 DB 레벨에서 차단한다.

설계 근거

- 키워드를 독립 엔티티로 관리하여:
    - 키워드 기반 검색
    - 리뷰 성향 분석
    - 추천 및 통계 기능 확장에 유리한 구조 확보

---

### [3-7-8] **keyword**

테이블 정의

- [ERD]-테이블-정의서#keyword

역할

- 리뷰에서 선택 가능한 **정형 키워드 사전(Master Data)** 관리
- 키워드 유형(type)과 명칭(name)을 정의한다.

핵심 구현 전제

- 키워드는 운영자가 관리하는 **정적 기준 데이터**다.
- 사용자 생성/수정은 허용하지 않는다.
- 키워드는 삭제하지 않고 **영구 존속**을 원칙으로 한다.

삭제 정책

- 물리 삭제 없음
- 정책 변경 시에는 비활성 처리 또는 신규 키워드 추가로 대응한다.

조회 규칙

- 전체 키워드 목록 조회
- `type` 기준 키워드 그룹 조회 (UI 선택형 키워드 구성)

인덱스 사용 규칙

- 다음 복합 UNIQUE 인덱스를 사용한다.
    - `UNIQUE (type, name)`
- 동일 type 내 중복 키워드 명은 허용하지 않는다.

설계 근거

- 키워드 재사용 빈도가 높고, 분석/추천에서 핵심 지표로 활용됨
- 독립 엔티티로 관리하여 통계 및 AI 분석 확장에 유리

---

### [3-7-9] **review_image**

테이블 정의

- [ERD]-테이블-정의서#review_image

역할

- 리뷰에 첨부된 **이미지 리소스 관리 테이블**
- 리뷰 본문과 분리된 이미지 메타데이터를 관리한다.

핵심 구현 전제

- 모든 이미지는 반드시 하나의 `review`에 종속된다.
- 이미지 데이터는 조회 전용으로 취급한다.
- 사용자 조회 시 리뷰 삭제 상태에 따라 함께 노출 여부가 결정된다.

삭제 정책

- 리뷰 삭제 시 **연쇄 물리 삭제**
- 개별 이미지 단위 Soft Delete는 제공하지 않는다.

조회 규칙

- 리뷰 상세 조회 시:
    - `review_id` 기준 이미지 목록 조회
- 정렬 기준은 기본적으로 생성 순서(`created_at ASC`)를 따른다.

인덱스 사용 규칙

- `INDEX (review_id)` 사용
- 리뷰 상세 조회 성능을 보장하기 위한 필수 인덱스다.

설계 근거

- 이미지 정렬, 대표 이미지 여부, 메타 정보 확장을 고려해 별도 테이블로 분리
- 리뷰 본문과 이미지 라이프사이클을 분리하여 관리 복잡도 감소

---

### [3-9] API 명세 (API Specifications – Review Domain)

### [3-9-1] 리뷰 작성

`POST /api/v1/restaurants/{restaurantId}/reviews`

- **권한**
    - USER
- **요청/응답 및 에러 코드**
    - [14. 리뷰 작성 API 명세]([BE-‐-API]-API-명세서#api-14)
- 처리 로직
    1. `restaurantId`의 유효성과 존재 여부를 검증한다.
    2. 음식점이 사용자 조회 대상이 아닌 경우(삭제된 음식점)는 작성 요청을 거부한다.
    3. 요청 본문의 필수 필드(`groupId` 등)를 검증한다.
    4. 그룹 및 (선택적) 하위 그룹의 유효성을 검증한다.
    5. 리뷰 엔티티를 생성한다.
    6. 리뷰 키워드 및 이미지 매핑 정보를 저장한다.
    7. 리뷰 생성 이벤트(`ReviewCreatedEvent`)를 발행한다.
- 트랜잭션 범위
    - 단일 트랜잭션
    - 리뷰 본문 및 연관 데이터(키워드/이미지)는 **원자적으로 생성**된다.
- 멱등성
    - 멱등하지 않음
    - 동일 요청이 반복될 경우 **서로 다른 리뷰가 생성**된다.
    - 동시 요청 시 각 요청은 독립적인 리뷰로 처리된다.

---

### [3-9-2] 리뷰 단건 조회

`GET /api/v1/reviews/{reviewId}`

- **권한**
    - PUBLIC
- **요청/응답 및 에러 코드**
    - [15. 리뷰 단건 조회 API 명세]([BE-‐-API]-API-명세서#api-15)
- **처리 로직**
    1. `reviewId`의 유효성을 검증한다.
    2. 리뷰의 존재 여부 및 삭제 상태를 확인한다.
    3. 리뷰가 속한 음식점이 사용자 노출 대상인지 확인한다.
    4. 리뷰 본문, 작성자, 키워드, 이미지 정보를 읽기 전용으로 결합한다.
    5. 조회 시점 기준 스냅샷 DTO를 구성하여 반환한다.
- **트랜잭션 범위**
    - 없음 (Read-only)
- **멱등성**
    - Read API로서 멱등
    - 리뷰 생성/삭제와 동시 발생 시 **조회 시점 기준 결과**를 반환한다.

---

### [3-9-3] 리뷰 삭제

`DELETE /api/v1/reviews/{reviewId}`

- **권한**
    - AUTHOR
    - ADMIN
- **요청/응답 및 에러 코드**
    - [16. 리뷰 삭제 API 명세]([BE-‐-API]-API-명세서#api-16)
- **처리 로직**
    1. `reviewId`의 유효성을 검증한다.
    2. 리뷰의 존재 여부 및 삭제 상태를 확인한다.
    3. 요청자가 리뷰 작성자 또는 관리자인지 권한을 검증한다.
    4. 리뷰를 소프트 삭제 처리한다.
- **트랜잭션 범위**
    - 단일 트랜잭션
- **멱등성**
    - 멱등
    - 이미 삭제된 리뷰에 대한 재요청도 동일하게 처리된다.

---

## [4] 이외 고려사항들 (Other Considerations)

### [4-1] 데이터 저장 방식 및 확장성 고려

### 리뷰 데이터의 저장소 분리 가능성 (RDB → NoSQL)

- 리뷰 도메인은 **Read-heavy + Append 중심**의 특성을 가진다.
- 다음 조건이 충족될 경우, **MongoDB 등 문서형 저장소로의 분리 또는 이중 저장**을 검토한다.
    - 리뷰 수가 음식점당 수천~수만 건으로 증가
    - 키워드/이미지/미디어 등 중첩 구조 조회가 빈번
    - AI 분석 파이프라인에서 대량 스캔이 주 사용 패턴이 되는 경우

---

### [4-2] 리뷰 신고 / 차단 / 커뮤니티 정책 대응

- 현재 문서 범위에서는 리뷰 상태를 `ACTIVE / DELETED`로 한정한다.
- 향후 커뮤니티 정책 도입 시 다음 상태 확장을 고려한다.
    - `BLOCKED`: 정책 위반으로 사용자에게 노출되지 않음
    - `HIDDEN`: 운영자 검토 대기 상태
- 커뮤니티 정책 위반 콘텐츠(이미지/텍스트)는:
    - 리뷰 본문은 유지
    - 사용자 조회 경로에서만 차단
    - 내부 분석 및 감사 로그에는 유지

---

### [4-3] 사용자/그룹/서브그룹 삭제 시 리뷰 데이터 정책

- 사용자가 탈퇴하더라도 리뷰 데이터는 기본적으로 **익명화 후 유지**한다.
    - member_id는 유지하되, 사용자 정보는 별도 테이블에서 분리 관리
- 그룹 또는 서브그룹이 삭제된 경우:
    - 리뷰 데이터는 즉시 물리 삭제하지 않는다.
    - 그룹 맥락은 유지하되, 사용자 조회 경로에서는 제외한다.
- 해당 리뷰 데이터는:
    - AI 분석 및 내부 통계에는 **계속 활용 가능**
    - 외부 사용자 노출은 정책적으로 통제

---

## [5] 테스트 (Testing)

- 리뷰 생성 / 삭제 기본 시나리오
- 동일 사용자, 동일 음식점, 동일 그룹 내 다중 리뷰 작성 허용 검증
- 그룹/서브그룹 기준 리뷰 조회 범위 검증
- 삭제된 리뷰의 사용자 조회 차단 검증

---

## [6] 함께 논의하고 싶은 내용 (Open Questions)

- 리뷰 AI 분석을 배치가 아닌 **실시간 이벤트 기반 처리로 전환할 기준 트래픽/지표**
- 리뷰 상태 모델(`BLOCKED / HIDDEN`) 도입 시점과 운영 정책
- 리뷰 데이터를 AI 분석 전용 저장소로 **이중 적재**할 필요성
    - 사용자 트랜잭션 테이블과 분석 워크로드 간의 락·캐시·IO 경쟁 방지
    - 반정규화 및 스키마 변경 유연성 확보
- 내부 분석 전용 리뷰 조회 API를 사용자 API와 분리할 필요성
- 리뷰 데이터 장기 보관 정책 (TTL, 아카이빙, Cold Storage)

---

## [7] 용어 정의 (Glossary)

- **Review**
    
    음식점에 대해 사용자가 특정 그룹 맥락에서 작성한 평가 데이터
    
- **Soft Delete**
    
    데이터를 물리적으로 삭제하지 않고 상태를 통해 조회 여부를 제어하는 방식
    
- **AI 분석 파이프라인**
    
    리뷰 데이터를 입력으로 받아 요약, 경향성, 추천 신호를 생성하는 비동기 처리 흐름
    

## [8] 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 |
| --- | --- | --- | --- |
| v1.0 | 2026.01.16 | Backend Team | 최초 작성 |