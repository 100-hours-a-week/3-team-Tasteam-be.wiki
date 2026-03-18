| 항목 | 내용 |
|---|---|
| 문서 제목 | 트랜잭셔널 아웃박스 원자성 개선 |
| 문서 목적 | 현재 알림/사용자 이벤트 outbox가 엄밀한 transactional outbox가 아닌 지점을 정리하고, 원자성 확보 방향을 설계한다. |
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.03.10 |
| 최종 수정일 | 2026.03.10 |
| 문서 버전 | v1.0 |

<br />

# 트랜잭셔널 아웃박스 원자성 개선

## 현재 상태

현재 구조에서 outbox는 존재한다.

- 알림: `notification_outbox`
- 사용자 이벤트: `user_activity_source_outbox`
- 외부 sink: `user_activity_dispatch_outbox`

문제는 적재 시점이다.

- 그룹/리뷰 도메인 이벤트는 `afterCommit()`에서 publish된다.
- 알림/사용자 이벤트 리스너는 `@TransactionalEventListener(phase = AFTER_COMMIT)`에서 동작한다.
- outbox insert는 그 시점 이후 별도 트랜잭션으로 실행된다.

정리하면 현재 구조는 "커밋 후 outbox 적재"다. strict transactional outbox는 아니다.

## 현재 구현 근거

| 위치 | 현재 구현 | 원자성 관점 해석 |
|---|---|---|
| `GroupEventPublisher` | `TransactionSynchronization.afterCommit()`에서 `publisher.publishEvent(event)` 수행 | 그룹 가입/심사 비즈니스 트랜잭션과 이벤트 publish가 분리됨 |
| `ReviewEventPublisher` | 리뷰 생성 이벤트를 `afterCommit()`에서 publish | 리뷰 저장 성공 후 listener 실패 구간이 남음 |
| `NotificationDomainEventListener` | `@TransactionalEventListener(phase = AFTER_COMMIT)` | notification outbox insert가 원 트랜잭션 바깥에서 실행됨 |
| `NotificationOutboxService.enqueue()` | `@Transactional(propagation = REQUIRES_NEW)` | outbox insert가 별도 트랜잭션이라 business write와 원자적으로 묶이지 않음 |
| `ActivityDomainEventListener` | `@TransactionalEventListener(phase = AFTER_COMMIT)` | 사용자 이벤트 source outbox 적재도 동일한 구조적 한계를 가짐 |
| `UserActivityDispatchOutboxEnqueueHook.afterStored()` | `@Transactional(REQUIRES_NEW)`로 dispatch outbox enqueue | 최종 저장과 외부 sink enqueue 사이에도 후속 실패 구간이 존재 |

## 현재 테이블 계약

이미 아웃박스형 테이블은 준비돼 있다.

| 테이블 | 현재 핵심 컬럼 | 현재 의미 |
|---|---|---|
| `notification_outbox` | `event_id`, `status`, `retry_count`, `next_retry_at`, `last_error` | 알림 요청 발행 상태 보관 |
| `user_activity_source_outbox` | `event_id`, `status`, `retry_count`, `next_retry_at`, `last_error` | 서버 사실 이벤트를 MQ로 넘기기 위한 source outbox |
| `user_activity_dispatch_outbox` | `event_id`, `dispatch_target`, `status`, `retry_count` | 외부 분석 sink(PostHog) 격리를 위한 dispatch outbox |

즉 스키마는 어느 정도 준비돼 있는데, append 시점이 늦어서 strict transactional outbox의 핵심 이점을 아직 다 못 쓰고 있다.

## 어디가 문제인가

| 구분 | 현재 동작 | 남는 빈 구간 |
|---|---|---|
| 알림 | 비즈니스 트랜잭션 커밋 → 이벤트 리스너 실행 → `REQUIRES_NEW`로 outbox insert | 커밋 직후 프로세스 장애 시 outbox row 자체가 없음 |
| 사용자 이벤트 source outbox | 비즈니스 트랜잭션 커밋 → 이벤트 리스너 실행 → source outbox insert | 알림과 동일한 유실 구간 |
| 사용자 이벤트 dispatch outbox | 최종 저장 후 hook에서 별도 트랜잭션 enqueue | 내부 저장은 남지만 외부 sink enqueue는 실패 가능 |

## 왜 문제인가

### 1. dual write 문제가 완전히 해결되지 않는다

outbox가 있다고 해도 business data commit과 outbox insert가 분리돼 있으면, "DB는 성공했는데 이벤트가 없음" 케이스가 남는다.

### 2. 재시도 가능한 구간이 제한된다

현재 재시도는 outbox row가 생성된 이후부터만 가능하다. row가 생성되지 않은 실패는 복구 대상에 들어오지 않는다.

### 3. 운영 관측이 끊긴다

도메인 변경은 일어났는데 outbox row가 없으면, queue trace나 outbox summary로는 원인 추적이 어렵다.

### 4. 설계 문구와 실제 보장 수준이 어긋난다

"outbox 기반 발행 보장"이라고 적더라도 현재 코드는 "listener 실행 이후 발행 보장"에 가깝다.

## 실제 장애 전파 시나리오

### 시나리오 A. 그룹 가입 성공 후 즉시 프로세스 종료

1. 그룹 가입 서비스가 멤버십 row를 commit 한다.
2. `GroupEventPublisher.afterCommit()`가 이제 막 실행될 차례다.
3. 이 시점에 프로세스가 내려가면 `GroupMemberJoinedEvent`는 publish되지 않는다.
4. `NotificationDomainEventListener`도 실행되지 못한다.
5. 결과적으로 `notification_outbox` row가 아예 없다.

운영에서 보이는 현상:

- 그룹 가입 API는 성공 응답
- DB에는 가입 사실이 있음
- 알림 backlog / DLQ / MQ trace에는 아무 흔적이 없음

### 시나리오 B. 리뷰 생성 성공 후 analytics listener 내부 오류

1. 리뷰 row는 commit 된다.
2. `ReviewEventPublisher.afterCommit()`가 `ReviewCreatedEvent`를 발행한다.
3. `ActivityDomainEventListener`가 `AFTER_COMMIT`로 받아 `ActivityEventOrchestrator`를 호출한다.
4. mapper 또는 sink에서 예외가 나면 로그만 남고 종료된다.
5. `user_activity_source_outbox` row가 없거나, 최종 저장까지 가지 못한 상태가 된다.

### 시나리오 C. 최종 저장 성공 후 dispatch outbox enqueue 실패

1. `UserActivityEventStoreService.store()`가 `user_activity_event` insert 성공
2. `UserActivityDispatchOutboxEnqueueHook.afterStored()` 실행
3. 후속 `REQUIRES_NEW` 트랜잭션이 실패하면 내부 저장은 남고 외부 PostHog 전송 enqueue는 없음
4. 운영자는 "내부 저장 성공, 외부 전송 누락" 상태를 별도 추적으로 봐야 한다

## 장애 시나리오

| 시나리오 | 현재 결과 | 운영 영향 |
|---|---|---|
| 그룹 가입 커밋 직후 애플리케이션 crash | 그룹 멤버 row는 존재, 알림 outbox row 없음 | 가입 완료 알림 유실 |
| 리뷰 생성 커밋 직후 listener bean 오류 | 리뷰 row는 존재, source outbox row 없음 | 사용자 이벤트 수집 누락 |
| after-commit 훅 내부 예외 | 비즈니스 요청은 성공 응답 | 장애가 늦게 드러남 |

## 목표 상태

- 비즈니스 상태 변경과 outbox row 생성이 같은 DB 트랜잭션 안에서 끝난다.
- scanner / publisher는 outbox row만 읽는다.
- 재시도 기준은 "outbox row 존재 여부"로 단일화한다.
- `occurred_at`, `event_id`, `aggregate_id`, `event_type`, `payload`가 커밋 시점에 고정된다.

## 목표 구조

```mermaid
flowchart LR
    classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
    classDef accent fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:1px
    classDef note fill:#eff6ff,stroke:#60a5fa,color:#1e3a8a,stroke-dasharray:3 2

    A["도메인 서비스 <br /> 비즈니스 변경"]:::primary --> B["같은 트랜잭션 <br /> outbox append"]:::accent
    B --> C["commit"]:::primary
    C --> D["outbox scanner"]:::accent
    D --> E["MQ publish / direct worker"]:::accent
    E --> F["consumer / channel worker"]:::primary
```

## 개선 방향

### 1. outbox append를 서비스 트랜잭션 안으로 이동

현재:

- `GroupEventPublisher` / `ReviewEventPublisher`가 `afterCommit()`에 publish
- 리스너가 다시 `AFTER_COMMIT`에 outbox 적재

개선:

- 서비스에서 상태 변경 직후 `OutboxAppender.append(...)` 호출
- append는 같은 트랜잭션 안에서 row insert
- 이후 scanner가 비동기 발행 담당

적용 대상 예시:

| 도메인 | 현재 위치 | 옮겨야 할 위치 |
|---|---|---|
| 그룹 알림 | `GroupEventPublisher` -> `NotificationDomainEventListener` | 그룹 가입/심사 서비스 메서드 내부 |
| 리뷰 활동 이벤트 | `ReviewEventPublisher` -> `ActivityDomainEventListener` | 리뷰 생성 서비스 메서드 내부 |
| 채팅 알림 요청 | `ChatNotificationEventListener` | `ChatService.sendMessage()` 내부의 request outbox append |

### 2. 이벤트 publish를 "도메인 이벤트 객체"와 "outbox row"로 분리

도메인 이벤트는 애플리케이션 내부 확장점으로 유지해도 된다. 다만 외부 전송 보장은 outbox row가 책임져야 한다.

권장 분리:

- 내부 도메인 반응: domain event
- 외부 비동기 전달: outbox record

### 3. 공통 outbox 계약 정리

권장 필드:

| 필드 | 용도 |
|---|---|
| `id` | outbox row PK |
| `event_id` | business event 불변 ID |
| `aggregate_type` | Group, Review 등 |
| `aggregate_id` | 원본 aggregate 식별자 |
| `event_type` | `group.member.joined`, `review.created` |
| `payload` | JSON |
| `occurred_at` | business event 시각 |
| `status` | `PENDING`, `PUBLISHED`, `FAILED` |
| `retry_count` | 재시도 횟수 |
| `next_retry_at` | backoff |
| `last_error` | 마지막 실패 사유 |

### 4. dispatch outbox는 "최종 저장 후 외부 전송" 보장으로만 한정

`user_activity_dispatch_outbox`는 성격이 다르다.

- 내부 source of truth가 이미 저장된 뒤
- 외부 sink(PostHog)로 보내는 단계

이 outbox는 strict transactional outbox라기보다 sink isolation 용도다. 이 성격은 유지해도 된다.

단, 이 경우에도 아래는 별도로 문서화해야 한다.

- `user_activity_event` 저장 성공과 dispatch enqueue 실패를 어떤 메트릭으로 볼지
- dispatch outbox enqueue 실패를 재시도 대상으로 둘지
- stored hook 예외를 계속 삼킬 것인지, 운영 알람으로 승격할 것인지

## 알림에 적용할 때

### 현재 문제

- 그룹 가입 성공 후 `notification_outbox` row가 없을 수 있음
- `NotificationOutboxService.enqueue()`가 `REQUIRES_NEW`라 원자성 확보가 안 됨

### 개선안

- 알림 생성 요청을 만드는 시점을 서비스 트랜잭션 내부로 이동
- `notification_outbox` row를 같은 트랜잭션에서 insert
- `NotificationDomainEventListener`는 제거하거나, outbox append를 보조하는 내부 orchestration으로 축소

## 사용자 이벤트에 적용할 때

### 현재 문제

- source outbox가 있어도 리뷰 생성 직후 crash면 row가 없을 수 있음

### 개선안

- `ReviewService.createReview()`에서 리뷰 저장 직후 `ActivityEventFactory`로 event 생성
- 같은 트랜잭션에서 `user_activity_source_outbox` insert
- 별도 listener는 선택 사항으로 줄이거나 제거

## 구현 단계

1. outbox append 인터페이스와 row schema 계약을 확정
2. 알림/사용자 이벤트 각각에 대해 서비스 레벨 append 경로 추가
3. 기존 `AFTER_COMMIT` listener 경로와 병행하는 dual-write 기간 운영
4. 모니터링으로 dual-write 차이 0 확인
5. listener 기반 outbox append 제거

권장 migration 방식:

1. 기존 listener는 그대로 둔 채 서비스 내부 append를 추가한다
2. 같은 business event에 대해 old/new 경로 event 수를 비교하는 비교 metric을 추가한다
3. 차이가 0으로 안정화되면 old listener를 read-only metric 용도로 잠시 남긴다
4. 마지막으로 `afterCommit()` publish와 `AFTER_COMMIT` listener를 제거한다

## 마이그레이션 메모

- 기존 `notification_outbox`, `user_activity_source_outbox`는 재사용 가능
- append 시점만 바꿔도 1차 효과가 큼
- `aggregate_type`, `aggregate_id`, `occurred_at` 보강 컬럼은 추가 가치가 큼

## 검증 포인트

- 비즈니스 트랜잭션 rollback 시 outbox row도 같이 rollback 되는가
- commit 성공 후 scanner 비활성 상태에서도 outbox row는 남는가
- 동일 event id로 append 시 unique 제약이 원하는 수준으로 동작하는가
- 강제 crash 테스트에서 "business row 있음 / outbox row 없음" 케이스가 사라지는가

## 운영 포인트

- `outbox append success/fail` 메트릭 분리
- `outbox pending age max` 알람
- `business write count`와 `outbox append count` 비교 지표 추가

## 의존 문서

- [알림 비동기 파이프라인 단일화 개선]([BE]-알림-비동기-파이프라인-단일화-개선)
- [사용자 이벤트 수집 완결성 개선]([BE]-사용자-이벤트-수집-완결성-개선)
- [이벤트 ID · 멱등성 계약 개선]([BE]-이벤트-ID-멱등성-계약-개선)
