# [Troubleshooting] 검색 FTS_MV_RANKED vs TWO_STEP EXPLAIN 검증

## 배경

v1의 기본 검색 전략은 `TWO_STEP`이었다. v2에서 `FTS_MV_RANKED`로 전환한 핵심 이유는 두 가지다:

1. **JOIN 제거**: TWO_STEP은 카테고리 매칭을 위해 `restaurant_food_category + food_category` JOIN이 필수. FTS_MV_RANKED는 MV에 사전 집계된 `category_names[]` 배열로 처리 → JOIN 없음
2. **CPU 연산량 감소**: JIT Functions(PostgreSQL이 컴파일하는 표현식 수) 68% 감소 → 동시 요청 증가 시 CPU 경합 완화

---

## 테스트 환경

| 항목 | 값 |
|---|---|
| DB | 로컬 Docker PostgreSQL + PostGIS (`tasteam-db`) |
| 데이터 | 11,200건 (`restaurant` 및 `restaurant_search_mv` 동일) |
| `restaurant_food_category` | 15,000건 |
| 키워드 | `치킨` (카테고리 2,142개 음식점 포함) |
| 위치 | lat=37.498, lng=127.027, radius=3,000m |

**GUC 설정:**
```sql
SET work_mem = '64MB';
SET jit = on;
SET jit_above_cost = 0;
SET jit_inline_above_cost = 0;
SET jit_optimize_above_cost = 0;
SET track_io_timing = on;
SET effective_cache_size = '4GB';
SET random_page_cost = 1.0;
SET max_parallel_workers_per_gather = 4;
```

---

## 핵심 비교: JIT Functions (CPU 연산량)

JIT Functions = PostgreSQL이 JIT 컴파일해야 하는 표현식 수. 이 수가 많을수록 첫 요청 CPU 컴파일 오버헤드가 크고, 동시 요청 증가 시 CPU 경합이 커진다.

| 전략 | 키워드 | location | **JIT Functions** | JIT Total | Execution Time |
|---|---|---|---|---|---|
| **TWO_STEP** | 치킨 | ON | **38** | 893ms | 1,127ms |
| **TWO_STEP** | 치킨 | OFF | **35** | 806ms | 975ms |
| **FTS_MV_RANKED** | 치킨 | ON | **12** | 857ms | 1,169ms |
| **FTS_MV_RANKED** | 치킨 | OFF | **8** | 859ms | 1,056ms |

> TWO_STEP → FTS_MV_RANKED: JIT Functions **68% 감소** (WITH loc) / **77% 감소** (WITHOUT loc)

> **주의**: Execution Time에는 JIT 컴파일 시간이 포함된다. JIT 캐시 워밍업 후 실제 쿼리 실행시간은 수십ms 수준으로 감소한다.

---

## TWO_STEP EXPLAIN 상세

### Case A: TWO_STEP — 치킨, WITH location

```
Execution Time: 1,127ms
JIT Functions: 38 / JIT Total: 893ms
Buffers: shared hit=1,054, read=41 / I/O: 3.693ms

실행 계획:
Limit
 └─ Result (score 재계산)
      └─ Sort quicksort (29kB)
           └─ Nested Loop (Inner Unique: true)
                ├─ HashAggregate (Group Key: r2.id, 34행)
                │    └─ Limit 200
                │         └─ Sort quicksort (27kB)
                │              └─ Index Scan idx_restaurant_geography_gist
                │                   Index Cond: geography && _st_expand(target, 3000)
                │                   Filter: deleted_at IS NULL AND (LIKE OR similarity >= 0.3) AND ST_DWithin
                │                   Rows Removed by Filter: 782 / Result: 34행
                └─ Index Scan idx_restaurant_active_id (loops=34)
SubPlan 1 (EXISTS category check):
  Nested Loop (loops=20)
    → Index Only Scan restaurant_food_category (loops=20)
    → Memoize food_category (hits=15, misses=7)
```

**포인트:**
- 1단계 GiST Index Scan → 34행 후보 추출
- 2단계 `idx_restaurant_active_id`로 34번 Index Scan (loops=34)
- 최종 20행에 대해 `EXISTS SubPlan` 20회 실행 → `restaurant_food_category` JOIN 반복
- JIT 38개: 2단계 점수식 재계산 + EXISTS 서브쿼리 + Nested Loop 표현식

### Case B: TWO_STEP — 치킨, WITHOUT location

```
Execution Time: 975ms
JIT Functions: 35 / JIT Total: 806ms
Buffers: shared hit=829, read=326 / I/O: 21.067ms

실행 계획:
Limit
 └─ Result
      └─ Sort top-N heapsort (27kB)
           └─ Nested Loop (loops=200)
                ├─ HashAggregate
                │    └─ Limit 200
                │         └─ Sort top-N heapsort (48kB)
                │              └─ Seq Scan restaurant
                │                   Filter: deleted_at IS NULL AND (LIKE OR similarity >= 0.3)
                │                   Rows Removed: 10,200 / Result: 1,000행
                └─ Index Scan idx_restaurant_active_id (loops=200)
SubPlan 2 (hashed, category ID 사전 수집):
  Nested Loop (2,142행)
    → Index Scan food_category (1행, lower(name) = '치킨')
    → Index Only Scan restaurant_food_category (2,142행)
```

**포인트:**
- 위치 조건 없이 `restaurant` 전체 Seq Scan (11,200건)
- `Nested Loop` loops=200 → `idx_restaurant_active_id` 200회 Index Scan
- `hashed SubPlan`: `restaurant_food_category` 2,142건 전체 조회 후 해시 테이블 구성
- `read=326`: 원본 테이블 + `restaurant_food_category` 테이블 I/O

---

## FTS_MV_RANKED EXPLAIN 상세

### Case C: FTS_MV_RANKED — 치킨, WITH location

```
Execution Time: 1,169ms
JIT Functions: 12 / JIT Total: 857ms
Buffers: shared hit=606, read=370 / I/O: 37.095ms

실행 계획:
Limit
 └─ Subquery Scan
      └─ Limit
           └─ Sort quicksort (41kB)
                └─ Index Scan idx_restaurant_search_mv_geography_active
                     Index Cond: geography(location) && _st_expand(target, 3000)
                     Filter: (LIKE OR % OR @@ OR @>) AND ST_DWithin
                     Rows Removed by Filter: 689 / Result: 127행
```

**포인트:**
- **2개 노드**만으로 실행 (Index Scan → Sort)
- `category_names @> ARRAY['치킨']` — JOIN 없이 MV 배열 연산
- `read=370`: MV가 디스크에 있어 I/O가 더 많으나, Heap Fetch 없이 인덱스만 활용
- JIT 12개: 단일 CTE 점수식만 컴파일

### Case D: FTS_MV_RANKED — 치킨, WITHOUT location

```
Execution Time: 1,056ms
JIT Functions: 8 / JIT Total: 859ms
Buffers: shared hit=382, read=142 / I/O: 14.608ms

실행 계획:
Limit
 └─ Subquery Scan
      └─ Limit
           └─ Sort top-N heapsort (69kB)
                └─ Seq Scan restaurant_search_mv
                     Filter: (LIKE OR % OR @@ OR @>)
                     Rows Removed: 8,248 / Result: 2,952행
```

**포인트:**
- MV Seq Scan이지만 `restaurant_food_category` JOIN 없음
- JIT 8개 (위치 없어 거리 계산식 제외)
- `read=142` — TWO_STEP without loc(`read=326`) 대비 **I/O 56% 감소**

---

## JOIN 제거 효과

TWO_STEP이 카테고리를 처리하는 방식과 FTS_MV_RANKED의 방식 비교:

| 항목 | TWO_STEP | FTS_MV_RANKED |
|---|---|---|
| 카테고리 조회 방식 | `EXISTS (SELECT 1 FROM restaurant_food_category JOIN food_category ...)` | `mv.category_names @> ARRAY[:kw]::text[]` |
| 테이블 접근 | `restaurant` + `restaurant_food_category` + `food_category` | `restaurant_search_mv` (단일) |
| WITH loc SubPlan | `EXISTS loops=20` (페이지 결과 행마다 반복) | 없음 |
| WITHOUT loc SubPlan | `hashed SubPlan` (2,142건 사전 JOIN) | 없음 |
| MV 사전 집계 | ❌ (매 쿼리마다 JOIN) | ✅ (`array_agg(DISTINCT lower(fc.name))`) |

**핵심**: FTS_MV_RANKED는 `restaurant_food_category` 테이블을 **전혀 접근하지 않는다.** 카테고리 데이터는 MV 생성 시 `category_names TEXT[]`로 사전 집계되어 있다.

---

## 실행 계획 복잡도 비교

| 전략 | 주요 실행 노드 | SubPlan | Nested Loop loops | 테이블 수 |
|---|---|---|---|---|
| TWO_STEP (with loc) | Index Scan → Sort → HashAggregate → **Nested Loop** → Sort | EXISTS (20회) | loops=34 + loops=20 | 3개 |
| TWO_STEP (without loc) | Seq Scan → Sort → **Nested Loop** → Sort | hashed (2,142건) | loops=200 | 3개 |
| **FTS_MV_RANKED (with loc)** | **Index Scan → Sort** | 없음 | 없음 | **1개** |
| **FTS_MV_RANKED (without loc)** | **Seq Scan → Sort** | 없음 | 없음 | **1개** |

---

## v1~v2 전략 종합 비교

동일 데이터(11.2K) 기준 측정값 + v1 EXPLAIN 문서(10K) 참고:

| 전략 | 데이터 | JIT Functions | Execution Time (with loc) | SubPlan/JOIN | Seq Scan (without loc) |
|---|---|---|---|---|---|
| HYBRID_SPLIT_CANDIDATES | 10K | 81 | 2,384ms | EXISTS 1회 | ✅ |
| READ_MODEL_TWO_STEP | 10K | 60 | 2,302ms | 없음 (MV) | ✅ |
| GEO_FIRST_HYBRID | 10K | 46 | 1,807ms | EXISTS 6회 | — |
| MV_SINGLE_PASS | 10K | 12 | 1,402ms | 없음 (MV) | ✅ |
| **TWO_STEP** | **11.2K** | **38** | **1,127ms** | **EXISTS (loops)** | **✅** |
| **FTS_MV_RANKED** | **11.2K** | **12** | **1,169ms** | **없음 (MV)** | **✅** |

> TWO_STEP과 FTS_MV_RANKED의 Execution Time 차이는 42ms로 미미하나, JIT Functions(CPU)는 38 → 12로 3배 차이.

---

## FTS_MV_RANKED 이점 요약

| 이점 | 내용 |
|---|---|
| **CPU 연산량 68% 감소** | JIT Functions: TWO_STEP 38개 → FTS_MV_RANKED 12개 |
| **JOIN 제거** | `restaurant_food_category + food_category` 접근 완전 제거 |
| **실행 계획 단순화** | 7+ 노드 → 2 노드 (Index Scan + Sort) |
| **카테고리 스코어 반영** | TWO_STEP은 카테고리를 WHERE만, FTS_MV_RANKED는 `× 15` 스코어 포함 |
| **FTS 관련도** | `ts_rank_cd × 25` — 단어 빈도·위치·밀도 기반 관련도 점수 |
| **I/O 감소 (without loc)** | `read=326` → `read=142` (56% 감소) |

---

## 트레이드오프

| 상황 | TWO_STEP | FTS_MV_RANKED |
|---|---|---|
| **위치 ON + 반경 좁음** | GiST + SubPlan EXISTS | GiST Index Scan 단독 — **FTS_MV_RANKED 우위** |
| **위치 OFF** | Seq Scan + hashed SubPlan (2,142건) | Seq Scan 단독 — **FTS_MV_RANKED 우위** |
| **MV staleness** | 원본 테이블 직접 접근 → 항상 최신 | 15분 refresh — 신규 음식점 지연 가능 |
| **동시 부하** | JIT 38개 × 요청 수 → CPU 경합 | JIT 12개 × 요청 수 → **CPU 경합 완화** |
| **검색 정확도** | 카테고리 WHERE만 | 카테고리 + FTS + 주소 스코어 반영 — **FTS_MV_RANKED 우위** |

---

## 권장 결론

1. **위치 기반 검색**: `FTS_MV_RANKED` — GiST Index Scan + JOIN 없음 + JIT 12개
2. **전국 검색**: `FTS_MV_RANKED` 유지 — TWO_STEP 대비 I/O 56% 감소, JOIN 제거
3. **타임아웃 폴백**: `ONE_STEP` — 3초 초과 시 자동 전환

**동시 부하 상황에서의 이점**: TWO_STEP은 JIT 38개로 CPU 컴파일 비용이 높아 동시 요청 증가 시 CPU 경합이 커진다. FTS_MV_RANKED는 JIT 12개로 동일 CPU 자원에서 더 많은 동시 요청을 처리할 수 있다.

### 후속 측정 계획

- [ ] 1~5만 건 규모에서 TWO_STEP vs FTS_MV_RANKED JIT Functions 재측정
- [ ] 동시 요청 부하 테스트 (k6/wrk) — CPU 사용률 비교
- [ ] WITHOUT location에서 `UNION ALL` 분리 시 GIN 인덱스 활성화 가능성 검토
- [ ] JIT 캐시 워밍업 후 net execution time 측정

---

## 관련 문서

- [[Tech-Specs] 검색(Search) 도메인 테크스펙 v2.2]([Tech-Specs]-검색(Search)-도메인-테크-스펙)
- [[Troubleshooting] 검색 전략 EXPLAIN 분석 — MV_SINGLE_PASS 설계]([Troubleshooting]-검색-전략-EXPLAIN-분석-MV-SINGLE-PASS-설계)
- [[Troubleshooting] 검색 쿼리 구현본 EXPLAIN 검증]([Troubleshooting]-검색-쿼리-구현본-EXPLAIN-검증)
- [[Troubleshooting] 검색 500 — PostgreSQL NULL 커서 파라미터 타입 추론 실패]([Troubleshooting]-검색-500-PostgreSQL-NULL-커서-파라미터-타입-추론-실패)
