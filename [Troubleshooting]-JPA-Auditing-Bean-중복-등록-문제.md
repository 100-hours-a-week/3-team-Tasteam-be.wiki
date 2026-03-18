| 항목 | 내용 |
|---|---|
| 문서 제목 | JPA Auditing Bean 중복 등록 문제 |
| 문서 식별자 | DB-005-01 |
| 문서 목적 | 해당 트러블슈팅 이슈의 원인과 해결 과정을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.02.13 |
| 최종 수정일 | 2026.02.13 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# JPA Auditing Bean 중복 등록 문제

## 문제 상황

`@ServiceIntegrationTest` 사용 시 다음 에러 발생:

```
BeanDefinitionOverrideException: Invalid bean definition with name 'jpaAuditingHandler' defined in null:
Cannot register bean definition [...] for bean 'jpaAuditingHandler' since there is already [...] bound.
```

<br/>

## 원인 분석

### 설정 파일 구조

**메인 설정** (`JpaAuditingConfig.java`):
```java
@Configuration
@EnableJpaAuditing
public class JpaAuditingConfig {}
```

**테스트 설정** (`JpaAuditingTestConfig.java`):
```java
@TestConfiguration
@EnableJpaAuditing(dateTimeProviderRef = "testDateTimeProvider")
public class JpaAuditingTestConfig {
    @Bean
    public DateTimeProvider testDateTimeProvider() {
        return () -> Optional.of(FIXED_TEST_TIME);
    }
}
```

**테스트 어노테이션** (`ServiceIntegrationTest.java`):
```java
@Import({JpaAuditingTestConfig.class, TestStorageConfiguration.class})
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.NONE)
public @interface ServiceIntegrationTest {}
```

### 근본 원인

1. `@SpringBootTest`가 전체 애플리케이션 컨텍스트 로드
2. 메인 `JpaAuditingConfig`의 `@EnableJpaAuditing`이 `jpaAuditingHandler` 빈 등록
3. `@Import`로 `JpaAuditingTestConfig`도 로드
4. 테스트 설정의 `@EnableJpaAuditing`이 동일한 `jpaAuditingHandler` 빈 등록 시도
5. Spring Boot 2.1+에서 빈 오버라이딩 기본 비활성화로 충돌 발생

### @EnableJpaAuditing이 등록하는 빈들

- `jpaAuditingHandler` - 감사 처리 핸들러
- `jpaMappingContext` - JPA 매핑 컨텍스트
- `auditingEntityListener` - 엔티티 리스너

<br/>

## 해결 방법

### 방법 1: 테스트용 JpaAuditingConfig Import 제거
(해당 방법으로 채택됨)

```java
@Import({TestStorageConfiguration.class, TestcontainersConfiguration.class})
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.NONE)
public @interface ServiceIntegrationTest {}
```

메인 `JpaAuditingConfig`를 그대로 사용. 테스트에서 고정 시간이 필요 없다면 가장 단순한 해결책.

### 방법 2: 메인 설정에서 테스트 프로파일 제외

```java
@Configuration
@EnableJpaAuditing
@Profile("!test")  // test 프로파일에서 제외
public class JpaAuditingConfig {}
```

테스트용 설정만 로드되도록 함.

### 방법 3: 빈 오버라이딩 허용

`application-test.yml`:
```yaml
spring:
  main:
    allow-bean-definition-overriding: true
```

권장하지 않음 - 다른 빈 충돌 문제 숨길 수 있음.

### 방법 4: 조건부 테스트 설정

```java
@TestConfiguration
@ConditionalOnMissingBean(AuditingHandler.class)
@EnableJpaAuditing(dateTimeProviderRef = "testDateTimeProvider")
public class JpaAuditingTestConfig {}
```

## 검증 방법

```java
@ServiceIntegrationTest
@Transactional
class JpaAuditingConflictTest {

    @Autowired
    private ApplicationContext context;

    @Test
    void contextLoads() {
        // 컨텍스트 로드 성공 = 충돌 없음
        assertThat(context).isNotNull();
    }

    @Test
    void jpaAuditingHandlerExists() {
        assertThat(context.containsBean("jpaAuditingHandler")).isTrue();
    }
}
```

<br/>

## 알게된 점

1. `@EnableJpaAuditing`은 한 번만 선언해야 함
2. `@SpringBootTest`는 메인 설정을 모두 로드함
3. 테스트 설정 추가 시 메인 설정과 중복 여부 확인 필요
4. 테스트용 DateTimeProvider가 필요하면 별도 빈으로 등록하고 메인 설정에서 참조

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.02.13 | Devon.woo - BE | 트러블슈팅 문서 작성 | - |
