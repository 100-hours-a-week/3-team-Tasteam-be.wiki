# Redis Stream → Kafka 전환 시점 보고서

> **문서 유형:** 시나리오 설계 / 기술 전환 판단 근거
> **대상 독자:** 백엔드 팀, 인프라 담당자
> **최초 작성일:** 2026-02-26
> **현재 상태:** Phase 2 완료 (2026-03-13) — 알림/그룹 도메인 Kafka EOS 전환 완료

---

## 목차

1. [배경 및 목적](#1-배경-및-목적)
2. [현재 Redis Streams 구조 요약](#2-현재-redis-streams-구조-요약)
3. [부하 시나리오 설계](#3-부하-시나리오-설계)
   - [3-1. 시나리오 1: 사용자 활동 이벤트 급증 (Analytics)](#3-1-시나리오-1-사용자-활동-이벤트-급증-analytics)
   - [3-2. 시나리오 2: 채팅 동시 접속 폭증 (Chat)](#3-2-시나리오-2-채팅-동시-접속-폭증-chat)
   - [3-3. 시나리오 3: 알림 팬아웃 + 배치 AI 잡 동시 폭발](#3-3-시나리오-3-알림-팬아웃--배치-ai-잡-동시-폭발)
   - [3-4. 시나리오 4: 추천 피처 파이프라인 + Analytics 이벤트 동시 처리](#3-4-시나리오-4-추천-피처-파이프라인--analytics-이벤트-동시-처리)
4. [Redis Streams 한계 분석](#4-redis-streams-한계-분석)
   - [4-1. 메시지 보존/재처리 한계](#4-1-메시지-보존재처리-한계)
   - [4-2. 파티션/확장성 한계](#4-2-파티션확장성-한계)
   - [4-3. 운영 복잡도](#4-3-운영-복잡도)
   - [4-4. 데이터 독립성 부재](#4-4-데이터-독립성-부재-캐시와-스트림-공존-리스크)
5. [Kafka 전환 근거](#5-kafka-전환-근거)
6. [전환 시점 판단 기준](#6-전환-시점-판단-기준)
7. [전환 전략 (단계별)](#7-전환-전략-단계별)

---

## 1. 배경 및 목적

Tasteam BE는 현재 Redis Streams 기반 MQ 추상화 계층을 사용한다. 이 계층은 4개 도메인 영역에서 이벤트를 처리하며, 추상화 인터페이스를 통해 브로커 교체 가능성을 열어두고 있다.

| 영역 | Topic / Stream | 현재 구현 방식 |
|------|---------------|---------------|
| 사용자 활동 (Analytics) | `domain.user.activity` | 추상 MQ (Redis Stream) |
| 그룹 알림 | `domain.group.member-joined` | 추상 MQ (Redis Stream) |
| 채팅 | `chat:room:{roomId}` | Redis Stream 직접 사용 |
| 배치/AI 분석 | Review/Vector/Comparison Job | 추상 MQ (Redis Stream) |

**이 문서의 목적:**

서비스가 DAU 10k~50k 규모로 성장할 때 Redis Streams의 구조적 한계가 어느 임계점에서 발현되는지를 시나리오 기반으로 검증하고, Kafka 전환의 필요성과 시점 판단 기준을 정량·정성적으로 정의한다.

---

## 2. 현재 Redis Streams 구조 요약

### 핵심 파라미터

| 설정 | 값 |
|------|-----|
| Stream max-length (Analytics, 알림, 배치) | 1,000 (approximate trimming) |
| Stream max-length (Chat) | 1,000 per room |
| Chat 배치 크기 | 10 |
| Chat 폴링 주기 | 30초 |
| Chat 최대 재시도 | 3회 |
| MQ consumer poll timeout | 3,000ms |
| MQ max-retries | 3 |
| 추천 피처 배치 | 일일 새벽 3시 |
| 추천 캐시 TTL | 24시간 |

### 추상화 계층 구조

```
[Domain Event Publisher]
        │
        ▼
[MQ Publisher Interface]
        │
        ▼
[Redis Stream Producer]  ──→  [Redis: domain.{topic}]
                                        │
                                        ▼
                              [Redis Stream Consumer]
                                        │
                                        ▼
                              [Domain Event Handler]
```

채팅 도메인은 이 추상 계층을 우회하고 Redis Stream에 직접 의존한다:

```
[ChatMessageService]
        │
        ▼
[ChatStreamPublisher] ──→ [Redis: chat:room:{roomId}]
                                   │
                                   ▼
                         [ChatStreamSubscriber]
                         (XAUTOCLAIM, 30s polling)
                                   │
                                   ▼
                         [STOMP Broker → WebSocket]
```

### 아웃박스 패턴

Analytics, 알림 도메인은 트랜잭션 아웃박스 패턴을 사용하여 DB 커밋과 이벤트 발행 일관성을 보장한다. 아웃박스 replay 스케줄러는 1분(PT1M) 주기로 실행된다.

---

## 3. 부하 시나리오 설계

> **규모 기준:** DAU 10k~50k (중규모 성장 목표치)

---

### 3-1. 시나리오 1: 사용자 활동 이벤트 급증 (Analytics)

#### 전제 조건

- Analytics 수집 API 허용치: 120 req/min/사용자
- `domain.user.activity` stream max-length = 1,000
- Consumer 처리 시 DB INSERT + outbox 상태 업데이트 포함
- Outbox replay 스케줄러 주기: PT1M

#### 부하 설계

| 변수 | 값 |
|------|----|
| DAU | 50,000 |
| 피크 시간대 | 런치타임 12:00, 18:00 |
| 피크 동시 접속 비율 | 50% (25,000명 동시) |
| 사용자당 UI 이벤트 | 평균 6건/분 |
| 총 이벤트 처리량 | **150,000 msg/min = 2,500 msg/sec** |

#### 문제 발생 메커니즘

```
이벤트 발생: 2,500 msg/sec
         │
         ▼
Redis Stream 쓰기 (XADD MAXLEN ~ 1,000)
         │
         ▼
스트림 포화: max-length=1,000 → 0.4초 분량만 보존
         │
         ▼
Consumer 처리 지연 (DB INSERT + outbox 업데이트)
         │
         ▼
XDEL에 의한 미처리 메시지 강제 삭제 (approximate trim)
         │
         ▼
이벤트 유실 발생 → Outbox replay(1분 주기)로 실시간 복구 불가
```

**임계 계산:**
- max-length=1,000 ÷ 2,500 msg/sec = **0.4초** → 0.4초 이상 처리가 지연되면 유실 시작
- Consumer 처리 1건당 DB I/O 포함 시 평균 latency ≈ 10~30ms → 처리 용량 ~33~100 msg/sec
- **처리 용량 대비 유입량: 25~75배 초과**

#### 검증 지점

```bash
# Stream 포화 여부
XLEN domain.user.activity

# 미처리 적체
XPENDING domain.user.activity {consumer-group} - + 100

# MQ 처리 실패 비율 (DB 쿼리)
SELECT stage, COUNT(*) FROM message_queue_trace_log
WHERE stage = 'CONSUME_FAIL'
GROUP BY created_at::date;

# Outbox 실패 누적
SELECT status, COUNT(*) FROM user_activity_source_outbox
WHERE status = 'FAILED'
ORDER BY created_at DESC;
```

---

### 3-2. 시나리오 2: 채팅 동시 접속 폭증 (Chat)

#### 전제 조건

- 채팅은 추상 MQ 계층 우회, Redis Stream 직접 사용
- Stream key: `chat:room:{roomId}`, max-length = 1,000
- `ChatStreamSubscriber`: XAUTOCLAIM, 30초 폴링, max-retry=3
- Dead Letter Stream으로 실패 메시지 이관

#### 부하 설계

| 변수 | 값 |
|------|----|
| DAU | 50,000 |
| 활성 채팅방 수 | 500개 동시 |
| 방당 평균 인원 | 10명 |
| 방당 메시지 발생 | 5 msg/sec/room |
| 총 메시지 처리량 | **2,500 msg/sec** |

#### 문제 발생 메커니즘 — 메모리

```
500개 채팅방 × Consumer Group 각 1개
         │
         ▼
PEL(Pending Entry List) 관리:
  각 room: max-length=1,000 × ~150 bytes/entry
  500 rooms × 1,000 PEL entries × 150B ≈ 75MB+ (PEL 전용)
         │
         ▼
전체 Redis 메모리 = 캐시 + 세션 + 500 streams + 500 PEL
→ 메모리 사용량 급격히 상승
```

#### 문제 발생 메커니즘 — RDB snapshot 경합

```
bgsave 트리거 (주기적 RDB snapshot)
         │
         ▼
fork() 시스템 콜 → Copy-on-Write 발생
         │
         ▼
500개 stream 데이터 복사 → fork latency 수백ms
         │
         ▼
Redis 명령 처리 지연 → WebSocket 메시지 배달 레이턴시 스파이크
         │
         ▼
XAUTOCLAIM 재처리 집중 (30초 경계) → 일시적 ops/sec 급등
```

#### Dead Letter 관리 부재

```
max-retry=3 초과 메시지 → DLQ stream 이관
         │
         ▼
DLQ stream 모니터링/처리 로직 미비
         │
         ▼
DLQ 무한 적체 → 메모리 점진적 증가
```

#### 검증 지점

```bash
# Redis 메모리 현황
redis-cli INFO memory | grep -E 'used_memory:|used_memory_rss:'

# 채팅방별 PEL 적체 (전체 500개 순회)
for room_id in $(seq 1 500); do
  XPENDING chat:room:$room_id chat-consumer-group - + 10
done

# DLQ stream 길이 증가 속도 (5분 간격 측정)
XLEN chat:room:dead-letter

# WebSocket 메시지 레이턴시
# STOMP /topic/chat-rooms/{id} 구독 기준 publish→receive 시간 측정
```

---

### 3-3. 시나리오 3: 알림 팬아웃 + 배치 AI 잡 동시 폭발

#### 전제 조건

- 그룹 가입 이벤트 → `domain.group.member-joined` stream
- 단일 Consumer Group, 파티션 없음
- AI 배치 잡: ReviewAnalysisJob, VectorUploadJob, RestaurantComparisonJob
- Redis는 캐시(recommendation TTL 5분) + 세션 + Stream 역할 겸임

#### 부하 설계

| 변수 | 값 |
|------|----|
| 동시 그룹 가입 이벤트 | 100건/burst |
| 평균 그룹 규모 | 200명 |
| 알림 fanout | **20,000건/burst** |
| ReviewAnalysisJob 동시 | 50개 |
| VectorUploadJob 동시 | 20개 |
| RestaurantComparisonJob 동시 | 10개 |

#### 문제 발생 메커니즘 — 단일 스레드 Redis 경합

```
알림 팬아웃 20,000건 → MQ PUBLISH 집중
+
AI 배치 잡 80개 → MQ PUBLISH 동시 발생
         │
         ▼
Redis 단일 스레드 처리:
  이론 한계 ~100k ops/sec
  복합 부하 → 실효 처리량 급감
         │
         ▼
CPU: bgsave + AOF rewrite + 명령 처리 경합
         │
         ▼
domain.group.member-joined stream → 수평 확장 불가
  (파티션 개념 없음, Consumer 추가 시 메시지 분산 불가)
         │
         ▼
MQ PUBLISH 성공률 저하 → outbox FAILED 적체
```

#### 문제 발생 메커니즘 — 추천 캐시 충돌

```
알림 처리 + AI 잡 → Redis 메모리 압박
         │
         ▼
recommendation cache TTL 5분 → 동시에 다수 캐시 미스
         │
         ▼
캐시 재적재 요청 급증 → Redis 추가 부하
         │
         ▼
메모리 한계 시 maxmemory-policy 발동:
  allkeys-lru → Stream 데이터 포함 임의 삭제
  noeviction  → 쓰기 거부 (PUBLISH 실패)
```

#### 검증 지점

```bash
# Redis ops/sec 한계 측정
redis-cli INFO stats | grep instantaneous_ops_per_sec

# bgsave 소요 시간
redis-cli INFO persistence | grep rdb_last_bgsave_time_sec

# MQ 발행 성공률
SELECT stage, COUNT(*) FROM message_queue_trace_log
WHERE stage = 'PUBLISH'
  AND created_at > NOW() - INTERVAL '10 minutes'
GROUP BY status;

# FCM 전송 end-to-end 지연 (알림 생성 → FCM 발송 timestamp 차이)
SELECT AVG(EXTRACT(EPOCH FROM (sent_at - created_at)))
FROM notification
WHERE created_at > NOW() - INTERVAL '1 hour';
```

---

### 3-4. 시나리오 4: 추천 피처 파이프라인 + Analytics 이벤트 동시 처리

#### 전제 조건

- 일일 배치: 새벽 3시 피처 파이프라인 실행
- 야간 활성 사용자: DAU 50k의 5~10% = 2,500~5,000명
- 추천 캐시 TTL: 24시간
- Redis: 캐시 + 세션 + Stream 겸용

#### 부하 설계

| 변수 | 값 |
|------|----|
| 야간 활성 사용자 | 2,500~5,000명 |
| Analytics 이벤트 | 250~500 msg/sec (야간 지속) |
| UserFeature 집계 쿼리 | `user_activity_event` 전체 스캔 |
| Recommendation Cache 재적재 | 전체 사용자 UserFeature 갱신 시 |

#### 최악의 시나리오 — 3중 충돌

```
[새벽 3시]
  ├─ Analytics 이벤트: 250~500 msg/sec 지속 유입
  ├─ UserFeature 집계 쿼리: DB + Redis 동시 부하
  └─ Recommendation Cache: 24시간 TTL 만료 + 재적재

         │
         ▼
Redis 메모리 압박 → maxmemory 도달
         │
         ├─ allkeys-lru 정책: Stream 데이터 임의 삭제
         │   → Analytics 이벤트 유실
         │   → 추천 캐시 삭제 (히트율 0%)
         │
         └─ noeviction 정책: 쓰기 거부
             → XADD 실패 → 이벤트 유실
             → 세션 저장 실패 → 인증 오류

         │
         ▼
동시 발생: Stream 이벤트 유실 + 추천 캐시 삭제 + 인증 세션 만료
→ 서비스 전체 가용성 저하
```

#### Redis OOM 발생 시 영향 범위

| 컴포넌트 | maxmemory allkeys-lru | maxmemory noeviction |
|----------|----------------------|---------------------|
| Analytics Stream | 삭제 가능 (유실) | XADD 거부 (유실) |
| 추천 캐시 | 삭제 가능 (성능 저하) | SET 거부 (성능 저하) |
| 사용자 세션 | 삭제 가능 (인증 실패) | SET 거부 (인증 실패) |
| Chat Stream | 삭제 가능 (메시지 유실) | XADD 거부 (메시지 유실) |

#### 검증 지점

```bash
# Redis 메모리 + eviction 통계
redis-cli INFO memory | grep -E 'used_memory_human|maxmemory_human'
redis-cli INFO stats | grep evicted_keys

# UserFeature 집계 쿼리 실행 시간 (slow query log)
# pg_stat_statements 기준
SELECT query, mean_exec_time, calls
FROM pg_stat_statements
WHERE query LIKE '%user_activity_event%'
ORDER BY mean_exec_time DESC;

# Outbox replay 지연 측정
SELECT MAX(EXTRACT(EPOCH FROM (NOW() - created_at)))
FROM user_activity_source_outbox
WHERE status = 'PENDING';
```

---

## 4. Redis Streams 한계 분석

### 4-1. 메시지 보존/재처리 한계

**문제:**
Redis Stream의 `MAXLEN ~ 1,000` 설정은 approximate trimming으로 동작한다. 처리 지연이 발생하면 아직 consume되지 않은 메시지가 trim되어 영구 유실된다.

**구체적 한계:**

| 항목 | Redis Streams | Kafka |
|------|--------------|-------|
| 메시지 보존 방식 | 메모리 기반, max-length 초과 시 삭제 | 디스크 기반, retention 기간 보장 (기본 7일) |
| 재처리(replay) | trim 이후 불가 | consumer group offset reset으로 언제든 재처리 가능 |
| 처리량 초과 시 | 유실 (approximate trim) | 지연 (disk I/O 허용 범위 내) |
| 재해 복구 | AOF/RDB 복구 (partial) | 복제 + offset 기반 정확한 복구 |

**Tasteam 구체 영향:**
시나리오 1 기준, max-length=1,000에서 2,500 msg/sec 유입 시 **0.4초** 이상 처리 지연 발생 즉시 유실 시작. Analytics 이벤트는 ML 모델 학습 데이터 파이프라인의 input이므로, 유실은 추천 품질 저하로 직결된다.

---

### 4-2. 파티션/확장성 한계

**문제:**
Redis Stream은 단일 key 기반으로, Kafka의 partition 개념이 없다. Consumer 수를 늘려도 동일 stream에서 메시지를 경쟁적으로 fetch할 뿐, 처리량의 선형 확장이 보장되지 않는다.

**비교:**

```
Kafka:
  topic (3 partitions)
    partition-0 → consumer-0
    partition-1 → consumer-1
    partition-2 → consumer-2
  → 처리량 = 파티션 수 × 컨슈머당 처리량 (선형 확장)

Redis Stream:
  stream (1 key)
    consumer-0 ┐
    consumer-1 ├─→ 같은 stream에서 경쟁적 fetch
    consumer-2 ┘
  → 처리량 확장 = Redis 단일 스레드 한계에 귀속
```

**Tasteam 구체 영향:**
`domain.group.member-joined`는 단일 Consumer Group으로 처리 중이다. 알림 팬아웃 폭발 시 Consumer Pod를 수평 확장해도 Redis 단일 스레드와 stream 단일 key 구조로 인해 효과가 제한된다.

---

### 4-3. 운영 복잡도

**PEL(Pending Entry List) 누적:**

Consumer가 XACK를 보내지 못한 메시지는 PEL에 쌓인다. PEL은 메모리를 점유하며, 처리 지연 시 선형으로 증가한다.

```
PEL 메모리 추정 (시나리오 2):
  500 채팅방 × 1,000 PEL entries × ~150 bytes = 75MB+
```

**XAUTOCLAIM 운영 부담:**
idle 메시지 재처리를 위해 XAUTOCLAIM을 주기적으로 실행해야 하며, 이 자체가 Redis CPU 부하를 유발한다.

**Dead Letter 관리:**
max-retry 초과 메시지의 DLQ 이관, 모니터링, 수동 재처리 파이프라인을 직접 구현해야 한다. Kafka는 이를 ecosystem(kafka-connect, kafka-streams)으로 처리한다.

**운영 부담 비교:**

| 운영 항목 | Redis Streams | Kafka |
|----------|--------------|-------|
| 미처리 메시지 관리 | XPENDING, XAUTOCLAIM 수동 운영 | offset commit 기반 자동 관리 |
| Dead Letter | 직접 구현 필요 | DLQ topic + ecosystem 지원 |
| Consumer 상태 모니터링 | XINFO GROUPS 직접 파싱 | Kafka consumer group describe |
| 재처리 | trim 이전 메시지만 가능 | offset reset으로 자유롭게 가능 |
| Lag 모니터링 | 직접 구현 | Burrow, kminion 등 표준 도구 |

---

### 4-4. 데이터 독립성 부재 (캐시와 스트림 공존 리스크)

**문제:**
Tasteam의 Redis 인스턴스는 캐시, 세션, Stream 데이터를 동일 메모리 공간에서 관리한다. 이는 단일 장애점(Single Point of Failure)을 만든다.

**리스크 시나리오:**

```
Redis OOM 발생
       │
       ├─ 캐시 삭제 → 추천 성능 저하
       ├─ 세션 삭제 → 사용자 인증 실패
       ├─ Stream 삭제 → 이벤트 유실
       └─ Stream 쓰기 거부 → 이벤트 유실
```

캐시 미스 급증 → Redis 부하 증가 → Stream 처리 지연 → PEL 누적 → 메모리 증가의 **양성 피드백 루프**가 형성될 수 있다.

Kafka는 독립 인프라로 배포되어 캐시/세션 장애가 메시징에 영향을 주지 않으며, 반대로 메시징 부하가 캐시/세션에 영향을 주지 않는다.

---

## 5. Kafka 전환 근거

### 정량적 근거

| 지표 | 현재 Redis Streams 한계 | Kafka 처리 가능 규모 |
|------|------------------------|---------------------|
| Analytics 처리량 | ~100 msg/sec (Consumer 처리 한계) | 수십만 msg/sec (파티션 확장) |
| 메시지 보존 | 0.4초 (2,500 msg/sec 기준) | 7일 (기본 retention) |
| 채팅방 동시 활성 | ~100개 (PEL 메모리 한계) | 수천 개 (파티션당 독립 offset) |
| 수평 확장 | Redis 단일 스레드 귀속 | 파티션 수 × Consumer 선형 확장 |
| PEL 메모리 (500 rooms) | 75MB+ (추정) | 없음 (offset 기반) |

**주요 숫자 요약:**
- 500 msg/sec (Analytics) + 2,500 msg/sec (Chat) + 알림 팬아웃 20,000건/burst
  → Redis 단일 인스턴스의 실효 처리 한계 초과
- max-length=1,000 × 4 streams ≈ 4,000 messages in memory
  → 최대 0.4~2초 분량만 보존, 처리 지연 즉시 유실
- Redis Consumer Group PEL: 처리 지연 시 메모리 선형 증가

### 정성적 근거

**비즈니스 성장 위험:**
- DAU 증가에 따른 Analytics 이벤트 급증 시, ML 모델 학습 데이터 유실 → 추천 품질 저하
- 채팅방 확대 시 PEL 메모리 한계 도달 → 메시지 유실 및 서비스 불안정
- 단일 Redis OOM으로 캐시/세션/스트림 동시 장애 위험

**데이터 파이프라인 요구사항:**
- Analytics 이벤트 재처리 보장 필요 (ML 모델 재학습, 피처 백필)
- Kafka offset reset → 특정 시점 이후 이벤트 재처리 가능

**운영 성숙도:**
- Redis Stream 기반 DLQ, PEL 관리, lag 모니터링 직접 구현 부담
- Kafka ecosystem(Kafka Connect, ksqlDB, Kafka Streams)을 통한 데이터 파이프라인 확장

**채팅 메시지 요구사항:**
- 장기 메시지 보존 (법적/서비스 요건)
- 엄격한 순서 보장 (파티션 내 순서 보장)
- 재처리 가능성 (채팅 메시지 검색 인덱싱 등)

---

## 6. 전환 시점 판단 기준

DAU 10k~50k 성장 과정에서 아래 지표를 모니터링하여 전환 시점을 판단한다.

| 지표 | 측정 방법 | 경고 임계 | Kafka 전환 권고 |
|------|---------|----------|----------------|
| Analytics 이벤트 처리량 | `XLEN` 변화율 / outbox FAILED 증가 | > 300 msg/sec (5분 지속) | 피크 > 500 msg/sec |
| Chat 동시 활성 채팅방 | 활성 `chat:room:*` stream 수 | > 100개 | > 300개 |
| Redis 메모리 사용률 | `INFO memory` used_memory / maxmemory | > 70% | > 80% |
| XPENDING 미처리 적체 | `XPENDING` 건수/stream | > 500건/stream | > 1,000건/stream |
| MQ CONSUME_FAIL 비율 | `message_queue_trace_log` | > 1% | > 3% |
| Redis ops/sec | `INFO stats` instantaneous_ops_per_sec | > 50,000 | > 80,000 |
| DAU | 서비스 지표 | > 10,000 | > 30,000 |

### 복합 트리거 조건

위 7개 지표 중 **3개 이상이 동시에 경고 임계를 초과**하거나, **1개라도 전환 권고 임계를 초과**하면 Kafka 전환 작업을 시작한다.

### 모니터링 자동화

전환 시점 판단을 위해 다음 알림을 설정한다:

```yaml
# 예시: Prometheus AlertManager 규칙
- alert: RedisStreamHighPending
  expr: redis_stream_pending_entries > 500
  for: 5m
  annotations:
    summary: "Redis Stream PEL 경고 임계 초과 - Kafka 전환 검토 필요"

- alert: MQConsumeFailRateHigh
  expr: mq_consume_fail_rate > 0.01
  for: 3m
  annotations:
    summary: "MQ CONSUME_FAIL 비율 > 1% - 즉시 점검 필요"
```

---

## 7. 전환 전략 (단계별)

### Phase 0: 준비 (현재~DAU 10k)

- [ ] Redis Stream 지표 수집 파이프라인 구축 (Prometheus + Grafana)
- [ ] `message_queue_trace_log` 기반 MQ 실패율 대시보드 구성
- [ ] 전환 시점 판단 알림 설정 (섹션 6 기준)
- [ ] Kafka 클러스터 설계 (브로커 수, 파티션 수, retention 정책)

### Phase 1: Analytics 도메인 전환 (DAU 10k~20k)

**우선 대상:** `domain.user.activity` (전환 근거가 가장 명확, MQ 추상화 계층 사용 중)

```
Before: [Analytics Publisher] → [Redis Stream: domain.user.activity]
After:  [Analytics Publisher] → [Kafka Topic: domain.user.activity (3 partitions)]
```

**전환 방법:**
1. Kafka 클러스터 구성 (MSK 또는 자체 운영)
2. `MqPublisher` 구현체에 `KafkaPublisher` 추가 (추상화 계층 활용)
3. `MqConsumer` 구현체에 `KafkaConsumer` 추가
4. Feature Flag로 Redis/Kafka 동시 발행 → 검증 후 Redis 비활성화
5. Outbox 아웃박스 replay 스케줄러는 그대로 유지 (트랜잭션 보장)

### Phase 2: 알림/배치 도메인 전환 (DAU 20k~30k) ✅ 완료 (2026-03-13)

**대상:** `domain.group.member-joined`, `evt.notification.dispatch.v1`

```
Before: [NotificationService] → [Redis Stream: domain.group.member-joined]
After:  [NotificationService] → [Kafka Topic: evt.notification.dispatch.v1]
```

**구현 완료 사항:**
- `KafkaMessageQueueProducer`: `executeInTransaction()` EOS P2
- `KafkaMessageQueueConsumer`: `MANUAL_IMMEDIATE` ack, `DefaultErrorHandler` DLT 연동 EOS P5
- `KafkaMessageQueueConfig`: EOS 5-Pillar 전체 설정 (`ENABLE_IDEMPOTENCE`, `transactionIdPrefix`, `read_committed`, `MANUAL_IMMEDIATE`)
- `NotificationMessageQueueConsumer`: Kafka provider 시 수동 retry/DLQ 스킵 (이중처리 방지)
- `MQ_PROVIDER=kafka` 환경변수로 전환 가능

**파티션 설계 (알림 팬아웃 최적화):**
- Key: `groupId` → 같은 그룹 이벤트는 동일 파티션 → 순서 보장
- 파티션 수: 6개 (Consumer Pod 수에 맞게 조정)

### Phase 3: 채팅 도메인 전환 (DAU 30k+)

**가장 복잡한 전환. 신중하게 진행.**

```
Before: [ChatStreamPublisher] → [Redis Stream: chat:room:{roomId}]
After:  [ChatMessageProducer] → [Kafka Topic: chat.messages (partitioned by roomId)]
```

**파티션 설계:**
- Key: `roomId` → 같은 채팅방 메시지는 동일 파티션 → 순서 보장
- 파티션 수: 채팅방 수 상한 기준 결정 (예: 100 partitions)

**주요 고려사항:**
- WebSocket/STOMP 연동: Kafka Consumer → STOMP Broker 브릿지 필요
- 채팅 메시지 장기 보존: Kafka retention 설정 (예: 30일)
- ChatStreamSubscriber의 XAUTOCLAIM 로직 → Kafka consumer group으로 대체

### Phase 4: 완전 전환 및 정리 (DAU 50k+)

- Redis에서 Stream 관련 메모리 해제 (캐시/세션 전용으로 복귀)
- `RedisStreamPublisher`, `RedisStreamConsumer` 구현체 제거
- Redis maxmemory 재조정 (캐시/세션 전용)
- Redis Cluster 또는 ElastiCache 전환 검토 (캐시 전용 최적화)

---

## 참고

- [메시지 큐 모듈 테크 스펙]([Tech-Specs]-메시지-큐(Message-Queue)-모듈-테크-스펙) — 현재 MQ 추상화 계층 설계 문서
- [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
- [Redis Streams Introduction](https://redis.io/docs/latest/develop/data-types/streams/)
- [AWS MSK (Managed Streaming for Apache Kafka)](https://aws.amazon.com/msk/)
