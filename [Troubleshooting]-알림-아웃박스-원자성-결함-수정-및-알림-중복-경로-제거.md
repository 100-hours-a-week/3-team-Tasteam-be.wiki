| 항목 | 내용 |
|---|---|
| 문서 제목 | 알림 아웃박스 원자성 결함 수정 및 알림 중복 경로 제거 |
| 문서 식별자 | AP-011-01 |
| 문서 목적 | 알림 중복 생성과 outbox 원자성 결함을 함께 정리하고, 현재 알림 파이프라인의 보장 수준을 명확히 남긴다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.15 |
| 최종 수정일 | 2026.03.16 |
| 문서 버전 | v1.0 |

<br />

---

<br />

# 알림 아웃박스 원자성 결함 수정 및 알림 중복 경로 제거

## 1. 배경

### 1.1 알림 중복

`GroupMemberJoinedEvent` 1건에 대해 두 개의 경로가 동시에 살아 있었다.

```text
경로 A: NotificationDomainEventListener
  -> notification_outbox
  -> NOTIFICATION_REQUESTED
  -> NotificationDispatcher

경로 B: GroupMemberJoinedMessageQueuePublisher
  -> GROUP_MEMBER_JOINED
  -> NotificationMessageQueueConsumerRegistrar
  -> NotificationService.createNotification()
```

MQ 활성 환경에서는 그룹 가입 1건에 알림이 2건 생성될 수 있었다.

### 1.2 계층 역전

`infra/messagequeue/NotificationMessageQueueConsumerRegistrar`가
도메인 서비스 `NotificationService`를 직접 호출하고 있었다.
인프라 계층이 도메인 계층을 직접 잡는 구조라 이후 모듈 분리 시 결합도가 높아진다.

### 1.3 원자성 결함

기존 조합은 `AFTER_COMMIT + REQUIRES_NEW`였다.

```text
도메인 TX commit
  -> AFTER_COMMIT 실행
  -> REQUIRES_NEW 시작
  -> notification_outbox insert
```

도메인 row는 이미 commit 됐는데 outbox row는 아직 없을 수 있었다.
프로세스 종료나 insert 실패가 이 구간에 들어오면 알림은 유실된다.

## 2. 원인

### 2.1 기존 타임라인

```text
1. @Transactional 시작
2. group_member insert
3. GroupMemberJoinedEvent publish
4. 도메인 TX commit
5. AFTER_COMMIT phase
6. NotificationDomainEventListener 실행
7. outboxService.enqueue()
8. REQUIRES_NEW 시작
9. notification_outbox insert
10. 별도 TX commit
```

4번과 9번 사이가 빈 구간이었다.

### 2.2 바꿔야 하는 지점

- outbox row는 도메인 변경과 같은 트랜잭션에서 저장돼야 한다.
- outbox enqueue는 트랜잭션 바깥 호출을 허용하면 안 된다.
- 중복 알림 경로는 하나만 남겨야 한다.

## 3. 조치

### 3.1 중복 경로 제거

| 파일 | 조치 |
|---|---|
| `infra/messagequeue/NotificationMessageQueueConsumerRegistrar.java` | 삭제 |
| `infra/messagequeue/NotificationMessageQueueConsumerRegistrarTest.java` | 삭제 |

`NotificationDomainEventListener -> notification_outbox` 경로만 남겼다.

### 3.2 producer 위치 정리

| 기존 | 변경 후 |
|---|---|
| `infra/messagequeue/GroupMemberJoinedMessageQueuePublisher.java` | `domain/group/event/GroupMemberJoinedMqPublisher.java` |
| `infra/messagequeue/GroupMemberJoinedMessagePayload.java` | `domain/group/event/GroupMemberJoinedMessagePayload.java` |
| `infra/messagequeue/GroupMemberJoinedMessageQueuePublisherTest.java` | `domain/group/event/GroupMemberJoinedMqPublisherTest.java` |

### 3.3 원자성 수정

`NotificationDomainEventListener`는 `AFTER_COMMIT`에서 `BEFORE_COMMIT`으로 옮겼다.

```java
// Before
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT, fallbackExecution = true)

// After
@TransactionalEventListener(phase = TransactionPhase.BEFORE_COMMIT)
```

`NotificationOutboxService.enqueue()`도 `REQUIRES_NEW`에서 `MANDATORY`로 바꿨다.

```java
// Before
@Transactional(propagation = Propagation.REQUIRES_NEW)

// After
@Transactional(propagation = Propagation.MANDATORY)
```

효과:

- outbox insert가 기존 도메인 TX에 참여한다.
- TX 없이 enqueue를 호출하면 즉시 실패한다.
- 예외를 삼키지 않고 rollback으로 올릴 수 있다.

### 3.4 로그 명칭 정리

`KafkaMessageQueueProducer`의 `"Kafka EOS publish"` 로그를 `"Kafka publish"`로 바꿨다.
현재 구조는 DB와 MQ를 하나의 전역 트랜잭션으로 묶지 않기 때문에 엄밀한 EOS라고 부를 수 없다.

## 4. 현재 보장 수준

### 4.1 트랜잭션 관점

```text
1. 도메인 상태 변경
2. BEFORE_COMMIT 리스너 실행
3. notification_outbox insert
4. group_member + notification_outbox 동시 commit
```

이제 도메인 row와 outbox row는 함께 commit / rollback 된다.

### 4.2 전달 관점

| 계층 | 구현 | 의미 |
|---|---|---|
| 도메인 변경 + outbox | `BEFORE_COMMIT` + `MANDATORY` | 같은 TX에서 저장 |
| 발행 | outbox scanner + retry | at-least-once |
| producer 중복 억제 | Kafka idempotency | producer 재시도 중복 방지 |
| consumer 중복 억제 | `tryInsert()` + `ON CONFLICT DO NOTHING` | 동일 `event_id` 재처리 방지 |

정리:

```text
at-least-once 발행 + consumer-side idempotency = effectively-once
```

## 5. 파이프라인 흐름

```text
[도메인 서비스 TX]
1. group_member insert
2. GroupMemberJoinedEvent publish
3. BEFORE_COMMIT 리스너 실행
4. notification_outbox insert
5. TX commit

[스캐너]
6. NotificationOutboxScanner.scan()
7. PENDING / FAILED 조회
8. evt.notification.v1 발행
9. 성공 -> markPublished / 실패 -> markFailed

[컨슈머]
10. NotificationMessageQueueConsumer.handleMessage()
11. NotificationDispatcher.dispatch()
12. consumer-side idempotency 확인
13. WEB / PUSH / EMAIL 분기
```

MQ 비활성 환경에서는 `NotificationEventListener`가 직접 알림을 생성하는 fallback 경로를 유지한다.

## 6. 테스트와 검증

### 6.1 테스트

| 테스트 파일 | 케이스 수 | 검증 포인트 |
|---|---|---|
| `NotificationDomainEventListenerTest` | 11 | 4개 이벤트 payload / channel / templateKey |
| `ChatNotificationEventListenerTest` | 15 | SYSTEM 필터, WEB / PUSH 분기, 메시지 프리뷰 |
| `AdminBroadcastNotificationEventListenerTest` | 8 | 채널별 분기, templateKey 처리, 실패 격리 |

### 6.2 확인 포인트

- rollback 시 `notification_outbox` row도 함께 rollback 되는가
- commit 직후 프로세스 종료 시 business row만 남는 경우가 사라졌는가
- 동일 `event_id` 재처리 시 consumer idempotency가 유지되는가

## 7. 잔여 과제

| 과제 | 우선순위 | 메모 |
|---|---|---|
| Chat / Admin 알림 경로도 outbox 단일화 | 중 | 알림 파이프라인 완전 단일화 |
| `notification_delivery` 도입 | 중 | 채널별 실패 추적 정교화 |
| Redis Stream pending reclaim 영속화 | 중 | MQ retry / reclaim 문서와 연계 |
| CDC / Debezium relay | 보류 | 현재는 polling outbox 유지 |

## 8. 연관 문서

- [트랜잭셔널 아웃박스 원자성 개선]([BE]-트랜잭셔널-아웃박스-원자성-개선)
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 9. 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.03.16 | Devon.woo - BE | BE 원본 트러블슈팅 문서를 통합 Wiki로 이전하고 보장 수준 설명을 정리 | - |
