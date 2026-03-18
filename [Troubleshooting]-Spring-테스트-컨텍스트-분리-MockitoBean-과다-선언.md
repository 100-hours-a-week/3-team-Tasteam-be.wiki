| 항목 | 내용 |
|---|---|
| 문서 제목 | Spring 테스트 컨텍스트 분리 - @MockitoBean 과다 선언 |
| 문서 식별자 | TS-004-01 |
| 문서 목적 | `@MockitoBean` 조합 차이로 ServiceIntegrationTest 컨텍스트가 분리되던 원인과 정리 기준을 남긴다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.13 |
| 최종 수정일 | 2026.03.16 |
| 문서 버전 | v1.0 |

<br />

---

<br />

# Spring 테스트 컨텍스트 분리 - @MockitoBean 과다 선언

## 1. 현상

`@ServiceIntegrationTest` 기반 테스트가 예상보다 느렸고,
일부 클래스만 컨텍스트를 재사용하지 못하고 따로 뜨는 패턴이 있었다.

핵심 사례:

- `AdminRestaurantServiceIntegrationTest`만 별도 컨텍스트를 사용
- 원인 후보는 `@MockitoBean StorageClient`

## 2. 원인

Spring Boot 테스트 컨텍스트 캐시 키에는 아래 요소가 함께 들어간다.

- `@SpringBootTest` 설정
- `@ActiveProfiles`
- `@Import`
- `@MockitoBean` 목록

즉 `@MockitoBean` 구성이 하나만 달라도 별도 컨텍스트가 생긴다.

문제는 `AdminRestaurantService`가 이미 `FileService.getPublicUrl()` 경유로 바뀐 뒤에도
`@MockitoBean StorageClient`가 테스트에 남아 있었다는 점이다.

```java
// 변경 전
@MockitoBean StorageClient storageClient;
@MockitoBean NaverGeocodingClient naverGeocodingClient;
@MockitoBean RestaurantEventPublisher restaurantEventPublisher;

// 변경 후
@MockitoBean NaverGeocodingClient naverGeocodingClient;
@MockitoBean RestaurantEventPublisher restaurantEventPublisher;
```

`test` 프로필에서는 `TestStorageConfiguration`이 `FakeStorageClient`를 이미 등록하고 있으므로
`StorageClient` mock이 더 이상 필요하지 않았다.

## 3. 조치

- `AdminRestaurantServiceIntegrationTest`에서 `@MockitoBean StorageClient` 제거
- `RestaurantServiceIntegrationTest`와 동일한 mock 조합으로 정렬
- 결과적으로 두 테스트가 같은 컨텍스트를 공유하게 정리

## 4. 현재 컨텍스트 현황

2026.03.13 기준 고유 컨텍스트는 총 8개다.

| # | 어노테이션 | @MockitoBean 구성 | 공유 범위 |
|---|---|---|---|
| 1 | `@RepositoryJpaTest` | 공통 import | repository 테스트 |
| 2 | `@ServiceIntegrationTest` | 없음 | 다수 서비스 통합 테스트 |
| 3 | `@ServiceIntegrationTest` + `@TestPropertySource` | 없음 | rate limit 계열 |
| 4 | `BaseAdminControllerWebMvcTest` | 관리자 / MQ 운영 공통 mock | 관리자 WebMvc |
| 5 | `BaseControllerWebMvcTest` | 사용자 / 운영성 공통 mock | 일반 WebMvc |
| 6 | `@IntegrationTest` | 없음 | HTTP smoke |
| 7 | `@MessageQueueFlowTest` | 테스트 전용 `TestConfig` | MQ flow |
| 8 | `@MessageQueueFlowTest` | 다른 `TestConfig` | MQ flow 변형 |

개선 결과:

```text
컨텍스트 36개 -> 8개
```

## 5. 확인 방법

`application-test.yml`에 아래 로그를 켠다.

```yaml
logging:
  level:
    org.springframework.test.context.support: DEBUG
```

테스트 로그에서 보는 패턴:

```text
Loading ApplicationContext for [MergedContextConfiguration ...]
Retrieved ApplicationContext [...] from cache
```

CLI에서 바로 세는 방법:

```bash
./gradlew test 2>&1 | grep -c "Loading ApplicationContext"
```

## 6. 예방 가이드

1. 공통 fake / stub이 이미 있으면 `@MockitoBean`보다 그 구성을 먼저 확인한다.
2. 같은 레이어 테스트는 mock 조합을 되도록 기존 클래스와 맞춘다.
3. 서비스 의존 관계가 바뀌면 더 이상 쓰지 않는 `@MockitoBean`을 같이 제거한다.
4. WebMvc 테스트는 `BaseControllerWebMvcTest` 또는 `BaseAdminControllerWebMvcTest` 재사용을 우선한다.

## 7. 적용 파일

- `app-api/src/test/java/com/tasteam/domain/restaurant/service/AdminRestaurantServiceIntegrationTest.java`
- `app-api/src/test/java/com/tasteam/config/TestStorageConfiguration.java`

## 8. 연관 문서

- [Spring 테스트 컨텍스트 최적화]([Troubleshooting]-Spring-테스트-컨텍스트-최적화)
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 9. 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.03.16 | Devon.woo - BE | ServiceIntegrationTest 컨텍스트 분리 원인을 독립 트러블슈팅 문서로 이전 | - |
