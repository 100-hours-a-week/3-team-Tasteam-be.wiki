# 백엔드 전체 구조 인벤토리

상위 문서: [Backend Workspace](Backend-Workspace)

## 1. 목적과 집계 기준

- 대상 저장소: `3-team-Tasteam-be`
- 생성 방식: `python3 scripts/docs/generate_backend_structure.py --output docs/spec/tech/backend-structure/README.md`
- 스캔 범위: `app-api/src/main/java`, `app-api/src/test/java`, `app-api/src/testFixtures/java`, `app-api/src/main/resources`, `app-api/src/test/resources`
- 타입 수는 선언 기준이다. 같은 파일 안의 중첩 `class`, `record`, `enum`, `interface`, `@interface`도 각각 집계한다.
- 사용자가 요청한 전체 클래스 수는 `class + record + enum` 합계로 먼저 제시하고, `interface + @interface`는 별도 참고 수치로 분리한다.

### 1-1. 현재 스냅샷 핵심 수치

| 구분 | Java 파일 수 | class/record/enum | 전체 타입 선언 |
| --- | --- | --- | --- |
| main | 1012 | 972 | 1130 |
| test | 225 | 469 | 480 |
| fixture | 17 | 17 | 17 |
| 합계 | 1254 | 1458 | 1627 |

### 1-2. 선언 종류별 집계

| 선언 종류 | 개수 |
| --- | --- |
| class | 998 |
| record | 383 |
| enum | 77 |
| interface | 146 |
| @interface | 23 |

### 1-3. 설정 계약 범위

- 애플리케이션 설정은 `app-api/src/main/resources/application*.yml`과 `config/`, `monitoring/`, `docker/`에 분산되어 있다.
- DB 스키마 변경은 `app-api/src/main/resources/db/migration`과 `src/main/java/db/migration`의 Java migration이 함께 책임진다.
- 테스트 설정은 `app-api/src/test/resources/application-test.yml`과 `com.tasteam.config` 테스트 구성 클래스가 함께 정의한다.

## 2. 전체 백엔드 루트 트리

### 2-1. 루트 트리

```text
3-team-Tasteam-be/
├── app-api/
│   ├── src/
│   ├── build.gradle
│   └── Dockerfile
├── config/
│   ├── checkstyle/
│   ├── formatter/
│   └── kafka-connect/
├── deploy/
│   └── codedeploy/
├── docker/
│   ├── grafana/
│   ├── jmx-exporter/
│   ├── kafka-connect/
│   ├── postgis/
│   ├── prometheus/
│   └── tempo/
├── docs/
│   ├── convention/
│   ├── monitoring/
│   ├── policy/
│   ├── spec/
│   ├── test/
│   ├── troubleshooting/
│   ├── grafana-dashboard-spec.md
│   ├── issue-automation.md
│   ├── local-integration-test.md
│   ├── metrics-tech-spec.md
│   └── README.md
├── gradle/
│   ├── flyway/
│   └── wrapper/
├── loadtest/
│   ├── result/
│   ├── results/
│   ├── seed/
│   ├── shared/
│   ├── suites/
│   ├── README.md
│   ├── run-smoke-realistic.sh
│   └── setup.sh
├── monitoring/
│   ├── alloy/
│   ├── grafana/
│   ├── loki/
│   ├── prometheus/
│   ├── tempo/
│   └── README.md
├── scripts/
│   ├── bootstrap/
│   ├── docs/
│   └── troubleshooting/
├── build.gradle
├── CLAUDE.md
├── docker-compose.kafka-monitoring.yml
├── docker-compose.kafka.yml
├── docker-compose.local-monitoring.yml
├── docker-compose.local.yml
├── gradlew
├── gradlew.bat
├── package-lock.json
├── package.json
└── settings.gradle
```

### 2-2. 구조 관계도

```mermaid
flowchart LR
    classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
    classDef accent fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:1px
    classDef note fill:#eff6ff,stroke:#60a5fa,color:#1e3a8a,stroke-dasharray:3 2

    Client["Client <br /> Web / App"]:::accent
    Admin["Admin SPA"]:::accent
    Trigger["Scheduler / Admin Trigger"]:::accent

    subgraph App["app-api 실행 모듈"]
        Api["ApiApplication"]:::accent

        subgraph Inbound["입력 계층"]
            Http["HTTP Controller <br /> public / admin"]:::primary
            Ws["WebSocket / STOMP"]:::primary
            BatchEntry["Batch Runner / Scheduler <br /> ai / analytics / dummy <br /> image / recommendation"]:::primary
        end

        subgraph Domain["도메인 계층"]
            DomainCore["도메인 패키지 <br /> admin / analytics / announcement / auth <br /> batch / chat / common / favorite <br /> file / group / location / main <br /> member / notification / promotion / recommendation <br /> report / restaurant / review / search <br /> subgroup / test"]:::primary
            AsyncDomain["비동기 축 <br /> analytics / chat / file / group <br /> member / notification / recommendation / restaurant <br /> review / search / subgroup"]:::primary
        end

        subgraph Global["공통 계층"]
            Cross["global 패키지 <br /> aop / config / diagnostics / dto <br /> exception / filter / health / metrics <br /> ratelimit / security / swagger / utils <br /> validation"]:::note
        end

        subgraph Infra["인프라 계층"]
            Data["Persistence <br /> PostgreSQL / JPA / Flyway"]:::primary
            Cache["Redis <br /> cache / lua"]:::primary
            Queue["Message Queue <br /> Redis Stream / Kafka"]:::primary
            External["infra 패키지 <br /> ai / analytics / email / firebase <br /> flyway / geocode / messagequeue / messaging <br /> redis / storage / webhook"]:::primary
        end
    end

    Client --> Http
    Admin --> Http
    Client --> Ws
    Trigger --> BatchEntry

    Api --> Http
    Api --> Ws
    Api --> BatchEntry

    Http --> DomainCore
    Ws --> DomainCore
    BatchEntry --> DomainCore

    DomainCore --> Data
    DomainCore --> Cache
    DomainCore --> External
    DomainCore --> AsyncDomain

    AsyncDomain --> Queue
    Queue --> AsyncDomain
    AsyncDomain --> Data
    AsyncDomain --> External

    Cross -.-> Http
    Cross -.-> Ws
    Cross -.-> BatchEntry
    Cross -.-> DomainCore
```

### 2-3. 요청 흐름

```mermaid
sequenceDiagram
    participant Client as Client / Admin / Scheduler
    participant Entry as HTTP Controller / WS / Batch
    participant Global as Global Layer
    participant Domain as Domain Service
    participant Store as JPA Repository / Redis / Resources
    participant Outbox as Event / Outbox
    participant MQ as Redis Stream / Kafka
    participant Worker as Consumer / Dispatcher
    participant External as Storage / Email / Push / Webhook / AI / Geocode

    Client->>Entry: 요청 또는 작업 트리거
    Entry->>Global: 인증, 필터, 검증, 공통 처리
    Global->>Domain: 도메인 요청 전달
    Domain->>Store: 조회, 저장, 캐시, 리소스 접근
    Store-->>Domain: 상태 반환
    Domain-->>Entry: 동기 응답 모델
    Entry-->>Client: HTTP / WS 응답 또는 배치 결과

    opt 비동기 후속 처리
        Domain->>Outbox: 이벤트 기록 또는 아웃박스 적재
        Outbox->>MQ: 메시지 발행
        MQ->>Worker: 큐 소비
        Worker->>Store: 상태 갱신, 재시도 기록
        Worker->>External: 푸시, 이메일, 웹훅, 저장소, AI 호출
    end
```

## 3. `app-api/src/main/java` 전체 패키지 트리

- 표기 규칙: 파일명 뒤 설명은 선언 종류가 아니라 파일 책임과 용도를 적었다.

```text
java/
├── com/
│   └── tasteam/
│       ├── batch/
│       │   ├── ai/
│       │   │   ├── comparison/
│       │   │   │   ├── broker/
│       │   │   │   │   └── SyncRestaurantComparisonJobBroker.java - 동기식 음식점 비교 작업 중개
│       │   │   │   ├── config/
│       │   │   │   │   ├── RestaurantComparisonBatchConfig.java - 음식점 비교 배치 설정
│       │   │   │   │   └── RestaurantComparisonBatchProperties.java - 음식점 비교 배치 설정 프로퍼티
│       │   │   │   ├── runner/
│       │   │   │   │   └── RestaurantComparisonBatchRunner.java - 음식점 비교 배치 실행
│       │   │   │   ├── service/
│       │   │   │   │   └── RestaurantComparisonJobProducer.java - 음식점 비교 작업 발행/전송
│       │   │   │   └── worker/
│       │   │   │       └── RestaurantComparisonJobWorker.java - 음식점 비교 작업 처리
│       │   │   ├── event/
│       │   │   │   └── BatchExecutionFinishedEvent.java - 배치 실행 종료 데이터 모델
│       │   │   ├── report/
│       │   │   │   ├── BatchReportDiscordMessageFactory.java - 배치 신고 Discord 메시지 생성기
│       │   │   │   └── BatchReportWebhookEventListener.java - 배치 신고 웹훅 리스너
│       │   │   ├── review/
│       │   │   │   ├── broker/
│       │   │   │   │   └── SyncReviewAnalysisJobBroker.java - 동기식 리뷰 분석 작업 중개
│       │   │   │   ├── config/
│       │   │   │   │   ├── ReviewAnalysisBatchConfig.java - 리뷰 분석 배치 설정
│       │   │   │   │   └── ReviewAnalysisBatchProperties.java - 리뷰 분석 배치 설정 프로퍼티
│       │   │   │   ├── runner/
│       │   │   │   │   ├── AnalysisRunResult.java - 분석 실행 결과 모델
│       │   │   │   │   ├── ReviewAnalysisBatchRunner.java - 리뷰 분석 배치 실행
│       │   │   │   │   └── ReviewAnalysisRunner.java - 리뷰 분석 실행기
│       │   │   │   ├── service/
│       │   │   │   │   └── ReviewAnalysisJobProducer.java - 리뷰 분석 작업 발행/전송
│       │   │   │   └── worker/
│       │   │   │       └── ReviewAnalysisJobWorker.java - 리뷰 분석 작업 처리
│       │   │   ├── scheduler/
│       │   │   │   ├── DailyAiBatchScheduler.java - 일간 AI 배치 스케줄 실행
│       │   │   │   └── WeeklyRestaurantComparisonScheduler.java - 주간 음식점 비교 스케줄 실행
│       │   │   ├── service/
│       │   │   │   ├── AiBatchFinishService.java - AI 배치 종료 업무 로직
│       │   │   │   ├── AiJobBroker.java - AI 작업 중개 계약
│       │   │   │   ├── AiJobClaimService.java - AI 작업 선점 업무 로직
│       │   │   │   └── UnclosedAiJobStatusCorrectionService.java - 미종료 AI 작업 상태 보정 업무 로직
│       │   │   └── vector/
│       │   │       ├── broker/
│       │   │       │   └── SyncVectorUploadJobBroker.java - 동기식 벡터 업로드 작업 중개
│       │   │       ├── config/
│       │   │       │   ├── VectorUploadBatchConfig.java - 벡터 업로드 배치 설정
│       │   │       │   └── VectorUploadBatchProperties.java - 벡터 업로드 배치 설정 프로퍼티
│       │   │       ├── runner/
│       │   │       │   ├── VectorUploadBatchRunner.java - 벡터 업로드 배치 실행
│       │   │       │   ├── VectorUploadInvokeResult.java - 벡터 업로드 호출 결과 모델
│       │   │       │   ├── VectorUploadRunner.java - 벡터 업로드 실행기
│       │   │       │   └── VectorUploadRunResult.java - 벡터 업로드 실행 결과 모델
│       │   │       ├── service/
│       │   │       │   ├── VectorUploadDataLoadService.java - 벡터 업로드 데이터 로드 업무 로직
│       │   │       │   ├── VectorUploadEpochSyncService.java - 벡터 업로드 에폭 동기식 업무 로직
│       │   │       │   └── VectorUploadJobProducer.java - 벡터 업로드 작업 발행/전송
│       │   │       └── worker/
│       │   │           └── VectorUploadJobWorker.java - 벡터 업로드 작업 처리
│       │   ├── analytics/
│       │   │   └── scheduler/
│       │   │       ├── RawDataExportScheduler.java - 원본 데이터 내보내기 스케줄 실행
│       │   │       └── UserActivityS3SuccessMarkerScheduler.java - 사용자 활동 S3 성공 마커 스케줄 실행
│       │   ├── dummy/
│       │   │   ├── repository/
│       │   │   │   └── DummyDataJdbcRepository.java - 더미 데이터 저장소 구현
│       │   │   ├── service/
│       │   │   │   └── DummyDataSeedService.java - 더미 데이터 시드 업무 로직
│       │   │   └── DummySeedJobTracker.java - 더미 시드 작업 추적기 구현
│       │   ├── image/
│       │   │   └── optimization/
│       │   │       ├── entity/
│       │   │       │   ├── ImageOptimizationJob.java - 이미지 최적화 작업 영속 엔티티
│       │   │       │   └── OptimizationJobStatus.java - 최적화 작업 값 정의
│       │   │       ├── repository/
│       │   │       │   └── ImageOptimizationJobRepository.java - 이미지 최적화 작업 저장소 계약
│       │   │       ├── scheduler/
│       │   │       │   └── ImageOptimizationScheduler.java - 이미지 최적화 스케줄 실행
│       │   │       └── service/
│       │   │           └── ImageOptimizationService.java - 이미지 최적화 업무 로직
│       │   └── recommendation/
│       │       └── runner/
│       │           └── RecommendationImportBatchRunner.java - 추천 적재 배치 실행
│       ├── domain/
│       │   ├── admin/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   ├── AdminAnnouncementControllerDocs.java - 관리자 공지 API 문서 계약
│       │   │   │   │   ├── AdminAuthControllerDocs.java - 관리자 인증 API 문서 계약
│       │   │   │   │   ├── AdminDummyControllerDocs.java - 관리자 더미 API 문서 계약
│       │   │   │   │   ├── AdminFoodCategoryControllerDocs.java - 관리자 음식 카테고리 API 문서 계약
│       │   │   │   │   ├── AdminGeocodingControllerDocs.java - 관리자 지오코딩 API 문서 계약
│       │   │   │   │   ├── AdminGroupControllerDocs.java - 관리자 그룹 API 문서 계약
│       │   │   │   │   ├── AdminJobControllerDocs.java - 관리자 작업 API 문서 계약
│       │   │   │   │   ├── AdminMenuControllerDocs.java - 관리자 메뉴 API 문서 계약
│       │   │   │   │   ├── AdminPromotionControllerDocs.java - 관리자 프로모션 API 문서 계약
│       │   │   │   │   ├── AdminRawDataExportControllerDocs.java - 관리자 원본 데이터 내보내기 API 문서 계약
│       │   │   │   │   ├── AdminRecommendationImportControllerDocs.java - 관리자 추천 적재 API 문서 계약
│       │   │   │   │   ├── AdminReportControllerDocs.java - 관리자 신고 API 문서 계약
│       │   │   │   │   ├── AdminRestaurantControllerDocs.java - 관리자 음식점 API 문서 계약
│       │   │   │   │   ├── AdminReviewControllerDocs.java - 관리자 리뷰 API 문서 계약
│       │   │   │   │   └── AdminScheduleControllerDocs.java - 관리자 일정 API 문서 계약
│       │   │   │   ├── AdminAnnouncementController.java - 관리자 공지 API 엔드포인트
│       │   │   │   ├── AdminAuthController.java - 관리자 인증 API 엔드포인트
│       │   │   │   ├── AdminDummyController.java - 관리자 더미 API 엔드포인트
│       │   │   │   ├── AdminFoodCategoryController.java - 관리자 음식 카테고리 API 엔드포인트
│       │   │   │   ├── AdminGeocodingController.java - 관리자 지오코딩 API 엔드포인트
│       │   │   │   ├── AdminGroupController.java - 관리자 그룹 API 엔드포인트
│       │   │   │   ├── AdminJobController.java - 관리자 작업 API 엔드포인트
│       │   │   │   ├── AdminMenuController.java - 관리자 메뉴 API 엔드포인트
│       │   │   │   ├── AdminPromotionController.java - 관리자 프로모션 API 엔드포인트
│       │   │   │   ├── AdminRawDataExportController.java - 관리자 원본 데이터 내보내기 API 엔드포인트
│       │   │   │   ├── AdminRecommendationImportController.java - 관리자 추천 적재 API 엔드포인트
│       │   │   │   ├── AdminReportController.java - 관리자 신고 API 엔드포인트
│       │   │   │   ├── AdminRestaurantController.java - 관리자 음식점 API 엔드포인트
│       │   │   │   ├── AdminReviewController.java - 관리자 리뷰 API 엔드포인트
│       │   │   │   ├── AdminScheduleController.java - 관리자 일정 API 엔드포인트
│       │   │   │   └── AdminSpaFallbackController.java - 관리자 SPA 폴백 API 엔드포인트
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   ├── AdminAnnouncementCreateRequest.java - 관리자 공지 생성 요청 DTO
│       │   │   │   │   ├── AdminAnnouncementUpdateRequest.java - 관리자 공지 수정 요청 DTO
│       │   │   │   │   ├── AdminDummySeedRequest.java - 관리자 더미 시드 요청 DTO
│       │   │   │   │   ├── AdminFoodCategoryCreateRequest.java - 관리자 음식 카테고리 생성 요청 DTO
│       │   │   │   │   ├── AdminGroupCreateRequest.java - 관리자 그룹 생성 요청 DTO
│       │   │   │   │   ├── AdminLoginRequest.java - 관리자 로그인 요청 DTO
│       │   │   │   │   ├── AdminPromotionCreateRequest.java - 관리자 프로모션 생성 요청 DTO
│       │   │   │   │   ├── AdminPromotionUpdateRequest.java - 관리자 프로모션 수정 요청 DTO
│       │   │   │   │   ├── AdminRawDataExportRequest.java - 관리자 원본 데이터 내보내기 요청 DTO
│       │   │   │   │   ├── AdminRecommendationImportRequest.java - 관리자 추천 적재 요청 DTO
│       │   │   │   │   ├── AdminReportStatusUpdateRequest.java - 관리자 신고 상태 수정 요청 DTO
│       │   │   │   │   ├── AdminRestaurantCreateRequest.java - 관리자 음식점 생성 요청 DTO
│       │   │   │   │   ├── AdminRestaurantSearchCondition.java - 관리자 음식점 검색 Condition 요청 DTO
│       │   │   │   │   └── AdminRestaurantUpdateRequest.java - 관리자 음식점 수정 요청 DTO
│       │   │   │   └── response/
│       │   │   │       ├── AdminAnnouncementDetailResponse.java - 관리자 공지 상세 응답 DTO
│       │   │   │       ├── AdminAnnouncementListItem.java - 관리자 공지 목록 항목 응답 DTO
│       │   │   │       ├── AdminCleanupPendingImageResponse.java - 관리자 정리 대기 이미지 응답 DTO
│       │   │   │       ├── AdminDataCountResponse.java - 관리자 데이터 개수 응답 DTO
│       │   │   │       ├── AdminDummySeedResponse.java - 관리자 더미 시드 응답 DTO
│       │   │   │       ├── AdminGeocodingResponse.java - 관리자 지오코딩 응답 DTO
│       │   │   │       ├── AdminGroupListItem.java - 관리자 그룹 목록 항목 응답 DTO
│       │   │   │       ├── AdminJobResponse.java - 관리자 작업 응답 DTO
│       │   │   │       ├── AdminLoginResponse.java - 관리자 로그인 응답 DTO
│       │   │   │       ├── AdminPendingJobResponse.java - 관리자 대기 작업 응답 DTO
│       │   │   │       ├── AdminPromotionDetailResponse.java - 관리자 프로모션 상세 응답 DTO
│       │   │   │       ├── AdminPromotionListItem.java - 관리자 프로모션 목록 항목 응답 DTO
│       │   │   │       ├── AdminRawDataExportAcceptedResponse.java - 관리자 원본 데이터 내보내기 접수 응답 DTO
│       │   │   │       ├── AdminReportDetailResponse.java - 관리자 신고 상세 응답 DTO
│       │   │   │       ├── AdminReportListItem.java - 관리자 신고 목록 항목 응답 DTO
│       │   │   │       ├── AdminRestaurantDetailResponse.java - 관리자 음식점 상세 응답 DTO
│       │   │   │       ├── AdminRestaurantListItem.java - 관리자 음식점 목록 항목 응답 DTO
│       │   │   │       ├── AdminReviewListItem.java - 관리자 리뷰 목록 항목 응답 DTO
│       │   │   │       ├── AdminUnoptimizedImageResponse.java - 관리자 미최적화 이미지 응답 DTO
│       │   │   │       └── DummySeedStatusResponse.java - 더미 시드 상태 응답 DTO
│       │   │   ├── policy/
│       │   │   │   └── AdminAuthPolicy.java - 관리자 인증 정책
│       │   │   └── service/
│       │   │       ├── AdminAnnouncementService.java - 관리자 공지 업무 로직
│       │   │       ├── AdminGroupService.java - 관리자 그룹 업무 로직
│       │   │       ├── AdminPromotionService.java - 관리자 프로모션 업무 로직
│       │   │       ├── AdminReportService.java - 관리자 신고 업무 로직
│       │   │       ├── AdminRestaurantService.java - 관리자 음식점 업무 로직
│       │   │       └── AdminReviewService.java - 관리자 리뷰 업무 로직
│       │   ├── analytics/
│       │   │   ├── api/
│       │   │   │   ├── ActivityEvent.java - Activity 데이터 모델
│       │   │   │   ├── ActivityEventMapper.java - Activity 이벤트 매퍼 계약
│       │   │   │   └── ActivitySink.java - Activity 싱크 구현
│       │   │   ├── application/
│       │   │   │   ├── mapper/
│       │   │   │   │   ├── GroupMemberJoinedActivityEventMapper.java - 그룹 회원 참여 Activity 이벤트 변환기
│       │   │   │   │   └── ReviewCreatedActivityEventMapper.java - 리뷰 생성 Activity 이벤트 변환기
│       │   │   │   ├── ActivityDomainEventListener.java - Activity 도메인 리스너
│       │   │   │   ├── ActivityEventMapperRegistry.java - Activity 이벤트 매퍼 레지스트리
│       │   │   │   └── ActivityEventOrchestrator.java - Activity 이벤트 Orchestrator 구현
│       │   │   ├── config/
│       │   │   │   └── AnalyticsProperties.java - 분석 설정 프로퍼티
│       │   │   ├── dispatch/
│       │   │   │   ├── AnalyticsDispatchConfig.java - 분석 전달 설정
│       │   │   │   ├── AnalyticsDispatchProperties.java - 분석 전달 설정 프로퍼티
│       │   │   │   ├── UserActivityDispatchCircuitBreaker.java - 사용자 활동 전달 회로 차단기 구현
│       │   │   │   ├── UserActivityDispatchOutboxDispatcher.java - 사용자 활동 전달 아웃박스 Dispatcher 구현
│       │   │   │   ├── UserActivityDispatchOutboxEntry.java - 사용자 활동 전달 아웃박스 Entry 데이터 모델
│       │   │   │   ├── UserActivityDispatchOutboxJdbcRepository.java - 사용자 활동 전달 아웃박스 저장소 구현
│       │   │   │   ├── UserActivityDispatchOutboxMetricsCollector.java - 사용자 활동 전달 아웃박스 메트릭 Collector 구현
│       │   │   │   ├── UserActivityDispatchOutboxService.java - 사용자 활동 전달 아웃박스 업무 로직
│       │   │   │   ├── UserActivityDispatchOutboxStatus.java - 사용자 활동 전달 아웃박스 값 정의
│       │   │   │   ├── UserActivityDispatchOutboxSummary.java - 사용자 활동 전달 아웃박스 요약 모델
│       │   │   │   ├── UserActivityDispatchResult.java - 사용자 활동 전달 결과 모델
│       │   │   │   ├── UserActivityDispatchSink.java - 사용자 활동 전달 싱크 구현
│       │   │   │   ├── UserActivityDispatchSinkRegistry.java - 사용자 활동 전달 싱크 레지스트리 구현
│       │   │   │   └── UserActivityDispatchTarget.java - 사용자 활동 전달 값 정의
│       │   │   ├── export/
│       │   │   │   ├── CsvRowConsumer.java - CSV 행 소비/구독
│       │   │   │   ├── RawDataExportAsyncLauncher.java - 원본 데이터 내보내기 Async 비동기 실행 진입점
│       │   │   │   ├── RawDataExportCommand.java - 원본 데이터 내보내기 명령 모델
│       │   │   │   ├── RawDataExportItemResult.java - 원본 데이터 내보내기 항목 결과 모델
│       │   │   │   ├── RawDataExportResult.java - 원본 데이터 내보내기 결과 모델
│       │   │   │   ├── RawDataExportRuntimeDiagnostics.java - 원본 데이터 내보내기 런타임 진단 구현
│       │   │   │   ├── RawDataExportRuntimeDiagnosticsLogger.java - 원본 데이터 내보내기 런타임 진단 로거 구현
│       │   │   │   ├── RawDataExportService.java - 원본 데이터 내보내기 업무 로직
│       │   │   │   ├── RawDataExportServiceImpl.java - 원본 데이터 내보내기 서비스 구현
│       │   │   │   ├── RawDataExportSourceJdbcRepository.java - 원본 데이터 내보내기 소스 저장소 구현
│       │   │   │   └── RawDataType.java - 원본 데이터 값 정의
│       │   │   ├── ingest/
│       │   │   │   ├── docs/
│       │   │   │   │   └── ClientActivityIngestControllerDocs.java - 클라이언트 Activity Ingest API 문서 계약
│       │   │   │   ├── dto/
│       │   │   │   │   ├── request/
│       │   │   │   │   │   ├── ClientActivityEventItemRequest.java - 클라이언트 Activity 이벤트 항목 요청 DTO
│       │   │   │   │   │   └── ClientActivityEventsIngestRequest.java - 클라이언트 Activity Events Ingest 요청 DTO
│       │   │   │   │   └── response/
│       │   │   │   │       └── ClientActivityEventsIngestResponse.java - 클라이언트 Activity Events Ingest 응답 DTO
│       │   │   │   ├── AnalyticsIngestConfig.java - 분석 Ingest 설정
│       │   │   │   ├── AnalyticsIngestProperties.java - 분석 Ingest 설정 프로퍼티
│       │   │   │   ├── ClientActivityIngestController.java - 클라이언트 Activity Ingest API 엔드포인트
│       │   │   │   ├── ClientActivityIngestRateLimiter.java - 클라이언트 Activity Ingest 속도 Limiter 구현
│       │   │   │   └── ClientActivityIngestService.java - 클라이언트 Activity Ingest 업무 로직
│       │   │   ├── persistence/
│       │   │   │   ├── UserActivityEventEntity.java - 사용자 활동 이벤트 영속 엔티티
│       │   │   │   ├── UserActivityEventJdbcRepository.java - 사용자 활동 이벤트 저장소 구현
│       │   │   │   ├── UserActivityEventStoreService.java - 사용자 활동 이벤트 저장 업무 로직
│       │   │   │   └── UserActivityStoredHook.java - 사용자 활동 저장 연동 훅
│       │   │   └── resilience/
│       │   │       ├── UserActivityReplayMetricsCollector.java - 사용자 활동 재처리 메트릭 Collector 구현
│       │   │       ├── UserActivityReplayResult.java - 사용자 활동 재처리 결과 모델
│       │   │       ├── UserActivityReplayRunner.java - 사용자 활동 재처리 실행기
│       │   │       ├── UserActivityReplayService.java - 사용자 활동 재처리 업무 로직
│       │   │       ├── UserActivitySourceOutboxEntry.java - 사용자 활동 소스 아웃박스 Entry 데이터 모델
│       │   │       ├── UserActivitySourceOutboxJdbcRepository.java - 사용자 활동 소스 아웃박스 저장소 구현
│       │   │       ├── UserActivitySourceOutboxMetricsCollector.java - 사용자 활동 소스 아웃박스 메트릭 Collector 구현
│       │   │       ├── UserActivitySourceOutboxService.java - 사용자 활동 소스 아웃박스 업무 로직
│       │   │       ├── UserActivitySourceOutboxStatus.java - 사용자 활동 소스 아웃박스 값 정의
│       │   │       └── UserActivitySourceOutboxSummary.java - 사용자 활동 소스 아웃박스 요약 모델
│       │   ├── announcement/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── AnnouncementControllerDocs.java - 공지 API 문서 계약
│       │   │   │   └── AnnouncementController.java - 공지 API 엔드포인트
│       │   │   ├── dto/
│       │   │   │   └── response/
│       │   │   │       ├── AnnouncementDetailResponse.java - 공지 상세 응답 DTO
│       │   │   │       └── AnnouncementListResponse.java - 공지 목록 응답 DTO
│       │   │   ├── entity/
│       │   │   │   └── Announcement.java - 공지 영속 엔티티
│       │   │   ├── repository/
│       │   │   │   └── AnnouncementRepository.java - 공지 저장소 계약
│       │   │   └── service/
│       │   │       └── AnnouncementService.java - 공지 업무 로직
│       │   ├── auth/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── AuthApiDocs.java - 인증 API 문서 계약
│       │   │   │   └── AuthController.java - 인증 API 엔드포인트
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   └── TestAuthTokenRequest.java - Test 인증 토큰 요청 DTO
│       │   │   │   └── response/
│       │   │   │       ├── RefreshTokenResponse.java - 리프레시 토큰 응답 DTO
│       │   │   │       └── TestAuthTokenResponse.java - Test 인증 토큰 응답 DTO
│       │   │   ├── entity/
│       │   │   │   └── RefreshToken.java - 리프레시 토큰 영속 엔티티
│       │   │   ├── repository/
│       │   │   │   └── RefreshTokenRepository.java - 리프레시 토큰 저장소 계약
│       │   │   ├── service/
│       │   │   │   ├── TestAuthTokenService.java - Test 인증 토큰 업무 로직
│       │   │   │   └── TokenRefreshService.java - 토큰 리프레시 업무 로직
│       │   │   └── store/
│       │   │       └── JpaRefreshTokenStore.java - Jpa 리프레시 토큰 저장소
│       │   ├── batch/
│       │   │   ├── dto/
│       │   │   │   ├── JobStatusCount.java - 작업 상태 개수 데이터 모델
│       │   │   │   └── JobTypeStatusCount.java - 작업 유형 상태 개수 데이터 모델
│       │   │   ├── entity/
│       │   │   │   ├── AiJob.java - AI 작업 영속 엔티티
│       │   │   │   ├── AiJobStatus.java - AI 작업 값 정의
│       │   │   │   ├── AiJobType.java - AI 작업 값 정의
│       │   │   │   ├── BatchExecution.java - 배치 실행 영속 엔티티
│       │   │   │   ├── BatchExecutionStatus.java - 배치 실행 값 정의
│       │   │   │   └── BatchType.java - 배치 값 정의
│       │   │   └── repository/
│       │   │       ├── AiJobRepository.java - AI 작업 저장소 계약
│       │   │       └── BatchExecutionRepository.java - 배치 실행 저장소 계약
│       │   ├── chat/
│       │   │   ├── config/
│       │   │   │   ├── ChatStreamProperties.java - 채팅 스트림 데이터 모델
│       │   │   │   ├── ChatWebSocketAuthInterceptor.java - 채팅 Web Socket 인증 Interceptor 구현
│       │   │   │   ├── ChatWebSocketConfig.java - 채팅 Web Socket 설정
│       │   │   │   ├── ChatWebSocketHeartbeatConfig.java - 채팅 Web Socket 하트비트 설정
│       │   │   │   └── ChatWebSocketHeartbeatProperties.java - 채팅 Web Socket 하트비트 데이터 모델
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── ChatControllerDocs.java - 채팅 API 문서 계약
│       │   │   │   └── ChatController.java - 채팅 API 엔드포인트
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   ├── ChatMessageFileRequest.java - 채팅 메시지 파일 요청 DTO
│       │   │   │   │   ├── ChatMessageListRequest.java - 채팅 메시지 목록 요청 DTO
│       │   │   │   │   ├── ChatMessageSendRequest.java - 채팅 메시지 Send 요청 DTO
│       │   │   │   │   └── ChatReadCursorUpdateRequest.java - 채팅 조회 커서 수정 요청 DTO
│       │   │   │   ├── response/
│       │   │   │   │   ├── ChatMessageFileItemResponse.java - 채팅 메시지 파일 항목 응답 DTO
│       │   │   │   │   ├── ChatMessageItemResponse.java - 채팅 메시지 항목 응답 DTO
│       │   │   │   │   ├── ChatMessageListResponse.java - 채팅 메시지 목록 응답 DTO
│       │   │   │   │   ├── ChatMessageSendResponse.java - 채팅 메시지 Send 응답 DTO
│       │   │   │   │   └── ChatReadCursorUpdateResponse.java - 채팅 조회 커서 수정 응답 DTO
│       │   │   │   ├── ChatMessageCursor.java - 채팅 메시지 커서 모델
│       │   │   │   ├── ChatMessageQueryDto.java - 채팅 메시지 조회 조회/전달 DTO
│       │   │   │   └── ChatRoomMemberSnapshot.java - 채팅 Room 회원 Snapshot 데이터 모델
│       │   │   ├── entity/
│       │   │   │   ├── ChatMessage.java - 채팅 메시지 영속 엔티티
│       │   │   │   ├── ChatMessageFile.java - 채팅 메시지 파일 영속 엔티티
│       │   │   │   ├── ChatRoom.java - 채팅 Room 영속 엔티티
│       │   │   │   └── ChatRoomMember.java - 채팅 Room 회원 영속 엔티티
│       │   │   ├── event/
│       │   │   │   ├── ChatMessageSentEvent.java - 채팅 메시지 발송 데이터 모델
│       │   │   │   └── SubgroupMemberJoinedSystemMessageListener.java - 서브그룹 회원 참여 System 메시지 리스너
│       │   │   ├── presence/
│       │   │   │   └── ChatRoomPresenceRegistry.java - 채팅 Room 접속 상태 레지스트리 구현
│       │   │   ├── repository/
│       │   │   │   ├── ChatMessageFileRepository.java - 채팅 메시지 파일 저장소 계약
│       │   │   │   ├── ChatMessageRepository.java - 채팅 메시지 저장소 계약
│       │   │   │   ├── ChatRoomMemberRepository.java - 채팅 Room 회원 저장소 계약
│       │   │   │   └── ChatRoomRepository.java - 채팅 Room 저장소 계약
│       │   │   ├── service/
│       │   │   │   └── ChatService.java - 채팅 업무 로직
│       │   │   ├── stream/
│       │   │   │   ├── ChatStreamConfig.java - 채팅 스트림 설정
│       │   │   │   ├── ChatStreamGroupNameProvider.java - 채팅 스트림 그룹 Name 프로바이더
│       │   │   │   ├── ChatStreamKeyResolver.java - 채팅 스트림 Key 리졸버
│       │   │   │   ├── ChatStreamPayload.java - 채팅 스트림 메시지 payload
│       │   │   │   ├── ChatStreamPublisher.java - 채팅 스트림 발행/전송
│       │   │   │   ├── ChatStreamSubscriber.java - 채팅 스트림 소비/구독
│       │   │   │   ├── ChatWsBroadcastEvent.java - 이벤트 모델
│       │   │   │   ├── ChatWsBroadcastPublisher.java - 이벤트 발행
│       │   │   │   └── ChatWsBroadcastSubscriber.java - 이벤트 구독
│       │   │   ├── type/
│       │   │   │   ├── ChatMessageFileType.java - 채팅 메시지 파일 값 정의
│       │   │   │   ├── ChatMessageListMode.java - 채팅 메시지 목록 값 정의
│       │   │   │   └── ChatMessageType.java - 채팅 메시지 값 정의
│       │   │   └── ws/
│       │   │       ├── ChatMessageWsController.java - 채팅 메시지 웹소켓 API 엔드포인트
│       │   │       ├── ChatRoomPresenceListener.java - 채팅 Room 접속 상태 리스너
│       │   │       ├── ChatRoomSubscriptionListener.java - 채팅 Room Subscription 리스너
│       │   │       ├── ChatWebSocketObservabilityListener.java - 채팅 Web Socket 관측성 리스너
│       │   │       └── WebSocketMetricsCollector.java - Web Socket 메트릭 Collector 구현
│       │   ├── common/
│       │   │   ├── repository/
│       │   │   │   ├── QueryDslOrderUtil.java - 조회 Dsl Order 유틸리티
│       │   │   │   └── QueryDslSupport.java - 조회 Dsl 지원 유틸리티
│       │   │   ├── BaseCreatedAtEntity.java - Base 생성 At 영속 엔티티
│       │   │   └── BaseTimeEntity.java - Base Time 영속 엔티티
│       │   ├── favorite/
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   └── FavoriteCreateRequest.java - 찜 생성 요청 DTO
│       │   │   │   ├── response/
│       │   │   │   │   ├── FavoriteCreateResponse.java - 찜 생성 응답 DTO
│       │   │   │   │   ├── FavoritePageTargetsResponse.java - 찜 페이지 Targets 응답 DTO
│       │   │   │   │   ├── FavoriteRestaurantItem.java - 찜 음식점 항목 응답 DTO
│       │   │   │   │   ├── RestaurantFavoriteTargetItem.java - 음식점 찜 대상 항목 응답 DTO
│       │   │   │   │   ├── RestaurantFavoriteTargetsResponse.java - 음식점 찜 Targets 응답 DTO
│       │   │   │   │   └── SubgroupFavoriteRestaurantItem.java - 서브그룹 찜 음식점 항목 응답 DTO
│       │   │   │   ├── FavoriteCountBySubgroupDto.java - 찜 개수 By 서브그룹 조회/전달 DTO
│       │   │   │   ├── FavoriteCursor.java - 찜 커서 모델
│       │   │   │   ├── FavoriteRestaurantQueryDto.java - 찜 음식점 조회 조회/전달 DTO
│       │   │   │   ├── FavoriteSubgroupTargetRow.java - 찜 서브그룹 대상 행 데이터 모델
│       │   │   │   ├── SubgroupFavoriteCursor.java - 서브그룹 찜 커서 모델
│       │   │   │   └── SubgroupFavoriteRestaurantQueryDto.java - 서브그룹 찜 음식점 조회 조회/전달 DTO
│       │   │   ├── entity/
│       │   │   │   ├── MemberFavoriteRestaurant.java - 회원 찜 음식점 영속 엔티티
│       │   │   │   └── SubgroupFavoriteRestaurant.java - 서브그룹 찜 음식점 영속 엔티티
│       │   │   ├── repository/
│       │   │   │   ├── impl/
│       │   │   │   │   ├── MemberFavoriteRestaurantQueryRepositoryImpl.java - 회원 찜 음식점 조회 저장소 구현
│       │   │   │   │   └── SubgroupFavoriteRestaurantQueryRepositoryImpl.java - 서브그룹 찜 음식점 조회 저장소 구현
│       │   │   │   ├── MemberFavoriteRestaurantQueryRepository.java - 회원 찜 음식점 조회 저장소 계약
│       │   │   │   ├── MemberFavoriteRestaurantRepository.java - 회원 찜 음식점 저장소 계약
│       │   │   │   ├── SubgroupFavoriteRestaurantQueryRepository.java - 서브그룹 찜 음식점 조회 저장소 계약
│       │   │   │   └── SubgroupFavoriteRestaurantRepository.java - 서브그룹 찜 음식점 저장소 계약
│       │   │   ├── service/
│       │   │   │   ├── FavoriteAssembler.java - 찜 응답 조립기
│       │   │   │   └── FavoriteService.java - 찜 업무 로직
│       │   │   └── type/
│       │   │       ├── FavoriteState.java - 찜 값 정의
│       │   │       └── FavoriteTargetType.java - 찜 대상 값 정의
│       │   ├── file/
│       │   │   ├── config/
│       │   │   │   ├── FileCleanupProperties.java - 파일 정리 설정 프로퍼티
│       │   │   │   └── FileUploadPolicyProperties.java - 파일 업로드 정책 설정 프로퍼티
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   ├── schema/
│       │   │   │   │   │   └── FileSwaggerSuccessResponses.java - 파일 Swagger 성공 응답 스키마
│       │   │   │   │   └── FileControllerDocs.java - 파일 API 문서 계약
│       │   │   │   └── FileController.java - 파일 API 엔드포인트
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   ├── DomainImageLinkRequest.java - 도메인 이미지 연결 요청 DTO
│       │   │   │   │   ├── ImageSummaryRequest.java - 이미지 요약 요청 DTO
│       │   │   │   │   ├── PresignedUploadFileRequest.java - Presigned 업로드 파일 요청 DTO
│       │   │   │   │   └── PresignedUploadRequest.java - Presigned 업로드 요청 DTO
│       │   │   │   └── response/
│       │   │   │       ├── DomainImageItem.java - 도메인 이미지 항목 응답 DTO
│       │   │   │       ├── DomainImageLinkResponse.java - 도메인 이미지 연결 응답 DTO
│       │   │   │       ├── ImageDetailResponse.java - 이미지 상세 응답 DTO
│       │   │   │       ├── ImageSummaryItem.java - 이미지 요약 항목 응답 DTO
│       │   │   │       ├── ImageSummaryResponse.java - 이미지 요약 응답 DTO
│       │   │   │       ├── ImageUrlResponse.java - 이미지 URL 응답 DTO
│       │   │   │       ├── LinkedDomainResponse.java - 연결된 도메인 응답 DTO
│       │   │   │       ├── PresignedUploadItem.java - Presigned 업로드 항목 응답 DTO
│       │   │   │       └── PresignedUploadResponse.java - Presigned 업로드 응답 DTO
│       │   │   ├── entity/
│       │   │   │   ├── DomainImage.java - 도메인 이미지 영속 엔티티
│       │   │   │   ├── DomainType.java - 도메인 값 정의
│       │   │   │   ├── FilePurpose.java - 파일 용도 값 정의
│       │   │   │   ├── Image.java - 이미지 영속 엔티티
│       │   │   │   └── ImageStatus.java - 이미지 값 정의
│       │   │   ├── repository/
│       │   │   │   ├── DomainImageRepository.java - 도메인 이미지 저장소 계약
│       │   │   │   └── ImageRepository.java - 이미지 저장소 계약
│       │   │   ├── scheduler/
│       │   │   │   └── FileCleanupScheduler.java - 파일 정리 스케줄 실행
│       │   │   ├── service/
│       │   │   │   ├── DomainImageLinker.java - 도메인 이미지 연결기
│       │   │   │   └── FileService.java - 파일 업무 로직
│       │   │   └── validation/
│       │   │       ├── AllowedContentType.java - 허용 콘텐츠 검증 애너테이션
│       │   │       ├── AllowedContentTypeValidator.java - 허용 콘텐츠 유형 검증기
│       │   │       ├── UploadFileSize.java - 업로드 파일 크기 검증 애너테이션
│       │   │       └── UploadFileSizeValidator.java - 업로드 파일 크기 검증기
│       │   ├── group/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── GroupControllerDocs.java - 그룹 API 문서 계약
│       │   │   │   └── GroupController.java - 그룹 API 엔드포인트
│       │   │   ├── dto/
│       │   │   │   ├── GroupCreateRequest.java - 그룹 생성 요청 DTO
│       │   │   │   ├── GroupCreateResponse.java - 그룹 생성 응답 DTO
│       │   │   │   ├── GroupEmailAuthenticationRequest.java - 그룹 이메일 인증 요청 DTO
│       │   │   │   ├── GroupEmailAuthenticationResponse.java - 그룹 이메일 인증 응답 DTO
│       │   │   │   ├── GroupEmailVerificationRequest.java - 그룹 이메일 검증 요청 DTO
│       │   │   │   ├── GroupEmailVerificationResponse.java - 그룹 이메일 검증 응답 DTO
│       │   │   │   ├── GroupGetResponse.java - 그룹 Get 응답 DTO
│       │   │   │   ├── GroupMemberListItem.java - 그룹 회원 목록 항목 데이터 모델
│       │   │   │   ├── GroupMemberListResponse.java - 그룹 회원 목록 응답 DTO
│       │   │   │   ├── GroupPasswordAuthenticationRequest.java - 그룹 비밀번호 인증 요청 DTO
│       │   │   │   ├── GroupPasswordAuthenticationResponse.java - 그룹 비밀번호 인증 응답 DTO
│       │   │   │   └── GroupUpdateRequest.java - 그룹 수정 요청 DTO
│       │   │   ├── entity/
│       │   │   │   ├── Group.java - 그룹 영속 엔티티
│       │   │   │   ├── GroupAuthCode.java - 그룹 인증 코드 영속 엔티티
│       │   │   │   └── GroupMember.java - 그룹 회원 영속 엔티티
│       │   │   ├── event/
│       │   │   │   ├── GroupEventPublisher.java - 그룹 이벤트 발행
│       │   │   │   ├── GroupMemberJoinedEvent.java - 그룹 회원 참여 데이터 모델
│       │   │   │   ├── GroupMemberJoinedMessagePayload.java - 이벤트 모델
│       │   │   │   ├── GroupMemberJoinedMqPublisher.java - 이벤트 발행
│       │   │   │   ├── GroupRequestReviewedEvent.java - 그룹 요청 검토 데이터 모델
│       │   │   │   └── GroupRequestSubmittedEvent.java - 그룹 요청 제출 데이터 모델
│       │   │   ├── repository/
│       │   │   │   ├── impl/
│       │   │   │   │   └── GroupQueryRepositoryImpl.java - 그룹 조회 저장소 구현
│       │   │   │   ├── projection/
│       │   │   │   │   ├── GroupLocationProjection.java - 그룹 위치 조회 projection
│       │   │   │   │   └── GroupMemberCountProjection.java - 그룹 회원 개수 조회 projection
│       │   │   │   ├── GroupAuthCodeRepository.java - 그룹 인증 코드 저장소 계약
│       │   │   │   ├── GroupMemberRepository.java - 그룹 회원 저장소 계약
│       │   │   │   ├── GroupQueryRepository.java - 그룹 조회 저장소 계약
│       │   │   │   └── GroupRepository.java - 그룹 저장소 계약
│       │   │   ├── service/
│       │   │   │   ├── GroupAuthService.java - 그룹 인증 업무 로직
│       │   │   │   ├── GroupCreateService.java - 그룹 생성 업무 로직
│       │   │   │   ├── GroupFacade.java - 그룹 유스케이스 조합
│       │   │   │   ├── GroupImageService.java - 그룹 이미지 업무 로직
│       │   │   │   ├── GroupInviteTokenService.java - 그룹 Invite 토큰 업무 로직
│       │   │   │   └── GroupService.java - 그룹 업무 로직
│       │   │   └── type/
│       │   │       ├── GroupJoinType.java - 그룹 가입 값 정의
│       │   │       ├── GroupStatus.java - 그룹 값 정의
│       │   │       └── GroupType.java - 그룹 값 정의
│       │   ├── location/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── GeocodeControllerDocs.java - 지오코딩 API 문서 계약
│       │   │   │   └── GeocodeController.java - 지오코딩 API 엔드포인트
│       │   │   ├── dto/
│       │   │   │   └── response/
│       │   │   │       └── ReverseGeocodeResponse.java - 역방향 지오코딩 응답 DTO
│       │   │   └── service/
│       │   │       └── GeocodeService.java - 지오코딩 업무 로직
│       │   ├── main/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── MainControllerDocs.java - 메인 API 문서 계약
│       │   │   │   └── MainController.java - 메인 API 엔드포인트
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   └── MainPageRequest.java - 메인 페이지 요청 DTO
│       │   │   │   └── response/
│       │   │   │       ├── AiRecommendResponse.java - AI Recommend 응답 DTO
│       │   │   │       ├── HomePageResponse.java - Home 페이지 응답 DTO
│       │   │   │       ├── MainPageResponse.java - 메인 페이지 응답 DTO
│       │   │   │       └── MainSectionItem.java - DTO
│       │   │   ├── repository/
│       │   │   │   ├── impl/
│       │   │   │   │   └── MainMetadataRepositoryImpl.java - 저장소 구현
│       │   │   │   ├── MainGroupRepository.java - 저장소 계약
│       │   │   │   ├── MainMetadataRepository.java - 저장소 계약
│       │   │   │   └── MainRestaurantRepository.java - 저장소 계약
│       │   │   └── service/
│       │   │       ├── LocationContext.java - 위치 Context 데이터 모델
│       │   │       ├── MainDataService.java - 메인 데이터 업무 로직
│       │   │       ├── MainMetadataLoader.java - 업무 로직
│       │   │       ├── MainSectionCacheService.java - 업무 로직
│       │   │       └── MainService.java - 메인 업무 로직
│       │   ├── member/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── MemberControllerDocs.java - 회원 API 문서 계약
│       │   │   │   └── MemberController.java - 회원 API 엔드포인트
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   └── MemberProfileUpdateRequest.java - 회원 Profile 수정 요청 DTO
│       │   │   │   └── response/
│       │   │   │       ├── GroupRequestPreviewResponse.java - 그룹 요청 미리보기 응답 DTO
│       │   │   │       ├── MemberGroupDetailSummaryResponse.java - 회원 그룹 상세 요약 응답 DTO
│       │   │   │       ├── MemberGroupDetailSummaryRow.java - 회원 그룹 상세 요약 행 응답 DTO
│       │   │   │       ├── MemberGroupSummaryResponse.java - 회원 그룹 요약 응답 DTO
│       │   │   │       ├── MemberGroupSummaryRow.java - 회원 그룹 요약 행 응답 DTO
│       │   │   │       ├── MemberMeResponse.java - 회원 Me 응답 DTO
│       │   │   │       ├── MemberPreviewResponse.java - 회원 미리보기 응답 DTO
│       │   │   │       ├── MemberSubgroupDetailSummaryResponse.java - 회원 서브그룹 상세 요약 응답 DTO
│       │   │   │       ├── MemberSubgroupDetailSummaryRow.java - 회원 서브그룹 상세 요약 행 응답 DTO
│       │   │   │       ├── MemberSubgroupSummaryResponse.java - 회원 서브그룹 요약 응답 DTO
│       │   │   │       ├── MemberSubgroupSummaryRow.java - 회원 서브그룹 요약 행 응답 DTO
│       │   │   │       ├── MemberSummaryResponse.java - 회원 요약 응답 DTO
│       │   │   │       └── ReviewSummaryResponse.java - 리뷰 요약 응답 DTO
│       │   │   ├── entity/
│       │   │   │   ├── oauth/
│       │   │   │   │   └── MemberOAuthAccount.java - 회원 OAuth Account 영속 엔티티
│       │   │   │   ├── Member.java - 회원 영속 엔티티
│       │   │   │   ├── MemberRole.java - 회원 Role 값 정의
│       │   │   │   └── MemberStatus.java - 회원 값 정의
│       │   │   ├── event/
│       │   │   │   └── MemberRegisteredEvent.java - 회원 등록 데이터 모델
│       │   │   ├── repository/
│       │   │   │   ├── MemberOAuthAccountRepository.java - 회원 OAuth Account 저장소 계약
│       │   │   │   └── MemberRepository.java - 회원 저장소 계약
│       │   │   └── service/
│       │   │       └── MemberService.java - 회원 업무 로직
│       │   ├── notification/
│       │   │   ├── consumer/
│       │   │   │   ├── ConsumedNotificationEventJdbcRepository.java - Consumed 알림 이벤트 저장소 구현
│       │   │   │   ├── NotificationDlqPublisher.java - 알림 Dlq 발행/전송
│       │   │   │   ├── NotificationMessageProcessor.java - 알림 메시지 Processor 구현
│       │   │   │   └── NotificationMessageQueueConsumer.java - 알림 메시지 큐 소비/구독
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   ├── AdminNotificationControllerDocs.java - 관리자 알림 API 문서 계약
│       │   │   │   │   └── NotificationControllerDocs.java - 알림 API 문서 계약
│       │   │   │   ├── AdminNotificationController.java - 관리자 알림 API 엔드포인트
│       │   │   │   └── NotificationController.java - 알림 API 엔드포인트
│       │   │   ├── dispatch/
│       │   │   │   ├── EmailCircuitBreaker.java - 이메일 회로 차단기 구현
│       │   │   │   ├── FcmCircuitBreaker.java - FCM 회로 차단기 구현
│       │   │   │   └── NotificationDispatcher.java - 알림 Dispatcher 구현
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   ├── AdminBroadcastAllRequest.java - 관리자 브로드캐스트 All 요청 DTO
│       │   │   │   │   ├── AdminBroadcastEmailRequest.java - 관리자 브로드캐스트 이메일 요청 DTO
│       │   │   │   │   ├── AdminBroadcastPushRequest.java - 관리자 브로드캐스트 푸시 요청 DTO
│       │   │   │   │   ├── AdminMqTestNotificationRequest.java - 요청 DTO
│       │   │   │   │   ├── AdminPushNotificationRequest.java - 관리자 푸시 알림 요청 DTO
│       │   │   │   │   ├── NotificationPreferenceUpdateRequest.java - 알림 환경설정 수정 요청 DTO
│       │   │   │   │   └── PushNotificationTargetRegisterRequest.java - 푸시 알림 대상 Register 요청 DTO
│       │   │   │   └── response/
│       │   │   │       ├── AdminBroadcastResultResponse.java - 관리자 브로드캐스트 결과 응답 DTO
│       │   │   │       ├── AdminMqTestNotificationResponse.java - 응답 DTO
│       │   │   │       ├── AdminPushNotificationResponse.java - 관리자 푸시 알림 응답 DTO
│       │   │   │       ├── NotificationPreferenceResponse.java - 알림 환경설정 응답 DTO
│       │   │   │       ├── NotificationResponse.java - 알림 응답 DTO
│       │   │   │       └── UnreadCountResponse.java - 미읽음 개수 응답 DTO
│       │   │   ├── entity/
│       │   │   │   ├── MemberNotificationPreference.java - 회원 알림 환경설정 영속 엔티티
│       │   │   │   ├── Notification.java - 알림 영속 엔티티
│       │   │   │   ├── NotificationChannel.java - 알림 채널 값 정의
│       │   │   │   ├── NotificationType.java - 알림 값 정의
│       │   │   │   └── PushNotificationTarget.java - 푸시 알림 값 정의
│       │   │   ├── event/
│       │   │   │   ├── AdminBroadcastNotificationEventListener.java - 관리자 브로드캐스트 알림 리스너
│       │   │   │   ├── AdminBroadcastRequestedEvent.java - 관리자 브로드캐스트 요청 데이터 모델
│       │   │   │   ├── ChatNotificationEventListener.java - 채팅 알림 리스너
│       │   │   │   ├── ChatNotificationMetricsCollector.java - 채팅 알림 메트릭 Collector 구현
│       │   │   │   ├── NotificationDomainEventListener.java - 알림 도메인 리스너
│       │   │   │   └── NotificationEventListener.java - 알림 리스너
│       │   │   ├── outbox/
│       │   │   │   ├── NotificationOutboxEntry.java - 알림 아웃박스 Entry 데이터 모델
│       │   │   │   ├── NotificationOutboxJdbcRepository.java - 알림 아웃박스 저장소 구현
│       │   │   │   ├── NotificationOutboxMetricsCollector.java - 알림 아웃박스 메트릭 Collector 구현
│       │   │   │   ├── NotificationOutboxScanner.java - 알림 아웃박스 Scanner 구현
│       │   │   │   ├── NotificationOutboxService.java - 알림 아웃박스 업무 로직
│       │   │   │   ├── NotificationOutboxStatus.java - 알림 아웃박스 값 정의
│       │   │   │   └── NotificationOutboxSummary.java - 알림 아웃박스 요약 모델
│       │   │   ├── payload/
│       │   │   │   └── NotificationRequestedPayload.java - 알림 요청 메시지 payload
│       │   │   ├── repository/
│       │   │   │   ├── NotificationPreferenceRepository.java - 알림 환경설정 저장소 계약
│       │   │   │   ├── NotificationRepository.java - 알림 저장소 계약
│       │   │   │   └── PushNotificationTargetRepository.java - 푸시 알림 대상 저장소 계약
│       │   │   └── service/
│       │   │       ├── FcmPushService.java - FCM 푸시 업무 로직
│       │   │       ├── NotificationBroadcastService.java - 알림 브로드캐스트 업무 로직
│       │   │       ├── NotificationPreferenceService.java - 알림 환경설정 업무 로직
│       │   │       └── NotificationService.java - 알림 업무 로직
│       │   ├── promotion/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── PromotionControllerDocs.java - 프로모션 API 문서 계약
│       │   │   │   └── PromotionController.java - 프로모션 API 엔드포인트
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   └── PromotionSearchRequest.java - 프로모션 검색 요청 DTO
│       │   │   │   ├── response/
│       │   │   │   │   ├── PromotionDetailResponse.java - 프로모션 상세 응답 DTO
│       │   │   │   │   ├── PromotionSummaryResponse.java - 프로모션 요약 응답 DTO
│       │   │   │   │   └── SplashPromotionResponse.java - 스플래시 프로모션 응답 DTO
│       │   │   │   ├── PromotionDetailDto.java - 프로모션 상세 조회/전달 DTO
│       │   │   │   ├── PromotionSummaryDto.java - 프로모션 요약 조회/전달 DTO
│       │   │   │   └── SplashPromotionDto.java - 스플래시 프로모션 조회/전달 DTO
│       │   │   ├── entity/
│       │   │   │   ├── AssetType.java - 에셋 값 정의
│       │   │   │   ├── DisplayChannel.java - 노출 채널 값 정의
│       │   │   │   ├── DisplayStatus.java - 노출 값 정의
│       │   │   │   ├── Promotion.java - 프로모션 영속 엔티티
│       │   │   │   ├── PromotionAsset.java - 프로모션 에셋 영속 엔티티
│       │   │   │   ├── PromotionDisplay.java - 프로모션 노출 영속 엔티티
│       │   │   │   ├── PromotionStatus.java - 프로모션 값 정의
│       │   │   │   └── PublishStatus.java - 배포 값 정의
│       │   │   ├── repository/
│       │   │   │   ├── PromotionAssetRepository.java - 프로모션 에셋 저장소 계약
│       │   │   │   ├── PromotionDisplayRepository.java - 프로모션 노출 저장소 계약
│       │   │   │   ├── PromotionQueryRepository.java - 프로모션 조회 저장소 계약
│       │   │   │   ├── PromotionQueryRepositoryImpl.java - 프로모션 조회 저장소 구현
│       │   │   │   └── PromotionRepository.java - 프로모션 저장소 계약
│       │   │   └── service/
│       │   │       └── PromotionService.java - 프로모션 업무 로직
│       │   ├── recommendation/
│       │   │   ├── entity/
│       │   │   │   ├── RestaurantRecommendationImportCheckpoint.java - 음식점 추천 적재 Checkpoint 영속 엔티티
│       │   │   │   ├── RestaurantRecommendationModel.java - 음식점 추천 Model 영속 엔티티
│       │   │   │   └── RestaurantRecommendationModelStatus.java - 음식점 추천 Model 값 정의
│       │   │   ├── exception/
│       │   │   │   └── RecommendationBusinessException.java - 추천 비즈니스 예외
│       │   │   ├── importer/
│       │   │   │   ├── config/
│       │   │   │   │   ├── RecommendationImportPollingConfig.java - 추천 적재 폴링 설정
│       │   │   │   │   └── RecommendationImportPollingProperties.java - 추천 적재 폴링 설정 프로퍼티
│       │   │   │   ├── DefaultRecommendationResultCsvReader.java - 기본 추천 결과 CSV 리더
│       │   │   │   ├── ParsedRecommendationCsvRow.java - 파싱 추천 CSV 행 데이터 모델
│       │   │   │   ├── RecommendationImportRowValidator.java - 추천 적재 행 검증기
│       │   │   │   ├── RecommendationResultCsvReader.java - 추천 결과 CSV 리더
│       │   │   │   ├── RecommendationResultImportFacade.java - 추천 결과 적재 유스케이스 조합
│       │   │   │   ├── RecommendationResultImportFacadeCommand.java - 추천 결과 적재 퍼사드 명령 모델
│       │   │   │   ├── RecommendationResultImportFacadeImpl.java - 추천 결과 적재 퍼사드 구현 구현
│       │   │   │   ├── RecommendationResultImportRequest.java - 추천 결과 적재 요청 DTO
│       │   │   │   ├── RecommendationResultImportResult.java - 추천 결과 적재 결과 모델
│       │   │   │   ├── RecommendationResultImportService.java - 추천 결과 적재 업무 로직
│       │   │   │   ├── RecommendationResultImportServiceImpl.java - 추천 결과 적재 서비스 구현
│       │   │   │   ├── RecommendationResultObjectReader.java - 추천 결과 객체 리더
│       │   │   │   ├── RecommendationResultS3Target.java - 추천 결과 S3 값 정의
│       │   │   │   ├── S3RecommendationResultObjectReader.java - S3 추천 결과 객체 리더
│       │   │   │   └── S3RecommendationResultPollingService.java - S3 추천 결과 폴링 업무 로직
│       │   │   ├── persistence/
│       │   │   │   ├── RestaurantRecommendationJdbcRepository.java - 음식점 추천 저장소 구현
│       │   │   │   └── RestaurantRecommendationRow.java - 음식점 추천 행 데이터 모델
│       │   │   └── repository/
│       │   │       ├── RestaurantRecommendationImportCheckpointRepository.java - 음식점 추천 적재 Checkpoint 저장소 계약
│       │   │       └── RestaurantRecommendationModelRepository.java - 음식점 추천 Model 저장소 계약
│       │   ├── report/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── ReportControllerDocs.java - 신고 API 문서 계약
│       │   │   │   └── ReportController.java - 신고 API 엔드포인트
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   └── ReportCreateRequest.java - 신고 생성 요청 DTO
│       │   │   │   └── response/
│       │   │   │       ├── ReportCreateResponse.java - 신고 생성 응답 DTO
│       │   │   │       └── ReportListItem.java - 신고 목록 항목 응답 DTO
│       │   │   ├── entity/
│       │   │   │   ├── Report.java - 신고 영속 엔티티
│       │   │   │   ├── ReportCategory.java - 신고 카테고리 값 정의
│       │   │   │   └── ReportStatus.java - 신고 값 정의
│       │   │   ├── repository/
│       │   │   │   └── ReportRepository.java - 신고 저장소 계약
│       │   │   └── service/
│       │   │       └── ReportService.java - 신고 업무 로직
│       │   ├── restaurant/
│       │   │   ├── config/
│       │   │   │   └── GeometryConfig.java - Geometry 설정
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   ├── FoodCategoryControllerDocs.java - 음식 카테고리 API 문서 계약
│       │   │   │   │   ├── MenuControllerDocs.java - 메뉴 API 문서 계약
│       │   │   │   │   └── RestaurantControllerDocs.java - 음식점 API 문서 계약
│       │   │   │   ├── FoodCategoryController.java - 음식 카테고리 API 엔드포인트
│       │   │   │   ├── MenuController.java - 메뉴 API 엔드포인트
│       │   │   │   └── RestaurantController.java - 음식점 API 엔드포인트
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   ├── DayOfWeekJsonDeserializer.java - Day Of Week JSON Deserializer 요청 DTO
│       │   │   │   │   ├── MenuBulkCreateRequest.java - 메뉴 Bulk 생성 요청 DTO
│       │   │   │   │   ├── MenuCategoryCreateRequest.java - 메뉴 카테고리 생성 요청 DTO
│       │   │   │   │   ├── MenuCreateRequest.java - 메뉴 생성 요청 DTO
│       │   │   │   │   ├── NearbyRestaurantQueryParams.java - 근처 음식점 조회 Params 요청 DTO
│       │   │   │   │   ├── RestaurantCreateRequest.java - 음식점 생성 요청 DTO
│       │   │   │   │   ├── RestaurantReviewListRequest.java - 음식점 리뷰 목록 요청 DTO
│       │   │   │   │   ├── RestaurantUpdateRequest.java - 음식점 수정 요청 DTO
│       │   │   │   │   ├── ReviewResponse.java - 리뷰 요청 DTO
│       │   │   │   │   └── WeeklyScheduleRequest.java - 주간 일정 요청 DTO
│       │   │   │   ├── response/
│       │   │   │   │   ├── AiCategoryComparisonResponse.java - AI 카테고리 비교 응답 DTO
│       │   │   │   │   ├── AiCategorySummaryResponse.java - AI 카테고리 요약 응답 DTO
│       │   │   │   │   ├── AiEvidenceResponse.java - AI 근거 응답 DTO
│       │   │   │   │   ├── BusinessHourWeekItem.java - 영업 시간 Week 항목 응답 DTO
│       │   │   │   │   ├── CursorPageResponse.java - 커서 페이지 응답 DTO
│       │   │   │   │   ├── FoodCategoryResponse.java - 음식 카테고리 응답 DTO
│       │   │   │   │   ├── MenuCategoryResponse.java - 메뉴 카테고리 응답 DTO
│       │   │   │   │   ├── MenuItemResponse.java - 메뉴 항목 응답 DTO
│       │   │   │   │   ├── RestaurantAiComparisonResponse.java - 음식점 AI 비교 응답 DTO
│       │   │   │   │   ├── RestaurantAiDetailsResponse.java - 음식점 AI 상세 응답 DTO
│       │   │   │   │   ├── RestaurantAiSentimentResponse.java - 음식점 AI 감성 응답 DTO
│       │   │   │   │   ├── RestaurantAiSummaryResponse.java - 음식점 AI 요약 응답 DTO
│       │   │   │   │   ├── RestaurantCreateResponse.java - 음식점 생성 응답 DTO
│       │   │   │   │   ├── RestaurantDetailResponse.java - 음식점 상세 응답 DTO
│       │   │   │   │   ├── RestaurantImageDto.java - 음식점 이미지 응답 DTO
│       │   │   │   │   ├── RestaurantListItem.java - 음식점 목록 항목 응답 DTO
│       │   │   │   │   ├── RestaurantListResponse.java - 음식점 목록 응답 DTO
│       │   │   │   │   ├── RestaurantMenuResponse.java - 음식점 메뉴 응답 DTO
│       │   │   │   │   └── RestaurantUpdateResponse.java - 음식점 수정 응답 DTO
│       │   │   │   ├── FoodCategoryCode.java - 음식 카테고리 코드 값 정의
│       │   │   │   ├── GeocodingResult.java - 지오코딩 결과 모델
│       │   │   │   ├── GroupRestaurantSearchCondition.java - 그룹 음식점 검색 Condition 데이터 모델
│       │   │   │   ├── NearbyRestaurantSearchCondition.java - 근처 음식점 검색 Condition 데이터 모델
│       │   │   │   ├── RestaurantAiCategoryComparison.java - 음식점 AI 카테고리 비교 데이터 모델
│       │   │   │   ├── RestaurantAiCategorySummary.java - 음식점 AI 카테고리 요약 모델
│       │   │   │   ├── RestaurantAiComparison.java - 음식점 AI 비교 데이터 모델
│       │   │   │   ├── RestaurantAiDetails.java - 음식점 AI 상세 데이터 모델
│       │   │   │   ├── RestaurantAiEvidence.java - 음식점 AI 근거 데이터 모델
│       │   │   │   ├── RestaurantAiSentiment.java - 음식점 AI 감성 데이터 모델
│       │   │   │   ├── RestaurantAiSummary.java - 음식점 AI 요약 모델
│       │   │   │   ├── RestaurantCursor.java - 음식점 커서 모델
│       │   │   │   ├── RestaurantDistanceQueryDto.java - 음식점 Distance 조회 조회/전달 DTO
│       │   │   │   └── RestaurantSearchCondition.java - 음식점 검색 Condition 구현
│       │   │   ├── entity/
│       │   │   │   ├── FoodCategory.java - 음식 카테고리 영속 엔티티
│       │   │   │   ├── Menu.java - 메뉴 영속 엔티티
│       │   │   │   ├── MenuCategory.java - 메뉴 카테고리 영속 엔티티
│       │   │   │   ├── Restaurant.java - 음식점 영속 엔티티
│       │   │   │   ├── RestaurantAddress.java - 음식점 Address 영속 엔티티
│       │   │   │   ├── RestaurantComparison.java - 음식점 비교 영속 엔티티
│       │   │   │   ├── RestaurantFoodCategory.java - 음식점 음식 카테고리 영속 엔티티
│       │   │   │   ├── RestaurantReviewSentiment.java - 음식점 리뷰 감성 영속 엔티티
│       │   │   │   ├── RestaurantReviewSummary.java - 음식점 리뷰 영속 엔티티
│       │   │   │   ├── RestaurantScheduleOverride.java - 음식점 일정 Override 영속 엔티티
│       │   │   │   └── RestaurantWeeklySchedule.java - 음식점 주간 일정 영속 엔티티
│       │   │   ├── event/
│       │   │   │   ├── RestaurantCreatedEvent.java - 음식점 생성 데이터 모델
│       │   │   │   └── RestaurantEventPublisher.java - 음식점 이벤트 발행
│       │   │   ├── geocoding/
│       │   │   │   ├── NaverGeocodingClient.java - 네이버 지오코딩 외부 연동 클라이언트
│       │   │   │   ├── NaverGeocodingErrorCode.java - 네이버 지오코딩 값 정의
│       │   │   │   ├── NaverMapsClientConfig.java - 네이버 지도 클라이언트 설정
│       │   │   │   ├── NaverMapsConfig.java - 네이버 지도 설정
│       │   │   │   └── NaverMapsProperties.java - 네이버 지도 설정 프로퍼티
│       │   │   ├── policy/
│       │   │   │   └── RestaurantSearchPolicy.java - 음식점 검색 정책
│       │   │   ├── repository/
│       │   │   │   ├── impl/
│       │   │   │   │   └── RestaurantQueryRepositoryImpl.java - 음식점 조회 저장소 구현
│       │   │   │   ├── projection/
│       │   │   │   │   ├── MainRestaurantDistanceProjection.java - 메인 음식점 Distance 조회 projection
│       │   │   │   │   ├── RestaurantCategoryProjection.java - 음식점 카테고리 조회 projection
│       │   │   │   │   └── RestaurantLocationProjection.java - 저장소 구현
│       │   │   │   ├── FoodCategoryRepository.java - 음식 카테고리 저장소 계약
│       │   │   │   ├── MenuCategoryRepository.java - 메뉴 카테고리 저장소 계약
│       │   │   │   ├── MenuRepository.java - 메뉴 저장소 계약
│       │   │   │   ├── RestaurantAddressRepository.java - 음식점 Address 저장소 계약
│       │   │   │   ├── RestaurantComparisonRepository.java - 음식점 비교 저장소 계약
│       │   │   │   ├── RestaurantFoodCategoryRepository.java - 음식점 음식 카테고리 저장소 계약
│       │   │   │   ├── RestaurantQueryRepository.java - 음식점 조회 저장소 계약
│       │   │   │   ├── RestaurantRepository.java - 음식점 저장소 계약
│       │   │   │   ├── RestaurantReviewSentimentRepository.java - 음식점 리뷰 감성 저장소 계약
│       │   │   │   ├── RestaurantReviewSummaryRepository.java - 음식점 리뷰 요약 저장소 계약
│       │   │   │   ├── RestaurantScheduleOverrideRepository.java - 음식점 일정 Override 저장소 계약
│       │   │   │   └── RestaurantWeeklyScheduleRepository.java - 음식점 주간 일정 저장소 계약
│       │   │   ├── service/
│       │   │   │   ├── analysis/
│       │   │   │   │   ├── AnalysisLock.java - 분석 잠금 계약
│       │   │   │   │   ├── ComparisonAnalysisTriggerPolicy.java - 비교 분석 트리거 정책
│       │   │   │   │   ├── InMemoryAnalysisLock.java - 인메모리 분석 잠금 구현
│       │   │   │   │   ├── RatioConverter.java - Ratio Converter 구현
│       │   │   │   │   ├── RestaurantAnalysisFacade.java - 음식점 분석 유스케이스 조합
│       │   │   │   │   ├── RestaurantReviewAnalysisPolicyProperties.java - 음식점 리뷰 분석 정책 설정 프로퍼티
│       │   │   │   │   ├── RestaurantReviewAnalysisService.java - 음식점 리뷰 분석 업무 로직
│       │   │   │   │   ├── RestaurantReviewAnalysisSnapshotService.java - 음식점 리뷰 분석 Snapshot 업무 로직
│       │   │   │   │   ├── RestaurantReviewAnalysisStateService.java - 음식점 리뷰 분석 상태 업무 로직
│       │   │   │   │   ├── ReviewCreatedAiAnalysisEventListener.java - 리뷰 생성 AI 분석 리스너
│       │   │   │   │   └── SummarySentimentAnalysisTriggerPolicy.java - 요약 감성 분석 트리거 정책
│       │   │   │   ├── CursorQueryResult.java - 커서 조회 결과 모델
│       │   │   │   ├── FoodCategoryService.java - 음식 카테고리 업무 로직
│       │   │   │   ├── MenuService.java - 메뉴 업무 로직
│       │   │   │   ├── RestaurantAiJsonParser.java - 업무 로직
│       │   │   │   ├── RestaurantAiSummaryService.java - 음식점 AI 요약 업무 로직
│       │   │   │   ├── RestaurantDetailAssembler.java - 음식점 상세 응답 조립기
│       │   │   │   ├── RestaurantImageService.java - 음식점 이미지 업무 로직
│       │   │   │   ├── RestaurantReadService.java - 음식점 조회 업무 로직
│       │   │   │   ├── RestaurantScheduleService.java - 음식점 일정 업무 로직
│       │   │   │   ├── RestaurantService.java - 음식점 업무 로직
│       │   │   │   └── ReviewListResult.java - 리뷰 목록 결과 모델
│       │   │   ├── support/
│       │   │   │   └── GeoUtils.java - Geo 유틸리티
│       │   │   ├── type/
│       │   │   │   ├── AiReviewCategory.java - AI 리뷰 카테고리 값 정의
│       │   │   │   ├── AnalysisStatus.java - 분석 값 정의
│       │   │   │   ├── DayOfWeekCode.java - Day Of Week 코드 값 정의
│       │   │   │   └── ScheduleSource.java - 일정 소스 값 정의
│       │   │   └── validator/
│       │   │       ├── GroupRestaurantSearchConditionValidator.java - 그룹 음식점 검색 Condition 검증기
│       │   │       └── RestaurantFoodCategoryValidator.java - 음식점 음식 카테고리 검증기
│       │   ├── review/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── ReviewControllerDocs.java - 리뷰 API 문서 계약
│       │   │   │   └── ReviewController.java - 리뷰 API 엔드포인트
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   └── ReviewCreateRequest.java - 리뷰 생성 요청 DTO
│       │   │   │   ├── response/
│       │   │   │   │   ├── ReviewCreateResponse.java - 리뷰 생성 응답 DTO
│       │   │   │   │   ├── ReviewDetailResponse.java - 리뷰 상세 응답 DTO
│       │   │   │   │   └── ReviewKeywordItemResponse.java - 리뷰 키워드 항목 응답 DTO
│       │   │   │   ├── RestaurantReviewSearchCondition.java - 음식점 리뷰 검색 Condition 데이터 모델
│       │   │   │   ├── ReviewCursor.java - 리뷰 커서 모델
│       │   │   │   ├── ReviewDetailQueryDto.java - 리뷰 상세 조회 조회/전달 DTO
│       │   │   │   ├── ReviewMemberQueryDto.java - 리뷰 회원 조회 조회/전달 DTO
│       │   │   │   ├── ReviewQueryDto.java - 리뷰 조회 조회/전달 DTO
│       │   │   │   └── ReviewSummaryQueryDto.java - 리뷰 요약 조회 조회/전달 DTO
│       │   │   ├── entity/
│       │   │   │   ├── Keyword.java - Keyword 영속 엔티티
│       │   │   │   ├── KeywordType.java - Keyword 값 정의
│       │   │   │   ├── Review.java - 리뷰 영속 엔티티
│       │   │   │   └── ReviewKeyword.java - 리뷰 키워드 영속 엔티티
│       │   │   ├── event/
│       │   │   │   ├── ReviewCreatedEvent.java - 리뷰 생성 데이터 모델
│       │   │   │   └── ReviewEventPublisher.java - 리뷰 이벤트 발행
│       │   │   ├── repository/
│       │   │   │   ├── impl/
│       │   │   │   │   └── ReviewQueryRepositoryImpl.java - 리뷰 조회 저장소 구현
│       │   │   │   ├── projection/
│       │   │   │   │   └── ReviewKeywordProjection.java - 리뷰 키워드 조회 projection
│       │   │   │   ├── KeywordRepository.java - Keyword 저장소 계약
│       │   │   │   ├── ReviewKeywordRepository.java - 리뷰 키워드 저장소 계약
│       │   │   │   ├── ReviewQueryRepository.java - 리뷰 조회 저장소 계약
│       │   │   │   └── ReviewRepository.java - 리뷰 저장소 계약
│       │   │   └── service/
│       │   │       └── ReviewService.java - 리뷰 업무 로직
│       │   ├── search/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   ├── RecentSearchControllerDocs.java - 최근 검색 API 문서 계약
│       │   │   │   │   └── SearchControllerDocs.java - 검색 API 문서 계약
│       │   │   │   ├── RecentSearchController.java - 최근 검색 API 엔드포인트
│       │   │   │   └── SearchController.java - 검색 API 엔드포인트
│       │   │   ├── dto/
│       │   │   │   ├── request/
│       │   │   │   │   └── SearchRequest.java - 검색 요청 DTO
│       │   │   │   ├── response/
│       │   │   │   │   ├── RecentSearchItem.java - 최근 검색 항목 응답 DTO
│       │   │   │   │   ├── SearchGroupSummary.java - 검색 그룹 응답 DTO
│       │   │   │   │   ├── SearchResponse.java - 검색 응답 DTO
│       │   │   │   │   └── SearchRestaurantItem.java - 검색 음식점 항목 응답 DTO
│       │   │   │   ├── SearchCursor.java - 검색 커서 모델
│       │   │   │   └── SearchRestaurantCursorRow.java - 검색 음식점 커서 행 데이터 모델
│       │   │   ├── entity/
│       │   │   │   └── MemberSearchHistory.java - 회원 검색 이력 영속 엔티티
│       │   │   ├── event/
│       │   │   │   ├── SearchCompletedEvent.java - 검색 완료 데이터 모델
│       │   │   │   ├── SearchEventPublisher.java - 검색 이벤트 발행
│       │   │   │   └── SearchHistoryEventListener.java - 검색 이력 리스너
│       │   │   ├── repository/
│       │   │   │   ├── executor/
│       │   │   │   │   ├── nativesql/
│       │   │   │   │   │   ├── FtsMvRankedExecutor.java - 저장소 구현
│       │   │   │   │   │   ├── GeoFirstHybridExecutor.java - 저장소 구현
│       │   │   │   │   │   ├── HybridSplitExecutor.java - 저장소 구현
│       │   │   │   │   │   ├── MvSinglePassExecutor.java - 저장소 구현
│       │   │   │   │   │   └── ReadModelTwoStepExecutor.java - 저장소 구현
│       │   │   │   │   ├── querydsl/
│       │   │   │   │   │   ├── JoinAggregateQueryExecutor.java - 저장소 구현
│       │   │   │   │   │   ├── OneStepQueryExecutor.java - 저장소 구현
│       │   │   │   │   │   └── TwoStepQueryExecutor.java - 저장소 구현
│       │   │   │   │   ├── NativeSearchExecutorSupport.java - 저장소 구현
│       │   │   │   │   ├── NativeSqlFragments.java - 저장소 구현
│       │   │   │   │   ├── SearchQueryExecutor.java - 저장소 구현
│       │   │   │   │   └── SearchScoreCalculator.java - 저장소 구현
│       │   │   │   ├── impl/
│       │   │   │   │   ├── MemberSearchHistoryQueryRepositoryImpl.java - 회원 검색 이력 조회 저장소 구현
│       │   │   │   │   ├── SearchGroupRepositoryImpl.java - 저장소 구현
│       │   │   │   │   ├── SearchQueryExpressions.java - 저장소 구현
│       │   │   │   │   ├── SearchQueryRepositoryImpl.java - 검색 조회 저장소 구현
│       │   │   │   │   └── SearchRestaurantRepositoryImpl.java - 저장소 구현
│       │   │   │   ├── MemberSearchHistoryQueryRepository.java - 회원 검색 이력 조회 저장소 계약
│       │   │   │   ├── MemberSearchHistoryRepository.java - 회원 검색 이력 저장소 계약
│       │   │   │   ├── SearchGroupRepository.java - 저장소 계약
│       │   │   │   ├── SearchQueryProperties.java - 검색 조회 설정 프로퍼티
│       │   │   │   ├── SearchQueryRepository.java - 검색 조회 저장소 계약
│       │   │   │   ├── SearchQueryStrategy.java - 검색 조회 Strategy 값 정의
│       │   │   │   └── SearchRestaurantRepository.java - 저장소 계약
│       │   │   ├── scheduler/
│       │   │   │   └── SearchMvRefreshScheduler.java - 스케줄 실행
│       │   │   └── service/
│       │   │       ├── SearchDataService.java - 검색 데이터 업무 로직
│       │   │       ├── SearchResultAssembler.java - 업무 로직
│       │   │       └── SearchService.java - 검색 업무 로직
│       │   ├── subgroup/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── SubgroupControllerDocs.java - 서브그룹 API 문서 계약
│       │   │   │   └── SubgroupController.java - 서브그룹 API 엔드포인트
│       │   │   ├── dto/
│       │   │   │   ├── SubgroupChatRoomResponse.java - 서브그룹 채팅 Room 응답 DTO
│       │   │   │   ├── SubgroupCreateRequest.java - 서브그룹 생성 요청 DTO
│       │   │   │   ├── SubgroupCreateResponse.java - 서브그룹 생성 응답 DTO
│       │   │   │   ├── SubgroupDetailResponse.java - 서브그룹 상세 응답 DTO
│       │   │   │   ├── SubgroupJoinRequest.java - 서브그룹 가입 요청 DTO
│       │   │   │   ├── SubgroupJoinResponse.java - 서브그룹 가입 응답 DTO
│       │   │   │   ├── SubgroupListItem.java - 서브그룹 목록 항목 구현
│       │   │   │   ├── SubgroupListResponse.java - 서브그룹 목록 응답 DTO
│       │   │   │   ├── SubgroupMemberCountCursor.java - 서브그룹 회원 개수 커서 모델
│       │   │   │   ├── SubgroupMemberListItem.java - 서브그룹 회원 목록 항목 데이터 모델
│       │   │   │   ├── SubgroupNameCursor.java - 서브그룹 Name 커서 모델
│       │   │   │   └── SubgroupUpdateRequest.java - 서브그룹 수정 요청 DTO
│       │   │   ├── entity/
│       │   │   │   ├── Subgroup.java - 서브그룹 영속 엔티티
│       │   │   │   └── SubgroupMember.java - 서브그룹 회원 영속 엔티티
│       │   │   ├── event/
│       │   │   │   ├── SubgroupEventPublisher.java - 서브그룹 이벤트 발행
│       │   │   │   └── SubgroupMemberJoinedEvent.java - 서브그룹 회원 참여 데이터 모델
│       │   │   ├── repository/
│       │   │   │   ├── SubgroupMemberRepository.java - 서브그룹 회원 저장소 계약
│       │   │   │   └── SubgroupRepository.java - 서브그룹 저장소 계약
│       │   │   ├── service/
│       │   │   │   ├── SubgroupCommandService.java - 서브그룹 Command 업무 로직
│       │   │   │   ├── SubgroupFacade.java - 서브그룹 유스케이스 조합
│       │   │   │   ├── SubgroupQueryService.java - 서브그룹 조회 업무 로직
│       │   │   │   └── SubgroupService.java - 서브그룹 업무 로직
│       │   │   └── type/
│       │   │       ├── SubgroupJoinType.java - 서브그룹 가입 값 정의
│       │   │       └── SubgroupStatus.java - 서브그룹 값 정의
│       │   └── test/
│       │       ├── controller/
│       │       │   ├── docs/
│       │       │   │   ├── TestAuthControllerDocs.java - Test 인증 API 문서 계약
│       │       │   │   ├── TestNotificationControllerDocs.java - API 문서 계약
│       │       │   │   └── WebhookTestControllerDocs.java - 웹훅 Test API 문서 계약
│       │       │   ├── TestAuthController.java - Test 인증 API 엔드포인트
│       │       │   ├── TestNotificationController.java - API 엔드포인트
│       │       │   └── WebhookTestController.java - 웹훅 Test API 엔드포인트
│       │       └── dto/
│       │           └── DevMemberResponse.java - Dev 회원 응답 DTO
│       ├── global/
│       │   ├── aop/
│       │   │   ├── AiAnalysisPerformanceAspect.java - AI 분석 성능 AOP 관측/횡단 처리
│       │   │   ├── ApiLoggingAspect.java - API Logging AOP 관측/횡단 처리
│       │   │   ├── ApiMetricsAspect.java - API 메트릭 AOP 관측/횡단 처리
│       │   │   ├── AsyncPipelineMetricsAspect.java - Async Pipeline 메트릭 AOP 관측/횡단 처리
│       │   │   ├── DbQueryCountAspect.java - 역할 설명 보강 필요
│       │   │   ├── ExceptionLoggingAspect.java - 예외 Logging AOP 관측/횡단 처리
│       │   │   ├── MessageQueueMetricsAspect.java - 메시지 큐 메트릭 AOP 관측/횡단 처리
│       │   │   ├── NotificationProcessingMetricsAspect.java - 역할 설명 보강 필요
│       │   │   ├── ObservedAsyncPipeline.java - Observed Async Pipeline 규칙 애너테이션
│       │   │   ├── ObservedDbQueryCount.java - 역할 설명 보강 필요
│       │   │   ├── ObservedExecutor.java - Observed Executor 규칙 애너테이션
│       │   │   ├── ObservedMqDlq.java - Observed Mq Dlq 규칙 애너테이션
│       │   │   ├── ObservedMqProcess.java - Observed Mq Process 규칙 애너테이션
│       │   │   ├── ObservedOutbox.java - Observed 아웃박스 규칙 애너테이션
│       │   │   ├── ServicePerformanceAspect.java - 서비스 성능 AOP 관측/횡단 처리
│       │   │   ├── TransactionalQueryLoggingAspect.java - Transactional 조회 Logging AOP 관측/횡단 처리
│       │   │   ├── TransactionMetricsAspect.java - Transaction 메트릭 AOP 관측/횡단 처리
│       │   │   ├── TransactionTracingAspect.java - Transaction Tracing AOP 관측/횡단 처리
│       │   │   └── WebhookExceptionAspect.java - 웹훅 예외 AOP 관측/횡단 처리
│       │   ├── config/
│       │   │   ├── AiAsyncConfig.java - AI Async 설정
│       │   │   ├── AsyncConfig.java - Async 설정
│       │   │   ├── DatabaseConfig.java - Database 설정
│       │   │   ├── DomainProperties.java - 도메인 설정 프로퍼티
│       │   │   ├── EnvPresenceLogger.java - Env 접속 상태 로거 구현
│       │   │   ├── JitterExpiry.java - 설정
│       │   │   ├── JpaAuditingConfig.java - Jpa Auditing 설정
│       │   │   ├── LocalCacheConfig.java - 로컬 캐시 설정
│       │   │   ├── LocalCacheProperties.java - 로컬 캐시 설정 프로퍼티
│       │   │   ├── LocalCachingConfigurer.java - 로컬 Caching Configurer 구현
│       │   │   ├── QueryDslConfig.java - 조회 Dsl 설정
│       │   │   ├── RedisConfig.java - Redis 설정
│       │   │   ├── RedisProperties.java - Redis 설정 프로퍼티
│       │   │   ├── SchedulingConfig.java - Scheduling 설정
│       │   │   ├── SpatialFunctionContributor.java - 공간 Function Contributor 구현
│       │   │   └── WebMvcConfig.java - 웹 MVC 설정
│       │   ├── diagnostics/
│       │   │   └── ApplicationLifecycleDiagnosticsLogger.java - 애플리케이션 Lifecycle 진단 로거 구현
│       │   ├── dto/
│       │   │   ├── api/
│       │   │   │   ├── ErrorResponse.java - 오류 응답 DTO
│       │   │   │   ├── FieldErrorResponse.java - Field 오류 응답 DTO
│       │   │   │   └── SuccessResponse.java - 성공 응답 DTO
│       │   │   └── pagination/
│       │   │       ├── CursorPageResponse.java - 커서 페이지 응답 DTO
│       │   │       ├── CursorPagination.java - 커서 Pagination 데이터 모델
│       │   │       ├── OffsetPageResponse.java - Offset 페이지 응답 DTO
│       │   │       └── OffsetPagination.java - Offset Pagination 데이터 모델
│       │   ├── exception/
│       │   │   ├── business/
│       │   │   │   └── BusinessException.java - 비즈니스 예외
│       │   │   ├── code/
│       │   │   │   ├── AnalyticsErrorCode.java - 분석 값 정의
│       │   │   │   ├── AuthErrorCode.java - 인증 값 정의
│       │   │   │   ├── ChatErrorCode.java - 채팅 값 정의
│       │   │   │   ├── CommonErrorCode.java - 공통 값 정의
│       │   │   │   ├── FavoriteErrorCode.java - 찜 값 정의
│       │   │   │   ├── FileErrorCode.java - 파일 값 정의
│       │   │   │   ├── GroupErrorCode.java - 그룹 값 정의
│       │   │   │   ├── MemberErrorCode.java - 회원 값 정의
│       │   │   │   ├── NotificationErrorCode.java - 알림 값 정의
│       │   │   │   ├── PromotionErrorCode.java - 프로모션 값 정의
│       │   │   │   ├── RecommendationErrorCode.java - 추천 값 정의
│       │   │   │   ├── ReportErrorCode.java - 신고 값 정의
│       │   │   │   ├── RestaurantErrorCode.java - 음식점 값 정의
│       │   │   │   ├── ReviewErrorCode.java - 리뷰 값 정의
│       │   │   │   ├── SearchErrorCode.java - 검색 값 정의
│       │   │   │   └── SubgroupErrorCode.java - 서브그룹 값 정의
│       │   │   ├── external/
│       │   │   │   └── ExternalServiceException.java - 외부 서비스 예외
│       │   │   ├── handler/
│       │   │   │   └── GlobalExceptionHandler.java - 전역 예외 핸들러
│       │   │   ├── ErrorCode.java - 오류 코드 오류 코드
│       │   │   └── README.md
│       │   ├── filter/
│       │   │   └── TraceIdFilter.java - 추적 Id 필터
│       │   ├── health/
│       │   │   ├── controller/
│       │   │   │   ├── docs/
│       │   │   │   │   └── HealthCheckApiDocs.java - 헬스 체크 API 문서 계약
│       │   │   │   └── HealthCheckController.java - 헬스 체크 API 엔드포인트
│       │   │   └── dto/
│       │   │       └── response/
│       │   │           ├── HealthCheckResponse.java - 헬스 체크 응답 DTO
│       │   │           └── HealthComponentStatus.java - 헬스 Component 응답 DTO
│       │   ├── metrics/
│       │   │   ├── LocalCacheMetricsBinder.java - 로컬 캐시 메트릭 바인더
│       │   │   ├── MetricLabelPolicy.java - 메트릭 Label 정책
│       │   │   ├── ThreadPoolExecutorMetricsSupport.java - 스레드 풀 Executor 메트릭 지원 유틸리티
│       │   │   └── ThreadPoolMetricsBeanPostProcessor.java - 스레드 풀 메트릭 Bean Post Processor 구현
│       │   ├── ratelimit/
│       │   │   ├── ClientIpResolver.java - 클라이언트 IP 리졸버
│       │   │   ├── RateLimitConfig.java - 속도 제한 설정
│       │   │   ├── RateLimitKeyFactory.java - 속도 제한 Key 생성기
│       │   │   ├── RateLimitPolicy.java - 속도 제한 정책
│       │   │   ├── RateLimitReason.java - 속도 제한 값 정의
│       │   │   ├── RateLimitRequest.java - 속도 제한 요청 DTO
│       │   │   ├── RateLimitResult.java - 속도 제한 결과 모델
│       │   │   └── RedisRateLimiter.java - Redis 속도 Limiter 구현
│       │   ├── security/
│       │   │   ├── common/
│       │   │   │   ├── constants/
│       │   │   │   │   ├── ApiEndpoints.java - API Endpoints 구현
│       │   │   │   │   ├── ApiEndpointSecurityPolicy.java - API Endpoint 보안 정책
│       │   │   │   │   └── SecurityConstants.java - 보안 상수 정의
│       │   │   │   ├── logout/
│       │   │   │   │   └── LogoutAction.java - 로그아웃 동작 계약
│       │   │   │   └── util/
│       │   │   │       ├── NicknameGenerator.java - 닉네임 Generator 구현
│       │   │   │       ├── RedirectUriValidator.java - 리다이렉트 Uri 검증기
│       │   │   │       └── SecurityResponseSender.java - 보안 응답 발행/전송
│       │   │   ├── config/
│       │   │   │   ├── properties/
│       │   │   │   │   ├── CorsProperties.java - CORS 설정 프로퍼티
│       │   │   │   │   └── SecurityCookieProperties.java - 보안 쿠키 설정 프로퍼티
│       │   │   │   ├── CorsConfig.java - CORS 설정
│       │   │   │   ├── PasswordEncoderConfig.java - 비밀번호 Encoder 설정
│       │   │   │   └── SecurityConfig.java - 보안 설정
│       │   │   ├── exception/
│       │   │   │   ├── filter/
│       │   │   │   │   └── FilterChainExceptionFilter.java - 필터 체인 예외 필터
│       │   │   │   ├── handler/
│       │   │   │   │   ├── CustomAccessDeniedHandler.java - 커스텀 접근 거부 핸들러
│       │   │   │   │   └── CustomAuthenticationEntryPoint.java - 커스텀 인증 진입점 구현
│       │   │   │   ├── model/
│       │   │   │   │   ├── CustomAccessDeniedException.java - 커스텀 접근 거부 예외
│       │   │   │   │   └── CustomAuthenticationException.java - 커스텀 인증 예외
│       │   │   │   └── notifier/
│       │   │   │       └── SecurityErrorNotifier.java - 보안 오류 알림기
│       │   │   ├── jwt/
│       │   │   │   ├── annotation/
│       │   │   │   │   ├── CurrentUser.java - 현재 사용자 애너테이션
│       │   │   │   │   └── RefreshToken.java - 리프레시 토큰 애너테이션
│       │   │   │   ├── common/
│       │   │   │   │   ├── JwtCookieConstants.java - JWT 쿠키 상수 정의
│       │   │   │   │   ├── JwtTokenConstants.java - JWT 토큰 상수 정의
│       │   │   │   │   └── RefreshTokenHasher.java - 리프레시 토큰 Hasher 구현
│       │   │   │   ├── config/
│       │   │   │   │   ├── JwtSecurityConfig.java - JWT 보안 설정
│       │   │   │   │   └── WebResolverConfig.java - Web 리졸버 설정
│       │   │   │   ├── filter/
│       │   │   │   │   └── JwtAuthenticationFilter.java - JWT 인증 필터
│       │   │   │   ├── logout/
│       │   │   │   │   └── JwtRefreshTokenLogoutAction.java - JWT 리프레시 토큰 로그아웃 동작
│       │   │   │   ├── properties/
│       │   │   │   │   └── JwtProperties.java - JWT 설정 프로퍼티
│       │   │   │   ├── provider/
│       │   │   │   │   ├── JwtCookieProvider.java - JWT 쿠키 프로바이더
│       │   │   │   │   └── JwtTokenProvider.java - JWT 토큰 프로바이더
│       │   │   │   ├── repository/
│       │   │   │   │   └── RefreshTokenStore.java - 리프레시 토큰 계약
│       │   │   │   └── resolver/
│       │   │   │       ├── CurrentUserArgumentResolver.java - 현재 사용자 Argument 리졸버
│       │   │   │       └── RefreshTokenArgumentResolver.java - 리프레시 토큰 Argument 리졸버
│       │   │   ├── logout/
│       │   │   │   ├── filter/
│       │   │   │   │   └── CustomLogoutFilter.java - 커스텀 로그아웃 필터
│       │   │   │   └── handler/
│       │   │   │       └── LogoutHandler.java - 로그아웃 핸들러
│       │   │   ├── oauth/
│       │   │   │   ├── common/
│       │   │   │   │   └── OAuth2CookieConstants.java - OAuth 2 쿠키 상수 정의
│       │   │   │   ├── config/
│       │   │   │   │   └── OAuth2SecurityConfig.java - OAuth 2 보안 설정
│       │   │   │   ├── cookie/
│       │   │   │   │   └── OAuth2CookieProvider.java - OAuth 2 쿠키 프로바이더
│       │   │   │   ├── dto/
│       │   │   │   │   └── CustomOAuthUserDetails.java - 커스텀 OAuth 사용자 상세 구현
│       │   │   │   ├── handler/
│       │   │   │   │   ├── OAuthLoginFailureHandler.java - OAuth 로그인 실패 핸들러
│       │   │   │   │   └── OAuthLoginSuccessHandler.java - OAuth 로그인 성공 핸들러
│       │   │   │   ├── provider/
│       │   │   │   │   ├── GithubUserInfo.java - Github 사용자 정보 구현
│       │   │   │   │   ├── GoogleUserInfo.java - Google 사용자 정보 구현
│       │   │   │   │   ├── KakaoUserInfo.java - Kakao 사용자 정보 구현
│       │   │   │   │   ├── OAuthUserInfo.java - OAuth 사용자 정보 구현
│       │   │   │   │   └── OAuthUserInfoFactory.java - OAuth 사용자 정보 생성기
│       │   │   │   ├── repository/
│       │   │   │   │   └── HttpCookieOAuth2AuthorizationRequestRepository.java - Http 쿠키 OAuth 2 인가 요청 저장소
│       │   │   │   └── service/
│       │   │   │       └── OAuthLoginService.java - OAuth 로그인 업무 로직
│       │   │   └── user/
│       │   │       ├── dto/
│       │   │       │   ├── CustomUserDetails.java - 커스텀 사용자 상세 구현
│       │   │       │   └── UserAccount.java - 사용자 Account 데이터 모델
│       │   │       └── repository/
│       │   │           ├── impl/
│       │   │           │   └── UserPersistenceAdapter.java - 사용자 Persistence 저장소 구현
│       │   │           └── UserRepositoryPort.java - 사용자 저장소 계약
│       │   ├── swagger/
│       │   │   ├── annotation/
│       │   │   │   ├── CustomErrorResponseDescription.java - 커스텀 오류 애너테이션
│       │   │   │   └── SwaggerTagOrder.java - Swagger Tag Order 애너테이션
│       │   │   ├── config/
│       │   │   │   └── SwaggerConfig.java - Swagger 설정
│       │   │   └── error/
│       │   │       └── code/
│       │   │           ├── auth/
│       │   │           │   └── AuthSwaggerErrorResponseDescription.java - 인증 Swagger 오류 응답 설명 정의
│       │   │           ├── file/
│       │   │           │   └── FileSwaggerErrorResponseDescription.java - 파일 Swagger 오류 응답 설명 정의
│       │   │           ├── group/
│       │   │           │   └── GroupSwaggerErrorResponseDescription.java - 그룹 Swagger 오류 응답 설명 정의
│       │   │           ├── member/
│       │   │           │   └── MemberSwaggerErrorResponseDescription.java - 회원 Swagger 오류 응답 설명 정의
│       │   │           ├── notification/
│       │   │           │   └── NotificationSwaggerErrorResponseDescription.java - 알림 Swagger 오류 응답 설명 정의
│       │   │           ├── restaurant/
│       │   │           │   └── RestaurantSwaggerErrorResponseDescription.java - 음식점 Swagger 오류 응답 설명 정의
│       │   │           ├── subgroup/
│       │   │           │   └── SubgroupSwaggerErrorResponseDescription.java - 서브그룹 Swagger 오류 응답 설명 정의
│       │   │           └── SwaggerErrorResponseDescription.java - Swagger 오류 응답 설명 정의
│       │   ├── utils/
│       │   │   ├── CursorCodec.java - 커서 인코딩/디코딩 유틸리티
│       │   │   ├── CursorPageBuilder.java - 커서 페이지 Builder 구현
│       │   │   ├── JsonNodePatchUtils.java - JSON Node Patch 유틸리티
│       │   │   ├── PaginationParamUtils.java - Pagination Param 유틸리티
│       │   │   └── SerializationUtil.java - Serialization 유틸리티
│       │   └── validation/
│       │       ├── KeywordSecurityPolicy.java - Keyword 보안 정책
│       │       ├── SafeKeyword.java - Safe Keyword 검증 애너테이션
│       │       ├── SafeKeywordValidator.java - Safe Keyword 검증기
│       │       └── ValidationPatterns.java - 검증 Patterns 구현
│       ├── infra/
│       │   ├── ai/
│       │   │   ├── dto/
│       │   │   │   ├── AiComparisonBatchRequest.java - AI 비교 배치 요청 DTO
│       │   │   │   ├── AiComparisonBatchResponse.java - AI 비교 배치 응답 DTO
│       │   │   │   ├── AiComparisonRequest.java - AI 비교 요청 DTO
│       │   │   │   ├── AiDebugInfo.java - AI Debug Info 데이터 모델
│       │   │   │   ├── AiErrorResponse.java - AI 오류 응답 DTO
│       │   │   │   ├── AiReviewModel.java - AI 리뷰 Model 데이터 모델
│       │   │   │   ├── AiSentimentAnalysisDisplayResponse.java - AI 감성 분석 노출 응답 DTO
│       │   │   │   ├── AiSentimentAnalysisResponse.java - AI 감성 분석 응답 DTO
│       │   │   │   ├── AiSentimentBatchRequest.java - AI 감성 배치 요청 DTO
│       │   │   │   ├── AiSentimentBatchResponse.java - AI 감성 배치 응답 DTO
│       │   │   │   ├── AiSentimentRequest.java - AI 감성 요청 DTO
│       │   │   │   ├── AiStrengthsRequest.java - AI 강점 요청 DTO
│       │   │   │   ├── AiStrengthsResponse.java - AI 강점 응답 DTO
│       │   │   │   ├── AiSummaryBatchRequest.java - AI 요약 배치 요청 DTO
│       │   │   │   ├── AiSummaryBatchResponse.java - AI 요약 배치 응답 DTO
│       │   │   │   ├── AiSummaryDisplayResponse.java - AI 요약 노출 응답 DTO
│       │   │   │   ├── AiSummaryRequest.java - AI 요약 요청 DTO
│       │   │   │   ├── AiSummaryResponse.java - AI 요약 응답 DTO
│       │   │   │   ├── AiVectorDeleteBatchRequest.java - AI 벡터 삭제 배치 요청 DTO
│       │   │   │   ├── AiVectorDeleteBatchResponse.java - AI 벡터 삭제 배치 응답 DTO
│       │   │   │   ├── AiVectorDeleteRequest.java - AI 벡터 삭제 요청 DTO
│       │   │   │   ├── AiVectorDeleteResponse.java - AI 벡터 삭제 응답 DTO
│       │   │   │   ├── AiVectorSearchRequest.java - AI 벡터 검색 요청 DTO
│       │   │   │   ├── AiVectorSearchResponse.java - AI 벡터 검색 응답 DTO
│       │   │   │   ├── AiVectorUploadRequest.java - AI 벡터 업로드 요청 DTO
│       │   │   │   ├── AiVectorUploadResponse.java - AI 벡터 업로드 응답 DTO
│       │   │   │   ├── AiVectorUpsertRequest.java - AI 벡터 Upsert 요청 DTO
│       │   │   │   └── AiVectorUpsertResponse.java - AI 벡터 Upsert 응답 DTO
│       │   │   ├── exception/
│       │   │   │   ├── AiBusinessException.java - AI 비즈니스 예외
│       │   │   │   ├── AiErrorCode.java - AI 값 정의
│       │   │   │   └── AiServerException.java - AI Server 예외
│       │   │   ├── AiClient.java - AI 외부 연동 클라이언트
│       │   │   ├── AiClientConfig.java - AI 클라이언트 설정
│       │   │   ├── AiClientProperties.java - AI 클라이언트 설정 프로퍼티
│       │   │   └── FakeAiClient.java - 역할 설명 보강 필요
│       │   ├── analytics/
│       │   │   ├── posthog/
│       │   │   │   ├── PosthogCaptureRequest.java - PostHog Capture 요청 DTO
│       │   │   │   ├── PosthogClient.java - PostHog 외부 연동 클라이언트
│       │   │   │   ├── PosthogConfig.java - PostHog 설정
│       │   │   │   ├── PosthogProperties.java - PostHog 설정 프로퍼티
│       │   │   │   ├── PosthogSink.java - PostHog 싱크 구현
│       │   │   │   └── UserActivityDispatchOutboxEnqueueHook.java - 사용자 활동 전달 아웃박스 Enqueue 연동 훅
│       │   │   └── UserActivityDispatchScheduler.java - 사용자 활동 전달 스케줄 실행
│       │   ├── email/
│       │   │   ├── log/
│       │   │   │   └── LoggingEmailSender.java - Logging 이메일 발행/전송
│       │   │   ├── ses/
│       │   │   │   ├── SesEmailConfig.java - SES 이메일 설정
│       │   │   │   └── SesEmailSender.java - SES 이메일 발행/전송
│       │   │   ├── EmailNotificationProperties.java - 이메일 알림 설정 프로퍼티
│       │   │   └── EmailSender.java - 이메일 발행/전송
│       │   ├── firebase/
│       │   │   ├── FirebaseConfig.java - Firebase 설정
│       │   │   └── FirebaseProperties.java - Firebase 설정 프로퍼티
│       │   ├── flyway/
│       │   │   └── FlywayConfig.java - Flyway 설정
│       │   ├── geocode/
│       │   │   ├── dto/
│       │   │   │   └── NominatimReverseResponse.java - Nominatim 역방향 응답 DTO
│       │   │   └── NominatimClient.java - Nominatim 외부 연동 클라이언트
│       │   ├── messagequeue/
│       │   │   ├── docs/
│       │   │   │   └── UserActivityOutboxAdminControllerDocs.java - 사용자 활동 아웃박스 관리자 API 문서 계약
│       │   │   ├── exception/
│       │   │   │   ├── MessageQueueConsumeException.java - 메시지 큐 Consume 예외
│       │   │   │   ├── MessageQueueNonRetryableException.java - 메시지 큐 Non Retryable 예외
│       │   │   │   ├── MessageQueueOperationException.java - 메시지 큐 Operation 예외
│       │   │   │   └── MessageQueuePublishException.java - 메시지 큐 배포 예외
│       │   │   ├── serialization/
│       │   │   │   ├── JsonQueueMessageSerializer.java - JSON 큐 메시지 직렬화기
│       │   │   │   ├── QueueMessageEnvelope.java - 큐 메시지 Envelope 데이터 모델
│       │   │   │   └── QueueMessageSerializer.java - 큐 메시지 직렬화 계약
│       │   │   ├── trace/
│       │   │   │   ├── docs/
│       │   │   │   │   └── MessageQueueTraceAdminControllerDocs.java - 메시지 큐 추적 관리자 API 문서 계약
│       │   │   │   ├── MessageQueueTraceAdminController.java - 메시지 큐 추적 관리자 API 엔드포인트
│       │   │   │   ├── MessageQueueTraceLog.java - 메시지 큐 추적 Log 구현
│       │   │   │   ├── MessageQueueTraceLogRepository.java - 메시지 큐 추적 Log 저장소 계약
│       │   │   │   ├── MessageQueueTraceLogResponse.java - 메시지 큐 추적 Log 응답 DTO
│       │   │   │   ├── MessageQueueTraceService.java - 메시지 큐 추적 업무 로직
│       │   │   │   └── MessageQueueTraceStage.java - 메시지 큐 추적 Stage 값 정의
│       │   │   ├── DefaultMessageBrokerReceiver.java - 기본 메시지 중개 소비/구독
│       │   │   ├── DefaultMessageBrokerSender.java - 기본 메시지 중개 발행/전송
│       │   │   ├── DefaultQueueEventPublisher.java - 기본 큐 이벤트 발행
│       │   │   ├── DefaultQueueEventSubscriber.java - 기본 큐 이벤트 소비/구독
│       │   │   ├── DefaultTopicNamingPolicy.java - 기본 토픽 이름 지정 정책
│       │   │   ├── KafkaConnectConnectorRegistrar.java - 역할 설명 보강 필요
│       │   │   ├── KafkaMessageQueueConfig.java - Kafka 메시지 큐 설정
│       │   │   ├── KafkaMessageQueueConsumer.java - 이벤트 소비
│       │   │   ├── KafkaMessageQueueProducer.java - 작업 발행/전송
│       │   │   ├── KafkaMessageQueueProperties.java - Kafka 메시지 큐 설정 프로퍼티
│       │   │   ├── KafkaPublishSupport.java - Kafka 배포 지원 유틸리티
│       │   │   ├── MessageBrokerReceiver.java - 메시지 중개 소비/구독
│       │   │   ├── MessageBrokerSender.java - 메시지 중개 발행/전송
│       │   │   ├── MessageQueueConfig.java - 메시지 큐 설정
│       │   │   ├── MessageQueueConsumer.java - 메시지 큐 소비/구독
│       │   │   ├── MessageQueueProducer.java - 메시지 큐 발행/전송
│       │   │   ├── MessageQueueProperties.java - 메시지 큐 설정 프로퍼티
│       │   │   ├── MessageQueueProviderType.java - 메시지 큐 프로바이더 값 정의
│       │   │   ├── MessageQueueStreamContainerConfig.java - 메시지 큐 스트림 Container 설정
│       │   │   ├── MessageQueueSubscription.java - 메시지 큐 Subscription 데이터 모델
│       │   │   ├── NoOpMessageQueueConsumer.java - 비활성 메시지 큐 소비/구독
│       │   │   ├── NoOpMessageQueueProducer.java - 비활성 메시지 큐 발행/전송
│       │   │   ├── QueueEventHeaders.java - 큐 이벤트 헤더 데이터 모델
│       │   │   ├── QueueEventPublisher.java - 큐 이벤트 발행
│       │   │   ├── QueueEventSubscriber.java - 큐 이벤트 소비/구독
│       │   │   ├── QueueMessage.java - 큐 메시지 데이터 모델
│       │   │   ├── QueueMessageHandler.java - 큐 메시지 핸들러
│       │   │   ├── QueueTopic.java - 큐 토픽 값 정의
│       │   │   ├── RedisStreamMessageQueueConsumer.java - Redis 스트림 메시지 큐 소비/구독
│       │   │   ├── RedisStreamMessageQueueProducer.java - Redis 스트림 메시지 큐 발행/전송
│       │   │   ├── SearchCompletedMessagePayload.java - 검색 완료 메시지 메시지 payload
│       │   │   ├── SearchCompletedMessageQueuePublisher.java - 검색 완료 메시지 큐 발행/전송
│       │   │   ├── TopicExpressions.java - 토픽 표현식 구현
│       │   │   ├── TopicNamingPolicy.java - 토픽 이름 지정 정책
│       │   │   ├── TopicSet.java - 토픽 Set 데이터 모델
│       │   │   ├── TracingMessageQueueConsumer.java - Tracing 메시지 큐 소비/구독
│       │   │   ├── TracingMessageQueueProducer.java - Tracing 메시지 큐 발행/전송
│       │   │   ├── UnsupportedMessageQueueConsumer.java - 미지원 메시지 큐 소비/구독
│       │   │   ├── UnsupportedMessageQueueProducer.java - 미지원 메시지 큐 발행/전송
│       │   │   ├── UserActivityOutboxAdminController.java - 사용자 활동 아웃박스 관리자 API 엔드포인트
│       │   │   ├── UserActivityOutboxSummaryResponse.java - 사용자 활동 아웃박스 요약 응답 DTO
│       │   │   ├── UserActivityReplayResponse.java - 사용자 활동 재처리 응답 DTO
│       │   │   ├── UserActivityReplayScheduler.java - 사용자 활동 재처리 스케줄 실행
│       │   │   ├── UserActivityS3Event.java - 사용자 활동 S3 데이터 모델
│       │   │   ├── UserActivityS3SinkPublisher.java - 사용자 활동 S3 싱크 발행/전송
│       │   │   ├── UserActivityS3SinkPublishHook.java - 역할 설명 보강 필요
│       │   │   └── UserActivitySourceOutboxSink.java - 사용자 활동 소스 아웃박스 싱크 구현
│       │   ├── messaging/
│       │   │   └── ChatEventPublisher.java - 채팅 이벤트 발행
│       │   ├── redis/
│       │   │   ├── README.md
│       │   │   ├── RedisClient.java - Redis 외부 연동 클라이언트
│       │   │   └── RedisClientImpl.java - Redis 클라이언트 구현 구현
│       │   ├── storage/
│       │   │   ├── dummy/
│       │   │   │   └── DummyStorageClient.java - 더미 스토리지 외부 연동 클라이언트
│       │   │   ├── s3/
│       │   │   │   ├── policy/
│       │   │   │   │   ├── S3PresignPolicy.java - S3 Presign 데이터 모델
│       │   │   │   │   └── S3PresignPolicyBuilder.java - S3 Presign 정책 Builder 구현
│       │   │   │   ├── S3StorageClient.java - S3 스토리지 외부 연동 클라이언트
│       │   │   │   └── S3StorageConfig.java - S3 스토리지 설정
│       │   │   ├── PresignedPostRequest.java - Presigned Post 요청 DTO
│       │   │   ├── PresignedPostResponse.java - Presigned Post 응답 DTO
│       │   │   ├── PresignedUrlCacheService.java - Presigned URL 캐시 업무 로직
│       │   │   ├── StorageClient.java - 스토리지 외부 연동 클라이언트
│       │   │   └── StorageProperties.java - 스토리지 설정 프로퍼티
│       │   └── webhook/
│       │       ├── discord/
│       │       │   ├── BatchReportDiscordWebhookClient.java - 배치 신고 Discord 웹훅 외부 연동 클라이언트
│       │       │   ├── DiscordMessage.java - Discord 메시지 데이터 모델
│       │       │   ├── DiscordWebhookClient.java - Discord 웹훅 외부 연동 클라이언트
│       │       │   └── DiscordWebhookConfig.java - Discord 웹훅 설정
│       │       ├── event/
│       │       │   ├── ErrorContext.java - 오류 Context 데이터 모델
│       │       │   └── ErrorOccurredEvent.java - 오류 Occurred 데이터 모델
│       │       ├── exception/
│       │       │   └── WebhookException.java - 웹훅 예외
│       │       ├── template/
│       │       │   ├── BusinessExceptionTemplate.java - 비즈니스 예외 Template 구현
│       │       │   ├── SystemExceptionTemplate.java - System 예외 Template 구현
│       │       │   └── WebhookMessageTemplate.java - 웹훅 메시지 Template 구현
│       │       ├── WebhookClient.java - 웹훅 외부 연동 클라이언트
│       │       ├── WebhookErrorEventListener.java - 웹훅 오류 리스너
│       │       ├── WebhookErrorEventPublisher.java - 웹훅 오류 이벤트 발행
│       │       ├── WebhookMessage.java - 웹훅 메시지 데이터 모델
│       │       └── WebhookProperties.java - 웹훅 설정 프로퍼티
│       └── ApiApplication.java - 백엔드 애플리케이션 진입점
└── db/
    └── migration/
        └── R__sync_enum_check_constraints.java - enum check 제약 동기화 Java 마이그레이션
```

## 4. `app-api/src/test/java` 전체 테스트 패키지 트리

- 표기 규칙: 파일명 뒤 설명은 선언 종류가 아니라 파일 책임과 용도를 적었다.

```text
java/
└── com/
    └── tasteam/
        ├── architecture/
        │   └── ArchitectureRulesTest.java - Architecture Rules 테스트
        ├── batch/
        │   ├── ai/
        │   │   └── report/
        │   │       └── BatchReportWebhookEventListenerTest.java - 배치 신고 웹훅 이벤트 리스너 테스트
        │   ├── analytics/
        │   │   └── scheduler/
        │   │       └── UserActivityS3SuccessMarkerSchedulerTest.java - 사용자 활동 S3 성공 마커 Scheduler 테스트
        │   ├── dummy/
        │   │   ├── repository/
        │   │   │   └── DummyDataJdbcRepositoryTest.java - 더미 데이터 Jdbc 저장소 테스트
        │   │   └── service/
        │   │       ├── DummyDataSeedServiceLoadtestAccountTest.java - 더미 데이터 시드 서비스 Loadtest Account 테스트
        │   │       └── DummyDataSeedServiceValidationTest.java - 더미 데이터 시드 서비스 검증 테스트
        │   └── recommendation/
        │       └── runner/
        │           └── RecommendationImportBatchRunnerTest.java - 추천 적재 배치 실행기 테스트
        ├── config/
        │   ├── annotation/
        │   │   ├── ControllerWebMvcTest.java - 컨트롤러 웹 MVC 테스트용 메타 애너테이션
        │   │   ├── EnableSqlLogging.java - SQL 로깅 활성화 애너테이션
        │   │   ├── IntegrationTest.java - 통합 테스트용 메타 애너테이션
        │   │   ├── JobIntegrationTest.java - 작업 통합 테스트용 메타 애너테이션
        │   │   ├── MessageQueueFlowTest.java - 메시지 큐 플로우 테스트용 메타 애너테이션
        │   │   ├── PerformanceTest.java - 성능 테스트용 메타 애너테이션
        │   │   ├── RepositoryJpaTest.java - 저장소 JPA 테스트용 메타 애너테이션
        │   │   ├── ServiceIntegrationTest.java - 서비스 통합 테스트용 메타 애너테이션
        │   │   ├── UnitTest.java - 단위 테스트용 메타 애너테이션
        │   │   └── WithCustomMockUser.java - 커스텀 Mock 사용자 주입 애너테이션
        │   ├── fake/
        │   │   ├── FakeEmailSender.java - Fake 이메일 발행/전송
        │   │   ├── FakeJwtTokenProvider.java - Fake JWT 토큰 프로바이더
        │   │   ├── FakeNaverGeocodingClient.java - Fake 네이버 지오코딩 외부 연동 클라이언트
        │   │   ├── FakeOAuth2Provider.java - Fake OAuth 2 프로바이더
        │   │   └── FakeRestaurantEventPublisher.java - Fake 음식점 이벤트 발행
        │   ├── BaseAdminControllerWebMvcTest.java - 관리자 컨트롤러 웹 MVC 테스트 베이스
        │   ├── BaseControllerWebMvcTest.java - 공통 컨트롤러 웹 MVC 테스트 베이스
        │   ├── EmbeddedRedisConfig.java - Embedded Redis 설정
        │   ├── JpaAuditingConflictTest.java - Jpa Auditing Conflict 테스트
        │   ├── JpaAuditingTestConfig.java - Jpa Auditing Test 설정
        │   ├── QueryDslRepositoryTestConfig.java - 조회 Dsl 저장소 Test 설정
        │   ├── SqlLoggingControl.java - SQL Logging Control 구현
        │   ├── TestcontainersConfiguration.java - Testcontainers 테스트 설정
        │   ├── TestCurrentUserContext.java - 테스트 현재 사용자 컨텍스트
        │   ├── TestSecurityConfig.java - Test 보안 설정
        │   ├── TestStorageConfiguration.java - 테스트 스토리지 설정
        │   └── WithCustomMockUserSecurityContextFactory.java - 커스텀 Mock 사용자 보안 컨텍스트 생성기
        ├── domain/
        │   ├── admin/
        │   │   ├── controller/
        │   │   │   ├── AdminAnnouncementControllerTest.java - 관리자 공지 컨트롤러 테스트
        │   │   │   ├── AdminAuthControllerTest.java - 관리자 인증 컨트롤러 테스트
        │   │   │   ├── AdminDummyControllerTest.java - 관리자 더미 컨트롤러 테스트
        │   │   │   ├── AdminFoodCategoryControllerTest.java - 관리자 음식 카테고리 컨트롤러 테스트
        │   │   │   ├── AdminGeocodingControllerTest.java - 관리자 지오코딩 컨트롤러 테스트
        │   │   │   ├── AdminGroupControllerTest.java - 관리자 그룹 컨트롤러 테스트
        │   │   │   ├── AdminJobControllerTest.java - 관리자 작업 컨트롤러 테스트
        │   │   │   ├── AdminMenuControllerTest.java - 관리자 메뉴 컨트롤러 테스트
        │   │   │   ├── AdminPromotionControllerTest.java - 관리자 프로모션 컨트롤러 테스트
        │   │   │   ├── AdminReportControllerTest.java - 관리자 신고 컨트롤러 테스트
        │   │   │   ├── AdminRestaurantControllerTest.java - 관리자 음식점 컨트롤러 테스트
        │   │   │   ├── AdminReviewControllerTest.java - 관리자 리뷰 컨트롤러 테스트
        │   │   │   ├── AdminScheduleControllerTest.java - 관리자 일정 컨트롤러 테스트
        │   │   │   └── AdminSpaFallbackControllerTest.java - 관리자 SPA 폴백 컨트롤러 테스트
        │   │   ├── dto/
        │   │   │   └── request/
        │   │   │       └── AdminPromotionCreateRequestValidationTest.java - 관리자 프로모션 생성 요청 검증 테스트
        │   │   ├── policy/
        │   │   │   └── AdminAuthPolicyTest.java - 관리자 인증 정책 테스트
        │   │   └── service/
        │   │       ├── AdminGroupImageIntegrationTest.java - 관리자 그룹 이미지 통합 테스트
        │   │       └── AdminRestaurantServiceIntegrationTest.java - 관리자 음식점 서비스 통합 테스트
        │   ├── analytics/
        │   │   ├── application/
        │   │   │   ├── mapper/
        │   │   │   │   ├── GroupMemberJoinedActivityEventMapperTest.java - 그룹 회원 참여 Activity 이벤트 매퍼 테스트
        │   │   │   │   └── ReviewCreatedActivityEventMapperTest.java - 리뷰 생성 Activity 이벤트 매퍼 테스트
        │   │   │   ├── ActivityEventMapperRegistryTest.java - Activity 이벤트 매퍼 레지스트리 테스트
        │   │   │   └── ActivityEventOrchestratorTest.java - Activity 이벤트 Orchestrator 테스트
        │   │   ├── dispatch/
        │   │   │   ├── UserActivityDispatchCircuitBreakerTest.java - 사용자 활동 전달 회로 차단기 테스트
        │   │   │   ├── UserActivityDispatchOutboxDispatcherTest.java - 사용자 활동 전달 아웃박스 Dispatcher 테스트
        │   │   │   └── UserActivityDispatchOutboxMetricsCollectorTest.java - 사용자 활동 전달 아웃박스 메트릭 Collector 테스트
        │   │   ├── export/
        │   │   │   ├── RawDataExportServiceImplTest.java - 원본 데이터 내보내기 서비스 구현 테스트
        │   │   │   └── RawDataExportServiceIntegrationTest.java - 원본 데이터 내보내기 서비스 통합 테스트
        │   │   ├── ingest/
        │   │   │   ├── ClientActivityIngestControllerTest.java - 클라이언트 Activity Ingest 컨트롤러 테스트
        │   │   │   ├── ClientActivityIngestControllerWebMvcTest.java - 클라이언트 Activity Ingest 컨트롤러 웹 MVC 테스트
        │   │   │   ├── ClientActivityIngestRateLimiterTest.java - 클라이언트 Activity Ingest 속도 Limiter 테스트
        │   │   │   └── ClientActivityIngestServiceTest.java - 클라이언트 Activity Ingest 서비스 테스트
        │   │   ├── persistence/
        │   │   │   ├── UserActivityEventJdbcRepositoryTest.java - 사용자 활동 이벤트 Jdbc 저장소 테스트
        │   │   │   └── UserActivityEventStoreServiceTest.java - 사용자 활동 이벤트 저장 서비스 테스트
        │   │   └── resilience/
        │   │       ├── UserActivityReplayRunnerTest.java - 사용자 활동 재처리 실행기 테스트
        │   │       ├── UserActivityReplayServiceTest.java - 사용자 활동 재처리 서비스 테스트
        │   │       └── UserActivitySourceOutboxMetricsCollectorTest.java - 사용자 활동 소스 아웃박스 메트릭 Collector 테스트
        │   ├── announcement/
        │   │   └── controller/
        │   │       └── AnnouncementControllerTest.java - 공지 컨트롤러 테스트
        │   ├── auth/
        │   │   ├── controller/
        │   │   │   └── AuthControllerTest.java - 인증 컨트롤러 테스트
        │   │   ├── entity/
        │   │   │   └── RefreshTokenTest.java - 리프레시 토큰 테스트
        │   │   ├── repository/
        │   │   │   └── RefreshTokenRepositoryTest.java - 리프레시 토큰 저장소 테스트
        │   │   └── service/
        │   │       ├── TestAuthTokenServiceTest.java - Test 인증 토큰 서비스 테스트
        │   │       ├── TokenRefreshServiceConcurrencyPerformanceTest.java - 토큰 리프레시 서비스 동시성 성능 테스트
        │   │       └── TokenRefreshServiceIntegrationTest.java - 토큰 리프레시 서비스 통합 테스트
        │   ├── chat/
        │   │   ├── controller/
        │   │   │   └── ChatControllerTest.java - 채팅 컨트롤러 테스트
        │   │   ├── repository/
        │   │   │   └── ChatSequenceAlignmentRepositoryTest.java - 저장소 테스트
        │   │   └── stream/
        │   │       ├── ChatStreamKeyResolverTest.java - 채팅 스트림 Key 리졸버 테스트
        │   │       ├── ChatStreamPublisherTest.java - 채팅 스트림 발행 테스트
        │   │       ├── ChatStreamSubscriberPubSubTest.java - 테스트
        │   │       ├── ChatWsBroadcastEventTest.java - 테스트
        │   │       ├── ChatWsBroadcastPublisherTest.java - 테스트
        │   │       └── ChatWsBroadcastSubscriberTest.java - 테스트
        │   ├── favorite/
        │   │   ├── entity/
        │   │   │   ├── MemberFavoriteRestaurantTest.java - 회원 찜 음식점 테스트
        │   │   │   └── SubgroupFavoriteRestaurantTest.java - 서브그룹 찜 음식점 테스트
        │   │   ├── repository/
        │   │   │   ├── MemberFavoriteRestaurantRepositoryTest.java - 회원 찜 음식점 저장소 테스트
        │   │   │   └── SubgroupFavoriteRestaurantRepositoryTest.java - 서브그룹 찜 음식점 저장소 테스트
        │   │   └── service/
        │   │       ├── FavoriteConcurrencyPerformanceTest.java - 찜 동시성 성능 테스트
        │   │       ├── FavoriteRestaurantImageIntegrationTest.java - 찜 음식점 이미지 통합 테스트
        │   │       └── FavoriteServiceIntegrationTest.java - 찜 서비스 통합 테스트
        │   ├── file/
        │   │   ├── controller/
        │   │   │   └── FileControllerTest.java - 파일 컨트롤러 테스트
        │   │   ├── entity/
        │   │   │   ├── DomainImageTest.java - 도메인 이미지 테스트
        │   │   │   └── ImageTest.java - 이미지 테스트
        │   │   ├── repository/
        │   │   │   ├── DomainImageRepositoryTest.java - 도메인 이미지 저장소 테스트
        │   │   │   └── ImageRepositoryTest.java - 이미지 저장소 테스트
        │   │   └── service/
        │   │       ├── FileServiceIntegrationTest.java - 파일 서비스 통합 테스트
        │   │       └── GroupSubgroupImageActivationIntegrationTest.java - 그룹 서브그룹 이미지 Activation 통합 테스트
        │   ├── group/
        │   │   ├── controller/
        │   │   │   ├── GroupControllerTest.java - 그룹 컨트롤러 테스트
        │   │   │   └── GroupSubgroupApiSmokeIntegrationTest.java - 그룹 서브그룹 API Smoke 통합 테스트
        │   │   ├── entity/
        │   │   │   └── GroupMemberTest.java - 그룹 회원 테스트
        │   │   ├── event/
        │   │   │   └── GroupMemberJoinedMqPublisherTest.java - 테스트
        │   │   ├── repository/
        │   │   │   ├── GroupMemberRepositoryTest.java - 그룹 회원 저장소 테스트
        │   │   │   └── GroupQueryRepositoryTest.java - 그룹 조회 저장소 테스트
        │   │   ├── service/
        │   │   │   ├── GroupAuthServiceRateLimitTest.java - 그룹 인증 서비스 속도 제한 테스트
        │   │   │   ├── GroupEmailRateLimitIntegrationTest.java - 그룹 이메일 속도 제한 통합 테스트
        │   │   │   └── GroupServiceIntegrationTest.java - 그룹 서비스 통합 테스트
        │   │   └── type/
        │   │       └── GroupTypeTest.java - 그룹 유형 테스트
        │   ├── location/
        │   │   └── controller/
        │   │       └── GeocodeControllerTest.java - 지오코딩 컨트롤러 테스트
        │   ├── main/
        │   │   ├── controller/
        │   │   │   └── MainControllerTest.java - 메인 컨트롤러 테스트
        │   │   └── service/
        │   │       ├── MainServiceIntegrationTest.java - 메인 서비스 통합 테스트
        │   │       └── MainServiceTest.java - 서비스 테스트
        │   ├── member/
        │   │   ├── controller/
        │   │   │   └── MemberControllerTest.java - 회원 컨트롤러 테스트
        │   │   ├── entity/
        │   │   │   └── MemberTest.java - 회원 테스트
        │   │   ├── repository/
        │   │   │   ├── MemberOAuthAccountRepositoryTest.java - 회원 OAuth Account 저장소 테스트
        │   │   │   └── MemberRepositoryTest.java - 회원 저장소 테스트
        │   │   └── service/
        │   │       └── MemberProfileImageIntegrationTest.java - 회원 Profile 이미지 통합 테스트
        │   ├── notification/
        │   │   ├── consumer/
        │   │   │   ├── ConsumedNotificationEventRepositoryTest.java - 저장소 테스트
        │   │   │   └── NotificationMessageQueueConsumerTest.java - 알림 메시지 큐 소비 테스트
        │   │   ├── controller/
        │   │   │   ├── AdminNotificationControllerTest.java - 관리자 알림 컨트롤러 테스트
        │   │   │   └── NotificationControllerTest.java - 알림 컨트롤러 테스트
        │   │   ├── dispatch/
        │   │   │   └── NotificationDispatcherAtomicityTest.java - 테스트
        │   │   ├── event/
        │   │   │   ├── AdminBroadcastNotificationEventListenerTest.java - 테스트
        │   │   │   ├── ChatNotificationEventListenerTest.java - 테스트
        │   │   │   ├── NotificationDomainEventListenerTest.java - 테스트
        │   │   │   └── NotificationEventListenerTest.java - 알림 이벤트 리스너 테스트
        │   │   ├── outbox/
        │   │   │   ├── NotificationOutboxAtomicityIntegrationTest.java - 통합 테스트
        │   │   │   ├── NotificationOutboxMetricsCollectorTest.java - 알림 아웃박스 메트릭 Collector 테스트
        │   │   │   ├── NotificationOutboxScannerTest.java - 테스트
        │   │   │   └── NotificationOutboxServiceTest.java - 서비스 테스트
        │   │   └── service/
        │   │       └── NotificationServiceIntegrationTest.java - 알림 서비스 통합 테스트
        │   ├── promotion/
        │   │   ├── controller/
        │   │   │   └── PromotionControllerTest.java - 프로모션 컨트롤러 테스트
        │   │   ├── entity/
        │   │   │   ├── DisplayStatusTest.java - 노출 상태 테스트
        │   │   │   ├── PromotionStatusTest.java - 프로모션 상태 테스트
        │   │   │   └── PromotionTest.java - 프로모션 테스트
        │   │   └── repository/
        │   │       └── PromotionQueryRepositoryTest.java - 프로모션 조회 저장소 테스트
        │   ├── recommendation/
        │   │   ├── exception/
        │   │   │   └── RecommendationBusinessExceptionTest.java - 추천 비즈니스 예외 테스트
        │   │   └── importer/
        │   │       ├── DefaultRecommendationResultCsvReaderTest.java - 기본 추천 결과 CSV 리더 테스트
        │   │       ├── RecommendationImportRowValidatorTest.java - 추천 적재 행 Validator 테스트
        │   │       ├── RecommendationResultImportFacadeCommandTest.java - 추천 결과 적재 퍼사드 Command 테스트
        │   │       ├── RecommendationResultImportFacadeImplTest.java - 추천 결과 적재 퍼사드 구현 테스트
        │   │       ├── RecommendationResultImportRequestTest.java - 추천 결과 적재 요청 테스트
        │   │       ├── RecommendationResultImportServiceImplTest.java - 추천 결과 적재 서비스 구현 테스트
        │   │       ├── S3RecommendationResultObjectReaderTest.java - S3 추천 결과 객체 리더 테스트
        │   │       └── S3RecommendationResultPollingServiceTest.java - S3 추천 결과 폴링 서비스 테스트
        │   ├── report/
        │   │   └── controller/
        │   │       └── ReportControllerTest.java - 신고 컨트롤러 테스트
        │   ├── restaurant/
        │   │   ├── controller/
        │   │   │   ├── FoodCategoryControllerTest.java - 음식 카테고리 컨트롤러 테스트
        │   │   │   ├── MenuControllerTest.java - 메뉴 컨트롤러 테스트
        │   │   │   └── RestaurantControllerTest.java - 음식점 컨트롤러 테스트
        │   │   ├── dto/
        │   │   │   └── request/
        │   │   │       └── WeeklyScheduleRequestTest.java - 주간 일정 요청 테스트
        │   │   └── service/
        │   │       ├── analysis/
        │   │       │   ├── ComparisonAnalysisTriggerPolicyTest.java - 비교 분석 트리거 정책 테스트
        │   │       │   ├── InMemoryAnalysisLockTest.java - 인메모리 분석 잠금 테스트
        │   │       │   ├── RestaurantReviewCreatedAiAnalysisServiceTest.java - 음식점 리뷰 생성 AI 분석 서비스 테스트
        │   │       │   ├── ReviewCreatedAiAnalysisEventListenerTest.java - 리뷰 생성 AI 분석 이벤트 리스너 테스트
        │   │       │   └── SummarySentimentAnalysisTriggerPolicyTest.java - 요약 감성 분석 트리거 정책 테스트
        │   │       ├── MenuServiceIntegrationTest.java - 메뉴 서비스 통합 테스트
        │   │       ├── RestaurantAiJsonParserTest.java - 테스트
        │   │       ├── RestaurantAiSummaryServiceTest.java - 음식점 AI 요약 서비스 테스트
        │   │       ├── RestaurantScheduleServiceIntegrationTest.java - 음식점 일정 서비스 통합 테스트
        │   │       └── RestaurantServiceIntegrationTest.java - 음식점 서비스 통합 테스트
        │   ├── review/
        │   │   ├── controller/
        │   │   │   └── ReviewControllerTest.java - 리뷰 컨트롤러 테스트
        │   │   ├── entity/
        │   │   │   ├── KeywordTest.java - Keyword 테스트
        │   │   │   └── ReviewKeywordTest.java - 리뷰 키워드 테스트
        │   │   ├── event/
        │   │   │   └── ReviewEventPublisherTest.java - 리뷰 이벤트 발행 테스트
        │   │   ├── repository/
        │   │   │   ├── ReviewKeywordRepositoryTest.java - 리뷰 키워드 저장소 테스트
        │   │   │   ├── ReviewQueryRepositoryTest.java - 리뷰 조회 저장소 테스트
        │   │   │   └── ReviewRepositoryTest.java - 리뷰 저장소 테스트
        │   │   └── service/
        │   │       ├── ReviewImageDeletionIntegrationTest.java - 리뷰 이미지 Deletion 통합 테스트
        │   │       └── ReviewServiceIntegrationTest.java - 리뷰 서비스 통합 테스트
        │   ├── search/
        │   │   ├── controller/
        │   │   │   ├── RecentSearchControllerTest.java - 최근 검색 컨트롤러 테스트
        │   │   │   └── SearchControllerTest.java - 검색 컨트롤러 테스트
        │   │   ├── entity/
        │   │   │   └── MemberSearchHistoryTest.java - 회원 검색 이력 테스트
        │   │   ├── event/
        │   │   │   └── SearchHistoryEventListenerTest.java - 검색 이력 이벤트 리스너 테스트
        │   │   ├── repository/
        │   │   │   ├── MemberSearchHistoryQueryRepositoryTest.java - 회원 검색 이력 조회 저장소 테스트
        │   │   │   ├── MemberSearchHistoryRepositoryTest.java - 회원 검색 이력 저장소 테스트
        │   │   │   ├── SearchQueryRepositoryTest.java - 검색 조회 저장소 테스트
        │   │   │   └── SearchStrategyBenchmarkTest.java - 테스트
        │   │   └── service/
        │   │       ├── SearchServiceConcurrencyIntegrationTest.java - 검색 서비스 동시성 통합 테스트
        │   │       └── SearchServiceIntegrationTest.java - 검색 서비스 통합 테스트
        │   ├── subgroup/
        │   │   ├── controller/
        │   │   │   └── SubgroupControllerTest.java - 서브그룹 컨트롤러 테스트
        │   │   ├── entity/
        │   │   │   ├── SubgroupMemberTest.java - 서브그룹 회원 테스트
        │   │   │   └── SubgroupTest.java - 서브그룹 테스트
        │   │   ├── repository/
        │   │   │   └── SubgroupMemberRepositoryTest.java - 서브그룹 회원 저장소 테스트
        │   │   └── service/
        │   │       └── SubgroupServiceIntegrationTest.java - 서브그룹 서비스 통합 테스트
        │   └── test/
        │       └── controller/
        │           └── WebhookTestControllerTest.java - 웹훅 Test 컨트롤러 테스트
        ├── global/
        │   ├── aop/
        │   │   └── AsyncPipelineMetricsAspectTest.java - Async Pipeline 메트릭 Aspect 테스트
        │   ├── health/
        │   │   └── controller/
        │   │       └── HealthCheckControllerTest.java - 헬스 체크 컨트롤러 테스트
        │   ├── metrics/
        │   │   ├── LocalCacheMetricsBinderTest.java - 로컬 캐시 메트릭 Binder 테스트
        │   │   ├── MetricLabelPolicyTest.java - 메트릭 Label 정책 테스트
        │   │   └── ThreadPoolExecutorMetricsSupportTest.java - 스레드 풀 Executor 메트릭 지원 테스트
        │   ├── ratelimit/
        │   │   ├── RateLimitKeyFactoryTest.java - 속도 제한 Key 팩토리 테스트
        │   │   └── RedisRateLimiterTest.java - Redis 속도 Limiter 테스트
        │   └── security/
        │       ├── exception/
        │       │   └── handler/
        │       │       ├── CustomAccessDeniedHandlerTest.java - 커스텀 접근 거부 핸들러 테스트
        │       │       └── CustomAuthenticationEntryPointTest.java - 커스텀 인증 진입점 테스트
        │       └── oauth/
        │           └── service/
        │               └── OAuthLoginServiceIntegrationTest.java - OAuth 로그인 서비스 통합 테스트
        ├── infra/
        │   ├── analytics/
        │   │   └── posthog/
        │   │       └── PosthogClientTest.java - PostHog 클라이언트 테스트
        │   ├── messagequeue/
        │   │   ├── serialization/
        │   │   │   └── JsonQueueMessageSerializerTest.java - JSON 큐 메시지 직렬화기 테스트
        │   │   ├── trace/
        │   │   │   ├── MessageQueueTraceAdminControllerTest.java - 메시지 큐 추적 관리자 컨트롤러 테스트
        │   │   │   └── MessageQueueTraceServiceTest.java - 메시지 큐 추적 서비스 테스트
        │   │   ├── DefaultQueueEventPublisherTest.java - 기본 큐 이벤트 발행 테스트
        │   │   ├── DefaultQueueEventSubscriberTest.java - 기본 큐 이벤트 구독 테스트
        │   │   ├── DefaultTopicNamingPolicyTest.java - 기본 토픽 이름 지정 정책 테스트
        │   │   ├── KafkaMessageQueueConfigTest.java - Kafka 메시지 큐 설정 테스트
        │   │   ├── KafkaMessageQueuePropertiesBindingTest.java - Kafka 메시지 큐 프로퍼티 바인딩 테스트
        │   │   ├── KafkaPublishSupportTest.java - Kafka 배포 지원 테스트
        │   │   ├── MessageQueueConfigTest.java - 메시지 큐 설정 테스트
        │   │   ├── MessageQueueProviderTypeTest.java - 메시지 큐 프로바이더 유형 테스트
        │   │   ├── NotificationMessageQueueFlowIntegrationTest.java - 알림 메시지 큐 플로우 통합 테스트
        │   │   ├── QueueMessageTest.java - 큐 메시지 테스트
        │   │   ├── RedisStreamMessageQueueConsumerTest.java - Redis 스트림 메시지 큐 소비 테스트
        │   │   ├── RedisStreamMessageQueueProducerTest.java - Redis 스트림 메시지 큐 발행 테스트
        │   │   ├── SearchCompletedMessageQueuePublisherTest.java - 검색 완료 메시지 큐 발행 테스트
        │   │   ├── TopicExpressionsTest.java - 토픽 표현식 테스트
        │   │   ├── TracingMessageQueueConsumerTest.java - Tracing 메시지 큐 소비 테스트
        │   │   ├── TracingMessageQueueProducerTest.java - Tracing 메시지 큐 발행 테스트
        │   │   ├── UserActivityOutboxAdminControllerTest.java - 사용자 활동 아웃박스 관리자 컨트롤러 테스트
        │   │   ├── UserActivityOutboxAdminControllerWebMvcTest.java - 사용자 활동 아웃박스 관리자 컨트롤러 웹 MVC 테스트
        │   │   ├── UserActivityReplaySchedulerTest.java - 사용자 활동 재처리 Scheduler 테스트
        │   │   ├── UserActivityS3SinkPublisherFlowTest.java - 사용자 활동 S3 싱크 발행 플로우 테스트
        │   │   ├── UserActivityS3SinkPublisherTest.java - 사용자 활동 S3 싱크 발행 테스트
        │   │   └── UserActivitySourceOutboxSinkTest.java - 사용자 활동 소스 아웃박스 싱크 테스트
        │   └── webhook/
        │       ├── WebhookErrorEventListenerTest.java - 웹훅 오류 이벤트 리스너 테스트
        │       └── WebhookErrorEventPublisherTest.java - 웹훅 오류 이벤트 발행 테스트
        └── TestApiApplication.java - 테스트 애플리케이션 진입점
```

## 5. `app-api/src/testFixtures/java` 전체 fixture 트리

- 표기 규칙: 파일명 뒤 설명은 선언 종류가 아니라 파일 책임과 용도를 적었다.

```text
java/
└── com/
    └── tasteam/
        └── fixture/
            ├── AdminGroupRequestFixture.java - 관리자 그룹 요청 테스트 픽스처
            ├── GroupAuthCodeFixture.java - 그룹 인증 코드 테스트 픽스처
            ├── GroupFixture.java - 그룹 테스트 픽스처
            ├── GroupMemberFixture.java - 그룹 회원 테스트 픽스처
            ├── GroupRequestFixture.java - 그룹 요청 테스트 픽스처
            ├── ImageFixture.java - 이미지 테스트 픽스처
            ├── MainPageRequestFixture.java - 메인 페이지 요청 테스트 픽스처
            ├── MainPageResponseFixture.java - 테스트 픽스처
            ├── MemberFixture.java - 회원 테스트 픽스처
            ├── MemberRequestFixture.java - 회원 요청 테스트 픽스처
            ├── MemberSearchHistoryFixture.java - 회원 검색 이력 테스트 픽스처
            ├── RestaurantRequestFixture.java - 음식점 요청 테스트 픽스처
            ├── ReviewRequestFixture.java - 리뷰 요청 테스트 픽스처
            ├── SearchRequestFixture.java - 검색 요청 테스트 픽스처
            ├── SubgroupFixture.java - 서브그룹 테스트 픽스처
            ├── SubgroupMemberFixture.java - 서브그룹 회원 테스트 픽스처
            └── SubgroupRequestFixture.java - 서브그룹 요청 테스트 픽스처
```

## 6. `app-api/src/main/resources` 및 `src/test/resources` 전체 트리

### 6-1. main resources

```text
resources/
├── db/
│   └── migration/
│       ├── V1__init.sql
│       ├── V202602010900__fix_member_search_history_duplicates.sql
│       ├── V202602060900__create_member_search_history.sql
│       ├── V202602070900__add_unique_index_member_search_history.sql
│       ├── V202602081030__add_hybrid_indexes_restaurant.sql
│       ├── V202602090948__cleanup_member_search_history_duplicates.sql
│       ├── V202602091000__alter_group_auth_code_code_length.sql
│       ├── V202602091130__enable_postgis.sql
│       ├── V202602091232__create_image_optimization_job.sql
│       ├── V202602091935__redefine_ai_restaurant_analysis_snapshot.sql
│       ├── V202602101000__create_notification_tables.sql
│       ├── V202602101130__create_subgroup_favorite_restaurant.sql
│       ├── V202602101220__alter_subgroup_favorite_restaurant_soft_delete.sql
│       ├── V202602111000__create_chat_tables.sql
│       ├── V202602111200__add_device_id_to_push_notification_target.sql
│       ├── V202602121745__add_positive_negative_ratio_to_ai_review_analysis.sql
│       ├── V202602121900__create_image_and_domain_image_tables.sql
│       ├── V202602121930__backfill_chat_rooms_for_subgroups.sql
│       ├── V202602151900__create_message_queue_trace_log.sql
│       ├── V202602181100__create_user_activity_event_tables.sql
│       ├── V202602211000__add_restaurant_review_vector_fields.sql
│       ├── V202602211001__create_batch_execution_table.sql
│       ├── V202602211002__create_ai_job_table.sql
│       ├── V202602211003__create_ai_analysis_result_tables.sql
│       ├── V202602211004__alter_restaurant_review_sentiment_ratio_to_smallint.sql
│       ├── V202602211005__rename_restaurant_review_sentiment_ratio_to_percent.sql
│       ├── V202602241000__rename_restaurant_comparison_analysis_to_restaurant_comparison.sql
│       ├── V202602241001__drop_ai_restaurant_comparison.sql
│       ├── V202602241002__restaurant_review_analysis_one_row_per_restaurant.sql
│       ├── V202602241003__drop_ai_restaurant_review_analysis.sql
│       ├── V202602241004__drop_ai_restaurant_recommendation.sql
│       ├── V202602241200__add_file_uuid_to_chat_message_file.sql
│       ├── V202602241210__add_domain_image_id_to_chat_message_file.sql
│       ├── V202602241220__update_image_purpose_check_constraint.sql
│       ├── V202602251200__update_image_purpose_check_add_chat_image.sql
│       ├── V202602270900__add_event_id_to_notification.sql
│       ├── V202602270901__create_notification_outbox.sql
│       ├── V202602270902__create_consumed_notification_event.sql
│       ├── V202602280001__create_report_table.sql
│       ├── V202602281000__fix_subgroup_seq_start_value.sql
│       ├── V202603021100__create_restaurant_recommendation_tables.sql
│       ├── V202603031000__add_splash_asset_type_to_promotion_asset.sql
│       ├── V202603071200__align_user_activity_dispatch_outbox_schema.sql
│       ├── V202603081000__add_gin_trgm_index_group.sql
│       ├── V202603081200__create_recommendation_import_checkpoint_table.sql
│       ├── V202603091000__add_index_review_restaurant_id.sql
│       ├── V202603101100__add_search_experiment_read_model.sql
│       ├── V202603131200__add_fts_tsvector_to_restaurant_search_mv.sql
│       ├── V202603141000__add_index_group_member_member_id.sql
│       └── V202603141730__align_chat_sequence_defaults.sql
├── META-INF/
│   └── services/
│       └── org.hibernate.boot.model.FunctionContributor
├── redis/
│   └── lua/
│       └── mail_rate_limit.lua
├── static/
│   └── admin/
│       ├── css/
│       │   └── admin.css
│       ├── js/
│       │   ├── views/
│       │   │   ├── announcement-form.view.js
│       │   │   ├── announcements.view.js
│       │   │   ├── dashboard.view.js
│       │   │   ├── dummy.view.js
│       │   │   ├── groups.view.js
│       │   │   ├── jobs.view.js
│       │   │   ├── login.view.js
│       │   │   ├── not-found.view.js
│       │   │   ├── notifications.view.js
│       │   │   ├── promotion-edit.view.js
│       │   │   ├── promotion-form.view.js
│       │   │   ├── promotions.view.js
│       │   │   ├── reports.view.js
│       │   │   ├── restaurant-edit.view.js
│       │   │   ├── restaurant-form.view.js
│       │   │   ├── restaurant-menu.view.js
│       │   │   ├── restaurants.view.js
│       │   │   └── reviews.view.js
│       │   ├── admin-app.js
│       │   ├── admin-layout.js
│       │   ├── admin-router.js
│       │   ├── admin-utils.js
│       │   ├── api.js
│       │   ├── auth.js
│       │   ├── image-optimizer.js
│       │   ├── promotion-image-editor.js
│       │   └── reports.js
│       └── index.html
├── templates/
│   └── email/
│       ├── _fragments.html
│       ├── _layout.html
│       ├── group-join-verification.html
│       ├── group-request-approved.html
│       ├── group-request-rejected.html
│       └── member-welcome.html
├── application.dev.yml
├── application.local.yml
├── application.prod.yml
├── application.stg.yml
├── application.yml
├── data.sql
└── logback-spring.xml
```

### 6-2. test resources

```text
resources/
├── db/
│   ├── init-extensions.sql
│   └── notification-outbox-schema.sql
└── application-test.yml
```

## 7. 선언 수/패키지 수/리소스 수 요약 표

| 영역 | 파일 수 | 패키지/디렉터리 수 | class/record/enum | 전체 타입 선언 |
| --- | --- | --- | --- | --- |
| main java | 1012 | 305 | 972 | 1130 |
| test java | 225 | 91 | 469 | 480 |
| fixture java | 17 | 1 | 17 | 17 |
| main resources | 94 | 9 | - | - |
| test resources | 3 | 2 | - | - |

## 8. 자동 분석

### 8-1. 과밀 패키지

| 패키지 | 파일 수 |
| --- | --- |
| com.tasteam.infra.messagequeue | 47 |
| com.tasteam.infra.ai.dto | 28 |
| com.tasteam.domain.admin.dto.response | 20 |
| com.tasteam.domain.restaurant.dto.response | 19 |
| com.tasteam.global.aop | 19 |
| com.tasteam.domain.admin.controller | 16 |
| com.tasteam.global.config | 16 |
| com.tasteam.global.exception.code | 16 |
| com.tasteam.domain.admin.controller.docs | 15 |
| com.tasteam.domain.recommendation.importer | 15 |
| com.tasteam.domain.admin.dto.request | 14 |
| com.tasteam.domain.analytics.dispatch | 14 |
| com.tasteam.domain.restaurant.dto | 14 |
| com.tasteam.domain.member.dto.response | 13 |
| com.tasteam.domain.group.dto | 12 |

### 8-2. DTO 집중 도메인

| 도메인 | DTO 파일 수 | request | response |
| --- | --- | --- | --- |
| restaurant | 43 | 10 | 19 |
| admin | 34 | 14 | 20 |
| member | 14 | 1 | 13 |
| favorite | 13 | 1 | 6 |
| file | 13 | 4 | 9 |
| notification | 13 | 7 | 6 |
| chat | 12 | 4 | 5 |
| group | 12 | 0 | 0 |
| subgroup | 12 | 0 | 0 |
| review | 10 | 1 | 3 |
| promotion | 7 | 1 | 3 |
| search | 7 | 1 | 4 |
| main | 5 | 1 | 4 |
| auth | 3 | 1 | 2 |
| report | 3 | 1 | 2 |
| announcement | 2 | 0 | 2 |
| batch | 2 | 0 | 0 |
| location | 1 | 0 | 1 |
| test | 1 | 0 | 0 |

### 8-3. `controller` / `controller.docs` 이중 관리 영역

| 패키지 | controller 파일 | docs 파일 |
| --- | --- | --- |
| com.tasteam.domain.admin.controller | 16 | 15 |
| com.tasteam.domain.restaurant.controller | 3 | 3 |
| com.tasteam.domain.test.controller | 3 | 3 |
| com.tasteam.domain.notification.controller | 2 | 2 |
| com.tasteam.domain.search.controller | 2 | 2 |
| com.tasteam.domain.announcement.controller | 1 | 1 |
| com.tasteam.domain.auth.controller | 1 | 1 |
| com.tasteam.domain.chat.controller | 1 | 1 |
| com.tasteam.domain.file.controller | 1 | 1 |
| com.tasteam.domain.group.controller | 1 | 1 |
| com.tasteam.domain.location.controller | 1 | 1 |
| com.tasteam.domain.main.controller | 1 | 1 |
| com.tasteam.domain.member.controller | 1 | 1 |
| com.tasteam.domain.promotion.controller | 1 | 1 |
| com.tasteam.domain.report.controller | 1 | 1 |
| com.tasteam.domain.review.controller | 1 | 1 |
| com.tasteam.domain.subgroup.controller | 1 | 1 |
| com.tasteam.global.health.controller | 1 | 1 |

### 8-4. `infra` / `global` hotspot

| 패키지 | 파일 수 |
| --- | --- |
| com.tasteam.infra.messagequeue | 47 |
| com.tasteam.infra.ai.dto | 28 |
| com.tasteam.global.aop | 19 |
| com.tasteam.global.config | 16 |
| com.tasteam.global.exception.code | 16 |

### 8-5. 메인 대비 테스트 밀도

| 영역 | main 파일 | test 파일 | 비율 |
| --- | --- | --- | --- |
| domain.batch | 10 | 0 | 0.00 |
| domain.common | 4 | 0 | 0.00 |
| global | 152 | 10 | 0.07 |
| domain.report | 10 | 1 | 0.10 |
| domain.restaurant | 114 | 14 | 0.12 |
| batch | 45 | 6 | 0.13 |
| domain.announcement | 7 | 1 | 0.14 |
| domain.test | 7 | 1 | 0.14 |
| domain.chat | 48 | 8 | 0.17 |
| domain.subgroup | 26 | 5 | 0.19 |
| domain.main | 16 | 3 | 0.19 |
| infra | 142 | 28 | 0.20 |
| domain.member | 24 | 5 | 0.21 |
| domain.file | 32 | 7 | 0.22 |
| domain.promotion | 23 | 5 | 0.22 |
| domain.search | 43 | 10 | 0.23 |
| domain.admin | 72 | 18 | 0.25 |
| domain.location | 4 | 1 | 0.25 |
| domain.group | 39 | 10 | 0.26 |
| domain.notification | 50 | 14 | 0.28 |

### 8-6. 리소스 hotspot

| 디렉터리 | 파일 수 |
| --- | --- |
| db/migration | 50 |
| static/admin/js/views | 18 |
| static/admin/js | 9 |
| . | 7 |
| templates/email | 6 |
| META-INF/services | 1 |
| redis/lua | 1 |
| static/admin | 1 |
| static/admin/css | 1 |

## 9. 리팩토링 후보 목록

- `infra.messagequeue` 분리 우선순위 높음: 현재 47개 파일이 producer/consumer/config/admin/trace/serialization 책임을 함께 가진다.
- `domain.admin.dto`와 `domain.restaurant.dto` 재조정 필요: `admin` DTO 34개, `restaurant` DTO 43개로 응답/요청 모델이 집중돼 있다.
- `controller`와 `controller.docs` 이중 관리 통합 검토: 현재 docs 병행 패키지 예시는 `com.tasteam.domain.admin.controller, com.tasteam.domain.restaurant.controller, com.tasteam.domain.test.controller, com.tasteam.domain.notification.controller, com.tasteam.domain.search.controller` 이다.
- `src/main/resources/static/admin` 분리 검토: 정적 어드민 자산이 29개 파일로 누적돼 애플리케이션 코드와 배포 관심사가 섞여 있다.
- 메인 대비 테스트 밀도가 낮은 영역 보강 필요: domain.batch(0/10, ratio=0.0), domain.common(0/4, ratio=0.0), global(10/152, ratio=0.07), domain.report(1/10, ratio=0.1), domain.restaurant(14/114, ratio=0.12).
- `global` 횡단 관심사 재배치 검토: 예외 코드와 AOP가 별도 하위 패키지로 나뉘어 있지만 규모가 커져 공통 모듈화 기준이 필요하다.

### 9-1. 리뷰 체크리스트

- 새 패키지나 파일이 추가되면 이 문서를 스크립트로 재생성했는가
- `main/test/testFixtures/resources` 네 축 중 누락된 루트가 없는가
- `controller`와 `controller.docs` 이중 관리 영역을 줄일 수 있는지 검토했는가
- `infra.messagequeue`, `domain.admin.dto`, `domain.restaurant.dto`의 책임 분리를 검토했는가
- `static/admin`이 계속 `app-api` 안에 있어야 하는지 배포 관점에서 재검토했는가
