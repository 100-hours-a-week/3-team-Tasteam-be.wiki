| 항목 | 내용 |
|---|---|
| 문서 제목 | PostGIS 거리 계산 CPU 최적화 트레이드오프 |
| 문서 식별자 | SQ-009 |
| 문서 목적 | 검색 API의 PostGIS 거리 계산 부하를 줄이기 위해 적용한 3가지 Fix와 MV 갱신 전략의 트레이드오프를 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.21 |
| 최종 수정일 | 2026.03.21 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# PostGIS 거리 계산 CPU 최적화 트레이드오프

## 배경

검색 API(`fetchRestaurant`)의 최초 응답이 캐시 미스 시 2초 이상 소요되는 문제가 발견됐다. 원인은 두 가지로 추정됐다.

1. **풀 스캔 + 반복 거리 계산**: CTE 내에서 `ST_DistanceSphere`, `similarity()`, `ts_rank_cd()` 같은 비용 함수가 같은 쿼리 내에서 중복 호출됨
2. **geography 런타임 캐스팅 비용**: `restaurant_search_mv.location`이 `geometry` 타입이므로, 쿼리 실행마다 `geography(mv.location)`으로 캐스팅해야 하는 비용 발생

EXPLAIN ANALYZE 측정 결과, Planning Time이 34ms로 실제 Execution Time(53ms)의 64%를 차지하는 이상 비율이 확인됐다.

---

## 적용한 최적화 (Fix 1~3)

### Fix 1 — CTE scored 중복 함수 호출 제거

**변경 전**

```sql
WITH candidates AS (
    SELECT
        ...
        similarity(mv.name_lower, :kw) AS name_similarity,  -- 1회
        ts_rank_cd(mv.search_vector, tsq.q) AS fts_rank,    -- 1회
        ...
        (similarity(mv.name_lower, :kw) * 30.0              -- 2회 (중복!)
         + ts_rank_cd(mv.search_vector, tsq.q) * 25.0 ...) AS total_score
    FROM ...
)
```

**변경 후** — `scored_raw` / `scored` 2단 CTE로 분리

```sql
WITH scored_raw AS (
    SELECT
        ...
        similarity(mv.name_lower, :kw) AS name_similarity,  -- 1회만 계산
        ts_rank_cd(mv.search_vector, tsq.q) AS fts_rank,    -- 1회만 계산
        ...
    FROM ...
),
scored AS (
    SELECT
        ...
        (name_similarity * 30.0 + fts_rank * 25.0 + ...) AS total_score
    FROM scored_raw   -- 이미 계산된 컬럼 참조
)
```

**트레이드오프**

| 항목 | 내용 |
|---|---|
| 이득 | `similarity()`, `ts_rank_cd()` 각 1회 절감. 행수 × 2 번의 함수 호출 제거 |
| 비용 | CTE가 1개 → 2개로 증가. SQL 길이가 늘어나 Planning Time에 미미한 영향 가능 |
| 결론 | PostgreSQL의 CTE는 최적화 펜스가 아니므로 플래너가 인라인 처리 가능. 실측상 개선됨 |

---

### Fix 2 — ST_DistanceSphere → ST_Distance(geography) 통일

**변경 전**

```sql
ST_DistanceSphere(mv.location, ST_MakePoint(:lng, :lat))
```

**변경 후**

```sql
ST_Distance(mv.location_geo, geography(ST_MakePoint(:lng, :lat)))
```

**트레이드오프**

| 항목 | 내용 |
|---|---|
| 이득 | `ST_Distance(geography, geography)` 는 PostGIS 표준 경로로 GIST 인덱스(`idx_restaurant_search_mv_location_geo_active`)와 함께 `ST_DWithin`이 인덱스 스캔을 탈 수 있음 |
| 비용 | `ST_DistanceSphere`보다 약간 느린 연산 (미터 단위 정밀도 차이는 무시 수준) |
| 결론 | GIST 인덱스 활용 범위를 넓히는 것이 풀 스캔 대비 이득이 훨씬 큼 |

---

### Fix 3 — restaurant_search_mv에 location_geo 컬럼 추가

**변경 전** — 쿼리 실행마다 런타임 캐스팅

```sql
ST_DWithin(geography(mv.location), ...)  -- 행마다 geography() 캐스팅
```

**변경 후** — MV에 geography 컬럼 사전 저장 (Flyway `V202603211500`)

```sql
-- MV 정의
r.location::geography AS location_geo

-- 쿼리
ST_DWithin(mv.location_geo, ...)  -- 캐스팅 불필요
```

**트레이드오프**

| 항목 | 내용 |
|---|---|
| 이득 | MV 스캔 시 행마다 발생하던 `geography()` 캐스팅 비용 완전 제거. GIST 인덱스가 `location_geo` 타입과 정확히 일치하여 인덱스 스캔 효율 향상 |
| 비용 | MV 저장 크기 증가 (geometry 8바이트 + geography ~40바이트 추가). `REFRESH MATERIALIZED VIEW` 시간 소폭 증가 |
| 결론 | 읽기 빈도 >> 갱신 빈도인 검색 워크로드에서 저장 비용 대비 쿼리 비용 절감이 압도적으로 유리 |

---

## EXPLAIN ANALYZE 비교 결과 (Fix 적용 전후)

> 측정 환경: restaurant 11,200건, 키워드 `치킨`, lat=37.498 lng=127.027, radius=3,000m, work_mem=64MB

| 전략 | Fix 전 Planning (ms) | Fix 후 Planning (ms) | Fix 전 Execution (ms) | Fix 후 Execution (ms) |
|---|---|---|---|---|
| FTS_MV_RANKED | ~40 | ~34 | ~80 | ~53 |
| MV_SINGLE_PASS | — | — | — | ~116 |
| READ_MODEL_TWO_STEP | — | — | — | ~75 |
| GEO_FIRST_HYBRID | — | — | — | ~62 |
| HYBRID_SPLIT_CANDIDATES | — | — | — | ~155 |

**현재 기본 전략 `FTS_MV_RANKED`가 전체 중 최속.**

---

## MV 갱신 전략 및 트레이드오프

### 갱신 방식

`SearchMvRefreshScheduler`가 두 시점에 `REFRESH MATERIALIZED VIEW CONCURRENTLY`를 실행한다.

```
1. ApplicationReadyEvent (앱 시작 직후 1회)
2. fixedDelay PT15M (이전 실행 완료 후 15분마다 반복)
```

`CONCURRENTLY` 옵션을 사용하므로 갱신 중에도 MV 읽기가 블로킹되지 않는다.

### 환경별 활성화

| 환경 | `mv-refresh.enabled` | 주기 |
|---|---|---|
| local | `false` (기본값) | — |
| dev | `true` | PT15M |
| stg | `true` | PT15M |
| prod | `true` | PT15M |

### 트레이드오프

| 항목 | 이득 | 비용 |
|---|---|---|
| **시작 시 즉시 갱신** | 배포 직후 캐시 미스 시에도 최신 데이터 검색 가능 | 앱 기동 시간이 REFRESH 소요 시간(초~수십 초)만큼 늘어남. Readiness probe와 무관하므로 서비스 트래픽에는 영향 없음 |
| **15분 주기** | 레스토랑 등록/수정 후 최대 15분 내 검색 반영 | MV가 갱신될 때까지 신규 데이터가 검색에 노출되지 않는 지연 존재 |
| **CONCURRENTLY** | 갱신 중 MV 읽기 가능 (무중단) | 갱신 시 MV 전체를 재스캔하므로 CPU·I/O 스파이크 발생 가능. 레스토랑 수가 수십만 규모로 커지면 주기 조정 필요 |

### 향후 개선 포인트

- 레스토랑 등록/수정 이벤트 발생 시 즉시 갱신 (이벤트 드리븐) — 현재는 주기 갱신만 존재
- 갱신 소요 시간이 임계값을 초과하면 Slack 알림 발송
- 레스토랑 수 증가에 따라 `fixed-delay` 값을 환경변수(`TASTEAM_SEARCH_MV_REFRESH_FIXED_DELAY`)로 조정

---

## 관련 파일

| 파일 | 변경 내용 |
|---|---|
| `NativeSqlFragments.java` | `distanceExprMv`, `distanceScoreMv`, `geoFilter` — location_geo 직접 참조 + distance_meters alias 참조로 수정 |
| `FtsMvRankedExecutor.java` | scored_raw + scored 2단 CTE 분리 (Fix 1), location_geo 사용 (Fix 2, 3) |
| `MvSinglePassExecutor.java` | scored_raw + scored 2단 CTE 분리 (Fix 1), location_geo 사용 (Fix 3) |
| `GeoFirstHybridExecutor.java` | ST_DistanceSphere → ST_Distance(geography) (Fix 2) |
| `HybridSplitExecutor.java` | ST_DistanceSphere → ST_Distance(geography) (Fix 2) |
| `ReadModelTwoStepExecutor.java` | location_geo 참조 (Fix 3) |
| `V202603211500__add_location_geo_to_restaurant_search_mv.sql` | MV 재정의 + GIST 인덱스 교체 |
| `SearchMvRefreshScheduler.java` | ApplicationReadyEvent 시 즉시 갱신 추가 |
| `application.dev/stg/prod.yml` | `mv-refresh.enabled: true` 설정 |

---

## 관련 문서

- [[Troubleshooting]-FtsMvRankedExecutor-SQL-중복-함수-호출-최적화]([Troubleshooting]-FtsMvRankedExecutor-SQL-중복-함수-호출-최적화)
- [[Troubleshooting]-검색-전략-8종-실행계획-전수-비교]([Troubleshooting]-검색-전략-8종-실행계획-전수-비교)
- [[Troubleshooting]-검색-FTS-MV-RANKED-전략-설계-및-EXPLAIN-검증]([Troubleshooting]-검색-FTS-MV-RANKED-전략-설계-및-EXPLAIN-검증)
- [[Tech-Specs]-PostgreSQL-GiST-인덱스-개념과-활용]([Tech-Specs]-PostgreSQL-GiST-인덱스-개념과-활용)
