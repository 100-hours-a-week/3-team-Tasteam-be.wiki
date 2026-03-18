# 비동기 아키텍처 초안 (1) 비동기 작업 후보

소/중규모 운영 기준으로, 사용자 응답 경로에서 분리할 필요가 큰 작업만 추린다.

## Main

1. 알림 발송(푸시/이메일/앱내)
   - 이벤트: `NotificationRequested`
   - 이유: 외부 벤더 의존/지연/재시도 필요, 사용자 응답 경로에서 분리

2. 리뷰 생성/수정/삭제 후속 처리
   - 이벤트: `ReviewCreated`, `ReviewUpdated`, `ReviewDeleted`
   - 이유: 알림 발송/간단 집계 등 즉시 처리에 불필요한 후속 작업 분리

3. 회원 탈퇴 후속 처리
   - 이벤트: `MemberWithdrawn`
   - 이유: 토큰 무효화, 연관 데이터 정리/비활성화

4. 그룹 가입/탈퇴 후속 처리
   - 이벤트: `GroupJoined`, `GroupLeft`, `SubgroupJoined`, `SubgroupLeft`
   - 이유: 멤버 카운트 집계, 알림, 캐시 갱신

## Sub

1. 이미지 업로드 후속 처리
   - 이벤트: `ImageUploaded`
   - 이유: 썸네일 생성, 메타 검증, CDN 동기화

2. 채팅 메시지 저장 후 fan-out 처리
   - 이벤트: `ChatMessageCreated`
   - 이유: 읽음 상태/알림/푸시 분리, Redis Stream 소비자 처리

3. 하위그룹 찜 집계
   - 이벤트: `SubgroupFavoriteAdded`, `SubgroupFavoriteRemoved`
   - 이유: 간단 통계/추천 피처 업데이트용

4. 그룹 생성 신청 후속 처리
   - 이벤트: `GroupRequestSubmitted`, `GroupRequestReviewed`
   - 이유: 운영자 알림/신청 결과 통지 분리

---

# 이벤트 성격 정리

멱등성과 순서 보장은 대부분 필요하지만, **순서 기준(엔티티 단위)과 중복 처리 전략**이 다르다.

| 이벤트 | 중복 처리(멱등) | 순서 필요 | 비고 |
|---|---|---|---|
| `NotificationRequested` | 필요 | 불필요 | `messageId` 단위 중복 제거, 벤더 실패 시 재시도 큐 필요 |
| `ReviewCreated` | 필요 | 필요(리뷰 단위) | 동일 `reviewId` 기준 최신 상태만 반영 |
| `ReviewUpdated` | 필요 | 필요(리뷰 단위) | 업데이트 순서가 뒤바뀌면 최신 필드 덮어쓰기 위험 |
| `ReviewDeleted` | 필요 | 필요(리뷰 단위) | 삭제는 최종 상태 보장 필요 |
| `MemberWithdrawn` | 필요 | 필요(회원 단위) | 탈퇴 이후 후속 처리만 허용, 재가입 플로우와 충돌 방지 |
| `GroupJoined` | 필요 | 필요(회원/그룹 단위) | 가입/탈퇴 순서 보장, 중복 가입 무시 |
| `GroupLeft` | 필요 | 필요(회원/그룹 단위) | 중복 탈퇴는 noop 처리 |
| `SubgroupJoined` | 필요 | 필요(회원/하위그룹 단위) | 가입/탈퇴 순서 보장 |
| `SubgroupLeft` | 필요 | 필요(회원/하위그룹 단위) | 중복 탈퇴는 noop 처리 |
| `ImageUploaded` | 필요 | 불필요 | 썸네일/메타 생성은 재시도 가능 |
| `ChatMessageCreated` | 필요 | 필요(채팅방 단위) | 메시지 순서 보장 필요, 동일 메시지 중복 방지 |
| `SubgroupFavoriteAdded` | 필요 | 필요(회원/하위그룹 단위) | 추가/삭제 순서 보장 |
| `SubgroupFavoriteRemoved` | 필요 | 필요(회원/하위그룹 단위) | 중복 삭제는 noop 처리 |
| `GroupRequestSubmitted` | 필요 | 필요(신청 단위) | 리뷰(승인/반려) 이전에 제출 이벤트 도착 보장 |
| `GroupRequestReviewed` | 필요 | 필요(신청 단위) | 중복 처리 방지, 승인/반려 1회 보장 |

---

# MQ/비동기에서 신경써야 할 점

- **멱등성 키 설계:** `eventId`/`messageId`/도메인 키 조합으로 중복 소비 방지
- **순서 보장 범위:** 엔티티 단위(예: `reviewId`, `chatRoomId`)로 파티셔닝/컨슈머 라우팅
- **재시도 정책:** 즉시 재시도 횟수/백오프, 실패 시 DLQ로 이동 기준 명확화
- **가시성/모니터링:** 처리 지연(lag), 실패율, DLQ 적재량 모니터링
- **처리 시간 제한:** 장기 작업은 워커 분리, 타임아웃/서킷브레이커 적용
- **중복/유실 대비:** at-least-once 기준에서 중복 허용 설계, 유실 검증 로깅
- **역압/버퍼링:** 생산 속도와 소비 속도 불균형에 대한 스로틀링/큐 적재 전략
- **메시지 스키마 관리:** 스키마 버전/호환성(서버-클라이언트) 정책 수립
- **오프셋/ACK 전략:** 처리 완료 후 커밋, 리밸런싱 시 재처리 범위 통제
- **리플레이 전략:** 장애 복구/재처리 시 범위·순서·중복 처리 기준 정의
- **메시지 크기/압축:** 최대 크기 제한, 대용량 페이로드는 외부 스토리지 분리
- **보안/PII:** 민감 데이터 마스킹/암호화, 전송/저장 정책

---

# 논의된 내용 체크리스트

- [x] Outbox/Inbox 패턴 적용 범위 확정
- [x] eventId 발급 규칙(형식/시점/정렬) 고정
- [x] 멱등성 키/중복 처리 방식 결정
- [x] 순서 보장 범위(엔티티 키)와 파티셔닝 기준 확정
- [x] 재시도/백오프/DLQ 정책 수치화
- [x] 리플레이 전략(범위/순서/중복 처리) 정의
- [x] 오프셋/ACK 커밋 시점 합의
- [x] 역압/버퍼링 전략(스로틀링/스케일링) 결정
- [x] 스키마 버전/호환성 정책 수립
- [x] 메시지 크기 제한/압축/대형 페이로드 분리 기준
- [x] 모니터링 지표(lag/실패율/DLQ)와 알람 기준 확정
- [x] 보안/PII 처리 정책 확정

---

# 스키마 버전/호환성 정책(요약)

- **버전 필드:** 이벤트 payload에 `schemaVersion` 포함
- **호환 규칙:** 필드 추가는 허용, 삭제/이름 변경은 단계적 폐기
- **기본값:** 신규 필드는 기본값을 제공해 구버전 소비자 보호
- **배포 순서:** Consumer 업데이트 → Producer 업데이트 순으로 진행

---

# 보안/PII 처리 정책(요약)

- **PII 최소화:** 이벤트 payload에는 식별 가능한 개인정보 최소 포함
- **토큰화:** 필요 시 식별자는 토큰/해시로 대체
- **암호화:** 전송 구간 TLS, 저장 시 암호화(브로커/스토리지 기준)
- **마스킹/로깅:** 로그에는 PII 마스킹, 원문 저장 금지
- **접근 제어:** 토픽/큐 권한 분리, 최소 권한 원칙 적용

---

# 추가 제안(미논의 항목)

- **토픽/큐 네이밍 규칙:** 도메인/환경/버전 포함 규칙
- **보관/삭제 정책:** retention/compaction 기준과 보존 기간
- **Poison 메시지 분리:** 반복 실패 메시지 자동 격리 기준
- **운영 절차:** DLQ 리플레이 승인 프로세스/런북
- **용량 계획:** 파티션 수/컨슈머 수 산정 기준
- **가용성/복구:** 브로커 장애 대비, 복제 수/DR 전략
- **관찰성 연동:** 분산 트레이싱/로그 상관관계(messageId)
- **권한/접근 제어:** 토픽 ACL/네임스페이스 분리

---

# DLQ/재시도 정책(구현 방식)

## DLQ 구성

- DLQ는 **별도 큐/토픽**으로 분리한다.
- 목적: 실패 메시지를 본 큐에서 격리해 원인 분석/재처리/알림을 수행한다.
- DLQ 메시지는 재시도 한도를 초과한 “실패 메시지”만 들어간다.

## DLQ 메시지 활용

- **원인 분석:** 스키마 불일치/데이터 누락/외부 장애 원인 파악
- **수동 재처리:** 수정 후 재발행(리플레이)
- **자동 분류/알림:** 특정 에러 유형은 즉시 운영 알림
- **품질 모니터링:** 실패 패턴/빈도 추적

## 재시도 흐름

1. Consumer 처리 실패
2. 메시지에 `retryCount` 증가
3. `retryCount < MAX`이면 retry 큐로 재발행(또는 지연 후 재처리)
4. `retryCount >= MAX`이면 DLQ로 이동

## 재시도 횟수 제한 방식

- 메시지 헤더/메타에 `retryCount`를 저장
- Consumer가 실패 시 `retryCount + 1`로 재발행
- MAX 초과 시 DLQ로 라우팅

## Redis Streams 예시(개념)

- `stream:main` → 처리 실패 시 `stream:retry`로 이동(`retryCount++`)
- `stream:retry`에서 지연 재처리(스케줄러/워커)
- `retryCount` 초과 시 `stream:dlq`로 이동

## Kafka 예시(개념)

- `topic.main` → 실패 시 `topic.retry`로 재발행(`retryCount++`)
- `topic.retry` 소비 실패가 반복되면 `topic.dlq`로 이동

---

# 비동기 아키텍처 설계(Outbox + eventId + Consumer DB 멱등성)

## 핵심 아이디어

- **Outbox Pattern**으로 DB 트랜잭션과 이벤트 발행을 원자적으로 묶는다.
- **eventId**를 모든 이벤트에 부여하고, Consumer가 **소비 이력 테이블**에 기록해 중복 처리를 차단한다.
- Broker는 **at-least-once**로 운용하고, 중복 처리를 멱등성으로 흡수한다.
- Consumer 측 `consumed_event` 방식은 **Inbox Pattern**으로 간주한다.

## 현재 적용/운영 방식(소/중규모 기준)

- **멱등성:** `eventId` 기반으로 `consumed_event`(Inbox) UNIQUE 처리, 중복 소비는 skip
- **재처리 메커니즘:** `retryCount` 증가 방식으로 retry 큐 운영, MAX 초과 시 DLQ 이동
- **큐/토픽 모니터링:** consumer lag/처리 실패율/DLQ 적재량을 모니터링 대상 지표로 설정
- **DLQ:** 별도 큐/토픽으로 분리해 원인 분석 및 수동/자동 재처리
- **메시지 유실 방지:** Outbox로 발행 유실 방지 + at-least-once 소비 + 중복 허용 설계
- **알람 정책:** 실패율 급증, DLQ 적재량 급증, lag 임계치 초과 시 알람

## eventId 발급 방식

- 형식: `evt_{도메인}_{시각}_{UUID}`
  - 예: `evt_review_20260201T123456Z_6f8c2c3a`
- 발급 시점: **도메인 트랜잭션 내**에서 생성 후 `outbox_event.event_id`에 저장
- 규칙: 전역 유일(ULID/UUIDv7 권장), 시간순 정렬이 필요하면 ULID 사용

## 전체 흐름(요약)

1. 도메인 트랜잭션에서 비즈니스 데이터 변경 + `outbox_event` insert
2. Outbox Publisher가 미발행 이벤트를 MQ로 publish
3. Consumer는 처리 전 `consumed_event`에 `eventId` 삽입 시도
4. 삽입 성공 시 업무 처리, 실패(중복) 시 skip
5. 처리 실패 시 재시도, 임계 실패는 DLQ로 이동

## Mermaid(전체 처리 흐름)

```mermaid
flowchart TD
  A[API/서비스 요청] --> B{DB 트랜잭션}
  B --> C[도메인 데이터 저장]
  B --> D[outbox_event 저장 eventId type payload]
  B --> E[트랜잭션 커밋]

  E --> F[Outbox 발행자 1초 주기 배치 100]
  F --> G[outbox_event 조회 status NEW]
  G --> H[메시지 큐 발행 main stream topic]
  H --> I[outbox_event 상태 SENT]

  H --> J[Consumer 처리]
  J --> K{Inbox consumed_event 삽입 시도}
  K -->|중복| L[ACK/스킵]
  K -->|최초| M[비즈니스 후속 처리]

  M --> N{성공 여부}
  N -->|성공| O[ACK]
  N -->|실패| P[retryCount + 1]

  P --> Q{retryCount <= 3?}
  Q -->|Yes| R[Retry 큐로 재발행 지수 백오프 1s 5s 60s]
  Q -->|No| S[DLQ로 이동]

  R --> J

  S --> T[DLQ 분석/알림/리플레이]

  subgraph 모니터링 알람
    U[lag 실패율 DLQ 적재량]
    V[알람 lag 1000 5분 or 지연 2분]
  end
  J --> U
  U --> V

%% 레이어/역할 기반 색상
classDef layerClient fill:#E3F2FD,stroke:#1D4ED8,color:#0F172A,stroke-width:1.2px;
classDef layerApi fill:#ECFDF3,stroke:#16A34A,color:#0F172A,stroke-width:1.2px;
classDef layerService fill:#FFF7ED,stroke:#EA580C,color:#0F172A,stroke-width:1.2px;
classDef layerData fill:#FEF2F2,stroke:#DC2626,color:#0F172A,stroke-width:1.2px;
classDef layerExternal fill:#F8FAFC,stroke:#475569,color:#0F172A,stroke-width:1.2px;
classDef layerDecision fill:#FFF1F2,stroke:#E11D48,color:#0F172A,stroke-width:1.2px;
classDef layerCore fill:#F1F5F9,stroke:#334155,color:#0F172A,stroke-width:1.2px;
class C,E layerClient;
class A layerApi;
class J,L,M,U,V layerService;
class D,F,G,H,I,O,P layerData;
class R,S,T layerExternal;
class B,K,N,Q layerDecision;

linkStyle default stroke:#64748B,stroke-width:1.1px;
```

## 데이터 구조(요약)

- `outbox_event`
  - `event_id`(PK), `event_type`, `aggregate_id`, `payload(JSON)`, `status`, `created_at`, `published_at`
- `consumed_event`
  - `event_id`(PK), `consumer_name`, `processed_at`

### 이벤트 데이터 저장 방식

- **저장소:** RDB 테이블(Outbox) 사용

---

# MQ에서 자주 쓰는 전략들 (Outbox 외)

아래는 **중복/유실/순서/일관성**을 다루기 위한 대표 전략들이다. 각 전략은 **트레이드오프**가 있으므로 운영 규모/요구 일관성에 맞춰 조합한다.

## 1. 트랜잭셔널 메시징(2PC/XA)

- **개념:** DB 트랜잭션과 MQ 발행을 분산 트랜잭션으로 묶는다.
- **장점:** 단일 원자성 보장.
- **단점:** 성능 저하, 운영 복잡도 높음, 일부 MQ만 지원.
- **적합:** 강한 일관성이 필수이고 트래픽이 크지 않은 경우.

## 2. CDC(Change Data Capture) 기반 발행

- **개념:** DB의 binlog/WAL을 읽어 이벤트를 생성해 MQ로 발행.
- **장점:** 애플리케이션 코드 변경 최소화, 누락 방지에 유리.
- **단점:** 스키마 변경/이벤트 설계 난이도, 이벤트 의미 재구성 필요.
- **적합:** 여러 서비스가 같은 DB 변경을 구독해야 하는 경우.

## 3. Inbox Pattern(Consumer 멱등성)

- **개념:** Consumer가 메시지를 처리하기 전에 **소비 이력 테이블**에 기록해 중복을 방지.
- **장점:** at-least-once 환경에서 중복 안전.
- **단점:** 추가 저장소/인덱스 비용, 처리 지연 증가.
- **적합:** 재처리/중복 가능성이 높은 작업.

## 4. 메시지 키 파티셔닝(순서 보장)

- **개념:** 엔티티 키(`reviewId`, `chatRoomId`) 기준으로 파티션을 고정해 순서를 보장.
- **장점:** 엔티티 단위 순서 안정.
- **단점:** 핫 파티션 위험, 부하 분산 제약.
- **적합:** 순서가 중요한 이벤트 스트림.

## 5. Dedup Store(중복 제거 저장소)

- **개념:** 메시지 ID를 별도 저장소(예: Redis/DB)에 기록해 중복을 제거.
- **장점:** Consumer 로직 단순화.
- **단점:** 저장소 장애 시 리스크, TTL/정합성 관리 필요.
- **적합:** 단순 멱등 처리로는 부족한 경우.

## 6. Exactly-once 처리(Kafka EOS 등)

- **개념:** 브로커/프로듀서/컨슈머가 트랜잭션으로 메시지 처리와 커밋을 묶는다.
- **장점:** 중복/유실을 강하게 제어.
- **단점:** 특정 MQ 종속, 운영 난이도 높음.
- **적합:** Kafka 기반, 정확성이 최우선인 파이프라인.

## 7. Saga/보상 트랜잭션

- **개념:** 분산된 작업 실패 시 보상 이벤트로 롤백.
- **장점:** 강한 일관성 대신 최종 일관성 제공.
- **단점:** 보상 로직 설계 복잡.
- **적합:** 여러 서비스에 걸친 프로세스.

## 8. 지연/예약 큐(Delay Queue)

- **개념:** 일정 시간 후 재처리하도록 메시지를 지연 발행.
- **장점:** 재시도 백오프 구현 단순.
- **단점:** 지연 큐 기능 종속.
- **적합:** 외부 벤더 오류 재시도 등.

## 9. Polling Publisher vs Push Publisher

- **Polling:** Outbox 테이블을 주기적으로 조회해 발행.
- **Push:** 트랜잭션 커밋 후 즉시 발행(여전히 멱등/유실 대비 필요).
- **비고:** Polling은 안정적, Push는 지연이 낮지만 실패 처리 복잡.

## 10. 재처리/리플레이 전략

- **개념:** 실패 메시지를 **DLQ**에 모아 수동/자동 재처리.
- **장점:** 운영 복구 및 감사 용이.
- **단점:** 재처리 기준/순서 설계 필요.
- **적합:** 장애 대응 체계가 필요한 서비스.

- **payload:** 이벤트별 스키마가 다르므로 JSON 컬럼으로 저장
- **공통 메타:** `event_id`, `event_type`, `aggregate_id`, `created_at` 등은 고정 필드로 관리
- **NoSQL 필요 여부:** 현재 규모에서는 불필요, 대규모 스트림/장기 보관 시점에 검토

예시 payload(JSON)

```json
{
  "eventId": "evt_20240201_000001",
  "eventType": "ReviewCreated",
  "aggregateId": "review_12345",
  "occurredAt": "2026-02-01T12:34:56+09:00",
  "payload": {
    "reviewId": 12345,
    "memberId": 10,
    "restaurantId": 55,
    "groupId": 7,
    "content": "맛있어요",
    "isRecommended": true
  }
}
```

## 멱등성 정책

- **Producer:** 동일 비즈니스 요청 재시도 시 동일 `eventId` 재사용 또는 중복 감지
- **Consumer:** `eventId` 기반 중복 차단(UNIQUE) + 실패 재시도
- **업무 처리:** side-effect 테이블에 `eventId` 보관해 재처리 방어

## 운영 포인트

- Outbox 스캐너 주기/배치 크기 조정(피크 시에도 지연이 누적되지 않도록)
- `outbox_event` 재처리 정책(미발행 이벤트 재전송)
- `consumed_event` 보관 기간/정리 정책(성능 고려)

---

# 운영 기준(수치 확정)

- **재시도 횟수/백오프:** 최대 3회 재시도(최초 포함 4회), 지수 백오프 `1s → 5s → 60s`
- **DLQ 이동 기준:** `retryCount > MAX` 또는 특정 예외 코드(스키마 불일치/필수 데이터 누락)
- **consumer lag 알람 기준:** `lag >= 1,000`이 5분 지속 또는 처리 지연 `>= 2분`
- **Outbox 스캐너:** 주기 1초, 배치 크기 100건(필요 시 500까지 확장)
- **retry 큐 처리:** 지연 큐 또는 스케줄러로 1초/5초/60초 재시도
- **consumed_event 보관:** 30일 보관, 1일 1회 배치 정리
- **outbox_event 보관:** SENT 기준 14일 보관, 1일 1회 배치 정리
- **이벤트 파티셔닝 기준:** 엔티티 단위 키(`reviewId`, `chatRoomId`, `memberId`, `groupId`)
- **payload 버전:** `schemaVersion` 필드 포함, **필드 추가는 호환**, 삭제는 2주 이상 디프리케이션 후 제거
- **payload 최대 크기:** 256KB(초과 시 파일/객체 스토리지 참조로 대체)
- **Redis Streams → Kafka 전환 임계치:**
  - Redis 메모리 사용률 70% 이상이 24시간 지속
  - consumer lag 10,000 이상 또는 처리 지연 10분 이상
  - 메시지 보관 요구가 24시간 이상으로 확대

---

## eventId 형식 비교(ULID vs UUIDv7)

- **ULID**
  - 장점: 시간 정렬 가능, 문자열 정렬로 최신 이벤트 파악 용이
  - 단점: 표준 UUID 대비 도구 호환성은 낮음
  - 적합: 순서가 중요한 이벤트(리뷰/채팅/그룹 가입) 및 조회/정렬이 필요한 경우

- **UUIDv7**
  - 장점: UUID 표준 형태 + 시간 기반 정렬 지원
  - 단점: 구현체/라이브러리 선택 필요
  - 적합: 일반 이벤트(알림/이미지/그룹 신청) 및 시스템 간 호환 우선

**권장:** 순서 보장이 중요한 이벤트는 ULID, 그 외는 UUIDv7 사용.

---

# Queue 정리 (Redis Streams ↔ Kafka)

## 공통 기능(동일하게 제공)

- 비동기 메시지 발행/구독(Pub/Sub)
- 소비자 그룹 기반 병렬 처리
- 메시지 재처리(ack 기반 처리 실패 시 재시도)
- 확장 가능한 컨슈머 수평 확장
- 지연/버퍼링을 통한 피크 흡수

## 차이점(핵심 비교)

- Redis Streams
  - 장점: 운영 단순, 낮은 초기 비용, Redis 기반으로 빠른 응답/간단한 구조
  - 한계: 장기 보관/대용량 로그에 불리, 클러스터링/스토리지 확장 한계
  - 적합: 소/중규모 트래픽, 짧은 메시지 보관, 단일 서비스 중심

- Kafka
  - 장점: 대용량/장기 보관, 높은 처리량, 파티션 기반 확장성
  - 한계: 운영 복잡, 초기 인프라 비용 높음, 클러스터 관리 필요
  - 적합: 다수 서비스 구독, 대규모 이벤트 스트림, 데이터 파이프라인 확장

## Redis Streams → Kafka 전환 시점(섹션별 기준)

1. **트래픽 증가**
   - Redis consumer lag가 지속적으로 증가(피크 이후에도 backlog 누적)
   - 단일 인스턴스 Redis 메모리 사용률이 임계치 근접

2. **메시지 보관 요구 증가**
   - 이벤트 재처리 범위가 “수시간~수일” 단위로 확장 필요
   - audit/telemetry 등 장기 보관 요구 발생

3. **멀티 서비스 구독 증가**
   - 동일 이벤트를 2개 이상 서비스에서 안정적으로 소비
   - 서비스 간 소비 속도 차이로 Redis 처리 병목 발생

4. **운영/관측 요구 증가**
   - topic별 처리량/lag 모니터링과 리플레이가 필수
   - 장애 복구 시 재처리 범위를 명확히 관리해야 함

---

# 오픈 이슈(추가 결정 필요)

- 특정 예외 코드 목록 확정(DLQ 즉시 이동 대상)
- retry 큐 구현 방식 확정(지연 큐 vs 스케줄러)
- Outbox 발행자 장애 시 재기동/중복 발행 방지 방식(락/하트비트)
- DLQ 리플레이 절차(수동 재발행 범위/승인 흐름)
- payload 최대 크기 초과 시 참조 스토리지 규격(S3 키 규칙)
