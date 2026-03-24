# Search FTS 쿼리 최적화 트레이드오프 분석

> 작성일: 2026-03-21
> 대상 전략: `FTS_MV_RANKED` (`FtsMvRankedExecutor`)
> 환경: PostgreSQL 17 + PostGIS 3.4, `restaurant_search_mv` (11,200건)

---

## 배경

`FtsMvRankedExecutor`의 `filtered` CTE에서 발생하는 성능 문제와 검색 품질 간의 트레이드오프를 분석한다.

현재 `filtered` CTE의 텍스트 조건:

```sql
AND (
  mv.name_lower LIKE '%' || :kw || '%'   -- ① GIN trgm (2글자 이하 시 인덱스 무효화)
  OR mv.name_lower % :kw                  -- ② GIN trgm
  OR mv.search_vector @@ tsq.q            -- ③ GIN FTS
  OR mv.category_names @> ARRAY[:kw]      -- ④ GIN array
)
```

---

## geography vs geometry

### 차이

| | `geometry` | `geography` |
|---|---|---|
| 좌표계 | 평면 (유클리드) | 구면체 (WGS84 타원체) |
| 거리 단위 | 도(°) | 미터 (정확) |
| 연산 비용 | 낮음 | 높음 (~10x) |

### 서울(37.5°N) 기준 오차

| 반경 | geometry 오차 |
|------|--------------|
| 100m | ~0.3m |
| 500m | ~7m |
| 1km  | ~28m |
| 3km  | ~250m |

기본 반경 3km 기준으로 250m 오차가 발생하므로 geography 유지가 맞다.

### `location_geo` 컬럼의 의미

`restaurant_search_mv.location_geo`는 `geometry → geography` 타입 변환값을 **미리 저장**한 컬럼이다.
거리 계산(ST_Distance) 자체는 쿼리 시점에 실행되며, 저장된 것은 좌표값(Point)이다.
`::geography` 런타임 캐스팅 비용만 제거된다.

```sql
-- Before: 매 행마다 캐스팅
ST_Distance(r.location::geography, ...)

-- After: 캐스팅 없이 직접 접근
ST_Distance(mv.location_geo, ...)
```

---

## 플래너 플랜 변화 (location_geo 적용 전후)

마이그레이션 `V202603211500` 이전에는 `geography(location)` 캐스팅을 인덱스 정의에 사용했다.

**Before** (마이그레이션 적용 전, `geography(location)` 기반 GiST):
```
Index Scan using idx_restaurant_search_mv_geography_active
  actual time=42~44ms  ← GiST scan 자체가 병목
  Rows Removed by Filter: 349
```

플래너가 GiST Index Scan으로 진입 → 텍스트 조건이 Join Filter로 처리되면서 전체 ~50ms.

**After** (마이그레이션 적용 후, `location_geo` geography 타입 + 새 GiST 인덱스):

키워드 길이에 따라 플래너가 **서로 다른 전략**을 선택한다. 아래 섹션 참조.

---

## 플래너 적응 플랜: 키워드 길이별 전략 전환

`location_geo` 마이그레이션 적용 후, PostgreSQL 플래너는 키워드 길이에 따라 **자동으로 다른 실행 계획**을 선택한다.

### 3글자 이상 키워드 (예: "브런치")

```
BitmapOr  ← GIN 텍스트 인덱스 우선
  Bitmap Index Scan on idx_restaurant_search_mv_name_trgm_active
    Index Cond: (name_lower ~~ '%브런치%')    rows=633  ← trigram 유효, 정밀 필터링
  Bitmap Index Scan on idx_restaurant_search_mv_name_trgm_active
    Index Cond: (name_lower % '브런치')       rows=633
  Bitmap Index Scan on idx_restaurant_search_mv_fts_active
    Index Cond: (search_vector @@ tsq.q)      rows=0
  Bitmap Index Scan on idx_restaurant_search_mv_category_names_active
    Index Cond: (category_names @> ...)       rows=0
→ Bitmap Heap Scan
    Filter: st_dwithin(location_geo, ...)     ← 위치는 recheck로 처리
    Rows Removed by Filter: 633
Execution Time: ~55ms
```

**판단 근거**: 3글자 이상이면 trigram을 생성할 수 있어 GIN trgm 인덱스가 정밀하게 후보를 줄인다.
플래너는 GIN이 반환하는 추정 행 수가 적으므로 GIN → Heap → 위치 recheck 경로를 선택한다.

### 2글자 이하 키워드 (예: "카페")

```
Bitmap Index Scan on idx_restaurant_search_mv_location_geo_active  ← GiST 위치 우선
  Index Cond: (location_geo && _st_expand(...))
  rows=816  ← 반경 3km 내 후보
→ Bitmap Heap Scan
    Filter: st_dwithin(...)
    Rows Removed by Filter: 349  → DWithin 통과 467건
→ Join Filter: (LIKE ... OR % ... OR @@ ... OR @>)  ← 텍스트는 필터로 처리
    Rows Removed by Join Filter: 355  → 최종 통과 112건
Execution Time: ~52ms
```

**판단 근거**: 2글자 LIKE `'%카페%'`는 trigram을 생성하지 못해 GIN trgm이 전체 행(11,200건)을 반환한다.
플래너는 GIN 추정 행 수가 전체에 가까운 걸 보고 GIN 경로를 버리고, 대신 GiST(위치)로 반경 내 행을 먼저 추린 다음
텍스트 조건(LIKE 포함)을 필터로 적용하는 경로를 선택한다.

### 요약

| 키워드 길이 | 플래너 전략 | 1차 인덱스 | 2차 필터 | Execution Time |
|-------------|-------------|-----------|---------|---------------|
| 3글자 이상 | GIN(텍스트) 우선 | BitmapOr (trgm + FTS + category) | ST_DWithin recheck | ~55ms |
| 2글자 이하 | GiST(위치) 우선 | GiST location_geo | LIKE + % + @@ + @> 필터 | ~52ms |

**핵심**: 2글자 키워드에서 LIKE의 trgm 인덱스 전체 반환 문제가 있지만, 플래너가 이를 감지하고
자동으로 GiST(위치) 우선 경로로 전환한다. **LIKE 자체가 병목이 되지 않는다.**

---

## LIKE `'%kw%'`가 필요한 이유

### 합성어 커버리지

LIKE를 제거하면 합성어 매칭을 잃는다:

```
name_lower: '방배 브런치카페 5호점'
search_vector: '브런치카페':2A  ← FTS에 '카페' 토큰 없음 (합성어 미분리)
name_lower % '카페': false       ← 2글자 trigram 부족
name_lower LIKE '%카페%': true   ← 유일하게 잡음
```

### 실측 (전체 11,200건, 위치 조건 포함 3km 반경)

| 키워드 | LIKE 포함 | LIKE 제거 | 차이 |
|--------|-----------|-----------|------|
| 카페 (2글자) | 112건 | 112건 | 동일 — 이 반경에서는 합성어가 없음 |
| 피자 (2글자) | 130건 | 100건 | **30건 누락** — "피자집" 등 합성어 |

합성어 누락은 위치/키워드/데이터 분포에 따라 달라지지만, 실재하는 품질 저하다.

### 각 조건별 커버리지 분해 (전체 기준)

| 키워드 | trgm `%` | FTS `@@` | category `@>` | LIKE 단독 커버 |
|--------|----------|----------|---------------|---------------|
| 카페 | 334 | 2,681 | 2,143 | **238건** |
| 피자 | 0 | 2,142 | 2,142 | **287건** |
| 강남 | 0 | 634 | 0 | 0건 |

**LIKE만이 합성어를 잡는 유일한 조건이므로 제거할 수 없다.**

---

## similarity() 비용 분석

`similarity(mv.name_lower, :kw)`는 pg_trgm 연산으로 SELECT절에서는 인덱스를 타지 않는다. `filtered` CTE 통과 행 수만큼 순수 계산이 발생한다.

현재 구조에서는 `filtered` 통과 후 `scored_raw`에서 모든 후보에 `similarity()` 호출이 일어난다. 단, 플래너가 GiST/GIN으로 먼저 줄이므로 `filtered` 통과 건수가 ~수백 건 수준이라 실질 비용은 낮다.

### 최적화 옵션 (현재 적용 불필요)

**옵션 1: `%` 통과 행에만 similarity 적용**

```sql
CASE WHEN f.name_lower % :kw
  THEN similarity(f.name_lower, :kw)::double precision
  ELSE 0.0
END AS name_similarity
```

- 효과: `%` threshold(0.3) 미달 행의 similarity 계산 생략
- 단점: `%` 미달이면 이미 낮은 점수 → 실질 랭킹 변화 거의 없어 효과 미미

**옵션 2: FTS 히트 행은 similarity 생략**

```sql
CASE WHEN f.search_vector @@ tsq.q
  THEN ts_rank_cd(f.search_vector, tsq.q)::double precision
  ELSE similarity(f.name_lower, :kw)::double precision
END
```

- 효과: FTS 매칭 행에서 similarity 계산 제거
- 단점: FTS와 similarity는 다른 차원을 측정 → 점수 일관성 저하

**옵션 3: `word_similarity()` 교체**

- 효과: 부분 포함 매칭에 더 적합 (`맥도날드` → `맥도날드 강남점`)
- 비용: `similarity()`와 동일
- 단점: FTS가 이미 커버, 교체 실익 낮음

---

## 2글자 LIKE 풀스캔의 근본 해결 방안

PostgreSQL `pg_trgm`은 trigram(3글자 조각) 기반이라 2글자 키워드에 대해 인덱스가 무효화된다.
현재는 플래너가 GiST(위치)로 자동 전환하여 우회하지만, 근본적으로 해결하려면:

| 방법 | 효과 | 비용 |
|------|------|------|
| `pg_bigm` 확장 설치 | bigram(2글자 조각) 기반 인덱스 → 2글자 정밀 필터링 | DB 서버 확장 빌드 필요, 운영 환경 반영 필요 |
| 합성어 토큰 분리 | FTS가 합성어 내 부분어 매칭 가능 | 한국어 형태소 분석기 필요 (`mecab` 등), MV 재정의 |

현재 데이터 규모(11,200건)에서는 불필요. 데이터가 10만건 이상으로 늘어나 52ms가 문제될 때 검토.

---

## 전략별 벤치마크 (FTS_MV_RANKED vs MV_SINGLE_PASS vs GEO_FIRST_HYBRID)

강남역(127.0276, 37.4979) 반경 3km 기준 EXPLAIN ANALYZE 실측.

| Strategy | 카페 (2글자) | 브런치 (3글자) | 강남 화로집 (긴 키워드) |
|---|---|---|---|
| FTS_MV_RANKED | 140ms | 10ms | 5.6ms |
| MV_SINGLE_PASS | **7.3ms** | **3.7ms** | **4.7ms** |
| GEO_FIRST_HYBRID | 24ms | 11ms | 24ms |

MV_SINGLE_PASS가 전 키워드에서 가장 빠르다. 2글자 키워드에서 FTS_MV_RANKED 대비 **19배 빠름**.

---

## FTS 유무가 만드는 차이 (FTS_MV_RANKED vs MV_SINGLE_PASS)

### 필터 조건 차이

| 조건 | FTS_MV_RANKED | MV_SINGLE_PASS |
|---|---|---|
| `name_lower LIKE '%kw%'` | O | O |
| `name_lower % :kw` | O | O |
| `search_vector @@ tsq.q` | **O** | X |
| `category_names @> ARRAY[:kw]` | O | O |
| `addr_lower LIKE '%kw%'` | X | **O** |

### 필터 커버리지 실측 (전체 11,200건)

`search_vector @@`만 잡는 행(다른 조건으로 못 잡는 행) 수:

| 키워드 | FTS `@@` 독점 | addr_LIKE 독점 |
|---|---|---|
| 카페 | 0건 | 0건 |
| 피자 | 0건 | 0건 |
| 브런치 | 0건 | 0건 |
| 강남 | 0건 | **966건** |

**FTS `@@`가 다른 조건으로 잡지 못하는 행을 추가로 잡는 경우는 0건이다.**
반면 MV_SINGLE_PASS의 `addr_lower LIKE`는 주소에만 존재하는 키워드("강남" 등)에서 추가 커버리지를 제공한다.

### 점수식 차이

| 컴포넌트 | FTS_MV_RANKED | MV_SINGLE_PASS | 비고 |
|---|---|---|---|
| name_exact | 100점 | 100점 | 동일 |
| name_similarity | 30점 | 30점 | 동일 |
| fts_rank (ts_rank_cd) | **25점** | 0점 | FTS만 |
| category_match | **15점** | 0점 | FTS만 |
| address_match | **5점** | 0점 | FTS만 |
| distance | 50점 | 50점 | 동일 |
| **만점** | **225점** | **180점** | |

FTS_MV_RANKED는 `fts_rank(25) + category_match(15) + address_match(5) = 45점` 추가.

### 랭킹 역전 현상

"피자" 검색, 반경 3km 실측:

| 식당 | similarity | fts_rank | cat_match | dist_score | FTS점수 | SP점수 |
|---|---|---|---|---|---|---|
| 압구정 떡볶이집 (카테고리:피자) | 0.000 | 0.40 | 1 | 43.9 | **68.9** | 43.9 |
| 신촌 피자집 (이름에 피자) | 0.167 | 0.00 | 0 | 10.0 | 15.0 | 15.0 |

**"피자" 검색 → "압구정 떡볶이집"이 "신촌 피자집"보다 4.6배 높은 점수.**

원인: `search_vector`에 '피자집'이 합성어 토큰으로 저장 → `plainto_tsquery('simple', '피자')`에 매칭 안 됨(fts_rank=0). 카테고리에 "피자"가 있는 식당만 `cat_match + fts_rank` 보너스를 받는다.

```
search_vector: '피자집':2A  → '피자'로 검색 시 @@ 미히트 → fts_rank = 0
카테고리: ['피자']          → @@ 히트 + cat_match = 1 → 40점 보너스
```

이 역전이 의도된 것인지가 핵심 설계 질문이다.
- **의도됨**: 카테고리 분류가 이름 부분 매칭보다 중요한 시그널
- **의도 아님**: 이름에 "피자"가 있는 식당이 카테고리만 "피자"인 식당보다 상위에 와야 함

### 카테고리 vs 이름 매칭 분포 (피자, 반경 3km)

| 구분 | 건수 |
|---|---|
| 카테고리만 매칭 (이름에 "피자" 없음) | 96건 |
| 이름만 매칭 (카테고리 "피자" 아님) | 30건 |
| 둘 다 매칭 | 4건 |

96건의 식당이 카테고리 보너스로 이름 매칭 식당보다 높은 점수를 받는다.

### ts_rank_cd 비용

FTS_MV_RANKED가 2글자 키워드에서 19배 느린 주 원인:
- `ts_rank_cd(search_vector, tsq.q)`: filtered CTE 통과 ~467행 전체에 실행
- `similarity()`: 마찬가지로 ~467행 전체에 실행
- 두 함수 + CTE 4단계 오버헤드가 합산

MV_SINGLE_PASS는 `ts_rank_cd` 없이 CTE 3단계로 처리하여 비용이 낮다.

### FTS 유무 요약

| 측면 | FTS_MV_RANKED | MV_SINGLE_PASS |
|---|---|---|
| 필터 커버리지 | FTS `@@` 독점 기여 0건 | addr_LIKE가 주소 키워드 추가 커버 |
| 랭킹 정밀도 | cat + fts + addr 45점 추가 | 거리 + 이름 유사도만 |
| 랭킹 부작용 | 카테고리 식당이 이름 매칭보다 상위 | 없음 |
| 2글자 성능 | 140ms | 7.3ms (19x 빠름) |
| 3글자+ 성능 | 10ms | 3.7ms (2.7x 빠름) |

**MV_SINGLE_PASS에 `category_match`와 `address_match`를 점수식에 반영하면, FTS(`ts_rank_cd`) 없이도 동등한 랭킹 품질을 얻을 수 있으며 성능은 수배~19배 우위.**

---

## 결론

| 항목 | 결론 |
|------|------|
| `geography` → `geometry` 전환 | 3km 반경에서 250m 오차, **전환 불가** |
| `location_geo` 컬럼 효과 | 캐스팅 제거 + 플래너 플랜 전환 가능하게 함, **유지** |
| LIKE `'%kw%'` 제거 | 합성어 누락 실재, **제거 불가** |
| 2글자 LIKE 풀스캔 문제 | 플래너가 GiST 우선으로 자동 전환하여 **현재 병목 아님** |
| similarity() 최적화 | filtered 통과 건수가 적어 실질 효과 미미, **현행 유지** |
| FTS (`ts_rank_cd`) 효과 | 필터 커버리지 기여 0건, 랭킹 역전 부작용 존재, **성능 대비 실익 낮음** |
| 전략 전환 후보 | MV_SINGLE_PASS + 카테고리/주소 점수 추가 → FTS 없이 동등 품질, 최대 19x 빠름 |

**`location_geo` + GiST 인덱스 도입으로 플래너가 키워드 길이에 따라 적응적으로 전략을 선택하며,
LIKE의 trgm 인덱스 무효화 문제가 자연스럽게 우회된다.**

**다음 단계**: MV_SINGLE_PASS 점수식에 `category_match * 15 + address_match * 5`를 추가하고
기본 전략을 `MV_SINGLE_PASS`로 전환하는 것을 검토. 이 경우 `ts_rank_cd` 비용 제거 + CTE 1단계 축소로
2글자 키워드 140ms → 7ms 수준의 개선이 기대된다.
