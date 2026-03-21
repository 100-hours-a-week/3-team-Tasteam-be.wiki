# Chat SEND DB Overhead 부하테스트 설계

## 1. 부하테스트 설계 목표

Chat SEND 처리 시 메시지 저장 외 멤버 조회, 프로필 이미지 조회, 알림 이벤트 생성이 함께 수행되어 **SEND 1건당 DB 작업량이 과도하게 증가하는지 검증**.

핵심 관측 대상은 다음과 같음.

- SEND당 query 분포
- 단계별 처리시간
- Hikari pool 상태
- failure / timeout 지표
- 후행 처리 적체 지표

본 문서는 **문제를 미리 가정한 상태에서**, 해당 문제가 실제로 존재하는지 확인하기 위한 **부하테스트 설계 문서**.

장애 발생 후 원인 분석 문서가 아니라, 실제 부하 상황에서 **지표 기반 검증**을 위한 설계 문서.

가정한 문제는 다음과 같음.

- SEND 1건 처리 시 메시지 저장만 수행되지 않음
- 멤버 조회, 프로필 이미지 조회, 알림 이벤트 생성 동반 가능성
- SEND 수 증가에 따른 DB 작업량 급증 가능성
- SEND 지연, 실패, Hikari pending, connection timeout, 알림 적체 발생 가능성

---

## 2. 가정한 문제

### 2-1. 문제 정의

가정한 문제는 **Chat SEND DB Overhead**.

구체적인 DB 작업은 다음과 같음.

- 메시지 저장
- 채팅방 멤버 조회
- 프로필 이미지 조회
- 알림 이벤트 생성

### 2-2. 중요성

SEND는 채팅 서비스의 핵심 쓰기 경로.

읽기 API의 단건 지연과 달리, SEND는 사용 빈도와 동시성 모두 높음.

SEND 1건이 무거우면 아래 현상 발생 가능성.

- DB query rate 급증
- Hikari active connection 상승
- Hikari pending 발생
- connection acquire time 상승
- timeout 발생
- SEND failure 증가
- notification queue 적체
- stream pending 적체

이번 테스트의 목적은 단순 응답시간 측정이 아니라,

**SEND 1건이 DB에 얼마나 많은 작업을 유발하는지 확인**.

### 2-3. 가능한 배경 요인

- 채팅방 참여자 수 증가
- 멤버 조회 중복
- 프로필 조회 중복
- 알림 이벤트 생성의 동기 경로 포함
- 쿼리 구조 비효율
- 조회/쓰기 배치 처리 부재
- 캐시 전략 부재 또는 미흡
- 후행 처리 분리 부족

이번 테스트는 위 요인 중 무엇이 실제 병목을 유발하는지 식별하는 목적도 포함.

---

## 3. 테스트 목표

### 3-1. SEND 1건당 DB 작업량 확인

- SEND 1건당 DB 쿼리 수 분포
- p50, p95, p99 관측
- INSERT 중심인지, SELECT/INSERT 혼합 구조인지 확인

### 3-2. 단계별 병목 구간 확인

- message persist
- member fetch
- profile image fetch
- notification event create
- total service duration

어느 단계가 SEND latency를 키우는지 확인.

### 3-3. 읽기/쓰기 부담 구조 확인

- member fetch 비용
- profile image fetch 비용
- message persist 대비 조회성 작업 비용
- notification event create의 동기 경로 부담

### 3-4. DB/Hikari 병목 확인

- active / max 비율
- pending connection
- connection timeout
- SEND failure와의 상관관계

### 3-5. 개선 전 기준선 확보

향후 개선 항목과의 비교를 위한 baseline 확보.

- 닉네임/프로필 캐시 도입
- 알림 생성 비동기 분리
- SEND 경로 DB 작업 축소
- 조회 중복 제거
- 배치 처리 도입

---

## 4. 테스트 환경 명세

### 4-1. 애플리케이션 서버

- 서버 인스턴스 수: **2**
- blue/green upstream 슬롯 기준: `10.0.1.10`, `10.0.1.11`
- JVM 옵션: `XX:+UseContainerSupport -XX:MaxRAMPercentage=60.0 -Xss256k`
- 배포 버전 / Git SHA: `164562b781627724ba757b2b0db14b4bcc14d8ac`

### 4-2. 데이터베이스

- DB 엔진 / 버전: **PostgreSQL + PostGIS**

### 4-3. 커넥션 풀

- HikariCP `maximumPoolSize`: **50**
- `minimumIdle`: **10**
- `connectionTimeout`: **10000ms**
- `idleTimeout`: **600000ms**
- `maxLifetime`: **1800000ms**

### 4-4. Redis / 메시징 계층

- Redis 구성: **앱 설정은 단일 endpoint(host/port) 기준**
- Stream 사용 여부: **사용**
- `chat.stream.enabled=true`
- partition 기본값: **16**
- Pub/Sub 병행 여부: **기능 플래그 존재, 기본 비활성**
- `ws-pubsub-broadcast-enabled=false`
- 알림 executor thread 수 / queue 정책: **core 8 / max 32 / queue 1000(bounded) / AbortPolicy**

### 4-5. 네트워크

- App ↔ DB 네트워크 구간: **dev는 동일 호스트/로컬 인프라, stg/prod 동일 VPC 여부는 저장소 미기재**
- App ↔ Redis 네트워크 구간: **dev는 동일 호스트/로컬 인프라, stg/prod는 저장소 미기재**
- 외부 LB / 내부 LB 여부: **Caddy 기반 reverse proxy(blue/green 스위칭) 사용**

### 4-6. k6 실행 환경

- 실행 위치: **로컬 실행 (`k6 run` 직접 호출)**
- 실행 머신 vCPU / Memory: **11 cores / 18GB**
- k6 버전: **v1.6.1**
- 단일 실행기 / 분산 실행 여부: **단일 실행기**

---

## 5. 사전 점검 항목

- HTTP 요청 메트릭 수집 활성화 여부
- environment 공통 태그 적용 여부
- Chat SEND URI 템플릿 확인
- SEND 관련 커스텀 메트릭 노출 여부
- HikariCP 메트릭 노출 여부
- Grafana 환경 필터 방식 확정
- 시나리오 간 안정화 구간 반영 여부
- k6 실행 환경 리소스 확보 여부

---

## 6. 부하테스트 데이터 설계

테스트 데이터는 애매한 수준이 아니라 **고정된 규모**로 준비.

이번 부하테스트 기준 데이터셋은 아래와 같음.

### 6-1. 사용자 수

- 전체 사용자 수: **1,200명**
- SEND 발송 주체 사용자 수: **300명**
- 알림 수신 대상 포함 전체 활성 사용자 수: **1,000명**
- 프로필 이미지 보유 사용자 수: **1,000명**
- 프로필 이미지 미보유 사용자 수: **200명**

### 6-2. 채팅방 수

- 전체 채팅방 수: **80개**

구성은 다음과 같음.

- 소형 방 20개
- 중형 방 40개
- 대형 방 20개

### 6-3. 채팅방 참여자 수

정확한 분포는 다음과 같음.

- 소형 방 20개 × 5명 = **100 memberships**
- 중형 방 40개 × 15명 = **600 memberships**
- 대형 방 20개 × 40명 = **800 memberships**

총 membership 수: **1,500건**

### 6-4. SEND 대상 방 사용 비율

room selection 비율은 아래와 같이 고정.

- 소형 방 사용 비율: **10%**
- 중형 방 사용 비율: **60%**
- 대형 방 사용 비율: **30%**

### 6-5. room selection 구현 명세

테스트 스크립트에서 방 선택은 **균등 랜덤이 아니라 가중치 기반 선택**.

구현 원칙.

- `SharedArray`에 소형/중형/대형 방 목록 사전 로드
- 난수 0~1 생성
- `0.0 ≤ r < 0.1` 이면 소형 방 목록에서 1개 선택
- `0.1 ≤ r < 0.7` 이면 중형 방 목록에서 1개 선택
- `0.7 ≤ r ≤ 1.0` 이면 대형 방 목록에서 1개 선택
- 각 목록 내부에서는 균등 랜덤 선택

### 6-6. 메시지 데이터

- 메시지 길이: **고정 60자**
- 방별 기존 메시지 seed 데이터: **각 방 500건**
- 총 seed 메시지 수: **40,000건**

### 6-7. 알림 조건

- 모든 SEND는 발신자 제외 나머지 참여자에게 알림 이벤트 생성 조건 충족
- SEND 1건당 예상 알림 이벤트 수
    - 소형 방: 4건
    - 중형 방: 14건
    - 대형 방: 39건

### 6-8. 사용자-방 배치 규칙

- 300명의 발송 사용자 중 각 사용자는 최소 2개 방, 최대 6개 방 참여
- 대형 방에는 발송 사용자 120명 분산 배치
- 중형 방에는 발송 사용자 150명 분산 배치
- 소형 방에는 발송 사용자 30명 배치

### 6-9. 데이터 설계 의도

- 멤버 조회 비용 노출
- 프로필 조회 비용 노출
- 알림 이벤트 생성량 확대
- 특정 방 단일 hot spot 방지
- 중형/대형 방 비중 확보

---

## 7. k6 스크립트 설계

### 7-1. 스크립트 구조

- `setup()` 에서 사용자 토큰 / 방 목록 로드
- `SharedArray` 로 방 목록, 사용자 목록 공유
- 시나리오별 executor 분리
- 시나리오 종료 후 별도 cooldown 구간 확보

### 7-2. 인증 토큰 관리

- 발송 사용자 300명 중 테스트 대상 사용자 토큰 사전 발급
- 토큰은 `setup()` 단계에서 메모리에 적재
- VU마다 고정 사용자 1명 또는 사용자 pool 내 round-robin 배정
- 특정 사용자 편중 방지

### 7-3. 메시지 전송 로직

- 선택된 사용자 토큰으로 SEND 요청
- 메시지 본문은 60자 고정 + suffix 랜덤값 사용
- 동일 payload 반복 최소화
- 요청 실패 시 재시도 없음
- 재시도로 인한 부하 왜곡 방지

### 7-4. think time 처리

- Baseline: `1.5초 고정`
- Step Load: `1초 고정`
- Burst: `1초 고정`
- Long Steady: `1초 고정`

가변 random sleep 대신 고정값 사용.

예상 SEND 수 계산과 실제 측정치 차이 최소화 목적.

### 7-5. 방 선택 로직

- 소형 10%
- 중형 60%
- 대형 30%

가중치 기반 선택 필수.

균등 랜덤 선택 사용 금지.

### 7-6. 사용자-방 정합성

- 사용자는 자신이 참여 중인 방 목록 안에서만 SEND 가능
- 무작위 방 선택이 아니라, 사용자별 참여 방 subset 내에서 가중치 적용
- 권한 오류로 인한 실패율 왜곡 방지

### 7-7. 결과 수집

- HTTP status
- request duration
- scenario tag
- room size tag
- user tag는 저장하지 않음
- cardinality 폭증 방지 목적

---

## 8. 부하테스트 시나리오 설계

### 8-1. 공통 원칙

- SEND 경로 집중 부하
- 다른 API 호출 최소화
- room selection 분산
- 중형/대형 방 비중 확대
- 각 VU는 실제 사용자처럼 think time 보유
- 시나리오 간 잔여 상태 분리 필요

### 8-2. 시나리오 간 인터벌 규칙

각 시나리오 사이에 **3분 대기 구간** 삽입.

필요 시 최대 **5분까지 연장**.

다음 항목 안정화 후 다음 시나리오 진행.

- `hikaricp_connections_pending` = 0 또는 기준치 근접
- `notification_executor_queue_size` 증가 추세 중단
- `chat_stream_pending_messages` 증가 추세 중단
- `chat_send_failure_total` 증가율 안정화

---

### 8-3. 시나리오 A. Baseline

### 목적

- 정상 상태 기준선 확보
- SEND 1건당 기본 DB 작업량 관측
- 단계별 처리시간 기본값 확보

### 설정

- VU: **10**
- Duration: **5분**
- Think time: **1.5초 고정**
- 대상 방: 80개 중 가중치 기반 선택
- 예상 총 SEND 수: 약 **2,000건**

### 주요 관측

- `chat_send_total_service_duration_seconds`
- `chat_send_db_queries_per_request`
- `chat_send_message_persist_duration_seconds`
- `chat_send_member_fetch_duration_seconds`
- `chat_send_profile_image_fetch_duration_seconds`
- `chat_send_notification_event_create_duration_seconds`

### 기대 확인 포인트

- 낮은 부하에서도 SEND 1건 비용
- baseline p95 / p99
- 단계별 상대 비용

---

### 8-4. 시나리오 B. Step Load

### 목적

- 병목 발생 지점 탐색
- SEND 경로 확장성 확인
- DB/Hikari 병목 여부 확인

### 설정

- 1단계: **20 VU / 5분 / think time 1초**
- 2단계: **50 VU / 5분 / think time 1초**
- 3단계: **100 VU / 5분 / think time 1초**
- 4단계: **150 VU / 5분 / think time 1초**
- 5단계: **200 VU / 5분 / think time 1초**

총 테스트 시간: **25분**

### 예상 총 SEND 수

- 1단계: **6,000건**
- 2단계: **15,000건**
- 3단계: **30,000건**
- 4단계: **45,000건**
- 5단계: **60,000건**

총합: **156,000건**

### 주요 관측

- `chat_send_db_queries_per_request` p50 / p95 / p99
- `chat_send_message_persist_duration_seconds` p95
- `chat_send_member_fetch_duration_seconds` p95
- `chat_send_profile_image_fetch_duration_seconds` p95
- `chat_send_notification_event_create_duration_seconds` p95
- `hikaricp_connections_active`
- `hikaricp_connections_pending`
- `hikaricp_connection_timeout_total`
- `chat_send_failure_total`
- `http_server_requests_seconds_count`

### 기대 확인 포인트

- VU 증가와 query count 상승 관계
- 단계별 latency 상승 시점
- pending / timeout 발생 시점
- failure rate 상승 시점

---

### 8-5. 시나리오 C. Burst / Spike

### 목적

- 순간 부하 급증 시 취약점 노출
- timeout, failure, queue 적체 관측

### 설정

- Warmup: **2분 / 30 VU**
- Ramp-up: **1분 / 30 → 200 VU**
- Hold: **3분 / 200 VU**
- Ramp-down: **2분 / 200 → 30 VU**
- Think time: **1초 고정**

총 테스트 시간: **8분**

### 예상 총 SEND 수

- Warmup: **3,600건**
- Ramp-up: **6,900건**
- Hold: **36,000건**
- Ramp-down: **13,800건**

총합: 약 **60,300건**

### 주요 관측

- `hikaricp_connections_pending`
- `hikaricp_connection_timeout_total`
- `chat_send_failure_total`
- `notification_executor_queue_size`
- `chat_stream_pending_messages`

### 기대 확인 포인트

- 순간적 동시 SEND에서 DB 풀 고갈 여부
- timeout과 failure의 동시 증가 여부
- 후행 큐 적체 발생 여부

---

### 8-6. 시나리오 D. Long Steady

### 목적

- 장시간 지속 부하에서 누적 병목 확인
- queue/stream 적체 누적 여부 확인

### 설정

- VU: **120**
- Duration: **20분**
- Think time: **1초 고정**

### 예상 총 SEND 수

- **144,000건**

### 주요 관측

- `chat_send_total_service_duration_seconds` p95
- `notification_executor_queue_size`
- `chat_stream_pending_messages`
- `hikaricp_connections_active`
- `hikaricp_connections_pending`
- `chat_send_failure_total`

### 기대 확인 포인트

- steady 상태에서 queue 누적 여부
- 장시간 부하에서 드러나는 병목
- 후행 처리 밀림 여부

---

## 9. 수집 메트릭

### 9-1. Chat SEND Failure 관련

- `chat_send_failure_total`
- `http_server_requests_seconds_count`

관측 목적

- SEND 실패 건수
- HTTP SEND 요청 수 대비 failure rate
- 실패율 증가 시점

### 9-2. Hikari Timeout 관련

- `hikaricp_connection_timeout_total`

관측 목적

- DB connection timeout 발생 여부
- SEND failure와 timeout의 상관관계

### 9-3. DB Queries per SEND 관련

- `chat_send_db_queries_per_request`
- `chat_send_db_select_queries_per_request`
- `chat_send_db_insert_queries_per_request`

관측 목적

- SEND 1건당 DB 작업량 분포
- SELECT / INSERT 부담 분리

### 9-4. SEND 단계별 처리시간 관련

- `chat_send_message_persist_duration_seconds`
- `chat_send_member_fetch_duration_seconds`
- `chat_send_profile_image_fetch_duration_seconds`
- `chat_send_notification_event_create_duration_seconds`
- `chat_send_total_service_duration_seconds`

관측 목적

- 단계별 비용
- member / profile fetch 비용
- notification create 비용
- persist 대비 상대 비용

### 9-5. Hikari Pool 상태 관련

- `hikaricp_connections_active`
- `hikaricp_connections_pending`
- `hikaricp_connections_idle`
- `hikaricp_connections_max`

관측 목적

- 커넥션 풀 포화 시점
- active / max 비율
- pending 발생 여부

### 9-6. 비동기 적체 관련

- `notification_executor_queue_size`
- `chat_stream_pending_messages`

관측 목적

- 후행 처리 적체
- DB 문제와 큐 적체 연결 여부

---

## 10. Grafana 대시보드 구성

### 10-1. Row 1. Chat SEND Failures

### 패널 1. Failures per Second

- 메트릭
    - `chat_send_failure_total`
- 관측 목적
    - SEND 실패의 초당 발생량
    - 부하 증가와 failure 증가 시점 비교

### 패널 2. Failures in Last 5 Minutes

- 메트릭
    - `chat_send_failure_total`
- 관측 목적
    - 최근 5분 실패 누적량
    - 특정 인스턴스 집중 여부

### 패널 3. Chat SEND Failure Rate

- 메트릭
    - `chat_send_failure_total`
    - `http_server_requests_seconds_count`
- 관측 목적
    - 요청 대비 실패 비율
    - 실제 서비스 영향 수준

---

### 10-2. Row 2. Hikari Timeout

### 패널 1. DB Connection Timeouts per Second

- 메트릭
    - `hikaricp_connection_timeout_total`
- 관측 목적
    - 초당 timeout 발생량
    - DB 풀 고갈 시점

### 패널 2. DB Connection Timeouts in Last 5 Minutes

- 메트릭
    - `hikaricp_connection_timeout_total`
- 관측 목적
    - 최근 5분 timeout 누적량
    - 특정 인스턴스 편중 여부

### 패널 3. DB Connection Timeout Rate per Chat SEND

- 메트릭
    - `hikaricp_connection_timeout_total`
    - `http_server_requests_seconds_count`
- 관측 목적
    - SEND 요청 대비 timeout 비율
    - failure rate와의 관계

---

### 10-3. Row 3. DB Queries per SEND

### 패널 1. DB Queries per SEND Request

- 메트릭
    - `chat_send_db_queries_per_request`
- 관측 목적
    - SEND 1건당 query count 분포
    - p95 / p99 유지 수준
    - 일부 요청의 과도한 비용 여부

---

### 10-4. Row 4. SEND Stage Latency

### 패널 1. SEND Stage Latency p95

- 메트릭
    - `chat_send_message_persist_duration_seconds`
    - `chat_send_member_fetch_duration_seconds`
    - `chat_send_profile_image_fetch_duration_seconds`
    - `chat_send_notification_event_create_duration_seconds`
- 관측 목적
    - 단계별 병목 구간
    - persist 대비 조회 / 알림 단계 비용
    - 개선 포인트 우선순위

---

### 10-5. Row 5. HikariCP Connection Pool

### 패널 1. HikariCP Connections

- 메트릭
    - `hikaricp_connections_active`
    - `hikaricp_connections_idle`
    - `hikaricp_connections_max`
- 관측 목적
    - active / max 변화
    - idle 여유 감소 여부
    - 포화 근접 구간

### 패널 2. HikariCP Pending Connections

- 메트릭
    - `hikaricp_connections_pending`
- 관측 목적
    - connection 대기 발생 여부
    - DB 병목의 조기 징후

### 패널 3. HikariCP Pool Utilization

- 메트릭
    - `hikaricp_connections_active`
    - `hikaricp_connections_max`
- 관측 목적
    - pool 사용률 추이
    - 부하 단계별 포화 정도

---

### 10-6. Row 6. Async Backpressure

### 패널 1. Notification Queue Size

- 메트릭
    - `notification_executor_queue_size`
- 관측 목적
    - 알림 후행 처리 적체
    - SEND 증가 이후 큐 누적 여부

### 패널 2. Chat Stream Pending Messages

- 메트릭
    - `chat_stream_pending_messages`
- 관측 목적
    - 스트림 처리 지연
    - downstream 적체 여부

---

## 11. 시나리오별 판단 기준

수치 기준은 1차적으로 아래 값을 사용.

필요 시 Baseline 수행 후 보정.

### 11-1. Baseline 판단 기준

- `chat_send_db_queries_per_request` p95 > **20건** → 문제 후보
- `chat_send_member_fetch_duration_seconds` p95 > **40ms** → 문제 후보
- `chat_send_profile_image_fetch_duration_seconds` p95 > **40ms** → 문제 후보
- `chat_send_notification_event_create_duration_seconds` p95 > **30ms** → 문제 후보
- failure rate > **0.5%** → 비정상

### 11-2. Step Load 판단 기준

- `chat_send_db_queries_per_request` p95 > **25건** → 문제
- `hikaricp_connections_pending` 발생 지속 시간 > **30초** → 문제
- `hikaricp_connection_timeout_total` 증가 시작 → 문제
- failure rate > **1%** → 문제
- 특정 단계 p95가 Baseline 대비 **2배 이상** → 문제

### 11-3. Burst 판단 기준

- `hikaricp_connections_pending` 즉시 발생 → 병목 확인
- `hikaricp_connection_timeout_total` 증가 → 병목 확인
- failure rate > **2%** → 문제
- `notification_executor_queue_size`가 Hold 구간 동안 지속 증가 → 후행 적체
- `chat_stream_pending_messages`가 Warmup 수준으로 복귀하지 않음 → 적체

### 11-4. Long Steady 판단 기준

- `hikaricp_connections_pending`가 **5분 이상 반복 발생** → 문제
- failure rate > **1%** → 문제
- `notification_executor_queue_size`가 테스트 종료 시점까지 계속 증가 → 문제
- `chat_stream_pending_messages`가 테스트 종료 시점까지 계속 증가 → 문제
- 단계별 p95가 시간 경과에 따라 계속 상승 → 누적 병목

---

## 12. 테스트 결과 해석 기준

### 12-1. 문제 존재로 판단하는 패턴

### 패턴 A. SEND당 query 수가 높음

- `chat_send_db_queries_per_request` p95 / p99 높게 유지
- baseline부터 query 수 높음 또는 부하 증가에 따라 빠른 상승
- SEND 1건이 단순 INSERT가 아니라는 근거

### 패턴 B. 특정 단계 latency가 높음

- `chat_send_member_fetch_duration_seconds` p95 상승
- `chat_send_profile_image_fetch_duration_seconds` p95 상승
- `chat_send_notification_event_create_duration_seconds` p95 상승

persist보다 위 단계가 더 비싸면 SEND 부가 작업 병목으로 해석 가능.

### 패턴 C. DB/Hikari 병목 발생

- `hikaricp_connections_active` 가 max 근처까지 상승
- `hikaricp_connections_pending` 발생
- `hikaricp_connection_timeout_total` 증가
- `chat_send_failure_total` 증가

위 흐름이 연속적으로 나타나면 DB 또는 커넥션 풀이 직접 병목.

### 패턴 D. 조회성 비용이 큼

- `chat_send_member_fetch_duration_seconds` p95 높음
- `chat_send_profile_image_fetch_duration_seconds` p95 높음
- `chat_send_db_queries_per_request` 높음

위 세 가지가 함께 보이면 조회성 작업이 SEND 경로 DB 오버헤드의 핵심 원인.

### 패턴 E. 후행 처리 적체

- notification queue size 지속 상승
- stream pending messages 지속 상승
- SEND failure는 낮아도 백그라운드 적체 존재 가능

위 패턴이면 동기 경로 외 후행 처리부 병목도 함께 고려 필요.

---

## 13. 해석 시 주의사항

- `hikaricp_connection_timeout_total`은 timeout 이벤트가 없으면 시계열 부재 가능
- `chat_send_failure_total`은 `ChatService.sendMessage` 경유 호출(HTTP + WS) 포함
- `http_server_requests_seconds_count`는 HTTP 요청만 포함하므로 failure rate 분모 해석 시 채널 차이 고려 필요
- 특정 메트릭은 트래픽이 낮거나 이벤트가 없으면 `rate()` 기준 `No data`처럼 보일 수 있음
- instance 변수와 env 변수는 Grafana 변수 정의 상태에 따라 결과 달라질 수 있음
- Hikari pool 상태는 자동 바인딩 메트릭, SEND 전용 메트릭은 커스텀 계측
- 조회성 비용이 높다고 해서 원인이 하나로 단정되지는 않음. 조회 중복, 쿼리 구조, 캐시 전략, 데이터 양 증가 등 함께 검토 필요

---

## 14. 후속 문서

본 문서는 **문제 확인을 위한 부하테스트 설계 범위만 다룸**.

아래 내용은 별도 후속 문서로 관리.

- 개선 후 재검증 계획
- 개선안 적용 범위
- 개선 전/후 비교표
- 재테스트 시나리오 상세
- 메트릭 구현 매핑 상세
- 코드 위치 / 설정 위치 / 구현 참조 정보

---

## 15. 최종 테스트 수행 순서

1. 테스트 환경 명세 확정
2. 메트릭 노출 여부 확인
3. Grafana 대시보드 패널 구성 완료
4. Baseline 수행
5. **3분 안정화 구간**
6. Step Load 수행
7. **3분 안정화 구간**
8. Burst 수행
9. **5분 안정화 구간**
10. Long Steady 수행
11. 문제 존재 여부 판단
12. 결과 문서화