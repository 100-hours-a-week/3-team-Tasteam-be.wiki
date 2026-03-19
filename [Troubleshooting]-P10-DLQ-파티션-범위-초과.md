# [Troubleshooting] P10 — DLQ 파티션 범위 초과

> 작성일: 2026-03-19
> 분류: Kafka / DLQ / 에러 처리
> 심각도: High — DLQ 적재 실패 시 메시지 유실 위험

---

## 문제 요약

`DeadLetterPublishingRecoverer`가 원본 메시지의 파티션 번호를 그대로 DLQ 파티션으로 사용한다.
DLQ 토픽이 파티션 1개인데 원본 파티션 번호가 1이나 2이면 존재하지 않는 파티션으로 발행을 시도해 `InvalidTopicException`이 발생한다.

---

## 발생 조건

- 원본 토픽 `evt.notification.dispatch.v1`: 파티션 3개 (P8에서 설정)
- DLQ 토픽 `evt.notification.dispatch.v1.dlq`: 파티션 1개
- 파티션 1 또는 2의 메시지가 3회 재시도 후 실패 → DLQ 발행 시도
- `record.partition()` = 1 또는 2 → DLQ 파티션 1, 2가 없으므로 에러

---

## 원인 분석

### Spring Kafka DeadLetterPublishingRecoverer 기본 동작

`DeadLetterPublishingRecoverer`의 기본 파티션 결정 로직은 아래와 같다:

```java
// Spring Kafka 기본 biFunction
(record, exception) -> new TopicPartition(
    record.topic() + ".DLT",
    record.partition())  // 원본 파티션 번호를 그대로 사용
```

기본 DLQ 토픽 접미사는 `.DLT`이지만, 현재 코드는 커스텀 `biFunction`을 사용하며 `topicNamingPolicy.dlq(record.topic())`으로 DLQ 토픽 이름을 결정한다. 그러나 파티션 번호는 `record.partition()`을 그대로 사용하고 있었다.

### 실제 에러 시나리오

```
원본 토픽: evt.notification.dispatch.v1
  파티션 0: 메시지 처리 성공
  파티션 1: 메시지 처리 3회 실패 → DLQ 발행 시도
    → TopicPartition("evt.notification.dispatch.v1.dlq", 1)
    → DLQ 파티션 1이 없음 → InvalidTopicException
    → DefaultErrorHandler도 실패 → 메시지 유실

  파티션 2: 동일한 문제 발생
```

파티션 0에서 실패한 메시지는 DLQ 파티션 0으로 정상 발행되지만, 파티션 1, 2에서 실패하면 DLQ 발행 자체가 실패한다.

### DLQ 파티션 수를 늘리는 대신 0으로 고정하는 이유

DLQ 토픽 파티션을 원본과 같이 3개로 늘리는 방법도 있다. 그러나:
- DLQ는 처리량이 아닌 보존과 모니터링이 목적이다
- DLQ의 파티션 수가 많아도 병렬 처리 이점이 없다 (DLQ 소비는 수동 또는 저빈도)
- DLQ 파티션 수 = 1이 운영 단순성을 높인다

파티션 0으로 고정하면 어느 원본 파티션의 메시지든 DLQ 파티션 0에 모두 모인다. 파티션 키 기반 순서 보장이 필요하다면 달라지지만, DLQ는 순서 보장보다 메시지 보존이 목적이다.

---

## 원래 코드 (Before)

**파일**: [KafkaMessageQueueConfig.java](../app-api/src/main/java/com/tasteam/infra/messagequeue/KafkaMessageQueueConfig.java)

```java
return new DeadLetterPublishingRecoverer(
    messageQueueKafkaTemplate,
    (record, exception) -> new TopicPartition(
        topicNamingPolicy.dlq(record.topic()),
        record.partition())) {  // ← 원본 파티션 번호 그대로
    ...
}
```

`record.partition()`이 0이면 문제없지만, 1 또는 2이면 DLQ 파티션이 없어 에러가 발생한다.

---

## 수정 코드 (After)

**파일**: [KafkaMessageQueueConfig.java](../app-api/src/main/java/com/tasteam/infra/messagequeue/KafkaMessageQueueConfig.java)

```java
return new DeadLetterPublishingRecoverer(
    messageQueueKafkaTemplate,
    (record, exception) -> new TopicPartition(
        topicNamingPolicy.dlq(record.topic()),
        0)) {  // ← DLQ는 파티션 0 고정
    ...
}
```

---

## 설계 과정: 다른 접근 방식도 고려했는가

### 후보 1: DLQ 파티션 수를 원본과 동일하게 (기각)

DLQ 토픽 파티션을 3개로 생성하면 `record.partition()`을 그대로 사용해도 된다.

**기각 이유**: DLQ는 수동 모니터링 대상. 파티션 3개를 운영하면 `kafka-consumer-groups --describe`에서 3개 파티션을 모두 확인해야 한다. 단순성 측면에서 파티션 1개가 낫다.

### 후보 2: 파티션 번호를 min(record.partition(), dlqPartitionCount - 1)로 제한 (기각)

DLQ의 실제 파티션 수를 Kafka Admin API로 조회해서 범위를 제한하는 방식.

**기각 이유**: Admin API 조회는 추가 네트워크 비용이 있고, 결국 항상 0으로 수렴한다 (DLQ 파티션=1). 불필요한 복잡도다.

### 후보 3: 파티션 0 고정 (채택) ✅

단순하고 명확하다. DLQ는 처리량이 목적이 아니므로 파티션 0에 모두 모여도 충분하다.

---

## 검증 방법

파티션 1 또는 2에 메시지를 강제 발행하고 3회 실패를 유도:

```bash
# 파티션 1에 강제 발행
kafka-console-producer.sh --bootstrap-server localhost:9092 \
  --topic evt.notification.dispatch.v1 \
  --property "parse.key=true" \
  --property "key.separator=:" <<EOF
test-key:{"invalidPayload": true}
EOF

# DLQ 파티션 0에 메시지가 적재됐는지 확인
kafka-console-consumer.sh --bootstrap-server localhost:9092 \
  --topic evt.notification.dispatch.v1.dlq \
  --partition 0 \
  --from-beginning \
  --max-messages 5
```

BE 앱 로그에서 확인:
```
알림 Kafka DLT 발행. topic=evt.notification.dispatch.v1, key=test-key
```

이 로그가 있고 `InvalidTopicException`이 없으면 정상.

---

## 관련 문서

- [[Kafka] Consumer 클러스터링 Phase 2 — 안정성 강화]([Kafka]-Consumer-클러스터링-Phase2-안정성-강화)
- [[Troubleshooting] P8 — 토픽 파티션 수와 concurrency 불일치]([Troubleshooting]-P8-토픽-파티션-concurrency-불일치)
