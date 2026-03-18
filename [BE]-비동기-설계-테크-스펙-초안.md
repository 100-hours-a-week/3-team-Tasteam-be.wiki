**Tasteam Async Job Platform V1 최종 테크 스펙**

**1. 목적**
- 현재는 단일 인스턴스/단일 AI 워커 환경에서 안정적으로 운영
- 향후 AI 서버 수평 확장 및 MQ 도입을 고려해 `Execution`과 `Delivery`를 분리
- 공통 인프라로 비교분석/리뷰분석/푸시알림 등 다중 도메인 재사용

**2. V1 범위**
- 포함
  - 공통 Job/Run 영속 모델
  - In-process 비동기 delivery + worker 실행
  - 비교분석 배치(03:00)를 공통 플랫폼으로 이전
  - Circuit Breaker(비교분석 도메인)
  - run/job 처리시간 기록
  - 락/동시성 제어(DB + 앱 레벨)
- 제외
  - MQ 도입
  - 고급 재시도/재시도 통계
  - 실시간 관리자 알림

**3. 정책**
- `FAIL_STREAK_THRESHOLD=2`
- `OPEN_COOLDOWN_SECONDS=300`
- `PROBE_JOBS=1`
- HALF_OPEN 규칙: 성공 1회면 CLOSED, 실패 1회면 OPEN
- breaker failure: timeout / unavailable / 5xx
- non-breaker failure: 4xx

**4. 아키텍처**
- `JobDeliveryPort`: 작업 전달 인터페이스
- `JobExecutor`: job 실행 진입점
- `JobHandler`: 도메인별 비즈니스 처리기
- `JobDispatcher`: claim, 상태 전이, finalize 담당
- `BreakerController`: breaker gate 및 전이 담당(도메인 옵션)
- V1 구현체
- `InProcessJobDelivery` -> `comparisonBatchExecutor`로 위임
- `Worker`가 DB에서 job claim 후 handler 실행

**5. 데이터 모델**
- `async_job_run`
- `id`, `job_type`, `status(RUNNING/ABORTED/COMPLETED)`
- `breaker_state(CLOSED/OPEN/HALF_OPEN)`, `consecutive_failures`, `open_until`, `last_failure_at`
- `total_jobs`, `success_jobs`, `failed_jobs`, `skipped_jobs`
- `started_at`, `ended_at`, `duration_ms`
- `async_job`
- `id`, `run_id`, `job_type`, `target_id(restaurant_id 등)`
- `status(PENDING/RUNNING/SUCCESS/FAILED/SKIPPED)`
- `last_error_code`, `skip_reason`
- `enqueued_at`, `started_at`, `ended_at`, `duration_ms`
- 제약/인덱스
- `UNIQUE(run_id, job_type, target_id)` (job idempotency)
- `(run_id, status, id)` (claim/finalize 성능)
- PostgreSQL 기준 권장: `UNIQUE(job_type) WHERE status='RUNNING'` (동일 타입 run 동시 실행 방지)

**6. 처리시간 측정**
- job
- `RUNNING` 진입 시 `started_at`
- 완료 시 `ended_at`, `duration_ms = ended_at - started_at`
- run
- 생성 시 `started_at`
- 종료 시 `ended_at`, `duration_ms = ended_at - started_at`
- run 시간은 wall-clock 기준(비동기 병렬 여부와 무관하게 정확)

**7. 락/동시성 스펙 (핵심)**
- Run 생성 락
- 앱 레벨: 스케줄러 진입 시 RUNNING run 존재 확인 후 빠른 skip
- DB 레벨: partial unique index로 최종 보장
- 충돌 시 insert 실패를 정상 시나리오로 처리(noise 최소화 로그)
- Job 생성 락
- 앱 레벨: 중복 적재 선제 차단
- DB 레벨: unique 제약 + `ON CONFLICT DO NOTHING`
- Job claim 락
- DB 레벨: `FOR UPDATE SKIP LOCKED` 또는 원자 UPDATE claim
- 목적: 다중 worker/인스턴스에서도 동일 job 중복 실행 방지
- Breaker 상태 락
- DB 레벨: `async_job_run` 행 `PESSIMISTIC_WRITE(SELECT ... FOR UPDATE)`
- 목적: `consecutive_failures`, `breaker_state`, `probe` 전이 경합 방지
- 주의: 락 트랜잭션은 짧게 유지, AI HTTP 호출은 트랜잭션 밖
- Run finalize 락
- job 완료 직후 `PENDING/RUNNING=0` 체크
- `UPDATE ... WHERE status='RUNNING'`으로 idempotent finalize
- 동시에 여러 worker가 finalize 시도해도 1회만 반영
- 스케줄러 중복 실행(멀티 인스턴스)
- V1 최소: DB unique로 안전성 확보
- 권장: ShedLock(DB) 추가로 불필요 시도 감소

**8. 실행기**
- `comparisonBatchExecutor` 분리 (`core=1,max=1`)
- queue는 운영값 `1~10`에서 선택
- 목적: API 처리 경로와 격리, 백프레셔 유지
- 최종 중복 방지는 executor가 아니라 DB 제약/락이 담당

**9. 배치 플로우 (비교분석)**
1. 03:00 스케줄러 실행
2. RUNNING run 생성 시도(중복이면 skip)
3. 대상 restaurant 목록 job 적재(PENDING)
4. delivery가 worker 실행 트리거
5. worker claim -> breaker gate 검사
6. OPEN 차단이면 SKIPPED
7. 허용이면 RUNNING -> AI 호출 -> SUCCESS/FAILED
8. breaker 카운터/상태 갱신
9. job 완료마다 run 집계 갱신 + finalize 조건 확인
10. 종료 시 run COMPLETED/ABORTED + ended_at/duration_ms 기록

**10. 관측 지표**
- run: total/success/failed/skipped, duration_ms
- breaker: open 횟수, open 누적 시간, 상태 전이 로그
- job: status 분포, duration_ms 분포, error code top N

**11. MQ 전환 호환성**
- 변경 범위는 Delivery 계층 중심
- `InProcessJobDelivery` -> `MqJobDelivery`
- `MqConsumer` -> 기존 `JobExecutor` 호출
- 도메인 handler/상태 테이블/breaker 로직은 재사용

**12. 테스트**
- 단위
- breaker 전이, 에러 분류, finalize idempotency
- 통합
- run/job 상태 전이, claim 중복 방지, OPEN 시 SKIPPED, run 종료 정확성
- 동시성
- run 생성 경쟁, job enqueue 경쟁, breaker row lock 경합 시나리오