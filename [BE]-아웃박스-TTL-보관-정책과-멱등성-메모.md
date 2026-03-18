| 항목 | 내용 |
|---|---|
| 문서 제목 | 아웃박스 TTL · 보관 정책 · 멱등성 메모 |
| 문서 목적 | 비동기 outbox, 로그성 테이블, 사용자 행동 이벤트 저장 경로에서 retention, Redis 사용 범위, 멱등성 기준을 짧게 정리한다. |
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.03.10 |
| 최종 수정일 | 2026.03.10 |
| 문서 버전 | v1.0 |

<br />

# 아웃박스 TTL · 보관 정책 · 멱등성 메모

## 용어

- TTL은 "보관 기간"이다.
- PostgreSQL 기본 기능에 Redis식 row TTL은 없다.
- `expires_at` 컬럼만 있다고 자동 삭제되지는 않는다.

## PostgreSQL 기준

PostgreSQL은 row TTL을 자동으로 처리하지 않는다.

- 자동 만료 삭제: 기본 제공 없음
- `autovacuum`: 삭제 이후 dead tuple 정리
- retention 구현: 배치 `DELETE`, 파티션 `DROP` 또는 `DETACH`, 스케줄러

정리:

- 먼저 애플리케이션이나 배치가 지운다.
- 그 다음 `autovacuum`이 청소한다.

## Outbox 원본 저장소

트랜잭셔널 outbox의 원본 저장소는 보통 RDB다.

- 비즈니스 row insert/update
- outbox row insert
- 같은 DB 트랜잭션에서 commit

이 조합이 있어야 "비즈니스 데이터는 반영됐는데 이벤트 row가 없다"는 구간을 줄일 수 있다.

## Redis 역할

Redis는 보조 계층으로는 유용하지만, outbox 원본 저장소로는 보통 맞지 않는다.

- 적합: fan-out, short dedupe, cache, rate limit, ephemeral queue
- 부적합: 비즈니스 write와 원자적으로 묶여야 하는 outbox 원본

이유:

- DB commit
- Redis publish

이 둘은 일반적으로 하나의 트랜잭션으로 묶이지 않는다.

## 권장 경로

1. 비즈니스 트랜잭션 안에서 outbox row 저장
2. publisher가 outbox를 읽어 MQ 또는 downstream으로 발행
3. 성공 시 상태 갱신
4. 보관 기간 경과 후 정리

## 사용자 행동 이벤트

사용자 행동 이벤트는 유실 방지보다도 `at-least-once + 멱등 처리`를 전제로 보는 편이 현실적이다.

- producer: 고유 `event_id`
- consumer: `event_id` 기준 멱등 처리
- ack 또는 offset commit: DB 반영 이후
- retry, replay, DLQ 경로 확보

즉 "중복은 들어올 수 있다"를 받아들이고, "최종 상태는 한 번만 반영"되게 만든다.

## 멱등성 최소 계약

- event마다 불변 `event_id`
- consumer group 단위 dedupe 키
- `UNIQUE(consumer_group, event_id)` 또는 동등 계약
- 재처리 시 동일 `event_id` 유지
- side effect 실행 전 dedupe 확인

## 보관 정책 초안

| 테이블 | 성격 | 권장 보관 방향 |
|---|---|---|
| `notification_outbox` | 발행 보장 | 성공 후 7~30일 보관 뒤 정리 |
| `user_activity_source_outbox` | 원본 발행 대기 | 처리 완료 후 7~30일 보관 뒤 정리 |
| `user_activity_dispatch_outbox` | 외부 sink 전달 대기 | 처리 완료 후 7~30일 보관 뒤 정리 |
| `consumed_notification_event` | 멱등성 기록 | 중복 재수신 가능 기간만큼 보관 |
| `message_queue_trace_log` | 운영 추적 로그 | 7~30일 보관, 장기 보관 불필요 |
| `user_activity_event` | 최종 사실 저장소 | 로그성 원본이면 장기 보관 또는 별도 적재 전략 검토 |

## 정리 방식

작은 규모:

- 주기 배치 `DELETE`

큰 규모:

- 일/주 단위 파티셔닝
- 오래된 파티션 `DROP`

대용량 로그성 테이블에서는 파티셔닝이 보통 더 낫다.

- 대량 `DELETE`는 bloat를 키운다.
- vacuum 부담이 커진다.
- 파티션 drop이 운영비가 더 낮다.

## 같이 볼 문서

- [트랜잭셔널 아웃박스 원자성 개선]([BE]-트랜잭셔널-아웃박스-원자성-개선)
- [사용자 이벤트 수집 완결성 개선]([BE]-사용자-이벤트-수집-완결성-개선)
- [비동기 이벤트 드리븐 아키텍처 개선 허브]([BE]-비동기-이벤트-드리븐-아키텍처-개선-허브)
- [사용자 이벤트 수집 운영 런북]([Tech-Specs]-사용자-이벤트-수집(User-Activity)-운영-런북)
