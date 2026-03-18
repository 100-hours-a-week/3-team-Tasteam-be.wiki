| 항목 | 내용 |
|---|---|
| 문서 제목 | 사용자 이벤트 수집 완결성 개선 |
| 문서 목적 | server-side domain event, client ingest, source outbox, 최종 저장소 간의 데이터 완결성 격차를 정리하고 개선 방향을 설계한다. |
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.03.10 |
| 최종 수정일 | 2026.03.10 |
| 문서 버전 | v1.0 |

<br />

# 사용자 이벤트 수집 완결성 개선

## 현재 상태

사용자 이벤트는 두 종류가 있다.

- client ingest: `POST /api/v1/analytics/events`
- server-side domain event: 리뷰 생성, 그룹 가입 등

현재 두 경로의 완결성은 다르다.

| 경로 | 기본 동작 |
|---|---|
| client ingest | 최종 저장소 `user_activity_event`로 바로 저장 |
| server-side domain event | source outbox 적재 후 MQ publish 경로 의존 |

## 현재 구현 근거

| 위치 | 현재 구현 | 완결성 관점 의미 |
|---|---|---|
| `application.yml` | `MQ_ENABLED=false`, `MQ_PROVIDER=none` 기본값 | 기본 부팅 상태에서 MQ 경로는 닫혀 있음 |
| `ActivityDomainEventListener` | `AFTER_COMMIT`에 도메인 이벤트를 오케스트레이터로 전달 | domain event 수집 자체가 원 트랜잭션 이후 비동기 후속 단계 |
| `ActivityEventOrchestrator` | mapper로 변환 후 등록된 `ActivitySink`에 전달, 예외는 로그 후 계속 진행 | 일부 sink 실패가 request 흐름을 깨지 않지만, silent gap이 가능 |
| `UserActivitySourceOutboxSink` | `tasteam.analytics.outbox.enabled=true`이면 기본 활성 | server-side domain event는 우선 source outbox로 감 |
| `UserActivityMessageQueuePublisher` | `tasteam.message-queue.enabled=true`일 때만 활성 | MQ off면 source outbox 이후 경로가 사라짐 |
| `UserActivityEventStoreService` | 최종 저장소 `user_activity_event`에 insert | domain event가 여기까지 와야 analytics 데이터셋 완결성 확보 |
| `UserActivityDispatchOutboxEnqueueHook` | 최종 저장 후 PostHog dispatch outbox enqueue | 내부 저장과 외부 분석 sink를 분리하는 후속 단계 |

## 현재 테이블 의미

| 테이블 | 역할 | 현재 문제와의 연결 |
|---|---|---|
| `user_activity_event` | 최종 사실 저장소 | 여기까지 오지 못하면 분석 데이터 공백 |
| `user_activity_source_outbox` | server-side domain event 발행 보장용 | MQ off에서는 여기서 멈출 수 있음 |
| `user_activity_dispatch_outbox` | 외부 분석 도구 전송 격리 | 최종 저장 이후 문제이므로 완결성의 2차 문제 |

## 핵심 문제

### 1. 기본 설정이 MQ off다

기본 설정에서:

- `MQ_ENABLED=false`
- `ANALYTICS_POSTHOG_ENABLED=false`

이 상태에서는 domain event가 source outbox에는 쌓일 수 있어도, MQ publisher / consumer가 꺼져 있으면 최종 저장까지 가지 않는다.

### 2. source outbox backlog를 항상 보지 못한다

admin outbox summary / replay는 MQ enabled 조건부다.

문제:

- MQ off일 때도 outbox가 쌓일 수 있는데 운영 API는 비활성
- 로컬/스테이징에서 backlog가 조용히 누적될 수 있음

### 3. client ingest와 server event가 서로 다른 신뢰 수준을 가진다

client ingest는 저장 완료가 명확하다. 반면 server event는 source outbox만 남고 최종 저장이 비어 있을 수 있다.

### 4. 추천/분석 데이터셋이 편향될 수 있다

server-side event가 빠지면:

- 리뷰 작성
- 그룹 가입
- 향후 주문/참여성 이벤트

같은 백엔드 사실 이벤트가 학습/분석에서 비게 된다.

## 실제 데이터 갭 시나리오

### 시나리오 A. 로컬/개발 환경에서 MQ off

1. 사용자가 리뷰를 작성한다.
2. `ReviewCreatedEvent`가 `ActivityDomainEventListener`로 들어간다.
3. `UserActivitySourceOutboxSink`가 `user_activity_source_outbox`에 적재한다.
4. `UserActivityMessageQueuePublisher`는 MQ off라 등록되지 않거나 publish를 수행하지 않는다.
5. `user_activity_event`에는 row가 생기지 않는다.

겉으로 보이는 현상:

- 리뷰는 정상 저장됨
- source outbox에는 이벤트가 있음
- 최종 analytics 저장소는 비어 있음

### 시나리오 B. sink 예외가 조용히 흡수되는 경우

1. mapper 또는 sink 중 하나에서 예외가 난다.
2. `ActivityEventOrchestrator`는 로그만 남기고 다음 sink 또는 다음 처리로 넘어간다.
3. API 응답은 성공이다.
4. 운영자는 나중에 데이터셋 차이로만 문제를 인지한다.

## 왜 문제인가

| 문제 | 영향 |
|---|---|
| MQ off에서 domain event final store 미도달 | analytics 데이터 공백 |
| client / server 경로 완결성 차이 | 지표 해석 왜곡 |
| admin visibility 부족 | backlog를 늦게 발견 |
| source outbox만 믿는 구조 | "수집됐다고 생각했는데 최종 저장은 비어 있는" 상태 가능 |

## 목표 상태

- domain event와 client ingest가 모두 최종 저장소 기준으로 완결성을 가진다
- MQ off 환경에서는 fail-fast 또는 명시적 fallback 중 하나로 행동이 고정된다
- source outbox backlog는 언제나 조회 가능하다
- 운영자가 "최종 저장량"과 "outbox backlog"를 비교할 수 있다

## 선택지

### 선택지 A. MQ 의무화

운영 환경에서 analytics domain event를 쓰는 경우 MQ는 필수로 둔다.

장점:

- 경로가 단순
- 운영 가정이 명확

단점:

- 로컬 / 테스트 초기 진입 비용

### 선택지 B. MQ off 시 direct final-store fallback

MQ가 꺼져 있으면 source outbox 대신 direct store sink를 활성화한다.

장점:

- 로컬 개발 단순
- 완결성 유지

단점:

- 경로가 프로필별로 달라짐
- 운영과 개발 경로 차이 존재

## 권장안

권장안은 혼합이다.

- local / test: direct final-store fallback 허용
- dev / stg / prod: MQ required, 없으면 startup fail

이 구성이 가장 현실적이다.

이 권장안의 핵심은 "환경별 허용 오차를 다르게 두되, 운영 환경에서는 불완전 경로를 허용하지 않는다"는 점이다.

## 목표 구조

```mermaid
flowchart LR
    classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
    classDef accent fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:1px
    classDef note fill:#eff6ff,stroke:#60a5fa,color:#1e3a8a,stroke-dasharray:3 2

    A["domain event"]:::primary --> B{"MQ enabled"}:::accent
    B -->|"yes"| C["source outbox <br /> MQ publish <br /> final store"]:::accent
    B -->|"no local/test"| D["direct final-store fallback"]:::accent
    B -->|"no dev/stg/prod"| E["startup fail"]:::primary
    F["client ingest"]:::primary --> G["final store"]:::primary
    C --> G
    D --> G
```

## 개선안

### 1. 환경 매트릭스 고정

| 환경 | analytics domain event | MQ | 행동 |
|---|---|---|---|
| local | 선택 | optional | direct fallback 허용 |
| test | 선택 | optional | direct fallback 허용 |
| dev | 사용 | required | 없으면 fail-fast |
| stg | 사용 | required | 없으면 fail-fast |
| prod | 사용 | required | 없으면 fail-fast |

### 2. direct final-store fallback sink 추가

조건:

- `analytics.domain-event.enabled=true`
- `message-queue.enabled=false`
- `analytics.direct-store-fallback.enabled=true`

역할:

- source outbox 대신 또는 source outbox와 병행해 최종 저장

구현 방식 선택지:

| 방식 | 설명 | 권장도 |
|---|---|---|
| source outbox 대체 | local/test에서만 source outbox를 건너뛰고 final store로 바로 저장 | 높음 |
| source outbox 병행 + final store 추가 | local/test에서 두 sink를 모두 활성화 | 중간 |

local/test에서는 단순성이 중요하므로 "source outbox 대체" 쪽이 더 낫다. 병행 모드는 동일 이벤트의 이중 경로 디버깅 비용이 커진다.

### 3. source outbox admin summary는 항상 노출

현재처럼 MQ enabled 조건부로 두지 않는다.

운영에서 필요한 질문:

- 지금 backlog가 있는가
- 가장 오래된 pending row는 몇 분인가
- publish가 멈췄는가

이건 MQ on/off와 무관하게 볼 수 있어야 한다.

### 4. 완결성 검증 잡(Job) 추가

예:

- 최근 10분 domain event 발생 수
- 같은 구간 `user_activity_event` 저장 수
- 차이가 임계치 이상이면 경고

추가로 있으면 좋은 비교 축:

- `user_activity_source_outbox` pending count
- `user_activity_source_outbox` oldest pending age
- event name별 input/output 차이
- `client ingest` 대비 `server-side domain event` 비중 변화

## 추천/분석 관점 영향

server-side event가 빠지면 프론트에서 발생하지 않는 사실 이벤트가 모두 비게 된다.

대표 사례:

- 리뷰 작성 완료
- 그룹 가입 완료
- 향후 서버 승인 / 반려 / 상태 전이

추천 feature 계산에서 이 값들이 비면 model 입력이 부분집합이 된다.

## 구현 단계

1. 환경별 정책 문서화
2. direct fallback sink 추가
3. startup validation 추가
4. outbox admin API 조건부 제거
5. completeness metric / alert 추가

세부 적용 순서:

1. `local`, `test` profile에 fallback sink를 명시적으로 붙인다
2. `dev`, `stg`, `prod`에서는 startup validation으로 MQ 없는 기동을 막는다
3. admin summary와 replay API는 MQ on/off와 분리해 항상 노출한다
4. 최종 저장소 기준 completeness 대시보드를 추가한다
5. 추천/분석 파이프라인에서 server-side event 비중을 별도 모니터링한다

## 테스트 포인트

- local profile에서 MQ off 시 server-side event가 final store에 남는가
- dev/stg/prod profile에서 MQ off 시 startup이 막히는가
- source outbox backlog가 admin API에서 항상 보이는가
- client ingest와 server event가 같은 테이블에서 멱등하게 합쳐지는가

## 운영 포인트

- `analytics.final_store.write.count`
- `analytics.source_outbox.pending`
- `analytics.domain_event_to_store.lag`
- `analytics.completeness.delta`

## 같이 볼 문서

- [트랜잭셔널 아웃박스 원자성 개선]([BE]-트랜잭셔널-아웃박스-원자성-개선)
- [이벤트 ID · 멱등성 계약 개선]([BE]-이벤트-ID-멱등성-계약-개선)
- [MQ 컨슈머 재처리 · DLQ · pending reclaim 개선]([BE]-MQ-컨슈머-재처리-DLQ-pending-reclaim-개선)
