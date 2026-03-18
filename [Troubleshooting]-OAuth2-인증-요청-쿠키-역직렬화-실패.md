| 항목 | 내용 |
|---|---|
| 문서 제목 | OAuth2 인증 요청 쿠키 역직렬화 실패 |
| 문서 식별자 | AP-005-01 |
| 문서 목적 | OAuth2 인증 요청 쿠키 직렬화/역직렬화 실패 원인과 조치 기록 |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.01.22 |
| 최종 수정일 | 2026.01.22 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# OAuth2 인증 요청 쿠키 역직렬화 실패

## 문제

`oauth2_auth_request` 쿠키를 `Jackson`으로 역직렬화할 때  
`Serialization failed`(또는 `Deserialization failed`) 예외가 발생했다.

`OAuth2AuthorizationRequest`는 `Serializable` 인터페이스를 구현한 객체이므로  
`Jackson` 대신 Java 직렬화/역직렬화 방식이 필요하다.

## 적용된 변경

`SerializationUtil`에서 `ObjectMapper` 기반 처리 코드를 제거하고,  
`SerializationUtils.serialize()` / `SerializationUtils.deserialize()`를 사용하도록 변경했다.

기존에 쿠키에 저장된 바이트 배열을 안정적으로 복원할 수 있었다.

## 주의

기존 방식(`Jackson` 직렬화)으로 저장한 쿠키는 더 이상 읽을 수 없다.  
브라우저에서 `oauth2_auth_request`, `redirect_uri` 쿠키 삭제 후 재시도해야 한다.

### 상위/연관 문서

- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.01.22 | Devon.woo - BE | 트러블슈팅 문서 작성 | - |
