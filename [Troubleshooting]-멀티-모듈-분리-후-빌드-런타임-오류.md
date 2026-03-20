# [Troubleshooting] 멀티 모듈 분리 후 빌드/런타임 오류

> 발생 시점: `module-infra:*` 코드 분리 작업 (PR #636)
> 관련 브랜치: `refactor/#636/module-infra-split`

---

## 1. RestClient Ambiguous Bean

### 증상

```
org.springframework.beans.factory.NoUniqueBeanDefinitionException:
No qualifying bean of type 'org.springframework.web.client.RestClient'
available: expected single matching bean but found 2: naverMapsRestClient, aiRestClient
```

Spring 컨텍스트 로드 단계에서 실패 → 통합 테스트 전체 `ApplicationContext failure threshold exceeded`로 연쇄 실패.

### 원인

- `NaverMapsClientConfig` (app-api): `naverMapsRestClient` 빈 등록
- `AiClientConfig` (module-infra:ai): `aiRestClient` 빈 등록

두 빈이 같은 `RestClient` 타입으로 컨텍스트에 등록된 상태에서,
`AiClientConfig.aiClient()` 메서드가 `RestClient` 타입으로 주입을 요청했음.

**분리 전**: 동일 모듈 내에서 파라미터명(`aiRestClient`)을 통해 qualifier 매칭이 됐을 가능성이 높음.
**분리 후**: 크로스 모듈 컴파일 환경에서 파라미터명 기반 qualifier가 불안정하게 동작.

### 해결

`@Qualifier` 명시:

```java
// AiClientConfig.java
@Bean
@ConditionalOnProperty(prefix = "ai", name = "stub-enabled", havingValue = "false", matchIfMissing = true)
public AiClient aiClient(@Qualifier("aiRestClient")
RestClient aiRestClient) {
    return new AiClient(aiRestClient);
}
```

### 교훈

멀티 모듈 환경에서 같은 타입의 `@Bean`이 여러 모듈에 분산될 수 있으면 반드시 `@Qualifier`를 명시해야 한다. 파라미터명 기반 qualifier는 동일 컴파일 단위 내에서는 동작하지만, 크로스 모듈에서는 보장되지 않는다.

---

## 2. JPA Named Parameter 인식 실패

### 증상

```
org.springframework.dao.InvalidDataAccessApiUsageException:
For queries with named parameters you need to provide names for method parameters;
Use @Param for query method parameters, or when on Java 8+ use the javac flag -parameters
```

`module-infra:persistence`에 이동된 JPA Repository의 `@Query`에서 `:paramName` 형태의 named parameter가 있는데, 파라미터 이름 정보가 바이트코드에 없어서 Spring Data가 인식하지 못함.

### 원인

Spring Boot Gradle Plugin(`org.springframework.boot`)은 컴파일 시 `-parameters` 플래그를 자동으로 추가한다.
`module-infra:persistence`는 `java-library` 플러그인만 적용되어 있어 이 플래그가 없었음.

```
# 루트 build.gradle의 모듈 플러그인 구분
module-app:*     → org.springframework.boot (Spring Boot 실행 jar)
module-infra:*   → java-library + io.spring.dependency-management (라이브러리 모듈)
module-internal:*→ java-library + io.spring.dependency-management (라이브러리 모듈)
```

### 해결

루트 `build.gradle`의 `subprojects` 블록에 전역 컴파일 옵션 추가:

```gradle
subprojects {
    // ...
    tasks.withType(JavaCompile).configureEach {
        options.compilerArgs << '-parameters'
    }
}
```

### 교훈

Spring Boot Plugin이 없는 라이브러리 모듈도 JPA, Spring MVC 등 파라미터명이 필요한 Spring 기능을 사용한다면 `-parameters` 플래그가 필요하다.
`subprojects`에 전역으로 설정하는 것이 가장 안전하며, 개별 모듈 누락을 방지한다.

---

## 참고

- [Spring Data JPA - @Param](https://docs.spring.io/spring-data/jpa/reference/jpa/query-methods.html)
- [Spring Boot Gradle Plugin - compilerArgs](https://docs.spring.io/spring-boot/gradle-plugin)
