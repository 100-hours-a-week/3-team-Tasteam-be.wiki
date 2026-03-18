| 항목 | 내용 |
|---|---|
| 문서 제목 | 알림(Notification) 테크 스펙 |
| 문서 목적 | 알림 생성/조회/읽음 처리/선호도/푸시 대상(FCM 토큰) 관리 기능의 요구사항·데이터 모델·API 계약·처리 흐름·운영 <br /> 기준을 정의하여 구현/리뷰/테스트 기준으로 활용한다. |
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.01.13 |
| 최종 수정일 | 2026.03.13 |
| 문서 버전 | v2.2 |

<br>

# 알림(Notification) - BE 테크스펙

---

# **[1] 배경 (Background)**

## **[1-1] 프로젝트 목표 (Objective)**

사용자에게 중요한 이벤트를 "지연/누락 없이" 전달하고, 앱 내에서 조회·읽음 처리·선호도 설정이 가능한 알림 시스템을 제공한다.

- **핵심 결과 (Key Result) 1:** 알림 목록 조회 성능 p95 ≤ `200ms`, p99 ≤ `400ms` (기본 `size=10`, 최대 `100`)
- **핵심 결과 (Key Result) 2:** 실시간성 — 트리거 발생 → 인앱 알림 생성 p95 ≤ `1s`, 푸시 수신 p95 ≤ `5s` (채널별 SLA 정의)
- **핵심 결과 (Key Result) 3:** **[신규]** 알림 발행 유실률 < `0.01%` (Outbox 기반 발행 보장)
- **핵심 결과 (Key Result) 4:** **[신규]** 채널별 발송 성공률 ≥ `99.5%` (PUSH), 이메일 벤더 SLA 기준

<br>

## **[1-2] 문제 정의 (Problem)**

- **기존 방식의 문제:** `@Async + @EventListener` (인메모리 비동기) — 프로세스 재시작 시 알림 유실, 발행 보장 없음, 채널별 재시도·실패 추적 불가능
- **신규 방식:** MQ(Redis Stream 또는 Kafka) + Outbox 패턴 — 발행 보장 + 채널별 재시도 + 실패 격리. `MQ_PROVIDER` 환경변수로 provider 전환 가능

<br>

## **[1-3] 목표가 아닌 것 (Non-goals)**

- SMS 구현 (벤더 미확정, TBD)
- Exactly-once 전달 보장 — Redis Stream provider 사용 시 At-least-once + 멱등 처리로 대체. Kafka provider 사용 시 EOS 5-Pillar(`executeInTransaction` + `read_committed` + `MANUAL_IMMEDIATE` ack)로 exactly-once에 근접한 보장 제공
- 마케팅/광고성 알림 (수신 동의/법적 고지)
- 알림 템플릿 다국어/i18n 개인화

<br>

---

# **[2] 알림 채널 및 이벤트 매핑**

## **[2-1] 알림 채널 (4가지)**

| 채널 | 구현 수준 | 발송 주체 |
|---|---|---|
| `WEB` | 완전 구현 | `notification` 테이블 INSERT |
| `PUSH` | 완전 구현 | FCM (`FcmPushService`) |
| `EMAIL` | 부분 구현 | `LoggingEmailSender` (기본, 콘솔 출력). 운영 구현체(`SesEmailSender` 등) 미추가 — 인터페이스만 완성 |
| `SMS` | 미구현 (TBD) | - |

## **[2-2] 알림 유형 (3가지)**

- `CHAT`: 채팅 관련 알림 (새 메시지, 멘션 등)
- `SYSTEM`: 시스템 이벤트 (그룹 가입, 보안 경고 등)
- `NOTICE`: 공지/운영 알림 (관리자 공지, 시스템 공지 등)

## **[2-3] 이벤트-채널-이메일 템플릿 매핑**

| 이벤트 | 알림 유형 | WEB | PUSH | EMAIL 템플릿 | deepLink | 비고 |
|---|---|:---:|:---:|---|---|---|
| `GroupMemberJoinedEvent` | SYSTEM | O | — | - | `/groups/{groupId}` | MQ off: WEB만. MQ on: 페이로드 채널 기준 |
| `GroupRequestSubmittedEvent` | SYSTEM | O | O | - | `/groups/{groupId}/requests` | MQ on 전용 |
| `GroupRequestReviewedEvent` (승인) | SYSTEM | O | O | `group-request-approved.html` | `/groups/{groupId}` | |
| `GroupRequestReviewedEvent` (반려) | SYSTEM | O | O | `group-request-rejected.html` | `/groups` | |
| `MemberRegisteredEvent` | SYSTEM | — | O | `member-welcome.html` | - | 환영 메일 |
| `ChatMessageSentEvent` | CHAT | O | O | - | `/chat/rooms/{chatRoomId}` | 오프라인 시 PUSH, ChatNotificationEventListener |

## **[2-4] 채널 선호도 기본값**

| 채널 | 기본값 |
|---|---|
| `WEB` | true |
| `PUSH` | true |
| `EMAIL` | false |
| `SMS` | false |

> 저장된 row가 없을 때는 위 기본값을 코드에서 적용한다. `WEB=off`이면 `notification` INSERT 생략.

<br>

---

# **[3] 설계 및 기술 자료 (Architecture and Technical Documentation)**

## **[3-1] 아키텍처 개요**

<img width="1298" height="460" alt="이벤트 드라이븐 아키택처 요약본 drawio (1)" src="https://github.com/user-attachments/assets/339a7167-0923-4421-acd6-46953d89d46b" />




### 의존성 관계

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '14px', 'fontFamily': 'trebuchet ms, sans-serif', 'edgeLabelBackground': '#ffffff'}}}%%
flowchart LR
    classDef serviceNode fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#1E3A5F
    classDef storageNode fill:#EDE9FE,stroke:#7C3AED,stroke-width:2px,color:#2E1065
    classDef hookNode    fill:#FFF7ED,stroke:#EA580C,stroke-width:2px,color:#7C2D12
    classDef mqNode      fill:#E0F2FE,stroke:#0284C7,stroke-width:2px,color:#0C4A6E,font-weight:bold
    classDef extNode     fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#78350F,font-weight:bold
    classDef domainNode  fill:#F0FDF4,stroke:#22C55E,stroke-width:2px,color:#14532D

    subgraph NotificationDomain["Notification Domain"]
        ApiLayer["HTTP API Layer"]:::serviceNode
        UseCaseLayer["Use-case Layer"]:::serviceNode
        DomainEventListener["NotificationDomainEventListener"]:::hookNode
        Publisher["NotificationEventPublisher"]:::hookNode
        Outbox["notification_outbox"]:::storageNode
        Scanner["NotificationOutboxScanner"]:::serviceNode
        Consumer["NotificationMessageQueueConsumer"]:::serviceNode
        Dispatcher["NotificationDispatcher"]:::serviceNode
        Db[("notification<br />member_notification_preference<br />push_notification_target<br />notification_outbox<br />consumed_notification_event")]:::storageNode
    end

    Redis["Redis Stream<br />evt.notification.v1"]:::mqNode
    Fcm["FCM"]:::extNode
    EmailSender["EmailSender"]:::extNode
    AuthDomain["Auth Domain<br />AccessToken"]:::domainNode
    MemberDomain["Member Domain<br />member"]:::domainNode

    ApiLayer            --> UseCaseLayer
    UseCaseLayer        --> Db
    ApiLayer            --> AuthDomain
    UseCaseLayer        --> MemberDomain
    DomainEventListener --> Publisher
    Publisher           --> Outbox
    Scanner             --> Outbox
    Scanner             --> Redis
    Redis               --> Consumer
    Consumer            --> Dispatcher
    Dispatcher          --> Db
    Dispatcher          --> Fcm
    Dispatcher          --> EmailSender

    style NotificationDomain fill:#F8FAFF,stroke:#93C5FD,stroke-width:2px,color:#1E3A5F
```

### 상세 파이프라인 구조도 (도메인 이벤트 → Outbox → Redis Stream → 채널 발송)

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'fontSize': '13px', 'fontFamily': 'trebuchet ms, sans-serif', 'edgeLabelBackground': '#f8fafc'}}}%%
flowchart TD
    %% ── 노드 타입별 스타일 ─────────────────────────────────────────
    classDef trigger  fill:#DCFCE7,stroke:#16A34A,stroke-width:2px,color:#14532D,font-weight:bold
    classDef service  fill:#DBEAFE,stroke:#2563EB,stroke-width:2px,color:#1E3A5F
    classDef decision fill:#FEF9C3,stroke:#CA8A04,stroke-width:2px,color:#713F12
    classDef storage  fill:#EDE9FE,stroke:#7C3AED,stroke-width:2px,color:#2E1065
    classDef drop     fill:#FEE2E2,stroke:#DC2626,stroke-width:2px,color:#7F1D1D
    classDef success  fill:#D1FAE5,stroke:#059669,stroke-width:2px,color:#064E3B,font-weight:bold
    classDef dlq      fill:#FCE7F3,stroke:#BE185D,stroke-width:2px,color:#500724,font-weight:bold
    classDef extapi   fill:#FEF3C7,stroke:#D97706,stroke-width:2px,color:#78350F,font-weight:bold
    classDef hook     fill:#FFF7ED,stroke:#EA580C,stroke-width:2px,color:#7C2D12
    classDef mq       fill:#E0F2FE,stroke:#0284C7,stroke-width:2px,color:#0C4A6E,font-weight:bold
    classDef channel  fill:#F0FDF4,stroke:#22C55E,stroke-width:2px,color:#14532D

    %% ── 도메인 이벤트 트리거 ───────────────────────────────────────
    subgraph DOMAIN["도메인 이벤트 트리거"]
        direction TB
        DE1(["GroupMemberJoinedEvent"]):::trigger
        DE2(["GroupRequestReviewedEvent"]):::trigger
        DE3(["SecurityEvent · NoticeEvent"]):::trigger
        LISTENER["NotificationDomainEventListener<br />@TransactionalEventListener<br />phase = AFTER_COMMIT · fallbackExecution = true"]:::trigger

        DE1 & DE2 & DE3 --> LISTENER
    end

    %% ── 발행 전략 ──────────────────────────────────────────────────
    subgraph PUBLISH["NotificationEventPublisher  ·  발행 전략 선택"]
        direction TB
        PUB_COND{"tasteam.message-queue<br />.enabled = true ?"}:::decision
        OUTBOX_PUB["OutboxNotificationEventPublisher"]:::hook
        DIRECT_PUB["DirectNotificationEventPublisher<br />(MQ 비활성 fallback)"]:::hook
        ENQUEUE["NotificationOutboxService<br />.enqueue()<br />@Transactional(REQUIRES_NEW)"]:::hook

        PUB_COND   -->|"true"| OUTBOX_PUB
        PUB_COND   -->|"false"| DIRECT_PUB
        OUTBOX_PUB --> ENQUEUE
    end

    LISTENER --> PUB_COND

    %% ── Outbox 테이블 ──────────────────────────────────────────────
    OUTBOX_TBL[("notification_outbox<br />status = PENDING<br />event_id UNIQUE")]:::storage
    ENQUEUE --> OUTBOX_TBL

    %% ── Outbox 스캐너 ──────────────────────────────────────────────
    subgraph OUTBOX_SCAN["Notification Outbox Scanner  ·  fixedDelay = 30s · 배치 100건"]
        direction TB
        SCAN_SCHED(["스케줄 태스크"]):::trigger
        SCAN_CAND["PENDING / FAILED 폴링<br />next_retry_at IS NULL OR ≤ NOW()"]:::service
        SCAN_PUB["MessageQueueProducer<br />.publish(payload)"]:::service
        SCAN_OK["status = PUBLISHED<br />published_at = now()"]:::success
        SCAN_FAIL["retry_count++<br />next_retry_at = NOW() + LEAST(300s, 10s × 2^n)<br />retry_count > 5 → status = FAILED"]:::drop

        SCAN_SCHED --> SCAN_CAND
        SCAN_CAND  --> SCAN_PUB
        SCAN_PUB   -->|"성공"| SCAN_OK
        SCAN_PUB   -->|"실패"| SCAN_FAIL
    end

    OUTBOX_TBL --> SCAN_SCHED
    SCAN_FAIL  -.->|"다음 폴링 주기"| SCAN_CAND

    %% ── Redis Stream ───────────────────────────────────────────────
    REDIS_STREAM[("Redis Stream<br />evt.notification.v1<br />Consumer Group: cg.notification.processor.v1")]:::mq
    SCAN_OK ==> REDIS_STREAM

    %% ── Consumer ────────────────────────────────────────────────────
    subgraph CONSUMER["NotificationMessageQueueConsumer  ·  handleRecord()"]
        direction TB
        RECV["NotificationRequestedPayload 역직렬화"]:::service
        INBOX{"consumed_notification_event<br />INSERT (consumer_group, event_id)<br />멱등 체크"}:::decision
        INBOX_SKIP["ACK 후 skip<br />(UNIQUE 충돌 = 중복)"]:::drop
        PREF["MemberNotificationPreference 조회<br />없으면 기본값 적용<br />(WEB=true · PUSH=true · EMAIL=false)"]:::service

        RECV  --> INBOX
        INBOX -->|"UNIQUE 충돌"| INBOX_SKIP
        INBOX -->|"신규"| PREF
    end

    REDIS_STREAM --> RECV
    DIRECT_PUB   -.->|"fallback 직접 호출"| PREF

    %% ── 채널 분기 발송 ──────────────────────────────────────────────
    subgraph DISPATCH["NotificationDispatcher  ·  채널별 발송"]
        direction TB
        WEB["WEB · is_enabled = true<br />NotificationService.createNotification()<br />notification 테이블 INSERT<br />(event_id UNIQUE 보호)"]:::channel
        PUSH["PUSH · is_enabled = true<br />FcmPushService.sendToMember()<br />Circuit Breaker: 연속 5회 → 1분 OPEN<br />영구 실패 토큰 자동 삭제"]:::extapi
        EMAIL["EMAIL · is_enabled = true<br />EmailSender.sendTemplateEmail()<br />Circuit Breaker: 연속 3회 → 5분 OPEN<br />(Thymeleaf 템플릿 렌더링)"]:::extapi
    end

    PREF --> WEB
    PREF --> PUSH
    PREF --> EMAIL

    %% ── ACK / DLQ ──────────────────────────────────────────────────
    ACK(["opsForStream().acknowledge()<br />ACK 완료"]):::success
    DLQ_NODE[["evt.notification.v1.dlq<br />retry-count > 3<br />수동 재처리 / 알람"]]:::dlq

    WEB  --> ACK
    PUSH --> ACK
    EMAIL --> ACK
    RECV -.->|"retry-count > 3"| DLQ_NODE

    %% ── 서브그래프 배경 스타일 ─────────────────────────────────────
    style DOMAIN       fill:#F0FDF4,stroke:#86EFAC,stroke-width:2px,color:#14532D
    style PUBLISH      fill:#FFF7ED,stroke:#FDBA74,stroke-width:2px,color:#7C2D12
    style OUTBOX_SCAN  fill:#FFFBEB,stroke:#FDE68A,stroke-width:2px,color:#78350F
    style CONSUMER     fill:#EFF6FF,stroke:#93C5FD,stroke-width:2px,color:#1E3A5F
    style DISPATCH     fill:#ECFDF5,stroke:#6EE7B7,stroke-width:2px,color:#064E3B
```

### 이벤트 발송 시퀀스 — MQ 비활성 (Mode A)

```mermaid
sequenceDiagram
    participant D as 도메인
    participant EL as NotificationEventListener
    participant NS as NotificationService
    participant DB as notification 테이블

    D->>EL: ApplicationEvent 발행
    activate EL
    Note right of EL: @EventListener + @Async("notificationExecutor")
    EL->>NS: createNotification(memberId, type, title, body)
    NS->>DB: INSERT INTO notification
    deactivate EL
```

### 이벤트 발송 시퀀스 — MQ 활성 (Mode B)

```mermaid
sequenceDiagram
    participant D as 도메인
    participant DEL as NotificationDomainEventListener
    participant OBS as NotificationOutboxService
    participant OBT as notification_outbox
    participant SCAN as NotificationOutboxScanner
    participant MQ as MQ Broker (Redis Stream / Kafka)
    participant CON as NotificationMQConsumer
    participant DISP as NotificationDispatcher
    participant CER as consumed_notification_event

    D->>DEL: ApplicationEvent 발행
    activate DEL
    Note right of DEL: @TransactionalEventListener(AFTER_COMMIT)
    DEL->>OBS: enqueue(NotificationRequestedPayload)
    OBS->>OBT: INSERT status=PENDING
    deactivate DEL

    loop 30초마다
        SCAN->>OBT: findCandidates(limit=100)
        OBT-->>SCAN: PENDING/FAILED 항목
        SCAN->>MQ: publish(NOTIFICATION_REQUESTED)
        SCAN->>OBT: markPublished(eventId)
    end

    MQ->>CON: consume message
    activate CON
    CON->>DISP: dispatch(payload)
    activate DISP
    DISP->>CER: tryInsert(consumerGroup, eventId)
    alt 중복 이벤트
        CER-->>DISP: duplicate key
        DISP-->>CON: SKIP
    else 신규 이벤트
        CER-->>DISP: 성공
        DISP->>DISP: 회원 알림 설정 조회
        Note right of DISP: WEB / PUSH / EMAIL 채널별 분기 발송
    end
    deactivate DISP
    deactivate CON
```

### 채팅 알림 전용 경로 (항상 활성)

```mermaid
sequenceDiagram
    participant C as 채팅 도메인
    participant CEL as ChatNotificationEventListener
    participant NS as NotificationService
    participant PREFS as NotificationPreferenceService
    participant PRES as ChatRoomPresenceRegistry
    participant FCM as FcmPushService
    participant MET as MeterRegistry

    C->>CEL: ChatMessageSentEvent
    activate CEL
    Note right of CEL: @Async("notificationExecutor")

    loop 수신자별 (발신자 제외)
        CEL->>NS: createNotification(memberId, CHAT, title, body)
        Note right of NS: WEB 채널 저장

        CEL->>PREFS: getEnabledMap(memberIds, PUSH, CHAT)
        PREFS-->>CEL: Map<memberId, enabled>

        alt PUSH 활성
            CEL->>PRES: isMemberOnline(memberId)
            PRES-->>CEL: boolean
            alt 오프라인
                CEL->>FCM: sendToMember(memberId, title, body, deepLink)
                CEL->>MET: counter("notification.push.sent").increment()
            else 온라인
                Note right of CEL: PUSH 생략
            end
        end
    end
    deactivate CEL
```

### 클래스 아키텍처 + 디자인 패턴

```mermaid
classDiagram
    class EmailSender {
        <<interface>>
        +sendTemplateEmail(toEmail, templateKey, variables)
    }
    class LoggingEmailSender {
        +sendTemplateEmail(toEmail, templateKey, variables)
    }
    class SesEmailSender {
        +sendTemplateEmail(toEmail, templateKey, variables)
    }
    LoggingEmailSender ..|> EmailSender
    SesEmailSender ..|> EmailSender

    class NotificationDomainEventListener {
        <<@TransactionalEventListener MQ on>>
        +onGroupMemberJoined(event)
        +onGroupRequestSubmitted(event)
        +onGroupRequestReviewed(event)
        +onMemberRegistered(event)
    }
    class NotificationEventListener {
        <<@EventListener + @Async MQ off>>
        +onGroupMemberJoined(event)
        +onMemberRegistered(event)
    }
    class ChatNotificationEventListener {
        <<@EventListener + @Async 항상 활성>>
        +onChatMessageSent(event)
    }

    class NotificationOutboxService {
        +enqueue(payload)
        +markPublished(eventId)
        +markFailed(eventId, error)
        +findCandidates(limit)
    }
    class NotificationOutboxScanner {
        <<@Scheduled 30s>>
        +scan()
    }
    class NotificationOutboxJdbcRepository
    NotificationOutboxScanner --> NotificationOutboxService
    NotificationOutboxService --> NotificationOutboxJdbcRepository

    class NotificationDispatcher {
        +dispatch(payload)
    }
    class FcmCircuitBreaker {
        +allowRequest() bool
        +recordSuccess()
        +recordFailure()
    }
    class EmailCircuitBreaker {
        +allowRequest() bool
        +recordSuccess()
        +recordFailure()
    }
    class NotificationService {
        +createNotification(...)
        +getNotifications(memberId, page, size)
        +markAsRead(memberId, id)
        +getUnreadCount(memberId)
    }
    class FcmPushService {
        +sendToMember(memberId, title, body, deepLink)
        +sendToMembers(memberIds, title, body, deepLink)
    }
    class NotificationMessageQueueConsumer {
        +subscribe()
        +handleMessage(message)
    }

    NotificationDomainEventListener --> NotificationOutboxService
    NotificationEventListener --> NotificationService
    ChatNotificationEventListener --> NotificationService
    ChatNotificationEventListener --> FcmPushService
    NotificationOutboxScanner --> MessageQueueProducer
    NotificationMessageQueueConsumer --> NotificationDispatcher
    NotificationDispatcher --> FcmCircuitBreaker
    NotificationDispatcher --> EmailCircuitBreaker
    NotificationDispatcher --> NotificationService
    NotificationDispatcher --> FcmPushService
    NotificationDispatcher --> EmailSender
```

<br>

## **[3-2] 이벤트 Envelope 및 공통 규약**

### NotificationRequestedPayload (MQ 메시지 계약 — Redis Stream / Kafka 공통)

```json
{
  "eventId": "018f1f5a-...",
  "eventType": "GroupMemberJoined",
  "recipientId": 12345,
  "notificationType": "SYSTEM",
  "channels": ["WEB", "PUSH"],
  "templateKey": "group-joined",
  "templateVariables": {
    "groupId": 1,
    "groupName": "맛있는팀"
  },
  "deepLink": "/groups/1",
  "occurredAt": "2026-02-26T10:00:00Z",
  "producer": "notification-service",
  "version": 1
}
```

### MQ 메시지 헤더 (Redis Stream 전용)

> Kafka provider에서는 헤더 대신 Kafka Transaction + `DefaultErrorHandler` 재시도 카운트로 관리한다.

| 헤더 키 | 설명 |
|---|---|
| `event-id` | UUIDv7, 멱등 처리 기준 |
| `retry-count` | 재시도 횟수 (0부터 시작) |
| `first-received-at` | 최초 수신 시각 (ISO-8601) |

### eventId 규약

- 형식: UUIDv7 (RFC 9562, 타임스탬프 기반)
- 생성 주체: Producer (NotificationOutboxService)
- 재시도 시 불변: 동일 eventId로 재발행
- 참고: `비동기_아키텍처_테크_스펙.md` [3-4] 동일 규약

<br>

## **[3-3] 이벤트 리스너 구조 (실제 구현)**

설계 단계에는 `NotificationEventPublisher` 인터페이스 + 두 구현체(`OutboxNotificationEventPublisher` / `DirectNotificationEventPublisher`)를 계획했으나, 실제 구현은 **조건부 빈(Conditional Bean)으로 리스너를 직접 분리**하는 방식을 채택했다.

### 리스너 구성

| 클래스 | 활성 조건 | 어노테이션 | 발송 경로 |
|---|---|---|---|
| `NotificationDomainEventListener` | `tasteam.message-queue.enabled=true` | `@TransactionalEventListener(AFTER_COMMIT)` | → `NotificationOutboxService.enqueue()` → Outbox |
| `NotificationEventListener` | `tasteam.message-queue.enabled=false` | `@EventListener` + `@Async` | → `NotificationService.createNotification()` 직접 호출 |
| `ChatNotificationEventListener` | 항상 활성 (조건 없음) | `@EventListener` + `@Async` | → WEB 저장 + PUSH 발송 |

### 조건부 활성화

```yaml
tasteam:
  message-queue:
    enabled: true   # true: NotificationDomainEventListener (Outbox 경로)
                    # false: NotificationEventListener (직접 발송, WEB 전용)
```

### 트랜잭션 분리

`NotificationOutboxService.enqueue()`는 `@Transactional(REQUIRES_NEW)`로 실행하여 도메인 저장 트랜잭션과 분리한다.
Outbox 등록 실패가 도메인 저장 롤백을 유발하지 않는다.

### 도메인 이벤트 → 알림 변환 위치

| 도메인 이벤트 | 리스너 | 변환 로직 |
|---|---|---|
| `GroupMemberJoinedEvent` | `NotificationDomainEventListener` / `NotificationEventListener` | 그룹 가입 알림 생성 |
| `GroupRequestSubmittedEvent` | `NotificationDomainEventListener` | 그룹 신청 접수 알림 생성 |
| `GroupRequestReviewedEvent` | `NotificationDomainEventListener` | 승인/반려 결과 알림 생성 |
| `MemberRegisteredEvent` | `NotificationDomainEventListener` / `NotificationEventListener` | 환영 메일 + PUSH 발송 |
| `ChatMessageSentEvent` | `ChatNotificationEventListener` | WEB 저장 + 오프라인 PUSH |

<br>

## **[3-4] Notification Outbox 설계**

### `notification_outbox` 테이블

```sql
CREATE TABLE notification_outbox (
  id              BIGSERIAL     PRIMARY KEY,
  event_id        VARCHAR(64)   NOT NULL,
  event_type      VARCHAR(64)   NOT NULL,
  recipient_id    BIGINT        NOT NULL,
  payload         JSONB         NOT NULL,     -- NotificationRequestedPayload 전체
  status          VARCHAR(20)   NOT NULL DEFAULT 'PENDING',
                  -- CHECK: PENDING / PUBLISHED / FAILED
  retry_count     INTEGER       NOT NULL DEFAULT 0,
  next_retry_at   TIMESTAMPTZ   NULL,
  last_error      VARCHAR(1000) NULL,
  published_at    TIMESTAMPTZ   NULL,
  created_at      TIMESTAMPTZ   NOT NULL DEFAULT now(),
  updated_at      TIMESTAMPTZ   NOT NULL DEFAULT now(),
  UNIQUE (event_id)
);

CREATE INDEX idx_notification_outbox_poll
  ON notification_outbox (status, next_retry_at, id);
CREATE INDEX idx_notification_outbox_recipient
  ON notification_outbox (recipient_id, created_at DESC);
```

### 상태 전이

```
PENDING
  └─[발행 성공]→ PUBLISHED (published_at = now())
  └─[발행 실패]→ retry_count++, next_retry_at = 지수 백오프
                  └─[retry_count > 5]→ FAILED (알람)
```

### 재시도 지연 공식

```
next_retry_at = NOW() + LEAST(300s, 10s × 2^min(retry_count, 5))
```

- retry 1: 20s / retry 2: 40s / retry 3: 80s / retry 4: 160s / retry 5: 300s
- retry_count > 5: FAILED 전환

### Outbox 스캐너 (`NotificationOutboxScanner`)

- `@Scheduled(fixedDelay = 30_000)` (알림은 준실시간 특성상 30초 주기)
- 배치 100건
- 조건: `status IN ('PENDING', 'FAILED') AND (next_retry_at IS NULL OR next_retry_at <= NOW())`
- 발행 성공: `status = PUBLISHED`, `published_at = now()`
- `@ConditionalOnProperty("tasteam.message-queue.enabled=true")`

<br>

## **[3-5] MQ 파이프라인 (provider별)**

### Redis Stream (`MQ_PROVIDER=redis-stream`)

**스트림 구성**

| 스트림 | 용도 | max-len |
|---|---|---|
| `evt.notification.v1` | 알림 이벤트 메인 스트림 | 10,000 |
| `evt.notification.v1.dlq` | Consumer 처리 3회 실패 격리 | 10,000 |

- Consumer Group: `cg.notification.processor.v1`
- Consumer Name: `notification-worker-{인스턴스ID}`

**Consumer 처리 흐름**

```
Redis Stream 수신 (StreamOffset.lastConsumed)
  └→ NotificationMessageQueueConsumer.handleMessage()
       └→ NotificationDispatcher.dispatch(NotificationRequestedPayload)   [P4 멱등성]
  └→ 성공 → opsForStream().acknowledge() (ACK)
  └→ 실패 → retry-count 증가 → 3회 초과 시 evt.notification.v1.dlq 재전달 (수동 DLQ)
```

**재시도 / DLQ 전략 (NotificationMessageQueueConsumer 인-메모리 카운터)**

| retry-count | 대상 | 지연 |
|---|---|---|
| 1~3 | 동일 Consumer 재처리 (예외 re-throw → XAUTOCLAIM 재처리) | 5s / 30s / 5m |
| > 3 | `evt.notification.v1.dlq` 재전달 후 카운터 제거 | 즉시 |

---

### Kafka (`MQ_PROVIDER=kafka`)

**토픽 구성**

| 토픽 | 용도 |
|---|---|
| `evt.notification.dispatch.v1` | 알림 이벤트 메인 토픽 |
| `evt.notification.dispatch.v1.dlq` | DefaultErrorHandler 최종 실패 격리 (DLT) |

- Consumer Group: `cg.notification.processor.v1`
- EOS: `executeInTransaction` (P2) + `read_committed` (P3) + `MANUAL_IMMEDIATE` ack (P5)

**Consumer 처리 흐름**

```
Kafka 수신 (KafkaMessageQueueConsumer.AcknowledgingMessageListener)
  └→ NotificationMessageQueueConsumer.handleMessage() [Kafka 분기: 수동 retry/DLQ 스킵]
       └→ NotificationDispatcher.dispatch(NotificationRequestedPayload)   [P4 멱등성]
  └→ 성공 → ack.acknowledge()   [P5 MANUAL_IMMEDIATE]
  └→ 예외 → ack 미호출 → DefaultErrorHandler retry → 소진 시 DeadLetterPublishingRecoverer → DLT
```

**재시도 / DLT 전략 (DefaultErrorHandler + DeadLetterPublishingRecoverer)**

| 시도 횟수 | 대상 | 백오프 |
|---|---|---|
| 1~`maxAttempts` | Kafka가 자동 재처리 (`DefaultErrorHandler`) | `${KAFKA_CONSUMER_RETRY_BACKOFF_MILLIS:1000}ms` 고정 |
| > `maxAttempts` | `evt.notification.dispatch.v1.dlq` 자동 발행 (DLT) | 즉시 |

- `notification.consumer.dlq` 메트릭 카운터 기록 (`DeadLetterPublishingRecoverer` override)
- Non-retryable 예외 (`MessageQueueNonRetryableException`, `IllegalArgumentException`, `DeserializationException`) → 즉시 DLT

<br>

## **[3-6] Inbox 패턴 (Consumer 멱등성)**

### `consumed_notification_event` 테이블

```sql
CREATE TABLE consumed_notification_event (
  consumer_group  VARCHAR(64)   NOT NULL,
  event_id        VARCHAR(64)   NOT NULL,
  processed_at    TIMESTAMPTZ   NOT NULL DEFAULT now(),
  stream_key      VARCHAR(128)  NOT NULL,
  PRIMARY KEY (consumer_group, event_id)
);

CREATE INDEX idx_consumed_notification_processed_at
  ON consumed_notification_event (processed_at);
```

### 처리 규칙

- `(consumer_group, event_id)` INSERT 성공 → 로직 실행
- UNIQUE 충돌(중복) → ACK 후 skip (재처리 방지)

### 보관 정책

- 30일 보관 (`processed_at < NOW() - INTERVAL '30 days'`)
- 1일 1회 배치 정리

<br>

## **[3-7] 채널별 발송 설계**

### WEB (인앱)

- `NotificationService.createNotification()` → `notification` 테이블 INSERT
- 중복 알림: `event_id` 컬럼 UNIQUE 보호

```sql
-- notification 테이블에 event_id 컬럼 추가
ALTER TABLE notification ADD COLUMN event_id VARCHAR(64) UNIQUE;
```

### PUSH (FCM)

- `FcmPushService.sendToMember(memberId, title, body, deepLink)` 재사용
- Circuit Breaker: 연속 5회 실패 → 1분 OPEN (`FcmCircuitBreaker`)
- 영구 실패 토큰(`UNREGISTERED`) → `push_notification_target` 자동 삭제

### EMAIL

- 인터페이스: `EmailSender`
- 현재 구현체: `LoggingEmailSender` (콘솔 출력만, `@Component` — 조건 없음)
- 운영 구현체: 미구현 (인터페이스만 완성, 벤더 확정 후 추가 필요)
- 템플릿 엔진: Thymeleaf (`spring-boot-starter-thymeleaf`)
- Circuit Breaker: 연속 3회 실패 → 5분 OPEN (`EmailCircuitBreaker`)

#### EmailSender 인터페이스

```java
public interface EmailSender {
    void sendTemplateEmail(String toEmail, String templateKey,
                           Map<String, Object> variables);
}
```

### 벤더 교체 가이드

#### 현재 상태

`LoggingEmailSender`가 `@ConditionalOnProperty(matchIfMissing=true)`로 등록된 **유일한 구현체**입니다.
새 구현체를 추가해도 빈 충돌 없이 설정값만으로 전환할 수 있는 상태입니다.

```java
// 현재 코드 (변경 불필요)
@Component
@ConditionalOnProperty(
    prefix = "tasteam.email", name = "type",
    havingValue = "logging",
    matchIfMissing = true   // 설정 없으면 logging이 기본값
)
public class LoggingEmailSender implements EmailSender { ... }
```

#### 교체 절차 (3단계)

**Step 1** — 새 구현체 작성

```java
@Component
@ConditionalOnProperty(prefix = "tasteam.email", name = "type", havingValue = "xxx")
public class XxxEmailSender implements EmailSender {

    @Override
    public void sendTemplateEmail(String toEmail, String templateKey,
                                  Map<String, Object> variables) {
        // 벤더 SDK 호출
    }
}
```

**Step 2** — `build.gradle`에 SDK 의존성 추가

```groovy
// 예: AWS SES v2
implementation 'software.amazon.awssdk:ses:2.x.x'
```

**Step 3** — `application.yml` 설정

```yaml
tasteam:
  email:
    type: xxx   # ses(기본) → 교체 벤더 식별자
```

#### 핵심 원칙

비즈니스 코드(`NotificationDispatcher`, `GroupAuthService`)는 `EmailSender` 인터페이스에만 의존하므로 **수정이 불필요**합니다.
설정값과 새 구현체 클래스만 추가하면 교체가 완료됩니다.

<br>

## **[3-8] 이메일 템플릿 설계**

### 공통 레이아웃 구조

```
templates/email/
  ├── _layout.html                    -- 공통 헤더/푸터 (로고, 앱 링크, 수신거부)
  ├── _fragments.html                 -- 재사용 UI 조각 (버튼, 푸터 등)
  ├── member-welcome.html             -- 회원 가입 환영 메일
  ├── group-join-verification.html    -- 그룹 참여 인증
  ├── group-request-approved.html     -- 그룹 신청 승인
  └── group-request-rejected.html     -- 그룹 신청 반려
```

> `security-alert.html`, `system-notice.html`은 설계에는 포함됐으나 미구현 상태.

### 템플릿별 변수 및 트리거

#### `group-request-approved.html`

- **트리거:** `GroupRequestReviewedEvent` (result=APPROVED)
- **제목:** `[Tasteam] 그룹 가입 신청이 승인되었습니다`

| 변수명 | 타입 | 설명 |
|---|---|---|
| `recipientName` | string | 수신자 이름 |
| `groupName` | string | 가입 승인된 그룹명 |
| `groupId` | number | 그룹 ID (CTA 딥링크용) |
| `approvedAt` | string | 승인 시각 (yyyy.MM.dd HH:mm) |

#### `group-request-rejected.html`

- **트리거:** `GroupRequestReviewedEvent` (result=REJECTED)
- **제목:** `[Tasteam] 그룹 가입 신청 결과 안내`

| 변수명 | 타입 | 설명 |
|---|---|---|
| `recipientName` | string | 수신자 이름 |
| `groupName` | string | 신청한 그룹명 |
| `reason` | string | 반려 사유 (nullable, 없으면 기본 문구) |
| `rejectedAt` | string | 반려 시각 |

#### `security-alert.html`

- **트리거:** 보안 이벤트 (비밀번호 변경, 새 기기 로그인 등)
- **제목:** `[Tasteam] 보안 활동이 감지되었습니다`

| 변수명 | 타입 | 설명 |
|---|---|---|
| `recipientName` | string | 수신자 이름 |
| `activityType` | string | 보안 이벤트 유형 (e.g. "새 기기 로그인") |
| `occurredAt` | string | 발생 시각 |
| `deviceInfo` | string | 기기/IP 정보 (마스킹 적용) |
| `actionUrl` | string | 본인 아님 시 계정 보호 URL |

#### `system-notice.html`

- **트리거:** 관리자 공지 발송
- **제목:** `[Tasteam] 공지사항 - {noticeTitle}`

| 변수명 | 타입 | 설명 |
|---|---|---|
| `noticeTitle` | string | 공지 제목 |
| `noticeContent` | string | 공지 본문 (HTML 허용 범위 제한) |
| `publishedAt` | string | 공지 시각 |

### 공통 레이아웃 (`layout.html`) 포함 요소

- 헤더: Tasteam 로고 + 앱 링크
- 푸터: 발신 주소(`no-reply@tasteam.com`), 수신거부 링크, 개인정보처리방침 링크
- PII: 이메일 본문에 실제 검색어·리뷰 내용·주소 미포함

<br>

## **[3-9] 데이터베이스 스키마 전체**

- ERD Cloud: [https://www.erdcloud.com/d/TXZ3CApePpKwEyacT](https://www.erdcloud.com/d/TXZ3CApePpKwEyacT)
- ERD 테이블 정의서: [ERD 테이블 정의서]([ERD]-테이블-정의서)

### 테이블 요약

| 테이블 | 상태 | 설명 |
|---|---|---|
| `notification` | 기존 + event_id 컬럼 추가 | 인앱 알림 (WEB 채널) |
| `member_notification_preference` | 기존 유지 | 채널×알림유형 수신 설정 |
| `push_notification_target` | 기존 유지 | FCM 토큰 등록 |
| `notification_outbox` | **신규** | 발행 보장용 Outbox |
| `consumed_notification_event` | **신규** | Consumer 멱등성 보장 Inbox |

### `notification` (기존 + 변경)

| 컬럼 | 타입 | Nullable | 제약 | 설명 |
|---|---|---|---|---|
| `id` | BIGINT | N | PK, SEQUENCE | 알림 식별자 |
| `member_id` | BIGINT | N | NOT NULL | 수신자 ID |
| `notification_type` | VARCHAR(20) | N | CHECK(CHAT/SYSTEM/NOTICE) | 알림 타입 |
| `title` | VARCHAR(120) | N | | 제목 |
| `body` | VARCHAR(500) | N | | 본문 |
| `deep_link` | VARCHAR(500) | Y | | 딥링크 |
| `event_id` | VARCHAR(64) | Y | **UNIQUE** (신규 추가) | 멱등 보호용 이벤트 ID |
| `read_at` | TIMESTAMPTZ | Y | | 읽음 시각 |
| `created_at` | TIMESTAMPTZ | N | DEFAULT now() | 생성 시각 |

**인덱스:**
- `notification(member_id, id DESC)` — 목록 조회
- `notification(member_id, read_at, id)` — 미읽음 집계/전체 읽음

### `member_notification_preference` (기존 유지)

| 컬럼 | 타입 | Nullable | 제약 | 설명 |
|---|---|---|---|---|
| `id` | BIGINT | N | PK, SEQUENCE | 식별자 |
| `member_id` | BIGINT | N | NOT NULL | 회원 ID |
| `channel` | VARCHAR(20) | N | CHECK(PUSH/EMAIL/SMS/WEB) | 채널 |
| `notification_type` | VARCHAR(20) | N | CHECK(CHAT/SYSTEM/NOTICE) | 알림 타입 |
| `is_enabled` | BOOLEAN | N | | 수신 여부 |
| `created_at` | TIMESTAMPTZ | N | DEFAULT now() | 생성 시각 |
| `updated_at` | TIMESTAMPTZ | N | DEFAULT now() | 수정 시각 |

**인덱스:** `UNIQUE(member_id, channel, notification_type)`

### `push_notification_target` (기존 유지)

| 컬럼 | 타입 | Nullable | 제약 | 설명 |
|---|---|---|---|---|
| `id` | BIGINT | N | PK, SEQUENCE | 식별자 |
| `member_id` | BIGINT | N | NOT NULL | 회원 ID |
| `fcm_token` | VARCHAR(255) | N | UNIQUE | FCM 토큰 |
| `created_at` | TIMESTAMPTZ | N | DEFAULT now() | 등록 시각 |

### `notification_outbox` (신규) — [3-4] 참조

### `consumed_notification_event` (신규) — [3-6] 참조

<br>

## **[3-10] API 명세 (API Specifications)**

- 인증: `Authorization: Bearer {accessToken}`
- API Prefix: `/api/v1`

### 기존 API (유지)

| Method | Endpoint | 기능 |
|---|---|---|
| GET | `/api/v1/members/me/notifications` | 알림 목록 (커서 페이징) |
| PATCH | `/api/v1/members/me/notifications/{id}` | 개별 읽음 처리 |
| PATCH | `/api/v1/members/me/notifications` | 전체 읽음 처리 |
| GET | `/api/v1/members/me/notifications/unread` | 미읽음 개수 조회 |
| GET | `/api/v1/members/me/notification-preferences` | 선호도 조회 |
| PATCH | `/api/v1/members/me/notification-preferences` | 선호도 변경 |
| POST | `/api/v1/members/me/push-notification-targets` | FCM 토큰 등록 |

### 신규 Admin API

| Method | Endpoint | 기능 |
|---|---|---|
| GET | `/api/v1/admin/notifications/outbox/summary` | Outbox 상태 요약 (PENDING/FAILED 건수) |
| POST | `/api/v1/admin/notifications/outbox/replay` | FAILED 레코드 수동 재처리 |
| GET | `/api/v1/admin/notifications/dlq/summary` | DLQ 현황 |

<br>

---

### **알림 목록 조회**

- **API 명세:**
  - `GET /api/v1/members/me/notifications`
  - API 문서 링크: [API 명세서(3-47)]([BE-‐-API]-API-명세서#user-content-api-47)
- **권한:** `USER`
- **구현 상세:**
  - **요청**
    - **Query Params(선택):** `cursor`, `size`(기본 20, 최대 100)
  - **응답**
    - status: `200`
    - body 스키마(요약)
      - `data[]`: array
        - `id`: number
        - `notificationType`: string (`CHAT` | `SYSTEM` | `NOTICE`)
        - `title`: string
        - `body`: string
        - `deepLink`: string | null
        - `createdAt`: string (ISO-8601)
        - `readAt`: string | null (ISO-8601)
    - 예시(JSON)
      ```json
      {
        "data": [
          {
            "id": 101,
            "notificationType": "SYSTEM",
            "title": "그룹 가입 신청이 승인되었습니다",
            "body": "맛있는팀에 성공적으로 가입되었습니다.",
            "deepLink": "/groups/1",
            "createdAt": "2026-02-26T10:15:30Z",
            "readAt": null
          }
        ]
      }
      ```
  - **처리 로직:**
    1. 인증/인가: access token 검증
    2. `notification`에서 `member_id=me` 커서 페이징 (`id DESC`)
    3. 응답 매핑
- **트랜잭션 관리:** 없음 (읽기)
- **비고(성능):** 인덱스 `notification(member_id, id DESC)`
- **에러 코드:** `AUTHENTICATION_REQUIRED`(401), `ACCESS_DENIED`(403), `TOO_MANY_REQUESTS`(429), `INTERNAL_SERVER_ERROR`(500)

<br>

### **개별 알림 읽음**

- **API 명세:**
  - `PATCH /api/v1/members/me/notifications/{id}`
  - API 문서 링크: [API 명세서(3-48)]([BE-‐-API]-API-명세서#user-content-api-48)
- **권한:** `USER`
- **구현 상세:**
  - **요청**
    - **Path Params:** `id: number`
    - **Request Body:** `readAt: string(ISO-8601)`
  - **응답**
    - status: `204`
  - **처리 로직:**
    1. 인증/인가
    2. 조건부 업데이트 (멱등)
       ```sql
       UPDATE notification
       SET read_at = :readAt
       WHERE id = :id AND member_id = :memberId AND read_at IS NULL
       ```
       - rowCount=1: 204 (성공)
       - rowCount=0: 이미 읽음(204, 멱등) 또는 존재하지 않음(404)
- **트랜잭션 관리:** update 단일 트랜잭션
- **동시성/멱등성:** `read_at IS NULL` 조건부 update로 최초 1회만 처리
- **에러 코드:** `INVALID_REQUEST`(400), `AUTHENTICATION_REQUIRED`(401), `ACCESS_DENIED`(403), `TOO_MANY_REQUESTS`(429), `INTERNAL_SERVER_ERROR`(500)

<br>

### **전체 알림 읽음**

- **API 명세:**
  - `PATCH /api/v1/members/me/notifications`
  - API 문서 링크: [API 명세서(3-49)]([BE-‐-API]-API-명세서#user-content-api-49)
- **권한:** `USER`
- **구현 상세:**
  - **요청**
    - **Request Body:** `readAt: string(ISO-8601)`
  - **응답**
    - status: `204`
  - **처리 로직:**
    1. 인증/인가
    2. `notification`에서 `member_id=me AND read_at IS NULL` 대상 bulk update
- **트랜잭션 관리:** bulk update 단일 트랜잭션
- **동시성/멱등성:** 중복 요청 204(멱등)
- **비고(성능):** 인덱스 `notification(member_id, read_at, id)`
- **에러 코드:** `INVALID_REQUEST`(400), `AUTHENTICATION_REQUIRED`(401), `ACCESS_DENIED`(403), `TOO_MANY_REQUESTS`(429), `INTERNAL_SERVER_ERROR`(500)

<br>

### **읽지 않은 알림 개수 조회**

- **API 명세:**
  - `GET /api/v1/members/me/notifications/unread`
  - API 문서 링크: [API 명세서(3-50)]([BE-‐-API]-API-명세서#user-content-api-50)
- **권한:** `USER`
- **구현 상세:**
  - **응답:** `{ count: number }`
  - **처리 로직:** `notification`에서 `member_id=me AND read_at IS NULL` count
- **에러 코드:** `AUTHENTICATION_REQUIRED`(401), `ACCESS_DENIED`(403), `TOO_MANY_REQUESTS`(429), `INTERNAL_SERVER_ERROR`(500)

<br>

### **알림 선호도 목록 조회**

- **API 명세:**
  - `GET /api/v1/members/me/notification-preferences`
  - API 문서 링크: [API 명세서(3-51)]([BE-‐-API]-API-명세서#user-content-api-51)
- **권한:** `USER`
- **구현 상세:**
  - **응답:** `data[]` — `{ channel, notificationType, isEnabled }`
  - **처리 로직:** 저장된 row 조회, 누락 조합은 [2-4] 기본값 적용하여 응답에 포함
- **에러 코드:** `AUTHENTICATION_REQUIRED`(401), `ACCESS_DENIED`(403), `TOO_MANY_REQUESTS`(429), `INTERNAL_SERVER_ERROR`(500)

<br>

### **알림 선호도 목록 수정**

- **API 명세:**
  - `PATCH /api/v1/members/me/notification-preferences`
  - API 문서 링크: [API 명세서(3-52)]([BE-‐-API]-API-명세서#user-content-api-52)
- **권한:** `USER`
- **구현 상세:**
  - **요청 Body:** `notificationPreferences: [{channel, notificationType, isEnabled}]`
  - **응답:** 204
  - **처리 로직:** `(member_id, channel, notification_type)` 기준 upsert
- **트랜잭션 관리:** 다수 row upsert 단일 트랜잭션
- **정합성:** `UNIQUE(member_id, channel, notification_type)`
- **에러 코드:** `INVALID_REQUEST`(400), `AUTHENTICATION_REQUIRED`(401), `ACCESS_DENIED`(403), `TOO_MANY_REQUESTS`(429), `INTERNAL_SERVER_ERROR`(500)

<br>

### **푸시 알림 대상 등록(FCM 토큰)**

- **API 명세:**
  - `POST /api/v1/members/me/push-notification-targets`
  - API 문서 링크: [API 명세서(3-53)]([BE-‐-API]-API-명세서#user-content-api-53)
- **권한:** `USER`
- **구현 상세:**
  - **요청 Body:** `fcmToken: string`
  - **응답:** 204
  - **처리 로직:** 동일 토큰 재등록 멱등 처리 (UNIQUE 제약 기반)
- **에러 코드:** `INVALID_REQUEST`(400), `AUTHENTICATION_REQUIRED`(401), `ACCESS_DENIED`(403), `TOO_MANY_REQUESTS`(429), `INTERNAL_SERVER_ERROR`(500)

<br>

## **[3-11] 도메인 에러 코드**

| code | status | 의미(요약) | retryable | 비고 |
|---|---:|---|---|---|
| `INVALID_REQUEST` | 400 | validation 실패 | no | `errors[]` 포함 |
| `AUTHENTICATION_REQUIRED` | 401 | 인증 필요(토큰 누락/만료) | no | |
| `ACCESS_DENIED` | 403 | 접근 권한 없음 | no | |
| `TOO_MANY_REQUESTS` | 429 | 요청 제한 초과 | yes | backoff/retry 필요 |
| `INTERNAL_SERVER_ERROR` | 500 | 서버 오류 | yes | 관측/알람 |

<br>

## **[3-12] 기술 스택 (Technology Stack)**

- **Backend:** Spring Boot 3.5.9, Java 21
- **Database:** PostgreSQL (notification, outbox, inbox 테이블)
- **Cache/MQ:** Redis Stream (`evt.notification.v1`, `.dlq`) 또는 Kafka (`evt.notification.dispatch.v1`, `.dlq`) — `MQ_PROVIDER` 환경변수로 선택
- **Push:** FCM (iOS는 APNs 경유, `FcmPushService` 재사용)
- **Email:** `EmailSender` 인터페이스 + Thymeleaf 템플릿 (`spring-boot-starter-thymeleaf`, SMTP 벤더 TBD)
- **SMS:** 미구현 (벤더 TBD)
- **MQ 인프라 재사용:** `KafkaMessageQueueProducer` / `KafkaMessageQueueConsumer` (Kafka EOS) 또는 `RedisStreamMessageQueueProducer` / `RedisStreamMessageQueueConsumer` — 인터페이스 추상화로 provider 무관

<br>

---

# **[4] 이외 고려사항들 (Other Considerations)**

## **[4-1] 고려사항 체크리스트**

- **성능**
  - 알림 목록 API: 커서 페이징 필수 (`id DESC`), 인덱스 `notification(member_id, id DESC)`
  - 미읽음 개수: 인덱스 `notification(member_id, read_at, id)`
  - Outbox 폴링: 인덱스 `idx_notification_outbox_poll(status, next_retry_at, id)`

- **데이터 정합성**
  - `notification.event_id UNIQUE`: Consumer 중복 발송 방지
  - `consumed_notification_event` UNIQUE: Consumer 중복 처리 방지
  - 개별/전체 읽음: `read_at IS NULL` 조건부 update로 멱등 보장

- **보안/PII**
  - `templateVariables` 내 실제 검색어·리뷰 내용·주소 미포함
  - 이메일 본문 로그 마스킹 (수신 이메일 주소 포함)
  - FCM 토큰 로그 마스킹
  - deepLink: 내부 라우팅 경로만 허용 (`/` 시작, 외부 URL 불허)

- **운영/관측**
  - 로그 키: `requestId/traceId`, `memberId`, `eventId`, `notificationType`, `channel`
  - 핵심 메트릭: [4-2] 모니터링 참조

- **릴리즈/마이그레이션**
  - Step 1: `notification.event_id UNIQUE` 컬럼 추가 마이그레이션
  - Step 2: `notification_outbox`, `consumed_notification_event` 테이블 생성
  - Step 3: `NotificationDomainEventListener` 배포 (`@Async @EventListener` 제거)
  - 롤백: `tasteam.message-queue.enabled=false` → `DirectNotificationEventPublisher` 직접 호출 모드로 강등

<br>

## **[4-2] 모니터링 및 운영**

### 핵심 지표

| 지표 | 설명 |
|---|---|
| `notification.outbox.pending` | Outbox PENDING 건수 |
| `notification.outbox.failed` | Outbox FAILED 건수 |
| `notification.stream.lag` | Redis Stream Consumer lag |
| `notification.push.success_rate` | FCM 발송 성공률 |
| `notification.email.success_rate` | 이메일 발송 성공률 (구현 후) |
| `notification.dlq.backlog` | DLQ 누적 건수 |

### 알람 기준

| 알람 | 조건 | 단계 |
|---|---|---|
| Outbox FAILED 급증 | ≥ 50건 / 5분 | Warning |
| Consumer lag | ≥ 500 메시지 (5분 지속) | Warning |
| DLQ 적재 | ≥ 10 msg/min | Warning |
| DLQ 적재 | ≥ 50 msg/min | Critical |
| FCM Circuit OPEN | OPEN 상태 발생 | Warning |

<br>

## **[4-3] 리스크 및 대응 (Risks & Mitigations)**

- **Outbox 등록 실패:** `REQUIRES_NEW` 트랜잭션으로 분리되어 있으므로 도메인 저장 성공 후 Outbox 등록 실패 시 알림 유실 가능. → `DirectNotificationEventPublisher` fallback 또는 스캐너 재시도로 보완.
- **Redis Stream 장애:** Outbox 스캐너가 주기적으로 폴링하므로 Redis 복구 후 자동 재발행. → Outbox FAILED 건 알람으로 감지.
- **Consumer lag 누적:** 인스턴스 수 증가 또는 fixedDelay 조정으로 처리량 조절. → `notification.stream.lag` 메트릭 모니터링.
- **FCM 토큰 무효 누적:** `FcmPushService` 영구 실패 토큰 자동 삭제 로직으로 위생 유지.

<br>

---

# **[5] 테스트 (Testing)**

| 테스트 대상 | 검증 내용 |
|---|---|
| Outbox 등록 | 도메인 이벤트 발생 후 `notification_outbox` PENDING 레코드 생성 확인 |
| Outbox REQUIRES_NEW 분리 | Outbox 등록 실패 시 도메인 저장 롤백 없음 확인 |
| Redis Stream 발행 | Outbox 스캐너 → Redis Stream 메시지 발행 확인 |
| Consumer 중복 처리 | 동일 `event_id` 재처리 시 skip (`consumed_notification_event` UNIQUE 충돌) |
| Consumer 3회 실패 (Redis) | `evt.notification.v1.dlq` 재전달 확인 |
| Kafka EOS — DLT 발행 | `DefaultErrorHandler` maxAttempts 소진 시 `evt.notification.dispatch.v1.dlq` 자동 발행 확인 |
| Kafka EOS — 이중처리 방지 | `MQ_PROVIDER=kafka` 시 `NotificationMessageQueueConsumer` 수동 retry/DLQ 경로 미진입 확인 |
| FCM Circuit Breaker | 5회 연속 실패 → OPEN 전환, 1분 후 CLOSED 복구 |
| 선호도 필터링 | PUSH disabled 시 WEB만 생성 확인 |
| 이메일 템플릿 렌더링 | Thymeleaf 변수 주입 정상 동작 / 누락 필드 예외 처리 |
| 알림 목록 조회 | `member_id` 필터 + 커서 페이징 + 정렬(최신순) |
| 개별 읽음 멱등 | 이미 읽음 → 204 (중복 처리 무해) |

<br>

---

# **[6] 미구현 항목 추적 (Unimplemented Design Items)**

설계 문서에는 존재하나 아직 구현되지 않은 항목을 기록한다.
구현 완료 시 해당 항목을 삭제하고 변경이력에 반영한다.

---

## **[6-1] SMS 채널 미구현**

- 채널 정의만 존재 (`NotificationChannel.SMS`), 발송 로직 없음
- 벤더(NCP SENS / Twilio) 미확정

---

## **[6-2] 이메일 운영 구현체 미추가**

- `LoggingEmailSender` 외에 운영용 구현체(`SesEmailSender` 등) 미작성
- **주의**: 현재 `LoggingEmailSender`에 `@ConditionalOnProperty`가 없어, 운영 구현체 추가 시 빈 충돌 방지를 위해 조건 어노테이션 추가 필요
- 구현 가이드: `@ConditionalOnProperty(prefix="tasteam.email", name="type", havingValue="logging", matchIfMissing=true)` 추가 후 신규 구현체 작성

---

## **[6-3] 이메일 템플릿 일부 미작성**

설계에 포함됐으나 아직 구현되지 않은 템플릿:
- `security-alert.html` — 보안 경고 이메일
- `system-notice.html` — 시스템 공지 이메일

---

# **[7] 용어 정의 (Glossary)**

- **Notification(알림):** 사용자에게 노출되는 이벤트 메시지 (제목/본문/딥링크).
- **readAt(읽음 시각):** 알림을 읽었음을 나타내는 시각. `null`이면 미읽음.
- **NotificationRequestedPayload:** MQ(Redis Stream / Kafka)에 발행되는 알림 이벤트 메시지 계약. provider 무관 공통 구조.
- **NotificationEventPublisher:** 알림 이벤트를 Outbox 또는 Dispatcher로 발행하는 추상화 인터페이스.
- **NotificationOutbox:** 알림 이벤트 발행 보장을 위한 Transactional Outbox 테이블.
- **NotificationOutboxScanner:** Outbox PENDING/FAILED 레코드를 주기적으로 폴링하여 MQ(Redis Stream 또는 Kafka)에 발행하는 스케줄러.
- **NotificationDispatcher:** MQ Consumer에서 수신한 이벤트를 채널별로 분기 발송하는 컴포넌트.
- **consumed_notification_event (Inbox):** Consumer 중복 처리 방지를 위한 처리 이력 테이블. provider 무관 P4 멱등성 보장.
- **DLQ (Dead Letter Queue):** Redis Stream provider: 3회 실패 후 `evt.notification.v1.dlq`에 수동 발행. Kafka provider: `DefaultErrorHandler` 소진 후 `evt.notification.dispatch.v1.dlq`에 자동 발행(DLT).
- **Circuit Breaker:** 외부 채널(FCM/Email) 연속 실패 시 일시적으로 발송을 차단하는 패턴.
- **eventId:** UUIDv7 형식의 이벤트 고유 식별자. 재시도 시 불변.
- **deepLink:** 앱 내 특정 화면으로 이동시키는 내부 라우팅 경로.

<br>

---

# **[8] 변경이력**

| 버전 | 일자 | 작성자 | 변경 내역 |
|---|---|---|---|
| v1.0 | 2026.01.13 | Tasteam BE | 알림(Notification) 테크스펙 초안 작성 |
| v1.1 | 2026.01.13 | Tasteam BE | 알림 종류/채널 요약, 설정 정책/전송 흐름, 실패 저장 설계 보강 |
| v1.2 | 2026.01.13 | Tasteam BE | 3rd party 벤더 권장안/재시도 기본값/선호도 PUT 의미(명세 이슈) 보강 |
| v1.3 | 2026.01.13 | Tasteam BE | 품질/운영 및 마이그레이션/결정 기록 보강 |
| v1.4 | 2026.01.13 | Tasteam BE | `notification_delivery/outbox` 확장 설계 초안 추가 |
| v1.5 | 2026.01.15 | Tasteam BE | 템플릿([1]~[8]) 구조 정렬 + API 명세서 링크/경로 반영 + 리뷰 작성 알림 카탈로그 추가 |
| v2.0 | 2026.02.26 | Tasteam BE | `@Async @EventListener` 방식 → Redis Stream + Outbox 기반 아키텍처로 전면 전환. `NotificationEventPublisher`, `notification_outbox`, `consumed_notification_event`, DLQ 스트림, 이메일 템플릿 설계 추가. 미구현 항목 추적([6]) 신설. |
| v2.2 | 2026.03.13 | Tasteam BE | Kafka EOS 전환 전면 반영. [1-2] 신규 방식에 Kafka 병기. [1-3] Exactly-once Non-goal 항목을 provider별 분기 설명으로 수정. [3-1] MQ 시퀀스 participant 브로커 추상화 표기. [3-2] 메시지 계약/헤더 공통·Redis 전용 구분. [3-5] "Redis Stream 파이프라인" → "MQ 파이프라인(provider별)" — Kafka 재시도/DLT 전략 신규 추가. [5] Kafka EOS 테스트 케이스 2개 추가. [7] 용어 정의 provider-neutral 표기로 통일. [운영] 인프라 및 MQ 재사용 항목에 Kafka 구현체 명시. |
| v2.1 | 2026.02.28 | Tasteam BE | 실제 구현 반영(as-built). [2-1] EMAIL SES 완전 구현으로 업데이트. [2-3] 이벤트 카탈로그 정정(MemberRegistered 추가, 미구현 이벤트 제거). [3-1] 시퀀스 다이어그램(MQ on/off, 채팅 전용), 클래스 다이어그램 4개 추가. [3-3] Publisher 인터페이스 → 조건부 리스너 2종 구조로 수정. [3-7] SmtpEmailSender → SesEmailSender. [3-8] 실제 템플릿 파일 목록으로 수정. [6] 구현 완료 항목 제거(채팅 알림, event_id 마이그레이션, GroupRequestSubmitted, 이메일 발송). |
