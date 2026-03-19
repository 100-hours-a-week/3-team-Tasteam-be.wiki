# PostgreSQL KNN 최근접 이웃 검색 — 개념과 활용

> 관련 문서: [검색 MV 인덱스 활용 분석]([Troubleshooting]-검색-MV-인덱스-활용-분석-GiST-GIN-선택-원리)
> 실 적용 사례: `findHotRestaurants` KNN CTE 교체 (2,255ms → 101ms, 커밋 `19b5f44d`)

---

## 1. KNN이란?

**KNN (K-Nearest Neighbors)** — K개의 최근접 이웃.

기준점에서 가장 가까운 K개를 찾는 알고리즘이다. 데이터베이스 맥락에서는 "현재 위치에서 가장 가까운 N개의 식당을 찾아라"가 전형적인 예다.

---

## 2. 두 가지 접근법 비교

### 기존: ST_DWithin + ORDER BY 거리

```sql
SELECT id, ST_DistanceSphere(location, ST_MakePoint(:lng, :lat)) AS dist
FROM restaurant
WHERE ST_DWithin(geography(location), geography(ST_MakePoint(:lng, :lat)), :radius_m)
ORDER BY dist ASC
LIMIT 100;
```

동작 방식:
1. GiST로 반경 내 전체 행 수집 (반경이 넓으면 수천 건)
2. 수집된 전체 행에 대해 거리 계산
3. 정렬 후 LIMIT

반경 내 행이 많을수록 2단계 비용이 선형 증가.

### KNN: `<->` 연산자

```sql
SELECT id, location <-> ST_MakePoint(:lng, :lat) AS dist
FROM restaurant
ORDER BY dist ASC
LIMIT 100;
```

동작 방식:
1. GiST 인덱스를 **거리 순으로 스트리밍 탐색**
2. LIMIT에 도달하는 순간 즉시 종료
3. 반경 외 행은 애초에 접근하지 않음

---

## 3. KNN의 핵심: 인덱스 스트리밍

`<->` 연산자는 GiST의 **`distance` 서포트 함수**를 활용한다.

GiST 트리 탐색 시 각 MBR 노드의 "기준점까지 최소 가능 거리"를 계산하여, 멀리 있는 서브트리는 아예 탐색하지 않는다. 가까운 순으로 정렬된 결과를 순차적으로 스트리밍한다.

```
LIMIT 100이면 → 100번째 행이 나온 순간 탐색 종료
LIMIT 1000이면 → 1000번째 행이 나온 순간 탐색 종료
```

반경을 먼저 정해야 하는 `ST_DWithin`과 달리, KNN은 **"가장 가까운 N개"** 를 목적으로 할 때 훨씬 효율적이다.

---

## 4. 실행계획 비교

### ST_DWithin 방식

```
Sort (cost=2847.33..2856.84 rows=3802)
  Sort Key: (ST_DistanceSphere(location, ST_MakePoint(:lng, :lat)))
  -> Index Scan using idx_location_gist
       Index Cond: geography && _st_expand(point, 3000)
       Rows Removed by Filter: 0
```

반경 내 전체 행 수집 → 정렬 → LIMIT.

### KNN 방식

```
Limit (cost=0.28..143.62 rows=100)
  -> Index Scan using idx_location_gist
       Order By: (location <-> ST_MakePoint(:lng, :lat))
```

인덱스에서 거리 순 스트리밍 → LIMIT에서 즉시 종료. Sort 단계가 없다.

---

## 5. findHotRestaurants 적용 사례

커밋 `19b5f44d`에서 KNN CTE 방식으로 교체하여 **2,255ms → 101ms** 개선.

### 변경 전 (ST_DWithin)

```sql
WITH nearby AS (
    SELECT id
    FROM restaurant
    WHERE ST_DWithin(geography(location), geography(ST_MakePoint(:lng, :lat)), :radius_m)
)
SELECT ...
FROM restaurant r
JOIN nearby n ON n.id = r.id
...
```

### 변경 후 (KNN CTE)

```sql
WITH nearby AS (
    SELECT id
    FROM restaurant
    ORDER BY location <-> ST_MakePoint(:lng, :lat)
    LIMIT :candidate_limit
)
SELECT ...
FROM restaurant r
JOIN nearby n ON n.id = r.id
...
```

---

## 6. KNN 적용 가이드라인

### 적합한 경우

| 상황 | 이유 |
|---|---|
| "가장 가까운 N개" 목적 | 반경 불필요, 정확히 N개만 가져옴 |
| 반경이 크거나 가변적 | 반경 내 행이 많을수록 ST_DWithin이 느림 |
| LIMIT이 작을 때 | KNN 스트리밍 효과 극대화 |
| 후보 수집 CTE | 검색·추천 등에서 상위 N개 후보 수집 시 |

### 부적합한 경우

| 상황 | 이유 |
|---|---|
| 반경 내 존재 여부 확인 | ST_DWithin이 더 명확 |
| 반경 외 결과 완전 제외 필요 | KNN은 반경 제한이 없음 → 별도 WHERE 추가 필요 |
| 반경이 매우 좁고 고정 | ST_DWithin이 더 직관적 |

---

## 7. KNN + 반경 제한 조합

KNN 자체는 반경을 강제하지 않는다. 반경 제한이 필요하면 WHERE 조건을 함께 사용한다.

```sql
SELECT id, location <-> ST_MakePoint(:lng, :lat) AS dist
FROM restaurant
WHERE ST_DWithin(geography(location), geography(ST_MakePoint(:lng, :lat)), :radius_m)
ORDER BY location <-> ST_MakePoint(:lng, :lat)
LIMIT 100;
```

이 경우 플래너는 GiST Index Scan + KNN ordering을 함께 사용한다.

---

## 8. geometry vs geography에서의 KNN

| 타입 | `<->` 연산자 동작 | GiST 지원 |
|---|---|---|
| `geometry` | 평면 유클리드 거리 | ✅ 완전 지원 |
| `geography` | 구면 거리 (미터) | ⚠️ PostGIS 3.0+ 지원, 버전 확인 필요 |

`geography` 타입에서 `<->` KNN이 인덱스를 타지 않으면 `geometry`로 캐스팅하는 패턴을 쓰기도 한다:

```sql
ORDER BY location::geometry <-> ST_MakePoint(:lng, :lat)::geometry
```

단, 이 경우 거리 단위가 도(degree)가 되므로 실제 거리 계산은 별도로 `ST_DistanceSphere`를 사용해야 한다.

---

## 9. 검색 전략에 KNN 적용 가능성

현재 검색 전략(`FTS_MV_RANKED`, `MV_SINGLE_PASS` 등)은 `ST_DWithin` 기반이다.

```sql
-- 현재
WHERE ST_DWithin(geography(mv.location), geography(ST_MakePoint(:lng, :lat)), :radius_m)
ORDER BY total_score DESC

-- KNN CTE 방식으로 전환 시
WITH geo_candidates AS (
    SELECT id
    FROM restaurant_search_mv
    WHERE deleted_at IS NULL
    ORDER BY location <-> ST_MakePoint(:lng, :lat)
    LIMIT :candidate_limit
)
SELECT ... FROM restaurant_search_mv mv
JOIN geo_candidates g ON g.id = mv.id
WHERE (텍스트 조건)
ORDER BY total_score DESC
```

이 패턴은 이미 `GeoFirstHybridExecutor`에서 `restaurant` 테이블 기반으로 사용 중이다.

MV 기반 전략에 동일하게 적용하면 `ST_DWithin` 대신 KNN으로 후보를 수집하고, 텍스트·점수 조건은 JOIN 이후에 처리할 수 있다. 단, 반경 경계가 엄격히 필요한 경우라면 KNN만으로는 보장되지 않으므로 요구사항 확인이 필요하다.
