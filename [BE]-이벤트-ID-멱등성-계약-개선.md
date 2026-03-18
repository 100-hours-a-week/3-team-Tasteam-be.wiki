| 항목 | 내용 |
|---|---|
| 문서 제목 | 이벤트 ID · 멱등성 계약 개선 |
| 문서 목적 | event id 생성 시점, business event와 delivery event 구분, domain event payload 최소 필드를 정리하여 멱등성 계약을 고정한다. |
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.03.10 |
| 최종 수정일 | 2026.03.10 |
| 문서 버전 | v1.0 |

<br />

# 이벤트 ID · 멱등성 계약 개선

## 현재 상태

현재 event id 전략은 경로마다 다르다.

| 경로 | 현재 event id |
|---|---|
| client ingest | 클라이언트가 준 `eventId` |
| group joined activity | mapper에서 `ActivityEvent` 생성 시점에 UUID |
| review created activity | mapper에서 `ActivityEvent` 생성 시점에 UUID |
| notification request | listener에서 `NotificationRequestedPayload` 생성 시점에 UUID |
| notification consumer dedupe | `(consumer_group, event_id)` |
| notification WEB dedupe | `notification.event_id` unique |

## 현재 구현 근거

| 위치 | 현재 구현 | 문제 포인트 |
|---|---|---|
| `ReviewCreatedEvent` | `restaurantId` 하나만 담는 record | business event를 식별하기에 정보가 부족 |
| `ReviewCreatedActivityEventMapper` | mapper 단계에서 `UUID.randomUUID()` 생성 | 같은 리뷰 생성 사실의 재발행을 dedupe하기 어려움 |
| `NotificationDomainEventListener` | `NotificationRequestedPayload` 생성 시 `UUID.randomUUID()` 부여 | business event id와 recipient request id가 섞임 |
| `notification_outbox` | `event_id` unique | recipient/channel 단위 세분화 없이 하나의 id에 많은 의미가 실림 |
| `consumed_notification_event` | `(consumer_group, event_id)` PK | delivery 단위 재시도와 request 단위 멱등성을 분리하지 못함 |
| `user_activity_event`, `user_activity_source_outbox` | `event_id` unique | upstream event id 품질이 낮으면 중복 억제 효과도 약해짐 |

## 지금 계약이 왜 헷갈리는가

현재 `event_id`는 경로에 따라 아래 의미 중 하나가 된다.

- business fact 식별자
- outbox row 식별자
- recipient 단위 notification request 식별자
- consumer dedupe 키

한 식별자가 여러 의미를 동시에 가지면, 재처리 정책을 설계할 때 어느 레벨의 중복을 막는지 계속 헷갈리게 된다.

## 문제 지점

### 1. business event id와 delivery id가 섞여 있다

알림은 "하나의 비즈니스 사실"과 "채널별 전달"이 다르다.

예:

- 비즈니스 사실: 그룹 가입 완료
- 전달: WEB 1건, PUSH 1건, EMAIL 0건

현재는 이 둘을 모두 `eventId` 하나로 다루고 있다.

### 2. random UUID가 너무 늦게 생성된다

listener / mapper 단계에서 UUID를 만들면 같은 business event가 중복 발행될 때 dedupe 근거가 약하다.

### 3. 도메인 이벤트 payload가 빈약한 경우가 있다

대표적으로 `ReviewCreatedEvent`는 `restaurantId`만 가진다.

빠진 정보:

- review id
- member id
- group id / subgroup id
- created at
- event id

이 상태로는 analytics와 idempotency 모두 약하다.

### 4. channel별 멱등성과 event-level 멱등성을 분리하지 못한다

현재 notification에서 `event_id`가 unique라 WEB record는 중복 억제되지만, PUSH/EMAIL 재전송 설계와 연결이 약하다.

## 실제 문제 시나리오

### 시나리오 A. 리뷰 생성 이벤트 재발행

1. 리뷰 생성이 성공했다.
2. 어떤 이유로 `ReviewCreatedEvent`가 다시 오케스트레이터에 들어온다.
3. mapper는 매번 새 UUID를 만든다.
4. downstream은 두 이벤트를 다른 사실로 본다.
5. 결과적으로 동일 리뷰 생성 사실이 analytics에서 2건이 될 수 있다.

### 시나리오 B. 알림 요청과 delivery 구분 부재

1. 그룹 가입 사실 1건이 발생한다.
2. 한 사용자에게 WEB, PUSH 두 채널을 보내야 한다.
3. 현재는 `NotificationRequestedPayload.eventId` 하나로 전체를 대표한다.
4. WEB은 성공, PUSH는 실패해도 event-level 멱등 키는 이미 소비된 상태다.
5. PUSH만 다시 재시도할 구조가 약해진다.

### 시나리오 C. replay 시 상관관계 부족

1. 특정 리뷰 작성 이벤트를 다시 재생하고 싶다.
2. 현재 `ReviewCreatedEvent`에는 `reviewId`, `memberId`, `createdAt`이 없다.
3. 재생 대상이 정확히 어떤 사실인지 식별 근거가 약하다.
4. 운영자가 로그, DB, downstream 데이터를 상호 대조하기 어렵다.

## 왜 문제인가

| 문제 | 영향 |
|---|---|
| random UUID late-binding | 같은 사실 이벤트의 중복 판별 불가 |
| event payload 정보 부족 | correlation, debugging, replay 품질 저하 |
| delivery id 부재 | 채널별 retry와 business dedupe를 함께 다루기 어려움 |
| 계약 불일치 | 문서, 로그, DB 키가 같은 의미를 가지지 않음 |

## 목표 상태

- business event는 불변 `event_id`를 가진다
- delivery는 별도 `delivery_id`를 가진다
- event id는 최초 write boundary에서 생성되고 끝까지 그대로 간다
- domain event 최소 필드가 고정된다

## 권장 계약

### 1. business event envelope

| 필드 | 설명 |
|---|---|
| `event_id` | business event 불변 식별자 |
| `event_type` | `review.created`, `group.member.joined` |
| `aggregate_type` | Review, Group |
| `aggregate_id` | reviewId, groupId |
| `actor_id` | 수행 주체 |
| `occurred_at` | business 시각 |
| `version` | schema version |
| `payload` | 도메인 상세 |

### 2. delivery envelope

| 필드 | 설명 |
|---|---|
| `delivery_id` | channel delivery 식별자 |
| `event_id` | 원본 business event id |
| `recipient_id` | 수신자 |
| `channel` | WEB / PUSH / EMAIL |
| `attempt` | 시도 횟수 |

알림에는 한 단계 더 두는 편이 낫다.

| 레벨 | 의미 |
|---|---|
| `event_id` | business fact: 그룹 가입 완료, 리뷰 생성 완료 |
| `request_id` | recipient 단위 알림 요청 |
| `delivery_id` | recipient + channel 단위 실제 발송 |

## 권장 생성 시점

| 객체 | 생성 시점 |
|---|---|
| `event_id` | 서비스가 비즈니스 상태를 확정하는 순간 |
| `delivery_id` | 채널 delivery row를 만들 때 |

`event_id`는 listener나 scanner에서 새로 만들면 안 된다.

정확히는 아래 경계에서 생성해야 한다.

| 경계 | 예시 |
|---|---|
| 비즈니스 write boundary | 리뷰 row 저장 직후, 그룹 가입 row 저장 직후 |
| recipient fan-out boundary | 알림 요청 생성 시 `request_id` 생성 |
| channel fan-out boundary | delivery row 생성 시 `delivery_id` 생성 |

## 리뷰 생성 이벤트 개선

### 현재

- `ReviewCreatedEvent(restaurantId)`만 존재
- activity mapper가 random UUID를 만든다

### 개선

권장 payload:

| 필드 | 값 |
|---|---|
| `event_id` | review write 트랜잭션에서 생성 |
| `review_id` | 생성된 리뷰 PK |
| `member_id` | 작성자 |
| `restaurant_id` | 음식점 |
| `group_id` | 그룹 |
| `subgroup_id` | 서브그룹 |
| `created_at` | 리뷰 생성 시각 |

이 정보가 있어야:

- analytics 상관관계
- replay 검증
- dedupe
- downstream feature 계산

추가로 `ReviewCreatedEvent`는 현재 레코드가 너무 얇다. 이벤트를 `restaurantId` 하나짜리 신호로 유지하면, 나중에 "정말 같은 리뷰인가"를 식별할 기준이 계속 부족하다.

## 알림 이벤트 개선

### 현재

- listener에서 `NotificationRequestedPayload.eventId` 생성
- recipient 단위 request와 channel delivery가 분리되지 않음

### 개선

- `event_id`: business event id
- `request_id`: recipient 단위 알림 요청 id
- `delivery_id`: channel delivery id

예:

- group join business event: `evt_gj_001`
- member 42 notification request: `req_gj_001_42`
- member 42 WEB delivery: `del_gj_001_42_web`
- member 42 PUSH delivery: `del_gj_001_42_push`

현재 `notification_outbox.event_id` unique 구조는 사실상 `request_id`에 더 가깝다. 이 의미를 문서와 스키마에서 분리하지 않으면 운영 중 계속 용어 혼선이 발생한다.

## 식별자 포맷

포맷은 UUIDv7 또는 ULID 중 하나로 고정하는 편이 낫다.

권장 기준:

- 단순성: UUIDv7
- 정렬성: ULID 또는 UUIDv7
- 외부 노출 최소화: 내부 DB 저장은 raw UUID, 외부 로그는 축약 가능

핵심은 종류보다 "생성 시점이 최초 write boundary인지"다.

## 멱등성 키 설계

| 레벨 | 키 |
|---|---|
| business event | `event_id` |
| recipient request | `(event_id, recipient_id)` |
| channel delivery | `(event_id, recipient_id, channel)` |
| consumer inbox | `(consumer_group, delivery_id)` 또는 `(consumer_group, event_id)` |

권장 해석:

- request consumer는 `(event_id, recipient_id)`로 중복 요청 방지
- channel worker는 `(request_id, channel)` 또는 `(event_id, recipient_id, channel)`로 중복 delivery 방지
- analytics final store는 `event_id`로 business fact 중복 방지

## 구현 순서

1. domain event envelope 필드 표준화
2. `ReviewCreatedEvent`, `GroupMemberJoinedEvent` 등 payload 보강
3. mapper / listener의 random UUID 생성 제거
4. notification request / delivery id 분리
5. unique key / migration 정리

## 테스트 포인트

- 같은 business event를 두 번 publish해도 `event_id` 기준 dedupe 되는가
- 같은 request를 다시 consume해도 channel delivery 중복이 없는가
- review created replay 시 actor / aggregate / occurred_at가 유지되는가
- 로그에서 business event와 delivery를 분리 추적할 수 있는가

## 같이 볼 문서

- [트랜잭셔널 아웃박스 원자성 개선]([BE]-트랜잭셔널-아웃박스-원자성-개선)
- [알림 비동기 파이프라인 단일화 개선]([BE]-알림-비동기-파이프라인-단일화-개선)
- [사용자 이벤트 수집 완결성 개선]([BE]-사용자-이벤트-수집-완결성-개선)
