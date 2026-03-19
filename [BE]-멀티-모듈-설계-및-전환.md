# [BE] 멀티 모듈 설계 및 전환

Tasteam 백엔드는 현재 `settings.gradle`에 `app-api` 하나만 포함한 단일 실행 모듈이다.
이 문서는 [백엔드 전체 구조 인벤토리]([BE]-백엔드-전체-구조-인벤토리)와 실제 저장소 구조를 기준으로, `app-api`를 멀티 모듈로 분리하는 작업 지시서로 사용한다.

## 참고 문서

- [멀티 모듈 아키택처](멀티-모듈-아키택처)
- [백엔드 전체 구조 인벤토리]([BE]-백엔드-전체-구조-인벤토리)

## 문서 기준

| 항목 | 기준 |
|---|---|
| 현재 기준 | `settings.gradle`은 `include 'app-api'` 하나만 가진다 |
| source of truth | 인벤토리 문서 + 실제 `3-team-Tasteam-be` 패키지/리소스 트리 |
| 작업 방식 | 패키지 rename은 최소화하고, module split과 port extraction을 먼저 한다 |
| 목표 구조 | `app / domain:core / internal / infra / common:support` |
| 목표 구조 보정 | 실제 패키지에 `analytics`, `webhook` 축이 이미 있으므로 `infra:analytics`, `infra:webhook`를 목표 모듈에 추가한다 |

## 목표 구조

분리 완료 후 `settings.gradle`은 아래를 기준으로 맞춘다.

```gradle
include 'app:api'
include 'app:admin'
include 'app:batch'

include 'domain:core'

include 'internal:web'
include 'internal:security'
include 'internal:observability'

include 'infra:persistence'
include 'infra:redis'
include 'infra:messaging'
include 'infra:storage'
include 'infra:notification'
include 'infra:analytics'
include 'infra:webhook'
include 'infra:geocode'
include 'infra:ai'

include 'common:support'
```

| 모듈 | 책임 |
|---|---|
| `app:api` | public REST, WebSocket/STOMP, health, test endpoint |
| `app:admin` | admin REST, admin SPA 정적 리소스, admin 전용 운영 endpoint |
| `app:batch` | `@Scheduled`, batch runner, worker trigger, replay/scan trigger |
| `domain:core` | entity, policy, domain service, domain event, port contract |
| `internal:web` | MVC, 예외 응답, validation, swagger, 공통 웹 설정 |
| `internal:security` | security chain, JWT, OAuth, argument resolver, logout/filter |
| `internal:observability` | logging, metrics, tracing, diagnostics, async executor observability |
| `infra:persistence` | JPA, QueryDSL, JDBC adapter, Flyway, `db/migration` |
| `infra:redis` | Redis client/config, cache, ratelimit, `redis/lua` |
| `infra:messaging` | Kafka, Redis Stream, MQ admin/trace, outbox adapter |
| `infra:storage` | S3, presigned URL, file storage |
| `infra:notification` | FCM, mail, push delivery adapter, email template |
| `infra:analytics` | PostHog, activity dispatch sink |
| `infra:webhook` | Discord/error webhook |
| `infra:geocode` | Nominatim, Naver geocode client |
| `infra:ai` | AI client, vector adapter |
| `common:support` | base DTO, 예외 타입, 공용 util, 최소 공통 계약 |

가장 먼저 이 구조를 기준으로 모듈을 만든다. 세부 이동 규칙은 아래 매핑 표를 따른다.

```mermaid
flowchart TB
  classDef layerClient fill:#E3F2FD,stroke:#1D4ED8,color:#0F172A,stroke-width:1.2px
  classDef layerApi fill:#ECFDF3,stroke:#16A34A,color:#0F172A,stroke-width:1.2px
  classDef layerService fill:#FFF7ED,stroke:#EA580C,color:#0F172A,stroke-width:1.2px
  classDef layerData fill:#FEF2F2,stroke:#DC2626,color:#0F172A,stroke-width:1.2px
  classDef layerExternal fill:#F8FAFC,stroke:#475569,color:#0F172A,stroke-width:1.2px
  classDef layerCore fill:#F1F5F9,stroke:#334155,color:#0F172A,stroke-width:1.2px

  subgraph Runtime["실행(조립)"]
    direction LR
    API[":app:api <br /> public API / WebSocket / health"]
    ADM[":app:admin <br /> admin API / admin SPA"]
    BAT[":app:batch <br /> scheduler / runner / worker trigger"]
  end

  subgraph Platform["중심/기술"]
    subgraph Internal["internal"]
      direction LR
      WEB[":internal:web <br /> MVC / exception / swagger"]
      SEC[":internal:security <br /> JWT / filter / security chain"]
      OBS[":internal:observability <br /> metrics / tracing / logging / health"]
    end

    subgraph Domain["domain"]
      CORE[":domain:core <br /> entity / policy / service <br /> event / port contract"]
    end

    subgraph Infra["infra"]
      direction LR
      PERSIST[":infra:persistence <br /> JPA / QueryDSL / Flyway"]
      REDIS[":infra:redis <br /> cache / ratelimit / lua"]
      MSG[":infra:messaging <br /> Kafka / Redis Stream / outbox"]
      STORE[":infra:storage <br /> S3 / presigned URL"]
      NOTI[":infra:notification <br /> FCM / mail / push"]
      ANALYTICS[":infra:analytics <br /> PostHog / activity sink"]
      WEBHOOK[":infra:webhook <br /> Discord / error webhook"]
      GEO[":infra:geocode <br /> geocode adapter"]
      AI[":infra:ai <br /> model / vector / AI adapter"]
    end
  end

  subgraph Support["하위 계층(기반)"]
    SUP[":common:support <br /> dto / exception / util / base contract"]
  end

  API --> WEB
  API --> SEC
  API --> CORE

  ADM --> WEB
  ADM --> SEC
  ADM --> CORE

  BAT --> OBS
  BAT --> CORE

  PERSIST --> CORE
  REDIS --> CORE
  MSG --> CORE
  STORE --> CORE
  NOTI --> CORE
  ANALYTICS --> CORE
  WEBHOOK --> CORE
  GEO --> CORE
  AI --> CORE

  WEB --> SUP
  SEC --> SUP
  OBS --> SUP
  CORE --> SUP

  class API,ADM,BAT layerClient
  class WEB,SEC,OBS layerApi
  class CORE layerService
  class PERSIST,REDIS,MSG,STORE,NOTI,ANALYTICS,WEBHOOK,GEO,AI layerExternal
  class SUP layerCore
```

## 현재 실제 구조

현재 `settings.gradle`은 아래 한 줄이다.

```gradle
include 'app-api'
```

현재 메인 코드 기준 구조는 아래다.

| 영역 | 파일 수 | 현재 책임 | 마이그레이션 메모 |
|---|---:|---|---|
| `com.tasteam.batch` | 45 | 스케줄러, 러너, 워커, 배치 전용 서비스 | 전부 `app:batch` 기준으로 재배치 |
| `com.tasteam.domain` | 673 | 도메인 모델, 서비스, controller, repository, event, 일부 기술 구현 혼재 | `domain:core`를 기본으로 두고 controller/scheduler/repository adapter를 분리 |
| `com.tasteam.global` | 154 | 보안, 웹, 예외, DTO, 설정, AOP, 메트릭, ratelimit | `internal:*`, `common:support`, 일부 `infra:*`, 일부 `app:*`로 분해 |
| `com.tasteam.infra` | 143 | AI, analytics, email, firebase, geocode, MQ, redis, storage, webhook | 기술 성격별 `infra:*` 모듈로 분리 |
| `src/main/resources` | 94 | `db/migration`, `static/admin`, `templates/email`, `redis/lua`, 설정 파일 | 리소스도 소유 모듈 기준으로 이동 |
| `src/test/java` | 225 | 도메인/인프라/글로벌 테스트 + `architecture` | 생산 코드와 같은 모듈 경계로 분리 |
| `src/testFixtures/java` | 17 | 공용 fixture | 1차는 `common:support` testFixtures로 이동 |

현재 구조에서 바로 드러나는 분리 포인트는 아래다.

- `infra.messagequeue`가 62개 파일로 가장 크다.
- `global.security`가 52개 파일이다.
- `domain.restaurant`가 114개, `domain.admin`이 72개 파일이다.
- `@RestController`/`@Controller`는 44개다.
- `@Scheduled`는 22개다.
- `domain` 영역 안의 Spring Data/JDBC 기반 repository 선언은 64개다.
- `static/admin` 리소스는 29개, `db/migration`은 51개, `templates/email`은 6개다.

```mermaid
flowchart LR
  classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
  classDef accent fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:1px
  classDef note fill:#eff6ff,stroke:#60a5fa,color:#1e3a8a,stroke-dasharray:3 2

  subgraph Current["현재 실제 구조 (`app-api` 단일 모듈)"]
    APP["app-api <br /> Spring Boot 실행 모듈"]:::accent
    BATCH["batch <br /> 45 files"]:::primary
    DOMAIN["domain <br /> 673 files"]:::primary
    GLOBAL["global <br /> 154 files"]:::note
    INFRA["infra <br /> 143 files"]:::primary
    RES["resources <br /> db/migration 51 <br /> static/admin 29 <br /> templates/email 6"]:::note
  end

  APP --> BATCH
  APP --> DOMAIN
  APP --> GLOBAL
  APP --> INFRA
  APP --> RES

  GLOBAL -.-> BATCH
  GLOBAL -.-> DOMAIN
  GLOBAL -.-> INFRA
```

## 분리 규칙

이 문서에서 고정하는 분리 규칙은 아래다.

- `@RestController`, `@Controller`, `@MessageMapping`, WebSocket endpoint registration 클래스는 `app:*` 밖에 두지 않는다.
- `@Scheduled`는 `app:batch` 밖에 두지 않는다.
- `JpaRepository`, `JdbcRepository`, QueryDSL 구현, `@EntityScan`, `@EnableJpaRepositories`, Flyway는 `infra:persistence` 밖에 두지 않는다.
- Redis config, cache, ratelimit, Lua 스크립트는 `infra:redis` 밖에 두지 않는다.
- 외부 SDK/HTTP client/AWS/Firebase/PostHog/Discord/Nominatim/AI client는 `infra:*` 밖에 두지 않는다.
- `domain:core`에는 entity, domain service, event, payload, port contract만 남긴다.
- `global` 패키지는 최종 구조에서 남기지 않는다.
- 1차 분리에서는 Java package rename을 강제하지 않는다. 파일 물리 이동과 의존 절단이 먼저다.
- 다만 repository와 외부 adapter는 package 유지보다 port extraction이 우선이다.

## 현재 구조에서의 이동 기준

### 1. 실행체 경계

| 현재 패키지/리소스 | 목표 모듈 | 메모 |
|---|---|---|
| `com.tasteam.ApiApplication` | `app:api` | 현재 단일 부트스트랩 유지, 이후 `AdminApplication`, `BatchApplication` 추가 |
| `com.tasteam.domain.*.controller` | `app:api` 또는 `app:admin` | admin controller는 `app:admin`, 나머지는 `app:api` |
| `com.tasteam.domain.*.controller.docs` | controller와 동일 app 모듈 | docs는 controller와 같이 이동 |
| `com.tasteam.domain.chat.ws` | `app:api` + 일부 `internal:observability` | `ChatMessageWsController`, presence/subscription listener는 `app:api`, metrics/observability listener는 `internal:observability` |
| `com.tasteam.global.health.controller` | `app:api` | health endpoint는 app 진입점에 둔다 |
| `com.tasteam.domain.test.controller` | `app:api` | profile/test gate 유지 |
| `com.tasteam.domain.admin.controller` | `app:admin` | admin 전용 REST와 SPA fallback 포함 |
| `com.tasteam.domain.notification.controller.AdminNotificationController` | `app:admin` | admin broadcast endpoint |
| `com.tasteam.infra.messagequeue.UserActivityOutboxAdminController` | `app:admin` | 운영성 admin endpoint |
| `com.tasteam.infra.messagequeue.trace.MessageQueueTraceAdminController` | `app:admin` | 운영성 admin endpoint |
| `src/main/resources/static/admin/**` | `app:admin` | SPA 정적 리소스 일괄 이동 |
| `com.tasteam.batch/**` | `app:batch` 기준 | scheduler, runner, worker, batch config |
| 현재 `@Scheduled`가 붙은 모든 클래스 | `app:batch` | 실제 비즈니스 로직은 domain/infra에 남기고 trigger만 이동 |

### 2. `global` 분해

| 현재 패키지/파일 | 목표 모듈 | 메모 |
|---|---|---|
| `global.security/**` | `internal:security` | JWT, OAuth, filter, resolver, logout, security config |
| `global.swagger/**` | `internal:web` | swagger 설정과 annotation |
| `global.filter.TraceIdFilter` | `internal:web` | 공통 웹 filter |
| `global.validation/**` | `internal:web` | request validation |
| `global.exception.handler.GlobalExceptionHandler` | `internal:web` | 웹 예외 응답 |
| `global.dto.api/**` | `internal:web` | API 응답 wrapper |
| `global.aop/**` | `internal:observability` | metrics/tracing/logging aspect |
| `global.metrics/**` | `internal:observability` | meter binder, metrics support |
| `global.diagnostics/**` | `internal:observability` | lifecycle diagnostics |
| `global.health.dto/**` | `internal:observability` | health DTO |
| `global.config.AsyncConfig`, `AiAsyncConfig`, `EnvPresenceLogger` | `internal:observability` | executor, async, runtime logging |
| `global.config.WebMvcConfig` | `internal:web` | admin 정적 리소스 핸들러는 `app:admin` 분리 후 그쪽으로 이동 |
| `global.config.DatabaseConfig`, `JpaAuditingConfig`, `QueryDslConfig`, `SpatialFunctionContributor` | `infra:persistence` | JPA/Flyway/QueryDSL bootstrap |
| `global.config.RedisConfig`, `RedisProperties`, `LocalCacheConfig`, `LocalCacheProperties`, `LocalCachingConfigurer`, `JitterExpiry` | `infra:redis` | Redis + Caffeine cache |
| `global.ratelimit/**` | `infra:redis` | Redis 기반 rate limit |
| `global.exception.ErrorCode`, `global.exception.business/**`, `global.exception.external/**`, `global.exception.code/**` | `common:support` | 공용 예외 타입/코드 |
| `global.dto.pagination/**`, `global.utils/**` | `common:support` | 공용 DTO/util |
| `global.config.DomainProperties` | `domain:core` | 현재 `GroupAuthService`가 사용 중인 도메인 설정 |

### 3. `domain` 내부 혼재 영역 정리

`domain`은 현재 비즈니스 코드와 입력/스케줄/영속 adapter가 섞여 있다.
아래 규칙으로 먼저 자른다.

| 현재 패턴 | 목표 모듈 | 메모 |
|---|---|---|
| `domain.<bc>.entity`, `domain.<bc>.service`, `domain.<bc>.event`, `domain.<bc>.api`, `domain.<bc>.application`, `domain.common.Base*` | `domain:core` | 도메인 기본 축 |
| `domain.<bc>.controller`, `domain.<bc>.controller.docs` | `app:api` 또는 `app:admin` | 입력 adapter |
| `domain.<bc>.repository` 중 `JpaRepository`, `Repository`, `@Repository`, QueryDSL impl | `domain:core` port + `infra:persistence` adapter | 그대로 두지 않는다 |
| `domain.analytics.api`, `domain.analytics.application` | `domain:core` | activity 이벤트 모델/오케스트레이션 |
| `domain.analytics.dispatch` | 분해 | `*Sink`, `*Result`, `*Summary`, `*Status`, service는 `domain:core`, `*JdbcRepository`는 `infra:persistence`, scheduler/collector는 `app:batch` 또는 `internal:observability`, PostHog sink는 `infra:analytics` |
| `domain.analytics.persistence` | 분해 | entity/도메인 store contract는 `domain:core`, `*JdbcRepository`는 `infra:persistence` |
| `domain.analytics.resilience` | 분해 | outbox 상태/서비스는 `domain:core`, `*JdbcRepository`는 `infra:persistence`, replay trigger는 `app:batch` |
| `domain.analytics.ingest` | 분해 | controller/docs는 `app:api`, rate limiter는 `infra:redis`, ingest service와 event model은 `domain:core` |
| `domain.notification.consumer` | 분해 | processor는 `domain:core`, MQ consumer/DLQ publisher는 `infra:messaging`, JDBC repo는 `infra:persistence` |
| `domain.notification.outbox` | 분해 | entry/status/summary/service는 `domain:core`, JDBC repo는 `infra:persistence`, scanner는 `app:batch` |
| `domain.chat.stream` | 분해 | stream config/subscriber는 `infra:messaging`, domain event 처리만 `domain:core`에 남김 |
| `domain.restaurant.geocoding` | 분해 | client/config/properties/error code는 `infra:geocode`, geocode 요청 계약이 필요하면 `domain:core`에 port로 남김 |
| `domain.recommendation.importer` | 분해 | facade/validator/command는 `domain:core`, S3 object reader는 `infra:storage`, polling config는 `app:batch` |
| `domain.file.scheduler`, `domain.search.scheduler`, `domain.restaurant.service.analysis`의 `@Scheduled` 메서드 | `app:batch` trigger 분리 | 도메인 서비스에서 스케줄 annotation 제거 |

repository 분리 패턴은 아래를 기준으로 통일한다.

```java
// domain:core
public interface NotificationStore {
    Notification save(Notification notification);
}

// infra:persistence
interface NotificationJpaRepository extends JpaRepository<Notification, Long> {
}

@Repository
class NotificationStoreAdapter implements NotificationStore {
    private final NotificationJpaRepository delegate;
}
```

스케줄 분리 패턴은 아래를 기준으로 통일한다.

```java
// domain:core
public class NotificationOutboxService {
    public void scanPending() { /* business logic */ }
}

// app:batch
@Component
class NotificationOutboxScanJob {
    @Scheduled(fixedDelayString = "${tasteam.notification.outbox.scan-delay:30000}")
    void run() {
        service.scanPending();
    }
}
```

### 4. `infra` 분해

| 현재 패키지 | 목표 모듈 | 메모 |
|---|---|---|
| `infra.messagequeue/**` | `infra:messaging` | Kafka, Redis Stream, MQ config, serialization, trace, outbox adapter |
| `infra.messagequeue`의 admin controller/docs | `app:admin` | 운영 endpoint는 app 경계로 이동 |
| `infra.redis/**` | `infra:redis` | Redis client |
| `infra.storage/**` | `infra:storage` | S3, presigned URL |
| `infra.email/**`, `infra.firebase/**` | `infra:notification` | mail/FCM delivery |
| `infra.analytics/**` | `infra:analytics` | PostHog sink |
| `infra.webhook/**` | `infra:webhook` | Discord/error webhook |
| `infra.geocode/**` | `infra:geocode` | Nominatim client |
| `infra.ai/**` | `infra:ai` | AI/vector client |
| `infra.messaging.ChatEventPublisher` | `infra:messaging` | MQ publish adapter |
| `infra.flyway/**` | `infra:persistence` | Flyway config |

### 5. 리소스 / 테스트 이동

| 현재 리소스/테스트 | 목표 모듈 | 메모 |
|---|---|---|
| `src/main/resources/db/migration/**` | `infra:persistence` | SQL migration |
| `src/main/java/db/migration/**` | `infra:persistence` | Java migration |
| `src/main/resources/data.sql` | `infra:persistence` | DB seed |
| `src/main/resources/META-INF/services/org.hibernate.boot.model.FunctionContributor` | `infra:persistence` | Hibernate spatial function contributor |
| `src/main/resources/redis/lua/**` | `infra:redis` | Lua script |
| `src/main/resources/templates/email/**` | `infra:notification` | mail template |
| `src/main/resources/static/admin/**` | `app:admin` | admin SPA |
| `application*.yml`, `logback-spring.xml` | `app:*` 기준 재배치 | 1차는 `app:api` 유지, `app:admin`/`app:batch` 생성 시 app별 override 분리 |
| `src/testFixtures/java/com/tasteam/fixture/**` | `common:support` testFixtures | 공용 fixture 1차 귀속 |
| `src/test/java/com/tasteam/architecture/**` | 루트 또는 `app:api` 테스트 | 모듈 분리 후 ArchUnit 규칙 추가 |
| 각 테스트 패키지 | 생산 코드와 동일 모듈 | controller test는 app, repository test는 infra:persistence, domain service test는 domain:core |

## 의존 규칙

| From \\ To | `common:support` | `domain:core` | `internal:*` | `infra:*` | `app:*` |
|---|---:|---:|---:|---:|---:|
| `common:support` | X | X | X | X | X |
| `domain:core` | O | X | X | X | X |
| `internal:*` | O | X | X | X | X |
| `infra:*` | O | O | X | X | X |
| `app:*` | O | O | O | O | X |

고정 규칙은 아래다.

- `domain:core`는 `Spring MVC`, `Spring Security`, `Spring Data`, 외부 SDK를 몰라야 한다.
- `internal:*`는 시스템 내부 기술 계층이다. 도메인 엔티티 저장이나 외부 API 호출 구현을 두지 않는다.
- `infra:*`는 도메인 port를 구현하거나 기술 adapter를 제공한다.
- `app:*`만이 controller, scheduler, bootstrap을 가진다.
- `app:admin`은 `app:api`에 의존하지 않는다.
- `app:batch`는 `app:api`에 의존하지 않는다.

## 실행 순서

바로 작업할 때는 아래 순서로 자른다.

```mermaid
flowchart LR
  classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
  classDef accent fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:1px

  A["0. 기준선 고정 <br /> inventory / build / tests"]:::accent
  B["1. common / internal 분리"]:::primary
  C["2. domain port extraction"]:::primary
  D["3. persistence / redis / messaging 분리"]:::primary
  E["4. external infra 분리 <br /> storage / notification / analytics <br /> webhook / geocode / ai"]:::primary
  F["5. app 분리 <br /> api / admin / batch"]:::primary
  G["6. ArchUnit / cleanup"]:::accent

  A --> B --> C --> D --> E --> F --> G
```

| Phase | 작업 | 산출물 | 확인 |
|---|---|---|---|
| 0 | 현재 빌드/테스트/인벤토리 고정 | 기준선 커밋 또는 작업 브랜치 | `./gradlew :app-api:test` |
| 1 | `common:support`, `internal:web`, `internal:security`, `internal:observability` 생성 후 `global` 분해 | `global` 의존 절반 이상 제거 | 각 모듈 `compileJava` |
| 2 | domain 내부의 Spring Data/JDBC/외부 adapter를 port로 끊고 `domain:core`만 남김 | `domain:core`가 framework-light 상태 | `:domain:core:compileJava` |
| 3 | `infra:persistence`, `infra:redis`, `infra:messaging` 생성 및 repository/redis/mq 이동 | DB/Redis/MQ adapter 분리 | repository test, MQ/Redis test |
| 4 | `infra:storage`, `infra:notification`, `infra:analytics`, `infra:webhook`, `infra:geocode`, `infra:ai` 생성 | 외부 adapter 분리 | adapter test, smoke test |
| 5 | `app:api`, `app:admin`, `app:batch` 생성, controller/scheduler/static 리소스 이동 | 단일 `app-api` 제거 가능 상태 | 각 app 부팅 확인 |
| 6 | ArchUnit 규칙, build 정리, 문서/CI 갱신 | 멀티 모듈 기준선 완료 | `./gradlew test` |

## 모듈 생성 순서 메모

바로 작업할 때는 아래 순서를 그대로 따른다.

1. `settings.gradle`에 목표 모듈을 모두 추가한다.
2. 루트 `build.gradle`의 공통 설정은 유지하고, 라이브러리 모듈은 `java-library`, 실행 모듈은 `org.springframework.boot`로 나눈다.
3. `common:support`를 먼저 만들고 `global.exception`, `global.utils`, `global.dto.pagination`부터 뺀다.
4. `internal:security`를 분리해서 `global.security`를 먼저 비운다.
5. `internal:web`와 `internal:observability`로 `global` 나머지를 제거한다.
6. 그 다음에만 `domain:core`의 repository port extraction을 시작한다.
7. `infra:persistence`를 먼저 안정화하고, 그 뒤에 `infra:redis`, `infra:messaging`을 분리한다.
8. 외부 adapter 모듈은 `storage -> notification -> analytics -> webhook -> geocode -> ai` 순으로 자른다.
9. 마지막에 `app:api`, `app:admin`, `app:batch`를 만들어 controller/scheduler/static 리소스를 옮긴다.
10. `app-api` 삭제는 세 app이 모두 독립 부팅된 뒤에만 한다.

## 검증 체크리스트

- `settings.gradle`에 `app-api`만 남아 있지 않은가
- `domain:core`에 `JpaRepository`, `@Repository`, `@RestController`, `@Scheduled`가 남아 있지 않은가
- `global` 패키지가 비었는가
- `static/admin`이 `app:admin`으로 이동했는가
- `db/migration`과 `META-INF/services/...FunctionContributor`가 `infra:persistence`로 이동했는가
- `redis/lua`와 rate limit 구성이 `infra:redis`로 이동했는가
- admin endpoint가 `app:api`가 아니라 `app:admin`에 있는가
- 스케줄 trigger가 `app:batch`에만 있는가
- `ArchitectureRulesTest`에 모듈 경계 금지 규칙을 추가했는가
- 전체 `./gradlew test`가 통과하는가

## 완료 기준

- `settings.gradle`에서 단일 `app-api`만을 기준으로 삼는 구조가 사라진다.
- `domain:core`에서 Spring Data/JDBC/MVC/Security/외부 SDK import가 사라진다.
- `global` 패키지가 사라진다.
- `app:api`, `app:admin`, `app:batch`가 독립적으로 부팅된다.
- `static/admin`은 `app:admin`, `db/migration`은 `infra:persistence`, `templates/email`은 `infra:notification`으로 이동한다.
- `@Scheduled`는 `app:batch`에만 남는다.
- `@RestController`/`@Controller`/`@MessageMapping`은 `app:*`에만 남는다.
- 모듈 이동 이후 문서, 테스트, ArchUnit 규칙이 같이 갱신된다.
