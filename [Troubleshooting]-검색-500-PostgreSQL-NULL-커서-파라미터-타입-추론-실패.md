| 항목 | 내용 |
|---|---|
| 문서 제목 | 검색 500 - PostgreSQL NULL 커서 파라미터 타입 추론 실패 |
| 문서 식별자 | SQ-012-01 |
| 문서 목적 | 검색 첫 페이지 요청에서 `cursor`가 null일 때 PostgreSQL이 native query 파라미터 타입을 추론하지 못해 500이 발생한 문제의 원인과 해결 방법을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.13 |
| 최종 수정일 | 2026.03.13 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# 검색 500 - PostgreSQL NULL 커서 파라미터 타입 추론 실패

`FTS_MV_RANKED` 기반 검색 전략에서 첫 페이지 요청(`cursor` 없음)만 500으로 떨어지던 문제를 정리한 문서다.

## 문제 상황

- API: `GET /api/v1/search?keyword=<kw>&latitude=<lat>&longitude=<lon>&radiusKm=<r>`
- 첫 페이지 요청(`cursor` 없음)에서 500 INTERNAL_SERVER_ERROR 발생
- PostgreSQL 로그:

```text
ERROR 42P18: could not determine data type of parameter $24
```

## 재현 조건

- `cursor` 쿼리 파라미터가 없는 첫 페이지 요청
- `application.yml`에서 기본 전략 `FTS_MV_RANKED` 활성화
- 동일한 null 커서 조건이면 `HYBRID_SPLIT_CANDIDATES`, `GEO_FIRST_HYBRID`, `READ_MODEL_TWO_STEP`, `MV_SINGLE_PASS`도 잠재적으로 동일 이슈 가능

## 원인 분석

### Java 코드 흐름

`cursor == null`일 때 `NativeSearchExecutorSupport`의 네이티브 실행 루틴에서 아래 파라미터가 모두 null로 바인딩됐다.

```java
Double cursorScore = cursor == null ? null : cursorScoreFts(cursor, radiusMeters);

query.setParameter("cursor_score", cursorScore);
query.setParameter("cursor_updated_at", cursor == null ? null : cursor.updatedAt());
query.setParameter("cursor_id", cursor == null ? null : cursor.id());
```

### SQL 문제 구간

```sql
WHERE (
    :cursor_score IS NULL
    OR total_score < :cursor_score
    OR (total_score = :cursor_score AND updated_at < :cursor_updated_at)
    OR (total_score = :cursor_score AND updated_at = :cursor_updated_at
        AND restaurant_id < :cursor_id)
)
```

### PostgreSQL 타입 추론 실패 메커니즘

PostgreSQL은 named parameter(`:name` -> JDBC `$N`)의 타입을 실행 계획 수립 시점에 추론한다.

1. 비교 연산자 우변이면 컬럼 타입으로 추론한다.
2. `:cursor_score IS NULL`처럼 `IS NULL`만 있으면 타입 정보를 얻지 못한다.

문제는 `OR` 조건의 첫 절이 `:cursor_score IS NULL`이어서 PostgreSQL이 첫 참조 시점에 타입을 확정하지 못한 점이다. 이 때문에 `42P18`가 발생했다.

`cursor_updated_at`(`timestamptz`), `cursor_id`(`bigint`)도 같은 형태라 잠재적으로 같은 문제가 있었다.

## 영향 범위

`native strategy executor` SQL 텍스트(총 5곳)가 영향 범위였다.

| SQL 빌더 메서드 | 사용 전략 |
|---|---|
| `FtsMvRankedExecutor#buildSql` | `FTS_MV_RANKED` |
| `HybridSplitExecutor#buildSql` | `HYBRID_SPLIT_CANDIDATES` |
| `GeoFirstHybridExecutor#buildSql` | `GEO_FIRST_HYBRID` |
| `ReadModelTwoStepExecutor#buildSql` | `READ_MODEL_TWO_STEP` |
| `MvSinglePassExecutor#buildSql` | `MV_SINGLE_PASS` |

QueryDSL 기반 전략(`ONE_STEP`, `TWO_STEP`, `JOIN_AGGREGATE`)은 `BooleanExpression`을 사용해 영향이 없었다.

## 해결 방법

각 SQL 빌더의 커서 조건에 명시적 `CAST`를 추가했다.

```sql
-- 수정 전
WHERE (
    :cursor_score IS NULL
    OR total_score < :cursor_score
    OR (total_score = :cursor_score AND updated_at < :cursor_updated_at)
    OR (total_score = :cursor_score AND updated_at = :cursor_updated_at
        AND restaurant_id < :cursor_id)
)

-- 수정 후
WHERE (
    CAST(:cursor_score AS double precision) IS NULL
    OR total_score < CAST(:cursor_score AS double precision)
    OR (total_score = CAST(:cursor_score AS double precision)
        AND updated_at < CAST(:cursor_updated_at AS timestamptz))
    OR (total_score = CAST(:cursor_score AS double precision)
        AND updated_at = CAST(:cursor_updated_at AS timestamptz)
        AND restaurant_id < CAST(:cursor_id AS bigint))
)
```

`CAST(null AS double precision)`처럼 명시 타입을 주면 값이 null이어도 PostgreSQL이 파라미터 타입을 결정할 수 있다.

- 수정 파일:
  - `app-api/src/main/java/com/tasteam/domain/search/repository/executor/NativeSearchExecutorSupport.java`
  - `app-api/src/main/java/com/tasteam/domain/search/repository/executor/nativesql/FtsMvRankedExecutor.java`
  - `app-api/src/main/java/com/tasteam/domain/search/repository/executor/nativesql/HybridSplitExecutor.java`
  - `app-api/src/main/java/com/tasteam/domain/search/repository/executor/nativesql/GeoFirstHybridExecutor.java`
  - `app-api/src/main/java/com/tasteam/domain/search/repository/executor/nativesql/ReadModelTwoStepExecutor.java`
  - `app-api/src/main/java/com/tasteam/domain/search/repository/executor/nativesql/MvSinglePassExecutor.java`

## 검증

```bash
./gradlew test --tests SearchQueryRepositoryTest
```

- 첫 페이지(`cursor=null`) 기준으로 `FTS_MV_RANKED`, `MV_SINGLE_PASS`, `READ_MODEL_TWO_STEP` 전략에서 동일 증상이 사라졌는지 확인한다.

## 재발 방지 가이드라인

native query에서 null이 될 수 있는 파라미터는 반드시 `CAST`로 타입을 고정한다.

```sql
-- 좋지 않은 예
:some_param IS NULL
OR column < :some_param

-- 권장 예
CAST(:some_param AS <type>) IS NULL
OR column < CAST(:some_param AS <type>)
```

| 파라미터 용도 | CAST 타입 |
|---|---|
| score (`Double`) | `CAST(:x AS double precision)` |
| timestamp (`Instant`) | `CAST(:x AS timestamptz)` |
| id (`Long`) | `CAST(:x AS bigint)` |
| 문자열 | `CAST(:x AS text)` |

이 규칙은 Spring Data JPA의 `@Query(nativeQuery = true)`와 `EntityManager.createNativeQuery()` 모두에 동일하게 적용된다.

<br>

---

<br>

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.03.13 | Devon.woo - BE | PostgreSQL NULL 커서 파라미터 타입 추론 실패 트러블슈팅 문서 최초 등록 | - |
