| 항목 | 내용 |
|---|---|
| 문서 제목 | 알림 비동기 아키텍처 전환 - Spring 빈 생성 오류 2건 |
| 문서 식별자 | AP-011-01 |
| 문서 목적 | 해당 트러블슈팅 이슈의 원인과 해결 과정을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.02.28 |
| 최종 수정일 | 2026.02.28 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# 알림 비동기 아키텍처 전환 - Spring 빈 생성 오류 2건

- **발생일**: 2026-02-27
- **관련 브랜치**: `feat/notification-outbox-event-driven`
- **수정 커밋**: `b4a66b1`, `c86b738`

---

## 버그 1: `@Transactional(REQUIRES_NEW)` 위치 오류

### 증상

`NotificationDomainEventListener` 리스너 메서드에 `@Transactional(REQUIRES_NEW)` 적용 — 코드는 정상 컴파일되지만 실제로는 동작하지 않는다.

### 원인 분석

`@TransactionalEventListener(phase = AFTER_COMMIT)`은 도메인 트랜잭션이 **커밋된 이후** 실행된다.
이 시점에는 활성 트랜잭션이 없으며, Spring 이벤트 멀티캐스터가 메서드를 **직접 호출**하므로 CGLIB 프록시를 거치지 않는다.
따라서 리스너 메서드에 붙인 `@Transactional`은 **실제로 동작하지 않는다.**

```java
// ❌ 잘못된 위치 — @Transactional이 무시됨
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT, fallbackExecution = true)
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void onGroupMemberJoined(GroupMemberJoinedEvent event) { ... }
```

### 올바른 설계

`REQUIRES_NEW`는 `NotificationOutboxService.enqueue()`에 위치해야 한다.

```java
// ✅ 올바른 위치
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void enqueue(NotificationRequestedPayload payload) {
    outboxRepository.insertIfAbsent(...);
}
```

이 위치의 의미:

| 호출 컨텍스트 | `REQUIRED` | `REQUIRES_NEW` |
|---|---|---|
| AFTER_COMMIT 리스너 (TX 없음) | 새 TX 시작 | 새 TX 시작 (동일) |
| 활성 TX 내부에서 직접 호출 | 기존 TX에 참여 → 도메인 롤백 시 Outbox도 롤백 | 독립 TX → 도메인 롤백과 무관하게 Outbox INSERT 보존 |

### 수정

- `NotificationDomainEventListener` 리스너 메서드 3개에서 `@Transactional(REQUIRES_NEW)` 제거
- `NotificationOutboxService.enqueue()`에 `@Transactional(propagation = Propagation.REQUIRES_NEW)` 적용

---

## 버그 2: `FcmCircuitBreaker` / `EmailCircuitBreaker` 빈 생성 실패

### 증상

모든 통합 테스트에서 `ApplicationContext failure threshold (1) exceeded` 발생.

```
BeanCreationException: Error creating bean with name 'emailCircuitBreaker':
  Failed to instantiate [EmailCircuitBreaker]: No default constructor found
    Caused by: java.lang.NoSuchMethodException: EmailCircuitBreaker.<init>()
```

### 원인 분석

두 클래스 모두 생성자가 2개였다.

```java
// public 생성자 (Spring 주입용, @Value)
public EmailCircuitBreaker(
    @Value("${tasteam.notification.circuit-breaker.email.failure-threshold:3}") int failureThreshold,
    @Value("${tasteam.notification.circuit-breaker.email.open-duration-seconds:300}") int openDurationSeconds) { ... }

// package-private 생성자 (테스트용, Clock 주입)
EmailCircuitBreaker(int failureThreshold, Duration openDuration, Clock clock) { ... }
```

**Spring Framework 6 (Spring Boot 3.x) 생성자 선택 규칙:**
- 생성자가 **1개**: 자동으로 해당 생성자 사용
- 생성자가 **2개 이상** + `@Autowired` 없음: no-arg 생성자 탐색 → 없으면 `NoSuchMethodException`

package-private 생성자도 리플렉션으로 감지되어 "생성자 2개"로 판단, no-arg 생성자를 찾다가 실패했다.

### 수정

`@Autowired`를 public 생성자에 추가하여 Spring이 주입용 생성자를 명시적으로 선택하게 한다.

```java
@Autowired
public EmailCircuitBreaker(
    @Value("${...}") int failureThreshold,
    @Value("${...}") int openDurationSeconds) { ... }
```

`FcmCircuitBreaker`도 동일하게 적용.

---

## 교훈

1. `@TransactionalEventListener(AFTER_COMMIT)` 메서드에 `@Transactional`을 붙이면 **컴파일은 되지만 동작하지 않는다.** TX 격리가 필요하면 호출되는 서비스 메서드에 적용할 것.
2. Spring Boot 3.x(Spring Framework 6)에서 `@Component` 클래스에 생성자가 2개 이상이면 **반드시 주입용 생성자에 `@Autowired`를 명시**해야 한다.
3. `ApplicationContext failure threshold (1) exceeded`는 단순 런타임 오류가 아니라 **컨텍스트 로딩 자체 실패**일 수 있으므로, `--info` 플래그로 실제 원인을 확인해야 한다.

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.02.28 | Devon.woo - BE | 트러블슈팅 문서 작성 | - |
