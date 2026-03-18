| 항목 | 내용 |
|---|---|
| 문서 제목 | 알림 비동기 파이프라인 단일화 개선 |
| 문서 목적 | 현재 알림 생성/발송 경로가 여러 갈래로 흩어진 상태를 정리하고, 단일 운영 경로로 수렴시키는 방안을 설계한다. |
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.03.10 |
| 최종 수정일 | 2026.03.10 |
| 문서 버전 | v1.0 |

<br />

# 알림 비동기 파이프라인 단일화 개선

## 현재 경로

현재 알림은 한 경로가 아니다.

| 경로 | 조건 | 현재 역할 |
|---|---|---|
| direct async listener | `MQ off` | 그룹 가입, 회원 가입 인앱 알림 |
| outbox + MQ | `MQ on` | 그룹 가입, 가입 신청, 가입 심사, 회원 가입 |
| legacy group 가입 MQ | `MQ on` | `GroupMemberJoinedEvent`를 별도 topic으로 다시 발행하고 소비 |
| chat 전용 direct async | 항상 활성 | 채팅 인앱 알림 + FCM push |
| admin broadcast async event | 항상 활성 | 202 Accepted 후 background broadcast |

## 현재 구현 근거

| 위치 | 조건 | 현재 역할 | 문제 포인트 |
|---|---|---|---|
| `NotificationEventListener` | `tasteam.message-queue.enabled=false` | 그룹 가입, 회원 가입 알림을 `@Async @EventListener`로 직접 생성 | MQ 경로와 완전히 다른 모델 |
| `NotificationDomainEventListener` | `tasteam.message-queue.enabled=true` | `@TransactionalEventListener(AFTER_COMMIT)`에서 `notification_outbox` enqueue | outbox 적재가 원 트랜잭션 바깥 |
| `GroupMemberJoinedMessageQueuePublisher` | MQ on | `GroupMemberJoinedEvent`를 legacy topic으로 추가 publish | notification request 경로와 중복 |
| `NotificationMessageQueueConsumerRegistrar` | MQ on | legacy group-joined topic을 소비해 바로 인앱 알림 생성 | 단일 파이프라인을 깨고 중복 위험 증가 |
| `ChatNotificationEventListener` | 항상 활성 | 채팅 메시지 후 인앱 알림 생성 + FCM push | outbox, delivery 상태, DLQ 모델을 공유하지 않음 |
| `NotificationDispatcher` | MQ on | `consumed_notification_event` insert 후 채널별 발송 | channel partial failure를 event-level consumed로 덮어버림 |

## 현재 설정 축

실제 경로는 `application.yml`의 메시지큐 설정에 강하게 의존한다.

| 설정 | 기본값 | 실제 의미 |
|---|---|---|
| `MQ_ENABLED` | `false` | 기본 동작은 direct async listener |
| `MQ_PROVIDER` | `none` | MQ enabled를 켜더라도 provider 정렬이 추가로 필요 |
| `tasteam.notification.consumer.group` | `cg.notification.processor.v1` | notification MQ 소비자 멱등 기준 group |

## 문제 정리

### 1. 같은 도메인 이벤트가 두 경로 이상으로 흘러간다

대표 케이스가 그룹 가입이다.

- `NotificationDomainEventListener`가 `notification_outbox`에 적재
- 동시에 `GroupMemberJoinedMessageQueuePublisher`가 legacy topic으로 publish
- `NotificationMessageQueueConsumerRegistrar`가 다시 인앱 알림 생성

이 구조는 중복 알림 가능성을 만든다.

### 2. chat 알림은 공통 규칙을 따르지 않는다

chat 메시지는 서비스 트랜잭션 안에서 이벤트를 publish하고, `@Async @EventListener`가 즉시 반응한다.

문제:

- 트랜잭션 rollback 시 이미 알림이 갔을 수 있음
- outbox, inbox, DLQ, trace log를 공유하지 않음
- 채널별 실패 기준이 공통화되지 않음

### 3. PUSH / EMAIL의 delivery 보장이 약하다

현재 consumer는 message 단위 멱등성만 있다.

- `consumed_notification_event` insert 후
- 채널별 예외는 로그만 남기고 계속 진행

결과:

- WEB은 저장됐는데 PUSH는 실패
- EMAIL은 실패했지만 재시도 row가 없음
- 같은 event는 이미 consumed 처리돼 다시 들어와도 skip

### 4. 운영 관측이 파편화돼 있다

- direct async 경로: queue trace 없음
- chat 경로: notification outbox metric 없음
- legacy group 가입 경로: main notification topic과 별도

## 실제로 어떤 문제가 생기는가

### 시나리오 A. 그룹 가입 알림 중복

1. MQ on 상태에서 그룹 가입이 성공한다.
2. `NotificationDomainEventListener`가 `notification_outbox`에 request를 적재한다.
3. 같은 이벤트를 `GroupMemberJoinedMessageQueuePublisher`가 legacy topic으로도 보낸다.
4. `NotificationMessageQueueConsumerRegistrar`가 별도로 인앱 알림을 생성한다.
5. 결과적으로 같은 가입 사실에서 알림이 2건 생길 수 있다.

### 시나리오 B. 채팅 메시지 롤백 이후 유령 알림

1. `ChatService.sendMessage()` 안에서 메시지 저장과 함께 `ChatMessageSentEvent`를 발행한다.
2. `ChatNotificationEventListener`가 `@Async @EventListener`로 반응해 인앱 알림과 push를 보낸다.
3. 이후 트랜잭션이 롤백되면 채팅 메시지는 최종 저장되지 않는데 알림은 이미 발송됐을 수 있다.

### 시나리오 C. WEB 성공, PUSH 실패, EMAIL 실패

1. `NotificationDispatcher.dispatch()`가 먼저 `consumed_notification_event`를 insert 한다.
2. WEB 저장은 성공한다.
3. PUSH/EMAIL은 예외가 나도 채널별 catch에서 로그만 남긴다.
4. event는 이미 consumed 상태라 재처리 루프에 다시 올라오지 않는다.
5. 운영 관점에서는 "일부 채널 누락"인데 시스템은 "처리 완료"처럼 보인다.

## 왜 문제인가

| 문제 | 실제 영향 |
|---|---|
| 경로 혼재 | 중복 생성, 누락, 경로별 테스트 중복 |
| chat 전용 direct 처리 | 롤백 이후 유령 알림, 공통 장애 대응 불가 |
| channel delivery 상태 부재 | PUSH/EMAIL 최종 실패를 추적/재처리 못 함 |
| legacy path 잔존 | 문서/테스트/운영 모두 복잡해짐 |

## 목표 상태

- 알림 요청 생성은 단일 경로
- 채널 delivery는 채널별 상태를 남김
- chat도 동일 파이프라인 사용
- 그룹 가입 legacy topic 제거
- 운영자는 "요청 outbox"와 "채널 delivery" 두 화면만 보면 상태를 따라갈 수 있음

## 목표 구조

```mermaid
flowchart LR
    classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
    classDef accent fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:1px
    classDef note fill:#eff6ff,stroke:#60a5fa,color:#1e3a8a,stroke-dasharray:3 2

    A["도메인 서비스 <br /> Group / Chat / Auth"]:::primary --> B["notification request outbox"]:::accent
    B --> C["request scanner"]:::accent
    C --> D["notification request consumer"]:::accent
    D --> E["delivery plan 생성"]:::accent
    E --> F["WEB delivery worker"]:::primary
    E --> G["PUSH delivery worker"]:::primary
    E --> H["EMAIL delivery worker"]:::primary
    F --> I["notification"]:::primary
    G --> J["FCM"]:::primary
    H --> K["Email vendor"]:::primary
```

## 개선안

### 1. notification request 경로를 하나로 묶기

모든 알림-producing event는 아래로 통일한다.

1. 비즈니스 트랜잭션 안에서 request outbox append
2. scanner가 MQ publish
3. consumer가 request를 읽어 delivery plan 생성

대상:

- 그룹 가입
- 가입 신청 / 심사
- 회원 가입
- 채팅 메시지
- 향후 공지 / 시스템 알림

### 2. legacy group 가입 MQ 경로 제거

제거 대상:

- `domain.group.member-joined` topic 기반 notification consumer
- `NotificationMessageQueueConsumerRegistrar`
- `GroupMemberJoinedMessageQueuePublisher`의 notification 용도

이 경로는 notification request topic과 목적이 중복된다.

### 3. chat도 공통 outbox 경로로 이동

현재 chat는 direct async 전용이다. 개선 후에는:

- `ChatMessageSentEvent`를 그대로 쓰든
- 별도 `NotificationRequestAppender`를 직접 호출하든

결과는 동일하게 notification request outbox로 들어가야 한다.

### 4. request와 delivery를 분리

권장 테이블:

| 테이블 | 역할 |
|---|---|
| `notification_request_outbox` | "누구에게 어떤 알림 요청이 생겼는가" |
| `notification_delivery` | "채널별로 실제 발송 상태가 무엇인가" |

이 분리가 중요한 이유는 현재 `NotificationDispatcher`가 event-level dedupe만 갖고 있기 때문이다. request와 delivery를 분리해야 다음이 가능해진다.

- business request는 1회만 수용
- WEB / PUSH / EMAIL은 각각 독립적으로 retry
- 같은 request에서 일부 채널만 dead-letter 처리
- 운영 화면에서 event와 delivery를 따로 집계

`notification_delivery` 권장 필드:

| 필드 | 용도 |
|---|---|
| `delivery_id` | 채널 delivery 식별자 |
| `request_event_id` | 원본 알림 요청과 연결 |
| `recipient_id` | 수신자 |
| `channel` | WEB / PUSH / EMAIL |
| `status` | PENDING / SENT / FAILED / DEAD |
| `attempt_count` | 재시도 횟수 |
| `next_retry_at` | backoff |
| `provider_message_id` | FCM / SES 응답 상관관계 |
| `last_error` | 실패 사유 |

### 5. WEB도 delivery record를 남기기

WEB은 내부 DB insert라 가장 단순하지만, 공통 상태 모델에 맞춰 `notification_delivery`를 남겨야 운영에서 채널별 숫자가 맞는다.

## 부분 실패 처리 규칙

### 현재

- WEB 성공
- PUSH 실패
- EMAIL 실패
- consumer는 전체 event를 consumed로 기록

### 개선 후

- request consumer는 채널별 delivery row를 만든다
- 각 worker는 자기 채널 row만 처리한다
- PUSH 실패는 PUSH row만 retry
- WEB 성공은 그대로 유지

이렇게 해야 멱등성과 delivery 재시도가 동시에 성립한다.

## 코드 레벨 정리 대상

| 정리 대상 | 현재 역할 | 정리 방향 |
|---|---|---|
| `NotificationEventListener` | MQ off direct async path | local 전용 fallback 또는 제거 |
| `NotificationDomainEventListener` | MQ on request outbox 생성 | 서비스 내부 append 또는 request factory로 축소 |
| `GroupMemberJoinedMessageQueuePublisher` | legacy group-joined topic 발행 | notification 용도 제거 |
| `NotificationMessageQueueConsumerRegistrar` | legacy topic 소비 후 즉시 알림 생성 | 제거 |
| `ChatNotificationEventListener` | 공통 파이프라인 우회 | request outbox append 기반으로 전환 |
| `NotificationDispatcher` | event-level consumed + channel loop | request consumer / delivery worker 분리 |

## 운영 화면에서 꼭 보여야 할 항목

현재는 "소비 완료 여부"가 너무 거칠다. 단일화 이후에는 최소한 아래가 보여야 한다.

| 화면/지표 | 질문 |
|---|---|
| request backlog | 어떤 알림 요청이 아직 내려가지 않았는가 |
| delivery backlog | 어느 채널이 밀리고 있는가 |
| event type별 생성량 | 특정 이벤트가 폭증했는가 |
| channel failure rate | WEB/PUSH/EMAIL 중 어디가 깨졌는가 |
| dead-letter count | 자동 복구를 넘어선 실패가 몇 건인가 |

## 단계별 적용 순서

1. request outbox와 delivery table 스키마 확정
2. 기존 notification request consumer 뒤에 delivery row 생성 추가
3. WEB worker 분리
4. PUSH / EMAIL worker 분리
5. chat 경로 이관
6. legacy group 가입 MQ 경로 제거
7. direct async listener 제거

## 테스트 포인트

- 그룹 가입 1회에 notification request row 1건만 생기는가
- chat 메시지 rollback 시 delivery row가 남지 않는가
- WEB 성공 + PUSH 실패 시 PUSH row만 retry 되는가
- 같은 request event 재처리 시 duplicate delivery row가 생기지 않는가
- FCM invalid token 처리 후 대상 정리가 delivery 상태와 연결되는가

## 운영 포인트

- request backlog
- channel backlog
- channel별 retry age
- channel별 dead count
- event type별 생성량
- delivery 성공률과 최종 실패율 분리

## 같이 볼 문서

- [트랜잭셔널 아웃박스 원자성 개선]([BE]-트랜잭셔널-아웃박스-원자성-개선)
- [MQ 컨슈머 재처리 · DLQ · pending reclaim 개선]([BE]-MQ-컨슈머-재처리-DLQ-pending-reclaim-개선)
- [이벤트 ID · 멱등성 계약 개선]([BE]-이벤트-ID-멱등성-계약-개선)
