# [Troubleshooting] P6 — ConsumerRebalanceListener 미구현으로 인한 Rebalance 불가시성

> 작성일: 2026-03-19
> 분류: Kafka / Consumer / Rebalance
> 심각도: Medium — 장애 시 원인 파악 어려움, Rebalance 중 처리 공백 측정 불가

---

## 문제 요약

`KafkaMessageQueueConsumer`에 `ConsumerRebalanceListener`가 없어 파티션 반환/배정 시점을 추적할 수 없다.
Rebalance가 발생해도 로그에 아무것도 남지 않아 장애 시 타임라인을 재구성하기 어렵다.

---

## 발생 조건

- 인스턴스 스케일아웃/인, 재배포, 비정상 종료 등 Rebalance 트리거 이벤트 발생
- `ConsumerRebalanceListener` 미등록 → Spring Kafka가 기본 동작만 수행

---

## 원인 분석

### KafkaMessageQueueConsumer의 구독 방식

현재 코드는 `ConcurrentMessageListenerContainer`를 직접 생성하여 구독한다:

```java
ContainerProperties props = new ContainerProperties(subscription.topic());
props.setGroupId(subscription.consumerGroup());
props.setAckMode(AckMode.MANUAL_IMMEDIATE);
props.setMessageListener(...);
// ConsumerRebalanceListener 없음
```

`ContainerProperties.setConsumerRebalanceListener()`가 없으므로 Rebalance 이벤트가 무시된다.

### Rebalance 발생 시 현재 상황

```
T0: 인스턴스 B 배포 시작
T1: Rebalance 발생
T2: 파티션 일부가 인스턴스 A에서 인스턴스 B로 이동
T3: 이동 완료

→ 현재: 로그에 아무것도 없음
→ 개선 후: T1, T2, T3 각 시점에 로그 기록
```

### 왜 단순 로깅 이상의 의미가 있는가

`ConsumerAwareRebalanceListener`의 `onPartitionsRevokedBeforeCommit()`은 **커밋 전에** 호출된다. 즉:
1. 현재 처리 중인 메시지가 있다면 처리 완료 후 ACK
2. ACK 후 파티션 반환
3. 이 시점에 `onPartitionsRevokedBeforeCommit()` 호출

이 순서를 보장하므로 처리 중인 메시지를 잃지 않는다.
단순 `ConsumerRebalanceListener`(Spring 기본)는 이 보장이 없다.

### ConsumerAwareRebalanceListener vs ConsumerRebalanceListener

| | `ConsumerRebalanceListener` (Kafka 기본) | `ConsumerAwareRebalanceListener` (Spring Kafka) |
|---|---|---|
| `onPartitionsRevoked` 시점 | 커밋 무관 | — |
| `onPartitionsRevokedBeforeCommit` | 없음 | **커밋 전** 호출 ✅ |
| `onPartitionsRevokedAfterCommit` | 없음 | 커밋 후 호출 |
| `Consumer` 객체 접근 | 없음 | 있음 (현재 오프셋 조회 가능) |

---

## 원래 코드 (Before)

**파일**: [KafkaMessageQueueConsumer.java](../app-api/src/main/java/com/tasteam/infra/messagequeue/KafkaMessageQueueConsumer.java)

```java
@Override
public void subscribe(MessageQueueSubscription subscription, QueueMessageHandler handler) {
    containers.computeIfAbsent(subscription.consumerName(), name -> {
        ContainerProperties props = new ContainerProperties(subscription.topic());
        props.setGroupId(subscription.consumerGroup());
        props.setAckMode(AckMode.MANUAL_IMMEDIATE);
        props.setMessageListener(
            (AcknowledgingMessageListener<String, String>)(record, ack) -> {
                QueueMessage message = serializer.deserialize(record.value());
                handler.handle(message);
                ack.acknowledge();
            });
        // ConsumerRebalanceListener 없음
        ConcurrentMessageListenerContainer<String, String> container = ...
```

---

## 수정 코드 (After)

**파일**: [KafkaMessageQueueConsumer.java](../app-api/src/main/java/com/tasteam/infra/messagequeue/KafkaMessageQueueConsumer.java)

```java
props.setConsumerRebalanceListener(new ConsumerAwareRebalanceListener() {
    @Override
    public void onPartitionsRevokedBeforeCommit(Consumer<?, ?> consumer,
        Collection<TopicPartition> partitions) {
        log.info("Kafka 파티션 반환 시작 (커밋 전). topic={}, partitions={}",
            subscription.topic(), partitions);
    }

    @Override
    public void onPartitionsAssigned(Consumer<?, ?> consumer,
        Collection<TopicPartition> partitions) {
        log.info("Kafka 파티션 배정 완료. topic={}, partitions={}",
            subscription.topic(), partitions);
    }
});
```

---

## 설계 과정: 다른 접근 방식도 고려했는가

### 후보 1: `@EventListener(ListenerContainerPartitionAssignedEvent.class)` (기각)

Spring Kafka가 발행하는 ApplicationEvent를 구독하는 방식:

```java
@EventListener
public void onPartitionAssigned(ListenerContainerPartitionAssignedEvent event) { ... }
```

단점: `ListenerContainerPartitionAssignedEvent`는 `ContainerProperties` 직접 생성 방식(`ConcurrentMessageListenerContainer`)에서 발행되지 않을 수 있다. `@KafkaListener` 어노테이션 기반과 동작이 다르다.
현재 코드는 컨테이너를 직접 생성하므로 `ContainerProperties.setConsumerRebalanceListener()`가 더 직접적이다.

### 후보 2: `ConsumerRebalanceListener` (기각)

Spring이 아닌 Kafka 기본 인터페이스. `onPartitionsRevoked()`가 커밋과 무관하게 호출된다.
`MANUAL_IMMEDIATE` ACK 모드에서는 처리 완료 즉시 ACK하므로 실제 문제가 발생할 가능성은 낮다.
그러나 `ConsumerAwareRebalanceListener`를 사용하는 것이 Spring Kafka와의 통합성이 높고, `Consumer` 객체에 접근 가능하여 향후 확장성이 있다.

### 후보 3: ConsumerAwareRebalanceListener (채택) ✅

커밋 전/후 구분 + Consumer 객체 접근 가능 + Spring Kafka 공식 권장 방식.

---

## 검증 방법

2개 인스턴스 기동 후 1개를 graceful shutdown(SIGTERM):

```
# 기대 로그 (종료되는 인스턴스)
Kafka 파티션 반환 시작 (커밋 전). topic=evt.notification.dispatch.v1, partitions=[evt.notification.dispatch.v1-1]

# 기대 로그 (남은 인스턴스)
Kafka 파티션 배정 완료. topic=evt.notification.dispatch.v1, partitions=[evt.notification.dispatch.v1-0, evt.notification.dispatch.v1-1, evt.notification.dispatch.v1-2]
```

---

## 관련 문서

- [[Kafka] Consumer 클러스터링 Phase 2 — 안정성 강화]([Kafka]-Consumer-클러스터링-Phase2-안정성-강화)
- [[Troubleshooting] P3 — CooperativeStickyAssignor 미설정]([Troubleshooting]-P3-Kafka-CooperativeStickyAssignor-미설정)
