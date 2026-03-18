| 항목 | 내용 |
|---|---|
| 문서 제목 | 음식점+리뷰(Restaurant+Review) 테크 스펙 |
| 문서 목적 | 음식점 조회(주변/상세) 및 리뷰 작성/조회/삭제 기능과, 리뷰 작성 이벤트 기반 알림 생성 정책의 요구사항·데이터 모델·API <br> 계약·처리 흐름을 정의하여 구현/리뷰/테스트 기준으로 활용한다. |
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.01.13 |
| 최종 수정일 | 2026.01.28 |
| 문서 버전 | v1.2 |

<br>

# 음식점+리뷰(Restaurant+Review) - BE 테크스펙

---

# **[1] 배경 (Background)**

## **[1-1] 프로젝트 목표 (Objective)**

사용자가 현재 위치 기반으로 음식점을 탐색하고, 음식점 상세에서 리뷰를 확인하며, 그룹/하위그룹 컨텍스트로 리뷰를 작성/삭제할 수 있는 핵심 탐색·콘텐츠 흐름을 제공한다.

- **핵심 결과 (Key Result) 1:** 음식점 목록(`GET /api/v1/restaurants`) 조회 p95 `TBD`ms 달성(위치 기반)
- **핵심 결과 (Key Result) 2:** 음식점 상세(`GET /api/v1/restaurants/{restaurantId}`) 조회 p95 `TBD`ms 달성
- **핵심 결과 (Key Result) 3:** 리뷰 작성/삭제 5xx 비율 `TBD`% 이하 + 409/403 급증 알람 운영
- **핵심 결과 (Key Result) 4:** (알림) 리뷰 작성 → 인앱 알림 생성 p95 `TBD`s 달성 + 누락/중복률 `TBD`% 이하

<br>

## **[1-2] 문제 정의 (Problem)**

- 위치 기반 목록은 PostGIS 거리 계산이 포함되어 인덱스/쿼리 패턴이 없으면 성능이 급격히 악화된다.
- 리뷰는 “작성 주체(회원) + 컨텍스트(그룹/하위그룹)” 권한 검증이 필수이며, 누락 시 데이터 무결성이 쉽게 깨진다.
- 이미지/키워드/AI 요약처럼 다중 조합 데이터가 포함되어, N+1/과도한 조인으로 상세 조회 비용이 커지기 쉽다.
- 리뷰가 그룹/하위그룹 활동 단위로 쓰이는 경우 “새 리뷰 알림”이 없으면 재방문/참여율이 떨어지고, 반대로 정책이 없으면 알림 스팸/중복이 발생한다.

<br>

## **[1-3] 가설 (Hypothesis)**

음식점 조회의 표준 쿼리(거리/페이징)와 리뷰 작성의 권한/정합성 규칙, 그리고 리뷰 이벤트 기반 알림 생성 규칙을 한 문서로 고정하면 구현·리뷰·테스트의 해석 차이를 줄이고 운영 안정성이 올라간다.

<br>

---

# **[2] 목표가 아닌 것 (Non-goals)**

**이번 작업에서 다루지 않는 내용:**

- 검색어 저장/최근 검색어(`search helper` 도메인)
- 찜 등록/삭제/목록(회원(Member) 도메인)
- AI 추천 생성 파이프라인/학습/배치(`ai_restaurant_*`의 “생성 로직” 자체)
- 채팅 실시간/채팅 알림 트리거(채팅 도메인)
- 알림 발송 파이프라인(FCM/Email/SMS) 상세 구현(알림 도메인에서 다룸)
- 관리자용 음식점 생성/운영 백오피스 UI

<br>

---

# **[3] 설계 및 기술 자료 (Architecture and Technical Documentation)**

- API Prefix: `/api/v1` (기본, 단 일부 API는 예외가 있을 수 있음 — `API 명세서` 기준)
- 인증: `Authorization: Bearer {accessToken}`
- 모듈 경계(권장)
  - `Restaurant` 모듈: 음식점 조회/관리(내부) + 음식점 읽기 모델(AI 요약/이미지/카테고리)
  - `Review` 모듈: 리뷰 작성/조회/삭제 + 음식점 리뷰 목록
  - `Review` → `Restaurant` 단방향 의존(존재/조회), 반대 방향 유스케이스 호출 금지
- 알림 연계(고도화 범위)
  - 트리거: 리뷰 작성 성공(201) 시 “리뷰 작성 알림” 생성
  - 저장: 수신자별 `notification` row 생성(인앱 알림 단일 진실)
  - 전송: PUSH는 알림 도메인 파이프라인에서 best-effort(토큰/선호도 기반)

## **[3-1] 의존성 관계 (Dependency Graph)**

- 핵심 의존성: `restaurant`/`review` RDB, PostGIS, Image Domain(image), Notification Domain(리뷰 알림), Member/Group(권한)
- 캐시/보조: Redis(목록 캐시/쿼리 캐시)

```mermaid
flowchart LR
  subgraph RestaurantReview["Restaurant+Review Domain"]
    Api["HTTP API"]
    RestaurantUC["Restaurant Use-cases"]
    ReviewUC["Review Use-cases"]
    Db[(DB: restaurant/review/image)]
  end

  Auth["Auth Domain"]
  Member["Member Domain"]
  Group["Group/Subgroup Domain"]
  Upload["Image Domain"]
  Notification["Notification Domain"]
  Cache[(Redis Cache)]

  Api --> RestaurantUC
  Api --> ReviewUC
  Api --> Auth
  RestaurantUC --> Db
  RestaurantUC --> Cache
  RestaurantUC --> Upload
  ReviewUC --> Db
  ReviewUC --> Member
  ReviewUC --> Group
  ReviewUC --> Notification

%% 레이어/역할 기반 색상
classDef layerClient fill:#E3F2FD,stroke:#1D4ED8,color:#0F172A,stroke-width:1.2px;
classDef layerApi fill:#ECFDF3,stroke:#16A34A,color:#0F172A,stroke-width:1.2px;
classDef layerService fill:#FFF7ED,stroke:#EA580C,color:#0F172A,stroke-width:1.2px;
classDef layerData fill:#FEF2F2,stroke:#DC2626,color:#0F172A,stroke-width:1.2px;
classDef layerExternal fill:#F8FAFC,stroke:#475569,color:#0F172A,stroke-width:1.2px;
classDef layerDecision fill:#FFF1F2,stroke:#E11D48,color:#0F172A,stroke-width:1.2px;
classDef layerCore fill:#F1F5F9,stroke:#334155,color:#0F172A,stroke-width:1.2px;
class Api,Auth layerApi;
class Cache,Db layerData;
class Group,Member,Notification,RestaurantUC,ReviewUC,Upload layerExternal;

%% 서브그래프 강조
style RestaurantReview fill:#EFF6FF,stroke:#2563EB,stroke-width:1px,color:#0F172A;

linkStyle default stroke:#64748B,stroke-width:1.1px;
```

## **[3-2] 위치 기반 조회 정책**

음식점 목록/상세에서 `distanceMeter`는 “어느 기준점(origin)”으로부터의 거리인지가 고정되어야 한다.

- **Origin(기준점) 우선순위**
  1) `groupId`가 주어지면 `group.location`을 기준점으로 사용(그룹 위치가 null이면 400)
     - `groupId` 기반 조회는 `Authorization` 필요 + `group_member.deleted_at is null`로 멤버십 검증
  2) 그 외에는 클라이언트가 제공한 `latitude/longitude`를 기준점으로 사용
- **거리 계산(권장)**
  - PostGIS `ST_DistanceSphere(restaurant.location, ST_MakePoint(:lng,:lat))`로 meter 반환
  - 반경 필터는 `ST_DWithin(restaurant.location::geography, :origin::geography, :radiusMeter)` 형태로 처리(정렬/스캔 비용 절감)
- **반경/페이지네이션 기본값(권장)**
  - `radiusMeter` 기본 3000m, 최대 20000m(정책 확정 가능)
  - 정렬: `distanceMeter asc`, tie-breaker `restaurant.id asc`
  - cursor: `(distanceMeter, restaurant.id)`를 담은 opaque cursor(거리 정렬에서 안정적인 keyset을 위해)

## **[3-3] 데이터베이스 스키마 (ERD)**

- ERD: [ERD Cloud](https://www.erdcloud.com/d/TXZ3CApePpKwEyacT)
- DDL: [ERD 테이블 정의서]([ERD]-테이블-정의서)

**주요 테이블 요약**

- `restaurant`: 음식점 기본 정보(위치 포함)
- `restaurant_address`: 주소 상세
- `food_category`, `restaurant_food_category`: 카테고리 사전 및 매핑
- `image`, `restaurant_image`: 이미지 메타 및 음식점 이미지 매핑(대표 `sort_order`)
- `menu_categories`, `menus`: 메뉴 카테고리/항목 정의 및 정렬 정보
- `restaurant_weekly_schedules`, `restaurant_schedule_overrides`: 정기/예외 영업 시간 정책
- `review`: 리뷰(작성자/그룹 컨텍스트 포함)
- `keyword`, `review_keyword`: 키워드 사전 및 리뷰-키워드 매핑
- `review_image`: 리뷰-이미지 매핑(대표 `sort_order`)
- (참고) `ai_restaurant_feature`, `ai_restaurant_recommendation`, `ai_restaurant_review_analysis`: AI 데이터(생성 로직은 본 범위 밖)

**관계 요약**

- `restaurant_address.restaurant_id -> restaurant.id` (N:1, 삭제정책 `RESTRICT(기본)`, 비고: 주소 상세)
- `restaurant_food_category.restaurant_id -> restaurant.id` (N:1, 삭제정책 `RESTRICT(기본)`, 비고: 음식점-카테고리)
- `restaurant_food_category.food_category_id -> food_category.id` (N:1, 삭제정책 `RESTRICT(기본)`, 비고: 카테고리)
- `restaurant_image.restaurant_id -> restaurant.id` (N:1, 삭제정책 `RESTRICT(기본)`, 비고: 음식점 이미지)
- `restaurant_image.image_id -> image.id` (N:1, 삭제정책 `RESTRICT(기본)`, 비고: 이미지 메타)
- `menu_categories.restaurant_id -> restaurant.id` (N:1, `RESTRICT`, 비고: 메뉴 그룹화)
- `menus.category_id -> menu_categories.id` (N:1, `RESTRICT`, 비고: 메뉴 카테고리 참조)
- `restaurant_weekly_schedules.restaurant_id -> restaurant.id` (N:1, `RESTRICT`, 비고: 정기 영업 시간)
- `restaurant_schedule_overrides.restaurant_id -> restaurant.id` (N:1, `RESTRICT`, 비고: 예외 스케줄)
- `review.restaurant_id -> restaurant.id` (N:1, 삭제정책 `RESTRICT(기본)`, 비고: 리뷰 대상)
- `review_keyword.review_id -> review.id` (N:1, 삭제정책 `RESTRICT(기본)`, 비고: 키워드 매핑)
- `review_keyword.keyword_id -> keyword.id` (N:1, 삭제정책 `RESTRICT(기본)`, 비고: 키워드 사전)
- `review_image.review_id -> review.id` (N:1, 삭제정책 `RESTRICT(기본)`, 비고: 리뷰 이미지)
- `review_image.image_id -> image.id` (N:1, 삭제정책 `RESTRICT(기본)`, 비고: 이미지 메타)

**ERD(Mermaid)**

```mermaid
erDiagram
  restaurant ||--o{ restaurant_address : "has"
  restaurant ||--o{ restaurant_image : "has"
  image ||--o{ restaurant_image : "mapped"
  restaurant ||--o{ restaurant_food_category : "mapped"
  food_category ||--o{ restaurant_food_category : "mapped"
  restaurant ||--o{ menu_categories : "grouped"
  menu_categories ||--o{ menus : "has"
  restaurant ||--o{ review : "has"
  restaurant ||--o{ restaurant_weekly_schedules : "maintains"
  restaurant ||--o{ restaurant_schedule_overrides : "overrides"
  review ||--o{ review_keyword : "mapped"
  keyword ||--o{ review_keyword : "mapped"
  review ||--o{ review_image : "mapped"
  image ||--o{ review_image : "mapped"
```

**테이블 정의서**

#### `restaurant`

| 컬럼 | 타입 | Nullable | 기본값 | 설명 | 제약/고려사항 |
|---|---|---|---|---|---|
| `id` | `BIGINT` | N | `SEQUENCE` | 식별자 | `PK_RESTAURANT` |
| `name` | `VARCHAR(100)` | N | - | 음식점 이름 | - |
| `address` | `VARCHAR(255)` | N | - | 주소(파생) | - |
| `location` | `geometry(Point, 4326)` | N | - | 좌표 | PostGIS(4326 WGS84) |
| `created_at` | `TIMESTAMP` | N | - | 생성 시각 | - |
| `updated_at` | `TIMESTAMP` | N | - | 수정 시각 | - |
| `deleted_at` | `TIMESTAMP` | Y | - | soft delete 시각 | - |

#### `restaurant_address`

| 컬럼 | 타입 | Nullable | 기본값 | 설명 | 제약/고려사항 |
|---|---|---|---|---|---|
| `id` | `BIGINT` | N | `SEQUENCE` | 식별자 | `PK_RESTAURANT_ADDRESS` |
| `restaurant_id` | `BIGINT` | N | - | 레스토랑 ID | FK(`restaurant.id`) |
| `sido` | `VARCHAR(20)` | Y | - | 시/도 | - |
| `sigungu` | `VARCHAR(30)` | Y | - | 시/군/구 | - |
| `eupmyeondong` | `VARCHAR(30)` | Y | - | 읍/면/동 | - |
| `postal_code` | `VARCHAR(16)` | Y | - | 우편번호 | - |
| `created_at` | `TIMESTAMP` | N | - | 생성 시각 | - |
| `updated_at` | `TIMESTAMP` | N | - | 수정 시각 | - |

#### `food_category`

| 컬럼 | 타입 | Nullable | 기본값 | 설명 | 제약/고려사항 |
|---|---|---|---|---|---|
| `id` | `BIGINT` | N | `SEQUENCE` | 카테고리 식별자 | `PK_FOOD_CATEGORY` |
| `name` | `VARCHAR(20)` | N | - | 카테고리명 | - |

#### `restaurant_food_category`

| 컬럼 | 타입 | Nullable | 기본값 | 설명 | 제약/고려사항 |
|---|---|---|---|---|---|
| `id` | `BIGINT` | N | `SEQUENCE` | 식별자 | `PK_RESTAURANT_FOOD_CATEGORY` |
| `restaurant_id` | `BIGINT` | N | - | 레스토랑 ID | FK(`restaurant.id`) |
| `food_category_id` | `BIGINT` | N | - | 카테고리 ID | FK(`food_category.id`) |

#### `image`

| 컬럼 | 타입 | Nullable | 기본값 | 설명 | 제약/고려사항 |
|---|---|---|---|---|---|
| `id` | `BIGINT` | N | `SEQUENCE` | 식별자 | `PK_IMAGE` |
| `file_name` | `VARCHAR(255)` | N | - | 파일명 | - |
| `file_size` | `BIGINT` | N | - | 파일 크기(bytes) | - |
| `file_type` | `VARCHAR(100)` | N | - | MIME Type | - |
| `storage_key` | `VARCHAR(500)` | N | - | S3 Object Key | - |
| `status` | `VARCHAR(20)` | N | `'PENDING'` | 상태 | enum `PENDING|ACTIVE|DELETED` |
| `created_at` | `TIMESTAMP` | N | `CURRENT_TIMESTAMP` | 생성 시각 | - |
| `deleted_at` | `TIMESTAMP` | Y | - | soft delete 시각 | - |

#### `restaurant_image`

| 컬럼 | 타입 | Nullable | 기본값 | 설명 | 제약/고려사항 |
|---|---|---|---|---|---|
| `id` | `BIGINT` | N | `SEQUENCE` | 식별자 | `PK_RESTAURANT_IMAGE` |
| `image_id` | `BIGINT` | N | - | 이미지 ID | FK(`image.id`) |
| `restaurant_id` | `BIGINT` | N | - | 레스토랑 ID | FK(`restaurant.id`) |
| `sort_order` | `INT` | N | `0` | 정렬 순서 | - |
| `created_at` | `TIMESTAMP` | N | `CURRENT_TIMESTAMP` | 생성 시각 | - |

#### `keyword`

| 컬럼 | 타입 | Nullable | 기본값 | 설명 | 제약/고려사항 |
|---|---|---|---|---|---|
| `id` | `BIGINT` | N | `SEQUENCE` | 식별자 | `PK_KEYWORD` |
| `name` | `VARCHAR(50)` | N | - | 키워드명 | - |
| `type` | `VARCHAR(20)` | N | - | 키워드 타입 | enum `VISIT_PURPOSE|COMPANION_TYPE|WAITING_EXPERIENCE|POSITIVE_ASPECT` |

#### `review`

| 컬럼 | 타입 | Nullable | 기본값 | 설명 | 제약/고려사항 |
|---|---|---|---|---|---|
| `id` | `BIGINT` | N | `SEQUENCE` | 식별자 | `PK_REVIEW` |
| `restaurant_id` | `BIGINT` | N | - | 레스토랑 ID | FK(`restaurant.id`) |
| `member_id` | `BIGINT` | N | - | 작성자(회원) ID | FK(`member.id`) |
| `group_id` | `BIGINT` | N | - | 그룹 ID | FK(`group.id`) |
| `subgroup_id` | `BIGINT` | Y | - | 하위그룹 ID | FK(`subgroup.id`) |
| `content` | `VARCHAR(1000)` | Y | - | 내용 | - |
| `is_recommended` | `BOOLEAN` | N | - | 추천 여부 | - |
| `created_at` | `TIMESTAMP` | N | - | 생성 시각 | - |
| `updated_at` | `TIMESTAMP` | N | - | 수정 시각 | - |
| `deleted_at` | `TIMESTAMP` | Y | - | soft delete 시각 | - |

#### `review_keyword`

| 컬럼 | 타입 | Nullable | 기본값 | 설명 | 제약/고려사항 |
|---|---|---|---|---|---|
| `id` | `BIGINT` | N | `SEQUENCE` | 식별자 | `PK_REVIEW_KEYWORD` |
| `review_id` | `BIGINT` | N | - | 리뷰 ID | FK(`review.id`) |
| `keyword_id` | `BIGINT` | N | - | 키워드 ID | FK(`keyword.id`) |

#### `review_image`

| 컬럼 | 타입 | Nullable | 기본값 | 설명 | 제약/고려사항 |
|---|---|---|---|---|---|
| `id` | `BIGINT` | N | `SEQUENCE` | 식별자 | `PK_REVIEW_IMAGE` |
| `image_id` | `BIGINT` | N | - | 이미지 ID | FK(`image.id`) |
| `review_id` | `BIGINT` | N | - | 리뷰 ID | FK(`review.id`) |
| `domain_id` | `BIGINT` | N | - | 도메인 ID | - |
| `sort_order` | `INT` | N | `0` | 정렬 순서 | - |
| `created_at` | `TIMESTAMP` | N | `CURRENT_TIMESTAMP` | 생성 시각 | - |

#### `menu_categories`

| 컬럼 | 타입 | Nullable | 기본값 | 설명 | 제약/고려사항 |
|---|---|---|---|---|---|
| `id` | `BIGINT` | N | `SEQUENCE` | 식별자 | `PK_MENU_CATEGORIES` |
| `restaurant_id` | `BIGINT` | N | - | 레스토랑 ID | FK(`restaurant.id`) |
| `name` | `VARCHAR(100)` | N | - | 카테고리명(메인, 음료 등) | 빈 문자열 불가 |
| `display_order` | `INT` | N | `0` | 노출 순서 | 정렬 우선순위 |
| `created_at` | `TIMESTAMP` | N | - | 생성 시각 | - |
| `updated_at` | `TIMESTAMP` | N | `CURRENT_TIMESTAMP` | 수정 시각 | - |

#### `menus`

| 컬럼 | 타입 | Nullable | 기본값 | 설명 | 제약/고려사항 |
|---|---|---|---|---|---|
| `id` | `BIGINT` | N | `SEQUENCE` | 식별자 | `PK_MENUS` |
| `category_id` | `BIGINT` | N | - | 카테고리 ID | FK(`menu_categories.id`) |
| `name` | `VARCHAR(150)` | N | - | 메뉴명 | 빈 문자열 불가 |
| `description` | `VARCHAR(500)` | Y | - | 메뉴 설명 | - |
| `price` | `INT` | N | - | 표시 가격(원 단위) | 음수 불가 |
| `image_url` | `VARCHAR(500)` | Y | - | 메뉴 이미지 URL | - |
| `is_recommended` | `BOOLEAN` | N | `FALSE` | 추천 메뉴 여부 | - |
| `display_order` | `INT` | N | `0` | 노출 순서 | UI 정렬 기준 |
| `created_at` | `TIMESTAMP` | N | - | 생성 시각 | - |
| `updated_at` | `TIMESTAMP` | N | `CURRENT_TIMESTAMP` | 수정 시각 | - |

> NOTE: `menus`는 `restaurant_id`를 직접 보관하지 않는다. 메뉴의 소속 음식점은 `menus.category_id -> menu_categories.restaurant_id`로 유도한다(정합성 우선).

#### `restaurant_weekly_schedules`

| 컬럼 | 타입 | Nullable | 기본값 | 설명 | 제약/고려사항 |
|---|---|---|---|---|---|
| `id` | `BIGINT` | N | `SEQUENCE` | 식별자 | `PK_RESTAURANT_WEEKLY_SCHEDULES` |
| `restaurant_id` | `BIGINT` | N | - | 레스토랑 ID | FK(`restaurant.id`) |
| `day_of_week` | `SMALLINT` | N | - | 요일 | 1=월 ~ 7=일 |
| `open_time` | `TIME` | Y | - | 오픈 시각 | NULL=휴무 |
| `close_time` | `TIME` | Y | - | 종료 시각 | NULL=휴무 |
| `is_closed` | `BOOLEAN` | N | - | 휴무 여부 | - |
| `effective_from` | `DATE` | Y | - | 정책 시작 | - |
| `effective_to` | `DATE` | Y | - | 정책 종료 | - |
| `created_at` | `TIMESTAMP` | N | - | 생성 시각 | - |
| `updated_at` | `TIMESTAMP` | N | `CURRENT_TIMESTAMP` | 수정 시각 | - |

#### `restaurant_schedule_overrides`

| 컬럼 | 타입 | Nullable | 기본값 | 설명 | 제약/고려사항 |
|---|---|---|---|---|---|
| `id` | `BIGINT` | N | `SEQUENCE` | 식별자 | `PK_RESTAURANT_SCHEDULE_OVERRIDES` |
| `restaurant_id` | `BIGINT` | N | - | 레스토랑 ID | FK(`restaurant.id`) |
| `date` | `DATE` | N | - | 대상 날짜 | - |
| `open_time` | `TIME` | Y | - | 오픈 시각 | NULL=휴무 |
| `close_time` | `TIME` | Y | - | 종료 시각 | NULL=휴무 |
| `is_closed` | `BOOLEAN` | N | - | 휴무 여부 | - |
| `reason` | `VARCHAR(255)` | Y | - | 예외 사유 | - |
| `created_at` | `TIMESTAMP` | N | - | 생성 시각 | - |
| `updated_at` | `TIMESTAMP` | N | - | 수정 시각 | - |

**주요 인덱스(권장)**

| 테이블 | 인덱스 명 | 컬럼 | 목적 |
|---|---|---|---|
| `restaurant` | `GIST_restaurant_location` | `location` | 반경 필터/거리 정렬 |
| `restaurant_image` | `IDX_restaurant_image_restaurant_sort` | `restaurant_id, sort_order` | 대표 이미지 선택 |
| `menu_categories` | `IDX_menu_categories_restaurant_display_order` | `restaurant_id, display_order` | 메뉴 카테고리 정렬 조회 |
| `menus` | `IDX_menus_category_display_order` | `category_id, display_order` | 카테고리 내 메뉴 정렬 조회 |
| `restaurant_schedule_overrides` | `UQ_restaurant_schedule_overrides_restaurant_date` | `restaurant_id, date` | 일자별 예외 스케줄 중복 방지/조회 |
| `restaurant_weekly_schedules` | `IDX_restaurant_weekly_schedules_restaurant_dow_effective` | `restaurant_id, day_of_week, effective_from, effective_to` | 요일/기간 기반 정기 스케줄 조회 |
| `review` | `IDX_review_restaurant_id_id` | `restaurant_id, id` | 음식점 리뷰 목록(커서) |
| `review_keyword` | `UQ_review_keyword_review_keyword` | `review_id, keyword_id` | 중복 매핑 방지 |

> NOTE: `updated_at`은 DB에서 자동 갱신되지 않을 수 있다. 업데이트 시점 기록은 애플리케이션에서 명시적으로 갱신(또는 DB 트리거 도입)한다.

## **[3-4] API 명세 (API Specifications)**

- **목차:**
  - [음식점 단건 조회 (GET /api/v1/restaurants/{restaurantId})](#음식점-단건-조회)
  - [음식점 목록 조회 (GET /api/v1/restaurants)](#음식점-목록-조회)
  - [음식점 리뷰 목록 조회 (GET /api/v1/restaurants/{restaurantId}/reviews)](#음식점-리뷰-목록-조회)
  - [음식점 작성(내부) (POST /api/v1/restaurants)](#음식점-작성내부)
  - [음식점 수정(내부) (PATCH /api/v1/restaurants/{restaurantId})](#음식점-수정내부)
  - [음식점 삭제(내부) (DELETE /api/v1/restaurants/{restaurantId})](#음식점-삭제내부)
  - [리뷰 작성 (POST /api/v1/restaurants/{restaurantId}/reviews)](#리뷰-작성)
  - [리뷰 단건 조회 (GET /api/v1/reviews/{reviewId})](#리뷰-단건-조회)
  - [리뷰 삭제 (DELETE /api/v1/reviews/{reviewId})](#리뷰-삭제)
  - [리뷰 작성 알림(이벤트)](#리뷰-작성-알림이벤트)

<br>

---

### **음식점 단건 조회**

- **API 명세:**
  - `GET /api/v1/restaurants/{restaurantId}`
  - API 문서 링크: [API 명세서(3-8)]([BE-‐-API]-API-명세서#user-content-api-8)
- **권한:**
  - `USER`
- **구현 상세:**
  - **요청**
    - **Path Params**
      - `restaurantId`: number 
    - **Query Params:**
      - `latitude`: number  - 위도(거리 계산용)
      - `longitude`: number  - 경도(거리 계산용)
      - `groupId`: number  - 그룹 기준 위치로 거리 계산(Authorization 필요)
    - **Headers:**
      - `Authorization`: string  - `Bearer {accessToken}`
  - **응답**
    - status: `200`
    - body 스키마(요약)
      - `data.id`: number
      - `data.name`: string
      - `data.address`: string
      - `data.location.latitude`: number
      - `data.location.longitude`: number
      - `data.distanceMeter`: number | null
      - `data.foodCategories[]`: array(string)
      - `data.businessHours[]`: array(object)
      - `data.images[]`: array(object)
      - `data.isFavorite`: boolean
      - `data.recommendStat`: object
      - `data.aiSummary`: string | null
      - `data.aiFeatures`: string | null
      - `data.createdAt`: string (ISO-8601)
      - `data.updatedAt`: string (ISO-8601)
    - 예시(JSON)
      ```json
      {
      "data": {
        "id": 10,
          "name": "판교 버거킹",
          "address": "경기 성남시 분당구 대왕판교로 660",
          "location": { "latitude": 37.395, "longitude": 127.11 },
          "distanceMeter": 870,
          "foodCategories": ["패스트푸드", "햄버거"],
          "businessHours": [{ "day": "MON", "open": "09:00", "close": "22:00" }],
          "images": [{ "id": "a3f1c9e0-7a9b...", "url": "https://cdn.xxx..." }],
          "isFavorite": true,
          "recommendStat": { "recommendedCount": 78, "notRecommendedCount": 12, "positiveRatio": 87 },
          "aiSummary": "가성비가 좋고....",
          "aiFeatures": "주변 음식점 대비...",
          "createdAt": "2025-12-01T10:15:00Z",
          "updatedAt": "2026-01-12T11:20:00Z"
        }
      }
      ```
  - **처리 로직(요약):**
    1. 인증(access token) 검증
    2. `restaurant` 조회(`deleted_at is null`)
    3.  거리 계산
       - `groupId`가 있으면 그룹 멤버십 확인 후 `group.location`을 origin으로 사용
       - `latitude/longitude`가 있으면 해당 좌표를 origin으로 사용
       - 둘 다 없으면 `distanceMeter=null`
    4. 주소/카테고리/이미지/AI 요약 조합
    5. 200 반환
    - `businessHours` 배열은 `restaurant_weekly_schedules`의 정기 스케줄을 기본값으로 하고, `restaurant_schedule_overrides`의 예외 이력을 우선 적용하여 향후 1~2주 이내의 영업 시간 정보를 계산한다.
- **트랜잭션 관리:** 없음(읽기)
- **동시성/멱등성(필요시):** 조회 API는 멱등
- **에러 코드(주요, API 명세서 기준):** `UNAUTHORIZED`(401), `RESTAURANT_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

### **음식점 목록 조회**

- **API 명세:**
  - `GET /api/v1/restaurants`
  - API 문서 링크: [API 명세서(3-9)]([BE-‐-API]-API-명세서#user-content-api-9)
- **권한:**
  - `PUBLIC` (Authorization header optional)
- **구현 상세:**
  - **요청**
    - **Query Params**
      - `latitude`: number (조건부 필수) - 위도(`groupId`가 없을 때 필수)
      - `longitude`: number (조건부 필수) - 경도(`groupId`가 없을 때 필수)
      - `groupId`: number  - 그룹 위치 기준으로 조회(Authorization 필요)
      - `radiusMeter`: number (기본값: 3000, 제약: 100~20000) - 검색 반경(m)
      - `cursor`: string  - 커서(opaque)
      - `size`: number (기본값: 10, 제약: 1~100)
      - `category`: string 
    - **Headers:**
      - `Authorization`: string  - `Bearer {accessToken}`
  - **응답**
    - status: `200`
    - body 스키마(요약)
      - `data[]`: array
        - `id`: number
        - `name`: string
        - `address`: string
        - `distanceMeter`: number
        - `foodCategories[]`: array(string)
        - `thumbnailImage.id`: string
        - `thumbnailImage.url`: string
      - `page.nextCursor`: string
      - `page.size`: number
      - `page.hasNext`: boolean
    - 예시(JSON)
      ```json
      {
        "data": [
          {
            "id": 10,
            "name": "판교 버거킹",
            "address": "경기 성남시 분당구",
            "distanceMeter": 870,
            "foodCategories": ["패스트푸드"],
            "thumbnailImage": { "id": "a3f1c9e0-7a9b...", "url": "https://cdn.xxx..." }
          }
        ],
        "page": { "nextCursor": "opaque...", "size": 10, "hasNext": true }
      }
      ```
  - **처리 로직(요약):**
    1. origin 결정
       - `groupId`가 있으면: 인증 필요 + 멤버십 확인 + `group.location`을 origin으로 사용(없으면 400)
       - 없으면: `latitude/longitude` 필수 + 좌표 범위 검증
    2. PostGIS 반경 필터 + 거리 정렬 기반 목록 조회
       - 필터: `ST_DWithin(..., radiusMeter)`
       - 정렬: `distance asc`, tie-breaker `restaurant.id asc`
       - 커서: `(lastDistanceMeter, lastRestaurantId)` 기반 keyset pagination(opaque)
    3. 썸네일 1장 + 카테고리 조합(배치 조회/N+1 방지)
    4. 200 반환(`data + page`)
- **트랜잭션 관리:** 없음(읽기)
- **동시성/멱등성(필요시):** 조회 API는 멱등
- **에러 코드(주요, API 명세서 기준):** `INTERNAL_SERVER_ERROR`(500)
  - **비고(권한):**
    - 좌표 기반 조회는 `PUBLIC`로 허용한다.
    - `groupId` 기반 조회는 인증이 필요하며(401), 그룹 멤버가 아니면 403으로 처리한다.

<br>

### **음식점 리뷰 목록 조회**

- **API 명세:**
  - `GET /api/v1/restaurants/{restaurantId}/reviews`
  - API 문서 링크: [API 명세서(3-10)]([BE-‐-API]-API-명세서#user-content-api-10)
- **권한:**
  - `PUBLIC` (Authorization header optional)
 - **명세 이슈(참고):** 성공 status를 `200`으로 통일해야 함(문서에 201은 오타).
- **구현 상세:**
  - **요청**
    - **Path Params**
      - `restaurantId`: number 
    - **Query Params:**
      - `cursor`: string  - 커서(opaque)
      - `size`: number (기본값: 10, 제약: 1~100)
  - **응답**
    - status: `200` (정상)
    - body 스키마(요약)
      - `data[]`: array
        - `id`: number
        - `author.nickname`: string
        - `contentPreview`: string
        - `isRecommended`: boolean
        - `keywords[]`: array(string)
        - `thumbnailImage.id`: string
        - `thumbnailImage.url`: string
        - `createdAt`: string (ISO-8601)
      - `page.nextCursor`: string
      - `page.size`: number
      - `page.hasNext`: boolean
    - 예시(JSON)
      ```json
      {
        "data": [
          {
            "id": 555,
            "author": { "nickname": "user123" },
            "contentPreview": "리뷰 내용 ...",
            "isRecommended": true,
            "keywords": ["가성비", "점심"],
            "thumbnailImage": { "id": "a3f1c9e0-7a9b...", "url": "https://cdn.xxx..." },
            "createdAt": "2026-01-12T13:10:00Z"
          }
        ],
        "page": { "nextCursor": "opaque...", "size": 10, "hasNext": true }
      }
      ```
  - **처리 로직(요약):**
    1. `restaurant` 존재 확인(`deleted_at is null`)
    2. `review` 커서 기반 조회(`restaurant_id`, `deleted_at is null`)
    3. 작성자/키워드/썸네일 조합(batch 조회)
    4. 반환(`data + page`)
- **트랜잭션 관리:** 없음(읽기)
- **동시성/멱등성(필요시):** 조회 API는 멱등
- **에러 코드(주요, API 명세서 기준):** `RESTAURANT_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

### **음식점 작성(내부)**

- **API 명세:**
  - `POST /api/v1/restaurants`
  - API 문서 링크: [API 명세서(3-11)]([BE-‐-API]-API-명세서#user-content-api-11)
- **권한:**
  - `USER` (내부 API이므로 `ADMIN` 전환 필요 여부는 Open Questions)
- **명세 이슈(참고):** request field 오탈자(`businissHoures`) 및 이미지 ID 타입(UUID string vs `image.id` BIGINT) 불일치.
- **구현 상세:**
  - **요청**
    - **Headers:**
      - `Authorization`: string  - `Bearer {accessToken}`
      - `Content-Type`: string  - `application/json; charset=utf-8`
    - **Request Body**
      - content-type: `application/json`
      - 스키마(필드 정의, API 명세서 기준)
        - `name`: string 
        - `address.text`: string 
        - `address.sido`: string 
        - `address.sigungu`: string 
        - `address.postalCode`: string 
        - `location.latitude`: number 
        - `location.longitude`: number 
        - `foodCategoryIds[]`: array(number) 
        - `imageIds[]`: array(string) 
        - `businessHours[]`: array(object) 
      - 예시(JSON)
        ```json
        {
          "name": "판교 버거킹",
          "address": {
            "text": "경기 성남시 분당구 대왕판교로 660",
            "sido": "경기",
            "sigungu": "성남시 분당구",
            "postalCode": "13524"
          },
          "location": { "latitude": 37.395, "longitude": 127.11 },
          "foodCategoryIds": [1, 3],
          "imageIds": ["a3f1c9e0-7a9b..."],
          "businessHours": [{ "day": "MON", "open": "09:00", "close": "22:00" }]
        }
        ```
  - **응답**
    - status: `200`
    - body 스키마(요약)
      - `data.id`: number
      - `data.createdAt`: string (ISO-8601)
    - 예시(JSON)
      ```json
      { "data": { "id": 987, "createdAt": "2026-01-10T15:10:30Z" } }
      ```
  - **처리 로직(요약):**
    1. 인증/권한 확인
    2. `restaurant`/`restaurant_address` 생성 + 카테고리/이미지 매핑 저장
    3. 200 반환
- **트랜잭션 관리:** `restaurant` + 연관 매핑 생성 단일 트랜잭션
- **동시성/멱등성(필요시):** 중복 생성 방지 정책(유니크/검증) 확정 필요(Open Questions)
- **에러 코드(주요, API 명세서 기준):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `FORBIDDEN`(403), `INTERNAL_SERVER_ERROR`(500)

<br>

### **음식점 수정(내부)**

- **API 명세:**
  - `PATCH /api/v1/restaurants/{restaurantId}`
  - API 문서 링크: [API 명세서(3-12)]([BE-‐-API]-API-명세서#user-content-api-12)
- **권한:**
  - `USER` (내부 API이므로 `ADMIN` 전환 필요 여부는 Open Questions)
- **구현 상세:**
  - **요청**
    - **Path Params**
      - `restaurantId`: number 
    - **Headers:**
      - `Authorization`: string  - `Bearer {accessToken}`
      - `Content-Type`: string  - `application/json; charset=utf-8`
    - **Request Body**
      - content-type: `application/json`
      - 스키마(필드 정의, API 명세서 기준)
        - `name`: string 
        - `address`: object 
        - `location`: object 
        - `foodCategoryIds[]`: array(number) 
        - `imageIds[]`: array(string) 
        - `businessHours[]`: array(object) 
  - **응답**
    - status: `200`
    - body 스키마(요약)
      - `data.id`: number
      - `data.createdAt`: string (ISO-8601)
      - `data.updatedAt`: string (ISO-8601)
    - 예시(JSON)
      ```json
      {
        "data": {
          "id": 987,
          "createdAt": "2026-01-10T15:10:30Z",
          "updatedAt": "2026-01-10T16:40:00Z"
        }
      }
      ```
  - **처리 로직(요약):**
    1. 인증/권한 확인
    2. `restaurant` 조회(`deleted_at is null`) 후 변경값 검증
    3. `restaurant` update + 매핑 갱신
    4. 200 반환
- **트랜잭션 관리:** `restaurant` update(+ 연관 매핑 갱신) 단일 트랜잭션
- **동시성/멱등성(필요시):** 동일 요청 반복은 멱등(마지막 값 유지)
- **에러 코드(주요, API 명세서 기준):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `FORBIDDEN`(403), `RESTAURANT_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

### **음식점 삭제(내부)**

- **API 명세:**
  - `DELETE /api/v1/restaurants/{restaurantId}`
  - API 문서 링크: [API 명세서(3-13)]([BE-‐-API]-API-명세서#user-content-api-13)
- **권한:**
  - `USER` (내부 API이므로 `ADMIN` 전환 필요 여부는 Open Questions)
- **구현 상세:**
  - **요청**
    - **Path Params**
      - `restaurantId`: number 
    - **Headers:**
      - `Authorization`: string  - `Bearer {accessToken}`
  - **응답**
    - status: `204`
    - body: 없음
  - **처리 로직(요약):**
    1. 인증/권한 확인
    2. soft delete: `deleted_at=now()`, `updated_at=now()`
    3. 204 반환
- **트랜잭션 관리:** `restaurant` update(soft delete) 단일 트랜잭션
- **동시성/멱등성(필요시):** 중복 삭제 요청은 204(멱등) vs 404 정책 확정(Open Questions)
- **에러 코드(주요, API 명세서 기준):** `UNAUTHORIZED`(401), `FORBIDDEN`(403), `RESTAURANT_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

### **리뷰 작성**

- **API 명세:**
  - `POST /api/v1/restaurants/{restaurantId}/reviews`
  - API 문서 링크: [API 명세서(3-14)]([BE-‐-API]-API-명세서#user-content-api-14)
- **권한:**
  - `USER`
- **구현 상세:**
  - **요청(요약):**
    - path: `restaurantId`
    - body: `groupId`, `subgroupId?`, `content?`, `isRecommended`, `keywordIds?`, `imageIds?`
  - **요청(상세, API 명세서 기준):**
    - **Path Params**
      - `restaurantId`: number 
    - **Request Body**
      - content-type: `application/json`
      - 스키마(필드 정의)
        - `restaurantId`: number  - path와 중복(명세 예시 기준)
        - `groupId`: number 
        - `subgroupId`: number 
        - `content`: string | null 
        - `isRecommended`: boolean 
        - `keywordIds[]`: array(number) 
        - `imageIds[]`: array(string) 
      - 예시(JSON)
        ```json
        {
          "restaurantId": 10,
          "groupId": 1,
          "subgroupId": 1,
          "content": "리뷰 내용 ...",
          "isRecommended": true,
          "keywordIds": [3, 7, 12],
          "imageIds": ["a3f1c9e0-7a9b...", "b92d77c4-12a2..."]
        }
        ```
  - **응답**
    - status: `201`
    - body 스키마(요약)
      - `data.id`: number
      - `data.createdAt`: string (ISO-8601)
    - 예시(JSON)
      ```json
      { "data": { "id": 987, "createdAt": "2026-01-10T15:10:30Z" } }
      ```
  - **처리 로직(고도화 포함):**
    1. 인증(access token) 검증
    2. `restaurant` 존재 확인(`deleted_at is null`)
    3. 리뷰 작성 권한 확인
       - `group_member`: `member_id=me and group_id=:groupId and deleted_at is null`
       - `subgroupId`가 있으면 `subgroup_member`: `member_id=me and subgroup_id=:subgroupId and deleted_at is null`
    4. 입력 검증(길이/배열 크기/ID 존재)
    5. `review` insert
    6.  `review_keyword` bulk insert
    7.  `review_image` bulk insert + `sort_order` 부여
    8. (알림 고도화) “리뷰 작성 알림” 생성
       - 조건: `subgroupId`가 존재하는 리뷰(그룹 활동 컨텍스트)만 기본 트리거(정책은 Open Questions)
       - 수신자: `subgroup_member.subgroup_id=:subgroupId and deleted_at is null`의 멤버 중 작성자 제외
       - 생성: 수신자별 `notification` row insert(알림 도메인 DB)
       - 타입: 기본 `NOTICE` (추후 `REVIEW` 타입 신설 여부는 Open Questions)
       - deepLink 예시: `/restaurants/{restaurantId}` 또는 `/restaurants/{restaurantId}?tab=reviews&reviewId={reviewId}`
       - PUSH 전송은 알림 도메인 파이프라인에서 `member_notification_preference`/`push_notification_target`를 기준으로 처리
    9. 201 반환(`data.id`, `createdAt`)
- **트랜잭션 관리:** `review` + 매핑 +  `notification` 생성까지 단일 트랜잭션(권장) 또는 “커밋 후 outbox”(알림 도메인)로 분리(Open Questions)
- **동시성/멱등성(필요시):** 중복 요청 방지(멱등키/event_key)는 Open Questions로 관리
- **에러 코드(주요, API 명세서 기준):** `INVALID_REQUEST`(400), `UNAUTHORIZED`(401), `RESTAURANT_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

### **리뷰 단건 조회**

- **API 명세:**
  - `GET /api/v1/reviews/{reviewId}`
  - API 문서 링크: [API 명세서(3-15)]([BE-‐-API]-API-명세서#user-content-api-15)
- **권한:**
  - `USER`
- **명세 이슈(참고):**
  - query에 latitude/longitude/cursor/size/category 등이 포함되어 있어, 실제 단건 조회 계약과 불일치 가능성이 있다.
  - 에러 코드에 `FAVORITE_ALREADY_EXISTS`(409) 등이 포함되어 있어 정리 필요(Open Questions).
- **구현 상세:**
  - **요청**
    - **Path Params**
      - `reviewId`: number 
    - **Query Params(API 명세서 기준):**
      - `latitude`: number (필수로 표기되어 있음)
      - `longitude`: number (필수로 표기되어 있음)
      - `cursor`: string 
      - `size`: number (기본값: 10, 제약: 1~100)
      - `category`: string 
  - **응답**
    - status: `200`
    - body 스키마(요약)
      - `data.id`: number
      - `data.restaurant.id`: number
      - `data.restaurant.name`: string
      - `data.author.id`: number
      - `data.author.nickname`: string
      - `data.content`: string | null
      - `data.isRecommended`: boolean
      - `data.keywords[]`: array(string)
      - `data.images[]`: array(object)
      - `data.createdAt`: string (ISO-8601)
      - `data.updatedAt`: string (ISO-8601)
    - 예시(JSON)
      ```json
      {
        "data": {
          "id": 555,
          "restaurant": { "id": 10, "name": "판교 버거킹" },
          "author": { "id": 3, "nickname": "user123" },
          "content": "리뷰 내용 ...",
          "isRecommended": true,
          "keywords": ["가성비", "점심식사", "회전율 빠름"],
          "images": [{ "id": "a3f1c9e0-7a9b...", "url": "https://cdn.xxx..." }],
          "createdAt": "2026-01-12T13:10:00Z",
          "updatedAt": "2026-01-12T13:10:00Z"
        }
      }
      ```
  - **처리 로직(요약):**
    1. 인증(access token) 검증
    2. `review` 조회(`deleted_at is null`)
    3. 음식점/작성자/키워드/이미지 조합
    4. 200 반환
- **트랜잭션 관리:** 없음(읽기)
- **동시성/멱등성(필요시):** 조회 API는 멱등
- **에러 코드(주요, API 명세서 기준):** `UNAUTHORIZED`(401), `RESTAURANT_NOT_FOUND`(404), `FAVORITE_ALREADY_EXISTS`(409), `INTERNAL_SERVER_ERROR`(500)

<br>

### **리뷰 삭제**

- **API 명세:**
  - `DELETE /api/v1/reviews/{reviewId}`
  - API 문서 링크: [API 명세서(3-16)]([BE-‐-API]-API-명세서#user-content-api-16)
- **권한:**
  - `USER`
- **구현 상세:**
  - **요청**
    - **Path Params**
      - `reviewId`: number 
    - **Headers:**
      - `Authorization`: string  - `Bearer {accessToken}`
  - **응답**
    - status: `204`
    - body: 없음
  - **처리 로직(요약):**
    1. 인증(access token) 검증
    2. `review` 조회(`deleted_at is null`)
    3. 작성자 본인 검증(`review.member_id == me`)
    4. soft delete: `deleted_at=now()`, `updated_at=now()`
    5. 204 반환
- **트랜잭션 관리:** `review` update(soft delete) 단일 트랜잭션
- **동시성/멱등성(필요시):** 중복 삭제 요청은 204(멱등) vs 404 정책 확정(Open Questions)
- **에러 코드(주요, API 명세서 기준):** `UNAUTHORIZED`(401), `RESTAURANT_NOT_FOUND`(404), `REVIEW_NOT_FOUND`(404), `INTERNAL_SERVER_ERROR`(500)

<br>

### **리뷰 작성 알림(이벤트)**

> 외부 Webhook이 아니라 내부 이벤트이며, “생성/조회/읽음/푸시 대상/선호도” API는 알림 도메인이 담당한다.

- **관련 API(조회/읽음/선호도/토큰):**
  - 알림 목록: [API 명세서(3-47)]([BE-‐-API]-API-명세서#user-content-api-47)
  - 개별 읽음: [API 명세서(3-48)]([BE-‐-API]-API-명세서#user-content-api-48)
  - 전체 읽음: [API 명세서(3-49)]([BE-‐-API]-API-명세서#user-content-api-49)
  - 미읽음 개수: [API 명세서(3-50)]([BE-‐-API]-API-명세서#user-content-api-50)
  - 선호도 조회/수정: [API 명세서(3-51)]([BE-‐-API]-API-명세서#user-content-api-51), [API 명세서(3-52)]([BE-‐-API]-API-명세서#user-content-api-52)
  - 푸시 토큰 등록: [API 명세서(3-53)]([BE-‐-API]-API-명세서#user-content-api-53)

<br>

## **[3-5] 도메인 에러 코드(공통 정의)**

| code | status | 의미(요약) | retryable | 비고 |
|---|---:|---|---|---|
| `INVALID_REQUEST` | 400 | validation 실패 | no | `errors[]` 포함 |
| `UNAUTHORIZED` | 401 | 인증 실패 | no | 공통 |
| `FORBIDDEN` | 403 | 권한 없음 | no | 공통 |
| `RESTAURANT_NOT_FOUND` | 404 | 음식점 없음/삭제됨 | no | soft delete 포함 |
| `REVIEW_NOT_FOUND` | 404 | 리뷰 없음/삭제됨 | no | soft delete 포함 |
| `INTERNAL_SERVER_ERROR` | 500 | 서버 오류 | yes | 관측/알람 |

<br>

## **[3-6] 기술 스택 (Technology Stack)**

- **Backend:** Spring Boot 3, JPA
- **Database:** PostgreSQL + PostGIS
- **Cache:** Redis (음식점 목록 캐시/쿼리 캐시)
- **Async/Queue:** Redis Streams (알림/집계 트리거 outbox 필요 시 도입)
- **Infrastructure:** AWS(S3, CloudFront)
- **외부 연동:** Image Domain(image), AI 서비스, Notification Domain(푸시)

<br>

---

# **[4] 이외 고려사항들 (Other Considerations)**

## **[4-1] 고려사항 체크리스트(성능/외부연동/정합성/보안)**

- **성능:**
  - 음식점 목록은 PostGIS 기반이므로 `GIST(location)` 인덱스를 전제로 한다.
  - 거리 정렬 목록은 반경 필터(`ST_DWithin`)를 먼저 적용하고, `distance asc + id asc` 정렬 + keyset cursor로 페이징한다.
  - 리뷰 목록/단건 조합은 “리뷰 N개 배치 조회 + 매핑 배치 조회” 패턴으로 고정한다(N+1 금지).
  - 리뷰 작성 알림은 수신자 수가 커질 수 있으므로 batch insert(또는 비동기 파이프라인)로 처리한다.
- **외부 연동(이미지/푸시):**
  - 이미지 URL은 Upload 도메인/CloudFront에 의존한다. `image.status=ACTIVE`만 노출할지 정책을 결정한다.
  - PUSH는 토큰 무효/만료가 필연 → 실패 관측/토큰 정리 정책은 알림 도메인에서 고정한다.
- **데이터 정합성:**
  - 리뷰 삭제는 soft delete이며, 목록/집계는 `deleted_at is null`을 항상 포함해야 한다.
  - 리뷰 작성 권한(그룹/하위그룹 멤버십) 검증을 “필수”로 고정한다.
  - 알림은 중복 생성이 쉬우므로 “event_key 기반 dedupe” 도입 여부를 결정한다(Open Questions).
- **보안:**
  - 내부 API(작성/수정/삭제)는 명세상 `USER`이나, 운영 관리자(`ADMIN`) 전환 여부를 확정해야 한다(Open Questions).
  - 입력 검증 실패는 `INVALID_REQUEST` + `errors[]`로 통일한다.

<br>

## **[4-2] 리스크 및 대응 (Risks & Mitigations)**

- **리스크:** 위치 기반 목록에서 거리 계산/정렬로 p95 악화  
  **제안:** `GIST(location)` + 반경 제한 + 커서/정렬 기준 고정  
  **관측:** p95/p99 + DB slow query -> **대응:** 인덱스/쿼리 개선 (Owner: `@Backend`, Due: `TBD`)

- **리스크:** 리뷰 권한 검증 누락으로 컨텍스트 불일치 데이터 생성  
  **제안:** `group_member/subgroup_member` 존재 검증을 작성 시 필수화  
  **관측:** 403 분포/권한 실패 로그 -> **대응:** 핫픽스(검증 강화) (Owner: `@Backend`, Due: `TBD`)

- **리스크:** 리뷰 작성 알림이 중복/누락될 수 있음(재시도/장애/동시성)  
  **제안:** `event_key` 기반 dedupe +  outbox 패턴 도입(알림 도메인)  
  **관측:** 동일 리뷰에 대한 알림 중복률/누락률 -> **대응:** 파이프라인 재처리/정리 스크립트 (Owner: `@Backend`, Due: `TBD`)

<br>

---

# **[5] 테스트 (Testing)**

- **이 도메인에서 테스트해야 하는 것**
  - 음식점 목록: 좌표 검증 + cursor/size 경계값 + 거리 정렬 성능(쿼리 플랜)
  - 음식점 리뷰 목록: 커서 기반 조회 + 작성자/키워드/이미지 조합(batch) + 빈 목록 처리
  - 리뷰 작성: 멤버십 권한(그룹/하위그룹) 검증 + 저장 + 매핑 저장
  - (알림) 리뷰 작성 성공 시 수신자별 `notification` 생성(작성자 제외) + 중복 방지(event_key 정책 확정 시)
  - 리뷰 삭제: 작성자 본인 검증 + soft delete + 목록에서 제외

<br>

---

# **[6] 함께 논의하고 싶은 내용 (Open Questions)**

1) 리뷰 작성 알림을 어떤 컨텍스트에 생성할까? (`subgroupId` 있는 리뷰만 vs `groupId`까지 확장) (Owner: @Backend+PM, Due: TBD)  
2) 리뷰 알림의 `notificationType`을 무엇으로 할까? (현 스키마: `CHAT|SYSTEM|NOTICE`) → `REVIEW` 타입 신설 필요 여부 (Owner: @Backend, Due: TBD)  
3) 알림 중복 방지: `event_key` 컬럼/유니크를 도입할까, 아니면 중복 허용(단순)으로 둘까? (Owner: @Backend, Due: TBD)  
4) 알림 생성/전송 트랜잭션 경계: 리뷰 트랜잭션 내 `notification`까지 저장 vs 커밋 후 outbox(알림 도메인) (Owner: @Backend, Due: TBD)  
5) 음식점 “내부 API”의 인증이 `USER`로 표기되어 있다. `ADMIN`으로 올릴까? (Owner: @Backend, Due: TBD)  
6) 이미지 ID 타입(UUID string vs BIGINT) 불일치 해결 방안 (Owner: @Backend, Due: TBD)  
7) 음식점 리뷰 목록의 성공 status가 201로 표기되어 있다. 200으로 수정할까? (Owner: @Backend, Due: TBD)

<br>

---

# **[7] 용어 정의 (Glossary)**

- **Geo Query:** PostGIS 기반 반경 검색/거리 정렬 쿼리.
- **Context(컨텍스트):** 리뷰가 속한 그룹/하위그룹 단위 범위(`group_id`, `subgroup_id?`).
- **Soft Delete:** `deleted_at`이 null이 아닌 row는 조회에서 제외.
- **Review Created Notification:** 리뷰 작성 성공 시 수신자에게 생성되는 인앱 알림(PUSH 전송).

<br>

---

# **[8] 변경이력**

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.01.13 | Backend Team | 문서 초안 작성 | - |
| v1.1 | 2026.01.15 | Backend Team | `API 명세서` 기준으로 API 링크/권한 정리 + 리뷰 작성 알림 생성 정책(고도화) 추가 | - |
