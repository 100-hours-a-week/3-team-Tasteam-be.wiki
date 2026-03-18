| 항목 | 내용 |
|---|---|
| 문서 제목 | application-test.yml |
| 문서 식별자 | TS-004-01 |
| 문서 목적 | 해당 트러블슈팅 이슈의 원인과 해결 과정을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.01 |
| 최종 수정일 | 2026.03.01 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# application-test.yml

> **작성일**: 2026-03-01
> **대상 브랜치**: `perf/test-code-optimization`
> **PR**: [#perf/test-code-optimization](https://github.com/100-hours-a-week/3-team-Tasteam-be/tree/perf/test-code-optimization)

---

## 현상

전체 테스트(`./gradlew test`) 실행 시간이 1분 15초에 달했고, 컨텍스트 로딩 오버헤드가 주요 원인으로 지목됨.

---

## 원인 분석

### 1. Hibernate 통계/포맷 로깅 오버헤드

`application-test.yml`에 다음 설정이 활성화되어 있었음:

```yaml
spring:
  jpa:
    properties:
      hibernate:
        format_sql: true          # SQL 포맷팅
        generate_statistics: true # 매 세션/쿼리마다 통계 수집·로깅
tasteam:
  aop:
    logging:
      transactional-query-logging:
        enabled: true             # 트랜잭션 내 쿼리 AOP 로깅
logging:
  level:
    org.hibernate.engine.internal.StatisticalLoggingSessionEventListener: INFO
```

`generate_statistics: true`는 모든 Hibernate 세션에서 쿼리 수, 캐시 히트율, 실행 시간 등을 수집·로깅하므로 테스트 환경에서 불필요한 오버헤드를 발생시킴.

### 2. 불필요한 Spring 컨텍스트 2개

| 클래스 | 문제 |
|--------|------|
| `ApiApplicationTests` | `@SpringBootTest`(WebEnvironment.MOCK) + `@ActiveProfiles` 없음 → 실제 테스트 환경과 다른 별도 컨텍스트 |
| `GroupSubgroupApiSmokeIntegrationTest` | `@SpringBootTest(MOCK)` + `TestSecurityConfig` 조합 → 유일한 MOCK 컨텍스트. `@ServiceIntegrationTest`와 공유 불가 |

`ApiApplicationTests`는 `contextLoads()` 하나만 있었으며, 다른 통합 테스트가 컨텍스트 로딩에 실패하면 이미 잡히는 케이스라 실질적 검증 가치 없음.
`GroupSubgroupApiSmokeIntegrationTest`는 Group + Subgroup + Image 3개 도메인의 API 레벨 스모크 테스트였으나, 코드베이스에서 유일한 사례이며 각 서비스 통합 테스트에서 이미 커버됨.

### 3. WebMvc 컨텍스트 13개 독립 생성

```java
// 각 컨트롤러 테스트마다 컨트롤러 클래스가 다름 → 캐시 키 불일치 → 별도 컨텍스트
@ControllerWebMvcTest(GroupController.class)
class GroupControllerTest { ... }

@ControllerWebMvcTest(ReviewController.class)
class ReviewControllerTest { ... }
// ... 13개 반복
```

`@WebMvcTest(controllers)`의 컨트롤러 클래스가 Spring 컨텍스트 캐시 키에 포함되어, 13개 파일이 13개의 독립된 WebMvc 컨텍스트를 생성하고 있었음.

---

## 해결

### 1. Hibernate 로깅 오버헤드 제거

```yaml
spring:
  jpa:
    properties:
      hibernate:
        format_sql: false
        generate_statistics: false
tasteam:
  aop:
    logging:
      transactional-query-logging:
        enabled: false
```

### 2. 불필요한 @SpringBootTest 클래스 제거

- `ApiApplicationTests.java` — 삭제. 컨텍스트 로딩 검증은 모든 `@ServiceIntegrationTest`가 대체함.
- `GroupSubgroupApiSmokeIntegrationTest.java` — 삭제. 서비스 통합 테스트에서 커버 가능.

### 3. WebMvc 컨텍스트 통합 — BaseControllerWebMvcTest 도입

13개 컨트롤러를 명시적으로 지정하고 모든 서비스 mock을 한곳에 통합하는 베이스 클래스를 도입:

```java
// 신규: BaseControllerWebMvcTest.java
@ControllerWebMvcTest({
    GroupController.class, SubgroupController.class, ReviewController.class,
    SearchController.class, RecentSearchController.class,
    RestaurantController.class, MenuController.class,
    MainController.class, MemberController.class, FileController.class,
    NotificationController.class, PromotionController.class, AnnouncementController.class
})
public abstract class BaseControllerWebMvcTest {
    @Autowired protected MockMvc mockMvc;
    @Autowired protected ObjectMapper objectMapper;

    @MockitoBean protected GroupFacade groupFacade;
    @MockitoBean protected SubgroupFacade subgroupFacade;
    // ... 전체 16개 서비스 mock
}
```

```java
// 변경 전
@ControllerWebMvcTest(GroupController.class)
class GroupControllerTest {
    @Autowired private MockMvc mockMvc;
    @MockitoBean private GroupFacade groupFacade;
    // ...
}

// 변경 후
class GroupControllerTest extends BaseControllerWebMvcTest {
    // 테스트 메서드만 존재
}
```

13개 독립 컨텍스트 → 1개 공유 컨텍스트로 통합.

#### 주의: @ControllerWebMvcTest 에 컨트롤러 미지정 시 문제

처음에는 컨트롤러를 지정하지 않아 전체 컨트롤러를 로드하려 했으나, 테스트 대상이 아닌 Admin/Batch 컨트롤러의 의존성(`AdminAnnouncementService`, `DummyDataSeedService` 등)이 누락되어 컨텍스트 로딩 실패 발생.
**해결책**: 테스트할 13개 컨트롤러를 명시적으로 열거.

---

## 결과

### 단계별 개선

| 단계 | 작업 | 실행 시간 | 개선 |
|------|------|-----------|------|
| 최초 상태 | — | **76초** | — |
| 1단계 | Hibernate 로깅 비활성화 + 불필요한 SpringBootTest 2개 삭제 | **61초** | -15초 |
| 2단계 | WebMvc 컨텍스트 13개 → 1개 통합 | **51초** | -10초 |
| **최종** | | **51초** | **총 -25초 (-33%)** |

### 구조적 변화

| 항목 | Before | After | 개선 |
|------|--------|-------|------|
| WebMvc 컨텍스트 수 | 13개 | 1개 | **-12개** |
| 불필요한 SpringBootTest 컨텍스트 | 2개 | 0개 | **-2개** |
| Hibernate 통계 수집 | 활성화 | 비활성화 | — |

---

## 참조 파일

| 파일 | 변경 내용 |
|------|-----------|
| `app-api/src/test/resources/application-test.yml` | generate_statistics, format_sql, transactional-query-logging 비활성화 |
| `app-api/src/test/java/com/tasteam/config/BaseControllerWebMvcTest.java` | 신규 생성 |
| `app-api/src/test/java/com/tasteam/config/annotation/IntegrationTest.java` | TestcontainersConfiguration 추가 |
| `app-api/src/test/java/com/tasteam/domain/*/controller/*ControllerTest.java` | BaseControllerWebMvcTest 상속으로 전환 (13개) |
| `app-api/src/test/java/com/tasteam/ApiApplicationTests.java` | 삭제 |
| `app-api/src/test/java/com/tasteam/domain/group/controller/GroupSubgroupApiSmokeIntegrationTest.java` | 삭제 |

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.03.01 | Devon.woo - BE | 트러블슈팅 문서 작성 | - |
