# [Runbook] 비동기 이벤트드리븐 관측 운영 가이드

## 1. 목적/범위
- 대상: `app-api` 비동기 파이프라인 (Notification Outbox/Consumer, User Activity Source/Dispatch/Replay, MQ, Async Executor)
- 목적: 배포 직후부터 적체/실패/재시도/지연을 즉시 확인하고 경보를 일관되게 운영
- 환경 라벨 표준: `environment=prod|stg|dev`
- 라벨 정책:
  - 허용: `environment`, `instance`, `result`, `topic`, `provider`, `target`, `reason`, `executor`
  - 금지: `eventId`, `memberId`, `chatRoomId`, raw exception message

## 2. 메트릭 계약표
| 메트릭 (Prometheus) | 타입 | 라벨 | 의미 | 비고 |
|---|---|---|---|---|
| `notification_outbox_pending` | gauge | `environment`, `instance` | 알림 Outbox 대기 건수 | 즉시 적체 확인 |
| `notification_outbox_published` | gauge | `environment`, `instance` | 알림 Outbox PUBLISHED 상태 건수 | 상태 스냅샷 |
| `notification_outbox_failed` | gauge | `environment`, `instance` | 알림 Outbox 실패 상태 건수 | 0 유지 목표 |
| `notification_outbox_retrying` | gauge | `environment`, `instance` | 재시도 대기 중 건수 | 급증 시 장애 전조 |
| `notification_consumer_process_total` | counter | `environment`, `instance`, `result` | 알림 Consumer 처리 결과 건수 | `result=success|fail` |
| `notification_consumer_process_latency_seconds` | histogram | `environment`, `instance`, `result` | 알림 Consumer 처리 지연 | p95/p99 패널 사용 |
| `notification_consumer_dlq_total` | counter | `environment`, `instance`, `result` | DLQ 적재 결과 건수 | `result=success|fail` |
| `analytics_user_activity_source_outbox_pending` | gauge | `environment`, `instance` | Source Outbox 대기 건수 | |
| `analytics_user_activity_source_outbox_failed` | gauge | `environment`, `instance` | Source Outbox 실패 건수 | |
| `analytics_user_activity_dispatch_outbox_pending` | gauge | `environment`, `instance`, `target` | Dispatch Outbox 타겟별 대기 건수 | `target=posthog` |
| `analytics_user_activity_dispatch_outbox_failed` | gauge | `environment`, `instance`, `target` | Dispatch Outbox 타겟별 실패 건수 | |
| `analytics_user_activity_replay_processed_total` | counter | `environment`, `instance`, `result` | Replay 처리 건수 | `result=success|fail` |
| `analytics_user_activity_replay_batch_duration_seconds` | histogram | `environment`, `instance` | Replay 배치 소요 시간 | p95 모니터링 |
| `executor_rejected_tasks_total` | counter | `environment`, `instance`, `executor` | 비동기 실행기 reject 건수 | 0 유지 목표 |
| `executor_queue_utilization` | gauge | `environment`, `instance`, `executor` | 실행기 큐 점유율(0~1) | 0.8+ 주의 |

## 3. Prometheus scrape / recording rule 예시
### 3-1. scrape
```yaml
- job_name: spring
  metrics_path: /actuator/prometheus
  static_configs:
    - targets:
        - app-api-1:8080
        - app-api-2:8080
  relabel_configs:
    - source_labels: [__address__]
      target_label: instance
    - target_label: environment
      replacement: prod
```

### 3-2. recording rule
```yaml
groups:
  - name: tasteam_async_recording
    interval: 30s
    rules:
      - record: tasteam:notification_consumer_success_ratio_5m
        expr: |
          (sum(increase(notification_consumer_process_total{result="success"}[5m])) or vector(0))
          /
          clamp_min((sum(increase(notification_consumer_process_total[5m])) or vector(0)), 1)

      - record: tasteam:notification_consumer_dlq_5m
        expr: sum(increase(notification_consumer_dlq_total{result="success"}[5m]))

      - record: tasteam:replay_fail_rate_5m
        expr: sum(rate(analytics_user_activity_replay_processed_total{result="fail"}[5m]))
```

## 4. Grafana import / 변수 설정
### 4-1. Import 파일
- `/monitoring/async-event-monito.json`
- `/monitoring/notification-async-monito.json`
- `/monitoring/user-activity-event-monito.json`

### 4-2. 필수 변수
- `DS_PROMETHEUS`: 실제 Prometheus datasource UID
- `env`: `prod|stg|dev`
- `instance`: `label_values(up{job="spring", environment=~"$env"}, instance)`
- `target` (User Activity 보드): `label_values(analytics_user_activity_dispatch_outbox_pending{environment=~"$env"}, target)`

### 4-3. Import 후 즉시 확인 쿼리 (5~10개)
```promql
sum(notification_outbox_pending{environment="prod"})
sum(notification_outbox_failed{environment="prod"})
sum(rate(notification_consumer_process_total{environment="prod"}[5m])) by (result)
histogram_quantile(0.95, sum(rate(notification_consumer_process_latency_seconds_bucket{environment="prod"}[5m])) by (le))
sum(increase(notification_consumer_dlq_total{environment="prod", result="success"}[5m]))
sum(analytics_user_activity_source_outbox_pending{environment="prod"})
sum(analytics_user_activity_dispatch_outbox_pending{environment="prod"}) by (target)
sum(rate(analytics_user_activity_replay_processed_total{environment="prod"}[5m])) by (result)
histogram_quantile(0.95, sum(rate(analytics_user_activity_replay_batch_duration_seconds_bucket{environment="prod"}[5m])) by (le))
sum(executor_queue_utilization{environment="prod"}) by (executor)
```

## 5. Alert rule 기준값
| 룰 | Warning | Critical | 창 |
|---|---:|---:|---|
| Notification Outbox Pending | `> 500` | `> 2000` | 15m |
| Notification Outbox Failed | `> 0` | `> 20` | 5m |
| Notification Consumer Success Ratio | `< 0.98` | `< 0.95` | 5m |
| Notification DLQ 증가량 | `>= 1` | `>= 10` | 5m |
| Source Outbox Pending | `> 1000` | `> 5000` | 15m |
| Dispatch Outbox Failed | `> 0` | `> 50` | 10m |
| Replay Fail Rate | `> 0.1/s` | `> 1/s` | 5m |
| Executor Queue Utilization | `> 0.7` | `> 0.9` | 5m |
| Executor Rejected Tasks | `> 0` | `>= 5` | 5m |

## 6. 장애 진단 순서
```mermaid
flowchart LR
  A[Alert 발생] --> B[Executor 상태 확인 <br /> queue_utilization / rejected_tasks]
  B --> C[MQ 확인 <br /> mq_publish / mq_consume / consume_latency]
  C --> D[Outbox 상태 확인 <br /> pending / failed / retrying]
  D --> E[도메인 파이프라인 확인 <br /> notification_consumer / replay_processed]
  E --> F[Infra 확인 <br /> Redis / RDS / JVM thread]
  F --> G[원인 분류 및 조치 <br /> 재시도 / 스케일 / 롤백]

  classDef primary fill:#f8fafc,stroke:#334155,color:#0f172a,stroke-width:1px
  classDef accent fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a,stroke-width:1px
  class A,G accent
  class B,C,D,E,F primary
```

## 7. 검증 체크리스트
### 7-1. 배포 직후
- `/actuator/prometheus`에서 신규 메트릭 노출 확인
- Grafana 3개 대시보드 Import + 변수 바인딩 확인
- `env=prod`, `env=stg` 각각 데이터 수신 확인
- 알림 테스트(강제 실패 주입)로 경보 발생/복구 확인

### 7-2. 정기 점검
- 주 1회: Outbox failed/retrying 장기 잔존 점검
- 주 1회: Executor queue utilization 추세 점검
- 월 1회: 라벨 카디널리티 증분(`topk` by label) 점검

## 8. FAQ
### Q1. 패널이 `N/A`로 보임
- 메트릭명 오타/미배포 확인 (`notification_consumer_process_total` 등)
- `job="spring"`, `environment` 라벨 값 일치 확인
- Prometheus scrape 타겟 health 확인

### Q2. prod/stg가 같이 보임
- 패널 쿼리에 `environment=~"$env"` 강제 적용 확인
- 변수 `env` 기본값과 multi-select 설정 확인

### Q3. 카디널리티 급증
- 금지 라벨(`eventId/memberId/chatRoomId`) 유입 여부 점검
- 라벨은 whitelist 이외 사용 금지
- 필요 시 metric relabeling으로 고카디널리티 라벨 제거

### Q4. DLQ가 증가하는데 원인 모름
- `notification_consumer_process_total{result="fail"}` 추세 먼저 확인
- `notification_consumer_process_latency_seconds` p95/p99 급증 확인
- MQ consume latency / Redis / RDS 지연과 상관관계 확인
