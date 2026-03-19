# [Troubleshooting] P2 — `transactionIdPrefix` 멀티 인스턴스 Zombie Fence 위험

> 작성일: 2026-03-19
> 분류: Kafka / Producer / Transactional
> 심각도: High — 멀티 인스턴스 배포 시 Producer 강제 종료 위험

---

## 문제 요약

`transactionIdPrefix`가 `"tasteam-tx-"`로 고정되어 있어, 두 인스턴스 이상 배포 시 동일한 `transactional.id`가 브로커에 중복 등록된다.
Kafka 브로커는 동일 `transactional.id`로 새 Producer가 연결되면 이전 Producer를 **Zombie Fence**로 처리하여 강제 종료한다.

---

## 발생 조건

- `MQ_PROVIDER=kafka`
- 앱 인스턴스가 2개 이상 동시 실행
- 두 인스턴스가 동일한 `KAFKA_TX_ID_PREFIX` 환경변수를 공유 (기본값 동일)

---

## Kafka Transactional Producer 동작 원리

```
transactional.id = transactionIdPrefix + 내부시퀀스(0, 1, 2, ...)
```

Spring Kafka의 `DefaultKafkaProducerFactory`는 내부적으로 prefix에 `0`, `1`, ... 을 붙여 스레드별 Producer를 관리한다.

**인스턴스 A**: `tasteam-tx-0`, `tasteam-tx-1`
**인스턴스 B**: `tasteam-tx-0`, `tasteam-tx-1` (동일!)

브로커는 `tasteam-tx-0`이 인스턴스 B에서 연결될 때, 인스턴스 A의 `tasteam-tx-0`을 Zombie로 판단하고 `ProducerFencedException`을 발생시킨다.

```
ProducerFencedException: Producer attempted an operation with an old epoch.
```

결과:
- 인스턴스 A의 트랜잭션 Producer가 강제 종료
- 이후 메시지 발행 불가 (앱 재시작 전까지)

### 왜 "Epoch"인가?

Kafka 브로커는 각 `transactional.id`에 대해 **epoch** 카운터를 관리한다.
새 Producer가 같은 `transactional.id`로 `initTransactions()`를 호출할 때마다 epoch가 1 증가한다.
브로커는 현재 epoch보다 낮은 epoch의 Producer 요청을 모두 거부한다.

```
초기 상태:
  브로커: { "tasteam-tx-0": epoch=0 }

인스턴스 A 기동:
  브로커: { "tasteam-tx-0": epoch=1 }  ← A가 epoch=1로 등록

인스턴스 B 기동:
  브로커: { "tasteam-tx-0": epoch=2 }  ← B가 epoch=2로 갱신
  인스턴스 A의 Producer: epoch=1 → 브로커에서 ProducerFencedException 발생
```

---

## 원래 코드 (Before)

**파일**: [KafkaMessageQueueConfig.java](../app-api/src/main/java/com/tasteam/infra/messagequeue/KafkaMessageQueueConfig.java)

```java
DefaultKafkaProducerFactory<String, String> factory = new DefaultKafkaProducerFactory<>(configs);
factory.setTransactionIdPrefix(properties.getProducer().getTransactionIdPrefix());
// "tasteam-tx-" 고정 → 인스턴스 간 구분 없음
return factory;
```

**파일**: [application.yml](../app-api/src/main/resources/application.yml)

```yaml
producer:
  transaction-id-prefix: ${KAFKA_TX_ID_PREFIX:tasteam-tx-}
  # hostname/pod name 미포함
```

---

## 설계 과정: 어떤 방법을 고려했는가

### 후보 1: 환경변수로 완전히 외부 주입 (기각)

```yaml
transaction-id-prefix: ${KAFKA_TX_ID_PREFIX:tasteam-tx-}
```

운영자가 각 인스턴스마다 서로 다른 `KAFKA_TX_ID_PREFIX`를 주입하면 된다.

**기각 이유**: Pod가 동적으로 생성/삭제되는 Kubernetes 환경에서 각 Pod마다 다른 환경변수를 수동으로 관리하는 것은 현실적이지 않다. 배포 실수로 동일한 prefix가 설정되면 문제가 재발한다.

### 후보 2: UUID 기반 동적 생성 (기각)

```java
factory.setTransactionIdPrefix("tasteam-tx-" + UUID.randomUUID() + "-");
```

앱이 재시작할 때마다 prefix가 달라지므로 절대적으로 고유하다.

**기각 이유**: 앱 재시작마다 브로커의 `__transaction_state` 토픽에 새 `transactional.id`가 누적된다. 오래된 `transactional.id`는 브로커 설정(`transactional.id.expiration.ms`, 기본 7일)에 의해 정리되지만, 자주 재시작하는 환경에서는 브로커 메타데이터가 빠르게 증가한다.

또한 브로커의 zombie fencing 목적 자체가 "이전 인스턴스의 미완성 트랜잭션을 안전하게 정리"하는 것인데, UUID를 쓰면 이전 `transactional.id`와 연결이 끊겨 미완성 트랜잭션 정리가 안 된다.

### 후보 3: Pod/인스턴스 이름 기반 (채택) ✅

```java
String hostname = Optional.ofNullable(System.getenv("HOSTNAME"))
    .orElseGet(() -> InetAddress.getLocalHost().getHostName())
    ...
factory.setTransactionIdPrefix(prefix + hostname + "-");
```

- Kubernetes: Pod 이름(`HOSTNAME` 환경변수)은 Pod 생애 동안 고정되고 클러스터 내에서 고유하다.
- Pod 재시작 시 동일 Pod 이름이 재사용되므로 이전 트랜잭션의 zombie fencing이 올바르게 작동한다.
- 운영자 개입 없이 자동으로 구분된다.

**트레이드오프**: Pod가 삭제되고 동일한 이름으로 재생성되는 경우(StatefulSet 등) 이전 트랜잭션이 fence된다. 이는 정상 동작이며, 의도된 결과다.

---

## 수정 코드 (After)

**파일**: [KafkaMessageQueueConfig.java](../app-api/src/main/java/com/tasteam/infra/messagequeue/KafkaMessageQueueConfig.java)

```java
String hostname = Optional.ofNullable(System.getenv("HOSTNAME"))
    .orElseGet(() -> {
        try {
            return InetAddress.getLocalHost().getHostName();
        } catch (Exception e) {
            return "local";
        }
    })
    .replaceAll("[^a-zA-Z0-9-]", "-")
    .toLowerCase();
String transactionIdPrefix = properties.getProducer().getTransactionIdPrefix() + hostname + "-";
factory.setTransactionIdPrefix(transactionIdPrefix);
log.info("Kafka transactionIdPrefix 설정. prefix={}", transactionIdPrefix);
```

**결과 예시:**

| 환경 | 인스턴스 A `transactional.id` 예시 | 인스턴스 B `transactional.id` 예시 |
|---|---|---|
| Kubernetes | `tasteam-tx-tasteam-api-7d9f8-x4k2p-0` | `tasteam-tx-tasteam-api-7d9f8-m3n1q-0` |
| EC2 | `tasteam-tx-ip-10-0-1-5-0` | `tasteam-tx-ip-10-0-1-8-0` |
| 로컬 | `tasteam-tx-macbook-pro-0` | (단일 인스턴스) |

---

## replaceAll 정규식 선택 근거

Kafka `transactional.id` 허용 문자: `[a-zA-Z0-9._-]`

hostname에 포함될 수 있는 문자 중 허용되지 않는 것:
- `.` → 실제로는 허용되지만, Kafka 내부 토픽 파티셔닝에서 `.`이 특수 처리될 수 있어 `-`로 치환
- `:` → IPv6 주소에 포함 가능 (예: `::1`) → `-`로 치환
- `_` → 허용되지만 hostname 규약에서 쓰이지 않으므로 고려 불필요

결과적으로 `[^a-zA-Z0-9-]`로 허용 집합을 좁게 잡아서 안전하게 처리.

---

## 검증 방법

앱 기동 로그 확인:
```
Kafka transactionIdPrefix 설정. prefix=tasteam-tx-my-hostname-
```

2개 인스턴스를 동시에 기동하고 각 인스턴스 로그에서 서로 다른 prefix를 확인:
```
# 인스턴스 A
Kafka transactionIdPrefix 설정. prefix=tasteam-tx-tasteam-api-7d9f8-x4k2p-

# 인스턴스 B
Kafka transactionIdPrefix 설정. prefix=tasteam-tx-tasteam-api-7d9f8-m3n1q-
```

Kafka CLI로 브로커에 등록된 transactional producer 확인:
```bash
kafka-transactions.sh --bootstrap-server localhost:9092 list
```

---

## 관련 문서

- [[Kafka] Consumer 클러스터링 Phase 1 — 클러스터링 최소 요건]([Kafka]-Consumer-클러스터링-Phase1-최소-요건)
- [Kafka Transactions 공식 문서](https://kafka.apache.org/documentation/#transactions)
