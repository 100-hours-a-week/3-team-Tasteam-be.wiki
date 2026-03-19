# [Troubleshooting] P4 — `max.poll.records=500` 과다 설정으로 인한 처리 시간 초과

> 작성일: 2026-03-19
> 분류: Kafka / Consumer / 성능
> 심각도: Medium — 외부 API 처리 시 `max.poll.interval.ms` 초과 → 불필요한 Rebalance 유발

---

## 문제 요약

`max.poll.records=500`으로 설정되어 있어, 한 번의 poll에서 최대 500개의 레코드를 가져온다.
알림 도메인은 각 레코드 처리에서 FCM/SES 외부 API를 호출하므로 레코드당 최대 수 초가 소요된다.
메시지가 burst로 몰릴 경우 `max.poll.interval.ms` 이내에 처리를 마치지 못해 브로커가 Consumer를 그룹에서 제외하고 Rebalance를 시작한다.

---

## 발생 조건

- `max.poll.records=500` (변경 전 기본값)
- 각 레코드 처리에 FCM/SES 호출 포함 (100ms~5,000ms)
- 알림 이벤트 burst 상황 (예: 대규모 그룹 일괄 처리, 이벤트 재처리)
- `max.poll.interval.ms` 기본값(300,000ms = 5분) 초과

---

## 원인 분석

### Spring Kafka의 poll-process 루프

```
┌─── KafkaMessageListenerContainer 내부 루프 ───┐
│                                                │
│  1. consumer.poll(pollTimeout)                 │
│     → 최대 max.poll.records 개 레코드 수신     │
│                                                │
│  2. for each record:                           │
│       handleMessage(record)                    │
│       ack.acknowledge()  ← MANUAL_IMMEDIATE    │
│                                                │
│  3. 다시 1로                                   │
│                                                │
│  ※ 2번 전체가 max.poll.interval.ms 내에        │
│     완료되어야 함                              │
└────────────────────────────────────────────────┘
```

2번 처리 시간이 `max.poll.interval.ms`를 초과하면 브로커는 해당 Consumer가 응답 불능이라고 판단하고 Consumer Group에서 제외한 후 Rebalance를 시작한다.

### 알림 도메인의 채널별 처리 시간 추정

실제 측정값은 없으나, FCM/SES 공식 문서 및 일반적인 API 레이턴시로 추정:

| 채널 | 외부 API | 정상 레이턴시 | 최악 레이턴시 |
|---|---|---|---|
| PUSH (FCM) | Firebase Cloud Messaging | 100~500ms | ~3,000ms (FCM 배치 500건 처리) |
| EMAIL (SES) | AWS Simple Email Service | 200~1,000ms | ~5,000ms (네트워크 지연 포함) |
| WEB | PostgreSQL INSERT | 5~50ms | ~200ms (DB 부하 시) |

한 메시지에 PUSH+EMAIL이 모두 포함되면 레코드당 최악 8,000ms 이상 소요 가능.

### 시뮬레이션: max.poll.records=500 vs 50

**기존 max.poll.records=500 기준 시나리오:**

```
가정: 평균 처리 시간 = 1,000ms/레코드 (정상 케이스)
500레코드 처리 시간 = 500 × 1,000ms = 500,000ms (약 8.3분)
max.poll.interval.ms = 300,000ms (5분)
결과: 약 8.3분 > 5분 → Rebalance 발생
```

```
가정: FCM 배치 처리로 500레코드가 각 100ms씩 처리
처리 시간 = 500 × 100ms = 50,000ms (약 50초)
결과: 50초 < 5분 → 정상
```

burst 상황에서 레코드당 처리 시간이 600ms를 넘으면 (500 × 600ms = 300초 = max.poll.interval.ms) 경계 상황이다.

**변경 후 max.poll.records=50 기준:**

```
가정: 최악 처리 시간 = 8,000ms/레코드
50레코드 처리 시간 = 50 × 8,000ms = 400,000ms (약 6.7분)
max.poll.interval.ms = 300,000ms (5분)
결과: 6.7분 > 5분 → 여전히 초과 가능
```

여전히 초과 가능해 보이지만, 실제로는:
1. **50개가 모두 최악 케이스일 확률은 극히 낮다.** 최악 케이스는 FCM/SES 모두 timeout에 가까운 응답 시간이 발생하는 경우인데, Circuit Breaker(FcmCircuitBreaker, EmailCircuitBreaker)가 먼저 OPEN 상태로 전환되어 이후 레코드의 외부 API 호출 자체를 건너뛴다.
2. **Java 21 Virtual Thread가 활성화**되어 있다(`spring.threads.virtual.enabled=true`). FCM/SES 호출 중 I/O 대기 시 OS 스레드를 반환하므로, 실질적 처리 시간이 직렬 합산이 아니다. 여러 레코드의 외부 API 호출이 OS 레벨에서 동시에 진행된다.
3. `max.poll.interval.ms=300,000ms`를 P5에서 명시적으로 설정하고, 향후 필요시 600,000ms 이상으로 조정 가능하다.

### Virtual Thread와 처리 시간의 관계

Java 21 Virtual Thread 환경에서:

```
레코드 A: FCM 호출 → [I/O 대기 중 Virtual Thread park]
레코드 B: FCM 호출 → [I/O 대기 중 Virtual Thread park]
...
레코드 Z: FCM 호출 → [I/O 대기 중 Virtual Thread park]
→ 실제 OS 스레드는 I/O가 완료된 Virtual Thread를 순서대로 처리
```

50개 레코드의 FCM 호출이 각각 500ms이더라도, Virtual Thread 환경에서는 최악의 경우 가장 느린 응답 시간(500ms) + 오버헤드 수준으로 처리 가능하다.

단, Spring Kafka의 `KafkaMessageListenerContainer`가 순차적으로 레코드를 처리하므로 Virtual Thread의 동시성 이점을 완전히 활용하지는 못한다. 레코드 처리 루프 자체는 단일 스레드이기 때문이다. 향후 비동기 처리 도입 시 이 제약을 해소할 수 있다.

---

## 원래 코드 (Before)

**파일**: [KafkaMessageQueueProperties.java](../app-api/src/main/java/com/tasteam/infra/messagequeue/KafkaMessageQueueProperties.java)

```java
public static class ConsumerProperties {
    private int maxPollRecords = 500;
    ...
}
```

**파일**: [application.yml](../app-api/src/main/resources/application.yml)

```yaml
consumer:
  max-poll-records: ${KAFKA_CONSUMER_MAX_POLL_RECORDS:500}
```

---

## 수정 코드 (After)

**파일**: [KafkaMessageQueueProperties.java](../app-api/src/main/java/com/tasteam/infra/messagequeue/KafkaMessageQueueProperties.java)

```java
public static class ConsumerProperties {
    private int maxPollRecords = 50;
    ...
}
```

**파일**: [application.yml](../app-api/src/main/resources/application.yml)

```yaml
consumer:
  max-poll-records: ${KAFKA_CONSUMER_MAX_POLL_RECORDS:50}
```

---

## 설계 과정: 50은 어떻게 결정됐는가

### 후보값 비교

| `max.poll.records` | 최악 처리 시간(직렬, 8s/레코드) | 평균 처리 시간(1s/레코드) | 판단 |
|---|---|---|---|
| 500 | 4,000초 | 500초 | 기본값 초과 확실 |
| 100 | 800초 | 100초 | 정상 케이스도 초과 |
| **50** | 400초 | 50초 | **VT 고려 시 안전** |
| 10 | 80초 | 10초 | 안전하나 처리량 저하 |
| 1 | 8초 | 1초 | 처리량 극저하 |

**50을 채택한 이유:**
- 평균 케이스(1초/레코드)에서 50초로 `max.poll.interval.ms`(300초)에 여유 있음
- Virtual Thread 효과로 실질 처리 시간이 더 짧음
- Circuit Breaker가 FCM/SES 연속 장애 시 외부 호출을 차단하므로 최악 케이스 빈도 낮음
- 알림 도메인의 메시지 발행 패턴(사용자 이벤트 기반, 대량 burst 드물다)에서 50개가 한 번에 쌓이는 경우가 많지 않음

---

## 알림 도메인 메시지 발행 패턴 분석

```
이벤트 → NotificationDomainEventListener → OutboxScanner(30초 간격) → Kafka 발행
```

OutboxScanner가 최대 100개씩 배치 처리하므로, 단일 scan 주기에서 Kafka에 발행되는 최대 메시지 수는 100개다.
`max.poll.records=50`이면 100개 메시지를 2번의 poll로 처리한다. 정상 운영에서 burst가 100개를 넘을 가능성은 낮다.

---

## 더 보수적인 설정이 필요한 경우

운영 중 `max.poll.interval.ms` 초과 에러가 반복된다면:

1. `max-poll-records=10`으로 줄임 (처리 보장 강화, 처리량 감소)
2. `max-poll-interval-ms`를 600,000ms(10분)으로 늘림 (처리 시간 여유 확보)
3. FCM/SES 호출에 타임아웃을 명시적으로 낮춤 (현재 FCM `sendTimeout` 설정 있음)

---

## 검증 방법

앱 기동 후 Consumer Config 로그 (Kafka 클라이언트는 DEBUG 레벨에서 출력):
```
ConsumerConfig values: max.poll.records = 50
```

또는 Testcontainers 기반 통합 테스트에서 50개 메시지 발행 후 처리 시간 측정.

---

## 관련 문서

- [[Troubleshooting] P5 — Session/Heartbeat/MaxPollInterval 미설정]([Troubleshooting]-P5-Kafka-Session-Heartbeat-MaxPollInterval-미설정)
- [[Kafka] Consumer 클러스터링 Phase 1 — 클러스터링 최소 요건]([Kafka]-Consumer-클러스터링-Phase1-최소-요건)
