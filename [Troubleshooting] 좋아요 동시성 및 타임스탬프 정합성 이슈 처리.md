| 항목 | 내용 |
|---|---|
| 문서 제목 | 좋아요 동시성 및 타임스탬프 정합성 이슈 처리 |
| 문서 식별자 | AP-002-01 |
| 문서 목적 | 해당 트러블슈팅 이슈의 원인과 해결 과정을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.02 |
| 최종 수정일 | 2026.03.16 |
| 문서 버전 | v1.1 |

<br>

---

<br>

# 좋아요 동시성 및 타임스탬프 정합성 이슈 처리

## 연관 이슈

- PR #453: https://github.com/100-hours-a-week/3-team-Tasteam-be/pull/453
- 브랜치: `feat/swagger-docs-order` -> `develop`
- 관련 커밋:
  - `63e73cc` fix(analytics): Instant을 OffsetDateTime으로 변환하여 PSQLException 수정
  - `4401889` fix(favorite): createMyFavorite 동시 요청 시 DataIntegrityViolationException 처리 추가

## 배경

운영 안정성과 관련된 두 문제를 하나의 PR에서 수정했습니다.

1. Analytics outbox JDBC 쿼리에서 `Instant` 바인딩 시 PostgreSQL JDBC 타입 캐스팅 오류
2. 좋아요 생성 API 동시 요청 시 unique 제약조건 위반이 500으로 노출되는 문제

## 변경 파일

- `app-api/src/main/java/com/tasteam/domain/analytics/resilience/UserActivitySourceOutboxJdbcRepository.java`
- `app-api/src/main/java/com/tasteam/domain/analytics/dispatch/UserActivityDispatchOutboxJdbcRepository.java`
- `app-api/src/main/java/com/tasteam/domain/favorite/service/FavoriteService.java`

## 이슈 1. TIMESTAMPTZ 바인딩 오류

### 증상

이벤트 저장/재처리 조회 SQL 실행 시 `PSQLException`이 간헐적으로 발생했습니다.

### 원인

`MapSqlParameterSource`에 `Instant`를 `Types.TIMESTAMP_WITH_TIMEZONE`과 함께 직접 바인딩하는 경로에서 드라이버 캐스팅 이슈가 발생했습니다.

### 조치

`Instant`를 직접 전달하지 않고 `OffsetDateTime.ofInstant(..., ZoneOffset.UTC)`로 변환해 전달하도록 변경했습니다.

- `occurredAt`: `Instant` -> `OffsetDateTime(UTC)`
- `now`: `Instant` -> `OffsetDateTime(UTC)`

### 효과

- PostgreSQL JDBC 타입 바인딩 안정성 개선
- UTC 기준 전달이 코드에서 명시됨

## 이슈 2. 좋아요 동시 요청 시 500 응답

### 증상

동일 사용자/동일 식당으로 동시에 `createMyFavorite` 요청이 들어오면 unique 제약조건 위반으로 500이 발생했습니다.

### 원인

`find -> save` 경로에서 race condition이 발생하면 DB unique 충돌이 발생할 수 있습니다.

### 조치

`FavoriteService.createMyFavorite`의 신규 저장 경로에서 `DataIntegrityViolationException`을 catch 하여 `BusinessException(FavoriteErrorCode.FAVORITE_ALREADY_EXISTS)`로 변환했습니다.

### 효과

- 동시 요청 시 500 노출 감소
- 중복 좋아요 요청의 도메인 에러 응답 일관성 확보

## 검증 포인트

- Analytics 이벤트 저장/재처리 SQL에서 타임스탬프 바인딩 예외 재발 여부 확인
- 동일 계정/식당 병렬 요청 시 500 대신 중복 좋아요 도메인 예외 응답 확인
- 최초 좋아요 생성 및 삭제 후 복구 시나리오 정상 동작 확인

## 후속 제안

- 좋아요 생성 API 동시성 테스트 케이스 추가
- Analytics JDBC 시간 타입 바인딩 규칙(UTC `OffsetDateTime`)을 공통 가이드로 명시

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.1 | 2026.03.16 | Devon.woo - BE | 제목에서 PR 번호를 제거하고 본문에 연관 이슈 섹션을 추가 | - |
| v1.0 | 2026.03.02 | Devon.woo - BE | 트러블슈팅 문서 작성 | - |
