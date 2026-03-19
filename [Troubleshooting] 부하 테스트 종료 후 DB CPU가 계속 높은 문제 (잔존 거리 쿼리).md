| 항목 | 내용 |
|---|---|
| 문서 제목 | 부하 테스트 종료 후 DB CPU가 계속 높은 문제 (잔존 거리 쿼리) |
| 문서 식별자 | SQ-014-01 |
| 문서 목적 | 해당 트러블슈팅 이슈의 원인과 해결 과정을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.08 |
| 최종 수정일 | 2026.03.08 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# 부하 테스트 종료 후 DB CPU가 계속 높은 문제 (잔존 거리 쿼리)

## 증상
- 부하 테스트를 중단한 뒤에도 PostgreSQL CPU가 계속 높게 유지됐다.
- 애플리케이션, `k6`, `locust` 프로세스는 보이지 않았는데 `docker stats` 기준 DB CPU가 약 `786%`까지 올라갔다.
- 이후 시나리오에서 Hikari 타임아웃이 이어졌다.

## 이번 확인 결과
- `pg_stat_activity`에 `state='active'` 세션 10개가 계속 남아 있었다.
- 세션 `application_name`은 `PostgreSQL JDBC Driver`, `client_addr`는 Docker 브리지 주소였다.
- 실행 중인 SQL은 `WITH ranked AS (...)`, `SELECT DISTINCT ON (r.id)`, `ST_DWithin`, `ST_Distance`를 포함한 거리 조회 쿼리였다.
- 병렬 워커도 같이 붙어 있어서 실제 CPU 사용량이 더 커졌다.
- 코드 경로는 그룹 기준 근처 음식점 조회였다.
  - `RestaurantService.searchNearbyGroupRestaurant`
  - `RestaurantQueryRepositoryImpl.findRestaurantsWithDistance(groupId, ...)`

## 원인
- 이번 문제는 검색어 기반 `SearchService` 쿼리 병목과는 결이 다르다.
- 부하 테스트 중 실행된 거리 조회 쿼리가 DB 안에서 오래 남아 계속 돌고 있었다.
- 클라이언트가 이미 멈췄더라도 DB 서버 프로세스가 질의를 끝내지 못한 상태면 CPU는 계속 오른다.
- 그래서 겉보기에는 유휴 상태처럼 보여도 실제로는 DB가 active query를 처리 중인 상태였다.

## 바로 확인할 것
```sql
SELECT
  pid,
  application_name,
  client_addr,
  state,
  wait_event_type,
  wait_event,
  now() - query_start AS age,
  left(query, 220) AS query
FROM pg_stat_activity
WHERE datname = 'tasteam'
ORDER BY query_start;
```

다음 패턴이면 이번 문제와 같은 축으로 본다.
- `state='active'`
- `ST_DWithin`, `ST_Distance`, `WITH ranked`, `DISTINCT ON (r.id)` 포함
- parallel worker 다수 동반

## 즉시 조치
남아 있는 active backend를 종료한다.

```sql
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE datname = 'tasteam'
  AND pid <> pg_backend_pid()
  AND state = 'active';
```

이번 확인에서는 이 조치 후:
- `pg_stat_activity` active 세션이 `0`으로 내려갔다.
- DB CPU가 약 `786%`에서 `28%` 수준으로 떨어졌다.

## 왜 Hikari 문제처럼 보였는가
- 애플리케이션 쪽에서는 새 커넥션을 못 가져와 `Connection is not available` 로그가 먼저 보였다.
- 실제 바닥 원인은 풀 크기 자체보다, 이미 DB에서 오래 붙잡고 있던 무거운 거리 쿼리였다.
- 즉, 커넥션 풀 고갈은 결과이고, 잔존 장기 쿼리가 선행 원인이었다.

## 재발 방지
- 부하 테스트 직후 `pg_stat_activity`를 같이 확인한다.
- 거리 조회 쿼리에는 `statement_timeout` 또는 JDBC query timeout을 걸어 장기 실행을 끊는다.
- 다음 실행 전 active 세션 수와 parallel worker 잔존 여부를 먼저 본다.
- 해당 쿼리는 `EXPLAIN ANALYZE`로 다시 잡아서 `review` 존재 조건, 카테고리 조인, 거리 정렬 비용을 분리해서 본다.
- 부하 테스트 스위트 사이에 서버 종료만 보지 말고 DB active query 정리까지 체크한다.

## 관련 문서
- [[Troubleshooting] 검색 API 병목 포인트 정리]([Troubleshooting]-검색-API-병목-포인트-정리)
- [[Troubleshooting] 검색 API 커넥션 풀 고갈 (REQUIRES_NEW로 2배 커넥션 점유)]([Troubleshooting]-검색-API-커넥션-풀-고갈-(REQUIRES_NEW로-2배-커넥션-점유))
- [RDS-PostgreSQL-모니터링-장애-대응-가이드-DevOps](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/RDS-PostgreSQL-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EC%9E%A5%EC%95%A0-%EB%8C%80%EC%9D%91-%EA%B0%80%EC%9D%B4%EB%93%9C-DevOps)

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.03.08 | Devon.woo - BE | 트러블슈팅 문서 작성 | - |
