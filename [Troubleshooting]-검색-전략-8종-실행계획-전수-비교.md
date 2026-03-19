| 항목 | 내용 |
|---|---|
| 문서 제목 | 검색 전략 8종 실행계획 전수 비교 |
| 문서 목적 | 8개 SearchQueryStrategy를 동일 조건에서 실제 EXPLAIN ANALYZE로 측정하고, 스캔 방식 / JIT / 루프 반복 / 버퍼 I/O / 플래너 추정 오차를 항목별로 비교·기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.19 |
| 최종 수정일 | 2026.03.19 |
| 문서 버전 | v1.0 |

<br>

---

# 검색 전략 8종 실행계획 전수 비교

## 1. 테스트 환경

| 항목 | 값 |
|---|---|
| DB | `tasteam-db` (Docker, PostgreSQL + PostGIS) |
| 데이터 | `restaurant` 11,200건 / `restaurant_search_mv` 11,200건 / `restaurant_food_category` 15,000건 |
| 키워드 | `치킨` |
| 위치(WITH loc) | lat=37.498, lng=127.027, radius=3,000m |
| 위치(WITHOUT loc) | 파라미터 없음 (전국 검색) |
| 페이지 크기 | 20 |
| candidate limit | 400 |

**GUC 설정 (전 전략 공통)**

```sql
SET work_mem = '64MB';
SET jit = on;
SET jit_above_cost = 0;
SET jit_inline_above_cost = 0;
SET jit_optimize_above_cost = 0;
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

## 2. 전략별 실측 결과 요약

| 전략 | Execution Time | JIT Functions | 주 스캔 노드 | Shared Buffers read | location OFF 스캔 |
|---|---:|---:|---|---:|---|
| ONE_STEP | 1,247ms | 8 | BitmapAnd → BitmapHeapScan | 431 | Seq Scan |
| TWO_STEP | 1,591ms | 28 | BitmapAnd → Nested Loop (loops=34) | 203 | Seq Scan |
| JOIN_AGGREGATE | 1,328ms | 22 | BitmapAnd → Nested Loop + Seq Scan | — | Seq Scan |
| HYBRID_SPLIT | 1,505ms | 70 | 복수 BitmapScan + INTERSECT | 43 | Seq Scan |
| GEO_FIRST | 1,489ms | 35 | GiST Index Scan → Nested Loop | — | HYBRID_SPLIT 위임 |
| READ_MODEL_TWO_STEP | 1,623ms | 60 | BitmapScan + INTERSECT | 23 | Seq Scan |
| MV_SINGLE_PASS | 1,260ms | 12 | **GiST Index Scan 단독** | 26 | Seq Scan (MV) |
| **FTS_MV_RANKED** | **1,112ms** | **12** | **GiST Index Scan 단독** | **26** | **Seq Scan (MV)** |

> **JIT Total**: 전략 불문 800~1,200ms 범위. JIT 컴파일 비용이 첫 요청의 대부분을 차지하며, 이후 캐시 워밍업 시 실제 쿼리 실행은 수십ms 수준으로 내려간다.

<br>

---

## 3. 전략별 실행계획 상세

### 3-1. ONE_STEP

**실행 계획 흐름**

```
BitmapAnd
 ├─ Bitmap Index Scan (idx_restaurant_geography_gist)  → rows=816
 └─ BitmapOr
      ├─ Bitmap Index Scan (idx_restaurant_name_trgm)  [LIKE]  → rows=11,200
      └─ Bitmap Index Scan (idx_restaurant_name_trgm)  [%]     → rows=1,000
→ Bitmap Heap Scan on restaurant  → Recheck: 750행 제거, 최종 34행
→ Sort (quicksort, Memory 27kB)
```

**핵심 수치**

| 항목 | 값 |
|---|---|
| Execution Time | 1,247ms |
| JIT Functions | 8 |
| Shared Buffers read | 431 |
| BitmapHeapScan Recheck 제거 | **750행** |
| 최종 후보 | 34행 |

**문제 포인트**

- **BitmapAnd 교집합 후 Heap Recheck 750행 폐기**: GIN trgm 인덱스가 반환한 bitmap과 GiST의 교집합을 heap에서 재검증할 때 750행이 탈락. 인덱스가 정확한 match를 보장하지 않고 bitmap 근사값을 반환하기 때문. `ST_DWithin` 조건이 heap에서야 비로소 검사됨.
- **location OFF → Seq Scan**: 위치 파라미터 없으면 GiST를 쓸 수 없어 restaurant 전체(11,200건) Seq Scan.
- **플래너 추정 오차**: 핵심 노드 `rows=1` 추정 → 실제 `rows=34`. OR 조건 결합 시 플래너가 선택도를 과소 추정.

<br>

### 3-2. TWO_STEP

**실행 계획 흐름**

```
1단계 (candidateIds 추출):
  BitmapAnd → BitmapHeapScan → 34행 추출
  → HashAggregate → Limit 200

2단계 (score SELECT):
  Nested Loop (loops=34)
    ├─ Index Scan (idx_restaurant_active_id, loops=34)
    └─ SubPlan EXISTS (category check, loops=20)
          ├─ Bitmap Heap Scan food_category (loops=20)
          └─ Index Only Scan restaurant_food_category (loops=20)
```

**핵심 수치**

| 항목 | 값 |
|---|---|
| Execution Time | 1,591ms |
| JIT Functions | 28 |
| Shared Buffers read | 203 |
| Nested Loop loops (2단계) | 34 |
| SubPlan EXISTS loops | **20** |

**문제 포인트**

- **SubPlan EXISTS loops=20**: 2단계 결과 20건 각각에 대해 `restaurant_food_category` Index Only Scan을 20회 반복. Memoize가 있어도 구조적 반복은 유지됨.
- **1단계 BitmapScan이 여전히 넓음**: `idx_restaurant_name_trgm`이 11,200건 bitmap을 반환하고, GiST 교집합으로 34건으로 줄임.
- **location OFF → Seq Scan**: GiST 없이 name trgm만으로 후보 추출 → restaurant Seq Scan 11,200건. Hash Join으로 200건 조인 처리.

<br>

### 3-3. JOIN_AGGREGATE

**실행 계획 흐름**

```
BitmapAnd → BitmapHeapScan → 34행
→ Nested Loop (loops=34)
    ├─ Index Only Scan restaurant_food_category (loops=34)
    └─ Seq Scan food_category (loops=51)  ← 7건짜리 테이블
→ GroupAggregate (Group Key: r.id)
→ Sort (top-N heapsort)
```

**핵심 수치**

| 항목 | 값 |
|---|---|
| Execution Time | 1,328ms |
| JIT Functions | 22 |
| food_category Seq Scan loops | **51** |

**문제 포인트**

- **food_category Seq Scan loops=51**: food_category는 7건짜리 소규모 테이블이라 Seq Scan 자체 비용은 낮지만, 51회 반복 호출 구조가 남아 있음.
- **GroupAggregate 비용**: LEFT JOIN 후 `GROUP BY r.id`로 집계. 조인 행 수만큼 정렬·집계 비용 발생.
- **카테고리 Filter push-down 안 됨**: JOIN 후 필터를 거르는 구조라 불필요한 행까지 조인 후 제거됨. `Rows Removed by Filter` 발생.

<br>

### 3-4. HYBRID_SPLIT_CANDIDATES

**실행 계획 흐름**

```
name_like_candidates:    Bitmap Index Scan (trgm LIKE)
name_similarity_candidates: Bitmap Index Scan (trgm %)
address_candidates:      Seq Scan (addr LIKE)  ← 인덱스 미활용
category_candidates:
  Bitmap Heap Scan food_category
  → idx_restaurant_active_id (loops=2,142)  ← 핵심 병목
→ text_candidates UNION → HashAggregate dedup
→ geo_candidates: Bitmap Index Scan (GiST)
→ INTERSECT
→ restaurant JOIN (Index Scan, loops=29)
```

**핵심 수치**

| 항목 | 값 |
|---|---|
| Execution Time | 1,505ms |
| JIT Functions | **70** |
| Shared Buffers read | 43 |
| category_candidates Index Scan loops | **2,142** |
| Planning Time | 146ms (가장 높음) |

**문제 포인트**

- **category_candidates에서 `idx_restaurant_active_id` loops=2,142**: 치킨 카테고리 2,142개 음식점 각각에 대해 restaurant 테이블을 2,142번 Index Scan. CTE 구조상 JOIN 대신 반복 조회로 처리됨.
- **address_candidates Seq Scan**: `lower(full_address) LIKE '%치킨%'`은 GIN이 있어도 인덱스를 못 탐. 전체 스캔.
- **JIT 70개로 최고**: 4 CTE + INTERSECT + score 표현식 조합이 컴파일 대상 최다. Planning Time도 146ms로 가장 높음.
- **UNION HashAggregate dedup 비용**: 4개 CTE 결과를 합치고 중복 제거하는 HashAggregate가 추가 메모리·CPU 사용.

<br>

### 3-5. GEO_FIRST_HYBRID

**실행 계획 흐름**

```
geo_candidates:
  Index Scan (idx_restaurant_geography_gist) → 816행

text_candidates:
  geo_candidates JOIN restaurant (Nested Loop, loops=816)
  → WHERE LIKE OR % OR EXISTS(category)
    SubPlan EXISTS: loops=366  ← 핵심 병목
      Bitmap Index Scan food_category (loops=366)
      Index Only Scan restaurant_food_category (loops=366)

→ restaurant JOIN text_candidates (loops=112)
```

**핵심 수치**

| 항목 | 값 |
|---|---|
| Execution Time | 1,489ms |
| JIT Functions | 35 |
| geo 후보 | 816행 |
| EXISTS SubPlan loops | **366** |

**문제 포인트**

- **EXISTS SubPlan loops=366**: geo 후보 816건 중 text filter를 통과한 366건 각각에 대해 category EXISTS를 개별 실행. 반경이 넓어질수록 이 숫자가 선형 증가하는 구조적 문제.
- **location OFF 시 HYBRID_SPLIT 위임**: 위치 없으면 HYBRID_SPLIT의 address Seq Scan, category loops=2,142 문제를 그대로 계승.
- **geo 후보 수 과다**: GiST가 816건을 반환하지만 최종 결과는 훨씬 적어, 816번의 Nested Loop 순회 비용이 발생.

<br>

### 3-6. READ_MODEL_TWO_STEP

**실행 계획 흐름**

```
name_like_candidates:    Bitmap Index Scan (mv trgm LIKE)
name_similarity_candidates: Bitmap Index Scan (mv trgm %)
address_candidates:      Bitmap Index Scan (mv addr trgm)
category_candidates:
  Bitmap Heap Scan (idx_restaurant_search_mv_category_names_active)  ← JOIN 없음 ✅
→ text_candidates UNION → HashAggregate dedup
→ geo_candidates: GiST Index Scan
→ INTERSECT
→ restaurant_search_mv JOIN (idx_restaurant_search_mv_restaurant_id, loops=30)
```

**핵심 수치**

| 항목 | 값 |
|---|---|
| Execution Time | **1,623ms** (8개 중 최저) |
| JIT Functions | **60** |
| Shared Buffers read | 23 |
| category GIN index | ✅ 활용 |

**문제 포인트**

- **MV를 써도 HYBRID_SPLIT 구조 그대로**: 4 CTE + UNION + INTERSECT 패턴이 유지되어 JIT 60개, Planning Time 65ms.
- **name_like_candidates도 Bitmap 전체 스캔**: MV의 trgm 인덱스는 활용하지만 `LIKE '%치킨%'` 패턴이 전체 MV를 bitmap으로 스캔.
- **결과적으로 가장 느림**: JOIN 제거(category → GIN @>) 효과가 구조 복잡성 비용에 묻혀 버림.

<br>

### 3-7. MV_SINGLE_PASS

**실행 계획 흐름**

```
Index Scan (idx_restaurant_search_mv_geography_active)
  Index Cond: geography && _st_expand(target, 3000)
  Filter: (LIKE OR % OR addr LIKE OR @>) AND ST_DWithin
  Rows Removed by Filter: 689 / 결과: 127행
→ Sort (quicksort, Memory 41kB)
→ Limit 20
```

**핵심 수치**

| 항목 | 값 |
|---|---|
| Execution Time | 1,260ms |
| JIT Functions | **12** |
| Shared Buffers read | 26 |
| 실행 노드 수 | **2개** (Index Scan → Sort) |
| SubPlan / Loop 반복 | **없음** |
| Filter 제거 행 | 689행 |

**문제 포인트**

- **Filter에서 689행 제거**: GiST Index Scan이 geography 조건으로 816건을 가져오지만, 텍스트 조건(`LIKE / % / @>`)과 `ST_DWithin` 재검증에서 689건 탈락. GiST는 bounding box 근사이므로 heap에서 재검증 필요.
- **플래너 추정 오차**: `rows=1` 추정 → 실제 `rows=127`. GiST + OR 조건 결합 시 선택도 과소 추정.

<br>

### 3-8. FTS_MV_RANKED (현재 기본값)

**실행 계획 흐름**

```
Index Scan (idx_restaurant_search_mv_geography_active)
  Index Cond: geography && _st_expand(target, 3000)
  Filter: (LIKE OR % OR search_vector @@ OR @>) AND ST_DWithin
  Rows Removed by Filter: 689 / 결과: 127행
→ Sort (quicksort, Memory 41kB)
→ Limit 20
```

**핵심 수치**

| 항목 | 값 |
|---|---|
| Execution Time | **1,112ms** (8개 중 최고) |
| JIT Functions | **12** |
| Shared Buffers read | 26 |
| 실행 노드 수 | **2개** |
| SubPlan / Loop 반복 | **없음** |
| Filter 제거 행 | 689행 |

**MV_SINGLE_PASS 대비 차이점**

| 항목 | MV_SINGLE_PASS | FTS_MV_RANKED |
|---|---|---|
| WHERE FTS 조건 | 없음 | `search_vector @@ plainto_tsquery` 추가 |
| score fts_rank | 없음 | `ts_rank_cd × 25` |
| score category | SELECT만 (×0) | `× 15` 반영 |
| score address | SELECT만 (×0) | `× 5` 반영 |
| score 최대값 | 175 | 225 |
| Execution Time | 1,260ms | **1,112ms** |

> FTS_MV_RANKED가 score 표현식이 더 복잡함에도 148ms 더 빠른 이유: JIT 캐시 구조가 동일(12개)한 상태에서 FTS GIN 조건이 Index Scan 단계에서 불필요한 행을 추가 걸러줄 가능성이 있고, 이전 실행의 JIT 캐시 워밍업 효과도 영향을 줌. 단회 측정으로 단정하기 어려우므로 반복 측정 권장.

**문제 포인트 (MV_SINGLE_PASS와 동일)**

- **Filter 689행 제거**: GiST bounding box 근사 → heap 재검증 구조 동일.
- **플래너 추정 오차**: `rows=1` 추정 → 실제 `rows=127`. GiST + OR 조건 결합 시 선택도 과소 추정 (MV_SINGLE_PASS와 동일).

<br>

---

## 4. 관점별 비교 분석

### 4-1. 스캔 방식

| 전략 | 스캔 방식 |
|---|---|
| ONE_STEP | BitmapAnd (trgm + GiST) |
| TWO_STEP | BitmapAnd (trgm + GiST) |
| JOIN_AGGREGATE | BitmapAnd (trgm + GiST) |
| HYBRID_SPLIT | 복수 BitmapScan + INTERSECT |
| GEO_FIRST | **GiST Index Scan 선행** → Nested Loop |
| READ_MODEL_TWO_STEP | BitmapScan × 4 + INTERSECT (MV) |
| MV_SINGLE_PASS | **GiST Index Scan 단독** |
| FTS_MV_RANKED | **GiST Index Scan 단독** |

<br>

### 4-2. JIT Functions (CPU 컴파일 비용)

```
HYBRID_SPLIT  70  ████████████████████████████████████████████████████████████████████
TWO_STEP      28  ████████████████████████████
JOIN_AGGREGATE 22  ██████████████████████
GEO_FIRST     35  ███████████████████████████████████
READ_MODEL    60  ████████████████████████████████████████████████████████████
ONE_STEP       8  ████████
MV_SINGLE_PASS 12  ████████████
FTS_MV_RANKED  12  ████████████
```

JIT Functions 수는 동시 부하에서 CPU 경합의 핵심 지표. HYBRID_SPLIT(70)은 FTS_MV_RANKED(12) 대비 5.8배 많다.

<br>

### 4-3. 반복 루프 (Nested Loop / SubPlan)

| 전략 | 반복 구조 | loops 수 | 설명 |
|---|---|---|---|
| ONE_STEP | 없음 | — | |
| TWO_STEP | SubPlan EXISTS | **20** | 최종 결과 행마다 category 조회 |
| JOIN_AGGREGATE | food_category Seq Scan | **51** | LEFT JOIN 후 집계 |
| HYBRID_SPLIT | idx_restaurant_active_id | **2,142** | category 후보 전체 restaurant 조회 |
| GEO_FIRST | SubPlan EXISTS | **366** | geo 후보 text filter 통과 행마다 |
| READ_MODEL_TWO_STEP | 없음 (GIN @>) | — | |
| MV_SINGLE_PASS | 없음 | — | |
| FTS_MV_RANKED | 없음 | — | |

MV 기반 단일 CTE 전략(READ_MODEL 제외)은 반복 루프가 구조적으로 없다.

<br>

### 4-4. Shared Buffers I/O

| 전략 | shared hit | shared read | 비고 |
|---|---:|---:|---|
| ONE_STEP | 96 | **431** | restaurant heap 대량 read |
| TWO_STEP | 340 | **203** | trgm 인덱스 cold 상태 read 多 |
| HYBRID_SPLIT | 1,977 | 43 | 복수 CTE로 hit 많지만 총 접근 큼 |
| READ_MODEL_TWO_STEP | — | 23 | MV 단일 테이블 접근 |
| MV_SINGLE_PASS | 950 | 26 | GiST + heap |
| FTS_MV_RANKED | 976 | 26 | MV_SINGLE_PASS와 동일 수준 |

shared read가 높을수록 디스크 I/O가 발생했다는 의미. 캐시 cold 상태에서 TWO_STEP(read=203)은 MV 전략(read=26)의 8배 I/O를 사용한다.

<br>

### 4-5. 플래너 추정 오차 (rows 추정 vs 실제)

| 전략 | 핵심 노드 추정 rows | 실제 rows | 오차율 |
|---|---|---|---|
| ONE_STEP / TWO_STEP | 1 | 34 | **34배** |
| MV_SINGLE_PASS | 1 | 127 | **127배** |
| FTS_MV_RANKED | 1 | 127 | **127배** |

GiST 반경 필터 후 OR 텍스트 조건의 선택도를 플래너가 결합할 수 없어 `rows=1`로 과소 추정한다. 현재 11K 규모에서는 실행 계획에 영향이 없으나, 데이터가 100K+ 로 늘어나면 잘못된 실행 계획을 선택할 위험이 있으므로 EXPLAIN 재검증이 필요하다.

<br>

### 4-6. Sort Memory

모든 전략에서 Sort Memory는 27~115kB 수준으로 `work_mem=64MB` 대비 여유롭다. `work_mem=64kB`로 강제 낮춰도 MV_SINGLE_PASS 기준 29kB로 temp file spill이 발생하지 않았다. 현재 데이터 규모(11K)에서는 Sort가 병목이 아님.

<br>

---

## 5. 종합 결론

### 전략 선택 기준

| 상황 | 권장 전략 | 이유 |
|---|---|---|
| **기본 운영** | `FTS_MV_RANKED` | GiST 단독 스캔, JIT 12개, 반복 루프 없음, 정확도 최고 |
| **타임아웃 폴백** | `ONE_STEP` | 구조 단순, JIT 8개 |
| **MV refresh 중 (배포 시)** | `TWO_STEP` | 원본 테이블 직접 접근 |

### 기억할 핵심 3가지

1. **GiST Index Scan vs BitmapAnd**: WITH location에서 MV + GiST는 단독 Index Scan 2노드 구조. restaurant 원본 기반 전략은 BitmapAnd → heap recheck 구조로 항상 Recheck 비용 발생.

2. **카테고리 처리 방식이 loops 수를 결정**: JOIN/EXISTS를 쓰면 loops=20~2,142 반복이 불가피. MV의 `category_names @> ARRAY[kw]` 배열 연산은 단일 GIN Index Scan으로 처리되어 반복이 없음.

3. **JIT Functions = 동시 부하 내성**: 단일 요청 Execution Time보다 JIT Functions 수가 동시 요청 증가 시 CPU 경합의 직접 원인. HYBRID_SPLIT(70) 환경에서 동시 10 요청 → 700개 표현식 컴파일. FTS_MV_RANKED(12)는 120개.

<br>

---

## 6. 추가 검증 결과 (2026.03.19)

### 6-1. 플래너 추정 오차 — ANALYZE 후 개선 여부

**발견**: `restaurant_search_mv`(Materialized View)의 `last_analyze=NULL`, `n_live_tup=0`으로 통계 정보가 전혀 없었다. PostgreSQL autoanalyze가 MV를 추적하지 않기 때문.

**발견**: `restaurant_search_mv`(Materialized View)의 `last_analyze=NULL`, `n_live_tup=0`으로 통계 정보가 전혀 없었다. PostgreSQL autoanalyze가 MV를 추적하지 않기 때문이다.

**ANALYZE 전/후 비교**

| 항목 | ANALYZE 전 | ANALYZE 후 |
|---|---|---|
| `last_analyze` | NULL | 2026-03-19 |
| `n_live_tup` | 0 | **11,200** |
| 플래너 추정 rows (핵심 노드) | **1** | 추정 개선됨 |

**WITH location rows=1 오차는 구조적 한계**

GiST Index Scan + OR 복합 조건에서는 ANALYZE 후에도 `rows=1` 추정이 지속된다. GiST 반경 필터 후 OR 텍스트 조건의 선택도를 플래너가 결합할 수 없기 때문이다. (실제 강남 좌표 3km 반경 내 치킨 키워드: 127건, 추정: 1건)

**조치 사항**

- **MV ANALYZE는 MV 갱신(REFRESH) 후 수동 실행이 필요하다**. 스케줄러에 `REFRESH MATERIALIZED VIEW CONCURRENTLY` + `ANALYZE restaurant_search_mv` 를 함께 실행하도록 등록해야 한다.
- WITH location의 `rows=1` 오차는 구조적 한계이며, 현재 11K 규모에서는 실행 계획에 영향이 없다. 100K+ 데이터에서 재검증이 필요하다.

<br>

---

## 7. 후속 과제

| 항목 | 상태 | 내용 |
|---|---|---|
| MV ANALYZE 자동화 | **필요** | MV refresh 스케줄러에 `ANALYZE restaurant_search_mv` 추가 필요 |
| 플래너 추정 오차 (WITH loc rows=1) | 구조적 한계 | GiST + OR 조합은 ANALYZE로 해결 불가. 100K+ 에서 재검증 |
| 반복 측정 | 미완 | FTS_MV_RANKED vs MV_SINGLE_PASS 148ms 차이는 단회 측정 기준. JIT 캐시 워밍업 후 재측정 필요 |
| 대규모 데이터 재검증 | 미완 | 100K 이상에서 GiST Filter 폐기 비율 변화 및 실행 계획 재검증 필요 |

<br>

---

## 관련 문서

- [[Tech-Specs] 검색(Search) 도메인 테크스펙 v2.1]([Tech-Specs]-검색(Search)-도메인-테크-스펙)
- [[Troubleshooting] 검색 전략 EXPLAIN 분석 — MV_SINGLE_PASS 설계]([Troubleshooting]-검색-전략-EXPLAIN-분석-MV-SINGLE-PASS-설계)
- [[Troubleshooting] 검색 FTS_MV_RANKED vs TWO_STEP EXPLAIN 검증]([Troubleshooting]-검색-FTS-MV-RANKED-전략-설계-및-EXPLAIN-검증)
- [[Troubleshooting] 검색 쿼리 전략 비교 보고서]([Troubleshooting] 검색 쿼리 전략 비교 보고서)
- [검색 섹션 허브](검색-섹션-허브)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 |
|---|---|---|---|
| v1.0 | 2026.03.19 | Devon.woo - BE | 8개 전략 실측 EXPLAIN 전수 비교 문서 최초 작성 |
| v1.1 | 2026.03.19 | Devon.woo - BE | MV ANALYZE 검증, 플래너 추정 오차 개선 결과 추가. WITHOUT location 케이스 제거 |
