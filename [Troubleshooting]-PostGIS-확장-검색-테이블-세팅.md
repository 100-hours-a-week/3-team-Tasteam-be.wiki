| 항목 | 내용 |
|---|---|
| 문서 제목 | PostGIS 확장 + 검색 테이블 세팅 |
| 문서 식별자 | DB-008-01 |
| 문서 목적 | PostGIS 연동 및 검색 테이블 미생성 시 장애 대응 기록 |
| 책임자 | jian |
| 최초 작성일 | 2026.01.22 |
| 최종 수정일 | 2026.01.22 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# PostGIS 확장 + 검색 테이블 세팅

## 문제

- `ERROR: type "geometry" does not exist`
- `ERROR: relation "restaurant" does not exist`

로컬 PostgreSQL에서 검색 도메인이 동작하지 않았다.

`postgis` 활성화된 PostgreSQL과 `restaurant`, `member_serach_history` 같은 테이블이 필요했지만  
Docker Compose의 `postgres:17`에는 기본 PostGIS가 포함되지 않고 DB가 비어 있었다.

## 해결 절차

1. 로컬 PostgreSQL 컨테이너에 접속한다.
   ```bash
   docker-compose -f docker-compose.local.yml exec db psql -U tasteam -d tasteam
   ```
2. PostGIS 확장 활성화
   ```sql
   CREATE EXTENSION IF NOT EXISTS postgis;
   ```
3. 테이블 생성
   - `app-api` 마이그레이션(Flyway/Liquibase 또는 SQL) 적용 또는 수동 DDL 실행으로 `restaurant`, `member_serach_history` 테이블 생성
   - 예: `./gradlew -p app-api flywayMigrate`
4. 애플리케이션 재시작

## 참고

- `docker-compose.local.yml`의 DB는 외부 포트 5432로 노출되므로, `psql` 또는 DBeaver로 직접 접속해 초기화 상태를 점검한다.
- 동일 절차를 README/운영 문서에 남겨 신규 개발자 이행성을 확보한다.

### 상위/연관 문서

- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.01.22 | jian - BE | 트러블슈팅 문서 작성 | - |
