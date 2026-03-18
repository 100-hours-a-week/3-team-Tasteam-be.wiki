| 항목 | 내용 |
|---|---|
| 문서 제목 | 비동기 테스트 미커밋 데이터 조회 문제 |
| 문서 식별자 | TS-001-01 |
| 문서 목적 | 검색 API 병렬 조회를 `CompletableFuture.supplyAsync`로 분리한 뒤, `@Transactional` 통합 테스트에서 저장 직후 데이터가 조회되지 않던 문제를 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.08 |
| 최종 수정일 | 2026.03.08 |
| 문서 버전 | v1.1 |

<br>

---

<br>

# 비동기 테스트 미커밋 데이터 조회 문제

검색 API 병렬 조회를 붙인 뒤 통합 테스트가 깨진 케이스다.

## 문제 상황

- `SearchService`를 병렬 조회로 바꾼 뒤 통합 테스트 결과가 0건으로 떨어졌다.
- 테스트는 `@Transactional` 상태에서 `save` 후 바로 검색 API를 호출했다.

```
AssertionError: expected: [3] but was: [0]
```

## 문제 원인

- `CompletableFuture.supplyAsync`가 별도 스레드에서 실행되면서 테스트 트랜잭션 컨텍스트를 공유하지 못했다.
- 조회 메서드가 새 읽기 트랜잭션으로 열리면서 미커밋 데이터를 못 읽었다 (`READ COMMITTED`).

## 해결 과정

재현 코드:

```java
@Transactional
@Test
void 검색_결과_3건_기대() {
    fixture.saveThreeRestaurants();

    SearchResult result = searchService.search(command);

    assertThat(result.restaurants()).hasSize(3); // 실제: 0
}
```

조치:
- 프로덕션 Executor는 유지하고, 테스트에서만 `searchQueryExecutor`를 `Runnable::run`으로 덮어썼다.
- 프로덕션 설정은 `@ConditionalOnMissingBean(name = "searchQueryExecutor")`로 열어두었다.

운영 기본 설정:

```java
@Bean(name = "searchQueryExecutor")
@ConditionalOnMissingBean(name = "searchQueryExecutor")
public Executor searchQueryExecutor() {
    return new TaskExecutorAdapter(
        java.util.concurrent.Executors.newVirtualThreadPerTaskExecutor());
}
```

테스트 설정:

```java
@Bean(name = "searchQueryExecutor")
Executor searchQueryExecutor() {
    return Runnable::run;
}
```

## 결과/결론

- 동일 테스트를 재실행했을 때 기대값(3건)으로 복구됐다.
- 프로덕션의 비동기 실행 경로는 유지됐다.
- 재현/검증 명령:

```bash
./gradlew :app-api:test --tests "*SearchService*"
```
- `Runnable::run`은 테스트 전용으로 유지한다. 운영 설정에 들어가면 병렬 이점이 사라진다.

<br>

---

<br>

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.1 | 2026.03.08 | Devon.woo - BE | 문서 목적 구체화 및 섹션명 정리(문제 상황/문제 원인/해결 과정/결과/결론) | - |
