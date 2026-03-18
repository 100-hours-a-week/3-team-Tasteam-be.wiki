| 항목 | 내용 |
|---|---|
| 문서 제목 | 검색 API 최적화 이슈 정리 |
| 문서 식별자 | SQ-001-01 |
| 문서 목적 | 검색 API 최적화 과정에서 발생한 `ST_DWithin` 조건식 인식 실패와 병렬 조회 테스트 미커밋 데이터 조회 실패 문제를 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.08 |
| 최종 수정일 | 2026.03.08 |
| 문서 버전 | v1.1 |

<br>

---

<br>

# 검색 API 최적화 이슈 정리

검색 API 작업 중 바로 영향이 있었던 문제만 정리한다.

## 이슈 1. `ST_DWithin` 조건식 인식 실패

### 문제 상황

```
org.hibernate.query.SemanticException: The type of the expression 'ST_DWithin(...)' is
not boolean but must be for use as a predicate
```

### 문제 원인

- Hibernate 6 JPQL이 `ST_DWithin(...geography...)`를 boolean predicate로 직접 인정하지 못했다.

### 해결 과정

- `FunctionContributor`로 `st_dwithin_geo` 함수 등록
- 내부 표현을 `CASE WHEN ... THEN 1 ELSE 0 END`로 바꾸고 QueryDSL에서 `.eq(1)`로 비교

문제 코드 (실패):

```java
return Expressions.booleanTemplate(
    "function('ST_DWithin', geography({0}), geography(ST_MakePoint({1}, {2})), {3})",
    r.location, longitude, latitude, radiusMeters
);
```

수정 코드:

```java
// FunctionContributor 등록 함수명: st_dwithin_geo
return Expressions.numberTemplate(Integer.class,
    "function('st_dwithin_geo', {0}, {1}, {2}, {3})",
    r.location, longitude, latitude, radiusMeters
).eq(1);
```

```java
// FunctionContributor 핵심 등록부
registry.registerPattern(
    "st_dwithin_geo",
    "CASE WHEN ST_DWithin(geography(?1), geography(ST_MakePoint(?2, ?3)), ?4) THEN 1 ELSE 0 END",
    typeRegistry.resolve(StandardBasicTypes.INTEGER)
);
```

### 결과/결론

- JPQL에서 반경 필터 조건이 정상 동작한다.
- 동일 예외가 재발하지 않는다.

## 이슈 2. 병렬 테스트에서 미커밋 데이터 조회 실패

### 문제 상황

```
AssertionError: expected: [3] but was: [0]
```

### 문제 원인

- `CompletableFuture.supplyAsync`가 별도 스레드에서 실행되어 테스트 트랜잭션을 공유하지 못했다.
- `@Transactional` 테스트의 미커밋 데이터가 새 읽기 트랜잭션에서 보이지 않았다.

### 해결 과정

재현 코드:

```java
CompletableFuture<GroupPage> groupFuture =
    CompletableFuture.supplyAsync(() -> searchDataService.fetchGroups(command), executor);
CompletableFuture<RestaurantPage> restaurantFuture =
    CompletableFuture.supplyAsync(() -> searchDataService.fetchRestaurants(command), executor);
```

수정 코드:

```java
@Bean(name = "searchQueryExecutor")
@ConditionalOnMissingBean(name = "searchQueryExecutor")
public Executor searchQueryExecutor() {
    return new TaskExecutorAdapter(
        java.util.concurrent.Executors.newVirtualThreadPerTaskExecutor());
}

@Bean(name = "searchQueryExecutor")
Executor searchQueryExecutor() {
    return Runnable::run;
}
```

### 결과/결론

- 통합 테스트가 기대값으로 복구됐다.
- 운영 비동기 경로는 유지됐다.
- 재검증 명령:

```bash
./gradlew :app-api:test --tests "*SearchQueryRepositoryTest" --tests "*SearchService*"
```

<br>

---

<br>

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.1 | 2026.03.08 | Devon.woo - BE | 문서 목적 구체화 및 이슈별 섹션명 정리(문제 상황/문제 원인/해결 과정/결과/결론) | - |
