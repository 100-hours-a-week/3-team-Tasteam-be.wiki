# AP-012-01 | findHotRestaurants 병목 분석 및 쿼리 최적화

- **날짜**: 2026.03.19
- **담당**: Devon
- **PR**: [#618](https://github.com/100-hours-a-week/3-team-Tasteam-be/pull/618)
- **관련 이슈**: #217 쿼리 최적화

---

## 1. 문제 상황

메인 페이지 HOT 섹션(`GET /api/v1/main`, `GET /api/v1/main/home`)의 `fetchHotSectionIdsByLocation`에서 캐시 미스 시 **병목 발생**.

### 호출 경로

```
MainService.fetchHotSection()
  └─ MainDataService.fetchHotSectionByLocation()
       └─ MainSectionCacheService.fetchHotSectionIdsByLocation()  ← @Cacheable 미스 시
            └─ MainRestaurantRepository.findHotRestaurants()  ← 병목
```

---

## 2. 기존 쿼리 구조

```sql
WITH ranked AS (
  SELECT r.id, r.name, r.location
  FROM restaurant r
  LEFT JOIN review rv ON rv.restaurant_id = r.id AND rv.deleted_at IS NULL
  WHERE r.deleted_at IS NULL
    AND ST_DWithin(r.location::geography,
        ST_SetSRID(ST_MakePoint(:lon, :lat), 4326)::geography, 5000)
  GROUP BY r.id, r.name, r.location
  ORDER BY count(rv.id) DESC, r.id ASC
  LIMIT 20
)
SELECT id, name,
  ST_Distance(location::geography, ...) AS distanceMeter
FROM ranked;
```

**문제**: `ST_DWithin`으로 반경 내 레스토랑을 필터링한 뒤 **전체에 대해 review LEFT JOIN + GROUP BY**를 동시 실행 -> 반경 내 레스토랑 수에 비례해 review 스캔이 폭발.

---

## 3. 실행계획 측정 (변경 전)

```
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT, VERBOSE, SETTINGS, WAL)
-- 기존 쿼리 (위 동일)
```

### 결과 요약

| 항목 | 수치 |
|------|------|
| **Execution Time** | **2,255ms** |
| Planning Time | 130ms |
| Buffers hit | 36,264 |
| Buffers read (disk I/O) | 8,260 |
| Disk I/O time | 1,887ms |
| Temp disk | `external merge Disk: 3.6MB` (Sort spill) |
| review rows 처리 | 42,335 |
| Join 방식 | Nested Loop 1,353번 |

**핵심 병목**: `Index Scan using idx_review_restaurant_id_active` 1,353 loops — 반경 내 레스토랑 1,353개 전부에 대해 review를 개별 조회. 디스크 I/O 1,887ms가 전체 실행 시간의 84%를 차지.

---

## 4. 최적화 방향 탐색

### 후보 A: 쿼리 내 nearby CTE 분리 (KNN 오버샘플링)

먼저 `ST_DWithin` 반경 내에서 KNN(`<->`)으로 가까운 100개를 추출한 뒤, 그 100개에 대해서만 review JOIN 실행.

```sql
WITH nearby AS (
  SELECT r.id
  FROM restaurant r
  WHERE r.deleted_at IS NULL
    AND ST_DWithin(r.location::geography, ..., 5000)
  ORDER BY r.location::geography <-> ...
  LIMIT 100  -- SECTION_CANDIDATE_LIMIT
)
SELECT r.id AS id, r.name AS name,
  ST_Distance(r.location::geography, ...) AS distanceMeter
FROM restaurant r
JOIN nearby n ON n.id = r.id
LEFT JOIN review rv ON rv.restaurant_id = r.id AND rv.deleted_at IS NULL
GROUP BY r.id, r.name, r.location
ORDER BY count(rv.id) DESC, r.id ASC
LIMIT 20;
```

### 후보 B: 쿼리 분리 (앱 레벨에서 ID 전달 후 review count 별도 조회)

```
쿼리 1: nearby 100개 ID 조회 (KNN만)
쿼리 2: review count IN (100개 ID) GROUP BY
앱: Map merge -> sort
```

---

## 5. 실행계획 비교 측정

### 후보 A 실행계획

```
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT, VERBOSE, SETTINGS, WAL)
-- 후보 A (nearby CTE) 쿼리
```

| 항목 | 수치 |
|------|------|
| **Execution Time** | **101ms** |
| Planning Time | 60ms |
| Buffers hit | 3,911 |
| Buffers read | 35 |
| Disk I/O time | 6ms |
| Temp disk | 없음 |
| review rows 처리 | 3,129 |
| Join 방식 | Nested Loop 100번 |

### 후보 B — 쿼리1 (nearby ID만)

| 항목 | 수치 |
|------|------|
| Execution Time | **85ms** |
| Buffers hit | 357 |
| Join | Bitmap Heap Scan + KNN Sort |

### 후보 B — 쿼리2 (앱에서 100개 ID 직접 전달 시 review count)

```sql
SELECT rv.restaurant_id, count(rv.id) AS review_count
FROM review rv
WHERE rv.restaurant_id IN (/* 100개 ID 리스트 */)
  AND rv.deleted_at IS NULL
GROUP BY rv.restaurant_id
ORDER BY review_count DESC;
```

| 항목 | 수치 |
|------|------|
| Execution Time | **38ms** |
| Buffers hit | 3,159 |
| Join 방식 | `Bitmap Index Scan on idx_review_restaurant_id_active` (배치) |

---

## 6. 최종 비교표

| 방식 | 총 실행 시간 | DB 왕복 | Temp disk | Buffers |
|------|------------|--------|----------|---------|
| 기존 (DWithin + JOIN 동시) | **2,255ms** | 1회 | 3.6MB spill | 44,524 |
| **후보 A (nearby CTE)** | **101ms** | 1회 | 없음 | 3,911 |
| 후보 B (쿼리 분리, 정확 측정) | ~123ms | 2회 | 없음 | 3,516 |

> **후보 B 주의**: 서브쿼리로 측정하면 ST_DWithin이 중복 실행(219ms)된다. 앱에서 ID를 직접 전달해야 38ms의 쿼리2 비용이 나온다.

---

## 7. 결정: 후보 A (nearby CTE) 채택

**이유**:
1. 후보 A(101ms)가 후보 B(~123ms)보다 빠름 — DB 왕복 1회 vs 2회 차이
2. 후보 B는 서비스 레이어에 2회 호출 + 앱 정렬 로직이 추가되어 코드 복잡도 증가
3. 성능 차이(22ms)에 비해 코드 단순성 손실이 더 큼

---

## 8. 변경 내용

### 변경 파일

| 파일 | 내용 |
|------|------|
| `MainRestaurantRepository.java` | `findHotRestaurants` 쿼리를 nearby CTE 방식으로 교체, `candidateLimit` 파라미터 추가 |
| `RestaurantSearchPolicy.java` | `SECTION_CANDIDATE_LIMIT = 100` 상수 추가 |
| `MainSectionCacheService.java` | `fetchHotSectionIdsByLocation` 람다에서 `SECTION_CANDIDATE_LIMIT` 전달 |

### 변경 쿼리 (최종)

```sql
WITH nearby AS (
  SELECT r.id
  FROM restaurant r
  WHERE r.deleted_at IS NULL
    AND ST_DWithin(r.location::geography,
        ST_SetSRID(ST_MakePoint(:longitude, :latitude), 4326)::geography, :radiusMeter)
  ORDER BY r.location::geography <-> ST_SetSRID(ST_MakePoint(:longitude, :latitude), 4326)::geography
  LIMIT :candidateLimit  -- 100
)
SELECT r.id AS id, r.name AS name,
  ST_Distance(r.location::geography,
    ST_SetSRID(ST_MakePoint(:longitude, :latitude), 4326)::geography) AS distanceMeter
FROM restaurant r
JOIN nearby n ON n.id = r.id
LEFT JOIN review rv ON rv.restaurant_id = r.id AND rv.deleted_at IS NULL
GROUP BY r.id, r.name, r.location
ORDER BY count(rv.id) DESC, r.id ASC
LIMIT :limit;  -- 20
```

---

## 9. 결과

| 항목 | 변경 전 | 변경 후 |
|------|--------|--------|
| Execution Time | 2,255ms | **101ms** |
| Temp disk | 3.6MB | 없음 |
| review rows | 42,335 | 3,129 (-93%) |
| Disk I/O | 1,887ms | 6ms (-99%) |

**95% 단축 (약 22배 향상)**

---

## 10. 교훈

1. **지오메트리 연산 + 집계는 분리하라**: `ST_DWithin` 필터와 `GROUP BY` 집계를 한 쿼리에 넣으면 플래너가 먼저 집계 대상을 줄이지 못하고 전체 행을 JOIN한다.
2. **오버샘플링 -> 정렬 패턴**: 목표 N개를 구할 때 먼저 M개(M > N)를 빠른 연산(공간 인덱스)으로 추출 후 비싼 연산(review JOIN)은 M개에만 적용하는 것이 효과적이다.
3. **쿼리 분리 측정 시 주의**: 서브쿼리 IN 절로 합쳐서 측정하면 내부에서 중복 실행이 발생해 실제 앱 분리 시나리오와 다른 결과가 나온다. 앱 레벨에서 ID를 직접 바인딩한 쿼리로 따로 측정해야 한다.
4. **KNN(`<->`)은 GIST 인덱스를 항상 활용하지는 않는다**: 이 경우 `Bitmap Heap Scan + top-N heapsort`로 처리됐다. KNN의 핵심 기여는 인덱스 자체보다 **후보 수 제한**을 통한 후속 JOIN 범위 축소였다.
