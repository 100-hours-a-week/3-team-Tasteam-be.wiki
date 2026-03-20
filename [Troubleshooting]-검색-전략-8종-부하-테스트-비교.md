# 검색 전략 8종 부하 테스트 비교 분석

> 작성일: 2026-03-20
> 환경: 로컬 Docker (tasteam-api:local, postgis/postgis:17-3.4, redis:7)
> 테스트 도구: k6 v1.5.0
> 조건: 50 RPS, 2분, ramping-arrival-rate (Caffeine 캐시 동일 조건)

---

## 1. 테스트 환경

### 인프라
| 항목 | 값 |
|---|---|
| API | tasteam-api:local (Docker, port 8081) |
| DB | postgis/postgis:17-3.4 (Docker, port 5432) |
| Redis | redis:7 (Docker, port 6379) |
| 캐시 | Caffeine 인메모리 캐시 (TTL 5분, 첫 페이지 캐시) |

### k6 설정
| 항목 | 값 |
|---|---|
| 실행기 | ramping-arrival-rate |
| 목표 RPS | 50 |
| 테스트 시간 | 2분 |
| 임계값 | p(95) < 2,000ms, 실패율 < 5% |
| preAllocatedVUs | 100 |
| maxVUs | 200 |
| 검색 조합 수 | 491,520 (384 키워드 × 320 위치 × 4 반경) |

### 주의 사항 — Caffeine 캐시 효과
검색 첫 페이지 결과는 Caffeine으로 5분간 캐시된다. 동일 키워드·위치 조합이 반복되면
캐시 히트 시 응답 시간이 ~2ms 수준으로 떨어져 avg/p50을 낮추는 효과가 있다.
모든 전략이 동일 조건에서 테스트됐으므로 **상대 비교는 유효**하지만,
캐시가 없는 콜드 스타트 상황의 절대 수치는 이 결과보다 훨씬 높다.

---

## 2. 전략별 결과 요약

| 순위 | 전략 | avg | p50 | p95 | max | 실패율 | dropped | 판정 |
|---|---|---|---|---|---|---|---|---|
| 1 | **MV_SINGLE_PASS** | 12ms | 7ms | 23ms | 986ms | 0% | 0 | ✅ 통과 |
| 2 | **READ_MODEL_TWO_STEP** | 24ms | 14ms | 68ms | 950ms | 0% | 0 | ✅ 통과 |
| 3 | **HYBRID_SPLIT_CANDIDATES** | 26ms | 11ms | 73ms | 1.86s | 0% | 0 | ✅ 통과 |
| 4 | **FTS_MV_RANKED** | 26ms | 9ms | 102ms | 1.07s | 0% | 0 | ✅ 통과 |
| 5 | **GEO_FIRST_HYBRID** | 28ms | 11ms | 82ms | 2.5s | 0% | 0 | ✅ 통과 |
| 6 | **ONE_STEP** | 93ms | 54ms | 342ms | 2.42s | 0% | 0 | ✅ 통과 |
| 7 | **JOIN_AGGREGATE** | 519ms | 80ms | 2,500ms | 13.4s | 4.5% | 112 | ❌ 임계값 초과 |
| 8 | **TWO_STEP** | 3,530ms | 1,210ms | 11,670ms | 21.6s | 39% | 1,641 | ❌ 임계값 초과 |

---

## 3. 전략별 구조 개요

각 전략이 어떤 방식으로 쿼리를 구성하는지 먼저 파악해야 결과를 해석할 수 있다.

| 전략 | 조회 테이블 | 쿼리 단계 | 카테고리 처리 | 핵심 특징 |
|---|---|---|---|---|
| ONE_STEP | restaurant | 1단계 | EXISTS 서브쿼리 | QueryDSL, 단순 구조 |
| TWO_STEP | restaurant | 2단계 | EXISTS 서브쿼리 | QueryDSL, ID 먼저 수집 |
| JOIN_AGGREGATE | restaurant + food_category | 1단계 | LEFT JOIN 2개 + GROUP BY | QueryDSL, JOIN 집계 |
| HYBRID_SPLIT_CANDIDATES | restaurant | CTE 다단계 | EXISTS | Native SQL, 텍스트·지리 분리 후 INTERSECT |
| GEO_FIRST_HYBRID | restaurant | CTE 2단계 | EXISTS | Native SQL, 지리 우선 필터 |
| READ_MODEL_TWO_STEP | restaurant_search_mv | CTE 2단계 | 배열 `@>` 연산자 | Native SQL, MV 기반, JOIN 없음 |
| MV_SINGLE_PASS | restaurant_search_mv | CTE 1단계 | 배열 `@>` 연산자 | Native SQL, MV 단일 패스 |
| FTS_MV_RANKED | restaurant_search_mv | CTE 1단계 | 배열 `@>` 연산자 | Native SQL, MV + ts_rank_cd |

---

## 4. 분석: 왜 이런 결과가 나왔는가

### 4-1. TWO_STEP — 39% 실패, avg 3.5s (최하위)

**결과**: 50 RPS에서 사실상 붕괴. 1,641개 dropped iterations, 실패율 39%.

**원인 분석**

**① 2단계 쿼리 × HikariPool 이중 점유**

TWO_STEP은 1개 요청당 DB 쿼리를 2번 실행한다.

```
1단계: restaurant 테이블에서 ID 수집 (최대 200개)
2단계: IN (:ids) 로 전체 컬럼 + 점수 계산
```

Spring의 `@Transactional` 범위 안에서 두 쿼리를 실행하면 1개 HTTP 요청이
HikariCP 커넥션을 `1단계 쿼리 완료 → 반환 → 재획득` 없이 계속 점유한다.
50 RPS에서 각 요청이 3.5초 걸리면 동시에 `50 × 3.5 = 175개` 커넥션이 필요한데,
풀 사이즈가 기본값(10)이면 즉시 고갈된다.

**② 1단계 쿼리 자체가 느림**

1단계는 `restaurant` 원본 테이블 전체를 대상으로 아래 조건을 처리한다:

```sql
WHERE r.deleted_at IS NULL
  AND (lower(r.name) LIKE '%치킨%' OR lower(r.name) % '치킨')
  AND ST_DWithin(geography(r.location), ...)
ORDER BY total_score DESC, ...
LIMIT 200
```

- `LIKE '%치킨%'` — GIN trgm 인덱스가 사용되지만, 중간 일치(`%keyword%`)는 풀스캔에 가까운 후보를 생성
- `ST_DWithin` — GiST 인덱스 사용하지만, 두 인덱스 결과를 BitmapAnd로 결합하는 비용 발생
- `ORDER BY total_score` — similarity() 함수를 모든 후보에 계산 후 정렬

**③ EXISTS SubPlan 이중 실행**

점수식에 `category_match × 15`가 추가된 이후, QueryDSL이 생성하는 SQL에서
`ORDER BY`의 total_score 표현식과 `SELECT`의 category_match 컬럼이 각각
별도의 EXISTS SubPlan을 실행한다. 즉 1개 행당 EXISTS가 2번 실행된다.

1단계에서 200개 후보 × EXISTS 2회 = 400회 SubPlan 실행이 발생할 수 있다.

**결론**: 느린 원본 테이블 스캔 + 2단계 커넥션 점유 + EXISTS 이중 실행이 복합 작용.

---

### 4-2. JOIN_AGGREGATE — 4.5% 실패, avg 519ms (7위)

**결과**: 임계값(p95 < 2s) 초과. avg 519ms, p95 2.5s, 간헐적 13s 응답.

**원인 분석**

**① LEFT JOIN 2개 + GROUP BY의 폭발적 중간 결과**

```sql
FROM restaurant r
LEFT JOIN restaurant_food_category rfc ON rfc.restaurant_id = r.id
LEFT JOIN food_category fc ON fc.id = rfc.food_category_id
WHERE ...
GROUP BY r.id
```

음식점 1개에 카테고리가 여러 개이면, JOIN 후 중간 결과 행 수가
`restaurant 후보 수 × avg 카테고리 수`로 폭발한다. GROUP BY로 집계하기 전까지
이 중간 집합이 메모리에 상주한다.

**② GROUP BY는 정렬 우선 실행을 막음**

PostgreSQL은 ORDER BY가 있을 때 인덱스 스캔 순서를 활용해 Sort를 생략(Index Scan 활용)할 수 있다.
하지만 GROUP BY가 있으면 집계가 먼저 끝나야 정렬이 가능하므로, 항상 전체 집계 후 Sort가 실행된다.

**③ 카테고리 집계 비용**

```sql
MAX(CASE WHEN lower(fc.name) = :kw THEN 1 ELSE 0 END) AS category_score
```

카테고리 수가 많은 음식점일수록 GROUP BY의 집계 비용이 커진다.

**결론**: JOIN 팽창 + GROUP BY 강제 Sort + 카테고리 집계 비용. EXISTS 서브쿼리보다 오히려 느림.

---

### 4-3. ONE_STEP — avg 93ms, p95 342ms (6위, 통과)

**결과**: 임계값 통과. 그러나 avg/p95가 MV 계열 대비 3~15배 높음.

**원인 분석**

**① restaurant 원본 테이블 직접 스캔**

MV 계열과 달리 `restaurant` 원본 테이블을 조회한다.
`restaurant_food_category` JOIN 없이 EXISTS를 쓰지만, 원본 테이블에는
`category_names` 배열 컬럼이 없어 매번 EXISTS 서브쿼리가 필요하다.

**② BitmapAnd 비용**

EXPLAIN 분석(v2.0 문서 참고)에서 확인된 대로, ONE_STEP은 PostgreSQL이
GIN trgm 인덱스와 GiST 공간 인덱스를 BitmapAnd로 결합하는 실행 계획을 선택한다.
두 인덱스의 힙 페이지 비트맵을 AND 연산하는 비용이 추가된다.

**③ Heap Recheck**

BitmapAnd 이후 Heap Recheck 단계에서 원본 페이지를 재확인한다.
이는 MV_SINGLE_PASS의 GiST 단일 스캔 대비 추가 I/O를 발생시킨다.

**④ 캐시 효과로 통과**

avg 93ms는 Caffeine 캐시 히트(~2ms)가 상당수 포함된 수치다.
캐시 콜드 상태에서는 앞서 진행한 첫 번째 테스트에서 HikariPool 고갈(active=10, waiting=321)을 경험했다.
즉, 50 RPS 상황에서 캐시가 없으면 TWO_STEP처럼 붕괴할 수 있다.

---

### 4-4. GEO_FIRST_HYBRID — avg 28ms, p95 82ms (5위, 통과)

**결과**: 통과. MV 계열보다 느리지만 안정적.

**원인 분석**

**① 지리 우선 필터로 후보 폭 감소**

```sql
WITH geo_candidates AS (
    SELECT id FROM restaurant WHERE ST_DWithin(...) LIMIT 300
),
text_candidates AS (
    SELECT id FROM geo_candidates JOIN restaurant r ...
    WHERE lower(r.name) LIKE '%:kw%' OR ...
)
```

GiST 인덱스로 반경 내 음식점을 먼저 300개로 제한한 뒤,
그 300개에 대해서만 텍스트 필터를 적용한다.
전체 restaurant 테이블 대신 300개에 대해서만 similarity() 계산이 발생한다.

**② restaurant 원본 테이블 의존**

MV를 사용하지 않으므로 `category_names` 배열이 없다.
카테고리 매칭은 여전히 EXISTS 서브쿼리로 처리된다.

**③ EXISTS 이중 실행 (scored_base 단계)**

GEO_FIRST_HYBRID도 scored_base CTE에서 category_match를 EXISTS로 계산한다.
다만 후보 수가 이미 300개 이하로 제한됐으므로 EXISTS 실행 횟수가 ONE_STEP보다 적다.

**④ p95 82ms 수준인 이유**

위치 파라미터가 항상 포함된 테스트 조건에서 지리 우선 필터가 잘 동작했다.
단, 위치 파라미터가 없을 때는 HYBRID_SPLIT_CANDIDATES로 폴백하므로 해당 시나리오는 측정되지 않았다.

---

### 4-5. HYBRID_SPLIT_CANDIDATES — avg 26ms, p95 73ms (3위, 통과)

**결과**: 통과. GEO_FIRST_HYBRID와 유사하지만 p95가 약간 더 낮다.

**원인 분석**

**① 텍스트·지리 분리 수집 후 INTERSECT**

```sql
WITH text_candidates AS (
    name_like UNION name_similarity UNION address UNION category
),
geo_candidates AS (
    ST_DWithin LIMIT 300
),
candidate_ids AS (
    text_candidates INTERSECT geo_candidates
)
```

텍스트 후보와 지리 후보를 완전히 독립적으로 수집한 뒤 INTERSECT로 교집합을 낸다.
각 CTE는 자체 인덱스(GIN trgm, GiST)를 독립적으로 활용하므로,
BitmapAnd처럼 두 인덱스를 동시에 사용하는 비용이 없다.

**② 카테고리 후보 수집 방식 차이**

```sql
-- category_candidates CTE
SELECT rfc.restaurant_id
FROM restaurant_food_category rfc
JOIN food_category fc ...
WHERE lower(fc.name) = :kw
LIMIT 300
```

food_category 테이블에서 직접 JOIN으로 카테고리 후보를 수집한다.
EXISTS 서브쿼리 방식보다 인덱스를 직접 타는 효율적인 방식이다.

**③ scored_base 단계의 EXISTS는 소수 후보에 적용**

INTERSECT 이후 남은 후보 수는 텍스트 후보 ∩ 지리 후보로 상당히 줄어든다.
scored_base에서 EXISTS를 실행하는 대상이 줄어들어 비용이 낮다.

---

### 4-6. READ_MODEL_TWO_STEP — avg 24ms, p95 68ms (2위, 통과)

**결과**: 통과. HYBRID_SPLIT과 구조는 유사하지만 MV 덕분에 빠름.

**원인 분석**

**① Materialized View로 JOIN 제거**

`restaurant_search_mv`는 아래 컬럼을 미리 집계해둔 뷰다:

| 컬럼 | 설명 |
|---|---|
| `restaurant_id` | PK |
| `name_lower` | 소문자화된 이름 |
| `addr_lower` | 소문자화된 주소 |
| `category_names` | 카테고리 이름 배열 `text[]` |
| `location` | PostGIS geometry |
| `deleted_at`, `updated_at` | 타임스탬프 |

카테고리를 조회할 때 `restaurant_food_category` + `food_category` JOIN 없이
`mv.category_names @> ARRAY[:kw]::text[]` 배열 연산자로 처리한다.

JOIN이 없으므로 중간 결과 팽창이 없고, EXISTS 서브쿼리도 없다.

**② GIN 배열 인덱스 활용 가능**

`category_names` 컬럼에 GIN 인덱스가 있으면 `@>` 연산자가 인덱스를 활용한다.
이는 EXISTS + JOIN 조합보다 훨씬 빠른 카테고리 매칭을 가능하게 한다.

**③ 2단계 구조의 한계**

HYBRID_SPLIT과 동일하게 텍스트/지리 후보를 별도 CTE로 수집하고 INTERSECT한다.
CTE 수가 많아 플래너 비용이 증가하며, MV_SINGLE_PASS보다 느린 이유가 여기에 있다.

---

### 4-7. MV_SINGLE_PASS — avg 12ms, p95 23ms (1위, 통과)

**결과**: 전 전략 중 최고 성능. p95 23ms, max도 986ms로 안정적.

**원인 분석**

**① 단일 CTE, 단일 패스**

```sql
WITH candidates AS (
    SELECT mv.restaurant_id, ...(모든 점수 계산 포함)
    FROM restaurant_search_mv mv
    WHERE mv.deleted_at IS NULL
      AND ST_DWithin(...)
      AND (name_lower LIKE ... OR name_lower % ... OR addr_lower LIKE ... OR category_names @> ...)
    ORDER BY total_score DESC
    LIMIT 300
)
SELECT ... FROM candidates WHERE (cursor) ORDER BY ... LIMIT :size
```

CTE가 1개다. 여러 CTE → UNION → INTERSECT 과정이 없다.
플래너가 CTE를 최적화(인라인 또는 마테리얼라이즈)할 여지가 최대화된다.

**② MV로 JOIN·EXISTS 완전 제거**

`restaurant_food_category`, `food_category` JOIN이 없다.
EXISTS 서브쿼리가 없다. 카테고리는 `@>` 배열 연산자 하나로 처리된다.

**③ 모든 조건을 단일 WHERE에 처리**

텍스트, 지리, 카테고리 조건이 하나의 WHERE 절에 들어간다.
PostgreSQL 플래너가 이 조건들을 통합해 GiST 인덱스를 우선 타고
나머지 조건을 Filter로 처리하는 최적화된 실행 계획을 선택한다.

**④ 정렬 후 LIMIT으로 페이징**

복잡한 INTERSECT나 서브쿼리 없이 `ORDER BY total_score DESC LIMIT 300` 이후
커서 조건으로 한 번 더 필터링한다. 정렬 대상이 GiST가 걸러낸 수백 행이므로
Sort 비용도 낮다.

---

### 4-8. FTS_MV_RANKED — avg 26ms, p95 102ms (4위, 통과)

**결과**: 통과. MV_SINGLE_PASS와 동일한 구조지만 p50/p95 모두 약간 높음.

**원인 분석**

**① ts_rank_cd 계산 비용**

```sql
ts_rank_cd(mv.search_vector, plainto_tsquery('simple', :kw))::double precision AS fts_rank
```

`ts_rank_cd()`는 tsvector와 tsquery를 비교해 0~1 사이의 랭킹 점수를 계산한다.
이 계산이 후보 수백 행마다 실행된다. MV_SINGLE_PASS는 이 계산이 없다.

**② plainto_tsquery 변환 비용**

`plainto_tsquery('simple', :kw)`는 키워드를 tsquery로 변환하는 비용이 있다.
쿼리마다 매번 실행된다.

**③ FTS 조건 추가로 WHERE 절 복잡도 증가**

```sql
AND (
    mv.name_lower LIKE ...
    OR mv.name_lower % :kw
    OR mv.search_vector @@ plainto_tsquery('simple', :kw)  ← FTS 조건 추가
    OR mv.category_names @> ...
)
```

MV_SINGLE_PASS 대비 OR 조건이 하나 더 있다.
`search_vector @@` GIN 인덱스와 GiST 인덱스가 모두 관여하면
BitmapOr/BitmapAnd 경로가 선택될 수 있어 오버헤드가 생긴다.

**④ 검색 품질 vs 속도 트레이드오프**

FTS_MV_RANKED는 속도가 MV_SINGLE_PASS보다 약간 낮지만,
`search_vector @@` 조건으로 형태소 분석 기반 검색이 가능해
검색 품질이 높아진다. p95 102ms는 여전히 임계값(2,000ms) 대비 충분히 빠르다.

---

## 5. 관점별 비교 분석

### 5-1. 조회 테이블 및 JOIN 비용

```
restaurant 원본 + JOIN 필요   →  JOIN_AGGREGATE (가장 무거움)
restaurant 원본 + EXISTS      →  ONE_STEP, TWO_STEP, HYBRID_SPLIT, GEO_FIRST
restaurant_search_mv (MV)    →  READ_MODEL_TWO_STEP, MV_SINGLE_PASS, FTS_MV_RANKED
```

MV를 쓰는 전략은 카테고리 JOIN을 배열 `@>` 연산자로 대체한다.
JOIN 팽창과 EXISTS 서브쿼리가 없으므로 row당 처리 비용이 작다.

### 5-2. 쿼리 단계 수 (커넥션 점유 시간)

```
1단계 (단일 쿼리)     →  ONE_STEP, JOIN_AGGREGATE, MV_SINGLE_PASS, FTS_MV_RANKED
2단계 (쿼리 2회)      →  TWO_STEP, GEO_FIRST_HYBRID
CTE 다단계 (1 트랜잭션) →  HYBRID_SPLIT_CANDIDATES, READ_MODEL_TWO_STEP
```

TWO_STEP은 명시적 2단계로 커넥션을 오래 점유한다.
CTE 방식(HYBRID_SPLIT, READ_MODEL_TWO_STEP)은 단일 SQL 내에서 처리되므로
커넥션은 1개 쿼리 실행 시간만 점유한다.

### 5-3. EXISTS 서브쿼리 vs 배열 연산자

| 방식 | 전략 | 특징 |
|---|---|---|
| EXISTS SubPlan | ONE_STEP, TWO_STEP, HYBRID_SPLIT, GEO_FIRST | 행마다 서브쿼리 실행 |
| 배열 `@>` | READ_MODEL_TWO_STEP, MV_SINGLE_PASS, FTS_MV_RANKED | 단일 연산자, GIN 인덱스 활용 |
| LEFT JOIN + MAX | JOIN_AGGREGATE | 중간 집합 팽창 |

EXISTS 서브쿼리는 행마다 nested loop 형태로 실행된다.
배열 `@>` 연산자는 GIN 인덱스를 활용해 단일 인덱스 룩업으로 처리된다.

### 5-4. 캐시 콜드 vs 워밍 상태 비교

앞서 ONE_STEP을 캐시 콜드 상태에서 50 RPS로 테스트했을 때:
- HikariPool 고갈: `total=10, active=10, waiting=321`
- API 프로세스 응답 불가

반면 캐시가 워밍된 상태에서는 avg 93ms, 0% 실패로 통과했다.
이는 캐시가 DB 부하를 얼마나 크게 감소시키는지를 보여준다.

MV 계열 전략은 쿼리 자체가 빠르기 때문에 캐시 콜드 상태에서도 안정적으로 동작할 가능성이 높다.

---

## 6. 종합 결론

### 6-1. 전략 선택 기준

| 상황 | 권장 전략 | 이유 |
|---|---|---|
| **최고 성능 (기본)** | MV_SINGLE_PASS | p95 23ms, 구조 단순, MV 활용 |
| **검색 품질 우선** | FTS_MV_RANKED | ts_rank 기반 자연어 검색, p95 102ms |
| **MV 없을 때** | HYBRID_SPLIT_CANDIDATES | Native SQL, EXISTS 최소화 |
| **지리 검색 강조** | GEO_FIRST_HYBRID | 반경 우선 필터, 텍스트 후보 축소 |
| **사용 금지** | TWO_STEP | 50 RPS에서 39% 실패, 붕괴 수준 |
| **사용 금지** | JOIN_AGGREGATE | GROUP BY 팽창, p95 2.5s 초과 |

### 6-2. 핵심 성능 요인 정리

1. **MV 사용 여부**: JOIN + EXISTS 제거 → row당 처리 비용 대폭 감소
2. **쿼리 단계 수**: 단일 SQL > 명시적 2단계 (커넥션 점유 시간 차이)
3. **카테고리 처리 방식**: 배열 `@>` (GIN) > EXISTS 서브쿼리 > LEFT JOIN + GROUP BY
4. **후보 제한 전략**: 지리 우선 필터 or CTE LIMIT으로 처리 대상을 먼저 줄여야 함
5. **캐시 효과**: Caffeine 캐시 히트 시 DB 쿼리 생략 → 실제 운영에서 부하 상당 감소

### 6-3. QueryDSL 전략의 구조적 한계

TWO_STEP, JOIN_AGGREGATE의 실패는 QueryDSL 자체의 문제가 아니라
**원본 테이블 직접 조회 + 카테고리 JOIN/EXISTS + 복잡한 점수 계산**의 조합이 만드는
구조적 비용이다.

특히 점수식에 `category_match × 15`, `address_match × 5`가 추가된 이후
QueryDSL이 생성하는 SQL에서 EXISTS SubPlan이 ORDER BY와 SELECT에서 각각 실행되어
행당 2회 SubPlan이 실행되는 문제가 확인됐다 (EXPLAIN 분석 참고).

Native SQL로 전환하면 이 이중 실행을 명시적으로 제어할 수 있다.

---

## 7. 후속 과제

- [ ] MV_SINGLE_PASS / FTS_MV_RANKED를 캐시 콜드 상태에서 고부하(200+ RPS) 테스트
- [ ] TWO_STEP의 EXISTS 이중 실행을 CTE 또는 lateral join으로 제거 후 재측정
- [ ] READ_MODEL_TWO_STEP의 CTE 수 줄이기 (MV_SINGLE_PASS 방식으로 단순화)
- [ ] restaurant_search_mv 갱신 주기 및 갱신 비용 측정

---

## 변경이력

| 버전 | 날짜 | 내용 |
|---|---|---|
| v1.0 | 2026-03-20 | 8종 전략 부하 테스트 결과 및 원인 분석 최초 작성 |
