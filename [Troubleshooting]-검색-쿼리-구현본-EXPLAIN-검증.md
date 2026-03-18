| 항목 | 내용 |
|---|---|
| 문서 제목 | 검색 쿼리 구현본 EXPLAIN 검증 |
| 문서 식별자 | - |
| 문서 목적 | 검색 구현본 3개 전략(ONE_STEP, TWO_STEP, JOIN_AGGREGATE)의 실행 계획과 성능 특성을 검증한 결과를 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.10 |
| 최종 수정일 | 2026.03.10 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# 검색 쿼리 구현본 EXPLAIN 검증

## 1. 목적

실서비스 의사결정을 위해 구현된 3개 검색 전략을 EXPLAIN으로 비교했다.
`SearchQueryRepositoryImpl`의 `ONE_STEP`, `TWO_STEP`, `JOIN_AGGREGATE`를 대상으로
실행 계획(스캔 방식, 정렬·조인 비용, JIT 오버드)을 함께 확인했다.

## 2. 실행 환경

- DB: `tasteam-db-loadtest`(Docker 컨테이너, 포트 `55432`)
- 실행 대상 키워드: `강남`, `치킨`, `더미식당-546d8cf5709d-홍대`
- 반경: `3000m`, 위도: `33.153`, 경도: `126.037`
- 페이지 크기: `10`
- `candidate-limit`: short `200`, long 키워드 `80`
- 분석 대상 SQL: `SearchQueryRepositoryImpl.java`의 `ONE_STEP`, `TWO_STEP`, `JOIN_AGGREGATE`
- EXPLAIN 옵션: `ANALYZE, COSTS, VERBOSE, BUFFERS, WAL, TIMING, SUMMARY, SETTINGS` 외 다수 기본 분석 옵션 ON

## 3. 핵심 실행 결과

| keyword | ONE_STEP OFF | ONE_STEP ON | TWO_STEP ON | JOIN_AGGREGATE ON |
|---|---:|---:|---:|---:|
| 강남 | 2280.689 | 1372.210 | 310.788 | 1117.755 |
| 치킨 | 652.127 | 235.203 | 340.426 | 845.224 |

- short keyword 기준 평균
  - `ONE_STEP`: 1466.408 ms
  - `TWO_STEP`: 325.607 ms
  - `JOIN_AGGREGATE`: 981.489 ms

- long keyword (`더미식당...`)
  - ONE_STEP OFF: `1249.369`
  - ONE_STEP ON: `1243.119`
  - TWO_STEP ON: `349.807`
  - JOIN_AGGREGATE ON: `948.649`

## 4. EXPLAIN 패턴 요약

- ONE_STEP OFF
  - 기본적으로 `Seq Scan + Sort + SubPlan` 성격으로 후보군 정리 전 비용이 크다.
- ONE_STEP ON
  - `Seq Scan` 위주에 `st_dwithin`가 붙어 `LIKE/similarity` 대상 후보를 넓게 평가한다.
- TWO_STEP ON
  - 후보를 먼저 제한한 뒤 실제 조회로 진입해 비교적 낮은 총 소요시간을 보였다.
- JOIN_AGGREGATE ON
  - 조인/집계 경로에서 비용이 상승했다.

## 5. 병목 해석

1. 인덱스가 보조적으로만 동작하는 `lower(name)`, `similarity`, 거리 계산 조합이 핵심 병목이었다.
2. `ONE_STEP`는 후보를 좁히기 전 정렬 비용이 선행되어 JIT 오버헤드가 컸다.
3. 현재 샘플에서 `TWO_STEP`이 가장 유리한 실행시간을 보였다.

## 6. 시사점

- 단일 응답 응답시간 기준으로는 `TWO_STEP`이 우세.
- 운영 동시성에서는 다음 항목 추가 검증이 필요:
  - `candidate-limit` 확장(40/80/200/400)
  - 페이지 2 이후(`cursorCondition`)까지의 경로
  - JIT/병렬 설정 변경 영향

## 7. 적용 파일

- `3-team-Tasteam-be/app-api/src/main/java/com/tasteam/domain/search/repository/impl/SearchQueryRepositoryImpl.java`
- `3-team-Tasteam-be/app-api/src/main/java/com/tasteam/domain/search/repository/SearchQueryProperties.java`
- `3-team-Tasteam-cloud/loadtest/suites/search-stress/explain-search-plan.sh`

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 8. 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.03.10 | Devon.woo - BE | 검색 쿼리 구현본 EXPLAIN 검증 문서 최초 등록 | - |
