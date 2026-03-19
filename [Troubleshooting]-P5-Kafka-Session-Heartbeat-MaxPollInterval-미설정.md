# [Troubleshooting] P5 — `session.timeout.ms` / `heartbeat.interval.ms` / `max.poll.interval.ms` 미설정

> 작성일: 2026-03-19
> 분류: Kafka / Consumer / 설정
> 심각도: Medium — 브로커 기본값 의존으로 인한 불안정한 Rebalance 동작

---

## 문제 요약

Kafka Consumer의 3가지 핵심 타이밍 파라미터가 명시적으로 설정되지 않아 Kafka 브로커 기본값에 의존한다.
브로커 버전마다 기본값이 다를 수 있으며, 알림 도메인의 외부 API 처리 특성에 맞는 값이 아니다.

---

## 발생 조건

- `session.timeout.ms` 미설정 → Kafka Client 기본값 (`group.max.session.timeout.ms` 범위 내)
- `heartbeat.interval.ms` 미설정 → Kafka Client 기본값 3,000ms
- `max.poll.interval.ms` 미설정 → Kafka Client 기본값 300,000ms

> **Kafka 버전별 기본값 차이**: Kafka 2.3 이전에는 `session.timeout.ms` 기본값이 10,000ms였다가 3.0부터 45,000ms로 변경됐다. 명시적 설정 없이 브로커를 업그레이드하면 동작이 바뀔 수 있다.

---

## 각 파라미터 역할과 관계

### 파라미터 삼각형

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   heartbeat.interval.ms                                     │
│   ← Consumer가 Broker에 "나 살아있어" 신호 보내는 주기      │
│                                                             │
│   session.timeout.ms                                        │
│   ← Broker가 "이 Consumer 죽었다"고 판단하는 시간          │
│   ← heartbeat가 이 시간 안에 안 오면 → Rebalance           │
│                                                             │
│   max.poll.interval.ms                                      │
│   ← Consumer가 스스로 "처리가 너무 오래 걸리니 탈퇴"        │
│   ← Heartbeat와 독립적 (별도 스레드)                       │
│                                                             │
│   필수 조건:                                                │
│   heartbeat.interval.ms  <  session.timeout.ms / 3         │
│   session.timeout.ms     <  max.poll.interval.ms            │
└─────────────────────────────────────────────────────────────┘
```

### session.timeout.ms

**브로커**가 Consumer의 생존을 판단하는 시간. Heartbeat를 별도 스레드에서 주기적으로 전송하는데, 이 시간 내에 Heartbeat를 받지 못하면 Consumer가 죽은 것으로 판단하고 Rebalance를 시작한다.

```
Consumer 앱 스레드: [처리중...] [처리중...] [처리중...]
Consumer Heartbeat 스레드: → → → → → → [Heartbeat 전송]
                                  ↑
                        session.timeout.ms 내에 전송 필요
```

### heartbeat.interval.ms

Consumer가 Broker에 Heartbeat를 전송하는 주기. `session.timeout.ms / 3` 미만이어야 한다.

이 비율이 필요한 이유: Heartbeat 전송 중 네트워크 일시 오류가 발생하더라도, 3번의 기회 안에 한 번이라도 성공하면 session timeout이 발생하지 않는다.

### max.poll.interval.ms

Consumer 애플리케이션 스레드의 `poll()` 호출 간격 최대 허용 시간. Heartbeat와는 완전히 독립적이다.

**session.timeout.ms와의 차이점:**
- `session.timeout.ms`: Heartbeat 스레드가 신호를 못 보내면 → 브로커가 사망 판단
- `max.poll.interval.ms`: 앱 스레드가 처리를 오래 하면 → Consumer 스스로 그룹 탈퇴

```
시나리오: 처리가 매우 오래 걸리는 메시지
  - Heartbeat 스레드: 계속 정상 전송 (앱과 별개)
  - 브로커 관점: "Consumer는 살아있다"
  - max.poll.interval.ms 초과 시: Consumer가 직접 "LeaveGroup" 전송 → Rebalance
```

---

## 설계 과정: 값을 어떻게 결정했는가

### session.timeout.ms: 30,000ms

**후보값 검토:**

| 값 | 장점 | 단점 |
|---|---|---|
| 10,000ms | 장애 감지 빠름 | GC pause나 일시적 네트워크 지연 시 오탐 Rebalance |
| **30,000ms** | 균형점 | — |
| 45,000ms (Kafka 기본값) | 내성 높음 | 실제 장애 감지까지 최대 45초 |
| 60,000ms+ | 내성 매우 높음 | 장애 복구가 너무 늦어짐 |

**30,000ms를 선택한 이유:**

알림 도메인의 외부 API 처리(FCM/SES)는 최대 5초 수준이다. GC pause는 통상 수백ms~수초 수준이다. 10초면 GC 상황에서 오탐이 가능하지만, 30초는 GC와 일시적 네트워크 지연에 충분한 여유를 준다.

"Kafka를 쓰는 팀은 보통 `session.timeout.ms=30,000`으로 시작한다"는 실무 컨센서스도 반영했다. (참조: Kafka 공식 문서 권장사항, Confluent Cloud 기본값 = 45,000이지만 자체 배포 시 30,000 권장)

**가정:** Tasteam 운영 환경의 GC pause는 수초 이내. G1GC 기본 사용 시 Full GC는 수초 수준. 30초 이내에 Heartbeat 전송이 가능하다.

### heartbeat.interval.ms: 10,000ms

`session.timeout.ms=30,000`의 정확히 1/3.

`heartbeat.interval.ms < session.timeout.ms / 3` 조건에서 상한이 10,000ms이므로, 상한값을 그대로 사용했다. 더 낮게(예: 3,000ms) 설정하면 불필요한 네트워크 트래픽이 증가하는 반면 안정성은 동일하다.

**브로커 측 `group.max.session.timeout.ms`와의 관계:**

브로커 설정에서 허용하는 `session.timeout.ms` 최대값이 있다. 기본값은 300,000ms(5분)으로, 30,000ms는 이 범위 내에 있다.

### max.poll.interval.ms: 300,000ms

**기본값과 동일**하지만, 명시적으로 설정하는 이유: 브로커 버전이 바뀌어도 이 값이 코드에 고정되어 의도가 명확하다.

**다른 값을 고려했는가:**

- 60,000ms(1분): FCM/SES 최악 케이스(8초/레코드 × 50레코드 = 400초)에서 초과 가능. 탈락.
- 300,000ms(5분): `max.poll.records=50`과 Virtual Thread 고려 시 충분. 채택.
- 600,000ms(10분): 너무 보수적. Consumer 처리 지연이 10분간 감지되지 않을 수 있음. 불필요.

**`max.poll.interval.ms > session.timeout.ms` 필수:**

`max.poll.interval.ms=300,000` > `session.timeout.ms=30,000` ✅

이 조건이 깨지면 처리가 느릴 때 session timeout이 먼저 발동되어 `max.poll.interval.ms`가 의미 없어진다.

### fetch.min.bytes: 1,024

Broker가 Consumer에 응답하기 전에 모을 최소 데이터 크기.

**기본값(1바이트)의 문제:** 레코드가 1건만 쌓여도 즉시 응답하므로, 알림이 뜸하게 발생하는 시간대에 Consumer가 빈번하게 소량 fetch를 반복한다.

**1,024바이트(1KB)를 선택한 이유:**

알림 메시지 payload 추정 크기:
```json
{
  "eventId": "uuid-36chars",
  "eventType": "GROUP_MEMBER_JOINED",
  "recipientId": 12345,
  "channels": ["WEB", "PUSH"],
  "templateKey": "group.member.joined",
  "templateVariables": { "groupName": "팀점심모임", "memberName": "홍길동" },
  "deepLink": "/groups/123",
  "occurredAt": "2026-03-19T..."
}
```
대략 300~500바이트. 1KB면 2~3개 메시지가 모인 후 응답하므로, 완전히 비어있는 경우 `fetch.max.wait.ms`(500ms)만큼 기다린 후 응답한다. 네트워크 왕복 횟수를 줄이는 효과.

**`fetch.max.wait.ms=500ms`와의 관계:** `fetch.min.bytes` 조건이 충족되지 않으면 최대 `fetch.max.wait.ms`만큼 기다린 후 응답한다. 즉, 낮은 트래픽 시간대에 500ms마다 fetch가 발생하는 것이 상한이다. 알림 도메인에서 500ms 지연은 허용 범위다.

---

## 원래 코드 (Before)

**파일**: [KafkaMessageQueueConfig.java](../app-api/src/main/java/com/tasteam/infra/messagequeue/KafkaMessageQueueConfig.java)

```java
// session.timeout.ms 없음   → Kafka 기본값 45,000ms
// heartbeat.interval.ms 없음 → Kafka 기본값 3,000ms
// max.poll.interval.ms 없음  → Kafka 기본값 300,000ms
// enable.auto.commit 없음    → MANUAL_IMMEDIATE이지만 명시 안 됨
// fetch.min.bytes 없음       → Kafka 기본값 1 byte
```

**파일**: [KafkaMessageQueueProperties.java](../app-api/src/main/java/com/tasteam/infra/messagequeue/KafkaMessageQueueProperties.java)

```java
public static class ConsumerProperties {
    private int concurrency = 1;
    private int maxPollRecords = 500;
    private long pollTimeoutMillis = 1000L;
    private RetryProperties retry = new RetryProperties();
    // 5개 필드 없음
}
```

---

## 수정 코드 (After)

**파일**: [KafkaMessageQueueProperties.java](../app-api/src/main/java/com/tasteam/infra/messagequeue/KafkaMessageQueueProperties.java)

```java
public static class ConsumerProperties {
    private int concurrency = 1;
    private int maxPollRecords = 50;
    private long pollTimeoutMillis = 1000L;
    private int sessionTimeoutMs = 30000;
    private int heartbeatIntervalMs = 10000;
    private int maxPollIntervalMs = 300000;
    private int fetchMinBytes = 1024;
    private int fetchMaxWaitMs = 500;
    private String partitionAssignmentStrategy =
        "org.apache.kafka.clients.consumer.CooperativeStickyAssignor";
    private RetryProperties retry = new RetryProperties();
}
```

**파일**: [KafkaMessageQueueConfig.java](../app-api/src/main/java/com/tasteam/infra/messagequeue/KafkaMessageQueueConfig.java)

```java
configs.put(ConsumerConfig.SESSION_TIMEOUT_MS_CONFIG,     properties.getConsumer().getSessionTimeoutMs());
configs.put(ConsumerConfig.HEARTBEAT_INTERVAL_MS_CONFIG,  properties.getConsumer().getHeartbeatIntervalMs());
configs.put(ConsumerConfig.MAX_POLL_INTERVAL_MS_CONFIG,   properties.getConsumer().getMaxPollIntervalMs());
configs.put(ConsumerConfig.FETCH_MIN_BYTES_CONFIG,        properties.getConsumer().getFetchMinBytes());
configs.put(ConsumerConfig.FETCH_MAX_WAIT_MS_CONFIG,      properties.getConsumer().getFetchMaxWaitMs());
configs.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG,     false);
```

**파일**: [application.yml](../app-api/src/main/resources/application.yml)

```yaml
consumer:
  max-poll-records: ${KAFKA_CONSUMER_MAX_POLL_RECORDS:50}
  session-timeout-ms: ${KAFKA_CONSUMER_SESSION_TIMEOUT_MS:30000}
  heartbeat-interval-ms: ${KAFKA_CONSUMER_HEARTBEAT_INTERVAL_MS:10000}
  max-poll-interval-ms: ${KAFKA_CONSUMER_MAX_POLL_INTERVAL_MS:300000}
  fetch-min-bytes: ${KAFKA_CONSUMER_FETCH_MIN_BYTES:1024}
  fetch-max-wait-ms: ${KAFKA_CONSUMER_FETCH_MAX_WAIT_MS:500}
```

---

## 전체 Consumer Config 설정값 요약

| 파라미터 | 변경 전 | 변경 후 | 선택 근거 |
|---|---|---|---|
| `max.poll.records` | 500 | **50** | 외부 API 처리 시간 × 500 > 5분 위험 |
| `session.timeout.ms` | 미설정 (45,000) | **30,000** | GC/네트워크 내성 유지 + 빠른 감지 |
| `heartbeat.interval.ms` | 미설정 (3,000) | **10,000** | session.timeout / 3 상한 = 10,000 |
| `max.poll.interval.ms` | 미설정 (300,000) | **300,000** | 기본값 유지, 명시적 고정 |
| `fetch.min.bytes` | 미설정 (1) | **1,024** | 소량 fetch 횟수 감소 |
| `fetch.max.wait.ms` | 미설정 (500) | **500** | 기본값 유지, 명시적 고정 |
| `enable.auto.commit` | 미설정 | **false** | MANUAL_IMMEDIATE 모드 명시 |

---

## 조건 충족 검증

```
heartbeat.interval.ms (10,000)  <  session.timeout.ms (30,000) / 3 = 10,000 ✅ (같거나 작아야 함)
session.timeout.ms (30,000)     <  max.poll.interval.ms (300,000) ✅
max.poll.records (50)           ×  예상 처리 시간 (1,000ms) = 50,000ms  <  300,000ms ✅
```

---

## 향후 튜닝 가이드

운영 중 아래 로그/메트릭이 관측되면 설정을 재검토해야 한다:

| 증상 | 의심 파라미터 | 조치 |
|---|---|---|
| 잦은 Rebalance 로그 | `session.timeout.ms` 너무 짧음 | 45,000ms로 늘림 |
| `max.poll.interval.ms exceeded` 에러 | 처리 시간 > 5분 | `max-poll-interval-ms` 늘리거나 `max-poll-records` 줄임 |
| Consumer Lag이 계속 증가 | 처리 속도 < 발행 속도 | `concurrency` 늘리거나 파티션 증설 |
| 불필요한 empty fetch 로그 | `fetch.min.bytes` 낮음 | `fetch-min-bytes` 늘림 |

---

## 검증 방법

앱 기동 후 Consumer Config 출력 확인 (Kafka 클라이언트가 INFO/DEBUG 레벨로 출력):
```
ConsumerConfig values:
  session.timeout.ms = 30000
  heartbeat.interval.ms = 10000
  max.poll.interval.ms = 300000
  max.poll.records = 50
  fetch.min.bytes = 1024
  fetch.max.wait.ms = 500
  enable.auto.commit = false
```

---

## 관련 문서

- [[Troubleshooting] P4 — max.poll.records 과다 설정]([Troubleshooting]-P4-Kafka-max-poll-records-과다-설정)
- [[Kafka] Consumer 클러스터링 Phase 1 — 클러스터링 최소 요건]([Kafka]-Consumer-클러스터링-Phase1-최소-요건)
