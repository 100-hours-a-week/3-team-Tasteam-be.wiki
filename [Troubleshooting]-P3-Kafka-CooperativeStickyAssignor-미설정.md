# [Troubleshooting] P3 — `CooperativeStickyAssignor` 미설정으로 인한 Stop-the-World Rebalance

> 작성일: 2026-03-19
> 분류: Kafka / Consumer / Rebalance
> 심각도: High — 스케일아웃/인 시 알림 처리 전체 중단

---

## 문제 요약

`partition.assignment.strategy`가 기본값(`RangeAssignor`)으로 설정되어 있어, 인스턴스 추가/제거 시 **Eager Rebalance**가 발생한다.
Eager Rebalance 동안 전체 Consumer가 파티션 처리를 중단하므로(Stop-the-World), 알림 파이프라인에 공백이 생긴다.

---

## 발생 조건

- Kafka Consumer Group 내 인스턴스 수 변경 (스케일아웃/인, 배포, 재시작)
- `partition.assignment.strategy` 미설정 → 기본값 `RangeAssignor` 적용

---

## Rebalance 방식 상세 비교

### Eager Rebalance (현재: RangeAssignor)

```
시간 →
T0: Consumer A(p0,p1), Consumer B(p2) 정상 처리 중
T1: Consumer C 추가 → Rebalance 시작
T2: A,B,C 모두 파티션 반환 (REVOKE ALL) ← 처리 중단 시작
T3: 협상 (Join Group, Sync Group RPC)
T4: A(p0), B(p1), C(p2) 재배정 완료  ← 처리 재개
    ↑←←←←←T2~T4: 수 초간 처리 중단→→→↑
```

T2~T4 구간: 모든 Consumer가 처리를 멈춘다. 이 시간 동안 발행된 메시지는 Consumer Lag으로 쌓인다.

**실제 Rebalance 소요 시간** (Kafka 공식 문서 기준):
- 소규모 (Consumer 3개, 파티션 3개): 1~5초
- 중규모 (Consumer 10개+): 10~30초 이상

### Incremental Cooperative Rebalance (목표: CooperativeStickyAssignor)

```
시간 →
T0: Consumer A(p0,p1), Consumer B(p2) 정상 처리 중
T1: Consumer C 추가 → Rebalance 시작
T2: A에서 p1만 REVOKE (이동 필요한 파티션만 선별)
    B는 p2를 계속 처리 ← 중단 없음
    A는 p0를 계속 처리 ← 중단 없음
T3: p1을 C에 배정
T4: A(p0), B(p2), C(p1) — 완료
    ↑←T2~T4: A의 p1만 잠깐 중단→↑
```

나머지 파티션의 메시지는 계속 처리된다.

### Assignment Strategy 전략 비교

| 전략 | Rebalance 방식 | 기존 할당 유지 | 처리 중단 범위 |
|---|---|---|---|
| `RangeAssignor` (현재) | Eager | ✗ | **전체 파티션** |
| `RoundRobinAssignor` | Eager | ✗ | **전체 파티션** |
| `StickyAssignor` | Eager | ✅ 최대한 유지 | **전체 파티션** (이동 최소화지만 중단은 전체) |
| `CooperativeStickyAssignor` | Incremental | ✅ 최대한 유지 | **이동 파티션만** |

`StickyAssignor`와 `CooperativeStickyAssignor`의 차이: 둘 다 기존 할당을 최대한 유지하지만, Sticky는 Eager(전체 중단), CooperativeSticky는 Incremental(부분 중단)이다.

---

## 원래 코드 (Before)

**파일**: [KafkaMessageQueueConfig.java](../app-api/src/main/java/com/tasteam/infra/messagequeue/KafkaMessageQueueConfig.java)

```java
Map<String, Object> configs = new HashMap<>();
configs.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, properties.getBootstrapServers());
configs.put(ConsumerConfig.GROUP_ID_CONFIG, messageQueueProperties.getDefaultConsumerGroup());
configs.put(ConsumerConfig.CLIENT_ID_CONFIG, properties.getClientId());
configs.put(ConsumerConfig.MAX_POLL_RECORDS_CONFIG, properties.getConsumer().getMaxPollRecords());
configs.put(ConsumerConfig.AUTO_OFFSET_RESET_CONFIG, "earliest");
configs.put(ConsumerConfig.ISOLATION_LEVEL_CONFIG, "read_committed");
configs.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
configs.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
// PARTITION_ASSIGNMENT_STRATEGY_CONFIG 없음 → RangeAssignor 기본 적용
```

---

## 설계 과정: 왜 CooperativeStickyAssignor인가

### 후보 검토

**RoundRobinAssignor 검토 (기각)**

여러 토픽을 구독할 때 균등 분배에 유리하다. 단, 알림 도메인은 토픽이 1개(`evt.notification.dispatch.v1`)이므로 RoundRobin의 장점이 없다. 게다가 Eager Rebalance이므로 탈락.

**StickyAssignor 검토 (기각)**

기존 할당을 최대한 유지하므로 Rebalance 후 재처리 부담이 적다. 그러나 여전히 Eager이므로 Rebalance 시 전체 처리가 멈춘다. CooperativeStickyAssignor이 동일한 "기존 할당 최대 유지" 특성을 가지면서 Incremental까지 지원하므로 Sticky만을 선택할 이유가 없다.

**CooperativeStickyAssignor 채택 ✅**

Kafka 3.0부터 공식적으로 권장되는 전략. StickyAssignor의 장점(기존 할당 유지)을 그대로 가져가면서 Incremental Rebalance까지 지원.

### 왜 알림 도메인에서 Stop-the-World가 특히 문제인가

알림은 **시간 민감도**가 있다. 사용자가 그룹에 가입했거나 승인됐다는 알림이 수십 초 지연되면 UX 저하로 직결된다. 배포나 스케일아웃이 피크 타임에 발생하면 그 기간 동안 알림이 쌓인다.

반면 CooperativeStickyAssignor를 적용하면:
- 3개 인스턴스 중 1개가 재배포될 때 나머지 2개는 계속 처리
- 처리 공백이 이동 파티션(보통 1개)의 재배정 시간(< 1초)으로 최소화

---

## 수정 코드 (After)

**파일**: [KafkaMessageQueueProperties.java](../app-api/src/main/java/com/tasteam/infra/messagequeue/KafkaMessageQueueProperties.java)

```java
public static class ConsumerProperties {
    private String partitionAssignmentStrategy =
        "org.apache.kafka.clients.consumer.CooperativeStickyAssignor";
    ...
}
```

**파일**: [KafkaMessageQueueConfig.java](../app-api/src/main/java/com/tasteam/infra/messagequeue/KafkaMessageQueueConfig.java)

```java
configs.put(ConsumerConfig.PARTITION_ASSIGNMENT_STRATEGY_CONFIG,
    List.of(properties.getConsumer().getPartitionAssignmentStrategy()));
```

`List.of()`로 감싸는 이유: `PARTITION_ASSIGNMENT_STRATEGY_CONFIG`는 `List<String>` 타입을 기대한다. 단일 String을 넘기면 경고가 발생하고 파싱 방식에 따라 동작이 다를 수 있다.

**파일**: [application.yml](../app-api/src/main/resources/application.yml)

```yaml
consumer:
  partition-assignment-strategy: ${KAFKA_CONSUMER_PARTITION_ASSIGNMENT_STRATEGY:org.apache.kafka.clients.consumer.CooperativeStickyAssignor}
```

환경변수로 오버라이드 가능하게 하여, 필요 시 다른 전략으로 전환할 수 있다.

---

## 주의사항: RangeAssignor → CooperativeStickyAssignor 마이그레이션

**기존 Consumer Group이 이미 운영 중인 경우**, Assignment Strategy를 바꾸면 전략 전환 자체가 Rebalance를 한 번 유발한다. 이 전환 Rebalance는 Eager로 진행된다 (두 전략이 혼재할 수 없으므로). 이후부터는 Incremental이 적용된다.

**Tasteam 상황**: Kafka Consumer Group이 운영 환경에서 아직 실행된 적 없으므로 이 마이그레이션 이슈는 해당되지 않는다.

---

## 검증 방법

1. 앱 2개 인스턴스 기동 후 Consumer Group 상태 확인:
```bash
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group cg.notification.processor.v1
```

2. 인스턴스 1개 종료 → Rebalance 로그 확인:
```
# CooperativeStickyAssignor 적용 시 기대 로그
[Consumer clientId=...] Revoking previously assigned partitions {evt.notification.dispatch.v1-1}
[Consumer clientId=...] (Re-)joining group  ← 이동 파티션만 rejoin
```

3. Rebalance 중 나머지 인스턴스에서 메시지 처리가 계속되는지 확인 (로그 공백 없음)

---

## 관련 문서

- [[Kafka] Consumer 클러스터링 Phase 1 — 클러스터링 최소 요건]([Kafka]-Consumer-클러스터링-Phase1-최소-요건)
- [KIP-429: Kafka Incremental Cooperative Rebalancing](https://cwiki.apache.org/confluence/display/KAFKA/KIP-429%3A+Kafka+Consumer+Incremental+Rebalance+Protocol)
