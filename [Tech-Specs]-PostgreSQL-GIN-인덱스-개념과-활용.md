# PostgreSQL GIN 인덱스 — 개념과 활용

> 관련 문서: [검색 MV 인덱스 활용 분석]([Troubleshooting]-검색-MV-인덱스-활용-분석-GiST-GIN-선택-원리)

---

## 1. GIN이란?

**GIN (Generalized Inverted Index)** — 범용 역인덱스.

"하나의 행 값이 여러 컴포넌트로 분해될 수 있는" 데이터 타입에 특화된 인덱스다.

B-tree가 "값 → 위치"를 저장한다면, GIN은 **"컴포넌트 → 컴포넌트를 포함하는 행들"** 을 저장한다.

---

## 2. 핵심 원리: 역인덱스

### B-tree와 비교

```
B-tree 구조 (행 → 값):
  row 5  → "치킨집"
  row 12 → "치킨마루"
  row 44 → "닭갈비 집"

GIN 구조 (컴포넌트 → 행 목록):
  "치킨" → [row 5, row 12]
  "집"   → [row 5, row 44]
  "마루" → [row 12]
  "닭갈" → [row 44]
  "갈비" → [row 44]
```

검색 시 컴포넌트를 키로 TID(Tuple ID) 목록을 즉시 조회한다. Heap 접근 전에 후보를 극도로 압축할 수 있다.

### 트라이그램(trigram) 분해 예시

`pg_trgm` 확장을 쓰면 문자열을 3자 단위 n-gram으로 분해한다.

```
"치킨마루" → [치킨마, 킨마루]
"치킨집"   → [치킨집]
"닭갈비"   → [닭갈비]
```

`LIKE '%치킨%'` 쿼리가 들어오면:
1. "치킨"을 포함하는 트라이그램 목록 추출
2. GIN에서 TID 목록 반환
3. Bitmap Heap Scan으로 실제 행만 확인

---

## 3. 지원하는 연산자

| 연산자 | 의미 | 필요 확장 |
|---|---|---|
| `LIKE '%keyword%'` | 부분 문자열 포함 | `pg_trgm` |
| `col % 'keyword'` | 유사도 임계값 이상 (기본 0.3) | `pg_trgm` |
| `col @@ tsquery` | 전문 검색 (FTS) | 내장 |
| `array @> ARRAY[...]` | 배열 포함 | 내장 |
| `jsonb @> '{"key": val}'` | JSONB 포함 | 내장 |

---

## 4. 우리 프로젝트에서의 GIN 인덱스

`restaurant_search_mv`에 정의된 GIN 인덱스 4개.

```sql
-- 이름 부분 검색 · 유사도
CREATE INDEX idx_restaurant_search_mv_name_trgm_active
    ON restaurant_search_mv USING GIN (name_lower gin_trgm_ops)
    WHERE deleted_at IS NULL;

-- 전문 검색 (FTS)
CREATE INDEX idx_fts_active
    ON restaurant_search_mv USING GIN (search_vector)
    WHERE deleted_at IS NULL;

-- 카테고리 배열 포함 검색
CREATE INDEX idx_category_active
    ON restaurant_search_mv USING GIN (category_names)
    WHERE deleted_at IS NULL;

-- 주소 부분 검색
CREATE INDEX idx_restaurant_search_mv_addr_trgm_active
    ON restaurant_search_mv USING GIN (addr_lower gin_trgm_ops)
    WHERE deleted_at IS NULL;
```

각 인덱스가 담당하는 검색 조건:

```sql
WHERE
    name_lower LIKE '%치킨%'           -- idx_name_trgm
    OR name_lower % '치킨'             -- idx_name_trgm
    OR search_vector @@ '치킨'         -- idx_fts_active
    OR category_names @> ARRAY['치킨'] -- idx_category_active
```

---

## 5. GIN의 장단점

### 장점
- `LIKE '%keyword%'` 처럼 B-tree가 처리 못하는 연산을 인덱스로 처리
- FTS, 배열, JSONB 등 복합 타입에 범용적으로 적용 가능
- 키 집합이 작고 행이 많을 때 매우 효율적

### 단점
- **쓰기 비용이 높다**: 값 하나 변경 시 역인덱스의 여러 엔트리 갱신 필요
- **Fast Update 버퍼**: GIN은 `gin_pending_list_limit` 크기의 보류 리스트를 유지하고 주기적으로 병합(vacuum 시). 쓰기 부하가 높으면 검색 성능이 일시 저하될 수 있다.
- B-tree보다 인덱스 크기가 크다

---

## 6. GIN이 사용되지 않는 경우

GIN이 있어도 플래너가 사용하지 않을 수 있다.

| 상황 | 이유 |
|---|---|
| 선행 인덱스(GiST 등)가 이미 행을 크게 줄임 | Bitmap 비용 > Heap Filter 비용 |
| 선택률이 높은 조건 (결과가 많음) | Seq Scan이 더 빠름 |
| 통계가 오래됨 (ANALYZE 미실행) | 플래너가 잘못된 비용 추정 |

우리 프로젝트에서 `FTS_MV_RANKED` 전략에 location 필터가 함께 있을 때, GiST가 11,200 → 816행으로 줄이면 GIN을 추가로 쓰는 것이 오히려 느리다. 자세한 분석은 [검색 MV 인덱스 활용 분석]([Troubleshooting]-검색-MV-인덱스-활용-분석-GiST-GIN-선택-원리) 참조.

---

## 7. 운영 주의사항

### VACUUM / autovacuum

GIN의 `pending list`는 VACUUM 시 정리된다. autovacuum 설정이 너무 느슨하면 pending 항목이 쌓여 성능이 저하될 수 있다.

```sql
-- 현재 pending 항목 수 확인
SELECT relname, n_live_tup, n_dead_tup, last_autovacuum
FROM pg_stat_user_tables
WHERE relname = 'restaurant_search_mv';
```

### REINDEX 필요 시점

대규모 삽입 후 인덱스 bloat이 발생하면:

```sql
REINDEX INDEX CONCURRENTLY idx_fts_active;
```
