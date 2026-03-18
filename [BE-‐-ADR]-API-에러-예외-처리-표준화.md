- **작성자**: Devon(우승화)
- **작성일**: 2026.01.21
- **관련 서비스 / 시스템**: Tasteam Backend (Spring Boot 3)
- **의사결정 유형**: API 에러/예외 처리 표준화

---

# 에러/예외 처리 방식 결정 관련 질문서

- 클라이언트는 `code` 기반으로 분기한다(문구 변경과 무관하게 안정적이어야 함).
- `message`는 사용자 노출 가능성이 있어, 표현/문구 변경이 쉬워야 한다(향후 i18n 가능성 고려).
- HTTP Status는 의미에 맞게 일관되게 매핑한다(권한/인증/검증/리소스 부재/충돌 등).
- Validation 실패는 “첫 에러 1개”가 아니라 “필드별 에러 목록”을 내려주는 편이 UX에 유리하다.
- “예상 가능한 비즈니스 에러(4xx)”와 “예상하지 못한 시스템 에러(5xx)”를 분리해 다룬다(로깅/알림 기준도 분리).
- 에러 응답 바디는 가능한 한 공통 구조로 통일한다(예: `code`, `message`, `errors?`, `traceId?`).

### 에러 응답 바디 형태 초안

```json
{
  "code": "MEMBER_NOT_FOUND",
  "message": "사용자를 찾을 수 없습니다.",
  "errors": [
    { "field": "email", "message": "이메일 형식이 올바르지 않습니다." }
  ]
}
```

## 고민 중인 옵션

### 옵션 A) 예외 클래스 + 핸들러에서 상태/응답 매핑

- 구성 아이디어
  - `ErrorCode`는 “코드 값”만 관리(상태코드는 핸들러에서 `@ResponseStatus`로 결정)
  - `ErrorMessage`는 별도 상수 클래스로 관리
  - 케이스별 `xxxException`을 만들고, 전역 핸들러에서 예외 타입별로 응답을 만든다
- 내가 느낀 장점
  - 구현이 직관적이고 시작이 빠름
  - 케이스별로 핸들러를 분리하기 쉬움(상태코드/응답을 눈으로 확인 가능)
  - **비즈니스 로직에서 예외 종류로 어떤 종류의 예외를 던지는지 명확하게 보임**
- 내가 느낀 우려
  - `ErrorCode`/`ErrorMessage`/`Exception`/`Handler`로 정보가 분산됨(추가/변경 시 누락 위험)
  - 도메인별 에러가 늘어날수록 “예외 클래스 폭증” 가능성


### 옵션 B) `ErrorCode`(status+message) + `BusinessException`(단일 래퍼) + ResponseEntity

- 구성 아이디어
  - `ErrorCode`가 `HttpStatus`와 `message`를 소유한다(공통/도메인별 enum 분리 가능)
  - 도메인 로직에서는 `throw new BusinessException(MemberErrorCode.MEMBER_NOT_FOUND)` 같은 형태로 던진다
  - 전역 핸들러는 `BusinessException` 하나를 받아, `ErrorCode`에 담긴 정보를 그대로 응답한다
  - Validation 실패는 필드 에러 리스트로 변환해 내려준다
  - Swagger 문서화를 위해 “API별 발생 가능 에러 코드 집합”을 enum으로 관리하는 아이디어가 있다
- 내가 느낀 장점
  - 에러의 핵심 정보(status/code/message)가 한 곳(`ErrorCode`)에 모여있어 추적/일관성이 좋아짐
  - 도메인별 에러 확장이 비교적 자연스러움(도메인 enum 추가)
  - Validation 에러를 리스트로 내려주기 쉬움
- 내가 느낀 우려
  - `message` + `HttpStatus`를 `ErrorCode`에 고정하면 i18n/문구 A/B 테스트/표현 변경에 대한 결합도가 커질 수 있음
  - “정말로 예외 클래스가 1종(비즈니스)으로 충분한지” 혹은 세분화가 필요한지 고민됨

## 비교 관점

| 관점 | 옵션 A | 옵션 B |
|---|---|---|
| 에러 정보 위치 | 분산(코드/메시지/상태가 여러 곳) | 집중(`ErrorCode` 중심) |
| 확장성(도메인별) | 예외 클래스/핸들러 증가 가능 | 도메인 enum 추가로 확장 |
| Validation UX | 첫 에러 1개 반환 위험 | 필드 에러 리스트 응답에 적합 |
| 문구 변경/i18n | 메시지 분리 시 유리 | 메시지 결합도 증가 가능 |
| Swagger 문서화 | 별도 정리 필요 | API별 에러 집합 관리 아이디어 포함 |

## 확인 받고 싶은 질문

1. 실제로 현업에서는 어떤 방식으로 예외 처리를 하나요?  <br>
   추천하는 에러 처리 표준은 옵션 A/B 중 무엇에 가깝나요?

2. `ErrorCode`가 `HttpStatus`와 `message`를 같이 들고 있는 설계가 장기적으로 괜찮을까요?  
   - 만약 분리한다면, `message`는 어디에서(예: 메시지 키 + MessageSource/i18n) 결정하는 게 좋을까요?

3. 클라이언트 계약 관점에서 `code`는 어떤 형태가 좋을까요?  
   - enum name 그대로(`MEMBER_NOT_FOUND`) vs 별도 문자열/숫자 코드(`MEMBER_404_001`)  
   - 버저닝/호환성은 어떻게 가져가는 게 좋은지

4. Validation 실패 응답 스펙을 어떻게 가져가면 좋을까요?  
   - 필드 단위(`field`, `message`, `rejectedValue?`)를 어느 정도까지 노출할지  
   - 다중 필드 에러를 모두 내려주는 것이 맞는지

5. 운영 관점에서 4xx/5xx 로깅·알림 기준을 어떻게 잡는 게 좋을까요?  
   - 예: 5xx는 stacktrace+알림, 4xx는 warn/info, 특정 4xx만 알림 등

6. Swagger(OpenAPI) 문서화는 “API별 발생 가능 에러 코드 집합”을 코드로 관리하는 방식이 실용적일까요?  
   - 더 자동화/단순화할 수 있는 추천 방법이 있나요?
   

---

## 부록 A. 옵션 A 코드 스케치

### A-1) 에러 코드 정의

```java
public enum ErrorCode {

    /*
      400 Bad Request
     */
    USER_INPUT_REQUIRED,
    INVALID_USER_INPUT,
    INVALID_CREDENTIALS,
    INVALID_IMAGE_FORMAT,

    /*
      401 Unauthorized
     */
    AUTHENTICATION_REQUIRED,

    /*
      403 Forbidden
     */
    ACCESS_DENIED,

    /*
      404 Not Found
     */
    RESOURCE_NOT_FOUND,

    /*
      409 Conflict
     */
    USER_ALREADY_EXISTS,
    POST_LIKE_ALREADY_EXISTS,

    /*
      413 Content Too Large
     */
    IMAGE_TOO_LARGE,

    /*
      429 Too Many Requests
     */
    TOO_MANY_REQUESTS,

    /*
      500 Internal Server Error
     */
    INTERNAL_SERVER_ERROR
}
```

```java
public class ErrorMessage {

    public static final String INVALID_TOKEN = "토큰이 만료되었거나 존재하지 않습니다.";
    public static final String INVALID_CREDENTIALS = "인증 정보가 올바르지 않습니다.";
    public static final String EMAIL_ALREADY_EXISTS = "이미 사용 중인 이메일입니다.";
    public static final String NICKNAME_ALREADY_EXISTS = "이미 사용 중인 닉네임입니다.";
    public static final String COMMENT_NOT_EXISTS = "댓글을 찾을 수 없습니다.";
    public static final String ACCESS_DENIED = "접근 권한이 없습니다.";
    public static final String POST_NOT_EXISTS = "게시글을 찾을 수 없습니다.";
    public static final String POST_VIEW_NOT_EXISTS = "게시글 조회수 정보를 찾을 수 없습니다.";
    public static final String USER_NOT_EXISTS = "사용자를 찾을 수 없습니다.";
    public static final String TOO_MANY_REQUESTS = "비정상적으로 많은 요청을 보냈습니다. 잠시 후 다시 시도해주세요.";
    public static final String FILE_STORE_FAILED = "파일 저장에 실패했습니다.";
    public static final String INVALID_INPUT = "입력값이 유효하지 않습니다.";
    public static final String INTERNAL_SERVER_ERROR = "서버에서 에러가 발생했습니다.";
    public static final String UNAUTHORIZED_POST_WRITER = "게시글 작성자에게만 권한이 있습니다.";
    public static final String UNAUTHORIZED_COMMENT_WRITER = "댓글 작성자에게만 권한이 있습니다.";
    public static final String UNAUTHORIZED_POST_LIKE_USER = "게시글 좋아요 생성자에게만 권한이 있습니다.";
}
```

### A-2) 커스텀 예외 클래스 정의

```java
public class UnauthorizedWriterException extends RuntimeException {
    public UnauthorizedWriterException(String message) {
        super(message);
    }
}
```

```java
public record FieldErrorResponse(ErrorCode code, String message, String field) {
}
```

### A-3) 전역 예외 핸들러 등록

```java
@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(BindException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public FieldErrorResponse handleMethodArgumentNotValid(BindException e) {
        Optional<FieldError> fieldError = e.getBindingResult().getFieldErrors().stream()
                .findFirst();

        // 필드 에러가 없고 글로벌 에러만 있는 경우
        if (fieldError.isEmpty()) {
            String globalMessage = e.getBindingResult().getGlobalErrors().stream()
                    .findFirst()
                    .map(ObjectError::getDefaultMessage)
                    .orElse(ErrorMessage.INVALID_INPUT);

            return new FieldErrorResponse(ErrorCode.INVALID_USER_INPUT, globalMessage, null);
        }

        String field = fieldError.get().getField();
        String validation = fieldError.get().getCode();
        String message = fieldError.get().getDefaultMessage();
        ErrorCode code = "NotBlank".equals(validation)
                ? ErrorCode.USER_INPUT_REQUIRED
                : ErrorCode.INVALID_USER_INPUT;

        return new FieldErrorResponse(code, message, field);
    }

    @ExceptionHandler(InvalidCredentialsException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public ErrorResponse handleBadRequestException() {
        return new ErrorResponse(ErrorCode.INVALID_CREDENTIALS, ErrorMessage.INVALID_CREDENTIALS);
    }

    @ExceptionHandler(UnauthorizedWriterException.class)
    @ResponseStatus(HttpStatus.FORBIDDEN)
    public ErrorResponse handleForbiddenException(UnauthorizedWriterException e) {
        return new ErrorResponse(ErrorCode.ACCESS_DENIED, e.getMessage());
    }

    @ExceptionHandler(ResourceNotFoundException.class)
    @ResponseStatus(HttpStatus.NOT_FOUND)
    public ErrorResponse handleResourceNotFound(ResourceNotFoundException e) {
        return new ErrorResponse(ErrorCode.RESOURCE_NOT_FOUND, e.getMessage());
    }

    @ExceptionHandler(UserAlreadyExistsException.class)
    @ResponseStatus(HttpStatus.CONFLICT)
    public ErrorResponse handleUserAlreadyExistsException(UserAlreadyExistsException e) {
        return new ErrorResponse(ErrorCode.USER_ALREADY_EXISTS, e.getMessage());
    }

    @ExceptionHandler(FileStorageException.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public ErrorResponse handleFileStorageException(FileStorageException e) {
        return new ErrorResponse(ErrorCode.INTERNAL_SERVER_ERROR, e.getMessage());
    }

    @ExceptionHandler(DataConversionException.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public ErrorResponse handleDataConversionException(DataConversionException e) {
        log.error("Data conversion error: {}", e.getMessage());
        return new ErrorResponse(
                ErrorCode.INTERNAL_SERVER_ERROR,
                ErrorMessage.INTERNAL_SERVER_ERROR
        );
    }

    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public ErrorResponse handleUnexpectedException(Exception e) {
        log.error("Internal server error: {}", e.getMessage());
        return new ErrorResponse(
                ErrorCode.INTERNAL_SERVER_ERROR,
                ErrorMessage.INTERNAL_SERVER_ERROR
        );
    }
}
```

---

## 부록 B. 옵션 B 코드 스케치

```java
package com.tasteam.core.exception;

import org.springframework.http.HttpStatus;

public interface ErrorCode {
    HttpStatus getHttpStatus();
    String getMessage();

    default String name() {
        if (this instanceof Enum<?>) {
            return ((Enum<?>) this).name();
        }
        return this.getClass().getSimpleName();
    }
}
```

```java
package com.tasteam.core.exception.code;

import com.tasteam.core.exception.ErrorCode;
import lombok.Getter;
import lombok.RequiredArgsConstructor;
import org.springframework.http.HttpStatus;

@Getter
@RequiredArgsConstructor
public enum CommonErrorCode implements ErrorCode {

    // 공통 에러
    VALIDATION_FAILED(HttpStatus.BAD_REQUEST, "validation_failed"),
    INVALID_REQUEST(HttpStatus.BAD_REQUEST, "잘못된 요청입니다"),
    INTERNAL_SERVER_ERROR(HttpStatus.INTERNAL_SERVER_ERROR, "서버 내부 오류가 발생했습니다"),

    // 도메인 검증 에러 (500 - 서버 내부 로직 오류)
    INVALID_DOMAIN_STATE(HttpStatus.INTERNAL_SERVER_ERROR, "도메인 상태가 유효하지 않습니다"),

    // 권한 에러 (403 - Forbidden)
    NO_PERMISSION(HttpStatus.FORBIDDEN, "해당 리소스에 대한 권한이 없습니다");

    private final HttpStatus httpStatus;
    private final String message;
}

```

---

### B-1) 예외 클래스

```java
package com.tasteam.core.exception.http;

import com.tasteam.core.exception.ErrorCode;
import lombok.Getter;
import org.springframework.http.HttpStatus;

@Getter
public class BusinessException extends RuntimeException {

    private final ErrorCode errorCode;

    public BusinessException(ErrorCode errorCode) {
        super(errorCode.getMessage());
        this.errorCode = errorCode;
    }

    public BusinessException(ErrorCode errorCode, String message) {
        super(message);
        this.errorCode = errorCode;
    }

    public HttpStatus getHttpStatus(){
        return this.errorCode.getHttpStatus();
    }

}

```

---

### B-2) 전역 예외 핸들러

```java
@Slf4j
@RestControllerAdvice
public class GlobalExceptionHandler {

	/**
	 * 비즈니스 예외 처리 핸들러.
	 * <p>
	 * 도메인 로직에서 예상 가능한 오류(검증 실패, 권한 부족 등)를 처리한다.
	 * {@link BusinessException} 에 포함된 에러 정보를 기반으로
	 * HTTP 응답 코드와 에러 응답 바디를 생성한다.
	 */
	@ExceptionHandler(BusinessException.class)
	public ResponseEntity<ErrorResponse<?>> handleBusinessException(BusinessException e) {
		String errorCodeMessage = e.getErrorCode().toString();
		String errorMessage = e.getErrorCode().getMessage();

		ErrorResponse<Void> response = ErrorResponse.of(errorCodeMessage, errorMessage);
		return ResponseEntity.status(e.getHttpStatus()).body(response);
	}

	/**
	 * 요청 바인딩 / DTO 검증 실패 처리 핸들러.
	 * <p>
	 * {@link MethodArgumentNotValidException}, {@link BindException} 에서 발생한
	 * 필드 단위 오류 정보를 {@link FieldErrorResponse} 리스트로 변환하여 응답한다.
	 */
	@ExceptionHandler({MethodArgumentNotValidException.class, BindException.class})
	public ResponseEntity<ErrorResponse<?>> handleValidationException(BindException e) {
		List<FieldErrorResponse> errors = e.getBindingResult().getFieldErrors().stream()
			.map(fieldError -> FieldErrorResponse.of(
				fieldError.getField(),
				fieldError.getDefaultMessage(),
				fieldError.getRejectedValue()))
			.toList();

		ErrorResponse<List<FieldErrorResponse>> response = ErrorResponse.of(
			"INVALID_REQUEST",
			"요청 값이 올바르지 않습니다.",
			errors);
		return ResponseEntity.badRequest().body(response);
	}

	/**
	 * 처리되지 않은 모든 예외에 대한 최종 방어선 핸들러.
	 * <p>
	 * 예상하지 못한 서버 내부 오류를 500 상태 코드와 함께 반환한다.
	 * 상세 로깅 및 알림은 AOP 또는 로깅 설정에서 담당하며,
	 * 여기서는 클라이언트에 공통 에러 응답을 내려주는 역할만 수행한다.
	 */
	@ExceptionHandler(Exception.class)
	public ResponseEntity<ErrorResponse<?>> handleException(Exception e) {
		ErrorResponse<Void> response = ErrorResponse.of("서버 내부 오류가 발생했습니다");
		return ResponseEntity.internalServerError().body(response);
	}
}

```

### B-3) (아이디어) Swagger 문서화를 위한 API별 에러 집합

```java

/**
 * Swagger API 응답 설명을 위한 Enum
 * 각 API별로 발생 가능한 에러 코드를 정의
 */
@Getter
public enum SwaggerErrorResponseDescription {

	/* 예시
	AUTH_SIGNUP(new LinkedHashSet<>(Set.of(
		MemberErrorCode.INVALID_EMAIL_FORMAT,
		MemberErrorCode.INVALID_PASSWORD_FORMAT,
		MemberErrorCode.INVALID_NICKNAME,
		MemberErrorCode.DUPLICATE_EMAIL,
		MemberErrorCode.DUPLICATE_NICKNAME)))
	 */
	MEMBER_ME(new LinkedHashSet<>(Set.of(
		MemberErrorCode.MEMBER_NOT_FOUND))),
	MEMBER_PROFILE_UPDATE(new LinkedHashSet<>(Set.of(
		CommonErrorCode.INVALID_REQUEST,
		MemberErrorCode.MEMBER_NOT_FOUND,
		MemberErrorCode.EMAIL_ALREADY_EXISTS))),
	MEMBER_WITHDRAW(new LinkedHashSet<>(Set.of(
		MemberErrorCode.MEMBER_NOT_FOUND))),
		;

	private final Set<ErrorCode> errorCodeList;

	SwaggerErrorResponseDescription(Set<ErrorCode> errorCodeList) {
		// 공통 에러 추가
		errorCodeList.addAll(new LinkedHashSet<>(Set.of(
			CommonErrorCode.INTERNAL_SERVER_ERROR)));

		this.errorCodeList = errorCodeList;
	}
}

======

@Tag(name = "유저 API")
public interface UserControllerDocs {

    @Operation(
        summary = "내 사용자 정보 조회",
        description = "사용자가 가지고 있는 토큰 기반으로 사용자 정보를 조회합니다.",
        security = @SecurityRequirement(name = "JWT")
    )
    @CustomExceptionDescription(SwaggerResponseDescription.USER_DETAIL). /// 여기서 에러 정의
    SuccessRes<UserDetailRes> getProfile(@CurrentUser Long userId);

.....

}

```

### 실제 에러코드가 Swagger에 반영됨

<img width="867" height="664" alt="스크린샷 2026-01-21 15 17 21" src="https://github.com/user-attachments/assets/3c8e5504-c992-48df-a24d-9c920e36574d" />



