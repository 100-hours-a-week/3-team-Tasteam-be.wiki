| 항목 | 내용 |
|---|---|
| 문서 제목 | [BE] 트러블슈팅 로그 |
| 문서 목적 | 백엔드 트러블슈팅 문서를 빠르게 찾고 요약 정보를 확인하기 위한 인덱스다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.02.10 |
| 최종 수정일 | 2026.03.19 |
| 문서 버전 | v1.15 |

<br>

---

<br>

## 트러블슈팅 문서 목록

### 알림 `uq_notification_event_id` 중복 키 위반 [링크]([Troubleshooting]-알림-uq_notification_event_id-중복키-위반)
- 아웃박스 스캐너 Redis 락 TTL 만료로 같은 event_id가 재발행되어 notification 테이블 unique constraint 위반이 반복 발생하는 원인 분석 및 대안 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.20

### PWA 서비스워커 배포 캐시 갱신 실패 트러블슈팅 [링크]([Troubleshooting]-PWA-서비스워커-배포-캐시-갱신-실패-트러블슈팅)
- 배포 이후 SW 캐시가 갱신되지 않아 기존 설치 브라우저에서 이전 버전이 노출되는 이슈와 CI syntax/type 에러를 함께 정리한 트러블슈팅 로그
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.21

### findHotRestaurants 병목 분석 및 쿼리 최적화 [링크]([Troubleshooting]-findHotRestaurants-병목-분석-및-쿼리-최적화)
- 메인 HOT 섹션 캐시 미스 시 `findHotRestaurants` 쿼리 병목을 nearby CTE 방식으로 줄인 과정 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.19

### 알림 아웃박스 원자성 결함 수정 및 알림 중복 경로 제거 [링크]([Troubleshooting]-알림-아웃박스-원자성-결함-수정-및-알림-중복-경로-제거)
- 알림 중복 경로 제거와 `BEFORE_COMMIT + MANDATORY` 전환으로 outbox 원자성 결함을 수정하고 현재 보장 수준을 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.15

### 메인 섹션 캐시 정교화 트러블슈팅 로그 (Round 3) [링크]([Troubleshooting]-메인-캐시-정교화-및-고도화-Round-3)
- Geo 셀 크기, 좌표 캐시, TTL / Jitter 정책을 같이 재설계하고 Actuator / SQL 기준 검증 포인트까지 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.14

### 메인 API 성능 최적화 로그 Round 2 [링크]([Troubleshooting]-메인-API-성능-최적화-Round-2)
- idle 커넥션, AI 섹션 동기 실행, `group_member` 인덱스, 반경 확장 쿼리까지 묶어서 2차 구조 개선 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.14

### 채팅 chat_message PK 중복 시퀀스 불일치 복구 [링크]([Troubleshooting]-채팅-chat_message-PK-중복-시퀀스-불일치-복구)
- `chat_message.id` 기본 시퀀스와 JPA 시퀀스가 갈라져 duplicate key가 나던 문제를 복구 절차와 함께 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.14

### LettuceConnectionFactory is STOPPING 오류 [링크]([Troubleshooting]-LettuceConnectionFactory-is-STOPPING-오류)
- Redis 스트림 listener 컨테이너 종료 순서 미지정으로 `STOPPING` 예외가 발생한 케이스 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.14

### 검색 500 - PostgreSQL NULL 커서 파라미터 타입 추론 실패 [링크]([Troubleshooting]-검색-500-PostgreSQL-NULL-커서-파라미터-타입-추론-실패)
- 첫 페이지 요청에서 PostgreSQL `42P18` 500이 나던 문제를 native SQL `CAST`로 수정
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.13

### Spring 테스트 컨텍스트 분리 - @MockitoBean 과다 선언 [링크]([Troubleshooting]-Spring-테스트-컨텍스트-분리-MockitoBean-과다-선언)
- 불필요한 `@MockitoBean StorageClient` 때문에 ServiceIntegrationTest 컨텍스트가 분리되던 원인과 정리 기준을 기록
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.13

### 검색 전략 EXPLAIN 분석 및 MV_SINGLE_PASS 설계 [링크]([Troubleshooting]-검색-전략-EXPLAIN-분석-MV-SINGLE-PASS-설계)
- 현재 검색 전략의 병목 표, EXPLAIN 상세, SQL 예시, 트레이드오프, 후속 작업까지 한 번에 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.10

### 검색 쿼리 구현본 EXPLAIN 검증 [링크]([Troubleshooting]-검색-쿼리-구현본-EXPLAIN-검증)
- SearchQueryRepositoryImpl 기반 3개 전략(ONE_STEP/TWO_STEP/JOIN_AGGREGATE) 실행 계획 비교 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.10

### Hibernate 파생 삭제와 INSERT 순서 역전 문제 [링크]([Troubleshooting]-Hibernate-파생-삭제와-INSERT-순서-역전-문제)
- 파생 삭제와 INSERT가 같은 flush에서 충돌해 duplicate key가 발생한 액션 큐 순서 이슈 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.10

### 어드민 SPA ES 모듈 격리로 인한 크로스 파일 참조 오류 [링크]([Troubleshooting]-어드민-SPA-ES-모듈-격리로-인한-크로스-파일-참조-오류)
- 모듈 스코프에 따른 전역 참조 오류를 `window` 노출/호출 패턴 정리로 해결
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.10

### Reverse Geocode 엔드포인트 성능 개선 [링크]([Troubleshooting]-Reverse-Geocode-엔드포인트-성능-개선)
- 캐시 키 설계 근거, 대안 비교, 후속 모니터링 포인트까지 포함해 reverse geocode 병목 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.09

### 메인 API 성능 최적화 로그 [링크]([Troubleshooting]-메인-API-성능-최적화-로그)
- 메인 홈·AI 추천 API 병목을 위치 해석, 리뷰 집계, 병렬화, 캐시 적용으로 줄인 과정 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.09

### 검색 API 최적화 이슈 정리 [링크]([Troubleshooting]-검색-API-최적화-이슈-정리)
- Hibernate 6 Spatial 처리 문제와 병렬 트랜잭션 테스트 이슈를 묶어서 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.08

### Hibernate 6 ST_DWithin 조건식 처리 문제 [링크]([Troubleshooting]-Hibernate-6-ST_DWithin-조건식-처리-문제)
- Hibernate 6 JPQL이 `ST_DWithin(geography(...))` 를 boolean predicate로 인식하지 못하던 문제 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.08

### 비동기 테스트 미커밋 데이터 조회 문제 [링크]([Troubleshooting]-비동기-테스트-미커밋-데이터-조회-문제)
- `CompletableFuture.supplyAsync` 병렬 실행이 `@Transactional` 테스트의 미커밋 데이터를 읽지 못하던 문제 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.08

### 채팅 구독 스레드 OOM 복구 [링크]([Troubleshooting]-채팅-구독-스레드-OOM-복구)
- ChatStreamSubscriber 부팅 시 `unable to create native thread` OOM 원인 분석과 복구 조치 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.08

### 검색 API 병목 포인트 정리 [링크]([Troubleshooting]-검색-API-병목-포인트-정리)
- 검색 API 본문 쿼리와 검색어 기록 경로의 병목 포인트 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.08

### 스테이징 관측 지표 수집 중단 복구 [링크]([Troubleshooting]-스테이징-관측-지표-수집-중단-복구)
- Grafana 대시보드 주요 패널이 비어 보이던 스테이징 관측 연동 문제 복구
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.07

### User Activity Outbox 스키마 불일치 복구 [링크]([Troubleshooting]-User-Activity-Outbox-스키마-불일치-복구)
- User Activity Dispatch Outbox 스키마 불일치로 메트릭 수집 예외가 반복되던 문제 복구
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.07

### Spring 기동 실패 복구 [링크]([Troubleshooting]-Spring-기동-실패-복구)
- 빈 충돌과 순환 의존으로 앱 컨테이너가 기동 직후 종료되던 문제 복구
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.07

### Redis 모니터링 지표 해석 가이드 [링크]([Troubleshooting]-Redis-모니터링-지표-해석-가이드)
- Redis 대시보드 패널별 지표 확인 방법과 장애 신호 해석 가이드
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.06

### 좋아요 동시성 및 타임스탬프 정합성 이슈 처리 [링크]([Troubleshooting]-좋아요-동시성-및-타임스탬프-정합성-이슈-처리)
- 좋아요 동시성 처리와 타임스탬프 정합성 이슈 해결
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.02

### Spring 테스트 컨텍스트 최적화 [링크]([Troubleshooting]-Spring-테스트-컨텍스트-최적화)
- 테스트 전체 실행 시간을 줄이기 위해 로깅 설정, `@MockBean` 범위, Testcontainers 재사용을 정리한 최적화 기록
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.03.01

### Instant to PostgreSQL TIMESTAMPTZ 타입 캐스팅 오류 [링크]([Troubleshooting]-Instant-to-PostgreSQL-TIMESTAMPTZ-타입-캐스팅-오류)
- 사용자 활동 이벤트 저장 시 `Instant` 파라미터가 `TIMESTAMPTZ`로 캐스팅되지 않던 JDBC 바인딩 문제 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.02.28

### Presigned GET URL 캐싱 불가 문제 분석 및 서버 측 캐싱 개선 [링크]([Troubleshooting]-Presigned-GET-URL-캐싱-불가-문제-분석-및-서버-측-캐싱-개선)
- presigned URL이 매 요청마다 새로 발급돼 브라우저와 CDN 캐시가 무력화되던 문제를 서버 캐시로 완화한 기록
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.02.28

### 채팅 프로필 이미지/이미지 메시지 URL 만료 이슈 [링크]([Troubleshooting]-채팅-프로필-이미지-이미지-메시지-URL-만료-이슈)
- 채팅 재진입 시 프로필 이미지와 이미지 메시지 URL이 만료되어 깨지던 문제 정리
- 책임자: Sei.Jang(@Y0unse0)
- 작성일: 2026.02.22

### WebSocket/STOMP 채팅에서 Principal null 이슈 해결 [링크]([Troubleshooting]-WebSocket-STOMP-채팅에서-Principal-null-이슈-해결)
- WebSocket/STOMP 채팅 연결에서 인증 주체 전달이 누락돼 Principal이 null로 들어오던 문제 수정
- 책임자: Sei.Jang(@Y0unse0)
- 작성일: 2026.02.20

### 이미지 최적화 배치 작업 트러블슈팅 [링크]([Troubleshooting]-이미지-최적화-배치-작업-트러블슈팅)
- 기존 이미지를 스캔해 리사이즈와 WebP 변환을 수행하는 배치 작업 이슈 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.02.15

### 이미지 정리 배치 작업 [링크]([Troubleshooting]-이미지-정리-배치-작업)
- 만료되었거나 삭제 대상인 이미지를 S3에서 정리하는 배치 작업 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.02.15

### 병렬 테스트에서 Mockito Bean 충돌 [링크]([Troubleshooting]-병렬-테스트에서-Mockito-Bean-충돌)
- 병렬 테스트 환경에서 공유된 Mockito Bean 스텁이 충돌하던 문제 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.02.15

### 검색 쿼리 전략 비교 보고서 [링크]([Troubleshooting]-검색-쿼리-전략-비교-보고서)
- 검색 정확도와 거리 정렬을 함께 맞추기 위한 검색 쿼리 전략 비교
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.02.15

### 검색 쿼리 실행계획 비교 (서브쿼리 vs 조인) [링크]([Troubleshooting]-검색-쿼리-실행계획-비교-(서브쿼리-vs-조인))
- 검색 쿼리에서 서브쿼리와 조인 방식의 실행계획 차이 비교
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.02.15

### 검색 쿼리 1단계-2단계 비교 (TRGM + 유사도) [링크]([Troubleshooting]-검색-쿼리-1단계-2단계-비교-(TRGM-+-유사도))
- TRGM과 유사도 기반 검색에서 1단계·2단계 전략의 성능 차이 비교
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.02.15

### SecurityConfig CGLIB + DevTools 클래스로더 충돌 [링크]([Troubleshooting]-SecurityConfig-CGLIB-+-DevTools-클래스로더-충돌)
- DevTools 클래스 로더와 SecurityConfig 프록시 충돌로 앱이 시작되지 않던 문제 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.02.15

### SearchService - 검색 히스토리 중복 레코드 문제 [링크]([Troubleshooting]-SearchService-‐-검색-히스토리-중복-레코드-문제)
- 검색 히스토리 upsert 경쟁으로 중복 레코드와 `NonUniqueResultException`이 발생하던 문제 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.02.15

### SearchService - 검색 히스토리 및 그룹 검색 쿼리 트러블슈팅 [링크]([Troubleshooting]-SearchService---검색-히스토리-및-그룹-검색-쿼리-트러블슈팅)
- 검색 히스토리 저장과 그룹 검색 쿼리 구현 중 만난 핵심 이슈 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.02.15

### SearchQueryRepositoryTest 쿼리 타입 오류 정리 [링크]([Troubleshooting]-SearchQueryRepositoryTest-쿼리-타입-오류-정리)
- SearchQueryRepositoryTest 작성 중 만난 함수 인자 타입과 쿼리 구성 오류 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.02.15

### S3StorageClient - AWSCredentialsProvider 빈 누락 [링크]([Troubleshooting]-S3StorageClient---AWSCredentialsProvider-빈-누락)
- S3StorageClient 생성에 필요한 인증 빈이 없어 애플리케이션 기동이 실패하던 문제 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.02.15

### RestaurantQueryRepositoryImpl - Map.of() NullPointerException [링크]([Troubleshooting]-RestaurantQueryRepositoryImpl---Map.of()-NullPointerException)
- `Map.of()` 에 null 값이 들어가면서 `NullPointerException`이 발생하던 문제 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.02.15

### Hibernate SEQUENCE 시퀀스 이름 불일치 문제 [링크]([Troubleshooting]-Hibernate-SEQUENCE-시퀀스-이름-불일치-문제)
- Hibernate가 기대하는 시퀀스 이름과 실제 PostgreSQL 시퀀스 이름이 달라 기동이 실패하던 문제 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.02.15

### Enum 수정 시 CHECK 제약 자동 반영이 안 되던 문제 [링크]([Troubleshooting]-Enum-수정-시-CHECK-제약-자동-반영이-안-되던-문제)
- enum 값 변경 후 DB CHECK 제약이 자동 반영되지 않아 INSERT와 UPDATE가 실패하던 문제 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.02.15

### Controller Docs Interface 구현 시 @Valid 제약 조건 충돌 [링크]([Troubleshooting]-Controller-Docs-Interface-구현-시-@Valid-제약-조건-충돌)
- Controller와 Docs interface에 `@Valid` 제약을 중복 선언해 Bean Validation 충돌이 나던 문제 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.02.15

### 검색 API 커넥션 풀 고갈 문제 개선 [링크]([Troubleshooting]-검색-API-커넥션-풀-고갈-문제-개선)
- 검색 API 호출 시 커넥션 풀 고갈로 429와 504가 발생하던 문제 분석과 완화
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.02.13

### 검색 API 커넥션 풀 고갈 (REQUIRES_NEW로 2배 커넥션 점유) [링크]([Troubleshooting]-검색-API-커넥션-풀-고갈-(REQUIRES_NEW로-2배-커넥션-점유))
- `REQUIRES_NEW`로 요청당 커넥션을 2개씩 점유해 검색 API에서 풀 고갈이 발생하던 문제 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.02.13

### Testcontainers 테스트 속도 개선 [링크]([Troubleshooting]-Testcontainers-테스트-속도-개선)
- ServiceIntegrationTest 실행 시 30초 이상 걸리던 Testcontainers 초기화 시간 개선
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.02.13

### Member 프로필 이미지 저장 후 조회 실패 문제 [링크]([Troubleshooting]-Member-프로필-이미지-저장-후-조회-실패-문제)
- 프로필 이미지를 저장한 뒤 다시 조회하면 이미지가 보이지 않던 문제 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.02.13

### JPA Auditing Bean 중복 등록 문제 [링크]([Troubleshooting]-JPA-Auditing-Bean-중복-등록-문제)
- ServiceIntegrationTest 실행 시 JPA Auditing 관련 빈이 중복 등록되던 문제 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.02.13

### 개발계 리뷰 AI 분석 미실행 [링크]([Troubleshooting]-개발계-리뷰-AI-분석-미실행)
- 개발계 리뷰에서 AI 분석이 실행되지 않던 문제 정리
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.02.11

### 이미지 업로드 500 에러 및 상세 조회 시 URL Null 반환 이슈 해결 [링크]([Troubleshooting]-이미지-업로드-500-에러-및-상세-조회-시-URL-Null-반환-이슈-해결)
- 이미지 업로드 API 연동 중 발생한 DB 제약 조건 오류와 상세 조회 URL 누락 문제 해결
- 책임자: Sei.Jang(@Y0unse0)
- 작성일: 2026.02.10

### SQL Init 데이터 유실 트러블 슈팅 [링크]([Troubleshooting]-SQL-Init-데이터-유실-트러블-슈팅)
- SQL Init 과정에서 초기 데이터가 유실되던 문제 정리
- 책임자: jian
- 작성일: 2026.01.30

### Swagger UI 로그인 리다이렉트 트러블 슈팅 [링크]([Troubleshooting]-Swagger-UI-로그인-리다이렉트-트러블-슈팅)
- Swagger UI 로그인 후 리다이렉트가 어긋나던 문제 정리
- 책임자: jian
- 작성일: 2026.01.24

### BigDecimal 정밀도/스케일 트러블슈팅 [링크]([Troubleshooting]-BigDecimal-정밀도-스케일-트러블-슈팅)
- BigDecimal 정밀도와 스케일 불일치 문제 정리
- 책임자: jian
- 작성일: 2026.01.22

### PostGIS 확장 + 검색 테이블 세팅 [링크]([Troubleshooting]-PostGIS-확장-검색-테이블-세팅)
- PostGIS 확장과 검색 테이블 초기 세팅 정리
- 책임자: jian
- 작성일: 2026.01.22

### OAuth2 인증 요청 쿠키 역직렬화 실패 [링크]([Troubleshooting]-OAuth2-인증-요청-쿠키-역직렬화-실패)
- OAuth2 인증 요청 쿠키 역직렬화 실패 문제 수정
- 책임자: Devon.woo(@ImGdevel)
- 작성일: 2026.01.22

---

<br>

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.16 | 2026.03.20 | Devon.woo - BE | 알림 uq_notification_event_id 중복 키 위반 트러블슈팅 문서 추가 | - |
| v1.15 | 2026.03.19 | Devon.woo - BE | 어드민 SPA ES 모듈 격리 트러블슈팅 문서를 로컬 위키로 이관하고 링크를 전환 | - |
| v1.14 | 2026.03.19 | Devon.woo - BE | AP-012-01 findHotRestaurants 병목 분석 및 쿼리 최적화 문서 추가 | - |
| v1.13 | 2026.03.16 | Devon.woo - BE | 로그 인덱스에 누락돼 있던 기존 BE 트러블슈팅 4건 링크 보강 | - |
| v1.12 | 2026.03.16 | Devon.woo - BE | 알림 아웃박스 / Spring 테스트 컨텍스트 문서 추가 및 핵심 4건 본문 확장 반영 | - |
| v1.11 | 2026.03.16 | Devon.woo - BE | docs 기준 최신 트러블슈팅 6건 위키 반영(검색/캐시/Redis 종료/ES 모듈 이슈) | - |
| v1.10 | 2026.03.16 | Devon.woo - BE | 문서 헤더/목록 정리와 v1.10 표기 정합성 반영 | - |
| v1.9 | 2026.03.16 | Devon.woo - BE | 아카이브 경계를 제거하고 전체 목록이 시간순으로 자연스럽게 이어지도록 정리 | - |
| v1.8 | 2026.03.16 | Devon.woo - BE | 트러블슈팅 로그 목록 설명을 간결하게 정리하고 메타 정보를 책임자/작성일로 분리 | - |
| v1.7 | 2026.03.16 | Devon.woo - BE | 구 버전 트러블 슈팅 기록 페이지 제거 및 참조 링크 정리 | - |
| v1.6 | 2026.03.16 | Devon.woo - BE | 2026-02-15 이전 기록 아카이브를 개별 문서로 분리하고 링크 정리 | - |
| v1.5 | 2026.03.16 | Devon.woo - BE | 2026-02-15 이전 기록(트러블 슈팅 기록 페이지) 아카이브 섹션으로 통합 | - |
| v1.4 | 2026.03.14 | Devon.woo - BE | 메인 섹션 캐시 정교화 Round 3 문서 추가 | - |
| v1.3 | 2026.03.14 | Devon.woo - BE | 메인 API 성능 최적화 Round 2 문서 추가 | - |
| v1.2 | 2026.03.14 | Devon.woo - BE | 검색 500 NULL 커서 파라미터 타입 추론 실패 문서 추가 | - |
| v1.1 | 2026.02.10 | Devon.woo - BE | 문서 템플릿(헤더/하단) 반영 및 제목 간소화 | - |
