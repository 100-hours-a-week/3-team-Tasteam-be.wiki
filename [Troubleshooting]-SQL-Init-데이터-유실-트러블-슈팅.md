| 항목 | 내용 |
|---|---|
| 문서 제목 | SQL Init 데이터 유실 트러블 슈팅 |
| 문서 식별자 | DB-007-01 |
| 문서 목적 | `data.sql` 초기 데이터가 재시작 후 유지되지 않는 이슈 기록 |
| 책임자 | jian |
| 최초 작성일 | 2026.01.30 |
| 최종 수정일 | 2026.01.30 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# SQL Init 데이터 유실 트러블 슈팅

## 문제

`spring.sql.init.mode=always` 설정에도 불구하고  
`data.sql`/`data-local.sql`의 초기 데이터가 애플리케이션 재시작 후 DB에 남지 않았다.

Spring Boot 실행 순서:
1. SQL initializer (`data.sql`) 실행
2. `Hibernate ddl-auto=create` 수행

기존 테이블이 `DROP` → `CREATE` 되면서 새로 삽입한 seed 데이터가 즉시 삭제되었다.

## 적용된 변경

```yaml
spring:
  jpa:
    hibernate:
      ddl-auto: create
    defer-datasource-initialization: true

  sql:
    init:
      mode: always
```

- `spring.jpa.defer-datasource-initialization: true`를 추가해 Hibernate 스키마 생성 후 `data.sql` 실행되도록 순서를 조정했다.

### 상위/연관 문서

- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.01.30 | jian - BE | 트러블슈팅 문서 작성 | - |
