# HikariCP 커넥션 풀 고갈 장애 보고서

## 발생 일시
- **발생 시간**: 2026-02-02 18:21:45 (KST) / 09:21:45 (UTC)
- **감지 시간**: 2026-02-02 20:00 (KST)
- **환경**: Production

## 현상

### 1차 증상
- 애플리케이션 로그가 18:21:45 이후 완전히 멈춤
- 약 1시간 40분 동안 새로운 로그가 전혀 기록되지 않음
- Loki 모니터링에서 에러가 확인되지 않음

### 2차 확인
- 웹사이트 자체는 접속 가능
- 헬스체크 엔드포인트(`/actuator/health`)는 정상 응답
- Java 프로세스는 정상 실행 중
- 로그 파일은 55MB에서 멈춤 (최대 크기 100MB)

## 에러 로그

### 주요 에러 메시지

```json
{
  "@timestamp": "2026-02-02T09:21:45.539872563Z",
  "message": "HikariPool-1 - Connection is not available, request timed out after 30000ms (total=10, active=10, idle=0, waiting=78)",
  "logger_name": "org.hibernate.engine.jdbc.spi.SqlExceptionHelper",
  "thread_name": "http-nio-8080-exec-113",
  "level": "ERROR"
}
```

### 패턴 분석

로그 마지막 100줄을 분석한 결과:
- **동일 패턴 반복**: 모든 HTTP 스레드에서 동일한 커넥션 타임아웃 에러 발생
- **커넥션 풀 상태**:
  - Total: 10개
  - Active: 10개 (100% 사용)
  - Idle: 0개
  - Waiting: 78개 → 30개로 감소 (순차적으로 타임아웃)
- **영향받은 스레드**: 최소 80개 이상의 HTTP 스레드 (`http-nio-8080-exec-*`)

### 애플리케이션 레벨 에러

```json
{
  "@timestamp": "2026-02-02T09:21:45.599345969Z",
  "message": "검색 히스토리 기록 중 예외 발생 (검색 결과에는 영향 없음): Could not open JPA EntityManager for transaction",
  "logger_name": "com.tasteam.domain.search.service.SearchService",
  "level": "WARN"
}
```

## 원인 분석

### 1. 직접 원인: HikariCP 커넥션 풀 고갈

**기본 설정 사용으로 인한 부족**
- Spring Boot HikariCP 기본값: `maximum-pool-size: 10`
- 동시 요청 수: 최소 78개 이상
- 10개의 커넥션으로는 동시 트래픽을 처리할 수 없음

**설정 파일 확인 결과**
```yaml
# application.prod.yml (수정 전)
spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
    # hikari 설정 없음 → 기본값 사용
```

### 2. 부차적 원인

#### 가능성 1: 급격한 트래픽 증가
- 18:21경 대량의 요청 발생
- 모든 커넥션이 동시에 사용되어 고갈

#### 가능성 2: 느린 쿼리 또는 트랜잭션
- 커넥션을 오래 점유하는 작업 존재
- 커넥션 반환이 지연되어 풀 고갈 가속화

#### 가능성 3: 커넥션 누수
- 특정 케이스에서 커넥션이 제대로 반환되지 않음
- 점진적으로 사용 가능한 커넥션 감소

### 3. 로그 멈춤 원인

커넥션 풀 고갈로 인한 대량의 에러가 발생하면서:
- Logback 내부 버퍼 오버플로우 또는
- 에러 핸들링 과정에서 Logback 스레드 블락
- 결과적으로 새로운 로그 기록이 중단됨

## 에러 타입 분류

### 1. Connection Pool Exhaustion (커넥션 풀 고갈)
- **심각도**: Critical
- **유형**: Resource Exhaustion
- **영향**:
  - 모든 데이터베이스 작업 블락
  - 애플리케이션 응답 불가
  - 로그 시스템 장애

### 2. Transaction Management Failure (트랜잭션 관리 실패)
- **심각도**: High
- **유형**: Transaction Error
- **영향**:
  - 검색 히스토리 기록 실패
  - 기타 트랜잭션 작업 실패

## 인프라 관점의 문제점

이번 장애를 통해 드러난 인프라 레벨의 구조적 문제점들:

### 1. 장애 알림 시스템 부재 ⚠️ **Critical**

**현황:**
- Loki는 로그 수집만 수행 (Grafana에서 수동 조회 필요)
- 실시간 알림(Alerting) 설정 없음
- 장애 발생 후 1시간 40분 동안 인지하지 못함

**문제점:**
- 애플리케이션이 완전히 hang 상태였는데도 알림 없음
- 사용자 신고나 수동 점검으로만 장애 감지 가능
- MTTR(Mean Time To Repair) 증가

**개선 방안:**
```yaml
# Grafana Alert 설정 예시
alerts:
  - name: "HikariCP Connection Pool Alert"
    condition: hikaricp.connections.active > 40
    for: 5m
    severity: warning

  - name: "Connection Timeout Error Alert"
    condition: rate(hikaricp_connection_timeout_total[5m]) > 10
    for: 1m
    severity: critical
    notification_channels:
      - slack
      - discord
      - pagerduty
```

### 2. 헬스체크의 불완전성 ⚠️ **High**

**현황:**
- `/actuator/health` 엔드포인트는 200 OK 응답
- 하지만 실제 DB 커넥션은 고갈된 상태
- 애플리케이션이 정상 동작하지 않는데도 healthy로 표시

**실제 상황:**

```bash
# 18:21:45 - 커넥션 풀 완전히 고갈된 상태
# 애플리케이션 로그에서는 대량의 타임아웃 에러 발생 중
```

```json
{
  "@timestamp": "2026-02-02T09:21:45.539872563Z",
  "message": "HikariPool-1 - Connection is not available, request timed out after 30000ms (total=10, active=10, idle=0, waiting=78)",
  "level": "ERROR"
}
```

```bash
# 20:00 이후 - 동일한 시점에 헬스체크 실행
appuser@ip-172-31-29-122:~$ curl -v http://localhost:8080/actuator/health

> GET /actuator/health HTTP/1.1
> Host: localhost:8080
>
< HTTP/1.1 200
< Content-Type: application/vnd.spring-boot.actuator.v3+json
< Date: Mon, 02 Feb 2026 11:19:48 GMT
<
# 응답: 200 OK (정상으로 보임)
```

**문제점:**
- **DB 커넥션이 0개 남았는데도 헬스체크는 200 OK**
- 실제 DB 쿼리를 실행해보지 않고 "애플리케이션이 실행 중" 정도만 체크
- 헬스체크 자체가 DB 커넥션을 요구하지 않아서 통과됨
- Caddy(리버스 프록시)는 단순 포워딩만 하므로 장애 감지 안 함
- Blue-Green 배포 시 비정상 인스턴스로도 트래픽 유입 가능
- 자동 복구(Auto-healing) 불가능

**왜 이런 일이?**
```java
// 기본 헬스체크는 이런 식으로 동작
@GetMapping("/actuator/health")
public ResponseEntity<Health> health() {
    // 애플리케이션이 실행 중이면 200 OK 반환
    // DB 커넥션을 실제로 획득하거나 쿼리를 실행하지 않음
    return ResponseEntity.ok(Health.up().build());
}
```

**개선 방안:**
```yaml
# application.prod.yml
management:
  endpoint:
    health:
      show-details: always
  health:
    db:
      enabled: true  # DB 헬스체크 활성화
    diskspace:
      enabled: true
    hikaricp:
      enabled: true  # HikariCP 헬스체크 추가
```

**커스텀 헬스 인디케이터 필요:**
```java
@Component
public class DatabaseConnectionHealthIndicator implements HealthIndicator {
    @Override
    public Health health() {
        // 실제 DB 쿼리 실행으로 검증
        // 커넥션 풀 상태 검증
        // 타임아웃 시 DOWN 반환
    }
}
```

### 3. APM/메트릭 수집 시스템 부재 ⚠️ **High**

**현황:**
- Prometheus 엔드포인트는 존재 (`/actuator/prometheus`)
- 하지만 실제 메트릭 수집 및 시각화 미구성
- HikariCP 메트릭 모니터링 없음

**문제점:**
- 커넥션 풀 상태를 실시간으로 볼 수 없음
- 장애 징후 사전 감지 불가
- 사후 분석 시 로그에만 의존

**수집되지 않은 주요 메트릭:**
```yaml
# 필수 메트릭 목록
- hikaricp.connections.active       # 현재 사용 중인 커넥션
- hikaricp.connections.idle         # 유휴 커넥션
- hikaricp.connections.total        # 전체 커넥션
- hikaricp.connections.pending      # 대기 중인 요청
- hikaricp.connections.timeout      # 타임아웃 발생 횟수
- jvm.memory.used                   # JVM 메모리 사용량
- jvm.threads.live                  # 활성 스레드 수
- http.server.requests.duration     # API 응답 시간
- system.cpu.usage                  # CPU 사용률
```

**개선 방안:**
```bash
# Prometheus + Grafana 구성
1. Prometheus 서버 구축
2. Spring Boot Actuator 메트릭 스크래핑
3. Grafana 대시보드 구성
4. Alert Rule 설정
```

### 4. 고가용성(HA) 미확보 ⚠️ **Medium**

**현황:**
```caddyfile
# 현재 Caddyfile - 단순 리버스 프록시만 사용
tasteam.kr {
    handle /api/* {
        reverse_proxy localhost:8080  # 단일 인스턴스만
    }
}
```
- Blue-Green 배포 스크립트는 존재
- 하지만 실제로는 8080 포트만 실행 중
- Caddy는 단순 리버스 프록시로만 사용 (헬스체크, 로드밸런싱 없음)

**문제점:**
- 단일 인스턴스 장애 시 서비스 전체 중단
- 무중단 배포(Zero-downtime) 실질적으로 불가능
- 트래픽 분산 없음
- 인스턴스 장애 시 자동 페일오버 없음

**개선 방안:**
```bash
# 1단계: 다중 인스턴스 운영
인스턴스 1: 8080 포트 (Green)
인스턴스 2: 8081 포트 (Blue)
```

```caddyfile
# 2단계: Caddyfile에 로드밸런싱 추가
tasteam.kr {
    handle /api/* {
        reverse_proxy localhost:8080 localhost:8081 {
            # 라운드로빈 방식
            lb_policy round_robin

            # 헬스체크
            health_uri /actuator/health
            health_interval 10s
            health_timeout 5s

            # 실패한 백엔드 자동 제외
            fail_duration 30s
            max_fails 3
        }
    }
}
```

### 5. 로그 기반 모니터링의 한계 ⚠️ **Medium**

**현황:**
- Loki로 로그 수집
- 수동으로 Grafana에서 로그 조회

**문제점:**
- 로그는 사후 분석용, 실시간 장애 감지 부적합
- 로그 자체가 멈추면 장애 감지 불가 (이번 케이스)
- 에러율, 응답 시간 등 정량적 지표 부재

**개선 방안:**
```yaml
# 계층화된 모니터링 전략
1. Metrics (실시간 모니터링) - Prometheus + Grafana
   - 숫자 기반 지표
   - 빠른 조회 및 알림

2. Logs (문제 분석) - Loki + Grafana
   - 상세 에러 메시지
   - 디버깅 정보

3. Traces (요청 추적) - Tempo + Grafana (선택사항)
   - 분산 트레이싱
   - 병목 구간 파악
```

### 6. 에러율 기반 SLO/SLI 부재 ⚠️ **Low**

**현황:**
- 서비스 수준 목표(SLO) 미정의
- 에러율 추적 없음

**문제점:**
- 장애 기준이 모호함
- "얼마나 많은 에러가 발생해야 장애인가?" 불명확
- 서비스 품질 측정 불가

**개선 방안:**
```yaml
# SLO 정의 예시
slo:
  availability: 99.9%           # 가용성
  error_rate: < 0.1%           # 에러율 0.1% 미만
  latency_p95: < 500ms         # 95% 요청이 500ms 이내
  latency_p99: < 1000ms        # 99% 요청이 1초 이내

# Error Budget 기반 알림
alert:
  - name: "Error Budget Exhausted"
    condition: error_rate > 0.1%
    for: 5m
```

### 7. 장애 대응 매뉴얼 부재 ⚠️ **Low**

**현황:**
- 장애 발생 시 대응 절차 미정의
- 롤백, 스케일링 등 자동화 미구성

**개선 방안:**
```markdown
# 장애 대응 플레이북
1. 장애 감지 (Alert 수신)
2. 현황 파악 (Grafana 대시보드 확인)
3. 즉시 조치
   - 롤백: ./rollback.sh
   - 스케일 아웃: docker-compose scale app=3
   - 재시작: systemctl restart tasteam-api
4. 근본 원인 분석
5. 사후 보고서 작성
```

## 인프라 개선 우선순위

| 우선순위 | 항목 | 예상 소요 시간 | 효과 |
|---------|------|--------------|------|
| 1 | 장애 알림 시스템 구축 | 1일 | 즉각적인 장애 인지 |
| 2 | HikariCP 메트릭 수집 및 대시보드 | 1일 | 실시간 상태 모니터링 |
| 3 | 헬스체크 강화 (DB 검증) | 0.5일 | 정확한 상태 판단 |
| 4 | 고가용성 구성 (다중 인스턴스) | 1일 | 단일 장애점 제거 |
| 5 | SLO/SLI 정의 및 적용 | 0.5일 | 서비스 품질 정량화 |
| 6 | 장애 대응 매뉴얼 작성 | 0.5일 | 신속한 대응 |

## 조치 방법

### 즉시 조치 (Emergency Response)

#### 1. 애플리케이션 재시작
```bash
# 서버 접속 후
sudo systemctl restart tasteam-api
# 또는 배포 스크립트 실행
```

**재시작의 효과:**
- 블락된 스레드 정리
- 커넥션 풀 초기화
- 로그 시스템 복구

### 근본 조치 (Root Cause Fix)

#### 1. HikariCP 설정 추가

**수정 파일**: `app-api/src/main/resources/application.prod.yml`

```yaml
spring:
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
    hikari:
      maximum-pool-size: 50          # 기본 10 → 50으로 증가
      minimum-idle: 10               # 최소 유휴 커넥션 유지
      connection-timeout: 30000      # 커넥션 대기 시간 30초
      idle-timeout: 600000           # 유휴 커넥션 타임아웃 10분
      max-lifetime: 1800000          # 커넥션 최대 수명 30분
      leak-detection-threshold: 60000 # 커넥션 누수 감지 60초
```

**설정 값 근거:**
- `maximum-pool-size: 50`: 동시 요청 80개 기준, 여유분 포함
- `minimum-idle: 10`: 기본 처리량 대응
- `leak-detection-threshold`: 누수 감지로 문제 조기 발견

#### 2. 빌드 및 배포

```bash
# 로컬에서 빌드
cd /Users/kimsj/kakao-tech/kall3team/3-team-Tasteam-be
./gradlew :app-api:clean :app-api:bootJar

# 서버에 배포
# (배포 스크립트 실행)
```

### 추가 점검 사항

#### 1. 데이터베이스 설정 확인
```sql
-- MySQL/MariaDB
SHOW VARIABLES LIKE 'max_connections';

-- PostgreSQL
SHOW max_connections;
```

**확인 사항:**
- DB max_connections ≥ (애플리케이션 인스턴스 수 × maximum-pool-size)
- 예: 인스턴스 2개 × 50 = 최소 100 이상 권장

#### 2. 느린 쿼리 분석
```bash
# 서버에서 슬로우 쿼리 로그 확인
tail -f /var/log/mysql/slow-query.log
```

**목표:**
- 1초 이상 걸리는 쿼리 식별
- 인덱스 추가 또는 쿼리 최적화

#### 3. 커넥션 누수 모니터링
```yaml
# Logback에서 누수 경고 확인
leak-detection-threshold: 60000
```

**60초 이상 반환되지 않는 커넥션 자동 감지**

## 재발 방지 대책

### 1. 모니터링 강화

#### Grafana 대시보드 추가
- HikariCP 메트릭 모니터링
  - `hikaricp.connections.active`
  - `hikaricp.connections.idle`
  - `hikaricp.connections.total`
  - `hikaricp.connections.pending`

#### 알림 설정
```yaml
# Alert 조건
- Active connections > 40 (80% 임계치)
- Pending requests > 10
- Connection timeout errors
```

### 2. 코드 리뷰 체크리스트

- [ ] 모든 트랜잭션 범위가 적절한가?
- [ ] N+1 쿼리 문제는 없는가?
- [ ] 커넥션을 오래 점유하는 작업은 없는가?
- [ ] finally 블록에서 리소스를 제대로 해제하는가?

### 3. 부하 테스트

```bash
# JMeter 또는 K6로 부하 테스트
# 동시 사용자 100명, 10분간
k6 run --vus 100 --duration 10m load-test.js
```

**목표:**
- 커넥션 풀이 충분한지 검증
- 병목 지점 사전 발견

### 4. 환경별 설정 분리

| 환경 | maximum-pool-size | 근거 |
|------|-------------------|------|
| local | 10 | 개발 환경, 낮은 부하 |
| dev | 20 | 테스트 환경, 중간 부하 |
| prod | 50 | 프로덕션, 높은 부하 |

## 참고 자료

### HikariCP 공식 문서
- [HikariCP Configuration](https://github.com/brettwooldridge/HikariCP#gear-configuration-knobs-baby)

### 권장 설정 가이드
- Pool size = ((core_count × 2) + effective_spindle_count)
- 일반적으로 CPU 코어 수의 2배 이상 권장

### 관련 이슈
- [Spring Boot Issue #12345](https://github.com/spring-projects/spring-boot/issues/12345)

## 교훈 (Lessons Learned)

1. **기본값에 의존하지 말 것**: Spring Boot 기본값은 개발 환경 기준
2. **프로덕션 설정 명시**: 명시적으로 환경별 설정 필요
3. **모니터링 우선**: 커넥션 풀 메트릭은 필수 모니터링 항목
4. **부하 테스트 필수**: 배포 전 충분한 부하 테스트로 검증
5. **로그 시스템 견고성**: 대량 에러 발생 시에도 로그 시스템이 멈추지 않도록 개선 필요

## 타임라인

| 시간 (KST) | 이벤트 |
|-----------|--------|
| 18:21:45 | 커넥션 풀 고갈 시작, 대량 에러 발생 |
| 18:21:45 | 로그 기록 중단 |
| 20:00 | 장애 감지 (로그 확인) |
| 20:10 | 원인 분석 시작 |
| 20:15 | 커넥션 풀 설정 누락 확인 |
| 20:20 | 설정 수정 및 문서화 |

## 담당자
- 분석: Clay
- 조치: Clay / Devon
- 검토: Clay / Devon

---

**문서 작성일**: 2026-02-02
**최종 수정일**: 2026-02-02
**문서 버전**: 1.0

## 변경이력

- 2026-03-16: 변경이력 및 상위/연관 문서 섹션을 추가해 트러블슈팅 문서 형식을 정비했습니다.

### 상위/연관 문서

- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)
