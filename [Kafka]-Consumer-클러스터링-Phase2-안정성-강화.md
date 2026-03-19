# [Kafka] Consumer 클러스터링 Phase 2 — 안정성 강화

> 작성일: 2026-03-19
> 상태: 완료
> 선행 작업: [[Kafka] Consumer 클러스터링 Phase 1 — 클러스터링 최소 요건]([Kafka]-Consumer-클러스터링-Phase1-최소-요건)

---

## 배경 및 목적

Phase 1에서 멀티 인스턴스 배포의 최소 안전 요건을 충족했다. Phase 2는 실제 운영에서 발생하는 안정성 문제를 선제적으로 해결한다.

| 문제 | 증상 |
|---|---|
| Rebalance 이벤트 무시 | 파티션 반환/배정 시점을 알 수 없어 장애 시 원인 파악 불가 |
| OutboxScanner 중복 실행 | 여러 인스턴스가 동시에 동일 outbox 레코드 발행 |
| concurrency=1 고정 | 파티션 3개를 1개 스레드만 처리 → 처리량 한계 |
| DLQ 파티션 번호 불일치 | 파티션 3개 토픽의 메시지가 파티션 1개 DLQ에 잘못 라우팅 → 적재 실패 |

---

## 변경 요약

| # | 항목 | 파일 | 변경 내용 |
|---|---|---|---|
| P6 | ConsumerRebalanceListener 구현 | `KafkaMessageQueueConsumer.java` | Rebalance 이벤트 로깅 |
| P7 | OutboxScanner 분산 Lock | `OutboxScanLock.java` (신규), `NotificationOutboxScanner.java` | Redis SETNX 기반 인스턴스 간 실행 조율 |
| P8 | concurrency 3으로 정렬 | `KafkaMessageQueueProperties.java`, `application.yml` | 파티션 수와 concurrency 일치 |
| P10 | DLQ 파티션 0 고정 | `KafkaMessageQueueConfig.java` | DLQ 파티션 번호 초과 방지 |

> **P9 (fetch.min.bytes, fetch.max.wait.ms)**: Phase 1에서 완료됨. 이 문서에서 제외.

---

## 세부 문서 링크

- [[Troubleshooting] P6 — ConsumerRebalanceListener 미구현]([Troubleshooting]-P6-Kafka-ConsumerRebalanceListener-미구현)
- [[Troubleshooting] P7 — OutboxScanner 멀티 인스턴스 중복 발행]([Troubleshooting]-P7-OutboxScanner-멀티인스턴스-중복발행)
- [[Troubleshooting] P8 — 토픽 파티션 수와 concurrency 불일치]([Troubleshooting]-P8-토픽-파티션-concurrency-불일치)
- [[Troubleshooting] P10 — DLQ 파티션 범위 초과]([Troubleshooting]-P10-DLQ-파티션-범위-초과)

---

## 변경된 파일

```
app-api/src/main/java/com/tasteam/
├── domain/notification/outbox/
│   ├── OutboxScanLock.java               (P7 신규)
│   └── NotificationOutboxScanner.java    (P7)
└── infra/messagequeue/
    ├── KafkaMessageQueueConsumer.java     (P6)
    └── KafkaMessageQueueConfig.java       (P10)

app-api/src/main/resources/
└── application.yml                        (P8)
```

---

## 검증 체크리스트

- [ ] P6: 2개 인스턴스 기동 후 1개 종료 → `파티션 반환 시작`, `파티션 배정 완료` 로그 확인
- [ ] P7: 2개 인스턴스 동시 실행 시 1개만 "아웃박스 스캐너 실행", 나머지는 "건너뜁니다" 로그 확인
- [ ] P8: `KAFKA_CONSUMER_CONCURRENCY=3` 설정 + 파티션 3개 토픽 → Consumer Group describe에서 3개 파티션이 3개 Consumer에 배정 확인
- [ ] P10: 3번 실패 메시지 발생 → DLQ 파티션 0에 정상 적재 확인

---

## 다음 단계

Phase 3 — 운영 성숙도 (Nice-to-Have):
- Consumer Lag 임계치 기반 알림
- `consumed_notification_event` 정리 스케줄러
- DLQ 재처리 API
- ExponentialBackOff 도입
