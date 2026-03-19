# Tasteam - Backend Wiki

### [🍽️ Tasteam 서비스 바로가기](https://tasteam.kr)
#### [ -> Backend Repository](https://github.com/100-hours-a-week/3-team-tasteam-be)
#### [ -> Backend Workspace](Backend-Workspace)
#### [ -> 문서 이관 현황](문서-이관-현황)
#### [ -> 검색 섹션 허브](검색-섹션-허브)
#### [ -> 멀티 모듈 섹션 허브](멀티-모듈-섹션-허브)

<br />

## 목차

> - [스프린트](#스프린트)
> - [도메인 테크 스팩](#도메인-테크-스팩)
> - [트러블슈팅 문서](#트러블슈팅-문서)
> - [ERD 및 테이블 정의서](#erd-및-테이블-정의서)
> - [API](#api)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-cicd-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)
> - [컨벤션 룰](#컨벤션-룰)
> - [참여자](#참여자)

<br />

## 스프린트

스프린트 | 기간 | 백엔드 개발 포커스 | 핵심 목적
-- | -- | -- | --
스프린트 1 | 2026.01.19 ~ 01.30 | 핵심 도메인 구축, 기본 API, 인증/권한 | MVP 동작 가능 상태
스프린트 2 | 2026.02.09 ~ 02.27 | 그룹 기반 추천 로직, 데이터 활용, 성능 개선 | 추천 서비스로서 가치 확보
스프린트 3 | 2026.03.09 ~ 03.20 | 개인화 추천, 반복 방지 로직, 운영 준비 | 완성도 및 확장성 확보

<br />

## 도메인 테크 스팩

| 링크 | 문서 제목 |
|---|---|
| [바로가기]([Tech-Specs]-문서-매핑표(원본-복사본)) | 문서 매핑표(원본-복사본) |
| [바로가기]([Tech-Specs]-인증(Auth)-테크-스펙) | 인증(Auth) 테크 스펙 |
| [바로가기]([Tech-Specs]-회원(Member)-테크-스펙) | 회원(Member) 테크 스펙 |
| [바로가기]([Tech-Specs]-음식점(Restaurant)-테크-스펙) | 음식점(Restaurant) 테크 스펙 |
| [바로가기]([Tech-Specs]-리뷰(Review)-테크-스펙) | 리뷰(Review) 테크 스펙 |
| [바로가기]([Tech-Specs]-음식점·리뷰(Restaurant·Review)-테크-스펙) | 음식점·리뷰(Restaurant·Review) 테크 스펙 |
| [바로가기]([Tech-Specs]-추천(Recommendation)-테크-스펙) | 추천(Recommendation) 테크 스펙 |
| [바로가기]([Tech-Specs]-검색(Search)-도메인-테크-스펙) | 검색(Search) 도메인 테크 스펙 |
| [바로가기]([Tech-Specs]-그룹-하위그룹(그룹가입)) | 그룹-하위그룹(그룹가입) |
| [바로가기]([Tech-Specs]-그룹‐서브그룹(Group‐Subgroup)-테크-스펙) | 그룹-서브그룹(Group-Subgroup) 테크 스펙 |
| [바로가기]([Tech-Specs]-채팅(Chat)-테크-스펙) | 채팅(Chat) 테크 스펙 |
| [바로가기]([Tech-Specs]-알림(Notification)-테크-스펙) | 알림(Notification) 테크 스펙 |
| [바로가기]([Tech-Specs]-이벤트-공지(Event-Notice)-테크-스펙) | 이벤트-공지(Event-Notice) 테크 스펙 |
| [바로가기]([Tech-Specs]-파일(File)-도메인) | 파일(File) 도메인 |
| [바로가기]([Tech-Specs]-분석(Analytics)-테크-스펙) | 분석(Analytics) 테크 스펙 |
| [바로가기]([Tech-Specs]-사용자-이벤트-수집(User-Activity)-테크-스펙) | 사용자 이벤트 수집(User-Activity) 테크 스펙 |

<br />

## 트러블슈팅 문서

### 트러블슈팅 로그

- [트러블슈팅 로그]([BE]-트러블슈팅-로그)

### 최근 추가

- [findHotRestaurants 병목 분석 및 쿼리 최적화]([Troubleshooting] findHotRestaurants 병목 분석 및 쿼리 최적화)
- [LettuceConnectionFactory is STOPPING 오류]([Troubleshooting]-LettuceConnectionFactory-is-STOPPING-오류)
- [검색 전략 EXPLAIN 분석 및 MV_SINGLE_PASS 설계]([Troubleshooting]-검색-전략-EXPLAIN-분석-MV-SINGLE-PASS-설계)
- [검색 쿼리 구현본 EXPLAIN 검증]([Troubleshooting]-검색-쿼리-구현본-EXPLAIN-검증)
- [Hibernate 파생 삭제와 INSERT 순서 역전 문제]([Troubleshooting]-Hibernate-파생-삭제와-INSERT-순서-역전-문제)
- [어드민 SPA ES 모듈 격리로 인한 크로스 파일 참조 오류]([Troubleshooting]-어드민-SPA-ES-모듈-격리로-인한-크로스-파일-참조-오류)
- [Reverse Geocode 엔드포인트 성능 개선]([Troubleshooting]-Reverse-Geocode-엔드포인트-성능-개선)

### 트러블슈팅 맵

<details>
<summary>열고 닫기</summary>

| [식별번호](링크) | 트러블 슈팅 문서 제목 | 날짜 | 책임자 |
|---|---|---|---|
| [AP-012-01]([Troubleshooting] findHotRestaurants 병목 분석 및 쿼리 최적화) | findHotRestaurants 병목 분석 및 쿼리 최적화 | 2026.03.19 | Devon |
| [SQ-013-01]([Troubleshooting] fetchGroups 병목 분석 및 최적화) | fetchGroups 병목 분석 및 최적화 | 2026.03.18 | Devon |
| [AP-011-01]([Troubleshooting]-알림-아웃박스-원자성-결함-수정-및-알림-중복-경로-제거) | 알림 아웃박스 원자성 결함 수정 및 알림 중복 경로 제거 | 2026.03.15 | Devon |
| [AP-010-01]([Troubleshooting]-메인-캐시-정교화-및-고도화-Round-3) | 메인 섹션 캐시 정교화 트러블슈팅 로그 (Round 3) | 2026.03.14 | Devon |
| [AP-009-01]([Troubleshooting]-메인-API-성능-최적화-Round-2) | 메인 API 성능 최적화 로그 Round 2 | 2026.03.14 | Devon |
| [SQ-012-01]([Troubleshooting]-검색-500-PostgreSQL-NULL-커서-파라미터-타입-추론-실패) | 검색 500 - PostgreSQL NULL 커서 파라미터 타입 추론 실패 | 2026.03.13 | Devon |
| [TS-004-01]([Troubleshooting]-Spring-테스트-컨텍스트-분리-MockitoBean-과다-선언) | Spring 테스트 컨텍스트 분리 - @MockitoBean 과다 선언 | 2026.03.13 | Devon |
| [AP-008-01]([Troubleshooting]-메인-API-성능-최적화-로그) | 메인 API 성능 최적화 로그 | 2026.03.09 | Devon |
| [SQ-001-01]([Troubleshooting]-검색-API-최적화-이슈-정리) | 검색 API 최적화 이슈 정리 | 2026.03.08 | Devon |
| [DB-001-01]([Troubleshooting]-Hibernate-6-ST_DWithin-조건식-처리-문제) | Hibernate 6 ST_DWithin 조건식 처리 문제 | 2026.03.08 | Devon |
| [TS-001-01]([Troubleshooting]-비동기-테스트-미커밋-데이터-조회-문제) | 비동기 테스트 미커밋 데이터 조회 문제 | 2026.03.08 | Devon |
| [CH-001-01]([Troubleshooting]-채팅-구독-스레드-OOM-복구) | 채팅 구독 스레드 OOM 복구 | 2026.03.08 | Devon |
| [SQ-002-01]([Troubleshooting]-검색-API-병목-포인트-정리) | 검색 API 병목 포인트 정리 | 2026.03.08 | Devon |
| [OB-001-01]([Troubleshooting]-스테이징-관측-지표-수집-중단-복구) | 스테이징 관측 지표 수집 중단 복구 | 2026.03.07 | Devon |
| [DB-002-01]([Troubleshooting]-User-Activity-Outbox-스키마-불일치-복구) | User Activity Outbox 스키마 불일치 복구 | 2026.03.07 | Devon |
| [AP-001-01]([Troubleshooting]-Spring-기동-실패-복구) | Spring 기동 실패 복구 | 2026.03.07 | Devon |
| [OB-002-01]([Troubleshooting]-Redis-모니터링-지표-해석-가이드) | Redis 모니터링 지표 해석 가이드 | 2026.03.06 | Devon |
| [AP-002-01]([Troubleshooting] 좋아요 동시성 및 타임스탬프 정합성 이슈 처리) | 좋아요 동시성 및 타임스탬프 정합성 이슈 처리 | 2026.03.02 | Devon |
| [CH-002-01]([Troubleshooting]-채팅-프로필-이미지-이미지-메시지-URL-만료-이슈) | 채팅 프로필 이미지/이미지 메시지 URL 만료 이슈 | 2026.02.22 | Sei |
| [CH-003-01]([Troubleshooting]-WebSocket-STOMP-채팅에서-Principal-null-이슈-해결) | WebSocket/STOMP 채팅에서 Principal null 이슈 해결 | 2026.02.20 | Sei |
| [IM-001-01]([Troubleshooting] 이미지 최적화 배치 작업 트러블슈팅) | 이미지 최적화 배치 작업 트러블슈팅 | 2026.02.15 | Devon |
| [IM-002-01]([Troubleshooting] 이미지 정리 배치 작업) | 이미지 정리 배치 작업 | 2026.02.15 | Devon |
| [TS-002-01]([Troubleshooting] 병렬 테스트에서 Mockito Bean 충돌) | 병렬 테스트에서 Mockito Bean 충돌 | 2026.02.15 | Devon |
| [SQ-003-01]([Troubleshooting] 검색 쿼리 전략 비교 보고서) | 검색 쿼리 전략 비교 보고서 | 2026.02.15 | Devon |
| [SQ-004-01]([Troubleshooting] 검색 쿼리 실행계획 비교 (서브쿼리 vs 조인)) | 검색 쿼리 실행계획 비교 (서브쿼리 vs 조인) | 2026.02.15 | Devon |
| [SQ-005-01]([Troubleshooting] 검색 쿼리 1단계-2단계 비교 (TRGM + 유사도)) | 검색 쿼리 1단계-2단계 비교 (TRGM + 유사도) | 2026.02.15 | Devon |
| [AP-003-01]([Troubleshooting] SecurityConfig CGLIB + DevTools 클래스로더 충돌) | SecurityConfig CGLIB + DevTools 클래스로더 충돌 | 2026.02.15 | Devon |
| [SQ-006-01]([Troubleshooting]-SearchService-‐-검색-히스토리-중복-레코드-문제) | SearchService - 검색 히스토리 중복 레코드 문제 | 2026.02.15 | Devon |
| [SQ-007-01]([Troubleshooting] SearchService - 검색 히스토리 및 그룹 검색 쿼리 트러블슈팅) | SearchService - 검색 히스토리 및 그룹 검색 쿼리 트러블슈팅 | 2026.02.15 | Devon |
| [SQ-008-01]([Troubleshooting] SearchQueryRepositoryTest 쿼리 타입 오류 정리) | SearchQueryRepositoryTest 쿼리 타입 오류 정리 | 2026.02.15 | Devon |
| [IM-003-01]([Troubleshooting] S3StorageClient - AWSCredentialsProvider 빈 누락) | S3StorageClient - AWSCredentialsProvider 빈 누락 | 2026.02.15 | Devon |
| [SQ-009-01]([Troubleshooting] RestaurantQueryRepositoryImpl - Map.of() NullPointerException) | RestaurantQueryRepositoryImpl - Map.of() NullPointerException | 2026.02.15 | Devon |
| [DB-003-01]([Troubleshooting]-Hibernate-SEQUENCE-시퀀스-이름-불일치-문제) | Hibernate SEQUENCE 시퀀스 이름 불일치 문제 | 2026.02.15 | Devon |
| [DB-004-01]([Troubleshooting] Enum 수정 시 CHECK 제약 자동 반영이 안 되던 문제) | Enum 수정 시 CHECK 제약 자동 반영이 안 되던 문제 | 2026.02.15 | Devon |
| [AP-004-01]([Troubleshooting]-Controller Docs Interface 구현 시 @Valid 제약 조건 충돌) | Controller Docs Interface 구현 시 @Valid 제약 조건 충돌 | 2026.02.15 | Devon |
| [SQ-010-01]([Troubleshooting]-검색-API-커넥션-풀-고갈-문제-개선) | 검색 API 커넥션 풀 고갈 문제 개선 | 2026.02.13 | Devon |
| [SQ-011-01]([Troubleshooting] 검색 API 커넥션 풀 고갈 (REQUIRES_NEW로 2배 커넥션 점유)) | 검색 API 커넥션 풀 고갈 (REQUIRES_NEW로 2배 커넥션 점유) | 2026.02.13 | Devon |
| [TS-003-01]([Troubleshooting]-Testcontainers-테스트-속도-개선) | Testcontainers 테스트 속도 개선 | 2026.02.13 | Devon |
| [IM-004-01]([Troubleshooting]-Member-프로필-이미지-저장-후-조회-실패-문제) | Member 프로필 이미지 저장 후 조회 실패 문제 | 2026.02.13 | Devon |
| [DB-005-01]([Troubleshooting]-JPA-Auditing-Bean-중복-등록-문제) | JPA Auditing Bean 중복 등록 문제 | 2026.02.13 | Devon |
| [AP-007-01]([Troubleshooting]-개발계-리뷰-AI-분석-미실행) | 개발계 리뷰 AI 분석 미실행 | 2026.02.11 | Devon |
| [IM-005-01]([Troubleshooting]-이미지-업로드-500-에러-및-상세-조회-시-URL-Null-반환-이슈-해결) | 이미지 업로드 500 에러 및 상세 조회 시 URL Null 반환 이슈 해결 | 2026.02.10 | Sei |
| [DB-007-01]([Troubleshooting]-SQL-Init-데이터-유실-트러블-슈팅) | SQL Init 데이터 유실 트러블 슈팅 | 2026.01.30 | Jian |
| [AP-006-01]([Troubleshooting]-Swagger-UI-로그인-리다이렉트-트러블-슈팅) | Swagger UI 로그인 리다이렉트 트러블 슈팅 | 2026.01.24 | Jian |
| [DB-006-01]([Troubleshooting]-BigDecimal-정밀도-스케일-트러블-슈팅) | BigDecimal 정밀도/스케일 트러블슈팅 | 2026.01.22 | Jian |
| [DB-008-01]([Troubleshooting]-PostGIS-확장-검색-테이블-세팅) | PostGIS 확장 + 검색 테이블 세팅 | 2026.01.22 | Jian |
| [AP-005-01]([Troubleshooting]-OAuth2-인증-요청-쿠키-역직렬화-실패) | OAuth2 인증 요청 쿠키 역직렬화 실패 | 2026.01.22 | Devon |

</details>

<br />

## ERD 및 테이블 정의서

| 구분 | 문서 | 링크 |
|---|---|---|
| ERD | ERD 설계 컨벤션 / 도메인 설계 가이드 | [바로가기]([Backend]-ERD-설계--규약-및-컨벤션-문서) |
| ERD | Tasteam ERD (ERDCloud) | [바로가기](https://www.erdcloud.com/d/TXZ3CApePpKwEyacT) |
| 테이블 정의서 | 설계 규약 및 작성 가이드 | [바로가기]([ERD]-테이블-정의서-설계-규약-및-작성-가이드) |
| 테이블 정의서 | Tasteam 테이블 정의서 (Wiki) | [바로가기]([ERD]-테이블-정의서) |
| SQL | SQL | [바로가기](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BERD%5D-SQL) |

<br />

## API

- [API 명세서]([BE-‐-API]-API-명세서)
- [API 설계 문서]([BE-‐-API]-API-설계-문서)
- [API 설계 컨벤션 인터페이스 규약]([BE-‐-API]-API-설계-컨벤션-인터페이스-규약)

<br />

## 배포 환경 및 CI/CD 파이프라인

- [배포 (Docker, ECR, CodeDeploy, CI-CD)](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%EB%B0%B0%ED%8F%AC-%28Docker%2C-ECR%2C-CodeDeploy%2C-CI-CD%29)
- [현재 상태 기준 배포 운영 런북](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%ED%98%84%EC%9E%AC-%EC%83%81%ED%83%9C-%EA%B8%B0%EC%A4%80-%EB%B0%B0%ED%8F%AC-%EC%9A%B4%EC%98%81-%EB%9F%B0%EB%B6%81)

<br />

## 코드 품질 관리 도구

| 도구 | 적용 위치 | 용도 |
|------|-------------|------|
| Spotless | `build.gradle`, `.husky/pre-commit` | Java 포맷 강제(`spotlessApply`, `spotlessCheck`) |
| Checkstyle | `build.gradle`, `config/checkstyle/*` | 네이버 룰 기반 스타일/정적 규칙 검사 |
| JaCoCo | `build.gradle`, `app-api/build.gradle` | 테스트 커버리지 리포트 생성 + 최소 커버리지 검증 |
| SpotBugs + FindSecBugs | `app-api/build.gradle`, `.github/workflows/ci-cd-full.yml` | 잠재 버그/보안 취약 패턴 정적 분석 |
| Java Test Fixtures | `app-api/build.gradle`, `src/testFixtures/java` | 공용 테스트 픽스처 모듈화 및 재사용 |

### 로컬 점검 명령

```bash
./gradlew spotlessCheck
./gradlew checkstyleMain checkstyleTest
./gradlew test jacocoTestReport jacocoTestCoverageVerification
./gradlew :app-api:spotbugsMain
```

### CI 기준

- `ci-quick-check`: feature/hotfix 브랜치에서 `build -x test` 중심 빠른 검증
- `ci-cd-full`: PR 기준 테스트 + SpotBugs 보안 분석 + 리포트 아티팩트 업로드
- `security-daily`: CodeQL 정기 보안 스캔

<br />

## 컨벤션 룰

- [Code 스타일 컨벤션]([BE]-Code-스타일-컨벤션)
- [Common 커밋 · 브랜치 컨벤션](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BCommon%5D-%EC%BB%A4%EB%B0%8B-%C2%B7-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EC%BB%A8%EB%B2%A4%EC%85%98)
- [테스트 컨벤션 맵]([BE]-테스트-컨벤션-맵)

<br />

## 참여자

| Sei.Jang | Devon.woo | Gayeon Lee |
|---|---|---|
| <img src="https://github.com/Y0unse0.png" width="128" alt="Y0unse0" /> | <img src="https://github.com/ImGdevel.png" width="128" alt="ImGdevel" /> | <img src="https://github.com/GY102912.png" width="128" alt="GY102912" /> |
| [@Y0unse0](https://github.com/Y0unse0) | [@ImGdevel](https://github.com/ImGdevel) | [@GY102912](https://github.com/GY102912) |
| Backend | Backend | Backend |
