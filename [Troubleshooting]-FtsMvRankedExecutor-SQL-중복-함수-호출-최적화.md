| 항목 | 내용 |
|---|---|
| 문서 제목 | FtsMvRankedExecutor SQL 중복 함수 호출 최적화 |
| 문서 식별자 | SQ-008-01 |
| 문서 목적 | FTS_MV_RANKED 전략 실행기의 SQL 중복 연산 문제 원인과 개선 내용을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.20 |
| 최종 수정일 | 2026.03.20 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# FtsMvRankedExecutor SQL 중복 함수 호출 최적화

## 배경

dev 환경에서 검색 API 응답이 느리다는 리포트가 있었다. dev 기본 검색 전략은 `FTS_MV_RANKED`이며, `FtsMvRankedExecutor.buildSql()`이 생성하는 SQL 구조를 분석하자 비용이 높은 함수들이 같은 쿼리 내에서 중복 호출되고 있음이 확인됐다.

---

## 원인 분석

### 기존 SQL 구조 (1-CTE)

```sql
WITH candidates AS (
    SELECT
        mv.restaurant_id,
        ...
        similarity(mv.name_lower, :kw)          AS name_similarity,   -- (A)
        ts_rank_cd(mv.search_vector,
            plainto_tsquery('simple', :kw))      AS fts_rank,          -- (B)
        ST_DistanceSphere(mv.location, ...)      AS distance_meters,   -- (C)
        ...
        (
            ...
            + similarity(mv.name_lower, :kw) * 30.0                    -- (A) 중복
            + ts_rank_cd(mv.search_vector,
                plainto_tsquery('simple', :kw)) * 25.0                 -- (B) 중복
            + ST_DistanceSphere(mv.location, ...) 기반 score           -- (C) 중복
            ...
        ) AS total_score
    FROM restaurant_search_mv mv
    WHERE ...
      AND (
            mv.search_vector @@ plainto_tsquery('simple', :kw)         -- (B) 3번째 호출
            ...
          )
)
SELECT ... FROM candidates
WHERE (cursor 조건)
ORDER BY total_score DESC ...
LIMIT :size
```

### 문제 지점 정리

| 문제 | 함수 | 호출 횟수 | 비고 |
|---|---|---|---|
| `plainto_tsquery()` 중복 | `plainto_tsquery('simple', :kw)` | **3회** | WHERE절, SELECT fts_rank, total_score |
| `similarity()` 중복 | `similarity(mv.name_lower, :kw)` | **2회** | SELECT 컬럼 + total_score |
| `ts_rank_cd()` 중복 | `ts_rank_cd(mv.search_vector, ...)` | **2회** | SELECT 컬럼 + total_score |
| `ST_DistanceSphere()` 중복 | `ST_DistanceSphere(mv.location, ...)` | **2회** | `distanceExpr` + `distanceScore` |
| `CASE WHEN` 중복 | name_exact, category_match, address_match | 각 **2회** | SELECT 컬럼 + total_score |

PostgreSQL은 SELECT 컬럼 별칭을 같은 레벨의 표현식에서 참조할 수 없으므로, `total_score` 계산식에서 컬럼값을 재사용할 수 없고 모든 함수가 재실행된다. `candidateLimit` 기본값이 200이고 `HYBRID_LIMIT_MULTIPLIER = 3`이면 최대 600행에 대해 위 함수들이 중복 실행된다.

---

## 해결 방법

CTE를 역할별로 분리해 각 함수를 1회만 호출하고 이후 컬럼값을 참조하도록 재구성했다.

### 변경 후 SQL 구조 (4-CTE)

```
tsq       → plainto_tsquery를 1회 평가, 이후 CTE에서 참조
filtered  → 인덱스 조건(WHERE)만 담당 + ST_DistanceSphere 1회 계산
scored    → filtered 결과에서 similarity, ts_rank_cd, CASE WHEN 각 1회 계산
ranked    → 이미 계산된 컬럼값으로 total_score 조합 후 LIMIT
```

```sql
WITH tsq AS (
    SELECT plainto_tsquery('simple', :kw) AS q           -- 1회만 평가
),
filtered AS (
    SELECT
        mv.restaurant_id, mv.updated_at,
        mv.name_lower, mv.search_vector,
        mv.category_names, mv.addr_lower,
        ST_DistanceSphere(mv.location, ...) AS distance_meters  -- 1회
    FROM restaurant_search_mv mv, tsq
    WHERE mv.deleted_at IS NULL
      AND ST_DWithin(...)                                        -- GiST 인덱스 활용
      AND (
            mv.name_lower LIKE '%' || :kw || '%'
            OR mv.name_lower % :kw
            OR mv.search_vector @@ tsq.q                        -- tsq 참조
            OR mv.category_names @> ARRAY[:kw]::text[]
          )
),
scored AS (
    SELECT
        f.restaurant_id, f.updated_at,
        CASE WHEN f.name_lower = :kw THEN 1 ELSE 0 END  AS name_exact,     -- 1회
        similarity(f.name_lower, :kw)                   AS name_similarity, -- 1회
        ts_rank_cd(f.search_vector, tsq.q)              AS fts_rank,        -- 1회 (tsq 참조)
        f.distance_meters,                                                   -- filtered에서 가져옴
        CASE WHEN f.category_names @> ARRAY[:kw]::text[] THEN 1 ELSE 0 END AS category_match, -- 1회
        CASE WHEN f.addr_lower LIKE '%' || :kw || '%' THEN 1 ELSE 0 END    AS address_match   -- 1회
    FROM filtered f, tsq
),
ranked AS (
    SELECT
        restaurant_id, updated_at,
        name_exact, name_similarity, fts_rank,
        distance_meters, category_match, address_match,
        (
            name_exact * 100.0                               -- 컬럼값 참조 (재계산 없음)
            + name_similarity * 30.0
            + fts_rank * 25.0
            + category_match * 15.0
            + address_match * 5.0
            + GREATEST(0.0, 1.0 - (distance_meters / :radius_m)) * 50.0
        ) AS total_score
    FROM scored
    ORDER BY total_score DESC, updated_at DESC, restaurant_id DESC
    LIMIT :text_candidate_limit
)
SELECT restaurant_id, name_exact, name_similarity, fts_rank,
       distance_meters, category_match, address_match
FROM ranked
WHERE (cursor 조건)
ORDER BY total_score DESC ...
LIMIT :size
```

---

## 개선 전후 비교

| 항목 | 개선 전 | 개선 후 |
|---|---|---|
| `plainto_tsquery()` 호출 | **3회** | **1회** (tsq CTE) |
| `similarity()` 호출 | **2회** | **1회** (scored CTE) |
| `ts_rank_cd()` 호출 | **2회** | **1회** (scored CTE) |
| `ST_DistanceSphere()` 호출 | **2회** | **1회** (filtered CTE) |
| `CASE WHEN` (name_exact 등 3종) | 각 **2회** | 각 **1회** (scored CTE) |
| total_score 계산 | 함수 재호출 | 컬럼값 참조만 |
| CTE 단계 | candidates 1개 | filtered → scored → ranked 명확 분리 |

---

## 수정 파일

- `app-api/src/main/java/com/tasteam/domain/search/repository/executor/nativesql/FtsMvRankedExecutor.java`

---

## 참고 사항

- `tsq` CTE의 cross join (`FROM ... , tsq`)은 단일 행이므로 실질적인 추가 비용 없음
- `filtered` CTE에서 `ST_DWithin`(GiST 인덱스 활용)과 `ST_DistanceSphere`(정확한 거리 계산)를 분리하지 않고 `ST_DistanceSphere`만 사용하면 인덱스를 타지 않으므로 `ST_DWithin`은 geoFilter 절로 유지
- 동일한 중복 패턴이 `MvSinglePassExecutor`에도 존재함 — 후속 작업 대상

---

## 후속 작업

- [ ] `MvSinglePassExecutor`에 동일한 CTE 분리 패턴 적용
- [ ] EXPLAIN ANALYZE로 개선 전후 실행계획 비교 측정

---

## 관련 문서

- [[Troubleshooting] 검색 FTS_MV_RANKED 전략 설계 및 EXPLAIN 검증]([Troubleshooting]-검색-FTS-MV-RANKED-전략-설계-및-EXPLAIN-검증)
- [[Troubleshooting] 검색 API 병목 포인트 정리]([Troubleshooting]-검색-API-병목-포인트-정리)
- [[Tech-Specs] 검색(Search) 도메인 테크스펙]([Tech-Specs]-검색(Search)-도메인-테크-스펙)

---

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.03.20 | Devon.woo - BE | 트러블슈팅 문서 작성 | - |
