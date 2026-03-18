| 항목 | 내용 |
|---|---|
| 문서 제목 | 메인 API 성능 최적화 로그 (Round 2) |
| 문서 식별자 | AP-009-01 |
| 문서 목적 | `GET /api/v1/main/home`, `GET /api/v1/main/ai-recommend`의 2차 병목 분석과 구조 변경을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.14 |
| 최종 수정일 | 2026.03.16 |
| 문서 버전 | v1.1 |

<br />

---

<br />

# 메인 API 성능 최적화 로그 (Round 2)

> 작성일: 2026-03-14
> 전편: [[Troubleshooting] 메인 API 성능 최적화 로그]([Troubleshooting]-메인-API-성능-최적화-로그)
> 대상 엔드포인트: `GET /api/v1/main/home`, `GET /api/v1/main/ai-recommend`

## 1. 배경

1차 최적화 이후에도 운영 측정 지연이 남아 있었다.

| 엔드포인트 | 응답 시간 |
|---|---|
| `GET /api/v1/main/home` | 14.897s |
| `GET /api/v1/main/ai-recommend` | 10.760s |

1차에서 정리한 항목:

- `review.restaurant_id` 인덱스
- `resolveLocation()` N+1 제거
- 섹션 병렬화
- 위치 없는 요청 캐시

이번 Round 2에서는 남아 있던 구조적 병목을 다시 확인했다.

## 2. 병목 분석

### 2.1 `@Transactional` + `CompletableFuture` 조합의 idle 커넥션

`MainService.getHome()`에 `@Transactional(readOnly = true)`가 붙어 있으면
HTTP 요청 스레드가 커넥션 1개를 잡은 상태로 `CompletableFuture.join()`만 기다리게 된다.

```text
HTTP 스레드
  -> @Transactional 시작
  -> conn-A 점유
  -> hot/new/category/thumbnail/summary future 대기
  -> conn-A는 일하지 않고 join 끝날 때까지 유지
```

동시에 virtual thread 쪽은 별도 트랜잭션으로 추가 커넥션을 또 잡는다.

```text
getHome() 기준
  HTTP idle 1
  resolveLocation 1
  hot/new 2
  cat/thumb/summary 3
  합계 7
```

조치:

- `getMain()`
- `getHome()`
- `getAiRecommend()`

위 3개 메서드의 `@Transactional(readOnly = true)` 제거.

### 2.2 `getAiRecommend()`의 동기 AI 섹션 실행

`getHome()`은 hot/new 섹션을 즉시 `supplyAsync()`로 보냈지만
`getAiRecommend()`는 AI 섹션을 HTTP 스레드에서 먼저 동기로 처리하고 있었다.

```java
// Before
List<MainRestaurantDistanceProjection> aiRestaurants = fetchAiSection(location);

// After
List<MainRestaurantDistanceProjection> aiRestaurants = CompletableFuture
    .supplyAsync(() -> fetchAiSection(location), mainQueryExecutor)
    .join();
```

효과:

- AI 섹션의 최악 5개 순차 쿼리를 HTTP 스레드에서 떼어냄
- 2.1의 idle 커넥션 제거와 함께 체감 폭 감소

### 2.3 `group_member.member_id` 단독 인덱스 부재

`findFirstGroupLocationByMemberId`는 `member_id` 단독 조건을 쓰는데
기존 unique index는 `(group_id, member_id)`라 직접 seek가 안 됐다.

```text
Rows Removed by Filter: 3,313
Execution Time: 1.815 ms
```

추가 인덱스:

```sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_group_member_member_id_active
    ON group_member (member_id, id DESC)
    WHERE deleted_at IS NULL;
```

의도:

- `member_id` 선행 조건 사용
- `ORDER BY gm.id DESC LIMIT 1`에 맞는 후행 정렬
- soft delete 제외

### 2.4 반경 확장 전략의 최악 경로

기존 `fetchWithRadiusExpansion()`은 3km -> 5km -> 10km -> 20km를 순차로 돌았다.
희소 지역에서는 반경 4회 + random fill 1회로 섹션당 5쿼리가 된다.

개선:

- 최대 반경 20km 1회 조회
- 부족할 때만 random fill

최악 쿼리 수:

| 케이스 | 기존 | 개선 후 |
|---|---|---|
| 희소 지역 섹션 1개 | 5 | 2 |

### 2.5 ST_Distance 과잉 계산

`findHotRestaurants`, `findNewRestaurants`, `findAiRecommendRestaurants`는
DWithin을 통과한 전체 행에 거리 계산을 한 뒤 `LIMIT 20`을 적용하고 있었다.

CTE로 상위 20건을 먼저 고른 뒤 거리 계산 대상으로 줄였다.

```sql
WITH ranked AS (
  SELECT r.id, r.name, r.location
  FROM restaurant r
  ...
  LIMIT 20
)
SELECT id, name,
  ST_Distance(location::geography, ...) AS distanceMeter
FROM ranked
```

## 3. 변경 내용

### 3.1 변경 파일

| 파일 | 변경 내용 |
|---|---|
| `V202603141000__add_index_group_member_member_id.sql` | `group_member` 부분 인덱스 추가 |
| `MainService.java` | `@Transactional` 제거, `getAiRecommend()` 비동기화 |
| `MainDataService.java` | 반경 확장 루프 제거 |
| `RestaurantRepository.java` | 위치 기반 3개 쿼리에 CTE 패턴 적용 |

### 3.2 아키텍처 변화

```text
[기존 getAiRecommend]
HTTP 스레드
  -> resolveLocation 1쿼리
  -> fetchAiSection 최악 5쿼리 순차
  -> 이후 cat/thumb/summary 병렬

[개선 getAiRecommend]
HTTP 스레드
  -> resolveLocation 1쿼리
  -> supplyAsync(fetchAiSection).join()
  -> cat/thumb/summary 병렬
```

```text
[기존 getHome]
HTTP idle 1 + resolveLocation 1 + hot/new 2 + cat/thumb/summary 3 = 7

[개선 getHome]
resolveLocation 1 + hot/new 2 + cat/thumb/summary 3 = 6
```

## 4. 예상 효과

| 문제 | 기존 | 개선 후 기대 |
|---|---|---|
| HTTP idle 커넥션 | 요청당 1개 낭비 | 제거 |
| AI 섹션 실행 | HTTP 스레드 동기 | virtual thread 비동기 |
| `group_member` 조회 | 3,313행 filter walk | 인덱스 seek |
| 반경 확장 | 섹션당 최악 5쿼리 | 섹션당 최악 2쿼리 |
| 거리 계산 | 전체 후보 계산 | 상위 20건만 계산 |

## 5. 검증

```bash
# 변경된 코드 관련 테스트
./gradlew test --tests "com.tasteam.domain.main.*"
```

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT ST_Y(g.location), ST_X(g.location)
FROM group_member gm
JOIN "group" g ON g.id = gm.group_id
WHERE gm.member_id = :memberId
  AND gm.deleted_at IS NULL
  AND g.deleted_at IS NULL
  AND g.status = 'ACTIVE'
  AND g.location IS NOT NULL
ORDER BY gm.id DESC
LIMIT 1;
```

기대:

- `idx_group_member_member_id_active` 사용
- `getHome()` / `getAiRecommend()` 호출 시 idle 커넥션 제거

### 상위/연관 문서

- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 6. 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.1 | 2026.03.16 | Devon.woo - BE | 아키텍처 변화, 예상 효과, 검증 절차를 보강 | - |
| v1.0 | 2026.03.14 | Devon.woo - BE | 트러블슈팅 문서 작성 | - |
