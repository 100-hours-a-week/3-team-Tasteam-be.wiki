# [Troubleshooting] P7 — OutboxScanner 멀티 인스턴스 중복 발행

> 작성일: 2026-03-19
> 분류: Kafka / Outbox / 분산 시스템
> 심각도: High — 멀티 인스턴스 환경에서 동일 알림이 중복 발행될 수 있음

---

## 문제 요약

`NotificationOutboxScanner.scan()`이 `@Scheduled`로 모든 인스턴스에서 동시 실행된다.
여러 인스턴스가 동일한 outbox 레코드를 동시에 읽어 Kafka에 중복 발행할 수 있다.

---

## 발생 조건

- BE 앱 인스턴스 2개 이상 실행
- 각 인스턴스의 `@Scheduled(fixedDelay=30000)`이 대략 같은 시각에 실행
- `findCandidates()`가 두 인스턴스에서 동일한 outbox 레코드를 반환

---

## 원인 분석

### Outbox 패턴과 중복 발행 위험

```
[인스턴스 A] scan() 시작
  → findCandidates() → [event-1, event-2, event-3] 반환

[인스턴스 B] scan() 시작 (거의 동시)
  → findCandidates() → [event-1, event-2, event-3] 반환 (동일!)

[인스턴스 A] event-1 → Kafka 발행 → markPublished(event-1)
[인스턴스 B] event-1 → Kafka 발행 → markPublished(event-1)
                                     ↑ 이미 발행됐지만 중복 발행됨
```

`findCandidates()`는 `published=false` 레코드를 조회한다.
A가 `markPublished(event-1)`을 완료하기 전에 B가 `findCandidates()`를 실행하면 B도 event-1을 가져온다.

### 왜 지금은 심각하지 않은가 (현재 방어선)

Consumer 측에 `consumed_notification_event` 테이블이 있다:

```sql
INSERT INTO consumed_notification_event (event_id, consumed_at)
VALUES (?, ?)
ON CONFLICT (event_id) DO NOTHING
```

event-1이 중복 발행되어도 Consumer가 두 번째 처리를 시도할 때 이미 `event_id`가 존재하면 처리를 건너뛴다.
즉, **현재도 최종적으로 중복 발송은 되지 않는다.**

### 왜 그럼 분산 Lock이 필요한가

1. **불필요한 Kafka 발행 증가**: 중복 메시지가 Kafka에 들어가면 Consumer가 처리를 시도하고 idempotency 테이블을 확인한 후 버린다. 발행량이 많아지면 Kafka, Consumer 부하가 증가한다.
2. **`markFailed` 오염**: 인스턴스 A가 성공적으로 발행한 event-1을 인스턴스 B가 발행 시도 중 에러가 발생하면 `markFailed(event-1)`이 호출된다. 실제로는 성공한 이벤트가 실패 상태로 기록된다.
3. **모니터링 노이즈**: 중복 발행으로 인한 Consumer DLQ 카운터, 알림 처리 성공률 등이 왜곡될 수 있다.

### 현재 코드의 구조

```
scan() 실행 흐름:
1. findCandidates(batchSize) ← 여러 인스턴스가 동시에 동일 레코드 조회 가능
2. for each payload:
   a. queueEventPublisher.publish()
   b. markPublished() or markFailed()
```

`findCandidates()`와 `markPublished()` 사이에 Gap이 있어 동시 접근 시 중복이 발생한다.

---

## 설계 과정: 중복 방지 방법 후보

### 후보 1: SELECT FOR UPDATE SKIP LOCKED (기각)

```sql
SELECT * FROM notification_outbox
WHERE published = false
ORDER BY created_at
LIMIT 100
FOR UPDATE SKIP LOCKED
```

트랜잭션 내에서 Lock을 걸어 다른 인스턴스가 같은 레코드를 못 가져가게 한다.
PostgreSQL 9.5+에서 지원.

**기각 이유**:
- `findCandidates()`가 별도 트랜잭션이고 `markPublished()`가 또 다른 트랜잭션이다. 두 작업 사이에 Lock을 유지하려면 하나의 트랜잭션으로 묶어야 하는데, Kafka 발행(외부 API)을 트랜잭션 내에서 하는 것은 DB 연결을 오래 붙잡는 문제가 있다.
- 코드 구조 변경이 크다.

### 후보 2: 낙관적 Lock — published 상태 CAS 업데이트 (기각)

발행 전에 `UPDATE notification_outbox SET status='PUBLISHING' WHERE id=? AND status='PENDING'`으로 상태를 선점한다. 업데이트된 행이 0이면 다른 인스턴스가 먼저 선점한 것.

**기각 이유**: 각 레코드마다 UPDATE를 한 번씩 더 실행해야 하고, 배치 처리에서 per-record DB 쿼리가 100번 추가된다.

### 후보 3: Redis 분산 Lock — scan 실행 자체를 인스턴스 1개로 제한 (채택) ✅

스캔 실행 자체를 하나의 인스턴스만 하도록 Lock을 건다.
구현 후보:

| 구현 방법 | 의존성 추가 | 복잡도 |
|---|---|---|
| Redisson | `redisson-spring-boot-starter` 추가 | 낮음 (API 단순) |
| Spring Integration RedisLockRegistry | `spring-integration-redis` 추가 | 중간 |
| StringRedisTemplate SETNX (현재 채택) | **없음** | 낮음 |

`StringRedisTemplate`은 이미 프로젝트에 있다. SETNX + TTL로 충분히 구현 가능하다.

**Lock TTL 결정**:
- scan-delay = 30,000ms (30초)
- TTL = 25,000ms (25초)
- 이유: TTL이 scan-delay보다 짧아야 Lock이 만료되어 다음 주기에 다른 인스턴스가 실행 가능.
  TTL이 너무 짧으면 Lock 중에 만료되어 두 인스턴스가 동시 실행될 수 있다.
  스캔 처리 시간이 100개 × 평균 500ms(Kafka 발행) = 약 50초가 최악이지만,
  실제로는 배치 병렬처리도 아니고 `scan-delay`가 fixedDelay(완료 후 30초 대기)이므로
  25초 TTL이 스캔 시간 내에 만료되더라도 다음 인스턴스가 스캔을 시작하는 것이 큰 문제가 아니다.

---

## 원래 코드 (Before)

**파일**: [NotificationOutboxScanner.java](../app-api/src/main/java/com/tasteam/domain/notification/outbox/NotificationOutboxScanner.java)

```java
@ObservedAsyncPipeline(domain = "notification", stage = "outbox_scan")
@Scheduled(fixedDelayString = "${tasteam.notification.outbox.scan-delay:30000}")
public void scan() {
    List<NotificationRequestedPayload> candidates = outboxService.findCandidates(batchSize);
    if (candidates.isEmpty()) {
        return;
    }
    // 모든 인스턴스가 동일한 candidates를 발행
    ...
}
```

---

## 수정 코드 (After)

**신규 파일**: [OutboxScanLock.java](../app-api/src/main/java/com/tasteam/domain/notification/outbox/OutboxScanLock.java)

```java
@Component
@RequiredArgsConstructor
public class OutboxScanLock {

    private static final String LOCK_KEY = "lock:notification:outbox-scan";
    private static final Duration LOCK_TTL = Duration.ofSeconds(25);

    private final StringRedisTemplate redisTemplate;

    public boolean tryLock() {
        Boolean acquired = redisTemplate.opsForValue()
            .setIfAbsent(LOCK_KEY, "locked", LOCK_TTL);
        return Boolean.TRUE.equals(acquired);
    }
}
```

**파일**: [NotificationOutboxScanner.java](../app-api/src/main/java/com/tasteam/domain/notification/outbox/NotificationOutboxScanner.java)

```java
@ObservedAsyncPipeline(domain = "notification", stage = "outbox_scan")
@Scheduled(fixedDelayString = "${tasteam.notification.outbox.scan-delay:30000}")
public void scan() {
    if (!outboxScanLock.tryLock()) {
        log.debug("다른 인스턴스가 아웃박스 스캔 중. 건너뜁니다.");
        return;
    }
    List<NotificationRequestedPayload> candidates = outboxService.findCandidates(batchSize);
    ...
}
```

---

## 한계 및 주의사항

### Lock 만료 중 이중 실행 가능성

인스턴스 A가 Lock을 잡고 스캔 중에 TTL(25초)이 만료되면 인스턴스 B가 Lock을 잡아 동시에 실행될 수 있다.

완화 방법:
1. 스캔 중 Lock을 갱신(EXPIRE 연장)하는 방식 — 현재는 미구현. 필요 시 추가.
2. Consumer 측 idempotency(`consumed_notification_event`)가 최종 방어선으로 유지됨.

### Redis 장애 시 Fallback

Redis가 연결 불가 상태면 `setIfAbsent()`가 예외를 던진다.
현재 구현에서는 예외가 `scan()` 밖으로 전파되어 스캔 자체가 실행되지 않는다.
이 경우 알림 발행이 중단된다.

운영에서 Redis HA(Sentinel, Cluster)가 설정되어 있으면 단일 장애 내성이 있다.
Redis가 완전히 불가할 때 Lock을 무시하고 스캔을 허용하는 Fallback이 필요하다면 `tryLock()`에 예외 처리 추가:

```java
public boolean tryLock() {
    try {
        Boolean acquired = redisTemplate.opsForValue()
            .setIfAbsent(LOCK_KEY, "locked", LOCK_TTL);
        return Boolean.TRUE.equals(acquired);
    } catch (Exception e) {
        log.warn("아웃박스 스캔 Lock 획득 실패. Redis 연결 오류. Lock 없이 진행합니다.", e);
        return true;  // Fallback: Lock 없이 실행 허용
    }
}
```

현재 코드에는 Fallback이 없다. Redis가 안정적으로 운용되는 환경을 가정한다.

---

## 검증 방법

2개 인스턴스 동시 실행:

```
# 인스턴스 A 로그 (Lock 획득 성공)
알림 아웃박스 스캐너 실행. count=5

# 인스턴스 B 로그 (Lock 획득 실패)
다른 인스턴스가 아웃박스 스캔 중. 건너뜁니다.
```

Redis에서 Lock Key 확인:
```bash
redis-cli get "lock:notification:outbox-scan"
# → "locked"
redis-cli ttl "lock:notification:outbox-scan"
# → 남은 TTL (초)
```

---

## 관련 문서

- [[Kafka] Consumer 클러스터링 Phase 2 — 안정성 강화]([Kafka]-Consumer-클러스터링-Phase2-안정성-강화)
