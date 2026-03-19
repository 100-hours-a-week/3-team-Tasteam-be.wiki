# [Troubleshooting] P8 — 토픽 파티션 수와 concurrency 불일치

> 작성일: 2026-03-19
> 분류: Kafka / Consumer / 성능
> 심각도: Medium — 클러스터링 처리량 이점을 활용하지 못함

---

## 문제 요약

`concurrency=1`로 고정되어 파티션 3개 토픽의 메시지를 1개 스레드만 처리한다.
멀티 인스턴스를 배포해도 처리량이 단일 스레드에 묶인다.

---

## 발생 조건

- 토픽 파티션 수: 3 (기본 설정)
- `concurrency=1` (기본값)
- Consumer Group에 여러 인스턴스가 참여

---

## 원인 분석

### Kafka 파티션과 Consumer Thread의 관계

Kafka는 파티션 단위로 Consumer를 배정한다. Consumer Group 내에서 파티션은 정확히 1개의 Consumer(스레드)에만 배정된다.

```
토픽: evt.notification.dispatch.v1 (파티션 3개)

[concurrency=1, 인스턴스 3개]
  인스턴스 A (스레드 1개): 파티션 0
  인스턴스 B (스레드 1개): 파티션 1
  인스턴스 C (스레드 1개): 파티션 2
  → 각 인스턴스의 스레드 1개가 1개 파티션 담당 (효율적)

[concurrency=1, 인스턴스 1개]
  인스턴스 A (스레드 1개): 파티션 0, 1, 2 모두
  → 1개 스레드가 3개 파티션을 순차 처리 (병목)

[concurrency=3, 인스턴스 1개]
  인스턴스 A (스레드 3개): 파티션 0, 1, 2 각각 1개씩
  → 3개 스레드가 병렬 처리 (최적)
```

### concurrency=1의 의미

`ConcurrentMessageListenerContainer`의 concurrency는 이 컨테이너 내의 Consumer 스레드 수다.
`concurrency=1`이면 한 인스턴스에서 1개 스레드만 실행되므로, 인스턴스가 1개일 때 파티션 3개가 모두 이 스레드에 배정된다.

### 파티션 수 > concurrency × 인스턴스 수 시나리오

```
파티션: 3개
concurrency: 1, 인스턴스: 2개 → Consumer 스레드 2개

파티션 0 → 스레드 A-1
파티션 1 → 스레드 B-1
파티션 2 → 스레드 A-1 또는 B-1 (하나에 2개 배정됨)
→ 부하 불균형
```

`concurrency = 파티션 수 = 3`으로 설정하면 인스턴스가 1개일 때도 3개 파티션이 3개 스레드에 분산된다.

### 왜 concurrency=1이 기본값이었는가

Phase 1 당시 Kafka Consumer 안정성 검증 전이었고, 외부 API(FCM/SES) 호출을 포함한 처리 시간이 예측 불가했다. 동시 처리 스레드가 많을수록 외부 API 호출이 병렬화되어 Rate Limit에 걸릴 위험도 있다.

Phase 2에서 FCM/SES 연동이 안정화되고, `max.poll.records=50`으로 처리량을 제한했으므로 concurrency를 늘릴 여건이 됐다.

---

## 원래 코드 (Before)

**파일**: [KafkaMessageQueueProperties.java](../app-api/src/main/java/com/tasteam/infra/messagequeue/KafkaMessageQueueProperties.java)

```java
public static class ConsumerProperties {
    private int concurrency = 1;
    ...
}
```

**파일**: [application.yml](../app-api/src/main/resources/application.yml)

```yaml
consumer:
  concurrency: ${KAFKA_CONSUMER_CONCURRENCY:1}
```

---

## 수정 코드 (After)

**파일**: [KafkaMessageQueueProperties.java](../app-api/src/main/java/com/tasteam/infra/messagequeue/KafkaMessageQueueProperties.java)

```java
public static class ConsumerProperties {
    private int concurrency = 3;  // 파티션 수와 일치
    ...
}
```

**파일**: [application.yml](../app-api/src/main/resources/application.yml)

```yaml
consumer:
  concurrency: ${KAFKA_CONSUMER_CONCURRENCY:3}
```

---

## 주의사항: 운영 중인 토픽의 파티션 추가

운영 환경에서 토픽이 이미 파티션 1개로 생성됐다면 파티션을 추가해야 한다:

```bash
kafka-topics.sh --bootstrap-server <broker>:9092 \
  --alter \
  --topic evt.notification.dispatch.v1 \
  --partitions 3
```

**주의**: 파티션 추가는 취소 불가. 파티션 수는 늘릴 수 있지만 줄일 수 없다.
파티션을 추가하면 기존 메시지의 파티션 배치가 변경되지 않고(기존 파티션에 그대로), 이후 메시지만 새 파티션 포함 3개에 분산된다.

DLQ 토픽은 1개 파티션을 유지한다. DLQ는 처리량보다 보존이 목적이며, P10에서 DLQ 파티션 0 고정으로 이 불일치를 해결했다.

---

## concurrency 값 결정 근거

| concurrency | 동작 | 판단 |
|---|---|---|
| 1 | 인스턴스 당 1 스레드 | 파티션 3개 환경에서 처리량 한계 |
| 3 | 인스턴스 당 3 스레드 = 파티션 수 | **파티션 1:1 매핑, 최적** |
| 6 | 파티션 수 초과 | 초과 스레드는 파티션 없이 idle → 자원 낭비 |

FCM/SES 외부 API Rate Limit 고려:
- FCM은 멀티캐스트를 지원하지 않는 단일 토큰 발송 기준, 초당 수천 건 이상 허용 (공식 문서 기준)
- SES는 계정 기본값 초당 14건 (한국 리전 기준, 상향 요청 가능)
- `concurrency=3` × `max.poll.records=50` = 최대 150개 동시 메시지 → SES Rate Limit과 충돌 가능

**실운영 주의**: SES 발송이 많은 경우 `concurrency=3`이 SES Rate Limit(`TooManyRequestsException`)을 유발할 수 있다. 이 경우 `concurrency=1` 유지 또는 SES sending rate 상향을 AWS에 요청한다.

---

## 검증 방법

`KAFKA_CONSUMER_CONCURRENCY=3` 설정 후 앱 기동:

```bash
kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group cg.notification.processor.v1
```

기대 출력 (인스턴스 1개, concurrency=3):
```
CONSUMER-ID                                  HOST   PARTITION  CURRENT-OFFSET  ...
notification-processor-xxx-0-<uuid>  /ip    0          100
notification-processor-xxx-1-<uuid>  /ip    1          200
notification-processor-xxx-2-<uuid>  /ip    2          150
```

3개 스레드가 파티션 0, 1, 2를 각각 담당하면 정상.

---

## 관련 문서

- [[Kafka] Consumer 클러스터링 Phase 2 — 안정성 강화]([Kafka]-Consumer-클러스터링-Phase2-안정성-강화)
- [[Troubleshooting] P10 — DLQ 파티션 범위 초과]([Troubleshooting]-P10-DLQ-파티션-범위-초과)
