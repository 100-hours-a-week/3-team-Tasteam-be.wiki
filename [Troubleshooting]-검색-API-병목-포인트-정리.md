| 항목 | 내용 |
|---|---|
| 문서 제목 | 검색 API 병목 포인트 정리 |
| 문서 식별자 | SQ-002-01 |
| 문서 목적 | 해당 트러블슈팅 이슈의 원인과 해결 과정을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.08 |
| 최종 수정일 | 2026.03.08 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# 검색 API 병목 포인트 정리

## 범위
- `POST /api/v1/search`
- `SearchService.search`
- `SearchQueryRepositoryImpl`
- `SearchHistoryRecorder`

## 현재 기준
- 검색 전략: `TWO_STEP`
- 후보 수: `200`
- 설정 위치: `app-api/src/main/java/com/tasteam/domain/search/repository/SearchQueryProperties.java`

## 병목 포인트

### 본문 쿼리
- 검색 본문은 점수 정렬, `similarity`, 거리 계산, 후보 추출 정렬이 같이 걸린다.
- 현재 기본 전략이 `TWO_STEP`이라도 1단계 후보 추출에서 정렬 비용이 먼저 발생한다.
- 피크 구간에서는 `RDS Fetch data (SELECT)`, `RDS Temp File (Bytes)`, `RDS Cache Hit Rate`를 먼저 본다.
- 코드 기준 진입점: `SearchQueryRepositoryImpl.searchTwoStep`, `searchOneStep`

관련 문서:
- [[BE]-병목-장애-예상지점-탐색-요청-핫패스]([BE]-병목-장애-예상지점-탐색-요청-핫패스)
- [[BE]-병목-장애-예상지점-탐색-DB-쿼리-인덱스]([BE]-병목-장애-예상지점-탐색-DB-쿼리-인덱스)
- [[Troubleshooting] 검색 쿼리 1단계-2단계 비교 (TRGM + 유사도)]([Troubleshooting]-검색-쿼리-1단계-2단계-비교-(TRGM-+-유사도))
- [[Troubleshooting] 검색 쿼리 전략 비교 보고서]([Troubleshooting]-검색-쿼리-전략-비교-보고서)

### 히스토리 기록
- 검색 응답과 별도로 최근 검색어 기록이 따라간다.
- 현재는 `@Async + @Transactional` 경로라서, 피크 구간에는 큐 적체와 커넥션 사용량을 같이 봐야 한다.
- 먼저 볼 지표:
  `executor_queued_tasks{name="search_history"}`, `RDS Number of active connections`, `hikaricp.connections.pending`
- 코드 기준 진입점: `SearchService.search`, `SearchHistoryRecorder.recordSearchHistory`

관련 문서:
- [[BE]-병목-장애-예상지점-탐색-트랜잭션-커넥션]([BE]-병목-장애-예상지점-탐색-트랜잭션-커넥션)
- [[Troubleshooting] 검색 API 커넥션 풀 고갈 (REQUIRES_NEW로 2배 커넥션 점유)]([Troubleshooting]-검색-API-커넥션-풀-고갈-(REQUIRES_NEW로-2배-커넥션-점유))

## 장애 때 보는 순서
1. 검색 API p95, p99가 먼저 올라갔는지 본다.
2. 같은 시점의 `hikaricp.connections.pending`, `RDS Active sessions`를 붙여 본다.
3. `search_history` 큐 길이와 처리 지연을 같이 본다.
4. 검색 쿼리 실행계획 문서 기준으로 후보 추출 정렬이 실제 병목인지 다시 확인한다.

## 관련 문서
- [[BE]-병목-장애-예상지점-탐색-요청-핫패스]([BE]-병목-장애-예상지점-탐색-요청-핫패스)
- [[BE]-병목-장애-예상지점-탐색-DB-쿼리-인덱스]([BE]-병목-장애-예상지점-탐색-DB-쿼리-인덱스)
- [[BE]-병목-장애-예상지점-탐색-트랜잭션-커넥션]([BE]-병목-장애-예상지점-탐색-트랜잭션-커넥션)
- [[Troubleshooting] 검색 쿼리 전략 비교 보고서]([Troubleshooting]-검색-쿼리-전략-비교-보고서)

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.03.08 | Devon.woo - BE | 트러블슈팅 문서 작성 | - |
