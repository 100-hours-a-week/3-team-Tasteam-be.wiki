# [Kafka] Consumer 클러스터링 Phase 1 — 클러스터링 최소 요건

> 작성일: 2026-03-19
> 상태: 완료
> 관련 이슈: Kafka 멀티 인스턴스 배포 대비

---

## 배경 및 목적

Spring Kafka를 알림(Notification) 파이프라인에 도입하는 과정에서, Consumer 레벨에서 클러스터링 대비가 전혀 되어 있지 않은 상태가 확인됐다.
단일 인스턴스 기준으로 작성된 설정 그대로 멀티 인스턴스 배포 시 아래 문제가 발생할 수 있다.

| 문제 | 증상 |
|---|---|
| Kafka 모드에서 Consumer가 구독 등록을 안 함 | 알림 메시지 수신 안 됨 |
| `transactionIdPrefix` 고정 | 두 인스턴스가 동일 `transactional.id` → Zombie Fence |
| Partition Assignment Strategy 기본값 | Rebalance 시 전체 처리 중단 (Stop-the-World) |
| `max.poll.records=500` | FCM/SES 처리 시간 초과 → 불필요한 Rebalance |
| Session/Heartbeat/MaxPollInterval 미설정 | 브로커 기본값 의존, 장애 감지 불안정 |

Phase 1은 이 5가지를 수정하여 **멀티 인스턴스 배포의 최소 안전 요건**을 충족하는 것이 목표다.

---

## 변경 요약

| # | 항목 | 파일 | 변경 내용 |
|---|---|---|---|
| P1 | Kafka Consumer 조건 활성화 | `NotificationMessageQueueConsumer.java` | `redis-stream` 조건 제거 |
| P2 | transactionIdPrefix 인스턴스별 구분 | `KafkaMessageQueueConfig.java` | hostname 기반 suffix 추가 |
| P3 | CooperativeStickyAssignor 설정 | `KafkaMessageQueueConfig.java`, `KafkaMessageQueueProperties.java` | Incremental Rebalance 활성화 |
| P4 | max.poll.records 축소 | `KafkaMessageQueueProperties.java`, `application.yml` | 500 → 50 |
| P5 | Session/Heartbeat/MaxPollInterval 명시 | `KafkaMessageQueueConfig.java`, `KafkaMessageQueueProperties.java`, `application.yml` | 누락된 3개 파라미터 추가 |

---

## 세부 문서 링크

- [[Troubleshooting] P1 — Kafka Consumer redis-stream 조건 고정 문제]([Troubleshooting]-P1-Kafka-Consumer-Kafka-조건-누락)
- [[Troubleshooting] P2 — transactionIdPrefix 멀티 인스턴스 Zombie Fence 위험]([Troubleshooting]-P2-Kafka-transactionIdPrefix-멀티인스턴스-충돌)
- [[Troubleshooting] P3 — CooperativeStickyAssignor 미설정으로 인한 Stop-the-World Rebalance]([Troubleshooting]-P3-Kafka-CooperativeStickyAssignor-미설정)
- [[Troubleshooting] P4 — max.poll.records 과다 설정으로 인한 처리 시간 초과]([Troubleshooting]-P4-Kafka-max-poll-records-과다-설정)
- [[Troubleshooting] P5 — Session/Heartbeat/MaxPollInterval 미설정]([Troubleshooting]-P5-Kafka-Session-Heartbeat-MaxPollInterval-미설정)

---

## 변경된 파일

```
app-api/src/main/java/com/tasteam/
├── domain/notification/consumer/
│   └── NotificationMessageQueueConsumer.java   (P1)
└── infra/messagequeue/
    ├── KafkaMessageQueueConfig.java             (P2, P3, P4, P5)
    └── KafkaMessageQueueProperties.java         (P3, P4, P5)

app-api/src/main/resources/
└── application.yml                              (P4, P5)
```

---

## 검증 체크리스트

- [ ] `MQ_PROVIDER=kafka` 설정 후 앱 기동 시 `알림 메시지큐 구독 등록 완료` 로그 확인
- [ ] 2개 인스턴스 기동 시 `transactionIdPrefix`가 서로 다른지 로그 확인
- [ ] Consumer Factory 로그에서 `partition.assignment.strategy=CooperativeStickyAssignor` 확인
- [ ] `max.poll.records` 설정값이 50으로 적용되는지 확인
- [ ] Consumer Factory 로그에서 `session.timeout.ms=30000` 확인
- [ ] Consumer Group describe로 파티션 배정 정상 확인:
  ```bash
  kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
    --describe --group cg.notification.processor.v1
  ```

---

## 다음 단계

Phase 2 — 안정성 강화 (Should-Have): → [[Kafka] Consumer 클러스터링 Phase 2 — 안정성 강화]([Kafka]-Consumer-클러스터링-Phase2-안정성-강화)

- P6: ConsumerRebalanceListener 구현
- P7: NotificationOutboxScanner Redis 분산 Lock
- P8: 토픽 파티션 수 3 설정 + concurrency 정렬
- ~~P9: fetch.min.bytes, fetch.max.wait.ms 추가~~ (Phase 1에서 완료)
- P10: DLQ 파티션 범위 안전 처리
