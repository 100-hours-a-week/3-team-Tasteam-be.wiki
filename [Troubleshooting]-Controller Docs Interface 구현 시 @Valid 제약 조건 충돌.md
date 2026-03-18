| 항목 | 내용 |
|---|---|
| 문서 제목 | Controller Docs Interface 구현 시 @Valid 제약 조건 충돌 |
| 문서 식별자 | AP-004-01 |
| 문서 목적 | 해당 트러블슈팅 이슈의 원인과 해결 과정을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.02.15 |
| 최종 수정일 | 2026.02.15 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# Controller Docs Interface 구현 시 @Valid 제약 조건 충돌

## 에러

```
HV000151: A method overriding another method must not redefine the parameter constraint configuration,
but method MainController#getMain(Long, MainPageRequest) redefines the configuration of
MainControllerDocs#getMain(Long, MainPageRequest).
```

## 원인

Hibernate Validator는 JSR-380 Bean Validation 스펙에 따라 **override된 메서드에서 파라미터 제약 조건을 재정의하는 것을 금지**한다.

Controller가 Docs interface를 구현할 때:
- Interface에 `@ParameterObject` 등 어노테이션이 있는 파라미터에
- Controller에서 `@Valid`를 추가로 붙이면 "제약 조건 재정의"로 간주되어 에러 발생

```java
// Docs interface
SuccessResponse<MainPageResponse> getMain(
    @ParameterObject MainPageRequest request);

// Controller - 에러 발생!
public SuccessResponse<MainPageResponse> getMain(
    @Valid @ModelAttribute MainPageRequest request) { ... }
```

## 해결

`@Valid`는 Docs interface에만 선언하고, Controller에서는 제거한다.

```java
// Docs interface
SuccessResponse<MainPageResponse> getMain(
    @Valid @ParameterObject MainPageRequest request);

// Controller - @Valid 제거
@Override
public SuccessResponse<MainPageResponse> getMain(
    @ModelAttribute MainPageRequest request) { ... }
```

Validation은 interface의 `@Valid`가 상속되어 정상 동작한다.

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.02.15 | Devon.woo - BE | 트러블슈팅 문서 작성 | - |
