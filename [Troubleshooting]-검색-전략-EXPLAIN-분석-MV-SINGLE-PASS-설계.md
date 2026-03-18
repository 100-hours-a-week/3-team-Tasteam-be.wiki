| 항목 | 내용 |
|---|---|
| 문서 제목 | 검색 전략 EXPLAIN 분석 및 MV_SINGLE_PASS 설계 |
| 문서 식별자 | - |
| 문서 목적 | `MV_SINGLE_PASS`를 포함한 검색 전략 후보의 EXPLAIN 결과와 적용 조건을 비교한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.10 |
| 최종 수정일 | 2026.03.16 |
| 문서 버전 | v1.1 |

<br />

---

<br />

# 검색 전략 EXPLAIN 분석 및 MV_SINGLE_PASS 설계

## 1. 배경

검색 API는 동시 부하에서 CPU 사용량과 쿼리 지연이 같이 올라왔다.
기존 기본 전략 `TWO_STEP` 외에도 `HYBRID_SPLIT_CANDIDATES`, `GEO_FIRST_HYBRID`,
`READ_MODEL_TWO_STEP`, `MV_SINGLE_PASS`를 같이 검토할 필요가 있었다.

## 2. 현재 방식의 문제점

| 문제 | 원인 | 영향 |
|---|---|---|
| Seq Scan 유지 | `LIKE '%kw%'` + `similarity` OR 조건 | CPU 집약, 동시 부하 취약 |
| category correlated subquery | 행마다 `EXISTS` 실행 | JIT 함수 수 증가 |
| UNION dedup 비용 | text CTE 여러 개 + dedup | 메모리 / CPU 낭비 |
| similarity 재계산 | 후보 추출과 scoring에서 중복 | 불필요한 계산 |
| JIT 오버헤드 | score 표현식 복잡도 | 첫 요청 지연 증가 |

## 3. 테스트 환경

- DB: `tasteam-db-loadtest`
- 데이터: `restaurant_search_mv` 기준 10,000건
- 키워드: `강남`(위치 포함), `치킨`(위치 없음)
- 위치: `lat=33.153`, `lng=126.037`, `radius=3000`
- 주요 GUC
  - `work_mem = '64MB'`
  - `jit = on`
  - `track_io_timing = on`
  - `effective_cache_size = '4GB'`
  - `random_page_cost = 1.0`
  - `max_parallel_workers_per_gather = 4`

## 4. 전략별 EXPLAIN 결과 요약

| 전략 | 키워드 | location | Execution Time | JIT Functions | Seq Scan | 비고 |
|---|---|---|---:|---:|---|---|
| S4 `HYBRID_SPLIT_CANDIDATES` | 강남 | ON | 2384ms | 81 | 예 | 4 CTE UNION + dedup |
| S5 `READ_MODEL_TWO_STEP` | 강남 | ON | 2302ms | 60 | 예 | MV 사용, 구조 중복 비용 존재 |
| S3 `GEO_FIRST_HYBRID` | 치킨 | ON | 1807ms | 46 | 아니오 | geo 결과 적을 때 유리 |
| S6 `MV_SINGLE_PASS` | 강남 | ON | 1402ms | 12 | 아니오 | GIS 단일 패스 + score 선계산 |
| S6 `MV_SINGLE_PASS` | 치킨 | OFF | 1379ms | 8 | 예 | OR 조건으로 seq scan 유발 |

## 5. 주요 EXPLAIN 분석

### 5.1 `HYBRID_SPLIT_CANDIDATES`

- 4개 text CTE UNION
- `HashAggregate` dedup
- `name_like_candidates`는 Seq Scan
- correlated subquery 1회
- JIT Functions 81개

구조는 가장 복잡하고, JIT 비용도 가장 높았다.

### 5.2 `READ_MODEL_TWO_STEP`

- `restaurant_search_mv`를 쓰지만 여전히 여러 text CTE를 조합
- category 쪽은 GIN 인덱스 활용 가능
- 그래도 dedup 비용과 일부 Seq Scan이 남음

### 5.3 `GEO_FIRST_HYBRID`

- GIS 결과를 먼저 좁힌 뒤 text filter 적용
- geo 후보가 작을 때는 Seq Scan을 피할 수 있다
- 다만 geo 결과가 커지면 row-by-row filter 비용이 늘어난다

### 5.4 `MV_SINGLE_PASS`

핵심 EXPLAIN 패턴:

```text
Index Scan using idx_restaurant_search_mv_geography_active
  -> 반경 내 후보 제한
  -> OR 조건 text filter
  -> 단일 candidates CTE에서 score 계산
```

장점:

- 단일 CTE
- correlated subquery 제거
- scoring 선계산
- GIS index 활용 시 JIT 함수 수 크게 감소

## 6. `MV_SINGLE_PASS` SQL 구조

```sql
WITH candidates AS (
    SELECT
        mv.restaurant_id,
        mv.updated_at,
        CASE WHEN mv.name_lower = :kw THEN 1 ELSE 0 END AS name_exact,
        similarity(mv.name_lower, :kw)::double precision AS name_similarity,
        ST_DistanceSphere(mv.location, ST_MakePoint(:lng, :lat)) AS distance_meters,
        CASE WHEN mv.category_names @> ARRAY[:kw]::text[] THEN 1 ELSE 0 END AS category_match,
        CASE WHEN mv.addr_lower LIKE '%' || :kw || '%' THEN 1 ELSE 0 END AS address_match,
        (
            CASE WHEN mv.name_lower = :kw THEN 1 ELSE 0 END * 100.0
            + similarity(mv.name_lower, :kw)::double precision * 30.0
            + GREATEST(0.0, 1.0 - (ST_DistanceSphere(mv.location, ST_MakePoint(:lng, :lat)) / :radius_m)) * 50.0
        ) AS total_score
    FROM restaurant_search_mv mv
    WHERE mv.deleted_at IS NULL
      AND ST_DWithin(geography(mv.location), geography(ST_MakePoint(:lng, :lat)), :radius_m)
      AND (
            mv.name_lower LIKE '%' || :kw || '%'
            OR mv.name_lower % :kw
            OR mv.addr_lower LIKE '%' || :kw || '%'
            OR mv.category_names @> ARRAY[:kw]::text[]
          )
    ORDER BY total_score DESC, mv.updated_at DESC, mv.restaurant_id DESC
    LIMIT :text_candidate_limit
)
SELECT restaurant_id, name_exact, name_similarity, distance_meters, category_match, address_match
FROM candidates
ORDER BY total_score DESC, updated_at DESC, restaurant_id DESC
LIMIT :size;
```

## 7. 트레이드오프

| 상황 | 특성 |
|---|---|
| location ON + 반경 좁음 | GIS index 이점이 커서 `MV_SINGLE_PASS` 유리 |
| location ON + 반경 넓음 | OR filter 대상이 많아질수록 이점 감소 |
| location OFF | OR 조건으로 Seq Scan 가능성 높음 |
| 대규모 데이터 | MV + GIS index 효과가 더 커질 가능성 |

## 8. 권장 적용 기준

1. 위치 기반 검색 기본 전략 후보는 `MV_SINGLE_PASS`
2. 위치 없는 전체 검색은 `READ_MODEL_TWO_STEP` 또는 `TWO_STEP`와 비교 유지
3. 100K+ 데이터와 MV refresh 정책까지 포함해 재검증 필요

### 후속 작업

- `MV_SINGLE_PASS`를 위치 검색 기본 전략으로 실험
- MV refresh 운영 방식 정리
- location OFF 시 OR 조건 분해 가능성 검토
- 100K 데이터 규모에서 재측정

## 9. 적용 파일

- `3-team-Tasteam-be/app-api/src/main/java/com/tasteam/domain/search/repository/impl/SearchQueryRepositoryImpl.java`
- `3-team-Tasteam-cloud/loadtest/suites/search-stress/explain-search-plan.sh`
- `3-team-Tasteam-cloud/loadtest/results/search-explain/search-explain-20260310-111852.log`

### 상위/연관 문서

- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 10. 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.1 | 2026.03.16 | Devon.woo - BE | 현재 문제점 표, EXPLAIN 상세, SQL 예시, 트레이드오프, 후속 작업 보강 | - |
| v1.0 | 2026.03.10 | Devon.woo - BE | 검색 전략 EXPLAIN 분석 및 MV_SINGLE_PASS 설계 문서 최초 등록 | - |
