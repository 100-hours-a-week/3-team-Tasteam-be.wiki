# [Troubleshooting] P1 — Kafka Consumer `redis-stream` 조건 고정 문제

> 작성일: 2026-03-19
> 분류: Kafka / Consumer / 설정 오류
> 심각도: Critical — Kafka 모드에서 알림 수신 불가

---

## 문제 요약

`MQ_PROVIDER=kafka`로 설정해도 `NotificationMessageQueueConsumer`가 Kafka 토픽을 구독하지 않는다.
알림 메시지가 Kafka에 발행되지만 아무도 수신하지 않아 알림이 전달되지 않는다.

---

## 발생 조건

- `tasteam.message-queue.enabled=true`
- `tasteam.message-queue.provider=kafka`
- `NotificationMessageQueueConsumer` 빈이 활성화될 것으로 기대하지만 실제로는 비활성화 상태

---

## 원인 분석

### Spring의 @ConditionalOnProperty 중복 선언 동작

동일한 어노테이션을 같은 클래스에 두 번 선언하는 것은 자바의 `@Repeatable` 어노테이션이 아닌 이상 **마지막 선언이 이전 선언을 덮어쓴다**.

`@ConditionalOnProperty`는 `@Repeatable`이지만, Spring Boot의 처리 방식에 따라 여러 선언이 모두 충족되어야 한다는 AND 조건이 아닐 수 있다. 실제로 코드를 보면:

```java
@ConditionalOnProperty(prefix = "tasteam.message-queue", name = "enabled", havingValue = "true")
@ConditionalOnProperty(prefix = "tasteam.message-queue", name = "provider", havingValue = "redis-stream")
```

`@ConditionalOnProperty`는 Java 8부터 `@Repeatable`로 구현되어 있다. 따라서 두 어노테이션 모두 평가되어 AND 조건으로 동작한다. 즉:
- `enabled=true` AND `provider=redis-stream`이어야 빈이 활성화된다.
- `provider=kafka`이면 두 번째 조건이 불충족 → **빈 비활성화**

### 왜 이렇게 작성됐는가

코드 주석에 명시되어 있다:
```java
// Kafka MessageQueueConsumer 구현이 준비되면 provider 조건을 재검토해 Kafka 경로도 다시 활성화한다.
```

Redis Streams Consumer는 구현이 완료됐지만, Kafka Consumer 구현이 아직 검증되지 않아서 `provider=redis-stream`만 활성화되도록 **의도적으로** 잠근 것이었다. Kafka Consumer 구현이 완성된 현재, 이 잠금을 해제한다.

### handleMessage 내부의 분기 로직

빈이 활성화된 후에는 `handleMessage()`가 provider 타입에 따라 분기한다:

```java
private void handleMessage(QueueMessage message) {
    NotificationRequestedPayload payload = deserializePayload(message.payload());

    if (messageQueueProperties.effectiveProviderType() == MessageQueueProviderType.KAFKA) {
        // Kafka: DefaultErrorHandler가 retry, DeadLetterPublishingRecoverer가 DLT 처리
        messageProcessor.process(payload);
        return;
    }

    // Redis Streams: 수동 retry + DLQ
    ...
}
```

Kafka 모드에서는 Spring Kafka의 `DefaultErrorHandler`가 retry와 DLT를 자동으로 처리하므로 수동 retry 로직을 건너뛴다. Redis Streams 모드에서는 `ConcurrentHashMap` 기반 수동 retry를 사용한다.

---

## 원래 코드 (Before)

**파일**: [NotificationMessageQueueConsumer.java](../app-api/src/main/java/com/tasteam/domain/notification/consumer/NotificationMessageQueueConsumer.java)

```java
@Slf4j
@Component
@RequiredArgsConstructor
@ConditionalOnProperty(prefix = "tasteam.message-queue", name = "enabled", havingValue = "true")
// Kafka MessageQueueConsumer 구현이 준비되면 provider 조건을 재검토해 Kafka 경로도 다시 활성화한다.
@ConditionalOnProperty(prefix = "tasteam.message-queue", name = "provider", havingValue = "redis-stream")
public class NotificationMessageQueueConsumer {
```

`provider=redis-stream` 조건이 있어 Kafka 모드에서 이 빈이 생성되지 않는다.
Kafka 토픽에 알림 메시지가 발행되어도 수신자가 없으므로 Consumer Lag만 쌓인다.

---

## 수정 코드 (After)

`provider` 조건 어노테이션과 관련 주석 제거. `enabled=true` 조건만 유지.

**파일**: [NotificationMessageQueueConsumer.java](../app-api/src/main/java/com/tasteam/domain/notification/consumer/NotificationMessageQueueConsumer.java)

```java
@Slf4j
@Component
@RequiredArgsConstructor
@ConditionalOnProperty(prefix = "tasteam.message-queue", name = "enabled", havingValue = "true")
public class NotificationMessageQueueConsumer {
```

Kafka/Redis-Stream 분기는 빈 활성화 조건이 아닌 `handleMessage()` 내부의 `effectiveProviderType()` 체크로 처리한다. 이 방식이 더 명확하고 provider 전환 시 코드 변경이 필요 없다.

---

## 설계 과정: 다른 접근 방식도 고려했는가

### 후보 1: `havingValue` 조건 없이 `matchIfMissing=true` 사용 (기각)

```java
@ConditionalOnProperty(prefix = "tasteam.message-queue", name = "enabled", havingValue = "true")
// provider 조건 제거
```

단순히 `enabled=true`면 항상 활성화. 채택한 방식이다.

### 후보 2: `provider` 조건을 `|` 또는 리스트로 처리 (불가)

Spring의 `@ConditionalOnProperty`는 단일 값만 허용한다. `havingValue`에 여러 값을 OR로 지정하는 기능이 없다.

커스텀 `@Conditional`로 구현할 수도 있지만, 이미 `handleMessage()` 내부에 분기 로직이 있으므로 불필요한 복잡도다.

### 후보 3: Kafka/Redis-Stream 각각 별도 Consumer 클래스 (기각)

```
NotificationKafkaConsumer    (provider=kafka용)
NotificationRedisConsumer    (provider=redis-stream용)
```

중복 코드가 발생하고, 공통 로직(역직렬화, DLQ 발행, 로깅) 관리가 어려워진다. 현재 단일 클래스 + 내부 분기가 더 적절하다.

---

## 검증 방법

### 빈 활성화 확인

```yaml
# application-local.yml 또는 환경변수
tasteam:
  message-queue:
    enabled: true
    provider: kafka
```

앱 기동 후 로그:
```
알림 메시지큐 구독 등록 완료. topic=evt.notification.dispatch.v1, consumerGroup=cg.notification.processor.v1
```

이 로그가 없으면 빈이 활성화되지 않은 것.

### Redis Streams 모드에서 영향 없음 확인

```yaml
provider: redis-stream
```

동일하게 빈이 활성화되고, `handleMessage()`에서 Redis Streams 경로로 진입하는지 확인.

### Kafka Consumer Group 등록 확인

```bash
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --list
# 출력에 cg.notification.processor.v1 포함 여부 확인

kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group cg.notification.processor.v1
```

---

## 관련 문서

- [[Kafka] Consumer 클러스터링 Phase 1 — 클러스터링 최소 요건]([Kafka]-Consumer-클러스터링-Phase1-최소-요건)
