# [BE] 병목/장애 예상지점 탐색 - 외부 I/O/종합 우선순위

## 범위
- AI, S3, Posthog, Webhook, FCM/Email 외부 연동 경로
- 1~5단계 병목 후보 통합 우선순위

## 후보 목록

### BTL-IO-001
1. BTL-ID: `BTL-IO-001`
2. 경로(Controller→Service→Repo/Infra): `RestaurantReviewAnalysisService -> AiClient -> aiRestClient`
3. 병목 유형(DB/Txn/Async/Cache/IO): `IO`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/infra/ai/AiClient.java`, `app-api/src/main/java/com/tasteam/infra/ai/AiClientConfig.java`, `app-api/src/main/resources/application.yml`
5. 관측 지표(Redis/RDS/Actuator 패널): `http.server.requests`, `RDS Active sessions`, `executor.ai_analysis.queued`
6. 영향도(1~5): `5`
7. 발생 가능성(1~5): `4`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `40`
10. 권장 대응(즉시/차기스프린트/측정필수): `즉시`

### BTL-IO-002
1. BTL-ID: `BTL-IO-002`
2. 경로(Controller→Service→Repo/Infra): `FileService -> S3StorageClient (presigned/download/list/upload/delete)`
3. 병목 유형(DB/Txn/Async/Cache/IO): `IO`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/infra/storage/s3/S3StorageClient.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `http.server.requests`, `RDS Active sessions`, `외부 스토리지 오류율`
6. 영향도(1~5): `4`
7. 발생 가능성(1~5): `4`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `32`
10. 권장 대응(즉시/차기스프린트/측정필수): `차기스프린트`

### BTL-IO-003
1. BTL-ID: `BTL-IO-003`
2. 경로(Controller→Service→Repo/Infra): `UserActivityDispatchScheduler -> PosthogSink -> posthogRestClient`
3. 병목 유형(DB/Txn/Async/Cache/IO): `IO`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/infra/analytics/posthog/PosthogConfig.java`, `app-api/src/main/resources/application.yml`
5. 관측 지표(Redis/RDS/Actuator 패널): `RDS Transactions`, `dispatch retry 카운터`, `posthog 실패율`
6. 영향도(1~5): `3`
7. 발생 가능성(1~5): `3`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `18`
10. 권장 대응(즉시/차기스프린트/측정필수): `측정필수`

### BTL-IO-004
1. BTL-ID: `BTL-IO-004`
2. 경로(Controller→Service→Repo/Infra): `WebhookErrorEventListener/BatchReportWebhookEventListener -> DiscordWebhookClient`
3. 병목 유형(DB/Txn/Async/Cache/IO): `IO`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/infra/webhook/discord/DiscordWebhookConfig.java`, `app-api/src/main/java/com/tasteam/infra/webhook/discord/DiscordWebhookClient.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `webhook 실패 로그`, `executor.webhook.active`
6. 영향도(1~5): `2`
7. 발생 가능성(1~5): `3`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `12`
10. 권장 대응(즉시/차기스프린트/측정필수): `측정필수`

### BTL-IO-005
1. BTL-ID: `BTL-IO-005`
2. 경로(Controller→Service→Repo/Infra): `NotificationDispatcher -> FcmPushService/EmailSender (Circuit Breaker)`
3. 병목 유형(DB/Txn/Async/Cache/IO): `IO`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/domain/notification/dispatch/NotificationDispatcher.java`, `app-api/src/main/resources/application.yml`
5. 관측 지표(Redis/RDS/Actuator 패널): `RDS Transactions`, `알림 실패율`, `DLQ 적재율`
6. 영향도(1~5): `4`
7. 발생 가능성(1~5): `3`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `24`
10. 권장 대응(즉시/차기스프린트/측정필수): `측정필수`

## Top N (1차 정적 기준)
1. `BTL-DB-001` 검색 점수 쿼리 정렬/함수 비용
2. `BTL-DB-002` 거리 계산 중복 및 커서 조건 비용
3. `BTL-TXN-002` 알림 outbox `REQUIRES_NEW`
4. `BTL-ASYNC-002` `aiAnalysisExecutor` 단일 스레드 병목
5. `BTL-IO-001` AI 연동 타임아웃 의존 경로
6. `BTL-REQ-002` 음식점 조회 fan-out
7. `BTL-CACHE-002` 채팅 Presence 키 증가
8. `BTL-ASYNC-003` outbox 스캐너 배치/주기 한계

## 즉시 대응 후보
- `BTL-DB-001`, `BTL-DB-002`, `BTL-TXN-002`, `BTL-ASYNC-002`, `BTL-IO-001`

## 추가 측정 필수 후보
- `BTL-DB-004`, `BTL-DB-005`, `BTL-TXN-003`, `BTL-ASYNC-004`, `BTL-IO-003`, `BTL-IO-004`
