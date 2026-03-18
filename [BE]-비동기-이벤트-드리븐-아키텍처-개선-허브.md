| 항목 | 내용 |
|---|---|
| 문서 제목 | 비동기 이벤트 드리븐 아키텍처 개선 허브 |
| 문서 목적 | 알림(Notification), 사용자 이벤트(User Activity), MQ 소비, 멱등성, 아웃박스 구조에서 현재 코드 기준으로 개선이 필요한 지점을 한 묶음으로 정리한다. |
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.03.10 |
| 최종 수정일 | 2026.03.10 |
| 문서 버전 | v1.0 |

<br />

# 비동기 이벤트 드리븐 아키텍처 개선 허브

현재 백엔드의 비동기 구조는 크게 두 축이다.

- 알림: direct async 경로, outbox + MQ 경로, 일부 legacy 경로가 같이 존재
- 사용자 이벤트: source outbox, 최종 저장소, 외부 sink dispatch outbox가 분리돼 있음

구조 자체는 많이 올라왔지만, 운영 안정성 기준으로는 아직 정리할 항목이 남아 있다.

## 체크리스트

- [x] [트랜잭셔널 아웃박스 원자성 개선]([BE]-트랜잭셔널-아웃박스-원자성-개선)
- [x] [알림 비동기 파이프라인 단일화 개선]([BE]-알림-비동기-파이프라인-단일화-개선)
- [x] [MQ 컨슈머 재처리 · DLQ · pending reclaim 개선]([BE]-MQ-컨슈머-재처리-DLQ-pending-reclaim-개선)
- [x] [사용자 이벤트 수집 완결성 개선]([BE]-사용자-이벤트-수집-완결성-개선)
- [x] [이벤트 ID · 멱등성 계약 개선]([BE]-이벤트-ID-멱등성-계약-개선)

위 체크는 "개선 필요 지점 식별 및 상세 문서화 완료" 기준이다. 아직 구현 완료를 뜻하지는 않는다.

## 묶음 구조

| 문서 | 초점 |
|---|---|
| [트랜잭셔널 아웃박스 원자성 개선]([BE]-트랜잭셔널-아웃박스-원자성-개선) | 비즈니스 변경과 outbox 적재를 같은 트랜잭션으로 묶는 문제 |
| [알림 비동기 파이프라인 단일화 개선]([BE]-알림-비동기-파이프라인-단일화-개선) | direct async, chat 전용, legacy group 가입 경로를 정리하는 문제 |
| [MQ 컨슈머 재처리 · DLQ · pending reclaim 개선]([BE]-MQ-컨슈머-재처리-DLQ-pending-reclaim-개선) | Redis Stream consumer group 운영 규칙, 재처리, DLQ, pending reclaim |
| [사용자 이벤트 수집 완결성 개선]([BE]-사용자-이벤트-수집-완결성-개선) | server-side domain event가 실제 최종 저장까지 가는지, 운영에서 backlog를 볼 수 있는지 |
| [이벤트 ID · 멱등성 계약 개선]([BE]-이벤트-ID-멱등성-계약-개선) | event id 생성 시점, business id와 delivery id 분리, 재처리 시 불변 식별자 |

## 지금 바로 큰 문제로 보이는 항목

| 항목 | 현재 영향 |
|---|---|
| outbox 적재 시점이 `AFTER_COMMIT` 이후 | 커밋 직후 장애 구간에서 이벤트 유실 가능 |
| 알림 경로가 3종 이상 혼재 | 중복 알림, 테스트 복잡도, 운영 추적 분산 |
| Redis Stream consumer 재처리 경로 부족 | pending 메시지 고착, 재시도 상태 인메모리 의존 |
| 사용자 이벤트 기본 설정이 MQ off | source outbox에만 쌓이고 최종 저장이 비어 있을 수 있음 |
| 일부 이벤트가 random UUID 기반 | business event 단위 멱등성이 약함 |

## 코드 근거 빠른 맵

| 우선순위 | 개선 항목 | 현재 근거 코드 / 설정 |
|---|---|---|
| P1 | 트랜잭셔널 아웃박스 원자성 | `GroupEventPublisher`, `ReviewEventPublisher`, `NotificationDomainEventListener`, `NotificationOutboxService`, `ActivityDomainEventListener` |
| P1 | 알림 파이프라인 단일화 | `NotificationEventListener`, `NotificationDomainEventListener`, `GroupMemberJoinedMessageQueuePublisher`, `NotificationMessageQueueConsumerRegistrar`, `ChatNotificationEventListener` |
| P1 | MQ 재처리 / reclaim / DLQ | `RedisStreamMessageQueueConsumer`, `NotificationMessageQueueConsumer` |
| P1 | 사용자 이벤트 수집 완결성 | `application.yml`의 `MQ_ENABLED=false`, `UserActivitySourceOutboxSink`, `UserActivityMessageQueuePublisher` |
| P2 | 이벤트 ID · 멱등성 계약 | `ReviewCreatedEvent`, `ReviewCreatedActivityEventMapper`, `NotificationDomainEventListener` |

## 권장 순서

1. [트랜잭셔널 아웃박스 원자성 개선]([BE]-트랜잭셔널-아웃박스-원자성-개선)
2. [알림 비동기 파이프라인 단일화 개선]([BE]-알림-비동기-파이프라인-단일화-개선)
3. [MQ 컨슈머 재처리 · DLQ · pending reclaim 개선]([BE]-MQ-컨슈머-재처리-DLQ-pending-reclaim-개선)
4. [이벤트 ID · 멱등성 계약 개선]([BE]-이벤트-ID-멱등성-계약-개선)
5. [사용자 이벤트 수집 완결성 개선]([BE]-사용자-이벤트-수집-완결성-개선)

## 관계도

```mermaid
flowchart LR
    classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
    classDef accent fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:1px
    classDef note fill:#eff6ff,stroke:#60a5fa,color:#1e3a8a,stroke-dasharray:3 2

    A["비즈니스 변경"]:::primary --> B["outbox 원자성"]:::accent
    B --> C["알림 파이프라인 단일화"]:::accent
    B --> D["사용자 이벤트 수집 완결성"]:::accent
    C --> E["MQ 컨슈머 재처리"]:::accent
    D --> E
    B --> F["이벤트 ID · 멱등성 계약"]:::accent
    F --> C
    F --> D
    E --> G["운영 관측 · 복구"]:::primary
```

## 같이 볼 문서

- [알림 테크 스펙]([Tech-Specs]-알림(Notification)-테크-스펙)
- [사용자 이벤트 수집 구현 현황]([Tech-Specs]-사용자-이벤트-수집(User-Activity)-구현-현황)
- [메시지 큐 모듈 테크 스펙]([Tech-Specs]-메시지-큐(Message-Queue)-모듈-테크-스펙)
- [비동기 이벤트 아키텍처 & AOP 메트릭 수집 설계]([Tech-Specs]-비동기(Async)-아키택처-설계)
- [비동기 테스트 미커밋 데이터 조회 문제]([Troubleshooting]-비동기-테스트-미커밋-데이터-조회-문제)
