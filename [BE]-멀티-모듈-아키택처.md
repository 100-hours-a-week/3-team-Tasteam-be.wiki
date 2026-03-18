# [BE] Tasteam 멀티 모듈 설계

Tasteam 백엔드의 정식 목표 구조 문서.
원문 요약이나 일반론이 아니라 현재 프로젝트가 어디로 갈지에 대한 기준 문서다.

## 관련 문서

- [멀티 모듈이 필요한 이유](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BADR%5D-%EB%A9%80%ED%8B%B0-%EB%AA%A8%EB%93%88-%EC%95%84%ED%82%A4%ED%85%8D%EC%B2%98%EA%B0%80-%ED%95%84%EC%9A%94%ED%95%9C-%EC%9D%B4%EC%9C%A0)
- [백엔드 전체 구조 인벤토리]([BE]-백엔드-전체-구조-인벤토리)
- [과도기 상세 명세 아카이브]([BE]-멀티-모듈-전환-설계-상세-명세)

## 배경

현재 저장소는 `app-api` 단일 실행체에서 출발했고, 실제 구현은 `app/common/domain` 과도기 구조까지 왔다.
다음 단계에서는 `common`을 최소화하고, 기술 구현을 `internal`과 `infra`로 분리하는 쪽이 더 자연스럽다.

이번 문서의 기준은 아래다.

- 실행체는 `app`
- 비즈니스 규칙은 `domain:core`
- 시스템 내부 기술은 `internal`
- 외부 시스템과 저장 기술은 `infra`
- 최소 공통 기반만 `common:support`

## 목표 구조

```text
:app:api
:app:admin
:app:batch

:domain:core

:internal:web
:internal:security
:internal:observability

:infra:persistence
:infra:redis
:infra:messaging
:infra:storage
:infra:notification
:infra:geocode
:infra:ai

:common:support
```

```mermaid
flowchart TB
  subgraph Apps["app"]
    API[":app:api <br /> public API / WebSocket"]
    ADM[":app:admin <br /> admin API / admin SPA"]
    BAT[":app:batch <br /> scheduler / worker"]
  end

  subgraph Domain["domain"]
    CORE[":domain:core <br /> entity / policy / service / event / repository contract"]
  end

  subgraph Internal["internal"]
    WEB[":internal:web <br /> MVC / exception / swagger"]
    SEC[":internal:security <br /> JWT / filter / security chain"]
    OBS[":internal:observability <br /> metrics / tracing / logging / health"]
  end

  subgraph Infra["infra"]
    PERSIST[":infra:persistence <br /> JPA / QueryDSL / Flyway"]
    REDIS[":infra:redis <br /> cache / stream / rate limit"]
    MSG[":infra:messaging <br /> Kafka / MQ / outbox adapter"]
    STORE[":infra:storage <br /> S3 / file"]
    NOTI[":infra:notification <br /> FCM / WebPush / mail"]
    GEO[":infra:geocode <br /> geocode adapter"]
    AI[":infra:ai <br /> model / vector / AI adapter"]
  end

  subgraph Support["common"]
    SUP[":common:support <br /> exception / dto / util / base contract"]
  end

  API --> CORE
  API --> WEB
  API --> SEC
  API --> OBS
  API --> PERSIST
  API --> REDIS
  API --> MSG
  API --> STORE
  API --> NOTI
  API --> GEO
  API --> AI
  API --> SUP

  ADM --> CORE
  ADM --> WEB
  ADM --> SEC
  ADM --> OBS
  ADM --> PERSIST
  ADM --> REDIS
  ADM --> MSG
  ADM --> STORE
  ADM --> NOTI
  ADM --> GEO
  ADM --> AI
  ADM --> SUP

  BAT --> CORE
  BAT --> OBS
  BAT --> PERSIST
  BAT --> REDIS
  BAT --> MSG
  BAT --> STORE
  BAT --> NOTI
  BAT --> GEO
  BAT --> AI
  BAT --> SUP

  PERSIST --> CORE
  REDIS --> CORE
  MSG --> CORE
  STORE --> CORE
  NOTI --> CORE
  GEO --> CORE
  AI --> CORE

  CORE --> SUP
  WEB --> SUP
  SEC --> SUP
  OBS --> SUP
  PERSIST --> SUP
  REDIS --> SUP
  MSG --> SUP
  STORE --> SUP
  NOTI --> SUP
  GEO --> SUP
  AI --> SUP

  classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
  classDef accent fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:1px
  classDef note fill:#eff6ff,stroke:#60a5fa,color:#1e3a8a,stroke-dasharray:3 2

  class API,ADM,BAT accent
  class CORE,WEB,SEC,OBS,PERSIST,REDIS,MSG,STORE,NOTI,GEO,AI,SUP primary
```

## 계층 정의

| 계층 | 역할 | 두지 않을 것 |
|---|---|---|
| `app` | 실행 진입점, controller, scheduler, bootstrap | 엔티티, 기술 구현 공용화 |
| `domain:core` | 엔티티, 정책, 도메인 서비스, 이벤트, repository 계약 | JPA 설정, Redis/Kafka/S3 구현, MVC/Security 프레임워크 설정 |
| `internal:*` | 시스템 내부 기술 계층 | 엔티티 저장 구현, 외부 시스템 연동 구현 |
| `infra:*` | DB, Redis, Kafka, S3, FCM, 외부 API 같은 기술 어댑터 | controller, scheduler bootstrap |
| `common:support` | 최소 DTO, 예외, 유틸, 공통 값 타입 | 웹/보안/외부 연동 설정 |

### `internal` 기준

- `internal:web`는 MVC, 전역 예외 처리, OpenAPI, 공통 웹 설정
- `internal:security`는 JWT, filter, 인증/인가 처리
- `internal:observability`는 metrics, tracing, logging, health

`internal:security`는 최종 구조에서 `domain`을 직접 보지 않는다.
보안 계층에 필요한 principal, role, identifier 표현은 `common:support` 또는 더 얇은 계약으로 둔다.

### `infra` 기준

- `infra:persistence`가 기존 `domain:rdb`의 최종 귀착점이다
- `infra:redis`, `infra:messaging`, `infra:storage`, `infra:notification`, `infra:geocode`, `infra:ai`는 외부 시스템 어댑터다
- 이 계층은 `domain:core` 계약을 구현하거나 사용한다

## 의존성 표

| From \\ To | `common:support` | `domain:core` | `internal:*` | `infra:*` | `app:*` |
|---|---:|---:|---:|---:|---:|
| `common:support` | X | X | X | X | X |
| `domain:core` | O | X | X | X | X |
| `internal:*` | O | X | X | X | X |
| `infra:*` | O | O | X | X | X |
| `app:*` | O | O | O | O | X |

```mermaid
flowchart LR
  APP["app"] --> DOM["domain:core"]
  APP --> INT["internal:*"]
  APP --> INF["infra:*"]
  APP --> SUP["common:support"]

  INF --> DOM
  INF --> SUP

  INT --> SUP
  DOM --> SUP

  classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
  classDef accent fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:1px

  class APP,DOM,INT,INF,SUP primary
```

핵심 규칙은 아래다.

- `domain:core`는 `infra`나 `internal`을 모른다
- `internal:*`는 `domain` 없이도 동작 가능한 시스템 내부 기술 계층이다
- `infra:*`는 `domain:core` 계약을 구현하거나 사용한다
- `app:*`만이 모든 모듈을 조립한다

## 현재 구조와 목표 구조 매핑

| 현재 과도기 모듈 | 최종 귀착 |
|---|---|
| `:domain:rdb` | `:infra:persistence` |
| `:common:web` | `:internal:web` |
| `:common:security` | `:internal:security` |
| `:common:infra` | `:infra:*` |

현재 `settings.gradle` 기준 구조는 아래다.

```text
:app:api
:app:admin
:app:batch
:domain:core
:domain:rdb
:common:support
:common:web
:common:security
:common:infra
```

이 상태는 목표 구조가 아니라 전환 중간 단계다.

## 전환 단계

### Phase 0. 기준 고정

- `app / domain:core / internal / infra / common:support` 구조를 정식 목표로 확정
- 문서와 검증 규칙부터 이 기준으로 통일

### Phase 1. 과도기 분리

- 현재처럼 `app/common/domain` 기준으로 소유 파일 분리
- `app-api`, `app-admin`, `app-batch` 분리
- source set 기반 ownership 검증 유지

### Phase 2. 계층 재배치

- `domain:rdb -> infra:persistence`
- `common:web -> internal:web`
- `common:security -> internal:security`
- `common:infra -> infra:*`

### Phase 3. 실행체 독립

- `app-admin`, `app-batch` 독립 부팅
- `app-api -> app-admin`, `app-api -> app-batch` 과도기 의존 제거

### Phase 4. 도메인 세분화

현재 기준선은 `domain:core`다.
도메인 분리는 후속 단계에서 한다.

## 후속 도메인 분리 후보

아래 후보는 바로 나누는 대상이 아니라, `domain:core` 안정화 이후 검토할 목록이다.

후보는 아래 정도로 본다.

```text
:domain:member
:domain:auth
:domain:group
:domain:chat
:domain:restaurant
:domain:review
:domain:search
:domain:recommendation
:domain:notification
:domain:analytics
```

## 검증

- 메인 소스 컴파일 검증은 계속 유지한다
- `verifyModuleOwnership` 같은 현재 검증 장치는 과도기 구조 기준 검증으로 본다
- 최종 구조로 옮기면 검증 규칙도 `internal/infra` 기준으로 다시 맞춘다

## 메모

- 이 문서는 Tasteam 기준 정식 설계 문서다
- 과도기 구현 기록은 [과도기 상세 명세 아카이브]([BE]-멀티-모듈-전환-설계-상세-명세)에 둔다
