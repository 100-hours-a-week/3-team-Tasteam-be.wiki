| 항목 | 내용 |
|---|---|
| 문서 제목 | WebSocket STOMP 채팅에서 Principal null 이슈 해결 |
| 문서 식별자 | CH-003-01 |
| 문서 목적 | 해당 트러블슈팅 이슈의 원인과 해결 과정을 기록한다. |
| 책임자 | Sei.Jang(@Y0unse0) |
| 최초 작성일 | 2026.02.20 |
| 최종 수정일 | 2026.02.20 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# WebSocket STOMP 채팅에서 Principal null 이슈 해결

WebSocket + STOMP 기반 실시간 채팅 구현 과정에서 발생한

`Principal == null` 문제에 대한 트러블슈팅 로그

---

## 1. 문제 개요

### 1-1. 현상

- STOMP SEND 시 `@MessageMapping` 메서드에서 `Principal`이 null로 전달됨
- 그 결과 `NullPointerException` 발생
- 채팅 메시지 전송 로직이 정상 동작하지 않음

### 1-2. 대표 에러 로그

```
java.lang.NullPointerException: Cannot invoke"java.security.Principal.getName()"
because"principal"isnull
at ChatMessageWsController.send(...)
```

---

## 2. 초기 확인 및 가설

### 2-1. 핸드셰이크 / CONNECT 실패 의심

- WebSocket 연결 자체가 실패하는 것으로 의심
- 서버 로그 확인 결과:

```
stompSubProtocol[processed CONNECT(1)-CONNECTED(1)]
```

- 결론: WebSocket 연결 자체는 정상

---

### 2-2. CONNECT 단계 인증 실패 의심

- CONNECT 시 JWT 검증 로직에 로그 추가
- 서버 로그:

```
WSCONNECT authenticated. memberId=1001, sessionId=...
```

- 결론:
    - CONNECT 시점 JWT 인증 성공
    - memberId 정상 추출

---

## 3. Principal null 원인 분석

### 3-1. SEND 시점 Principal 확인

- ChatMessageWsController에 로그 추가

```
WS SEND received. chatRoomId=1, principal=null, sessionId=...
```

- 결론:
    - SEND 처리 시점에 Principal이 null

---

### 3-2. Interceptor 내부 상태 확인

- ChatWebSocketAuthInterceptor에 SEND 전/후 로그 추가

```
WS SEND pre-hydrate. sessionAttrsKeys=[memberId]
WS SENDuser restoredfromsession. memberId=1001
WS SEND post-hydrate. headerUser=1001
WS SEND received. principal=null
```

- 해석:
    - Interceptor 내부에서는 `accessor.setUser(...)`가 정상 수행됨
    - 하지만 실제 `@MessageMapping` 핸들러로 전달되는 `Principal`은 null
    - 즉, Interceptor에서 수정한 user 정보가 실제 메시지 객체에 반영되지 않음

---

## 4. 해결 방안 검토

### 4-1. HandshakeHandler 기반 Principal 확정 (검토만 함)

### 설계 아이디어

- WebSocket Handshake 단계에서 JWT 인증 수행
- `ChatHandshakeHandler extends DefaultHandshakeHandler` 구현
- `determineUser(...)`에서 Authorization 헤더 기반 Principal 생성
- WebSocket 설정에서 `.setHandshakeHandler(...)` 적용

### 검토 결과

- 브라우저 WebSocket은 핸드셰이크 요청에 커스텀 Authorization 헤더를 추가할 수 없음
- stomp.js의 `connectHeaders`는 STOMP CONNECT 프레임에만 적용됨
- Handshake 단계에서 JWT를 읽을 수 없으므로 인증 실패 가능성이 높음

### 결론

- 브라우저 기반 웹 서비스 환경에는 부적합
- 해당 방식은 채택하지 않음

---

### 4-2. sessionAttributes 기반 Principal 보강 (적용)

### 아이디어

- CONNECT 단계에서 인증 완료 후:
    - `sessionAttributes["memberId"] = memberId` 저장
- 이후 SUBSCRIBE / SEND 프레임 수신 시:
    - `accessor.getUser() == null` 인 경우
    - `sessionAttributes["memberId"]` 기반으로 `accessor.setUser(...)` 수행
- 프레임 단위로 Principal을 복원

### 주의 사항

- CONNECT 이전에 SEND 호출 시 여전히 null 가능
- 클라이언트 측에서 반드시 onConnect 이후 SEND 호출 필요

---

### 4-3. Message 재생성 방식 적용 (적용)

### 문제

- `accessor.setUser(...)`를 호출했지만
    
    실제 `@MessageMapping`에는 Principal이 반영되지 않음
    

### 원인

- Spring Messaging 구조상 MessageHeader는 immutable
- 기존 Message 객체를 그대로 반환하면 수정 내용이 반영되지 않음

### 해결

- Interceptor에서 수정된 헤더 기반으로 Message 재생성

```java
return MessageBuilder.createMessage(
    message.getPayload(),
    accessor.getMessageHeaders()
);
```

- 수정된 user 정보가 실제 메시지로 전달되도록 보장

---

## 5. 최종 결론

- 브라우저 기반 WebSocket 환경에서는 Handshake 단계 인증이 구조적으로 어렵다
    
    (Authorization 헤더 전달 제한)
    
- STOMP CONNECT 단계에서 확보한 사용자 정보를 세션에 저장한 뒤,
    
    SUBSCRIBE / SEND 프레임마다 Principal을 복구하는 구조가 현실적인 해결책이다
    
- Message 재생성 방식은 수정된 헤더를 실제 메시지에 반영하기 위한 필수 조치였다

---

## 6. 실제 적용된 변경 요약

### ChatWebSocketAuthInterceptor

- CONNECT 시 JWT 인증 및 `sessionAttributes`에 memberId 저장
- SUBSCRIBE / SEND 시 sessionAttributes 기반 Principal 복원
- 수정된 헤더가 반영되도록 Message 재생성 후 반환
- 디버깅 로그 추가

---

## 7. 정리

본 이슈는 단순한 인증 실패 문제가 아니라,

STOMP 프레임 단위 메시징 구조와 브라우저 WebSocket 제약이 결합된 구조적 문제였다.

Handshake 인증 대신 STOMP 세션 상태 기반 사용자 복원 구조를 적용하여

`Principal null` 문제를 안정적으로 해결하였다.

---

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.02.20 | Sei.Jang - BE | 트러블슈팅 문서 작성 | - |
