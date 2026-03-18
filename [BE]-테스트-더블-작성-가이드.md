# 테스트 더블 작성 가이드

> 이 문서는 [`TEST_DOUBLE_CONVENTION.md`](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/develop/docs/test/TEST_DOUBLE_CONVENTION.md)의 **"무엇을, 언제"** 에 이어,
> **"어떻게 작성하는지"** 를 다룬다.
> 각 유형별 구현 방법, 프로젝트 내 실제 코드 예시, 테스트 속도 개선 효과까지 포함한다.

---

## 목차

1. [왜 테스트 더블이 필요한가](#1-왜-테스트-더블이-필요한가)
2. [유형별 작성 가이드](#2-유형별-작성-가이드)
   - [2.1 Dummy](#21-dummy)
   - [2.2 Stub](#22-stub)
   - [2.3 Fake](#23-fake)
   - [2.4 Mock (Mockito)](#24-mock-mockito)
   - [2.5 Spy](#25-spy)
3. [계층별 선택 전략](#3-계층별-선택-전략)
4. [도구 상세 사용 가이드](#4-도구-상세-사용-가이드)
   - [4.1 Mockito 핵심 패턴](#41-mockito-핵심-패턴)
   - [4.2 MockWebServer (OkHttp)](#42-mockwebserver-okhttp)
   - [4.3 MockRestServiceServer (Spring)](#43-mockrestserviceserver-spring)
   - [4.4 TestConfiguration 빈 교체 패턴](#44-testconfiguration-빈-교체-패턴)
5. [테스트 속도 개선](#5-테스트-속도-개선)
6. [안티패턴](#6-안티패턴)
7. [국내외 IT 기업 사례](#7-국내외-it-기업-사례)

---

## 1. 왜 테스트 더블이 필요한가

### 외부 의존성 문제

테스트가 실제 DB, 네트워크, S3, OAuth2 서버에 직접 의존하면 다음 문제가 생긴다.

| 문제 | 증상 |
|------|------|
| **속도** | DB 연결·쿼리만 수십 ms~수 초. 테스트 수백 개면 전체 빌드가 수십 분 |
| **불안정성** | 네트워크 장애, 외부 API 다운, rate limit → 테스트가 간헐적으로 실패 |
| **비결정론** | 현재 시각·무작위 값·외부 상태에 따라 결과가 달라짐 |
| **격리 불가** | 테스트 실패 시 어떤 레이어가 문제인지 알 수 없음 |

### 테스트 속도 비교

```
단위 테스트 (외부 의존 없음) :   1 ~ 10 ms
Service 통합 (Testcontainers): 200 ~ 500 ms  (DB 쿼리 포함)
전체 통합 (HTTP + DB)        : 500 ms ~ 2 s
```

200개 테스트 기준:
- **단위 테스트만** → `~2초`
- **모두 통합 테스트** → `~7분`

테스트 더블로 외부 의존을 제거하면 피드백 루프가 극적으로 빨라진다.

### 테스트 더블의 이점 요약

| 이점 | 설명 |
|------|------|
| **격리성** | 실패 원인을 특정 유닛으로 좁힐 수 있다 |
| **속도** | 외부 I/O 없이 수 ms 안에 검증 |
| **결정론적** | 네트워크 장애·시간·무작위성 제거 |
| **단순화** | 복잡한 Setup 없이 핵심 시나리오에만 집중 |
| **병렬화** | 격리된 테스트는 JUnit 5 parallel execution 가능 |

---

## 2. 유형별 작성 가이드

### 2.1 Dummy

**정의**: 파라미터 자리만 채우고 실제로는 사용되지 않는 객체.

**언제 사용**: 메서드 시그니처에 파라미터가 있지만, 테스트 중 그 값은 전혀 사용되지 않을 때.

**작성 방법**: `null` 또는 간단한 플레이스홀더로 충분하다.

```java
// 메서드가 Event를 받지만 테스트는 이벤트 내용이 아닌 결과만 본다
ApplicationEvent dummyEvent = null;
listener.onApplicationEvent(dummyEvent); // dummyEvent는 사용 안 함
```

> **우리 프로젝트 기준**: Dummy가 필요한 상황은 대부분 설계 문제의 신호다.
> 파라미터가 실제로 필요하지 않다면 API를 단순화하는 것을 먼저 고려한다.

---

### 2.2 Stub

**정의**: 특정 입력에 미리 정해진 응답을 반환하는 객체. 행위 검증은 하지 않는다.

**언제 사용**:
- 외부 서비스의 응답을 고정해 비즈니스 로직만 테스트할 때
- 만료 토큰, 잘못된 서명 등 특수 시나리오를 재현할 때

**작성 방법**: 인터페이스를 구현하고, 테스트에 필요한 시나리오별로 고정값을 반환한다.

#### 프로젝트 예시: `FakeJwtTokenProvider`

> 경로: `src/test/java/com/tasteam/config/fake/FakeJwtTokenProvider.java`

```java
public class FakeJwtTokenProvider {

    private static final String TEST_SECRET =
        "test-secret-key-for-jwt-token-generation-must-be-long-enough";
    private final SecretKey secretKey;

    public FakeJwtTokenProvider() {
        this.secretKey = Keys.hmacShaKeyFor(TEST_SECRET.getBytes(StandardCharsets.UTF_8));
    }

    // 시나리오 1: 만료된 Refresh 토큰
    public String generateExpiredRefreshToken(Long memberId) {
        Date now = new Date();
        Date expiryDate = new Date(now.getTime() - 1000); // 이미 만료
        return Jwts.builder()
            .subject(String.valueOf(memberId))
            .claim(JwtTokenConstants.CLAIM_TYPE, JwtTokenConstants.TOKEN_TYPE_REFRESH)
            .issuedAt(new Date(now.getTime() - 2000))
            .expiration(expiryDate)
            .signWith(secretKey, Jwts.SIG.HS256)
            .compact();
    }

    // 시나리오 2: 잘못된 서명의 토큰
    public String generateInvalidRefreshToken(Long memberId) {
        SecretKey invalidKey = Keys.hmacShaKeyFor(
            "invalid_jwt_key-for-jwt-token-generation-must-be-long-enough"
                .getBytes(StandardCharsets.UTF_8));
        // ... 잘못된 키로 서명
    }

    // 시나리오 3: 만료된 Access 토큰
    public String generateExpiredAccessToken(Long memberId, String role) { ... }
}
```

**사용 예시**:

```java
@Test
void 만료된_리프레시_토큰으로_갱신을_요청하면_401이_반환된다() {
    FakeJwtTokenProvider fakeProvider = new FakeJwtTokenProvider();
    String expiredToken = fakeProvider.generateExpiredRefreshToken(1L);

    mockMvc.perform(post("/api/v1/auth/refresh")
            .cookie(new Cookie("refresh_token", expiredToken)))
        .andExpect(status().isUnauthorized());
}
```

**작성 규칙**:
- 인터페이스나 추상 클래스를 구현한다
- 시나리오별 팩토리 메서드로 명확하게 이름을 짓는다 (`generateExpiredToken`, `generateInvalidToken`)
- 행위 검증(verify)은 하지 않는다 — 그것은 Mock의 역할이다

---

### 2.3 Fake

**정의**: 실제와 동일하게 동작하지만 프로덕션에는 적합하지 않은 경량 구현체.
인메모리 저장소, 로컬 HTTP 서버 등이 대표적이다.

**언제 사용**:
- 실제 외부 시스템(S3, OAuth2 서버)을 대체해 통합 테스트를 빠르게 실행할 때
- 여러 테스트가 공유할 수 있는 안정적인 구현이 필요할 때

#### 프로젝트 예시 1: `FakeStorageClient` (인메모리 S3)

> 경로: `src/test/java/com/tasteam/config/TestStorageConfiguration.java`

```java
@TestConfiguration(proxyBeanMethods = false)
@Profile("test")
public class TestStorageConfiguration {

    @Bean
    StorageClient storageClient() {
        return new FakeStorageClient();
    }

    private static final class FakeStorageClient implements StorageClient {

        // ConcurrentHashMap으로 스레드 안전한 인메모리 저장소
        private final Map<String, byte[]> objects = new ConcurrentHashMap<>();

        @Override
        public PresignedPostResponse createPresignedPost(PresignedPostRequest request) {
            Map<String, String> fields = new LinkedHashMap<>();
            fields.put("key", request.objectKey());
            fields.put("Content-Type", request.contentType());
            fields.put("x-amz-algorithm", "FAKE");
            fields.put("x-amz-date", Instant.now().toString());
            // 실제 S3 응답 형식과 동일한 구조 반환
            return new PresignedPostResponse(
                "https://fake-storage.local",
                Map.copyOf(fields),
                Instant.now().plusSeconds(300));
        }

        @Override
        public void uploadObject(String objectKey, byte[] data, String contentType) {
            objects.put(objectKey, data == null ? new byte[0] : data);
        }

        @Override
        public byte[] downloadObject(String objectKey) {
            return objects.getOrDefault(objectKey, new byte[0]);
        }

        @Override
        public void deleteObject(String objectKey) {
            objects.remove(objectKey);
        }

        @Override
        public String createPresignedGetUrl(String objectKey) {
            return "https://fake-storage.local/" + objectKey;
        }
    }
}
```

**핵심 패턴**:
- `@TestConfiguration(proxyBeanMethods = false)` + `@Profile("test")`으로 테스트 환경에서만 자동 등록
- `ConcurrentHashMap`으로 병렬 테스트에서도 안전하게 상태 관리
- 실제 인터페이스(`StorageClient`)를 완전히 구현해 계약을 보장

#### 프로젝트 예시 2: `FakeOAuth2Provider` (MockWebServer 기반 OAuth2 서버)

> 경로: `src/test/java/com/tasteam/config/fake/FakeOAuth2Provider.java`

```java
public final class FakeOAuth2Provider implements AutoCloseable {

    private final MockWebServer server = new MockWebServer();

    // Builder 패턴으로 시나리오별 설정 가능
    public static FakeOAuth2Provider google() {
        return builder("google").build();
    }

    public FakeOAuth2Provider start() {
        server.setDispatcher(createDispatcher());
        server.start();
        return this;
    }

    // @DynamicPropertySource와 결합해 Spring 설정을 동적으로 교체
    public void register(DynamicPropertyRegistry registry) {
        registry.add("spring.security.oauth2.client.provider.google.token-uri",
            this::getTokenUri);
        registry.add("spring.security.oauth2.client.provider.google.user-info-uri",
            this::getUserInfoUri);
        // ...
    }

    // 경로별 응답 분기
    private Dispatcher createDispatcher() {
        return new Dispatcher() {
            @Override
            public MockResponse dispatch(RecordedRequest request) {
                String path = request.getRequestUrl().encodedPath();
                if (path.equals(tokenPath))    return createTokenResponse();
                if (path.equals(userInfoPath)) return createUserInfoResponse();
                return new MockResponse().setResponseCode(404);
            }
        };
    }
}
```

**사용 예시**:

```java
class OAuthLoginServiceTest {

    // 클래스 수준에서 한 번 시작 — 전체 테스트 클래스가 공유
    private static final FakeOAuth2Provider fakeGoogle =
        FakeOAuth2Provider.google().start();

    @DynamicPropertySource
    static void oauthProperties(DynamicPropertyRegistry registry) {
        fakeGoogle.register(registry);
    }

    @AfterAll
    static void tearDown() throws Exception {
        fakeGoogle.close();
    }
}
```

**Builder 패턴의 이점**:

```java
// 기본 시나리오
FakeOAuth2Provider.google().start();

// 커스텀 사용자 정보 시나리오
FakeOAuth2Provider.builder("google")
    .userInfoEntry("sub", "custom-sub-123")
    .userInfoEntry("email", "custom@example.com")
    .expiresInSeconds(0)  // 즉시 만료
    .build()
    .start();
```

**Fake 작성 규칙**:
- 실제 인터페이스를 완전히 구현한다 (부분 구현 금지)
- Fake 자체에 비즈니스 로직을 추가하지 않는다 — Fake가 버그 원인이 되어선 안 된다
- Builder 패턴으로 시나리오 설정을 외부에서 주입한다
- `AutoCloseable`을 구현해 리소스 정리를 보장한다

---

### 2.4 Mock (Mockito)

**정의**: 호출 여부·인자·순서를 검증할 수 있는 대체 객체. 반환값도 설정 가능하다.

**언제 사용**:
- Service 단위 테스트에서 Repository/외부 클라이언트를 격리할 때
- Controller WebMvc 테스트에서 Service를 대체할 때
- **호출 자체가 비즈니스 규칙**인 행위를 검증할 때 (알림 발송, 이벤트 발행 등)

#### @Mock + @InjectMocks 패턴 (단위 테스트)

```java
@UnitTest
class RestaurantServiceTest {

    @Mock
    private RestaurantRepository restaurantRepository;

    @Mock
    private NotificationService notificationService;

    @InjectMocks
    private RestaurantService restaurantService;

    @Test
    void 식당_조회_시_존재하지_않으면_예외가_발생한다() {
        // given — BDD 스타일
        given(restaurantRepository.findById(999L)).willReturn(Optional.empty());

        // when & then
        assertThatThrownBy(() -> restaurantService.getRestaurant(999L))
            .isInstanceOf(RestaurantNotFoundException.class);
    }

    @Test
    void 식당이_등록되면_알림이_발송된다() {
        // given
        RestaurantCreateRequest request = RestaurantFixture.createRequest();
        given(restaurantRepository.save(any())).willReturn(RestaurantFixture.create());

        // when
        restaurantService.createRestaurant(request);

        // then — 비즈니스 규칙: 등록 시 알림 발송이 필요
        verify(notificationService).sendNewRestaurantNotification(any());
    }
}
```

#### BDD vs 전통 스타일

```java
// BDD 스타일 (권장) — 테스트 의도가 더 명확하다
given(repository.findById(1L)).willReturn(Optional.of(member));
willThrow(new RuntimeException()).given(service).process(any());

// 전통 스타일
when(repository.findById(1L)).thenReturn(Optional.of(member));
doThrow(new RuntimeException()).when(service).process(any());
```

#### verify 패턴

```java
// 정확히 1번 호출됐는지
verify(notificationService).send(any());

// 한 번도 호출되지 않았는지
verify(notificationService, never()).send(any());

// 정확히 N번
verify(repository, times(2)).save(any());

// 모든 인터랙션이 없었는지
verifyNoInteractions(notificationService);

// 검증 후 나머지 인터랙션이 없었는지
verifyNoMoreInteractions(repository);
```

#### ArgumentCaptor — 호출된 인자 캡처

```java
@Test
void 저장된_엔티티의_이름을_검증한다() {
    ArgumentCaptor<Restaurant> captor = ArgumentCaptor.forClass(Restaurant.class);

    restaurantService.createRestaurant(request);

    verify(restaurantRepository).save(captor.capture());
    assertThat(captor.getValue().getName()).isEqualTo("맛있는 식당");
}
```

#### @MockitoBean — Spring 컨텍스트에서 빈 대체 (Spring Boot 3.4+)

```java
@ControllerWebMvcTest
class RestaurantControllerTest {

    @MockitoBean
    private RestaurantService restaurantService;  // Spring 빈을 Mock으로 교체

    @Test
    void 식당_목록_조회() {
        given(restaurantService.getRestaurants(any()))
            .willReturn(List.of(RestaurantFixture.createResponse()));

        mockMvc.perform(get("/api/v1/restaurants"))
            .andExpect(status().isOk());
    }
}
```

#### void 메서드 예외/동작 설정

```java
// void 메서드에서 예외 발생
willThrow(new StorageException("업로드 실패")).given(storageClient).uploadObject(any(), any(), any());

// void 메서드에서 커스텀 동작
willAnswer(invocation -> {
    String key = invocation.getArgument(0);
    log.info("업로드 호출됨: {}", key);
    return null;
}).given(storageClient).uploadObject(any(), any(), any());
```

---

### 2.5 Spy

**정의**: 실제 객체를 감싸 호출 기록을 추가한다. 나머지는 실제 구현이 동작한다.

**언제 사용**:
- 실제 구현 대부분을 유지하되, 특정 메서드만 Stub하거나 호출 여부를 검증해야 할 때
- 전체 객체를 Mock으로 바꾸면 동작이 너무 많이 사라지는 경우

**작성 방법**:

```java
// 실제 객체에 Spy 적용
RestaurantService realService = new RestaurantService(repository, policy);
RestaurantService spy = Mockito.spy(realService);

// 특정 메서드만 Stub (나머지는 실제 동작)
doReturn(cachedResult).when(spy).getRestaurant(1L);

// @Spy 어노테이션으로도 사용 가능
@Spy
private RestaurantMapper restaurantMapper = new RestaurantMapperImpl();
```

**제한적 사용 원칙**:
- 순수 도메인/Service 코드에 Spy를 남발해 내부 구현에 결합되지 않도록 한다
- "실제 객체로 충분히 검증 가능하면 Spy를 쓰지 않는다"
- 사용 시 "왜 Spy가 필요한지"가 명확히 설명 가능해야 한다

---

## 3. 계층별 선택 전략

| 계층 | 테스트 어노테이션 | 적합한 더블 | 이유 |
|------|-----------------|-----------|------|
| **Domain** (Entity/Policy) | `@UnitTest` | 없음 — 실제 객체 | 순수 Java. 외부 의존 없음 |
| **Repository** | `@RepositoryJpaTest` | Testcontainers (실제 DB) | JPA 쿼리·매핑·제약 검증이 목적 |
| **Service** | `@UnitTest` | `@Mock`, Stub | Repository·외부 클라이언트 격리 |
| **Controller** | `@ControllerWebMvcTest` | `@MockitoBean` (Service) | HTTP 계약만 테스트 |
| **통합** | `@IntegrationTest` / `@ServiceIntegrationTest` | Fake (외부 시스템만) | 실제 빈 최대 유지, 외부만 교체 |

### 의사결정 플로우

```
테스트 대상 계층은?
│
├─ Domain (Entity/Policy)
│   └─ 실제 객체만 사용 → 끝
│
├─ Repository
│   └─ Testcontainers + 실제 JPA → 끝
│
├─ Service
│   ├─ 외부 의존(Repository, HTTP 클라이언트)?
│   │   ├─ 행위 검증 필요? → @Mock
│   │   └─ 반환값만 필요? → Stub 또는 @Mock
│   └─ 순수 로직만? → 실제 객체
│
├─ Controller
│   └─ @MockitoBean(Service) → 끝
│
└─ Integration
    ├─ 외부 시스템(S3, OAuth2, 메시지 큐)?
    │   └─ Fake (@TestConfiguration + @Profile("test"))
    └─ 나머지 → 실제 빈 유지
```

---

## 4. 도구 상세 사용 가이드

### 4.1 Mockito 핵심 패턴

#### 어노테이션 참조

| 어노테이션 | 설명 | 사용 위치 |
|-----------|------|----------|
| `@Mock` | Mock 객체 생성 | 단위 테스트 필드 |
| `@InjectMocks` | `@Mock` 필드를 생성자/세터로 주입 | 테스트 대상 객체 |
| `@Spy` | 실제 객체에 Spy 적용 | 단위 테스트 필드 |
| `@Captor` | ArgumentCaptor 초기화 | 단위 테스트 필드 |
| `@MockitoBean` | Spring 컨텍스트 빈 교체 | 슬라이스 테스트 |

#### @InjectMocks의 한계와 생성자 주입 선호

```java
// 권장하지 않음: @InjectMocks는 실패 시 null이 조용히 주입됨
@InjectMocks
private RestaurantService service; // 어떤 Mock이 주입됐는지 불명확

// 권장: 명시적 생성자 주입 — 어떤 의존성인지 코드에서 명확
@BeforeEach
void setUp() {
    service = new RestaurantService(restaurantRepository, notificationService, restaurantPolicy);
}
```

#### 여러 호출에 대한 순차 반환

```java
// 첫 번째 호출: empty, 두 번째 호출: member 반환
given(memberRepository.findById(1L))
    .willReturn(Optional.empty())
    .willReturn(Optional.of(member));
```

### 4.2 MockWebServer (OkHttp)

실제 HTTP 요청을 받는 로컬 서버. `RestClient`, `WebClient`, `OkHttpClient` 등 모든 HTTP 클라이언트에 적용 가능.

#### `FakeOAuth2Provider` 패턴 — Dispatcher로 요청별 분기

```java
// Dispatcher: 경로별로 다른 응답 반환
private Dispatcher createDispatcher() {
    return new Dispatcher() {
        @Override
        public MockResponse dispatch(RecordedRequest request) {
            String path = request.getRequestUrl().encodedPath();

            return switch (path) {
                case "/oauth2/token"      -> createTokenResponse();
                case "/oauth2/v3/userinfo" -> createUserInfoResponse();
                default -> new MockResponse().setResponseCode(404);
            };
        }
    };
}
```

#### @DynamicPropertySource와 결합

```java
@ServiceIntegrationTest
class SomeServiceTest {

    private static final FakeOAuth2Provider fakeGoogle =
        FakeOAuth2Provider.google().start();

    // Spring 컨텍스트 시작 전에 MockWebServer의 실제 포트를 등록
    @DynamicPropertySource
    static void registerProperties(DynamicPropertyRegistry registry) {
        fakeGoogle.register(registry);
    }

    @AfterAll
    static void cleanup() throws Exception {
        fakeGoogle.close();
    }
}
```

### 4.3 MockRestServiceServer (Spring)

`RestTemplate` 기반 HTTP 클라이언트를 테스트할 때 사용.

#### 프로젝트 예시: `OAuthLoginServiceIntegrationTest`

> 경로: `src/test/java/com/tasteam/global/security/oauth/service/OAuthLoginServiceIntegrationTest.java`

```java
@ServiceIntegrationTest
@Transactional
class OAuthLoginServiceIntegrationTest {

    private MockRestServiceServer server;

    @BeforeEach
    void setUpRestClient() {
        // 서비스 내부 RestTemplate과 동일 인스턴스에 Mock 서버 바인딩
        RestOperations currentOps =
            (RestOperations) ReflectionTestUtils.getField(oAuthLoginService, "restOperations");

        if (currentOps instanceof RestTemplate template) {
            restTemplate = template;
        } else {
            restTemplate = new RestTemplate();
            oAuthLoginService.setRestOperations(restTemplate);
        }
        server = MockRestServiceServer.bindTo(restTemplate)
            .ignoreExpectOrder(true)
            .build();
    }

    @Test
    void 신규_사용자는_회원_생성_후_로그인_처리된다() {
        // 특정 URL 요청에 대한 응답 설정
        server.expect(requestTo(USER_INFO_URI))
            .andRespond(withSuccess(
                "{\"sub\":\"google-123\",\"email\":\"oauth@example.com\"}",
                MediaType.APPLICATION_JSON));

        oAuthLoginService.loadUser(createUserRequest("google"));

        // 모든 기대값이 충족됐는지 검증
        server.verify();
    }
}
```

**MockRestServiceServer vs MockWebServer 비교**:

| | MockRestServiceServer | MockWebServer (OkHttp) |
|---|---|---|
| **대상** | `RestTemplate` 전용 | 모든 HTTP 클라이언트 |
| **설정** | `bindTo(restTemplate)` | 독립 서버 시작 후 URL 주입 |
| **적합한 경우** | 기존 `RestTemplate` 코드 | 새 코드, `WebClient`, 다양한 클라이언트 |

### 4.4 TestConfiguration 빈 교체 패턴

#### @TestConfiguration + @Bean + @Primary

```java
@TestConfiguration(proxyBeanMethods = false)
@Profile("test")
public class TestStorageConfiguration {

    // @Primary: 동일 타입 빈이 여럿일 때 이 빈을 우선 선택
    @Bean
    @Primary
    StorageClient storageClient() {
        return new FakeStorageClient();
    }
}
```

#### @ConditionalOnMissingBean으로 유연하게

```java
@TestConfiguration
public class TestSecurityConfig {

    // 이미 등록된 빈이 있으면 이 빈은 등록하지 않음
    // → 특정 테스트에서 다른 구현을 @Import하면 그쪽이 우선됨
    @Bean
    @ConditionalOnMissingBean
    public JwtTokenProvider jwtTokenProvider() {
        return Mockito.mock(JwtTokenProvider.class);
    }

    @Bean
    @ConditionalOnMissingBean
    public LogoutHandler logoutHandler() {
        return Mockito.mock(LogoutHandler.class);
    }
}
```

#### TestCurrentUserContext — ThreadLocal 기반 헬퍼

> 경로: `src/test/java/com/tasteam/config/TestCurrentUserContext.java`

```java
public class TestCurrentUserContext {

    private static final long DEFAULT_MEMBER_ID = 1L;

    // ThreadLocal로 스레드 간 간섭 방지
    private final ThreadLocal<Long> currentUserId =
        ThreadLocal.withInitial(() -> DEFAULT_MEMBER_ID);

    public Long getCurrentUserId() { return currentUserId.get(); }
    public void setCurrentUserId(Long memberId) { currentUserId.set(memberId); }

    // 반드시 @AfterEach에서 호출해 다음 테스트에 영향 주지 않도록
    public void clear() { currentUserId.remove(); }
}
```

**사용 예시**:

```java
@Autowired
private TestCurrentUserContext userContext;

@AfterEach
void cleanup() {
    userContext.clear(); // ThreadLocal 정리 필수
}

@Test
void 다른_사용자의_게시글은_수정할_수_없다() {
    userContext.setCurrentUserId(2L); // 다른 사용자로 설정

    mockMvc.perform(put("/api/v1/posts/{id}", postId))
        .andExpect(status().isForbidden());
}
```

#### JpaAuditingTestConfig — 고정 시간 주입

> 경로: `src/test/java/com/tasteam/config/JpaAuditingTestConfig.java`

```java
@TestConfiguration
@EnableJpaAuditing(dateTimeProviderRef = "testDateTimeProvider")
public class JpaAuditingTestConfig {

    private static final Instant FIXED_TEST_TIME = Instant.parse("2025-01-01T00:00:00Z");

    @Bean
    public DateTimeProvider testDateTimeProvider() {
        // 항상 동일한 시각 반환 → @CreatedDate, @LastModifiedDate가 결정론적
        return () -> Optional.of(FIXED_TEST_TIME);
    }

    // 개별 테스트에서 시간을 변경해야 할 때 사용
    @Bean
    public TestClock testClock() {
        return new TestClock();
    }

    public static class TestClock {
        private Instant fixedInstant = FIXED_TEST_TIME;
        public void setFixedInstant(Instant instant) { this.fixedInstant = instant; }
        public void reset() { this.fixedInstant = FIXED_TEST_TIME; }
    }
}
```

---

## 5. 테스트 속도 개선

### 5.1 테스트 피라미드와 실행 시간

```
         /\
        /  \    통합 테스트 (~10%)
       / IT \   실행: 500ms ~ 2s / 개
      /------\
     /        \  Repository 테스트 (~20%)
    / Repo Test\  실행: 50ms ~ 200ms / 개
   /------------\
  /              \  단위 테스트 (~70%)
 /   Unit Tests   \  실행: 1ms ~ 10ms / 개
/------------------\
```

**권장 비율**: 단위 70% / Repository 20% / 통합 10%

단위 테스트 비율이 높을수록 전체 빌드 시간이 빠르다.

### 5.2 Testcontainers 최적화

#### 컨테이너 재사용 (`.withReuse(true)`)

```java
// TestcontainersConfiguration.java
@Bean
@ServiceConnection
PostgreSQLContainer<?> postgresContainer() {
    return new PostgreSQLContainer<>(DockerImageName.parse("postgis/postgis:16-3.4"))
        .withReuse(true); // JVM 종료 후에도 컨테이너 유지 → 다음 테스트에서 재사용
}
```

`.testcontainers.properties`에 추가:
```properties
testcontainers.reuse.enable=true
```

효과: 컨테이너 시작 비용(~3초) 제거. 동일 이미지를 재사용하면 **첫 실행 이후** 거의 0초.

#### @ServiceConnection — 자동 설정

```java
// Spring Boot 3.1+: @ServiceConnection이 DataSource URL/포트를 자동 설정
@Bean
@ServiceConnection
PostgreSQLContainer<?> postgres() {
    return new PostgreSQLContainer<>("postgres:16");
}
// application.yml에 datasource.url을 수동으로 설정할 필요 없음
```

### 5.3 Spring 컨텍스트 캐싱

Spring Boot는 동일 설정의 테스트는 컨텍스트를 재사용한다.

**컨텍스트를 새로 로드하는 상황 (피해야 할 패턴)**:
- 테스트마다 다른 `@MockitoBean` 조합
- 테스트마다 다른 `@TestPropertySource`
- `@DirtiesContext` 남용

```java
// 나쁜 예: 각 테스트 클래스가 다른 Mock 조합 → 컨텍스트 매번 새로 로드
@ControllerWebMvcTest
class AControllerTest {
    @MockitoBean private AService aService;
    @MockitoBean private BService bService; // 이 조합이 다른 테스트와 다르면 새 컨텍스트
}

// 좋은 예: 슬라이스 테스트에서 표준 Mock 조합 유지 → 컨텍스트 캐싱 활용
@ControllerWebMvcTest
class AControllerTest {
    @MockitoBean private AService aService; // 이 클래스에서 필요한 것만
}
```

### 5.4 병렬 실행

`src/test/resources/junit-platform.properties`:

```properties
# JUnit 5 병렬 실행 활성화
junit.jupiter.execution.parallel.enabled=true
junit.jupiter.execution.parallel.mode.default=concurrent
junit.jupiter.execution.parallel.mode.classes.default=concurrent

# 동시 실행 수 (CPU 코어 수와 동일)
junit.jupiter.execution.parallel.config.strategy=dynamic
junit.jupiter.execution.parallel.config.dynamic.factor=1.0
```

**주의**: 병렬 실행은 테스트 격리가 보장될 때만 안전하다.
- DB 상태를 공유하면 테스트 간 간섭 발생
- `@Transactional` + `@Rollback`으로 DB 격리
- `ThreadLocal` 기반 헬퍼(예: `TestCurrentUserContext`)는 스레드별로 독립

---

## 6. 안티패턴

### 도메인 Entity에 Mock 사용

```java
// 나쁜 예
Member mockMember = mock(Member.class);
given(mockMember.isActive()).willReturn(true);
policy.validate(mockMember); // 실제 Member의 불변식을 우회함

// 좋은 예
Member realMember = MemberFixture.createActive();
policy.validate(realMember);
```

### 통합 테스트에서 @MockitoBean 남용

```java
// 나쁜 예: 통합 테스트에서 Service까지 Mock으로 교체
@IntegrationTest
class OrderTest {
    @MockitoBean
    private PaymentService paymentService; // 실제 협력 검증 불가
    @MockitoBean
    private InventoryService inventoryService; // 컨텍스트 오염
}

// 좋은 예: 외부 시스템만 Fake로 교체
@IntegrationTest
@Import(FakePaymentGatewayConfig.class)
class OrderTest {
    // PaymentService, InventoryService는 실제 빈으로 유지
}
```

### Mock으로 Repository 교체 후 Service 단위 테스트 과다

Repository Mock으로 Service를 테스트해도 실제 쿼리 버그는 잡히지 않는다.
Repository 계층은 `@RepositoryJpaTest`로 별도 검증한다.

### Spy 남용

```java
// 나쁜 예: 내부 구현에 강하게 결합
RestaurantService spy = spy(restaurantService);
verify(spy, times(1)).calculateDistance(any()); // 내부 private 메서드 호출 추적
```

### Fake에 비즈니스 로직 추가

```java
// 나쁜 예: Fake가 실제 구현보다 더 복잡한 규칙을 가짐
class FakeOrderRepository implements OrderRepository {
    @Override
    public Order save(Order order) {
        if (order.getAmount() > 100000) {
            throw new RuntimeException("한도 초과"); // 이 규칙은 여기 있으면 안 됨!
        }
        store.put(order.getId(), order);
        return order;
    }
}
```

Fake는 저장·조회 메커니즘만 단순화한다. 비즈니스 규칙은 실제 도메인 객체에 있어야 한다.

---

## 7. 국내외 IT 기업 사례

### Toss

- 도메인 테스트에서 외부 의존 없는 순수 단위 테스트 강조
- Repository는 Fake 대신 실제 DB(Testcontainers)를 사용해 JPA 동작을 정확히 검증
- 참고: [토스ㅣSLASH 21 - 테스트 커버리지 100%](https://toss.im/slash-21)

### Google (Testing on the Toilet)

- "Test Double 선택 기준" — 테스트 충실도(fidelity) vs 속도·안정성 트레이드오프를 명시
- 실제 구현을 사용하는 것이 가장 충실도가 높다 (Hermetic Server 패턴)
- 참고: [Google Testing Blog](https://testing.googleblog.com/)

### Netflix

- Contract Testing (Pact)으로 마이크로서비스 간 Stub 대신 계약 검증
- Consumer-Driven Contract: Stub이 생산자 API와 실제로 일치하는지 CI에서 자동 검증
- 참고: [Netflix Tech Blog](https://netflixtechblog.com/)

### Martin Fowler — 테스트 더블 원문

- [TestDouble](https://martinfowler.com/bliki/TestDouble.html): 용어 정의 표준
- [TestPyramid](https://martinfowler.com/bliki/TestPyramid.html): 테스트 피라미드 원문
- Mocks vs Stubs 구분: 행위 검증(Mock) vs 상태 검증(Stub)

---

> **관련 문서**
> - [`TEST_DOUBLE_CONVENTION.md`](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/develop/docs/test/TEST_DOUBLE_CONVENTION.md) — 무엇을, 언제 사용할지
> - [`TEST_COMMON_CONVENTION.md`](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/develop/docs/test/TEST_COMMON_CONVENTION.md) — 공통 테스트 컨벤션
> - [`INTEGRATION_TEST_CONVENTION.md`](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/develop/docs/test/INTEGRATION_TEST_CONVENTION.md) — 통합 테스트 컨벤션
