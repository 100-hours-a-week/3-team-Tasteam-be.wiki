# PostgreSQL GiST 인덱스 — 개념과 활용

> 관련 문서: [검색 MV 인덱스 활용 분석]([Troubleshooting]-검색-MV-인덱스-활용-분석-GiST-GIN-선택-원리)

---

## 1. GiST란?

**GiST (Generalized Search Tree)** — 범용 검색 트리.

다양한 데이터 타입과 연산자를 플러그인처럼 등록해 쓸 수 있는 인덱스 프레임워크다. PostgreSQL이 B-tree로 처리할 수 없는 공간 데이터, 범위 타입, 텍스트 유사도 등을 인덱싱할 때 사용한다.

---

## 2. 핵심 원리: R-Tree 기반 바운딩 박스

공간 데이터에 GiST를 적용하면 내부적으로 **R-Tree** 구조를 사용한다.

### R-Tree 개념

각 공간 객체를 포함하는 **최소 경계 사각형(MBR, Minimum Bounding Rectangle)** 을 계층적으로 묶는 트리.

```
루트: 전체 서울 영역
  ├─ 강남구 MBR
  │    ├─ 식당 A (37.50, 127.02)
  │    ├─ 식당 B (37.51, 127.03)
  │    └─ ...
  ├─ 마포구 MBR
  │    ├─ 식당 C (37.55, 126.90)
  │    └─ ...
```

`ST_DWithin(location, center, 3000)` 쿼리가 들어오면:
1. 루트 MBR과 반경 원의 교차 여부 확인
2. 교차하는 자식 노드만 재귀 탐색
3. 후보 행만 Heap에서 실제 조건 재검증

트리 탐색으로 불필요한 대부분의 행을 건너뛸 수 있다.

---

## 3. geography 타입과의 관계

PostGIS는 공간 데이터를 두 가지 타입으로 관리한다.

| 타입 | 좌표계 | 거리 단위 | GiST 인덱스 |
|---|---|---|---|
| `geometry` | 평면 좌표 | 임의 (도, 미터 등) | 지원 |
| `geography` | 구면 좌표 (WGS84) | 미터 | 지원 |

우리 프로젝트는 `geography` 타입을 사용하므로 지구 곡률이 자동 반영된다.

```sql
-- 인덱스 정의
CREATE INDEX idx_restaurant_search_mv_geography_active
    ON restaurant_search_mv USING GiST (geography(location))
    WHERE deleted_at IS NULL;

-- 쿼리에서 사용
WHERE ST_DWithin(
    geography(location),
    geography(ST_MakePoint(:lng, :lat)),
    :radius_m                              -- 단위: 미터
)
```

---

## 4. 우리 프로젝트에서의 실행계획

반경 3 km, 11,200건 환경에서의 EXPLAIN 결과.

```
Index Scan using idx_restaurant_search_mv_geography_active
  Index Cond: (geography(location) && _st_expand(geography(ST_MakePoint(:lng,:lat)), 3000))
  Filter: (name_lower LIKE '%치킨%' OR ...)
  Rows Removed by Filter: 689
```

GiST는 전체 11,200행을 ~816행으로 줄인다 (선택률 7.3%).
이후 텍스트 조건을 Heap에서 재평가하는 방식이다.

---

## 5. GiST vs B-tree vs GIN

| 항목 | B-tree | GiST | GIN |
|---|---|---|---|
| 지원 데이터 | 숫자, 날짜, 단순 문자열 | 공간, 범위, 트라이그램 | 배열, tsvector, 트라이그램 |
| 주요 연산 | `=`, `<`, `>`, `BETWEEN` | `&&`, `@>`, `<->`, `ST_DWithin` | `@@`, `@>`, `LIKE '%..%'` |
| 내부 구조 | 균형 이진 트리 | R-Tree / 플러그인 트리 | 역인덱스 |
| 쓰기 비용 | 낮음 | 중간 | 높음 |
| 검색 방식 | 정확한 키 범위 탐색 | MBR 계층 탐색 | 컴포넌트 → TID 목록 |

---

## 6. GiST가 지원하는 주요 연산자 (PostGIS)

| 연산자 | 의미 |
|---|---|
| `&&` | 바운딩 박스 교차 |
| `@>` | 포함 |
| `<@` | 피포함 |
| `<->` | KNN 거리 (최근접 이웃) |
| `ST_DWithin` | 반경 내 포함 여부 |
| `ST_Intersects` | 교차 여부 |

---

## 7. GiST의 장단점

### 장점
- 공간 데이터 범위 쿼리에 최적
- 다양한 타입에 범용 적용 가능 (플러그인 구조)
- B-tree보다 복잡한 연산을 인덱스 레벨에서 처리
- KNN 연산(`<->`)도 지원 → 가까운 순 TOP-N을 인덱스에서 스트리밍

### 단점
- B-tree보다 탐색 비용이 높음 (MBR 겹침이 많을수록)
- **False Positive**: MBR은 교차하지만 실제 공간 조건을 만족하지 않는 행이 섞임 → Heap Recheck 필요
- 데이터가 균등하지 않으면(밀집 지역) 트리 불균형 발생 가능

---

## 8. SP-GiST — 대안 공간 인덱스

GiST의 형제 타입. **공간 분할(Space Partitioning)** 기반이라 데이터 분포가 불균등한 경우에 강하다.

```sql
CREATE INDEX idx_location_spgist
    ON restaurant USING SPGIST (location);
```

| 비교 | GiST | SP-GiST |
|---|---|---|
| 내부 구조 | R-Tree (중복 허용) | Quadtree / k-d tree (분할) |
| 균등 분포 | 좋음 | 보통 |
| 불균등 분포 | 트리 불균형 가능 | 강함 |
| geography 지원 | 완전 지원 | 부분 지원 (PostGIS 버전 의존) |

우리 서울 데이터는 특정 구에 밀집된 불균등 분포이므로 SP-GiST가 유리할 수 있으나, geography 타입과의 호환성 확인이 필요하다.

---

## 9. 운영 주의사항

### VACUUM

GiST도 dead tuple이 쌓이면 인덱스 bloat 발생. 공간 인덱스는 autovacuum 기본 설정이 충분하지 않을 수 있다.

### CLUSTER

`CLUSTER` 명령으로 물리적 행 순서를 GiST 인덱스 기준으로 재정렬하면 공간 쿼리 성능이 향상된다.

```sql
CLUSTER restaurant_search_mv
    USING idx_restaurant_search_mv_geography_active;
```

단, CLUSTER는 테이블 락이 필요하므로 운영 중에는 사용 불가. 대신 `pg_repack` 사용 권장.
