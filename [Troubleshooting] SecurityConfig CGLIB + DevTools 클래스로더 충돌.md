| 항목 | 내용 |
|---|---|
| 문서 제목 | SecurityConfig CGLIB + DevTools 클래스로더 충돌 |
| 문서 식별자 | AP-003-01 |
| 문서 목적 | 해당 트러블슈팅 이슈의 원인과 해결 과정을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.02.15 |
| 최종 수정일 | 2026.02.15 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# SecurityConfig CGLIB + DevTools 클래스로더 충돌

## 에러

```
NoClassDefFoundError: com/tasteam/global/security/logout/filter/CustomLogoutFilter
```

Spring Boot 기동 시 `SecurityConfig`의 CGLIB 프록시 생성 과정에서 `CustomLogoutFilter` 클래스를 찾지 못함.

## 원인

`@Configuration`은 기본적으로 `proxyBeanMethods=true`이므로 CGLIB 프록시를 생성한다.
DevTools의 `RestartClassLoader`와 CGLIB의 클래스로더가 달라 필드 타입인 `CustomLogoutFilter`를 로딩하지 못함.

## 해결

```java
// before
@Configuration

// after
@Configuration(proxyBeanMethods = false)
```

`SecurityConfig`에 `@Bean` 간 상호 참조가 없으므로 CGLIB 프록시가 불필요하다.

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.02.15 | Devon.woo - BE | 트러블슈팅 문서 작성 | - |
