| 항목 | 내용 |
|---|---|
| 문서 제목 | 채팅 이미지 만료 이슈 |
| 문서 식별자 | CH-002-01 |
| 문서 목적 | 해당 트러블슈팅 이슈의 원인과 해결 과정을 기록한다. |
| 책임자 | Sei.Jang(@Y0unse0) |
| 최초 작성일 | 2026.02.22 |
| 최종 수정일 | 2026.02.22 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# 채팅 이미지 만료 이슈

## 1. 문제 개요

### 1.1 현상

- 채팅 화면에서 프로필 이미지 및 이미지 메시지가 **처음 접속 시에는 정상 표시됨**
- 일정 시간이 지난 후(수 분 ~ 수십 분) 채팅방에 다시 접속하면
    
    **기존 메시지의 프로필 이미지/이미지 메시지가 표시되지 않음**
    
- 브라우저 Network 탭 확인 시 이미지 요청이 403 Forbidden 발생

### 1.2 영향 범위

- 채팅 메시지 목록 조회 API
- WebSocket 실시간 메시지 수신 시 포함되는 프로필 이미지 URL
- 이미지 메시지(파일 타입 메시지) 렌더링

---

## 2. 원인 분석

### 2.1 Presigned URL 사용으로 인한 만료 문제

- 채팅 메시지 응답에 포함된 이미지 URL에는 Presigned GET URL 파라미터가 포함됨

```
X-Amz-Algorithm=AWS4-HMAC-SHA256
X-Amz-Credential=...
X-Amz-Date=...
X-Amz-Expires=300
X-Amz-Signature=...
```

- 이는 **AWS S3 Presigned GET URL**로, 유효기간이 있는 임시 접근 URL
- 기존 문서에서는 “채팅/프로필 이미지는 Public URL로 내려간다”고 가정했으나,
    
    실제로는 `STORAGE_ACCESS_MODE` 설정에 따라 URL 생성 로직이 분기되고 있었음
    
- 현재 운영 환경에서는 `STORAGE_ACCESS_MODE=presigned` 설정으로 인해
    
    채팅 메시지 및 프로필 이미지 URL이 **항상 Presigned GET URL로 반환되고 있었음**
    
- Presigned URL 만료 이후에는 기존 메시지의 이미지 접근이 불가능해지며 403 발생

---

### 2.2 도메인별 이미지 URL 생성 정책 불일치

### 정상 동작 (그룹/음식점 이미지)

- 그룹/음식점 이미지 조회 시:
    - DB에는 파일 식별자(storageKey, fileUuid)만 저장
    - 조회 시점에 서버에서 URL 생성 로직을 거쳐 반환
    - 다만, 이 역시 **Public URL로 고정된 구조가 아니라**
        
        `STORAGE_ACCESS_MODE` 설정에 따라 Presigned/Public URL이 분기됨
        

### 문제 발생 (채팅/프로필 이미지)

- 채팅 메시지 조회 JPQL에서 다음 컬럼 직접 사용:

```
member.profileImageUrl
```

- 해당 컬럼 값 또한 `STORAGE_ACCESS_MODE=presigned` 설정 하에서
    
    Presigned GET URL이 저장·반환되고 있었음
    
- 결과적으로 채팅 조회 경로에서는
    
    Presigned URL이 만료되면 이미지 접근이 불가능해지는 구조
    

---

### 2.3 구조적 원인 요약

| 구분 | 그룹/음식점 이미지 | 채팅/프로필 이미지 |
| --- | --- | --- |
| URL 생성 정책 | `STORAGE_ACCESS_MODE`에 따라 Presigned/Public 분기 | 동일 |
| URL 만료 | Presigned 모드 시 발생 | Presigned 모드 시 발생 |
| 다시 접속 시 | Presigned 재발급으로 정상 표시 | Presigned 재발급으로 정상 표시 |
| 근본 원인 | 접근 정책이 도메인 특성과 맞지 않음 | 동일 |

> 동일한 파일 시스템(S3)을 사용하고 있으며,
> 
> 
> **문제의 본질은 “채팅 도메인에 Presigned 접근 정책을 그대로 적용한 구조적 설계 오류”였다.**
> 

---

## 3. 문제 발생 코드 경로

### 3.1 채팅 메시지 조회 JPQL

```
@Query("""
    select new com.tasteam.domain.chat.dto.ChatMessageQueryDto(
        m.id,
        m.memberId,
        member.nickname,
        member.profileImageUrl,
        m.content,
        m.type,
        m.createdAt
    )
    from ChatMessage m
    left join Member member on member.id = m.memberId
    ...
""")
```

- Presigned URL이 저장된 `member.profileImageUrl` 컬럼을 직접 사용

### 3.2 채팅 서비스 응답 생성

```
.map(item ->newChatMessageItemResponse(
item.id(),
item.memberId(),
item.memberNickname(),
item.memberProfileImageUrl(),// Presigned URL 그대로 전달
item.content(),
item.messageType(),
item.createdAt()
))
```

---

## 4. 해결 방향

### 4.1 설계 원칙

- Presigned URL은 업로드/단기 다운로드 용도로 적합
- 채팅 메시지, 프로필 이미지, 이미지 메시지 조회 응답에는
    
    **도메인 특성에 맞는 접근 정책(영구 접근 또는 재발급 구조)을 사용해야 함**
    
- 단, Public URL 사용 시에는 **S3 버킷 퍼블릭 오픈 또는 CDN 구성 등 인프라 전제 조건이 충족되어야 함**

---

## 5. 기대 효과

| 항목 | 변경 전 | 변경 후 |
| --- | --- | --- |
| 재접속 시 이미지 표시 | Presigned URL 만료로 403 발생 | URL 재발급 구조 또는 접근 정책 정비로 정상 표시 |
| 이미지 접근 정책 | 환경 변수 설정에 따른 암묵적 분기 | 도메인 특성에 맞는 접근 정책으로 명확화 |
| 운영 환경 인식 | 코드 기준으로만 판단 | 런타임 설정(`STORAGE_ACCESS_MODE`)까지 포함한 정책 인지 |
| 인프라 연계 설계 | 애플리케이션 단에서만 가정 | S3 퍼블릭 정책/CDN 여부까지 고려한 설계 |
| UX 안정성 | 시간 경과 시 이미지 깨짐 | 시간 경과와 무관하게 일관된 사용자 경험 제공 |
- Presigned URL 만료로 인한 채팅 이미지 깨짐 현상이 제거되어
    
    과거 메시지 재조회 시에도 이미지가 안정적으로 표시된다.
    
- URL 생성 정책과 인프라 설정(S3 접근 정책) 간의 불일치를 제거하여
    
    환경별로 동작이 달라지는 문제를 사전에 방지할 수 있다.
    
- 채팅/프로필 이미지와 같은 “과거 기록 조회 도메인”에 대해
    
    접근 정책을 명시적으로 설계함으로써 유지보수성과 예측 가능성이 개선된다.
    

---

## 6. 회고 / 배운 점

- 코드상으로는 Public URL을 반환하는 구조처럼 보여도,
    
    **실제 런타임 환경 변수(`STORAGE_ACCESS_MODE`) 설정에 따라 동작은 완전히 달라질 수 있다.**
    
- Presigned URL은 “임시 접근 토큰”의 성격이 강하므로,
    
    채팅 로그처럼 **과거 데이터를 반복 조회하는 도메인에는 구조적으로 적합하지 않다.**
    
- 인프라 설정(S3 퍼블릭 오픈 여부, CDN 적용 여부)을 고려하지 않은 채
    
    애플리케이션 레벨에서만 접근 방식을 설계하면,
    
    실제 운영 환경에서 즉시 403과 같은 장애로 이어질 수 있다.
    
- “고쳐진 것처럼 보이는 현상”은 재요청으로 인한 일시적 정상화일 수 있으므로,
    
    **시간 경과 후 재현 여부까지 포함해 검증하는 습관이 중요하다.**
    
- 파일 접근 정책은 도메인 특성(실시간/과거 조회)과 보안 요구사항을 함께 고려하여
    
    단일한 원칙으로 정리해두는 것이 장기 유지보수에 유리하다.

### 상위/연관 문서

- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.02.22 | Sei.Jang - BE | 트러블슈팅 문서 작성 | - |
