| 항목 | 내용 |
|---|---|
| 문서 제목 | 이벤트 드리븐 아키텍처 설계 |
| 문서 목적 | 이벤트 기반 비동기 처리의 설계 원칙·패턴·구현 기준을 정의하여 개발·리뷰·운영 기준으로 사용한다 |
| 작성 및 관리 | Backend |
| 최초 작성일 | 2026.02.26 |
| 문서 버전 | v1.0 |

> **참고 문서:** 기존 `비동기_아키텍처_테크_스펙.md` (v1.0)은 범용 비동기 파이프라인 기준으로 유지한다. 이 문서는 Analytics 도메인 실전 구현을 통해 검증된 패턴을 추가·통합한다.

# 이벤트 드리븐 아키텍처 설계

---

# **[1] 배경 및 설계 원칙**

## **[1-1] 문서 목적**

`비동기_아키텍처_테크_스펙.md` v1.0은 Kafka 기반 이벤트 파이프라인을 범용 수준으로 정의한다.
Analytics 도메인 구현을 통해 실전 검증된 패턴(이중 Outbox, Circuit Breaker, Hook 체인)이 생겼으며,
비동기 스펙에 없는 구현 갭 항목도 축적되었다. 이를 집대성하여 실제 구현 경험이 반영된 이벤트 드리븐 아키텍처 기준을 정의한다.

<br>

## **[1-2] 설계 원칙**

1. **Outbox 패턴으로 발행 유실 방지** — 이벤트 발행은 DB 트랜잭션과 함께 Outbox 테이블에 먼저 기록하고, 별도 스캐너가 외부로 전송한다.
2. **At-least-once + 멱등성으로 중복 흡수** — 재발행이 발생할 수 있으므로 Consumer는 `eventId` 기반 멱등 처리를 반드시 구현한다.
3. **트랜잭션 경계 명시적 분리 (Hook `REQUIRES_NEW`)** — 도메인 저장 트랜잭션과 후속 Hook 트랜잭션을 분리해 Hook 실패가 원본 저장을 롤백하지 않는다.
4. **장애 격리: Circuit Breaker + 조건부 비활성화** — 외부 Sink 연속 실패 시 Circuit Breaker로 자동 차단하고, 환경별 `@ConditionalOnProperty`로 파이프라인을 선택적으로 활성화한다.
5. **`eventId`는 UUIDv7, 재시도에도 동일 ID 유지** — Producer가 생성하며 재시도·리플레이 시에도 변경하지 않는다.

<br>

## **[1-3] 핵심 목표 (Key Results)**

- **KR 1:** 사용자 응답 경로 p95 지연 300ms 이하 유지
- **KR 2:** consumer lag 1,000 미만 (5분 지속 기준) 유지
- **KR 3:** DLQ 적재율 급증(일 기준) 0회 유지

<br>

## **[1-4] 범위 제외**

- **EOS(Exactly-once):** 특정 브로커 종속성과 운영 난이도로 인해 현 단계 미적용
- **2PC/XA:** 운영 복잡도와 성능 비용이 커서 현 규모에는 부적합
- **CDC 기반 발행:** 스키마/이벤트 의미 재구성 비용이 높아 초기 범위에서 제외

<br>

---

# **[2] 이벤트 분류 및 도메인 매핑**

## **[2-1] 비동기 이벤트 분리 기준**

아래 7개 기준 중 2개 이상 해당되면 비동기 이벤트 후보다. (상세: `비동기_아키책터_이벤트_분리_설계.md`)

| # | 기준 | 판단 질문 |
|---|---|---|
| 1 | 메인 유즈케이스 성공 조건이 아닌가? | 이 작업이 실패해도 요청 자체는 성공 처리 가능한가? |
| 2 | 지연(Latency)에 민감하지 않은가? | 수 초 지연이 허용되는가? |
| 3 | 외부 시스템 의존성이 있는가? | 우리 시스템 밖의 장애 영향을 받는가? |
| 4 | 실패를 재처리할 수 있는가? | 나중에 다시 처리해도 비즈니스 문제가 없는가? |
| 5 | 여러 Consumer가 관심을 가지는가? | 이 사건을 여러 Consumer가 독립적으로 사용해야 하는가? |
| 6 | 트랜잭션 경계가 다른가? | 동일 DB 트랜잭션으로 묶기 어려운가? |
| 7 | 집계·캐시 갱신 성격인가? | 메인 응답이 아닌 후속 집계/캐시 처리인가? |

<br>

## **[2-2] 도메인별 이벤트 목록**

**Main (우선순위 높음)**

| 도메인 | 이벤트 | 비고 |
|---|---|---|
| Notification | `NotificationRequested` | 외부 벤더 의존, 실패 재시도 필수 |
| Review | `ReviewCreated`, `ReviewUpdated`, `ReviewDeleted` | 알림/집계 후속 처리 분리 |
| Member | `MemberWithdrawn` | 토큰 무효화, 연관 데이터 정리 |
| Group | `GroupJoined`, `GroupLeft` | 멤버 카운트 집계, 알림, 캐시 갱신 |
| Subgroup | `SubgroupJoined`, `SubgroupLeft` | 동일 |

**Sub (현재 규모에서 보류 가능)**

| 도메인 | 이벤트 |
|---|---|
| Image | `ImageUploaded` |
| Chat | `ChatMessageCreated` |
| Favorite | `SubgroupFavoriteAdded`, `SubgroupFavoriteRemoved` |
| GroupRequest | `GroupRequestSubmitted`, `GroupRequestReviewed` |

**Analytics 도메인 이벤트 (→ [9] 참조)**

| 트리거 | 생성 이벤트명 |
|---|---|
| `ReviewCreatedEvent` (도메인 이벤트) | `review.created` |
| `GroupMemberJoinedEvent` (도메인 이벤트) | `group.joined` |

<br>

## **[2-3] 이벤트 성격 정리 (멱등성/순서 기준)**

| 이벤트 | 중복 처리(멱등) | 순서 필요 | 비고 |
|---|---|---|---|
| `NotificationRequested` | 필요 | 불필요 | `messageId` 단위 중복 제거 |
| `ReviewCreated` | 필요 | 필요(리뷰 단위) | 동일 `reviewId` 최신 상태만 반영 |
| `ReviewUpdated` | 필요 | 필요(리뷰 단위) | 순서 역전 시 덮어쓰기 위험 |
| `ReviewDeleted` | 필요 | 필요(리뷰 단위) | 삭제 최종 상태 보장 |
| `MemberWithdrawn` | 필요 | 필요(회원 단위) | 탈퇴 이후 후속 처리만 허용 |
| `GroupJoined` | 필요 | 필요(회원/그룹 단위) | 가입/탈퇴 순서 보장 |
| `GroupLeft` | 필요 | 필요(회원/그룹 단위) | 중복 탈퇴는 noop |
| `SubgroupJoined` | 필요 | 필요(회원/하위그룹 단위) | 가입/탈퇴 순서 보장 |
| `SubgroupLeft` | 필요 | 필요(회원/하위그룹 단위) | 중복 탈퇴는 noop |
| `ImageUploaded` | 필요 | 불필요 | 썸네일/메타 생성 재시도 가능 |
| `ChatMessageCreated` | 필요 | 필요(채팅방 단위) | 메시지 순서 보장 필요 |
| `SubgroupFavoriteAdded` | 필요 | 필요(회원/하위그룹 단위) | 추가/삭제 순서 보장 |
| `SubgroupFavoriteRemoved` | 필요 | 필요(회원/하위그룹 단위) | 중복 삭제는 noop |
| `GroupRequestSubmitted` | 필요 | 필요(신청 단위) | 리뷰 이전 제출 이벤트 도착 보장 |
| `GroupRequestReviewed` | 필요 | 필요(신청 단위) | 승인/반려 1회 보장 |

<br>

---

# **[3] 이벤트 Envelope 및 공통 규약**

## **[3-1] 공통 Envelope 스키마**

```json
{
  "eventId": "018f1f5a-6c3a-7a8b-b2b4-8b7c3c9e4a91",
  "eventType": "ReviewCreated",
  "aggregateType": "Review",
  "aggregateId": "review-12345",
  "occurredAt": "2026-01-18T10:30:00Z",
  "producer": "review-service",
  "version": 1,
  "payload": {}
}
```

<br>

## **[3-2] eventId 규약**

- **형식:** UUIDv7 (RFC 9562)
- **Regex:** `^[0-9a-f]{8}-[0-9a-f]{4}-7[0-9a-f]{3}-[89ab][0-9a-f]{3}-[0-9a-f]{12}$`
- **생성 책임:** Producer (Consumer가 생성하지 않는다)
- **불변:** 재시도·리플레이 시에도 동일 `eventId` 유지 (변경 금지)
- **금지:** prefix(`evt_`), uppercase, base64 인코딩, payload 내부 `eventId` 중복 포함

<br>

## **[3-3] Kafka 헤더 (운영 메타데이터, 필수)**

| Header | 타입 | 설명 |
|---|---|---|
| `event-id` | string | Envelope `eventId`와 동일 값 |
| `retry-count` | int | 재시도 횟수 (최초 0) |
| `first-received-at` | string (ISO-8601) | 최초 소비 시각 |

<br>

## **[3-4] Payload 스키마**

기존 `비동기_아키텍처_테크_스펙.md` [3-6] 이벤트 Payload 스키마 정의를 그대로 따른다. (15개 이벤트 Payload)

**Producer 규칙**
- `eventId`는 Producer가 생성하고 절대 변경하지 않는다.
- `occurredAt`은 도메인 트랜잭션 커밋 시각 기준으로 기록한다.
- `aggregateId`는 payload에도 동일 ID를 포함한다.
- Kafka 파티셔닝 키는 `aggregateId`를 사용한다.

<br>

---

# **[4] Outbox 패턴**

## **[4-1] 단일 Outbox (기본 패턴)**

단일 채널(MQ만)로 이벤트를 발행하는 기본 패턴.

**`outbox_event` 테이블**

```sql
CREATE TABLE outbox_event (
  event_id UUID PRIMARY KEY,
  event_type VARCHAR(64) NOT NULL,
  aggregate_type VARCHAR(64) NOT NULL,
  aggregate_id VARCHAR(128) NOT NULL,
  payload JSONB NOT NULL,
  schema_version SMALLINT NOT NULL CHECK (schema_version >= 1),
  status VARCHAR(16) NOT NULL CHECK (status IN ('NEW', 'SENT', 'FAILED')),
  publish_attempts INTEGER NOT NULL DEFAULT 0 CHECK (publish_attempts >= 0),
  last_error TEXT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  published_at TIMESTAMPTZ NULL
);

CREATE INDEX idx_outbox_status_created_at ON outbox_event (status, created_at);
```

- **상태값:** `NEW → SENT / FAILED`
- **Outbox 스캐너:** fixedRate 1초, 배치 100건

<br>

## **[4-2] 이중 Outbox 패턴 (Analytics에서 승격된 범용 패턴)**

**용도:** 하나의 이벤트를 두 채널(MQ 발행 + 외부 Sink 전송)로 독립적으로 보내야 할 때.

| 구분 | Source Outbox | Dispatch Outbox |
|---|---|---|
| 목적 | MQ(Kafka) 발행 보장 | 외부 Sink(PostHog 등) 전송 보장 |
| 상태값 | `PENDING → PUBLISHED / FAILED` | `PENDING → DISPATCHED / FAILED` |
| 재시도 지연 공식 | `NOW() + 2^min(retry, 6) × 10s` (max ≈ 640s) | `NOW() + LEAST(600s, 10s × 2^min(retry, 10))` |
| 스캐너 방식 | fixedDelay 1분 권장 | fixedDelay 1분 권장 |

**이중 Outbox 테이블 설계 기준**

- **PK:** `BIGSERIAL id` (UUID PK 대신 surrogate key)
- **멱등 키:** `event_id UNIQUE` (VARCHAR, max 64)
- **추가 컬럼:** `next_retry_at TIMESTAMPTZ`, `updated_at TIMESTAMPTZ`
- **상태 폴링 인덱스:** `(status, next_retry_at, id)`

**Source Outbox 폴링 쿼리 기준**

```sql
-- 재처리 후보 조회
WHERE status IN ('PENDING', 'FAILED')
  AND (next_retry_at IS NULL OR next_retry_at <= NOW())
ORDER BY id
LIMIT :limit
```

<br>

## **[4-3] 단일 vs 이중 Outbox 선택 기준**

| 조건 | 선택 |
|---|---|
| 단일 채널 (MQ only) | 단일 Outbox |
| 복수 채널 (MQ + 외부 Sink) | 이중 Outbox |
| 채널별 재시도 정책이 달라야 할 때 | 이중 Outbox |

<br>

## **[4-4] 조건부 활성화**

`@ConditionalOnProperty`로 환경별 Outbox 등록 및 스캐너를 비활성화할 수 있다.
기본값 `false` 권장 — 로컬/개발 환경에서 외부 전송을 완전 차단.

```yaml
# 예시 (Analytics)
tasteam:
  analytics:
    posthog:
      enabled: false   # 기본 비활성. true 시 Dispatch Outbox Bean 등록
  message-queue:
    enabled: false     # 기본 비활성. true 시 Source Outbox Kafka 발행 활성
```

<br>

---

# **[5] Hook 체인 패턴**

Analytics 구현에서 검증된 이벤트 저장 후 후속 처리 패턴.

## **개념**

도메인 엔티티 저장 성공 후 `StoredHook` 구현체 체인을 순서대로 실행한다.

```
저장 성공 (UserActivityEventStoreService)
  └→ UserActivityStoredHook 체인
       ├→ UserActivitySourceOutboxService.enqueue(event)   // Source Outbox 등록
       └→ UserActivityDispatchOutboxService.enqueue(event, POSTHOG)  // Dispatch Outbox 등록
```

## **트랜잭션 분리**

- Hook은 `@Transactional(propagation = REQUIRES_NEW)`로 실행한다.
- 원본 저장 트랜잭션과 독립된 별도 트랜잭션으로 실행한다.
- **보장:** Hook 실패가 원본 저장을 롤백하지 않는다.
- **허용된 위험:** 원본 저장 성공 후 프로세스 비정상 종료 시 Hook이 실행되지 않을 수 있다 (Outbox 미등록).

## **예외 처리 정책**

- Hook 예외는 `catch` 후 로그만 출력하고 전파하지 않는다.
- Hook 실패가 API 응답에 영향을 주지 않는다.

## **주의사항**

Hook이 많아질수록 하나의 저장 흐름이 여러 트랜잭션으로 분기한다.
Hook 추가 시 **순서**와 **실패 영향**을 명시적으로 문서화해야 한다.

<br>

---

# **[6] Circuit Breaker 패턴**

외부 Sink(PostHog, 외부 API 등) 연속 실패 시 자동 차단.

## **상태 전이**

```
CLOSED (정상 전송)
  └─[연속 N회 실패]→ OPEN (전송 차단)
                       └─[차단 시간 경과]→ CLOSED (자동 복구)
```

## **파라미터**

| 파라미터 | 설명 | Analytics 적용값 |
|---|---|---|
| `failureThreshold` | OPEN 전환 연속 실패 횟수 | 5회 |
| `openDurationMs` | OPEN 유지 시간 | 60,000ms (1분) |

## **OPEN 중 동작**

- 외부 Sink로의 전송을 전량 스킵한다.
- Dispatch Outbox 레코드는 계속 누적 (`status = PENDING`).
- 차단 시간 경과 후 자동으로 CLOSED 전환, 이후 재처리 재개.

## **적용 위치**

Dispatch Outbox 스케줄러에 주입한다.

```
DSP_SCHED → Circuit Breaker 상태 확인
  ├─ OPEN  → 전송 스킵 (조기 반환)
  └─ CLOSED → findDispatchCandidates() → dispatch → 성공/실패 기록
```

## **구현 참조 (Analytics)**

`UserActivityDispatchCircuitBreaker` — 연속 5회 실패 시 1분 OPEN.

<br>

---

# **[7] Kafka 파이프라인**

## **[7-1] 토픽 네이밍 규칙**

- 메인: `evt.{domain}.v1`
- 재시도: `evt.{domain}.v1.retry-5s`, `evt.{domain}.v1.retry-30s`, `evt.{domain}.v1.retry-5m`
- DLQ: `evt.{domain}.v1.dlq`
- 컨슈머 그룹: `cg.<service>.<purpose>.v1`
- 환경 분리: 환경별 별도 클러스터 사용 (토픽명에 env prefix 사용하지 않음)

<br>

## **[7-2] 메인 토픽 목록**

| 토픽 | 도메인 |
|---|---|
| `evt.notification.v1` | 알림 |
| `evt.review.v1` | 리뷰 |
| `evt.member.v1` | 회원 |
| `evt.group.v1` | 그룹 |
| `evt.subgroup.v1` | 하위그룹 |
| `evt.media.v1` | 이미지/미디어 |
| `evt.chat.v1` | 채팅 |
| `evt.group-request.v1` | 그룹 가입 신청 |
| `evt.activity.v1` | 사용자 행동 Analytics (신규) |

<br>

## **[7-3] Kafka 기본 설정**

| 항목 | 메인 토픽 | retry 토픽 | DLQ 토픽 |
|---|---|---|---|
| 파티션 수 | 6 | 3 | 3 |
| 복제 계수 | 3 | 3 | 3 |
| min.insync.replicas | 2 | 2 | 2 |
| retention | 7일 | 3일 | 30일 |

- producer acks: `all`
- compression.type: `lz4`
- cleanup.policy: `delete`
- max.message.bytes: 262,144 (256KB)

<br>

## **[7-4] 재시도 토픽 분리 방식**

| retryCount | 대상 | 지연 |
|---|---|---|
| 0 | 메인 토픽 | 즉시 |
| 1 | `evt.{domain}.v1.retry-5s` | 5s |
| 2 | `evt.{domain}.v1.retry-30s` | 30s |
| 3 | `evt.{domain}.v1.retry-5m` | 5m |
| ≥ 4 | `evt.{domain}.v1.dlq` | 즉시 |

**지수 백오프 공식:** `delay = min(base * 2^retryCount, maxDelay)` (base: 5s, maxDelay: 10분)

<br>

## **[7-5] 에러 분류**

**재시도 대상 (Recoverable)**
- DB connection timeout
- 외부 API 5xx / timeout
- Kafka produce 실패
- Deadlock / Lock timeout
- 일시적 리소스 부족

**즉시 DLQ 대상 (Non-recoverable)**
- JSON deserialize 실패
- 필수 필드 누락
- 스키마 불일치
- 비즈니스 불변 조건 위반
- 존재하지 않는 엔티티 참조

<br>

## **[7-6] DLQ 메시지 포함 정보**

- 원본 payload + Envelope
- headers (`retry-count` 포함)
- exception class + message
- stack trace
- consumer group / topic / partition / offset
- 발생 시각

<br>

---

# **[8] Inbox 패턴 (Consumer 멱등성)**

## **[8-1] `consumed_event` 테이블**

```sql
CREATE TABLE consumed_event (
  consumer_name VARCHAR(64) NOT NULL,
  event_id UUID NOT NULL,
  processed_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  topic VARCHAR(128) NOT NULL,
  partition INTEGER NOT NULL,
  offset BIGINT NOT NULL,
  retry_count INTEGER NOT NULL DEFAULT 0 CHECK (retry_count >= 0),
  PRIMARY KEY (consumer_name, event_id)
);

CREATE INDEX idx_consumed_processed_at ON consumed_event (processed_at);
CREATE INDEX idx_consumed_event_id ON consumed_event (event_id);
```

<br>

## **[8-2] 처리 흐름**

1. `consumed_event` INSERT 시도 (`consumer_name`, `event_id` 기준)
2. **INSERT 성공** → 비즈니스 로직 처리
3. **Unique 충돌** → 중복 이벤트로 판단, 처리 skip

<br>

## **[8-3] Analytics에서의 차이**

Analytics 도메인은 Inbox 패턴 테이블(`consumed_event`)을 사용하지 않는다.
대신 `user_activity_event.event_id UNIQUE + ON CONFLICT DO NOTHING`으로 멱등성을 처리한다.
(→ [10-2] 미구현 항목 참조)

<br>

## **[8-4] 보관 정책**

| 테이블 | 보관 기간 | 정리 주기 |
|---|---|---|
| `consumed_event` | 30일 | 1일 1회 배치 |
| `outbox_event` (SENT 기준) | 14일 | 1일 1회 배치 |

<br>

---

# **[9] Analytics 도메인 적용 사례**

Analytics 구현이 이 설계서의 패턴을 실제로 적용한 방식을 기록한다.

## **[9-1] 아키텍처 개요**

```
FE (localStorage 큐)
  └→ POST /api/v1/analytics/events
       └→ ClientActivityIngestService (화이트리스트·레이트 제한)
            └→ UserActivityEventStoreService (멱등 저장)
                 └→ UserActivityStoredHook 체인
                      ├→ UserActivitySourceOutboxService.enqueue()
                      │    └→ user_activity_source_outbox (Kafka 발행용)
                      └→ UserActivityDispatchOutboxService.enqueue(POSTHOG)
                           └→ user_activity_dispatch_outbox (PostHog 전송용)

Source Outbox Replay → Kafka (evt.activity.v1)
Dispatch Outbox Dispatcher → PostHog HTTP API
```

도메인 이벤트 경로:

```
ReviewCreatedEvent / GroupMemberJoinedEvent
  └→ ActivityDomainEventListener (@TransactionalEventListener, AFTER_COMMIT)
       └→ ActivityEventOrchestrator → ActivityEventMapperRegistry
            └→ UserActivityEventStoreService (동일 저장 흐름)
```

<br>

## **[9-2] 이중 Outbox 적용**

| Outbox | 테이블 | 목적 |
|---|---|---|
| Source Outbox | `user_activity_source_outbox` | Kafka `evt.activity.v1` 발행 |
| Dispatch Outbox | `user_activity_dispatch_outbox` | PostHog HTTP 전송 |

두 Outbox 모두 저장 성공 직후 Hook 체인에서 동시 등록한다.

<br>

## **[9-3] Circuit Breaker 적용**

- 구현체: `UserActivityDispatchCircuitBreaker`
- 연속 5회 실패 → 1분 OPEN
- OPEN 중: Dispatch Outbox 전송 전량 스킵
- 차단 시간 경과 후 자동 CLOSED

<br>

## **[9-4] 조건부 활성화**

| 파이프라인 | 활성 조건 | 기본값 |
|---|---|---|
| PostHog Dispatch 파이프라인 | `tasteam.analytics.posthog.enabled=true` | false |
| Kafka Source 파이프라인 | `tasteam.message-queue.enabled=true` | false |

기본값 `false` — 로컬/개발 환경에서 외부 전송 완전 차단.

<br>

## **[9-5] fixedDelay 스캐너**

Outbox 스캐너에 `fixedRate 1초` 대신 `fixedDelay 1분`을 적용한다.
이전 배치가 완료된 후 1분 대기 후 다음 배치를 시작하므로 처리 중 중복 실행을 방지한다.

<br>

## **[9-6] 이벤트 카탈로그 참조**

Analytics 수집 이벤트 목록 및 속성 상세: `분석(Analytics)_테크스펙.md` [3-4]

<br>

---

# **[10] 미구현 항목 추적**

설계 문서에 정의되어 있으나 Analytics 도메인에 아직 구현되지 않은 항목.
구현 완료 시 해당 항목을 삭제하고 변경이력에 반영한다.

<br>

## **[10-1] DLQ 격리 미구현 (Analytics)**

파이프라인에 `DLQ 상당`으로 표기된 케이스의 실제 동작:

| 구분 | 설계 의도 | 실제 동작 |
|---|---|---|
| Source Outbox `retry_count > 6` | DLQ 상당 (격리) | 별도 상태 전환 없음. `status=FAILED`로 지수 백오프 최대값(≈640s) 고정 후 계속 폴링 |
| Dispatch Outbox `retry_count > 10` | DLQ 상당 (격리) | 동일. `next_retry_at = NOW() + 600s` 고정 후 재시도 무한 반복 |

실질적 DLQ(격리 상태 전환 또는 별도 테이블) 미구현.
운영 중 고재시도 레코드 식별은 `retry_count`로 수동 조회해야 한다.

<br>

## **[10-2] Inbox 패턴 미구현 (Analytics)**

비동기 스펙은 Consumer 측 중복 방지를 위한 `consumed_event` 테이블(Inbox Pattern)을 정의한다.
Analytics 도메인에는 해당 테이블이 없으며, 멱등성은 `user_activity_event.event_id UNIQUE + ON CONFLICT DO NOTHING`으로만 처리한다.

<br>

## **[10-3] Source Outbox → Kafka 연동 미완 (Analytics)**

- `user_activity_source_outbox` 테이블 및 `UserActivityReplayService` 구현됨
- `UserActivityMessageQueuePublisher` 구현됨, `tasteam.message-queue.enabled=true` 기본 미활성
- `evt.activity.v1.retry-*`, `evt.activity.v1.dlq` 토픽 구독/발행 로직 미구현

<br>

## **[10-4] eventId UUIDv7 규약 미적용 (Analytics 클라이언트 이벤트)**

비동기 스펙은 `eventId`를 UUIDv7(RFC 9562) 형식으로 강제한다.
클라이언트 이벤트의 `eventId`는 UUID v4 예시 기준으로 문서화되어 있으며, 서버 측 형식 강제 검증이 없다.

<br>

---

# **[11] 모니터링 및 운영**

## **[11-1] 핵심 지표**

| 지표 | 설명 |
|---|---|
| Consumer lag | 브로커 소비 지연 |
| Failure rate | `consumer_failed_total / consumer_processed_total` |
| DLQ rate | DLQ 토픽 적재 속도 |
| DLQ backlog | DLQ 누적 메시지 수 |

<br>

## **[11-2] 알람 기준**

**Lag Alert**
- `lag ≥ 1,000`이 5분 지속 OR 처리 지연 `≥ 2분`

**Failure Rate Alert** (window: 5분, processed_total ≥ 100)

| 단계 | 조건 |
|---|---|
| Warning | `failure_rate ≥ 1%` |
| Critical | `failure_rate ≥ 5%` OR (`failure_rate ≥ 2%` AND `increase_vs_1h_avg ≥ 3x`) |

**DLQ Rate Alert** (window: 5분)

| 단계 | 조건 |
|---|---|
| Warning | `≥ 10 msg/min` |
| Critical | `≥ 50 msg/min` OR `≥ 5x 1h baseline` |

**DLQ Backlog Alert**
- `backlog ≥ 1,000` AND `age_of_oldest_message ≥ 30분`

<br>

## **[11-3] 운영 기준**

- **기본 스캐너:** fixedRate 1초, 배치 100건 (단일 Outbox 기준)
- **부하 조정:** fixedDelay 1분 (이중 Outbox, 외부 Sink 연동 시)
- **Outbox 발행 실패:** `publish_attempts` 증가, 임계 초과 시 `FAILED` 전환 후 알람
- **payload 최대 크기:** 256KB 초과 시 외부 스토리지 참조로 분리
- **파티셔닝:** `aggregateId` 기준 (핫 파티션 발생 시 파티션 키 분산 검토)

<br>

## **[11-4] 보안 / PII**

- 전송 구간 TLS 적용
- Payload PII 최소화 (식별자 토큰화/해시 대체)
- 로그 PII 마스킹, 원문 저장 금지
- 토픽/큐 권한 분리, 최소 권한 원칙

<br>

---

# **[12] 테스트**

## **필수 시나리오**

| 테스트 대상 | 검증 내용 |
|---|---|
| eventId UUIDv7 포맷 검증 | Producer 생성 eventId가 regex를 통과하는지 |
| retry-count 헤더 증가 | 재시도 시 `retry-count` 헤더가 1씩 증가하는지 |
| retry 토픽 라우팅 | retryCount 값에 따라 올바른 retry 토픽으로 라우팅되는지 |
| DLQ 이동 조건 | retryCount ≥ 4 시 DLQ로 이동하는지 |
| Hook REQUIRES_NEW 격리 | Hook 실패 시 원본 저장이 롤백되지 않는지 |
| Circuit Breaker OPEN | 연속 5회 실패 후 전송 스킵되는지 |
| Circuit Breaker 복구 | 1분 경과 후 자동 CLOSED 전환 후 전송 재개되는지 |
| 이벤트 중복 재발행 | 동일 eventId 재발행 시 Consumer가 중복 스킵하는지 |

<br>

---

# **[13] 변경이력**

| 버전 | 일자 | 작성자 | 변경 내역 |
|---|---|---|---|
| v1.0 | 2026.02.26 | Tasteam BE | 문서 초안. 기존 비동기 스펙 + Analytics 실전 패턴 통합 |
