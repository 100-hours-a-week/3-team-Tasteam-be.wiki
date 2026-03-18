| 항목 | 내용 |
|---|---|
| 문서 제목 | MQ 컨슈머 재처리 · DLQ · pending reclaim 개선 |
| 문서 목적 | Redis Stream consumer group 기반 비동기 소비에서 pending 고착, 재처리, DLQ, 재기동 복구 규칙을 정리한다. |
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.03.10 |
| 최종 수정일 | 2026.03.10 |
| 문서 버전 | v1.0 |

<br />

# MQ 컨슈머 재처리 · DLQ · pending reclaim 개선

## 현재 상태

현재 MQ 소비는 아래 특성을 가진다.

- `ReadOffset.lastConsumed()`로 consumer group 구독
- handler 성공 시에만 ack
- 실패 시 로그만 남김
- 알림 retry 횟수는 인메모리 `retryCountMap`
- pending reclaim worker 없음
- user activity / notification 모두 같은 Redis Stream infra를 공유

## 현재 구현 근거

| 위치 | 현재 구현 | 문제 포인트 |
|---|---|---|
| `RedisStreamMessageQueueConsumer` | `ReadOffset.lastConsumed()`로 구독 후 handler 성공 시에만 ack | 실패 시 pending에 남아도 reclaim이 없음 |
| `RedisStreamMessageQueueConsumer.handleRecord()` | 예외를 warn 로그만 남기고 종료 | 실패 상태를 영속 저장하지 않음 |
| `NotificationMessageQueueConsumer` | `retryCountMap`으로 메모리 내 재시도 횟수 관리 | 재기동, scale-out, consumer 교체에 취약 |
| `NotificationMessageQueueConsumer` | `maxRetries` 초과 시 DLQ publish | "프로세스가 몇 번 봤는가" 기준이지 "메시지가 총 몇 번 실패했는가" 기준이 아님 |
| `consumed_notification_event` 테이블 | `(consumer_group, event_id)`만 저장 | 성공/실패/claim/pending 상태를 표현하지 못함 |

## 현재 상태를 시간축으로 보면

1. Redis Stream에 메시지가 쌓인다.
2. consumer group reader가 `lastConsumed()` 기준으로 읽는다.
3. handler 성공 시 ack 한다.
4. handler 실패 시 ack 하지 않고 로그만 남긴다.
5. pending list에는 남지만 누가 언제 reclaim 할지 규칙이 없다.

이 구조는 "실패를 즉시 막지는 않지만, 오래된 pending을 스스로 치유하지도 못하는" 상태다.

## 문제 지점

### 1. pending 메시지가 고착될 수 있다

ack를 안 한 메시지는 Redis Stream pending list에 남는다. 그런데 reclaim이 없으면 다음 소비자가 그 메시지를 다시 잡지 못할 수 있다.

### 2. retry 상태가 프로세스 메모리에 묶여 있다

알림 consumer는 `messageId -> retryCount` 맵을 메모리에만 둔다.

문제:

- pod restart 시 retry count 초기화
- scale-out 시 instance 간 공유 안 됨
- consumer name 변경 시 상태 이어지지 않음

### 3. DLQ 진입 조건이 불완전하다

메시지가 정말 3회 처리 실패해서 DLQ로 가는지보다, "현재 프로세스에서 3번 예외를 봤는가"에 가깝다.

### 4. user activity도 end-to-end 복구가 완전하지 않다

source outbox는 MQ publish까지는 본다. consumer에서 pending 고착이 나면 최종 저장 누락이 생길 수 있다.

## 실제 장애 시나리오

### 시나리오 A. handler 중간에 pod 종료

1. consumer가 메시지를 읽는다.
2. 비즈니스 처리 도중 pod가 내려간다.
3. ack는 아직 안 됐다.
4. 메시지는 pending list에 남는다.
5. reclaim worker가 없으면 다른 consumer가 그 메시지를 다시 잡지 못할 수 있다.

### 시나리오 B. 같은 메시지가 여러 인스턴스에서 실패

1. 인스턴스 A가 메시지를 읽고 2번 실패한다.
2. 재기동 또는 리밸런싱으로 인스턴스 B가 다시 메시지를 잡는다.
3. `retryCountMap`은 메모리 기반이라 0부터 다시 센다.
4. 실제로는 5번 이상 실패한 메시지도 시스템은 "첫 실패"처럼 취급할 수 있다.

### 시나리오 C. DLQ 기준 왜곡

1. 어떤 메시지가 간헐적으로 실패한다.
2. 동일 메시지가 다른 인스턴스에서 나눠 실패한다.
3. 각 인스턴스 메모리에는 시도 횟수가 분산된다.
4. 결과적으로 DLQ 진입이 늦어지거나, 반대로 특정 인스턴스에서만 빨라질 수 있다.

## 왜 문제인가

| 상황 | 현재 결과 |
|---|---|
| consumer 처리 중 pod 종료 | ack 안 된 pending 메시지 남음 |
| 같은 메시지 반복 실패 | 다른 인스턴스에서 retry count 이어지지 않음 |
| 야간 무인 시간대 장애 | pending만 쌓이고 DLQ나 복구 알람이 늦을 수 있음 |
| Redis Stream consumer group 교체 | 미정리 pending ownership 처리 필요 |

## 목표 상태

- pending 메시지를 다시 claim하는 경로가 있다
- retry count가 저장소에 남는다
- DLQ는 "최대 delivery 시도 초과" 기준으로 간다
- 메시지 처리 상태를 admin 화면과 metric에서 볼 수 있다

## 목표 구조

```mermaid
flowchart LR
    classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
    classDef accent fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:1px
    classDef note fill:#eff6ff,stroke:#60a5fa,color:#1e3a8a,stroke-dasharray:3 2

    A["Redis Stream"]:::primary --> B["consumer group reader"]:::accent
    B --> C["handler"]:::accent
    C -->|"success"| D["ack"]:::primary
    C -->|"fail"| E["delivery state update"]:::accent
    E --> F["next retry"]:::primary
    E --> G["DLQ"]:::primary
    H["pending reclaim worker"]:::accent --> A
    H --> E
```

## 개선안

### 1. inbox / delivery state를 DB에 둔다

현재 `consumed_notification_event`는 멱등성 키만 가진다. 여기에 상태를 확장하거나 별도 테이블을 둔다.

권장 필드:

| 필드 | 용도 |
|---|---|
| `consumer_group` | 어느 group인가 |
| `message_id` | MQ message id |
| `event_id` | business event id |
| `status` | PROCESSING / FAILED / SUCCEEDED / DEAD |
| `attempt_count` | 누적 시도 횟수 |
| `next_retry_at` | 다음 재시도 시각 |
| `last_error` | 마지막 예외 |
| `last_stream_id` | Redis record id |
| `claimed_by` | 현재 consumer |
| `claimed_at` | claim 시각 |

notification은 기존 `consumed_notification_event`를 확장하거나, 별도 `notification_consumer_delivery` 테이블을 추가하는 쪽이 현실적이다. 핵심은 "성공 여부만 있는 멱등 키"에서 "처리 상태를 가진 소비 레코드"로 바꾸는 것이다.

### 2. pending reclaim worker 추가

권장 규칙:

- `idle > 60s` pending 메시지를 reclaim 후보로 본다
- `attempt_count < maxAttempts`면 reclaim 후 재처리
- 초과하면 DLQ로 보낸 뒤 `DEAD`

Redis 기준:

- `XPENDING`으로 후보 수 확인
- `XAUTOCLAIM` 또는 `XCLAIM`으로 ownership 이동

권장 스케줄러 역할:

| 단계 | 동작 |
|---|---|
| 후보 탐색 | stream, group 단위로 idle pending 조회 |
| claim | idle timeout 초과 메시지를 현재 worker로 소유권 이동 |
| 상태 갱신 | DB에 `claimed_by`, `claimed_at`, `attempt_count` 반영 |
| 재처리 | handler 재실행 |
| 종료 | 성공 시 ack, 최대 시도 초과 시 DLQ 후 ack |

### 3. ack 시점을 명확히 한다

원칙:

- handler가 성공하고 DB 상태가 `SUCCEEDED`가 된 뒤 ack
- 실패 시 ack하지 말고 상태만 `FAILED`
- `DEAD`로 이동한 뒤에는 DLQ publish 성공 후 ack

### 4. notification과 user activity에 공통 규칙 적용

notification:

- request consumer
- delivery worker

user activity:

- final store consumer

공통 infra에서 처리 상태 모델을 공유하면 운영 난이도가 크게 내려간다.

공통화가 필요한 이유:

- 알림과 사용자 이벤트 모두 Redis Stream consumer group을 사용함
- failure/pending/reclaim semantics를 두 번 따로 설계하면 운영자가 두 시스템을 별도로 배워야 함
- admin replay, observability, dead-letter triage도 같은 도메인 용어를 써야 함

## 재처리 정책

| 단계 | 기준 | 조치 |
|---|---|---|
| 1차 실패 | 예외 발생 | `FAILED`, `attempt_count +1`, `next_retry_at` 계산 |
| reclaim | `now >= next_retry_at` 또는 idle timeout 초과 | 다른 consumer가 claim |
| 최대 시도 초과 | `attempt_count >= maxAttempts` | DLQ publish 후 `DEAD` |
| 운영 replay | admin 요청 | `FAILED` / `DEAD` 선택 재처리 |

## DLQ 정책

DLQ payload에 원본 payload만 넣지 말고 아래 메타데이터를 같이 둔다.

| 필드 | 용도 |
|---|---|
| `original_topic` | 원본 topic |
| `message_id` | 원본 message id |
| `event_id` | business event id |
| `consumer_group` | 어느 소비자였는가 |
| `attempt_count` | 몇 번 실패했는가 |
| `last_error` | 최종 예외 |
| `failed_at` | DLQ 이동 시각 |

추가 권장 필드:

| 필드 | 용도 |
|---|---|
| `claimed_by` | 어느 consumer가 마지막으로 처리했는가 |
| `claimed_at` | 마지막 claim 시각 |
| `trace_id` | 분산 추적 상관관계 |

## 운영 지표

- `mq.pending.count`
- `mq.pending.oldest.age`
- `mq.claim.count`
- `mq.retry.count`
- `mq.dead.count`
- `mq.handler.success.count`
- `mq.handler.fail.count`

## 구현 순서

1. notification inbox 상태 컬럼 확장 또는 신규 테이블 도입
2. handler 성공/실패 시 DB 상태 업데이트
3. pending reclaim scheduler 추가
4. DLQ payload 메타데이터 확장
5. user activity consumer에도 같은 처리 상태 모델 적용
6. admin 조회 / replay API 보강

구현 우선순위는 notification부터 시작하는 편이 낫다. 현재 partial failure와 retry 왜곡이 더 직접적인 사용자 영향으로 이어지기 때문이다.

## 테스트 포인트

- consumer 중간 종료 후 pending reclaim이 실제로 동작하는가
- retry count가 재기동 후 유지되는가
- 최대 시도 초과 시 DLQ로 정확히 1회 이동하는가
- DLQ publish 실패 시 원본 ack 정책이 안전한가
- 동일 message를 두 consumer가 동시에 claim하지 않는가

## 결정 메모

- Redis Stream을 유지해도 reclaim 규칙이 있어야 운영 가능하다
- Kafka 전환과 별개로 현재 구조에서도 먼저 고쳐야 하는 항목이다

## 같이 볼 문서

- [알림 비동기 파이프라인 단일화 개선]([BE]-알림-비동기-파이프라인-단일화-개선)
- [사용자 이벤트 수집 완결성 개선]([BE]-사용자-이벤트-수집-완결성-개선)
