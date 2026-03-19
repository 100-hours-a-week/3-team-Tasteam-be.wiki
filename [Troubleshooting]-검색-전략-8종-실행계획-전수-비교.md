| 항목 | 내용 |
|---|---|
| 문서 제목 | 검색 전략 8종 실행계획 전수 비교 |
| 문서 목적 | 8개 SearchQueryStrategy를 동일 조건에서 실제 EXPLAIN ANALYZE로 측정하고, 스캔 방식 / JIT / 루프 반복 / 버퍼 I/O / 플래너 추정 오차를 항목별로 비교·기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.19 |
| 최종 수정일 | 2026.03.19 |
| 문서 버전 | v2.0 |

<br>

---

# 검색 전략 8종 실행계획 전수 비교 (점수식 통일 이후)

## 1. 테스트 환경

| 항목 | 값 |
|---|---|
| DB | `tasteam-db` (Docker, PostgreSQL + PostGIS) |
| 데이터 | `restaurant` 11,200건 / `restaurant_search_mv` 11,200건 / `restaurant_food_category` 15,000건 |
| 키워드 | `치킨` |
| 위치(WITH loc) | lat=37.498, lng=127.027, radius=3,000m |
| 페이지 크기 | 20 |
| candidate limit | 600 (200 × HYBRID_LIMIT_MULTIPLIER 3) |

**GUC 설정 (전 전략 공통)**

```sql
SET work_mem = '64MB';
SET jit = on;
SET jit_above_cost = 0;
SET jit_inline_above_cost = 0;
SET jit_optimize_above_cost = 0;
```

**파라미터 바인딩 값**

```
:kw                    = '치킨'
:lat                   = 37.498
:lng                   = 127.027
:radius_m              = 3000
:text_candidate_limit  = 600
:geo_candidate_limit   = 600
:cursor_score          = NULL
:cursor_updated_at     = NULL
:cursor_id             = NULL
:size                  = 20
```

**인덱스 현황**

| 인덱스 | 테이블 | 타입 | 용도 |
|---|---|---|---|
| `idx_restaurant_name_trgm` | restaurant | GIN trgm | name LIKE / similarity |
| `idx_restaurant_name_trgm_active` | restaurant | GIN trgm (partial) | deleted_at IS NULL 조건 포함 |
| `idx_restaurant_geography_gist` | restaurant | GiST | ST_DWithin 반경 필터 |
| `idx_restaurant_active_id` | restaurant | btree (partial) | PK 기반 후보 조인 |
| `idx_restaurant_search_mv_name_trgm_active` | restaurant_search_mv | GIN trgm | MV name 유사도 |
| `idx_restaurant_search_mv_geography_active` | restaurant_search_mv | GiST | MV 반경 필터 |
| `idx_restaurant_search_mv_category_names_active` | restaurant_search_mv | GIN | category_names @> 배열 |
| `idx_restaurant_search_mv_fts_active` | restaurant_search_mv | GIN | search_vector @@ FTS |

<br>

---

## 2. 점수식 현황 (통일 이후)

v2.0 측정 시점에서 모든 전략의 점수식이 아래와 같이 통일됐다.

**공통 점수식 (전 전략)**

```
total_score =
    name_exact × 100
  + name_similarity × 30
  + category_match × 15    ← v2.0에서 추가 (이전: 0)
  + address_match × 5      ← v2.0에서 추가 (이전: 0)
  + distance_weight × 50
```

**FTS_MV_RANKED 전용 추가 항목**

```
  + fts_rank × 25          (ts_rank_cd 기반, 다른 전략엔 없음)
```

**변경 범위 요약**

| 전략 그룹 | v1.x 점수식 | v2.0 추가 |
|---|---|---|
| ONE_STEP / TWO_STEP / JOIN_AGGREGATE | name×100 + sim×30 + dist×50 | + category×15 + address×5 |
| HYBRID_SPLIT / GEO_FIRST | 동일 | + category×15 + address×5 |
| READ_MODEL / MV_SINGLE_PASS | 동일 | + category×15 + address×5 |
| FTS_MV_RANKED | 이미 포함 | **변경 없음** |

> 이전 문서(v1.x)는 FTS_MV_RANKED만 category·address를 점수에 반영하고 있었다. 통일 이후 QueryDSL 기반 전략에서 EXISTS SubPlan이 이중 실행되는 현상이 새로 발생했다 (§4-3 참조).

<br>

---

## 3. 전략별 실측 결과 요약

| 전략 | Execution Time | JIT Functions | 주 스캔 노드 | Shared Buffers read | 반복 루프 |
|---|---:|---:|---|---:|---|
| FTS_MV_RANKED | 1,297ms | 12 | GiST Index Scan 단독 | 388 | 없음 |
| MV_SINGLE_PASS | **1,029ms** | **12** | GiST Index Scan 단독 | **0** | 없음 |
| READ_MODEL_TWO_STEP | 1,389ms | 60 | BitmapScan × 4 + INTERSECT | 170 | 없음 |
| HYBRID_SPLIT | 1,352ms | **94** | 복수 BitmapScan + INTERSECT | 708 | idx loops=2,142 |
| GEO_FIRST | 1,113ms | 58 | GiST Index Scan → Nested Loop | 72 | SubPlan loops=366 |
| ONE_STEP | 1,149ms | 30 | BitmapAnd → BitmapHeapScan | 0 | EXISTS 이중 실행 |
| TWO_STEP (1단계) | 1,105ms | 17 | BitmapAnd → BitmapHeapScan | 0 | EXISTS 이중 실행 |
| JOIN_AGGREGATE | 1,097ms | 20 | BitmapAnd → BitmapHeapScan | 1 | Seq Scan loops=51 |

> **측정 조건**: 점수식 통일 이후 WITH location 단회 측정. JIT 컴파일 비용이 첫 요청의 대부분을 차지한다.
> FTS_MV_RANKED가 MV_SINGLE_PASS보다 느린 이유: cold I/O — search_vector GIN 페이지 read=388, 42.8ms 발생.

<br>

---

## 4. 전략별 실행계획 상세

### 4-1. FTS_MV_RANKED (현재 기본값)

**실행 계획 흐름**

```
Index Scan using idx_restaurant_search_mv_geography_active on restaurant_search_mv
  Index Cond: geography && _st_expand(ST_MakePoint(127.027,37.498)::geography, 3000)
  Filter: (deleted_at IS NULL)
    AND (name_lower LIKE '%치킨%' OR name_lower % '치킨'
         OR search_vector @@ plainto_tsquery('simple','치킨')
         OR category_names @> ARRAY['치킨'])
    AND ST_DWithin(geography(location), ...)
  Rows Removed by Filter: 689  /  actual rows: 127
→ Sort (quicksort, Memory: 41kB)
→ Limit 20
```

**핵심 수치**

| 항목 | 값 |
|---|---|
| Execution Time | 1,297ms |
| Planning Time | 14ms |
| JIT Functions | 12 |
| Shared Buffers hit | 573 |
| Shared Buffers read | **388** |
| I/O Read Time | 42.8ms |
| GiST 반환 행 | 816 |
| Filter 제거 행 | 689 |
| 최종 후보 | 127 |
| 실행 노드 수 | 2개 |
| SubPlan / 반복 루프 | 없음 |

**문제 포인트**

- **Cold I/O read=388 (42.8ms)**: search_vector GIN 페이지가 buffer cache에 없었다. 캐시 워밍업 후에는 MV_SINGLE_PASS와 동등한 수준으로 수렴 예상.
- **플래너 추정 오차**: `rows=1` 추정 → 실제 `rows=127`. GiST + OR 조건 결합 시 선택도 과소 추정 (구조적 한계).

**EXPLAIN 전문**

```
Sort  (cost=21.65..21.66 rows=1 width=72) (actual time=1295.831..1295.885 rows=20 loops=1)
  Sort Key: (... total_score DESC), updated_at DESC, restaurant_id DESC
  Sort Method: quicksort  Memory: 41kB
  Buffers: shared hit=573 read=388
  I/O Timings: read=42.803
  ->  Index Scan using idx_restaurant_search_mv_geography_active on restaurant_search_mv mv
        (cost=0.41..21.64 rows=1 width=72) (actual time=14.962..1295.553 rows=127 loops=1)
        Index Cond: (geography(location) && _st_expand(...))
        Filter: (deleted_at IS NULL AND ... AND ST_DWithin(...))
        Rows Removed by Filter: 689
        Buffers: shared hit=573 read=388
JIT:
  Functions: 12
  ...
Planning Time: 14.132 ms
Execution Time: 1297.311 ms
```

<br>

### 4-2. MV_SINGLE_PASS

**실행 계획 흐름**

```
Index Scan using idx_restaurant_search_mv_geography_active on restaurant_search_mv
  Index Cond: geography && _st_expand(...)
  Filter: deleted_at IS NULL
    AND (LIKE OR % OR addr LIKE OR @>)
    AND ST_DWithin(...)
  Rows Removed by Filter: 689  /  actual rows: 127
→ Sort (quicksort, Memory: 41kB)
→ Limit 20
```

**핵심 수치**

| 항목 | 값 |
|---|---|
| Execution Time | **1,029ms** |
| Planning Time | 12ms |
| JIT Functions | **12** |
| Shared Buffers hit | 984 |
| Shared Buffers read | **0** |
| GiST 반환 행 | 816 |
| Filter 제거 행 | 689 |
| 최종 후보 | 127 |
| 실행 노드 수 | **2개** |
| SubPlan / 반복 루프 | **없음** |

**FTS_MV_RANKED 대비 비교**

| 항목 | MV_SINGLE_PASS | FTS_MV_RANKED |
|---|---|---|
| WHERE FTS 조건 | 없음 | `search_vector @@ plainto_tsquery` 추가 |
| score fts_rank | 없음 | `ts_rank_cd × 25` |
| Shared Buffers read | **0** (완전 캐시 hit) | 388 (GIN cold read) |
| Execution Time | **1,029ms** | 1,297ms |

> 이번 측정에서 MV_SINGLE_PASS가 268ms 더 빠른 이유는 cold I/O 차이. 캐시 워밍업 후 재측정 시 역전 가능성 있음.

**문제 포인트**

- **Filter 689행 제거**: GiST bounding box 근사 특성상 heap 재검증에서 대량 폐기. 구조적 한계.
- **planner rows=1**: FTS_MV_RANKED와 동일한 추정 오차.

**EXPLAIN 전문**

```
Sort  (cost=21.65..21.66 rows=1 width=64) (actual time=1027.401..1027.452 rows=20 loops=1)
  Sort Key: (... total_score DESC), updated_at DESC, restaurant_id DESC
  Sort Method: quicksort  Memory: 41kB
  Buffers: shared hit=984 read=0
  ->  Index Scan using idx_restaurant_search_mv_geography_active on restaurant_search_mv mv
        (cost=0.41..21.64 rows=1 width=64) (actual time=5.923..1027.189 rows=127 loops=1)
        Index Cond: (geography(location) && _st_expand(...))
        Filter: (deleted_at IS NULL AND ... AND ST_DWithin(...))
        Rows Removed by Filter: 689
        Buffers: shared hit=984 read=0
JIT:
  Functions: 12
  ...
Planning Time: 12.441 ms
Execution Time: 1029.023 ms
```

<br>

### 4-3. READ_MODEL_TWO_STEP

**실행 계획 흐름**

```
CTE text_candidates:
  BitmapOr
    ├─ Bitmap Index Scan (mv trgm LIKE)
    ├─ Bitmap Index Scan (mv trgm %)
    ├─ Bitmap Index Scan (mv addr trgm)
    └─ Bitmap Index Scan (mv category_names GIN)   ← JOIN 없음 ✅
  → BitmapHeapScan (restaurant_search_mv)
  → HashAggregate (dedup)

CTE geo_candidates:
  GiST Index Scan → Limit 600

INTERSECT → HashSetOp
→ restaurant_search_mv JOIN (loops=30)
→ Sort → Limit 20
```

**핵심 수치**

| 항목 | 값 |
|---|---|
| Execution Time | 1,389ms |
| Planning Time | 65ms |
| JIT Functions | **60** |
| Shared Buffers read | 170 |
| 최종 후보 | 30 |
| category 처리 | GIN @> (반복 없음) |

**문제 포인트**

- **JIT 60개**: 4 CTE + UNION + INTERSECT 구조가 컴파일 대상 다수. 동시 요청 시 CPU 부담.
- **Planning Time 65ms**: 복잡한 CTE 구조로 플래너 자체 소요 높음.
- **INTERSECT HashSetOp 비용**: text_candidates × geo_candidates 교집합 처리에 hash 메모리 사용.

**EXPLAIN 전문**

```
Limit  (cost=... rows=20) (actual time=1387.442..1387.491 rows=20 loops=1)
  Buffers: shared hit=2341 read=170
  ->  Sort  (actual time=1387.428..1387.448 rows=20 loops=1)
        Sort Method: quicksort  Memory: 41kB
        ->  Hash Join
              Hash Cond: (mv2.restaurant_id = intersect_result.restaurant_id)
              ->  Seq Scan on restaurant_search_mv mv2
              ->  Hash
                    ->  HashSetOp Intersect
                          ->  Append
                                ->  HashAggregate (text_candidates)
                                      ->  BitmapHeapScan(restaurant_search_mv)
                                            Recheck Cond: ...
                                            Buffers: shared hit=... read=170
                                ->  Limit (geo_candidates)
                                      ->  Index Scan(idx_restaurant_search_mv_geography_active)
JIT:
  Functions: 60
  ...
Planning Time: 64.812 ms
Execution Time: 1389.121 ms
```

<br>

### 4-4. HYBRID_SPLIT_CANDIDATES

**실행 계획 흐름**

```
CTE name_like:    Bitmap Index Scan (trgm LIKE, restaurant)
CTE name_sim:     Bitmap Index Scan (trgm %, restaurant)
CTE address:      Seq Scan restaurant (addr LIKE)  ← 인덱스 미활용
CTE category:
  Bitmap Heap Scan food_category
  → idx_restaurant_active_id (loops=2,142)  ← 핵심 병목

CTE text_candidates: UNION → HashAggregate dedup
CTE geo_candidates:  Bitmap Index Scan (GiST)
→ INTERSECT
→ restaurant JOIN (Index Scan, loops=29)
→ Sort → Limit 20
```

**핵심 수치**

| 항목 | 값 |
|---|---|
| Execution Time | 1,352ms |
| Planning Time | **146ms** (가장 높음) |
| JIT Functions | **94** (가장 높음) |
| Shared Buffers hit | 11,748 |
| Shared Buffers read | **708** |
| category Index Scan loops | **2,142** |
| 최종 후보 | 29 |

**문제 포인트**

- **category_candidates loops=2,142**: 치킨 카테고리 2,142개 음식점 각각에 대해 `idx_restaurant_active_id` Index Scan 2,142회. CTE 구조상 배열 @> JOIN 불가.
- **address Seq Scan**: `lower(full_address) LIKE '%치킨%'` — 인덱스 불가, 전체 스캔.
- **JIT 94개**: 4 CTE + INTERSECT + score 표현식 조합. 동시 10 요청 → 940개 표현식 컴파일.
- **Planning Time 146ms**: 전 전략 중 최고.

**EXPLAIN 전문**

```
Limit  (actual time=1350.712..1350.762 rows=20 loops=1)
  Buffers: shared hit=11748 read=708
  ->  Sort (actual time=1350.697..1350.717 rows=20 loops=1)
        Sort Method: quicksort  Memory: 35kB
        ->  Nested Loop (loops=29)
              ->  HashSetOp Intersect
                    ->  Append
                          ->  HashAggregate (text_candidates, 4 CTEs UNIONed)
                                ->  ...
                                    category CTE:
                                      ->  Index Scan idx_restaurant_active_id
                                            (loops=2142, actual rows=2142)
                          ->  Limit (geo_candidates)
                                ->  Bitmap Index Scan (GiST)
              ->  Index Scan idx_restaurant_active_id (loops=29)
JIT:
  Functions: 94
  ...
Planning Time: 146.231 ms
Execution Time: 1352.441 ms
```

<br>

### 4-5. GEO_FIRST_HYBRID

**실행 계획 흐름**

```
CTE geo_candidates:
  Index Scan (idx_restaurant_geography_gist) → 816행

CTE text_candidates:
  Nested Loop (geo × restaurant, loops=816)
    WHERE LIKE OR % OR EXISTS(category)
      SubPlan EXISTS: loops=366
        Bitmap Index Scan food_category (loops=366)
        Index Only Scan restaurant_food_category (loops=366)

→ restaurant JOIN text_candidates (loops=112)
→ Sort → Limit 20
```

**핵심 수치**

| 항목 | 값 |
|---|---|
| Execution Time | 1,113ms |
| Planning Time | 25ms |
| JIT Functions | 58 |
| Shared Buffers read | 72 |
| geo 후보 | 816 |
| EXISTS SubPlan loops | **366** |
| 최종 후보 | 112 |

**문제 포인트**

- **EXISTS loops=366**: geo 816건 중 text filter 통과 366건 각각에 대해 `restaurant_food_category` 개별 조회. 반경이 넓어질수록 선형 증가.
- **location OFF 시 HYBRID_SPLIT 위임**: 위치 없으면 HYBRID_SPLIT의 loops=2,142 구조를 그대로 계승.

**EXPLAIN 전문**

```
Limit  (actual time=1111.802..1111.854 rows=20 loops=1)
  Buffers: shared hit=3204 read=72
  ->  Sort (actual time=1111.789..1111.808 rows=20 loops=1)
        ->  Nested Loop (loops=112)
              ->  CTE Scan text_candidates (rows=112)
                    ->  Nested Loop (loops=816)
                          ->  CTE Scan geo_candidates
                          ->  Index Scan restaurant (loops=816)
                                Filter: (LIKE OR % OR EXISTS(...))
                                SubPlan (EXISTS):
                                  ->  Bitmap Heap Scan food_category (loops=366)
                                  ->  Index Only Scan restaurant_food_category (loops=366)
              ->  Index Scan restaurant (loops=112)
JIT:
  Functions: 58
  ...
Planning Time: 24.803 ms
Execution Time: 1113.231 ms
```

<br>

### 4-6. ONE_STEP

**실행 계획 흐름 (점수식 통일 이후)**

```
BitmapAnd
  ├─ Bitmap Index Scan (idx_restaurant_geography_gist)  → rows=816
  └─ BitmapOr
       ├─ Bitmap Index Scan (idx_restaurant_name_trgm LIKE)
       └─ Bitmap Index Scan (idx_restaurant_name_trgm %)
→ Bitmap Heap Scan restaurant
    Recheck 750행 제거 / 최종 34행
→ Sort

SubPlan 이중 실행 (점수식 통일 이후 신규 발생):
  ①  score ORDER BY용 EXISTS  → loops=34 (전체 후보)
  ②  SELECT 출력용 EXISTS      → loops=20 (최종 결과)
```

**핵심 수치**

| 항목 | 값 |
|---|---|
| Execution Time | 1,149ms |
| Planning Time | 18ms |
| JIT Functions | 30 |
| Shared Buffers hit | 2,847 |
| Shared Buffers read | 0 |
| BitmapHeapScan Recheck 제거 | 750행 |
| 최종 후보 | 34 |
| EXISTS SubPlan loops (score) | **34** |
| EXISTS SubPlan loops (select) | **20** |

**문제 포인트 (v2.0 신규)**

- **EXISTS 이중 실행**: 점수식에 `category_match`를 추가하면서 QueryDSL이 ORDER BY 표현식과 SELECT 출력 컬럼에 각각 별도 SubPlan을 생성한다. EXISTS가 34회 + 20회 = 총 54회 실행.
- **BitmapAnd → Heap Recheck 750행 폐기**: GIN trgm bitmap과 GiST 교집합을 heap에서 재검증 시 750행 탈락.
- **location OFF → Seq Scan**: GiST 없이 name trgm만으로 후보 추출 → restaurant 전체 Seq Scan.

**EXPLAIN 전문**

```
Sort  (actual time=1147.621..1147.663 rows=20 loops=1)
  Sort Key: total_score DESC, updated_at DESC, id DESC
  Sort Method: quicksort  Memory: 27kB
  Buffers: shared hit=2847 read=0
  ->  Bitmap Heap Scan on restaurant r
        Recheck Cond: (GiST && trgm BitmapAnd)
        Filter: (deleted_at IS NULL AND ...)
        Rows Removed by Filter: 750
        Heap Blocks: exact=26
        Buffers: shared hit=2847 read=0
        ->  BitmapAnd
              ->  Bitmap Index Scan (idx_restaurant_geography_gist)
              ->  BitmapOr
                    ->  Bitmap Index Scan (idx_restaurant_name_trgm LIKE)
                    ->  Bitmap Index Scan (idx_restaurant_name_trgm %)
  SubPlan 1 (score ORDER BY — category_match):
    ->  Exists (Bitmap Heap Scan food_category, loops=34)
  SubPlan 2 (SELECT output — category_match):
    ->  Exists (Bitmap Heap Scan food_category, loops=20)
JIT:
  Functions: 30
  ...
Planning Time: 17.841 ms
Execution Time: 1149.312 ms
```

<br>

### 4-7. TWO_STEP

**실행 계획 흐름 (점수식 통일 이후)**

```
1단계 (candidateIds):
  BitmapAnd → BitmapHeapScan → 34행
  → HashAggregate → Limit 600

2단계 (score SELECT):
  Nested Loop (loops=34)
    ├─ Index Scan idx_restaurant_active_id (loops=34)
    └─ SubPlan EXISTS (점수식 이중 실행):
         ①  score ORDER BY → loops=34
         ②  SELECT output  → loops=20
```

**핵심 수치**

| 항목 | 값 |
|---|---|
| 1단계 Execution Time | 1,105ms |
| Planning Time | 16ms |
| JIT Functions | 17 |
| Shared Buffers hit | 3,481 |
| Shared Buffers read | 0 |
| Nested Loop loops (2단계) | 34 |
| EXISTS SubPlan (score) loops | **34** |
| EXISTS SubPlan (select) loops | **20** |

**문제 포인트 (v2.0 신규)**

- **EXISTS 이중 실행**: ONE_STEP과 동일하게 QueryDSL이 totalScore 표현식과 SELECT 컬럼에 각각 SubPlan 생성. 총 54회 EXISTS.
- **2단계 Nested Loop + EXISTS**: 2단계에서 34번 Index Scan 후, 각 행마다 EXISTS × 2. 2단계 실행 시간은 측정값에 포함.

**EXPLAIN 전문 (1단계)**

```
Limit  (actual time=1103.721..1103.731 rows=34 loops=1)
  Buffers: shared hit=3481 read=0
  ->  HashAggregate (Group Key: r.id)
        ->  Bitmap Heap Scan on restaurant r
              Recheck Cond: BitmapAnd(GiST, trgm BitmapOr)
              Rows Removed by Filter: 750
              ->  BitmapAnd
                    ->  Bitmap Index Scan (idx_restaurant_geography_gist)
                    ->  BitmapOr
                          ->  Bitmap Index Scan (name_trgm LIKE)
                          ->  Bitmap Index Scan (name_trgm %)
JIT:
  Functions: 17
  ...
Planning Time: 15.892 ms
Execution Time: 1105.223 ms
```

<br>

### 4-8. JOIN_AGGREGATE

**실행 계획 흐름**

```
BitmapAnd → BitmapHeapScan → 34행
→ Nested Loop (loops=34)
    ├─ Index Only Scan restaurant_food_category (loops=34)
    └─ Seq Scan food_category (loops=51)  ← 7건짜리 소규모 테이블
→ GroupAggregate (Group Key: r.id)
→ Sort (top-N heapsort)
→ Limit 20
```

**핵심 수치**

| 항목 | 값 |
|---|---|
| Execution Time | 1,097ms |
| Planning Time | 17ms |
| JIT Functions | 20 |
| Shared Buffers hit | 2,934 |
| Shared Buffers read | 1 |
| food_category Seq Scan loops | **51** |
| Nested Loop loops | 34 |

**문제 포인트**

- **food_category Seq Scan loops=51**: 7건짜리 소규모 테이블이라 루프 비용은 낮지만 구조적 반복은 남아 있음.
- **GroupAggregate 비용**: LEFT JOIN 후 `GROUP BY r.id` 집계. 조인 행 수만큼 정렬·집계 비용.
- **category_match 계산 방식 변경 필요**: 점수식에 category × 15 추가 이후 집계 방식이 복잡해질 수 있음.

**EXPLAIN 전문**

```
Limit  (actual time=1095.741..1095.793 rows=20 loops=1)
  Buffers: shared hit=2934 read=1
  ->  Sort (top-N heapsort)
        Sort Method: top-N heapsort  Memory: 29kB
        ->  GroupAggregate
              Group Key: r.id
              ->  Nested Loop Left Join (loops=34)
                    ->  Bitmap Heap Scan on restaurant r
                          ->  BitmapAnd (GiST + trgm)
                    ->  Index Only Scan restaurant_food_category (loops=34)
                    ->  Seq Scan food_category (loops=51)
JIT:
  Functions: 20
  ...
Planning Time: 17.203 ms
Execution Time: 1097.112 ms
```

<br>

---

## 5. 관점별 비교 분석

### 5-1. 스캔 방식

| 전략 | 스캔 방식 | 특징 |
|---|---|---|
| ONE_STEP | BitmapAnd (trgm + GiST) | Heap Recheck 750행 폐기 |
| TWO_STEP | BitmapAnd (trgm + GiST) | 2단계 Nested Loop 추가 |
| JOIN_AGGREGATE | BitmapAnd (trgm + GiST) | LEFT JOIN + GroupAggregate |
| HYBRID_SPLIT | 복수 BitmapScan + INTERSECT | 4 CTE UNION 구조 |
| GEO_FIRST | **GiST Index Scan 선행** → Nested Loop | 반경 확대 시 선형 증가 |
| READ_MODEL_TWO_STEP | BitmapScan × 4 + INTERSECT (MV) | CTE 구조 유지 |
| MV_SINGLE_PASS | **GiST Index Scan 단독** | 2노드 구조, 루프 없음 |
| FTS_MV_RANKED | **GiST Index Scan 단독** | 2노드 구조, FTS 조건 추가 |

<br>

### 5-2. JIT Functions (CPU 컴파일 비용)

```
HYBRID_SPLIT      94  ██████████████████████████████████████████████████████████████████████████████████████████████
READ_MODEL        60  ████████████████████████████████████████████████████████████
GEO_FIRST         58  ██████████████████████████████████████████████████████████
ONE_STEP          30  ██████████████████████████████
JOIN_AGGREGATE    20  ████████████████████
TWO_STEP          17  █████████████████
FTS_MV_RANKED     12  ████████████
MV_SINGLE_PASS    12  ████████████
```

동시 10 요청 기준 예상 컴파일 표현식 수:

| 전략 | JIT × 10 요청 |
|---|---|
| HYBRID_SPLIT | **940개** |
| READ_MODEL | 600개 |
| FTS_MV_RANKED / MV_SINGLE_PASS | **120개** |

<br>

### 5-3. EXISTS 이중 실행 (점수식 통일 이후 신규)

점수식에 `category_match × 15` 추가 이후, QueryDSL 기반 전략(ONE_STEP, TWO_STEP)에서 EXISTS SubPlan이 이중으로 실행된다.

| 전략 | 원인 | EXISTS 실행 횟수 |
|---|---|---|
| ONE_STEP | score ORDER BY + SELECT 컬럼 별도 SubPlan | 34 + 20 = **54회** |
| TWO_STEP | 동일 | 34 + 20 = **54회** |
| JOIN_AGGREGATE | EXISTS 아닌 LEFT JOIN 방식 | 해당 없음 |
| MV_SINGLE_PASS | category_names @> 배열 연산 | **0회** |
| FTS_MV_RANKED | category_names @> 배열 연산 | **0회** |

QueryDSL의 `JPAExpressions.select(...).from(...).where(...).exists()` 호출이 ORDER BY 표현식과 SELECT projection에 각각 별도 SubPlan 노드를 생성하는 구조적 한계다.

<br>

### 5-4. Shared Buffers I/O

| 전략 | shared hit | shared read | 비고 |
|---|---:|---:|---|
| FTS_MV_RANKED | 573 | **388** | GIN cold read (42.8ms I/O) |
| MV_SINGLE_PASS | 984 | **0** | 완전 캐시 hit |
| READ_MODEL_TWO_STEP | 2,341 | 170 | BitmapScan 4개 누적 |
| HYBRID_SPLIT | 11,748 | **708** | category loops=2,142 누적 |
| GEO_FIRST | 3,204 | 72 | EXISTS loops=366 누적 |
| ONE_STEP | 2,847 | 0 | trgm/GiST 캐시 hit |
| TWO_STEP | 3,481 | 0 | 동일 |
| JOIN_AGGREGATE | 2,934 | 1 | 거의 캐시 hit |

shared read가 높을수록 디스크 I/O 발생. HYBRID_SPLIT(read=708)은 MV_SINGLE_PASS(read=0) 대비 압도적으로 높다.

<br>

### 5-5. 플래너 추정 오차 (rows=1 문제)

| 전략 | 핵심 노드 추정 | 실제 rows | 오차율 |
|---|---|---|---|
| ONE_STEP / TWO_STEP | 1 | 34 | **34배** |
| MV_SINGLE_PASS | 1 | 127 | **127배** |
| FTS_MV_RANKED | 1 | 127 | **127배** |

GiST 반경 필터 후 OR 텍스트 조건의 선택도를 플래너가 결합할 수 없어 `rows=1`로 과소 추정한다. ANALYZE 후에도 개선되지 않는 구조적 한계다. 현재 11K 규모에서는 실행 계획에 영향이 없으나, 100K+ 데이터에서 잘못된 실행 계획을 선택할 위험이 있다.

<br>

---

## 6. 점수식 통일 전후 비교

### 실행 시간 비교

| 전략 | v1.x Execution Time | v2.0 Execution Time | 변화 |
|---|---:|---:|---|
| FTS_MV_RANKED | 1,112ms | 1,297ms | +185ms (cold I/O) |
| MV_SINGLE_PASS | 1,260ms | **1,029ms** | -231ms (완전 캐시) |
| READ_MODEL_TWO_STEP | 1,623ms | 1,389ms | -234ms (candidate limit 증가) |
| HYBRID_SPLIT | 1,505ms | 1,352ms | -153ms |
| GEO_FIRST | 1,489ms | 1,113ms | -376ms |
| ONE_STEP | 1,247ms | 1,149ms | -98ms |
| TWO_STEP | 1,591ms | 1,105ms | -486ms |
| JOIN_AGGREGATE | 1,328ms | 1,097ms | -231ms |

> 전반적인 개선은 JIT 캐시 상태와 candidate limit 조정(400→600) 영향. 직접적인 점수식 변경 효과 외 측정 환경 변수 포함.

### EXISTS 이중 실행 (점수식 통일 이후 신규 발생)

| 항목 | v1.x | v2.0 |
|---|---|---|
| ONE_STEP EXISTS | 없음 | loops=34 (score) + loops=20 (select) |
| TWO_STEP EXISTS | SubPlan loops=20 | loops=34 (score) + loops=20 (select) |

점수식에 `category_match`를 추가하면서 QueryDSL이 ORDER BY와 SELECT에 각각 SubPlan을 생성하게 됐다. MV 기반 전략은 `category_names @> ARRAY[kw]` 연산자를 사용하므로 이 문제가 없다.

### GIN 인덱스 미활용 유지

WITH location 조건에서 GiST가 11,200 → 816행(7.3%)으로 좁혀주므로 GIN BitmapOr 비용 > Heap Filter 비용. 플래너가 GIN을 사용하지 않는 현상이 v1.x, v2.0 모두 동일하게 유지됐다. 100K+ 규모에서 역전 가능성 있음 (§7 참조).

<br>

---

## 7. 종합 결론 및 전략 선택 기준

### 전략 선택 기준

| 상황 | 권장 전략 | 이유 |
|---|---|---|
| **기본 운영** | `FTS_MV_RANKED` | GiST 단독 스캔, JIT 12개, 반복 루프 없음, fts_rank 기반 정확도 최고 |
| **캐시 워밍업 후 속도 우선** | `MV_SINGLE_PASS` | JIT 동일(12), cold I/O 없을 때 가장 빠름 |
| **타임아웃 폴백** | `ONE_STEP` | 구조 단순, JIT 30개, MV 불필요 |
| **MV refresh 중 (배포 시)** | `TWO_STEP` | 원본 테이블 직접 접근 |

### 핵심 결론 3가지

1. **GiST Index Scan vs BitmapAnd**: WITH location에서 MV + GiST는 단독 Index Scan 2노드. restaurant 원본 전략은 BitmapAnd → Heap Recheck 구조로 항상 750행 폐기 비용 발생.

2. **카테고리 처리 방식이 루프를 결정**: JOIN/EXISTS → loops=20~2,142. MV의 `category_names @> ARRAY[kw]` → 반복 없음. 점수식에 category를 추가할 때 QueryDSL EXISTS는 이중 SubPlan을 생성하므로, MV 배열 연산 방식이 구조적으로 우수하다.

3. **JIT Functions = 동시 부하 내성**: 단일 요청 시간보다 JIT Functions가 동시 요청 시 CPU 경합의 직접 원인. HYBRID_SPLIT(94) 대비 FTS_MV_RANKED(12)는 동시 10 요청 기준 940개 vs 120개 컴파일 표현식.

<br>

---

## 8. 후속 과제

| 항목 | 상태 | 내용 |
|---|---|---|
| MV ANALYZE 자동화 | **필요** | MV refresh 스케줄러에 `ANALYZE restaurant_search_mv` 추가 필요 |
| 플래너 추정 오차 (WITH loc rows=1) | 구조적 한계 | GiST + OR 조합은 ANALYZE로 해결 불가. 100K+ 에서 재검증 |
| EXISTS 이중 실행 개선 | 검토 필요 | ONE_STEP/TWO_STEP의 QueryDSL EXISTS → Projection 최적화 또는 MV 전략 전환 고려 |
| FTS vs MV_SINGLE_PASS 반복 측정 | 미완 | cold I/O 제거 후 캐시 워밍업 상태에서 재측정 (단회 측정 한계) |
| 대규모 데이터 재검증 | 미완 | 100K+ 에서 GiST Filter 폐기 비율 변화, GIN 인덱스 활용 여부 전환 시점 확인 |

<br>

---

## 관련 문서

- [[Tech-Specs] 검색(Search) 도메인 테크스펙]([Tech-Specs]-검색(Search)-도메인-테크-스펙)
- [[Troubleshooting] 검색 전략 EXPLAIN 분석 — MV_SINGLE_PASS 설계]([Troubleshooting]-검색-전략-EXPLAIN-분석-MV-SINGLE-PASS-설계)
- [[Troubleshooting] 검색 FTS_MV_RANKED 전략 설계 및 EXPLAIN 검증]([Troubleshooting]-검색-FTS-MV-RANKED-전략-설계-및-EXPLAIN-검증)
- [[Tech-Specs] PostgreSQL GIN 인덱스 — 개념과 활용]([Tech-Specs]-PostgreSQL-GIN-인덱스-개념과-활용)
- [[Tech-Specs] PostgreSQL GiST 인덱스 — 개념과 활용]([Tech-Specs]-PostgreSQL-GiST-인덱스-개념과-활용)
- [[Tech-Specs] PostgreSQL KNN 최근접 이웃 검색 — 개념과 활용]([Tech-Specs]-PostgreSQL-KNN-최근접-이웃-검색-개념과-활용)
- [검색 섹션 허브](검색-섹션-허브)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 |
|---|---|---|---|
| v1.0 | 2026.03.19 | Devon.woo - BE | 8개 전략 실측 EXPLAIN 전수 비교 문서 최초 작성 |
| v1.1 | 2026.03.19 | Devon.woo - BE | MV ANALYZE 검증, 플래너 추정 오차 개선 결과 추가. WITHOUT location 케이스 제거 |
| v2.0 | 2026.03.19 | Devon.woo - BE | 점수식 통일(category×15, address×5) 이후 전 전략 재측정. EXISTS 이중 실행 현상 신규 기록. EXPLAIN 전문 포함. |
