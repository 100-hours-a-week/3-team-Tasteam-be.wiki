# 검색 MV 인덱스 활용 분석 — GiST / GIN 선택 원리

> 대상 테이블: `restaurant_search_mv`
> 측정 환경: PostgreSQL 16, 11,200건, 반경 3 km, 키워드 "치킨"
> 관련 문서: [검색 전략 8종 실행계획 전수 비교]([Troubleshooting]-검색-전략-8종-실행계획-전수-비교)

---

## 1. 인덱스 목록

`restaurant_search_mv`에 정의된 인덱스 5개.

| 인덱스 명 | 타입 | 대상 컬럼 | 용도 |
|---|---|---|---|
| `idx_restaurant_search_mv_geography_active` | GiST | `location` WHERE `deleted_at IS NULL` | 지리 반경 필터 (`ST_DWithin`) |
| `idx_restaurant_search_mv_name_trgm_active` | GIN (pg_trgm) | `name_lower` WHERE `deleted_at IS NULL` | 이름 LIKE / 유사도(`%`) |
| `idx_fts_active` | GIN | `search_vector` WHERE `deleted_at IS NULL` | FTS (`@@`) |
| `idx_category_active` | GIN | `category_names` WHERE `deleted_at IS NULL` | 배열 포함(`@>`) |
| `idx_restaurant_search_mv_addr_trgm_active` | GIN (pg_trgm) | `addr_lower` WHERE `deleted_at IS NULL` | 주소 LIKE |

---

## 2. 실제 실행계획에서 사용된 인덱스

`FTS_MV_RANKED` / `MV_SINGLE_PASS` 전략의 `EXPLAIN ANALYZE` 결과 요약.

```
Index Scan using idx_restaurant_search_mv_geography_active on restaurant_search_mv
  Index Cond: (geography(location) && _st_expand(geography(ST_MakePoint(:lng, :lat)), 3000))
  Filter: (
    name_lower LIKE '%치킨%'
    OR name_lower % '치킨'
    OR search_vector @@ to_tsquery('simple', '치킨')
    OR category_names @> ARRAY['치킨']
  )
  Rows Removed by Filter: 689
```

**사용된 인덱스: GiST 1개만**

GIN 4개(name_trgm, fts, category, addr_trgm)는 전혀 사용되지 않고 Heap Filter로 재평가됨.

---

## 3. 왜 GIN을 쓰지 않는가

### 3-1. GiST가 먼저 강하게 필터링한다

| 단계 | 행 수 | 선택률 |
|---|---|---|
| 전체 MV 행 | 11,200 | 100% |
| GiST ST_DWithin 통과 | ~816 | 7.3% |
| OR 텍스트 조건 통과 | ~127 | 1.1% |

GiST가 이미 11,200건을 816건으로 줄인다.

### 3-2. GIN BitmapOr 비용 계산

GIN BitmapScan을 추가하려면:

1. GIN 4개 각각에서 TID(Tuple ID) 목록 수집
2. BitmapOr로 4개 비트맵 합집합 생성
3. Bitmap Heap Scan으로 실제 행 조회

이 과정에는 **비트맵 생성·병합·정렬 비용**이 따른다.

반면 이미 816행만 남았으므로, 816행 각각을 Heap에서 읽어 `LIKE / % / @@ / @>` 조건을 직접 평가하는 비용이 더 싸다.

PostgreSQL 플래너는 이 비용을 통계(pg_statistic)와 cost 모델로 자동 계산하여 **Heap Filter 경로를 선택**한다.

### 3-3. GIN이 단독으로는 인덱스를 탄다

개별 조건을 따로 실행하면:

```sql
-- FTS 단독
SELECT id FROM restaurant_search_mv
WHERE search_vector @@ to_tsquery('simple', '치킨');
-- → Bitmap Index Scan on idx_fts_active ✅

-- 카테고리 단독
SELECT id FROM restaurant_search_mv
WHERE category_names @> ARRAY['치킨'];
-- → Bitmap Index Scan on idx_category_active ✅
```

GIN 자체는 정상 동작. OR 결합 + GiST 선행 필터 조합 때문에 플래너가 GIN을 건너뛰는 것이다.

---

## 4. 안티 패턴인가?

**아니다. 현재 상태가 최적이다.**

| 판단 근거 | 설명 |
|---|---|
| 플래너가 비용 기반으로 자동 선택 | GIN BitmapOr를 추가해도 오히려 느려진다 |
| GiST 선행 필터가 강력 | 7.3% 선택 → 남은 행이 적어 Heap Filter가 빠름 |
| 실측 실행 시간 | FTS_MV_RANKED: 118 ms, MV_SINGLE_PASS: 101 ms |
| GIN 인덱스는 낭비가 아님 | 100K+ 규모에서 자동 전환; location 없는 쿼리의 보험 |

안티 패턴의 전형적인 예는 인덱스가 있는데 쿼리 구조 때문에 아예 쓰지 못하는 경우(함수 적용, 묵시적 형변환 등)다. 지금은 **플래너가 비용을 계산해 의도적으로 Heap Filter를 선택**하고 있으므로 다르다.

---

## 5. 규모별 동작 변화 예측

| 데이터 규모 | GiST 통과 행 (3 km 반경) | 예상 플래너 선택 |
|---|---|---|
| 11,200 (현재) | ~816 (7.3%) | Heap Filter (GIN 미사용) |
| 100,000 | ~7,000 (7%) | GIN BitmapOr 사용 가능성 높음 |
| 500,000+ | ~35,000 | GIN BitmapOr 거의 확실 |

규모가 커지면 플래너가 자동으로 GIN을 활성화한다. 인덱스 구조를 변경할 필요 없다.

---

## 6. 성능을 더 높이려면

현재 구조에서 개선 여지가 있는 항목.

| 방법 | 효과 | 비고 |
|---|---|---|
| `radius_m` 파라미터 축소 | GiST 통과 행 감소 → 더 빠름 | 이미 사용자 입력 기반 |
| MV REFRESH 후 ANALYZE | 플래너 통계 갱신 → 추정 오차 감소 | WITHOUT location에서 rows=1 → rows=4,532 개선 확인 |
| 100K 이후 EXPLAIN 재검토 | 플래너 전환 여부 확인 | 규모 변화 시 모니터링 권장 |
| FTS_MV_RANKED 기본 전략 유지 | search_vector GIN 단독 활용 + 고품질 FTS | 현재 운영 중 |

강제로 GIN을 쓰게 하는 방법(`SET enable_indexscan=off`, 조건 분리 CTE 등)은 현재 규모에서 오히려 느리거나 결과 정합성을 해친다.

---

## 7. MV ANALYZE 주의사항

PostgreSQL autoanalyze는 Materialized View를 추적하지 않는다.

```sql
SELECT relname, last_analyze, n_live_tup
FROM pg_stat_user_tables
WHERE relname = 'restaurant_search_mv';
-- last_analyze: NULL, n_live_tup: 0
```

REFRESH 후 반드시 수동 ANALYZE 필요:

```sql
REFRESH MATERIALIZED VIEW CONCURRENTLY restaurant_search_mv;
ANALYZE restaurant_search_mv;
```

ANALYZE 전후 플래너 추정 오차:

| 시점 | rows 추정 | 실제 rows | 오차 배율 |
|---|---|---|---|
| ANALYZE 전 | 1 | 4,532 | 4,532x |
| ANALYZE 후 | 4,532 | 2,952 | 1.5x |

---

## 8. 결론

- GiST만 실행계획에 나타나는 것은 **플래너의 정상적인 비용 최적화 결과**
- GIN 인덱스 4개는 현재 규모에서 Heap Filter보다 비싸므로 플래너가 사용하지 않음
- 인덱스 구조·쿼리 구조 모두 변경 필요 없음
- 100K+ 규모 도달 시 EXPLAIN 재확인 권장
- MV REFRESH 스케줄러에 `ANALYZE restaurant_search_mv` 추가 필요 (별도 액션 아이템)
