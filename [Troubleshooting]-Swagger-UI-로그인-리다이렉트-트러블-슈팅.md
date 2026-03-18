| 항목 | 내용 |
|---|---|
| 문서 제목 | Swagger UI 로그인 리다이렉트 트러블 슈팅 |
| 문서 식별자 | AP-006-01 |
| 문서 목적 | Docker 환경에서 Swagger UI 로그인 리다이렉트 발생 원인 정리 |
| 책임자 | jian |
| 최초 작성일 | 2026.01.24 |
| 최종 수정일 | 2026.01.24 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# Swagger UI 로그인 리다이렉트 트러블 슈팅

## 문제

API 서버를 Docker로 실행할 때  
`/swagger-ui/index.html` 접근이 즉시 `/login`으로 302 리다이렉트되며
Swagger UI가 표시되지 않았다.

로컬 실행에서는 동일 코드가 정상 동작했다.

## 분석

- `GET /swagger-ui/index.html` 자체가 302 처리
  - Response Header: `Location: /login`
- `Swagger OAuth2` `SecurityScheme` 미설정
- `/swagger-ui/**`, `/v3/api-docs/**`는 `permitAll`이 맞아도 Docker 환경에서만 리다이렉트 발생

### 상위/연관 문서

- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.01.24 | jian - BE | 트러블슈팅 문서 작성 | - |
