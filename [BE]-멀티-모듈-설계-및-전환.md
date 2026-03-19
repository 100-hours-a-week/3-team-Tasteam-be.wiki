# [BE] 멀티 모듈 설계 및 전환

Tasteam 백엔드의 목표 모듈 구조와 전환 기준을 같이 관리하는 문서.
최종 구조, 현재 기준선, 단계별 이동 원칙을 여기서 고정한다.

## 참고 문서

- [멀티 모듈 아키택처](멀티-모듈-아키택처) : 아키택처 참고 및 근거 문서
- [백엔드 전체 구조 인벤토리]([BE]-백엔드-전체-구조-인벤토리)

## 문서 기준

| 항목 | 기준 |
|---|---|
| 목표 구조 | `app / domain:core / internal / infra / common:support` |
| 현재 기준선 | `app / domain / common` 과도기 구조 |
| 이 문서 역할 | 목표 구조, 의존 방향, 전환 단계, 완료 기준 |
| 별도 상세 명세 | 두지 않음 |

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

## 계층 규칙

| 계층 | 역할 | 두지 않을 것 |
|---|---|---|
| `app` | 실행 진입점, controller, scheduler, bootstrap | 엔티티, 기술 구현 공용화 |
| `domain:core` | 엔티티, 정책, 도메인 서비스, 이벤트, repository 계약 | JPA 설정, Redis/Kafka/S3 구현, MVC/Security 설정 |
| `internal:*` | 시스템 내부 기술 계층 | 엔티티 저장 구현, 외부 시스템 연동 구현 |
| `infra:*` | DB, Redis, Kafka, S3, FCM, 외부 API 어댑터 | controller, scheduler bootstrap |
| `common:support` | 최소 DTO, 예외, 유틸, 공통 값 타입 | 웹/보안/외부 연동 설정 |

## 의존 방향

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

핵심 규칙은 아래로 고정한다.

- `domain:core`는 `infra`와 `internal`을 모른다.
- `internal:*`는 시스템 내부 기술만 둔다.
- `infra:*`는 `domain:core` 계약을 구현하거나 사용한다.
- `app:*`만이 모든 모듈을 조립한다.
- `common:support`는 최소 공통 기반만 남긴다.

## 현재 기준선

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

이 상태는 최종 구조가 아니라 Phase 1 과도기 기준선이다.

## 전환 매핑

| 현재 모듈 | 목표 모듈 | 메모 |
|---|---|---|
| `:domain:rdb` | `:infra:persistence` | 영속 구현 분리 |
| `:common:web` | `:internal:web` | MVC, 예외 처리, OpenAPI |
| `:common:security` | `:internal:security` | 인증/인가, JWT, filter |
| `:common:infra` | `:infra:*` | 외부 연동 성격별 분리 |
| `:common:support` | `:common:support` | 최소 공통 기반만 유지 |

## 전환 원칙

- 모듈 경계는 패키지 이름보다 소유 책임으로 본다.
- 도메인 계약이 먼저 나오고, 기술 구현은 뒤에 붙는다.
- 공통 모듈은 줄이고, 기술 성격이 다른 구현은 `infra:*`로 나눈다.
- `admin`, `batch`는 `api`에 기대지 않는 독립 실행체로 정리한다.
- 구조 변경 기준은 이 문서에서만 갱신하고, 세부 장애 기록은 트러블슈팅 문서로 분리한다.

## 전환 단계

| Phase | 목표 | 완료 기준 |
|---|---|---|
| 0 | 목표 구조 고정 | 문서, 링크, 검증 기준이 `설계 및 전환` 문서로 통일 |
| 1 | 과도기 ownership 분리 | `app/common/domain` 기준 파일 소유와 실행체 분리 유지 |
| 2 | 계층 재배치 | `domain:rdb`, `common:web`, `common:security`, `common:infra`가 목표 모듈로 이동 |
| 3 | 실행체 독립 | `app-admin`, `app-batch`가 `app-api` 과도기 의존 없이 부팅 |
| 4 | 후속 세분화 | 필요 시 `domain:core` 내부를 도메인별로 추가 분리 |

## 완료 기준

- `domain:core`에서 기술 구현 import가 사라진다.
- `app:*` 외 모듈에서 실행 진입점 코드가 사라진다.
- `common:support`에 웹/보안/외부 연동 설정이 남지 않는다.
- `admin`, `batch`가 독립 부팅과 테스트 경계를 가진다.
- 모듈 추가나 이동이 생기면 이 문서의 구조도, 의존 표, 전환 매핑을 같이 갱신한다.
