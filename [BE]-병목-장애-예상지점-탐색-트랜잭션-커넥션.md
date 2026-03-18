# [BE] 병목/장애 예상지점 탐색 - 트랜잭션/커넥션

## 범위
- `@Transactional`
- `Propagation.REQUIRES_NEW`
- Outbox enqueue/scan 경로

## 후보 목록

### BTL-TXN-001
1. BTL-ID: `BTL-TXN-001`
2. 경로(Controller→Service→Repo/Infra): `SearchService.search -> SearchHistoryRecorder.recordSearchHistory(@Async + @Transactional)`
3. 병목 유형(DB/Txn/Async/Cache/IO): `Txn`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/domain/search/service/SearchService.java`, `app-api/src/main/java/com/tasteam/domain/search/service/SearchHistoryRecorder.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `RDS Number of active connections`, `RDS Active sessions`, `hikaricp.connections.pending`
6. 영향도(1~5): `4`
7. 발생 가능성(1~5): `4`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `32`
10. 권장 대응(즉시/차기스프린트/측정필수): `차기스프린트`

### BTL-TXN-002
1. BTL-ID: `BTL-TXN-002`
2. 경로(Controller→Service→Repo/Infra): `Notification 이벤트 생성 -> NotificationOutboxService.enqueue(REQUIRES_NEW)`
3. 병목 유형(DB/Txn/Async/Cache/IO): `Txn`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/domain/notification/outbox/NotificationOutboxService.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `RDS Number of active connections`, `RDS Max Connections`, `hikaricp.connections.pending`, `hikaricp.connections.timeout`
6. 영향도(1~5): `5`
7. 발생 가능성(1~5): `4`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `40`
10. 권장 대응(즉시/차기스프린트/측정필수): `즉시`

### BTL-TXN-003
1. BTL-ID: `BTL-TXN-003`
2. 경로(Controller→Service→Repo/Infra): `UserActivity event 저장 후 hook -> UserActivityDispatchOutboxEnqueueHook.afterStored(REQUIRES_NEW)`
3. 병목 유형(DB/Txn/Async/Cache/IO): `Txn`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/infra/analytics/posthog/UserActivityDispatchOutboxEnqueueHook.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `RDS Transactions`, `RDS Number of active connections`
6. 영향도(1~5): `4`
7. 발생 가능성(1~5): `3`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `24`
10. 권장 대응(즉시/차기스프린트/측정필수): `측정필수`

### BTL-TXN-004
1. BTL-ID: `BTL-TXN-004`
2. 경로(Controller→Service→Repo/Infra): `NotificationOutboxScanner.scan -> markPublished/markFailed 반복 UPDATE`
3. 병목 유형(DB/Txn/Async/Cache/IO): `Txn`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/domain/notification/outbox/NotificationOutboxScanner.java`, `app-api/src/main/java/com/tasteam/domain/notification/outbox/NotificationOutboxJdbcRepository.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `RDS Update data`, `RDS Transactions`, `RDS Number of active connections`
6. 영향도(1~5): `4`
7. 발생 가능성(1~5): `4`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `32`
10. 권장 대응(즉시/차기스프린트/측정필수): `차기스프린트`

### BTL-TXN-005
1. BTL-ID: `BTL-TXN-005`
2. 경로(Controller→Service→Repo/Infra): `Restaurant AI 분석 상태 전이 -> RestaurantReviewAnalysisStateService.*(REQUIRES_NEW)`
3. 병목 유형(DB/Txn/Async/Cache/IO): `Txn`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/domain/restaurant/service/analysis/RestaurantReviewAnalysisStateService.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `RDS Transactions`, `RDS Number of active connections`
6. 영향도(1~5): `3`
7. 발생 가능성(1~5): `3`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `18`
10. 권장 대응(즉시/차기스프린트/측정필수): `측정필수`

### BTL-TXN-006
1. BTL-ID: `BTL-TXN-006`
2. 경로(Controller→Service→Repo/Infra): `AI 배치 작업 클레임 -> AiJobClaimService.claim(REQUIRES_NEW)`
3. 병목 유형(DB/Txn/Async/Cache/IO): `Txn`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/batch/ai/service/AiJobClaimService.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `RDS Transactions`, `RDS Lock tables`, `RDS Conflicts/Deadlocks`
6. 영향도(1~5): `3`
7. 발생 가능성(1~5): `3`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `18`
10. 권장 대응(즉시/차기스프린트/측정필수): `측정필수`

## 메모
- 기존 `hikaricp-connection-pool-exhaustion` 장애 이력과 연결되는 후보는 `BTL-TXN-002`, `BTL-TXN-004`로 분류한다.
