# [BE] 요청 경로 병목/장애 예상 지점 정리

## 이 문서의 목적
요청이 몰리는 경로에서 실제로 문제가 생기기 쉬운 지점을 먼저 정리해 둔 문서다.  
장애가 발생했을 때 어디부터 확인할지, 어떤 지표가 먼저 흔들리는지, 당장 어떤 조치를 할지까지 한 번에 보도록 작성했다.

## 요청이 처리되는 기본 흐름
클라이언트 요청 -> Controller -> Service -> Repository/RDS  
서비스 내부에서 필요하면 Async Executor, Redis, MQ, 외부 연동(FCM, Email, S3, AI)을 추가로 타게 된다.  
문제가 커질 때는 보통 DB 구간, 비동기 적체 구간, 외부 연동 지연 구간 순서로 증상이 드러난다.

## 검색 API에서 먼저 막히는 지점

### 어떤 상황에서 문제로 보이나
검색 요청이 늘어나는 시간대에 응답 시간이 갑자기 길어지고, 같은 시점에 검색 히스토리 처리도 밀린다.

### 문제 원인
검색 본문 조회와 부가 조회가 한 요청에 같이 묶여 있어 쿼리 비용이 커지기 쉽다.  
또한 히스토리 기록이 비동기 큐를 타기 때문에 피크 시점에 큐 적체가 뒤늦게 지연으로 나타난다.

### 확인할 신호
- 검색 API p95, p99 상승
- DB active sessions 증가
- search_history 큐 길이 증가

### 확인할 지표
- http_server_requests_seconds_bucket (검색 URI)
- hikaricp_connections_pending, hikaricp_connections_active
- RDS Active sessions, Fetch data, QPS
- executor_queued_tasks{name="search_history"}

### 코드 근거
- [SearchService.java](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/main/app-api/src/main/java/com/tasteam/domain/search/service/SearchService.java#L49)
- [SearchQueryRepositoryImpl.java](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/main/app-api/src/main/java/com/tasteam/domain/search/repository/impl/SearchQueryRepositoryImpl.java#L27)
- [SearchHistoryRecorder.java](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/main/app-api/src/main/java/com/tasteam/domain/search/service/SearchHistoryRecorder.java#L19)

### 먼저 할 조치
검색 본문 쿼리와 부가 조회를 분리해서 각각 시간을 측정한다.  
피크 구간에는 히스토리 기록을 샘플링하거나 배치 처리로 전환하는 방안을 먼저 검토한다.

## 음식점 목록/상세에서 자주 생기는 지점

### 어떤 상황에서 문제로 보이나
목록 API 호출이 늘면 응답 시간이 빠르게 늘고, DB 커넥션 대기가 같이 올라간다.

### 문제 원인
거리 계산, 카테고리, 이미지, 요약 정보가 한 요청에서 연쇄적으로 조회된다.  
정렬과 거리 계산 비용이 커지면 DB 부하가 길게 남아 다음 요청까지 영향을 준다.

### 확인할 신호
- 목록 API p95, p99 급등
- Hikari pending 증가
- RDS temp file, sort 비용 증가

### 확인할 지표
- http_server_requests_seconds_bucket (restaurants URI)
- hikaricp_connections_pending, hikaricp_connections_timeout_total
- RDS Fetch data, Temp File (Bytes), Number of active connections

### 코드 근거
- [RestaurantService.java](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/main/app-api/src/main/java/com/tasteam/domain/restaurant/service/RestaurantService.java#L65)
- [RestaurantQueryRepositoryImpl.java](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/main/app-api/src/main/java/com/tasteam/domain/restaurant/repository/impl/RestaurantQueryRepositoryImpl.java#L30)
- [RestaurantRepository.java](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/main/app-api/src/main/java/com/tasteam/domain/restaurant/repository/RestaurantRepository.java#L16)

### 먼저 할 조치
목록 API 내부 단계를 나눠서 병목 구간을 먼저 고정한다.  
거리/정렬 쿼리는 실행계획으로 인덱스 사용 여부를 바로 재확인한다.

## 채팅 경로에서 체감 지연이 커지는 지점

### 어떤 상황에서 문제로 보이나
사용자는 메시지가 늦게 도착한다고 느끼는데, HTTP 지표만 보면 큰 이상이 없는 경우가 생긴다.

### 문제 원인
채팅은 API 응답보다 이벤트 처리량 영향이 더 크다.  
Redis Stream pending 누적이 생기면 실시간 전달이 아니라 지연 전달 형태로 바뀐다.

### 확인할 신호
- 메시지 도착 지연 체감
- Redis command duration 상위 명령 급등
- recover 이후에도 pending 감소가 느림

### 확인할 지표
- Redis Average Time Spent by Command / sec
- Redis Total Time Spent by Command / sec
- Redis Connected/Blocked Clients, Network I/O
- ws_heartbeat_timeout_total, ws_connections_active

### 코드 근거
- [ChatService.java](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/main/app-api/src/main/java/com/tasteam/domain/chat/service/ChatService.java#L56)
- [ChatStreamSubscriber.java](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/main/app-api/src/main/java/com/tasteam/domain/chat/stream/ChatStreamSubscriber.java#L42)
- [ChatRoomPresenceRegistry.java](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/main/app-api/src/main/java/com/tasteam/domain/chat/presence/ChatRoomPresenceRegistry.java#L13)

### 먼저 할 조치
pending 길이와 소비 지연을 같은 화면에서 동시에 보도록 구성한다.  
채팅 장애 판단은 HTTP 지연보다 이벤트 지연을 먼저 기준으로 잡는다.

## 알림 경로에서 지연이 누적되는 지점

### 어떤 상황에서 문제로 보이나
발송 자체는 실패가 많지 않은데, 사용자 도착 시간이 계속 늦어진다.

### 문제 원인
outbox 적재 -> 스캐너 발행 -> MQ 소비 -> 채널 발송으로 이어지는 구간이 길다.  
중간에 한 구간만 느려져도 backlog가 쌓이고, 재시도와 DLQ가 늘면서 전체 지연이 커진다.

### 확인할 신호
- outbox pending, oldest age 증가
- MQ consume fail 증가
- circuit open 이벤트 반복

### 확인할 지표
- MQ Publish / Consume Rate
  위치: Spring 애플리케이션 대시보드
  의미: 발행 성공량, 소비 성공량 비교
  신호: 발행 곡선이 소비 곡선보다 계속 높으면 큐 적체 가능성 높음

- MQ Consume Fail Rate
  위치: Spring 애플리케이션 대시보드
  의미: 소비 실패 건수 추이
  신호: 특정 topic, provider 구간만 급등하면 메시지 포맷 문제나 외부 채널 오류 가능성 큼

- MQ Consume p95 Latency
  위치: Spring 애플리케이션 대시보드
  의미: 소비 처리시간 95퍼센타일
  신호: 실패율은 낮은데 p95만 오르면 소비는 되지만 처리 속도 급격히 저하된 상태

- Analytics Outbox / Dispatch Counters
  위치: Spring 애플리케이션 대시보드
  의미: dispatch execute, dispatch retry 추이
  신호: retry 비율이 execute 대비 계속 높으면 재처리 루프나 다운스트림 장애 의심

- Transactions
  위치: RDS PostgreSQL 대시보드
  의미: commit, rollback 흐름
  신호: rollback 급증 시 애플리케이션 예외나 타임아웃으로 트랜잭션 실패 빈도 증가

- Update data
  위치: RDS PostgreSQL 대시보드
  의미: 갱신량 추이
  신호: 알림 처리량은 낮은데 update만 높으면 재시도 갱신이 DB 부하로 전파될 가능성

- Number of active connections
  위치: RDS PostgreSQL 대시보드
  의미: 사용 중 커넥션, max_connections 비교
  신호: active가 상한선 근처에서 오래 유지되면 소비 지연이 추가로 커질 가능성

### 코드 근거
- [NotificationOutboxScanner.java](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/main/app-api/src/main/java/com/tasteam/domain/notification/outbox/NotificationOutboxScanner.java#L24)
- [NotificationMessageQueueConsumer.java](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/main/app-api/src/main/java/com/tasteam/domain/notification/consumer/NotificationMessageQueueConsumer.java#L33)
- [NotificationDispatcher.java](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/main/app-api/src/main/java/com/tasteam/domain/notification/dispatch/NotificationDispatcher.java#L27)
- [NotificationOutboxJdbcRepository.java](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/main/app-api/src/main/java/com/tasteam/domain/notification/outbox/NotificationOutboxJdbcRepository.java#L15)

### 먼저 할 조치
backlog와 oldest age를 운영 알람의 기준 지표로 둔다.  
DLQ가 늘 때는 채널별 실패 원인을 먼저 분리해서 재시도 정책을 조정한다.

## 장애 때 보는 순서
1. 어떤 기능이 느린지 먼저 고정한다. 검색, 음식점, 채팅, 알림 중 하나로 좁힌다.
2. 해당 기능의 p95, p99와 DB pool pending을 같이 본다.
3. 비동기 경로가 있으면 executor queue, MQ fail, retry를 바로 붙여 본다.
4. Redis 경로가 있으면 blocked clients와 command duration 상위 항목을 먼저 본다.
5. 외부 연동이 있으면 timeout, error, circuit open 이벤트를 먼저 확인한다.

## 같이 보는 대시보드
- Spring 애플리케이션 대시보드
- Redis 대시보드
- RDS PostgreSQL 대시보드
