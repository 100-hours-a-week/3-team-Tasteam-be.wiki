# [BE] 병목/장애 예상지점 탐색 - 비동기/스케줄러/MQ

## 범위
- `@Async` 실행기
- `@Scheduled` 태스크
- 메시지 큐 소비/재시도 경로

## 후보 목록

### BTL-ASYNC-001
1. BTL-ID: `BTL-ASYNC-001`
2. 경로(Controller→Service→Repo/Infra): `SearchService.search -> SearchHistoryRecorder(@Async: searchHistoryExecutor)`
3. 병목 유형(DB/Txn/Async/Cache/IO): `Async`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/global/config/AsyncConfig.java`, `app-api/src/main/java/com/tasteam/domain/search/service/SearchHistoryRecorder.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `executor.search_history.active`, `executor.search_history.queued`, `RDS Number of active connections`
6. 영향도(1~5): `4`
7. 발생 가능성(1~5): `3`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `24`
10. 권장 대응(즉시/차기스프린트/측정필수): `측정필수`

### BTL-ASYNC-002
1. BTL-ID: `BTL-ASYNC-002`
2. 경로(Controller→Service→Repo/Infra): `ReviewCreatedAiAnalysisEventListener(@Async: aiAnalysisExecutor) -> AiClient`
3. 병목 유형(DB/Txn/Async/Cache/IO): `Async`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/global/config/AsyncConfig.java`, `app-api/src/main/java/com/tasteam/domain/restaurant/service/analysis/ReviewCreatedAiAnalysisEventListener.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `executor.ai_analysis.active`, `executor.ai_analysis.queued`, `RDS Active sessions`
6. 영향도(1~5): `5`
7. 발생 가능성(1~5): `4`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `40`
10. 권장 대응(즉시/차기스프린트/측정필수): `즉시`

### BTL-ASYNC-003
1. BTL-ID: `BTL-ASYNC-003`
2. 경로(Controller→Service→Repo/Infra): `NotificationOutboxScanner(@Scheduled, 30s) -> findCandidates(batchSize=100) -> publish`
3. 병목 유형(DB/Txn/Async/Cache/IO): `Async`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/domain/notification/outbox/NotificationOutboxScanner.java`, `app-api/src/main/resources/application.yml`
5. 관측 지표(Redis/RDS/Actuator 패널): `RDS Update data`, `RDS Transactions`, `Redis Total Commands / sec`, `Redis Network I/O`
6. 영향도(1~5): `4`
7. 발생 가능성(1~5): `4`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `32`
10. 권장 대응(즉시/차기스프린트/측정필수): `차기스프린트`

### BTL-ASYNC-004
1. BTL-ID: `BTL-ASYNC-004`
2. 경로(Controller→Service→Repo/Infra): `ChatStreamSubscriber.refreshSubscriptions/recoverPendingMessages(@Scheduled, 30s)`
3. 병목 유형(DB/Txn/Async/Cache/IO): `Async`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/domain/chat/stream/ChatStreamSubscriber.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `Redis Connected/Blocked Clients`, `Redis Total Time Spent by Command / sec`, `Redis Total Items per DB`
6. 영향도(1~5): `4`
7. 발생 가능성(1~5): `3`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `24`
10. 권장 대응(즉시/차기스프린트/측정필수): `측정필수`

### BTL-ASYNC-005
1. BTL-ID: `BTL-ASYNC-005`
2. 경로(Controller→Service→Repo/Infra): `NotificationMessageQueueConsumer.handleMessage -> retryCountMap(in-memory) -> DLQ publish`
3. 병목 유형(DB/Txn/Async/Cache/IO): `Async`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/domain/notification/consumer/NotificationMessageQueueConsumer.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `Redis Total Commands / sec`, `Redis Network I/O`, `RDS Transactions`
6. 영향도(1~5): `4`
7. 발생 가능성(1~5): `3`
8. 탐지 난이도(1~3): `3`
9. 우선순위 점수: `36`
10. 권장 대응(즉시/차기스프린트/측정필수): `차기스프린트`

### BTL-ASYNC-006
1. BTL-ID: `BTL-ASYNC-006`
2. 경로(Controller→Service→Repo/Infra): `UserActivityDispatchScheduler(@Scheduled, fixedDelay=PT1M) -> dispatch/retry`
3. 병목 유형(DB/Txn/Async/Cache/IO): `Async`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/infra/analytics/UserActivityDispatchScheduler.java`, `app-api/src/main/java/com/tasteam/domain/analytics/dispatch/AnalyticsDispatchProperties.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `RDS Transactions`, `RDS QPS`, `Posthog sink 실패 카운터`
6. 영향도(1~5): `3`
7. 발생 가능성(1~5): `3`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `18`
10. 권장 대응(즉시/차기스프린트/측정필수): `측정필수`
