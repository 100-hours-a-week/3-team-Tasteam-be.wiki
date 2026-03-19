# [DevOps] Kafka 최소 운용 인프라 구축 가이드

> 작성일: 2026-03-19
> 대상: DevOps / 인프라 담당자
> 목적: Tasteam BE 서비스의 AWS Kafka 인프라를 처음부터 구축하기 위한 완전한 가이드
> 참고: [[Troubleshooting] Kafka Consumer 클러스터링 Phase1 최소 요건]([Kafka]-Consumer-클러스터링-Phase1-최소-요건)

---

## 들어가기 전에: 이 문서의 목적

이 문서 하나만 보고 Kafka 인프라를 구축할 수 있도록 작성됐다.

**설정값 하나하나에 이유를 명시**했다. DevOps는 특정 설정의 배경을 모르면 장애 시 잘못된 방향으로 트러블슈팅하게 된다. 예를 들어 `transactionIdPrefix`에 hostname이 붙어있는 게 이상해 보여 고정값으로 바꾸면 멀티 인스턴스 배포 시 Kafka 브로커가 Producer를 강제 종료한다.

BE 팀이 운영 중 실제로 마주쳤던 문제들을 P1~P5로 문서화해놨고, 이 가이드는 그 맥락 위에서 작성됐다.

---

## 목차

1. [서비스 Kafka 사용 현황](#1-서비스-kafka-사용-현황)
2. [인프라 구성 선택: 단일 vs 멀티 브로커](#2-인프라-구성-선택-단일-vs-멀티-브로커)
3. [인스턴스 스펙 및 네트워크 설계](#3-인스턴스-스펙-및-네트워크-설계)
4. [Kafka 브로커 구성 및 설정](#4-kafka-브로커-구성-및-설정)
5. [Kafka Connect 구성 및 설정](#5-kafka-connect-구성-및-설정)
6. [토픽 생성](#6-토픽-생성)
7. [IAM 및 S3 권한](#7-iam-및-s3-권한)
8. [BE 서버 환경변수 설정](#8-be-서버-환경변수-설정)
9. [모니터링 구성](#9-모니터링-구성)
10. [구축 체크리스트](#10-구축-체크리스트)
11. [장애 대응 가이드](#11-장애-대응-가이드)

---

## 1. 서비스 Kafka 사용 현황

### 왜 Kafka를 사용하는가

Tasteam은 원래 Redis Streams로 메시지 큐를 운용했다. Kafka로 전환한 이유는 두 가지다.

**첫째, Redis Streams의 한계**: Redis는 메모리 DB이므로 메시지가 쌓이면 메모리를 직접 소비한다. 알림 처리 실패 시 메시지가 XPENDING에 쌓이면 메모리 압박으로 이어진다. Kafka는 디스크 기반이므로 이 문제가 없다.

**둘째, 분석 데이터 파이프라인**: 사용자 행동 이벤트를 S3 Data Lake에 적재하는 파이프라인이 필요했다. Kafka Connect S3 Sink Connector가 이를 관리형으로 처리해준다. Redis로는 이 아키텍처를 구현하기 어렵다.

### 현재 사용 중인 컴포넌트

| 컴포넌트 | 버전 | 역할 |
|---------|------|------|
| Confluent Kafka (KRaft 모드) | 7.6.1 | 메시지 브로커. Zookeeper 없이 자체 메타데이터 관리 |
| Confluent Kafka Connect | 7.6.1 | S3 Sink 커넥터 실행 엔진 |
| Confluent S3 Sink Connector | 10.5.13 | Kafka 토픽 → AWS S3 자동 적재 |

**KRaft 모드를 선택한 이유**: Kafka 3.x부터 Zookeeper 의존성을 제거한 KRaft 모드가 기본이다. Zookeeper를 별도로 운용하면 관리 포인트가 늘어난다. 현재 로컬 개발 환경도 KRaft를 사용하므로 운영 환경도 동일하게 유지한다.

### 토픽 구조 (전체)

| 토픽 | 역할 | 생산자 | 소비자 |
|------|------|--------|--------|
| `evt.notification.dispatch.v1` | FCM/이메일/웹 알림 비동기 처리 | BE 앱 (알림 이벤트 발생 시) | BE 앱 (NotificationMessageQueueConsumer) |
| `evt.notification.dispatch.v1.dlq` | 알림 처리 3회 실패 메시지 보관 | Kafka ErrorHandler (자동) | 수동 모니터링 |
| `evt.user-activity.s3-ingest.v1` | 사용자 행동 이벤트 S3 적재 | BE 앱 (추천/검색 API 호출 시) | Kafka Connect S3 Sink |
| `evt.user-activity.s3-ingest.v1.dlq` | S3 적재 실패 메시지 보관 | Kafka Connect ErrorHandler (자동) | 수동 모니터링 |
| `domain.group.member-joined` | 그룹 멤버 합류 이벤트 (현재 컨슈머 없음) | BE 앱 (그룹 가입 시) | 미구현 (향후 확장) |
| `domain.group.member-joined.dlq` | DLQ | Kafka ErrorHandler | 수동 모니터링 |
| `evt.search.completed.v1` | 검색 완료 이벤트 (현재 컨슈머 없음) | BE 앱 (검색 API 호출 시) | 미구현 (향후 확장) |
| `evt.search.completed.v1.dlq` | DLQ | Kafka ErrorHandler | 수동 모니터링 |
| `tasteam.connect.configs` | Kafka Connect 내부 설정 저장 | Kafka Connect | Kafka Connect |
| `tasteam.connect.offsets` | Kafka Connect 오프셋 저장 | Kafka Connect | Kafka Connect |
| `tasteam.connect.status` | Kafka Connect 상태 저장 | Kafka Connect | Kafka Connect |

> **DLQ(Dead Letter Queue)가 있는 이유**: 메시지 처리 실패 시 무한 재시도하면 전체 파이프라인이 막힌다. BE 코드에서 3회 재시도 후 실패한 메시지는 자동으로 `.dlq` 토픽으로 이동된다. 운영팀은 DLQ를 주기적으로 모니터링하고 원인 파악 후 재처리한다.

### 메시지 흐름 (알림 파이프라인)

```
사용자 이벤트 발생
  → BE API (TransactionalEventListener)
  → Kafka Producer (acks=all, 트랜잭션)
  → evt.notification.dispatch.v1 토픽
  → NotificationMessageQueueConsumer (cg.notification.processor.v1)
  → FCM / SES / Web Push

실패 시:
  → 최대 3회 재시도 (1초 백오프)
  → evt.notification.dispatch.v1.dlq 이동
```

### 메시지 흐름 (Analytics 파이프라인)

```
사용자 행동 발생 (추천 클릭, 검색 등)
  → BE API (UserActivityS3SinkPublisher)
  → Kafka Producer (트랜잭션)
  → evt.user-activity.s3-ingest.v1 토픽
  → Kafka Connect S3 Sink Connector
  → S3: s3://tasteam-analytics-prod/raw/events/dt=YYYY-MM-DD/

실패 시:
  → evt.user-activity.s3-ingest.v1.dlq 이동
```

---

## 2. 인프라 구성 선택: 단일 vs 멀티 브로커

두 가지 구성을 모두 작성한다. **운영 환경에서는 멀티 브로커를 권장**하지만, 비용과 트레이드오프를 이해하고 선택해야 한다.

### 구성 비교표

| 항목 | 단일 브로커 | 멀티 브로커 (권장) |
|------|------------|------------------|
| EC2 수 | 2대 (Kafka + Connect) | 4대 (Controller 1 + Broker 2 + Connect 1) |
| 가용성 | 브로커 다운 = 서비스 중단 | 브로커 1대 다운 → 나머지 1대로 운영 |
| 데이터 보호 | EBS 스냅샷 의존 | replication.factor=2 (자동 복제) |
| 월 비용 (온디맨드) | ~$70 | ~$170 |
| 적합한 환경 | 개발/스테이징 | **프로덕션** |
| replication.factor | 1 | 2 |

### 단일 브로커의 위험성

단일 브로커에서 EC2가 재시작되면 (패치, 스팟 인터럽트 등):
- Kafka가 완전히 재시작될 때까지 알림 파이프라인이 멈춘다
- BE 앱은 Kafka에 연결을 시도하다 실패하며 에러 로그를 출력한다
- EBS 볼륨이 살아있다면 재시작 후 데이터는 복구되지만, 그 사이 발행된 메시지는 BE 앱에서 재시도해야 한다

**BE 코드의 프로듀서 설정**(`acks=all`, `retries=3`)은 멀티 브로커를 전제로 작성됐다. 단일 브로커에서 `acks=all`은 브로커가 1개이므로 사실상 `acks=1`과 동일하게 동작하나, 멀티 브로커 전환 시 재설정 없이 바로 안전하게 작동한다.

---

## 3. 인스턴스 스펙 및 네트워크 설계

### 3-A. 단일 브로커 구성

#### EC2 스펙

| 역할 | 인스턴스 | vCPU | RAM | EBS |
|------|---------|------|-----|-----|
| Kafka Broker (KRaft 겸 Controller) | **t3.medium** | 2 | 4 GB | gp3 50 GB |
| Kafka Connect | **t3.medium** | 2 | 4 GB | gp3 20 GB |

**t3.medium을 선택한 이유**:
- Kafka Broker: JVM Heap 2 GB (권장) + OS 페이지 캐시 최소 2 GB = 4 GB. 페이지 캐시가 너무 작으면 디스크 I/O가 빈번해진다.
- Kafka Connect: JVM Heap 2 GB + tasks.max=8 태스크의 버퍼 = 4 GB. S3 Sink는 flush 전 데이터를 메모리에 버퍼링한다.
- t3.small(2 GB)은 JVM Heap 조정 없이 사용하면 GC 압박이 생긴다.

**EBS 50 GB 근거**: 토픽 4개 × 최대 메시지 보존 7일. 일일 예상 발행량이 수만 건 수준이면 수 GB 이내. 50 GB는 여유분 포함.

#### 네트워크 아키텍처 (단일)

```
┌────────────────────────── VPC ──────────────────────────────┐
│                                                              │
│  ┌─── Private Subnet ──────────────────────────────────┐   │
│  │                                                       │   │
│  │  ┌───────────────────┐    ┌────────────────────┐    │   │
│  │  │  Kafka Broker     │    │  Kafka Connect     │    │   │
│  │  │  (KRaft 겸 Ctrl)  │◄───│  :8083 (REST)      │    │   │
│  │  │  :9092 (내부)     │    └────────────────────┘    │   │
│  │  │  :9093 (KRaft)    │            │                  │   │
│  │  │  :9101 (JMX)      │            ↓                  │   │
│  │  └───────────────────┘         AWS S3                │   │
│  │           ▲                                           │   │
│  └───────────┼───────────────────────────────────────────┘   │
│              │                                               │
│  ┌─── Private Subnet ──────────────────────────────────┐   │
│  │   BE API Server (ECS / EC2)                          │   │
│  │   → KAFKA_BOOTSTRAP_SERVERS=<broker-ip>:9092         │   │
│  └──────────────────────────────────────────────────────┘   │
└──────────────────────────────────────────────────────────────┘
```

#### Security Group 규칙 (단일)

**`sg-kafka-broker`** (Kafka Broker EC2에 적용):

| 포트 | 프로토콜 | 소스 | 이유 |
|------|---------|------|------|
| 9092 | TCP | `sg-be-app` (BE 서버 SG) | BE 앱이 브로커에 연결하는 포트. 외부에 노출 불필요 |
| 9092 | TCP | `sg-kafka-connect` | Connect가 브로커에 연결하는 포트 |
| 9093 | TCP | `sg-kafka-broker` (자기 자신) | KRaft 컨트롤러 내부 통신. 단일 노드이므로 자기 참조 |
| 9101 | TCP | `sg-monitoring` | Prometheus JMX 수집용 |

**`sg-kafka-connect`** (Kafka Connect EC2에 적용):

| 포트 | 프로토콜 | 소스 | 이유 |
|------|---------|------|------|
| 8083 | TCP | `sg-be-app` | BE 앱이 커넥터 등록/조회 시 사용하는 REST API |
| 9102 | TCP | `sg-monitoring` | Prometheus JMX 수집용 |

> **외부(0.0.0.0/0) 노출 절대 금지**: Kafka는 인증 없이 연결을 허용하도록 구성됐다(PLAINTEXT). Public 서브넷에 두거나 Security Group을 열어두면 누구나 메시지를 발행/소비할 수 있다.

---

### 3-B. 멀티 브로커 구성 (프로덕션 권장)

#### EC2 스펙

| 역할 | 인스턴스 | vCPU | RAM | EBS | 수량 |
|------|---------|------|-----|-----|------|
| KRaft Controller | **t3.small** | 2 | 2 GB | gp3 20 GB | 1 |
| Kafka Broker | **t3.medium** | 2 | 4 GB | gp3 100 GB | 2 |
| Kafka Connect | **t3.medium** | 2 | 4 GB | gp3 20 GB | 1 |

**Controller를 t3.small로 구성하는 이유**: KRaft Controller는 메타데이터(토픽 목록, 파티션 배정, 브로커 상태)만 관리하고 실제 메시지 데이터를 저장하지 않는다. 메모리와 디스크 사용량이 브로커에 비해 매우 적다. t3.small로도 충분하며, 비용을 아낄 수 있다.

**Broker EBS를 100 GB로 늘린 이유**: replication.factor=2이면 각 메시지가 두 브로커에 모두 저장된다. 단일 브로커의 50 GB에서 복제 비율을 고려해 100 GB로 설정한다.

#### 클러스터 토폴로지

```
┌─────────────────────────────── VPC ──────────────────────────────────┐
│                                                                        │
│  ┌─── Private Subnet ──────────────────────────────────────────────┐  │
│  │                                                                   │  │
│  │  ┌──────────────┐  KRaft Quorum   ┌──────────────────────────┐  │  │
│  │  │  Controller  │◄────────────────│  Broker #1 (node.id=2)   │  │  │
│  │  │  (node.id=1) │  :9093          │  :9092 (PLAINTEXT)       │  │  │
│  │  │  :9093 only  │◄────────────────│  :9093 (KRaft peer)      │  │  │
│  │  └──────────────┘                 └──────────────────────────┘  │  │
│  │         ▲                                       ▲                │  │
│  │         │ KRaft Quorum               Replication│                │  │
│  │         └──────────────────────────────────────┤                │  │
│  │                                    ┌────────────┴─────────────┐  │  │
│  │                                    │  Broker #2 (node.id=3)   │  │  │
│  │                                    │  :9092 (PLAINTEXT)       │  │  │
│  │                                    │  :9093 (KRaft peer)      │  │  │
│  │                                    └──────────────────────────┘  │  │
│  │                                                                   │  │
│  │  ┌──────────────────────────────────────────────────────────┐   │  │
│  │  │  Kafka Connect                                            │   │  │
│  │  │  CONNECT_BOOTSTRAP_SERVERS=broker1:9092,broker2:9092      │   │  │
│  │  │  :8083 (REST API)                                         │   │  │
│  │  └──────────────────────────────────────────────────────────┘   │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                        │
│  ┌─── Private Subnet ──────────────────────────────────────────────┐  │
│  │  BE API Server                                                    │  │
│  │  KAFKA_BOOTSTRAP_SERVERS=broker1-ip:9092,broker2-ip:9092         │  │
│  └───────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────┘
```

#### Security Group 규칙 (멀티)

**`sg-kafka-controller`** (Controller에 적용):

| 포트 | 프로토콜 | 소스 | 이유 |
|------|---------|------|------|
| 9093 | TCP | `sg-kafka-broker` | 브로커들이 Controller에 KRaft 메타데이터 요청 |
| 9093 | TCP | `sg-kafka-controller` | Controller 자기 자신 (단일이지만 규칙 통일) |

> Controller는 9092(브로커 포트)를 열 필요 없다. 메시지 데이터를 직접 받지 않는다.

**`sg-kafka-broker`** (Broker 2대 모두 동일 적용):

| 포트 | 프로토콜 | 소스 | 이유 |
|------|---------|------|------|
| 9092 | TCP | `sg-be-app` | BE 앱 브로커 연결 |
| 9092 | TCP | `sg-kafka-connect` | Connect 브로커 연결 |
| 9092 | TCP | `sg-kafka-broker` | 브로커 간 복제 (inter-broker replication) |
| 9093 | TCP | `sg-kafka-broker` | 브로커 간 KRaft peer 통신 |
| 9093 | TCP | `sg-kafka-controller` | Controller → Broker 메타데이터 push |
| 9101 | TCP | `sg-monitoring` | JMX 메트릭 수집 |

**`sg-kafka-connect`** (Connect에 적용):

| 포트 | 프로토콜 | 소스 | 이유 |
|------|---------|------|------|
| 8083 | TCP | `sg-be-app` | BE 앱 커넥터 REST API |
| 9102 | TCP | `sg-monitoring` | JMX 메트릭 수집 |

---

## 4. Kafka 브로커 구성 및 설정

### CLUSTER_ID 생성 (최초 1회)

KRaft 모드의 모든 노드는 **동일한 CLUSTER_ID**를 사용해야 한다. 클러스터 초기 구성 시 한 번만 생성하고, 이후 절대 변경하지 않는다.

```bash
# Kafka 컨테이너 내부에서 실행하거나 로컬에 Kafka 설치 후 실행
kafka-storage random-uuid

# 예시 출력 (이 값을 모든 노드에 사용)
# MkU3OEVBNTcwNTJENDM2Qk  ← 로컬 개발 환경에서 사용 중인 값
#
# 프로덕션은 반드시 새로 생성할 것. 로컬 값 재사용 금지.
# 이유: CLUSTER_ID는 브로커가 "내가 이 클러스터 소속이다"를 검증하는 식별자.
#      로컬 개발 브로커와 프로덕션 브로커가 같은 CLUSTER_ID를 쓰면
#      네트워크가 연결될 경우 클러스터 충돌이 발생할 수 있다.
```

---

### 4-A. 단일 브로커 환경변수

```bash
# ── 노드 정체성 ──────────────────────────────────────────────
KAFKA_NODE_ID=1
# 이 브로커의 고유 ID. 클러스터 내에서 유일해야 한다.

KAFKA_PROCESS_ROLES=broker,controller
# 단일 노드이므로 브로커와 컨트롤러를 겸한다.
# 멀티 브로커에서는 역할을 분리한다.

# ── 리스너 설정 ──────────────────────────────────────────────
KAFKA_LISTENERS=PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
# PLAINTEXT: 클라이언트(BE 앱, Connect)가 연결하는 포트
# CONTROLLER: KRaft 내부 통신 포트

KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://<broker-private-ip>:9092
# 클라이언트에게 "나한테 연결하려면 이 주소로 와라"고 알려주는 값.
# EC2 Private IP를 사용한다. Public IP 절대 사용 금지.
# 도메인(Route53 내부)을 사용해도 된다.

KAFKA_LISTENER_SECURITY_PROTOCOL_MAP=PLAINTEXT:PLAINTEXT,CONTROLLER:PLAINTEXT
KAFKA_CONTROLLER_LISTENER_NAMES=CONTROLLER
KAFKA_INTER_BROKER_LISTENER_NAME=PLAINTEXT

# ── KRaft 쿼럼 ───────────────────────────────────────────────
KAFKA_CONTROLLER_QUORUM_VOTERS=1@<broker-ip>:9093
# 형식: node_id@hostname:port
# 단일 노드이므로 자기 자신만 등록.

# ── 복제 설정 ────────────────────────────────────────────────
KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1
KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR=1
KAFKA_TRANSACTION_STATE_LOG_MIN_ISR=1
# 단일 브로커에서는 1로 설정. 멀티 브로커에서는 2로 변경.

# ── 클러스터 ─────────────────────────────────────────────────
CLUSTER_ID=<위에서 생성한 UUID>
KAFKA_AUTO_CREATE_TOPICS_ENABLE=false
# 프로덕션에서는 반드시 false. 오타로 인한 토픽 난생성 방지.
# 토픽은 이 문서 섹션 6에서 수동 생성한다.

# ── JMX (모니터링) ───────────────────────────────────────────
KAFKA_JMX_PORT=9101
KAFKA_JMX_HOSTNAME=<broker-private-ip>
KAFKA_JMX_OPTS="-Dcom.sun.jndi.rmiregistry.disableAnonBind=true -Djava.rmi.server.hostname=<broker-private-ip> -Dcom.sun.management.jmxremote=true -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.rmi.port=9101"
```

---

### 4-B. 멀티 브로커 환경변수

**Controller (node.id=1)**:

```bash
KAFKA_NODE_ID=1
KAFKA_PROCESS_ROLES=controller
# 컨트롤러 전용. 브로커 역할 없음 → 9092 포트 불필요.

KAFKA_LISTENERS=CONTROLLER://0.0.0.0:9093
# 컨트롤러는 9093만 열면 된다.

KAFKA_LISTENER_SECURITY_PROTOCOL_MAP=CONTROLLER:PLAINTEXT
KAFKA_CONTROLLER_LISTENER_NAMES=CONTROLLER

KAFKA_CONTROLLER_QUORUM_VOTERS=1@<controller-ip>:9093
# 컨트롤러가 1개이므로 자기 자신만.
# 컨트롤러를 3개로 늘리면 1@ctrl1:9093,2@ctrl2:9093,3@ctrl3:9093

CLUSTER_ID=<UUID>
```

**Broker #1 (node.id=2)**:

```bash
KAFKA_NODE_ID=2
KAFKA_PROCESS_ROLES=broker
# 브로커 전용. 컨트롤러 역할 없음.

KAFKA_LISTENERS=PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://<broker1-private-ip>:9092
# 반드시 이 브로커 자신의 IP를 사용. Broker #2와 달라야 한다.

KAFKA_LISTENER_SECURITY_PROTOCOL_MAP=PLAINTEXT:PLAINTEXT,CONTROLLER:PLAINTEXT
KAFKA_CONTROLLER_LISTENER_NAMES=CONTROLLER
KAFKA_INTER_BROKER_LISTENER_NAME=PLAINTEXT

KAFKA_CONTROLLER_QUORUM_VOTERS=1@<controller-ip>:9093
# 브로커들이 투표에 참여할 컨트롤러 목록.

# ── 복제 설정 (멀티 브로커 핵심) ────────────────────────────
KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=2
KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR=2
KAFKA_TRANSACTION_STATE_LOG_MIN_ISR=1
KAFKA_DEFAULT_REPLICATION_FACTOR=2
KAFKA_MIN_INSYNC_REPLICAS=1
# replication.factor=2: 각 파티션이 2개 브로커에 저장됨.
# min.insync.replicas=1: 브로커 1대만 살아있어도 쓰기 허용.
#   → 2로 설정하면 브로커 1대 장애 시 쓰기도 실패함 (과도한 안전)
#   → 1로 설정하면 1대 장애에도 서비스 유지 (권장)

CLUSTER_ID=<Controller와 동일한 UUID>
KAFKA_AUTO_CREATE_TOPICS_ENABLE=false
```

**Broker #2 (node.id=3)**: Broker #1과 동일, 아래 두 값만 변경:
```bash
KAFKA_NODE_ID=3
KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://<broker2-private-ip>:9092
```

---

### JVM 힙 설정

Confluent Platform 기본값은 힙이 너무 크게 설정되는 경우가 있다. t3.medium(4 GB RAM)에서 안전한 설정:

```bash
# Kafka Broker
KAFKA_HEAP_OPTS="-Xms2g -Xmx2g"
# Xms=Xmx로 고정하는 이유: GC 시 힙 크기 재조정으로 인한 STW 방지.
# 2 GB: 브로커 힙. 나머지 2 GB는 OS 페이지 캐시 (Kafka 성능에 중요).

# Kafka Connect
KAFKA_HEAP_OPTS="-Xms1g -Xmx1g"
# Connect는 브로커보다 처리량이 적으므로 1 GB로 충분.
# S3 Sink는 파일 flush 시 버퍼를 사용하지만 JVM 외부 버퍼.
```

---

## 5. Kafka Connect 구성 및 설정

### 컨테이너 이미지 빌드

BE 레포에 Dockerfile이 있다. ECR에 빌드 후 푸시한다.

```bash
# BE 레포 루트에서 실행
cd /path/to/3-team-Tasteam-be

docker build \
  -f docker/kafka-connect/Dockerfile \
  -t tasteam-kafka-connect:prod \
  .

# Dockerfile 내용 설명:
# FROM confluentinc/cp-kafka-connect:7.6.1
# RUN confluent-hub install --no-prompt confluentinc/kafka-connect-s3:10.5.13
# COPY docker/kafka-connect/plugins/ /etc/kafka-connect/plugins/
#
# S3 Sink Connector 10.5.13이 이미지에 포함된다.
# custom 커넥터 JAR는 docker/kafka-connect/plugins/에 추가하면 된다.
# 현재는 추가 커스텀 커넥터 없음.

# ECR 푸시
AWS_ACCOUNT_ID=<계정 ID>
aws ecr get-login-password --region ap-northeast-2 | \
  docker login --username AWS --password-stdin \
  ${AWS_ACCOUNT_ID}.dkr.ecr.ap-northeast-2.amazonaws.com

docker tag tasteam-kafka-connect:prod \
  ${AWS_ACCOUNT_ID}.dkr.ecr.ap-northeast-2.amazonaws.com/tasteam-kafka-connect:prod

docker push \
  ${AWS_ACCOUNT_ID}.dkr.ecr.ap-northeast-2.amazonaws.com/tasteam-kafka-connect:prod
```

### Kafka Connect 환경변수

```bash
# ── 브로커 연결 ──────────────────────────────────────────────
CONNECT_BOOTSTRAP_SERVERS=<broker-ip>:9092
# 멀티 브로커: broker1-ip:9092,broker2-ip:9092
# 쉼표로 구분. 순서 무관. 첫 번째가 응답 없으면 두 번째로 폴백.

# ── Connect 클러스터 설정 ────────────────────────────────────
CONNECT_REST_PORT=8083
CONNECT_GROUP_ID=tasteam-connect-cluster
# Connect 분산 모드의 그룹 ID. 여러 Connect 워커를 묶는 식별자.
# 지금은 1대지만, 향후 Connect를 2대 이상으로 늘리면 동일 GROUP_ID 사용.

# ── 내부 토픽 설정 ───────────────────────────────────────────
CONNECT_CONFIG_STORAGE_TOPIC=tasteam.connect.configs
CONNECT_OFFSET_STORAGE_TOPIC=tasteam.connect.offsets
CONNECT_STATUS_STORAGE_TOPIC=tasteam.connect.status
# Connect가 커넥터 설정, S3 업로드 오프셋, 태스크 상태를 Kafka 토픽에 저장.
# 이 토픽들은 Connect 시작 시 자동 생성됨 (이 경우만 auto.create 허용).

CONNECT_CONFIG_STORAGE_REPLICATION_FACTOR=1    # 멀티 브로커: 2
CONNECT_OFFSET_STORAGE_REPLICATION_FACTOR=1    # 멀티 브로커: 2
CONNECT_STATUS_STORAGE_REPLICATION_FACTOR=1    # 멀티 브로커: 2

# ── 직렬화 설정 ──────────────────────────────────────────────
CONNECT_KEY_CONVERTER=org.apache.kafka.connect.storage.StringConverter
CONNECT_VALUE_CONVERTER=org.apache.kafka.connect.json.JsonConverter
CONNECT_VALUE_CONVERTER_SCHEMAS_ENABLE=false
# BE 앱이 JSON 문자열로 메시지를 발행하므로 JsonConverter 사용.
# SCHEMAS_ENABLE=false: Confluent Schema Registry 미사용. 스키마 정보 없이 JSON 파싱.

CONNECT_INTERNAL_KEY_CONVERTER=org.apache.kafka.connect.json.JsonConverter
CONNECT_INTERNAL_VALUE_CONVERTER=org.apache.kafka.connect.json.JsonConverter
# Connect 내부 토픽(configs, offsets, status) 직렬화.

# ── 네트워크 ─────────────────────────────────────────────────
CONNECT_REST_ADVERTISED_HOST_NAME=<connect-private-ip-or-hostname>
# 분산 모드에서 워커 간 통신 시 사용하는 자신의 주소.
# Connect를 단일 워커로만 운영해도 설정 필요.

CONNECT_PLUGIN_PATH=/usr/share/java,/usr/share/confluent-hub-components,/etc/kafka-connect/plugins
# S3 Sink 플러그인 경로. Dockerfile에서 설치한 경로와 일치해야 함.

# ── 로그 ─────────────────────────────────────────────────────
CONNECT_LOG4J_ROOT_LOGLEVEL=INFO

# ── JMX ──────────────────────────────────────────────────────
KAFKA_JMX_PORT=9102
KAFKA_JMX_HOSTNAME=<connect-private-ip>
KAFKA_JMX_OPTS="-Dcom.sun.jndi.rmiregistry.disableAnonBind=true -Djava.rmi.server.hostname=<connect-private-ip> -Dcom.sun.management.jmxremote=true -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.rmi.port=9102"

# ── S3 인증 ──────────────────────────────────────────────────
# IAM 인스턴스 프로파일을 사용하면 아래 2개 불필요 (권장).
# AWS_ACCESS_KEY_ID=<access-key>
# AWS_SECRET_ACCESS_KEY=<secret-key>
```

### S3 Sink 커넥터 등록

BE 앱이 `KAFKA_CONNECT_CONNECTOR_AUTO_REGISTER=true` 환경변수와 함께 기동하면 앱 시작 시 자동으로 커넥터를 등록한다. 내부적으로 Kafka Connect REST API(`POST /connectors`)를 호출한다.

수동으로 등록할 경우:

```bash
curl -X POST http://<connect-host>:8083/connectors \
  -H "Content-Type: application/json" \
  -d '{
    "name": "user-activity-s3-sink",
    "config": {
      "connector.class": "io.confluent.connect.s3.S3SinkConnector",
      "tasks.max": "8",

      "topics": "evt.user-activity.s3-ingest.v1",

      "s3.bucket.name": "tasteam-analytics-prod",
      "s3.region": "ap-northeast-2",

      "format.class": "io.confluent.connect.s3.format.json.JsonFormat",
      "s3.compression.type": "gzip",

      "flush.size": "1",
      "rotate.interval.ms": "10000",
      "rotate.schedule.interval.ms": "10000",

      "partitioner.class": "io.confluent.connect.storage.partitioner.TimeBasedPartitioner",
      "partition.duration.ms": "86400000",
      "timestamp.extractor": "Record",
      "path.format": "'"'"'raw/events/dt='"'"'YYYY-MM-dd",
      "timezone": "Asia/Seoul",
      "locale": "ko_KR",

      "transforms": "unwrapEnvelope",
      "transforms.unwrapEnvelope.type": "org.apache.kafka.connect.transforms.ExtractField$Value",
      "transforms.unwrapEnvelope.field": "payload",

      "errors.tolerance": "all",
      "errors.deadletterqueue.topic.name": "evt.user-activity.s3-ingest.v1.dlq",
      "errors.deadletterqueue.topic.replication.factor": "1",

      "consumer.override.group.id": "cg.user-activity.s3-ingest.v1",
      "schemas.enable": "false",
      "storage.class": "io.confluent.connect.s3.storage.S3Storage"
    }
  }'
```

**각 설정의 의미**:

| 설정 | 값 | 이유 |
|------|-----|------|
| `tasks.max` | 8 | S3 업로드 병렬 태스크 수. 파티션 수(3)보다 많아도 되며 부하 분산 효과. |
| `flush.size` | 1 | 메시지 1개마다 S3에 즉시 저장. 실시간성 우선. 대용량이면 1000 이상 권장. |
| `rotate.interval.ms` | 10000 | flush.size 미달 시 10초마다 강제 rotate (파일 생성). |
| `path.format` | `raw/events/dt=YYYY-MM-dd` | S3 경로 패턴. Athena 파티션 프루닝 최적화. |
| `timestamp.extractor` | Record | 메시지 수신 시각이 아닌, 메시지 내부의 `occurred_at` 기준 파티셔닝. |
| `timezone` | Asia/Seoul | dt=날짜를 한국 시간 기준으로 계산. |
| `transforms.unwrapEnvelope` | `ExtractField$Value` - `payload` | BE 앱이 메시지를 `{"payload": {...}, "metadata": {...}}` 구조로 감싸서 발행하므로 payload만 추출. |
| `errors.tolerance` | all | 개별 메시지 에러 시 전체 태스크 중단 없이 계속 처리. 실패 메시지는 DLQ로. |

---

## 6. 토픽 생성

**`KAFKA_AUTO_CREATE_TOPICS_ENABLE=false`** 설정 후 아래 명령으로 수동 생성한다.

자동 생성을 끄는 이유: 코드에 오타가 생기면 `evt.notifcation.dispatch.v1` 같은 잘못된 토픽이 자동 생성되고, 정작 올바른 토픽에는 메시지가 없어 원인 파악이 어려워진다.

```bash
# Kafka 브로커 컨테이너 내부에서 실행 또는
# kafka-topics 명령이 있는 환경에서 실행

BROKER=<broker-ip>:9092

# ── 알림 토픽 ────────────────────────────────────────────────
kafka-topics --bootstrap-server $BROKER \
  --create --if-not-exists \
  --topic evt.notification.dispatch.v1 \
  --partitions 3 \
  --replication-factor 1    # 멀티 브로커: 2

kafka-topics --bootstrap-server $BROKER \
  --create --if-not-exists \
  --topic evt.notification.dispatch.v1.dlq \
  --partitions 1 \
  --replication-factor 1    # 멀티 브로커: 2

# ── 사용자 행동 이벤트 토픽 ──────────────────────────────────
kafka-topics --bootstrap-server $BROKER \
  --create --if-not-exists \
  --topic evt.user-activity.s3-ingest.v1 \
  --partitions 3 \
  --replication-factor 1    # 멀티 브로커: 2

kafka-topics --bootstrap-server $BROKER \
  --create --if-not-exists \
  --topic evt.user-activity.s3-ingest.v1.dlq \
  --partitions 1 \
  --replication-factor 1

# ── 그룹 이벤트 토픽 (현재 컨슈머 없음, 향후 확장) ───────────
kafka-topics --bootstrap-server $BROKER \
  --create --if-not-exists \
  --topic domain.group.member-joined \
  --partitions 3 \
  --replication-factor 1

kafka-topics --bootstrap-server $BROKER \
  --create --if-not-exists \
  --topic domain.group.member-joined.dlq \
  --partitions 1 \
  --replication-factor 1

# ── 검색 이벤트 토픽 (현재 컨슈머 없음, 향후 확장) ──────────
kafka-topics --bootstrap-server $BROKER \
  --create --if-not-exists \
  --topic evt.search.completed.v1 \
  --partitions 3 \
  --replication-factor 1

kafka-topics --bootstrap-server $BROKER \
  --create --if-not-exists \
  --topic evt.search.completed.v1.dlq \
  --partitions 1 \
  --replication-factor 1

# ── 생성 확인 ────────────────────────────────────────────────
kafka-topics --bootstrap-server $BROKER --list
```

**파티션 수 결정 근거**:
- 알림/이벤트 토픽: 3개. 향후 `concurrency=3`으로 소비 병렬화 가능. 파티션 수보다 consumer thread가 많아도 의미 없음.
- DLQ 토픽: 1개. DLQ는 처리량보다 보존이 목적. 단순하게 유지.

### 보존 기간 설정

```bash
BROKER=<broker-ip>:9092

# 주요 토픽: 7일 보존
for TOPIC in evt.notification.dispatch.v1 evt.user-activity.s3-ingest.v1 domain.group.member-joined evt.search.completed.v1; do
  kafka-configs --bootstrap-server $BROKER \
    --alter --entity-type topics --entity-name $TOPIC \
    --add-config retention.ms=604800000   # 7일
done

# DLQ 토픽: 30일 보존 (원인 분석을 위해 더 오래 보존)
for TOPIC in evt.notification.dispatch.v1.dlq evt.user-activity.s3-ingest.v1.dlq domain.group.member-joined.dlq evt.search.completed.v1.dlq; do
  kafka-configs --bootstrap-server $BROKER \
    --alter --entity-type topics --entity-name $TOPIC \
    --add-config retention.ms=2592000000  # 30일
done
```

---

## 7. IAM 및 S3 권한

### S3 버킷 생성

```bash
aws s3api create-bucket \
  --bucket tasteam-analytics-prod \
  --region ap-northeast-2 \
  --create-bucket-configuration LocationConstraint=ap-northeast-2

# 버전 관리 (선택, 권장)
aws s3api put-bucket-versioning \
  --bucket tasteam-analytics-prod \
  --versioning-configuration Status=Enabled

# 퍼블릭 액세스 차단 (필수)
aws s3api put-public-access-block \
  --bucket tasteam-analytics-prod \
  --public-access-block-configuration \
    BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

### Kafka Connect EC2 IAM 정책

Kafka Connect EC2에 아래 정책을 가진 인스턴스 프로파일(IAM Role)을 붙인다.
**환경변수로 AWS 자격증명을 넘기는 방식보다 인스턴스 프로파일이 보안 측면에서 훨씬 안전하다.** 자격증명이 로그에 노출될 위험이 없다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "S3SinkConnectorAccess",
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:ListBucket",
        "s3:DeleteObject",
        "s3:AbortMultipartUpload",
        "s3:ListMultipartUploadParts"
      ],
      "Resource": [
        "arn:aws:s3:::tasteam-analytics-prod",
        "arn:aws:s3:::tasteam-analytics-prod/*"
      ]
    }
  ]
}
```

**각 권한이 필요한 이유**:
- `s3:PutObject`: 이벤트 파일 저장
- `s3:GetObject`: 기존 파일 확인 (재처리 시)
- `s3:ListBucket`: 파티션 디렉토리 목록 확인
- `s3:DeleteObject`: 실패한 부분 파일 정리
- `s3:AbortMultipartUpload`, `s3:ListMultipartUploadParts`: 대용량 파일의 멀티파트 업로드

> 인스턴스 프로파일 사용 시 `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` 환경변수를 Connect에 설정하지 않아도 된다. S3 Sink Connector는 AWS SDK DefaultCredentialChain을 통해 인스턴스 메타데이터에서 자동으로 자격증명을 가져온다.

---

## 8. BE 서버 환경변수 설정

BE 앱을 배포할 때 아래 환경변수를 설정한다. ECS Task Definition, EC2 `.env` 파일, AWS Secrets Manager 등 어느 방식으로든 주입 가능.

```bash
# ── 메시지 큐 활성화 ─────────────────────────────────────────
MQ_ENABLED=true
MQ_PROVIDER=kafka
# MQ_PROVIDER=none 이면 Kafka 관련 코드가 전혀 실행되지 않는다.
# Redis Streams로 롤백하려면 MQ_PROVIDER=redis-stream.

# ── 브로커 연결 ──────────────────────────────────────────────
KAFKA_BOOTSTRAP_SERVERS=<broker-ip>:9092
# 멀티 브로커: <broker1-ip>:9092,<broker2-ip>:9092
# BE 앱이 여러 브로커를 알고 있으면 한 브로커 장애 시 자동 페일오버.

KAFKA_CLIENT_ID=tasteam-api
# 브로커 로그에서 이 앱을 식별하는 이름.

# ── Kafka Connect 연결 ───────────────────────────────────────
KAFKA_CONNECT_URL=http://<connect-private-ip>:8083
KAFKA_CONNECT_CONNECTOR_AUTO_REGISTER=true
# true: 앱 시작 시 S3 Sink 커넥터가 없으면 자동 등록, 있으면 설정 업데이트.
# false: 커넥터를 수동으로 관리. 커넥터 설정 변경 시 REST API로 직접 처리.
# 첫 배포 시 true 권장. 이후 안정화되면 false로 전환해도 됨.

# ── 알림 토픽 ────────────────────────────────────────────────
NOTIFICATION_MQ_TOPIC=evt.notification.dispatch.v1
NOTIFICATION_MQ_CONSUMER_GROUP=cg.notification.processor.v1
NOTIFICATION_MQ_DLQ_TOPIC=evt.notification.dispatch.v1.dlq

# ── 사용자 행동 이벤트 토픽 ──────────────────────────────────
USER_ACTIVITY_S3_INGEST_MQ_TOPIC=evt.user-activity.s3-ingest.v1
USER_ACTIVITY_S3_INGEST_MQ_DLQ_TOPIC=evt.user-activity.s3-ingest.v1.dlq

# ── S3 ───────────────────────────────────────────────────────
ANALYTICS_S3_BUCKET=tasteam-analytics-prod
AWS_REGION=ap-northeast-2

# ── Producer 설정 (기본값 사용 권장) ────────────────────────
KAFKA_PRODUCER_ACKS=all
# all: 모든 ISR(In-Sync Replica) 브로커가 확인 후 성공 반환.
# 데이터 유실 없음. 단일 브로커에서도 동일하게 동작 (ISR=1이면 자신만).

KAFKA_PRODUCER_RETRIES=3
KAFKA_PRODUCER_BATCH_SIZE=16384
KAFKA_PRODUCER_LINGER_MS=5
KAFKA_PRODUCER_SEND_TIMEOUT_MILLIS=5000
KAFKA_TX_ID_PREFIX=tasteam-tx-
# 이 prefix에 BE 앱이 자동으로 HOSTNAME 환경변수 값을 붙인다.
# ECS: tasteam-tx-<task-id>-
# EC2: tasteam-tx-<ip-10-0-1-5>-
# 이 자동 suffix 덕분에 멀티 인스턴스에서 transactional.id 충돌이 없다.
# (P2 트러블슈팅 참고)

# ── Consumer 설정 ────────────────────────────────────────────
KAFKA_CONSUMER_CONCURRENCY=1
# concurrency=1: 파티션 1개를 1개 스레드가 처리.
# concurrency=3 + 파티션 3개: 최대 3개 메시지를 동시 처리.
# 알림량이 적을 때는 1로 시작하고, Consumer Lag이 지속적으로 쌓이면 늘린다.

KAFKA_CONSUMER_MAX_POLL_RECORDS=50
# 한 번 poll에서 가져오는 최대 메시지 수.
# FCM/SES 호출 비용을 고려해 500에서 50으로 줄였다.
# (P4 트러블슈팅 참고)

KAFKA_CONSUMER_SESSION_TIMEOUT_MS=30000
# 브로커가 Consumer 사망 판단 기준. 30초.
# GC pause나 일시적 네트워크 지연에 충분한 여유. (P5 참고)

KAFKA_CONSUMER_HEARTBEAT_INTERVAL_MS=10000
# Heartbeat 전송 주기. session.timeout / 3 이하여야 함. (P5 참고)

KAFKA_CONSUMER_MAX_POLL_INTERVAL_MS=300000
# 메시지 처리 최대 허용 시간. 5분. (P5 참고)

KAFKA_CONSUMER_PARTITION_ASSIGNMENT_STRATEGY=org.apache.kafka.clients.consumer.CooperativeStickyAssignor
# 인스턴스 추가/제거 시 전체 처리 중단 없이 점진적 재배정.
# (P3 트러블슈팅 참고)
```

---

## 9. 모니터링 구성

모니터링은 세 종류의 Exporter로 구성한다. 각각 역할이 다르다.

| Exporter | 포트 | 역할 |
|---------|------|------|
| kafka-jmx-exporter | 7071 | 브로커 내부 JVM 상태, 요청 지연, 복제 상태 |
| connect-jmx-exporter | 7072 | Connect 태스크 상태, S3 업로드 지연 |
| kafka-exporter | 9308 | 토픽 오프셋, 컨슈머 그룹 Lag (가장 중요) |

### docker-compose 예시 (모니터링 서버별 배포)

```yaml
services:
  kafka-jmx-exporter:
    image: bitnami/jmx-exporter:latest
    command:
      - "7071"
      - /etc/jmx-exporter/config.yml
    volumes:
      - ./kafka-broker.yml:/etc/jmx-exporter/config.yml:ro
    # BE 레포의 docker/jmx-exporter/kafka-broker.yml 사용

  connect-jmx-exporter:
    image: bitnami/jmx-exporter:latest
    command:
      - "7072"
      - /etc/jmx-exporter/config.yml
    volumes:
      - ./kafka-connect.yml:/etc/jmx-exporter/config.yml:ro
    # BE 레포의 docker/jmx-exporter/kafka-connect.yml 사용

  kafka-exporter:
    image: danielqsj/kafka-exporter:latest
    command:
      - --kafka.server=<broker-ip>:9092
      - --kafka.version=3.6.0
      - --web.listen-address=:9308
    # 멀티 브로커: --kafka.server=broker1:9092 --kafka.server=broker2:9092
```

### 핵심 모니터링 지표

**Consumer Lag** (가장 중요):

```promql
# 알림 컨슈머 그룹 Lag
kafka_consumergroup_group_lag{groupname="cg.notification.processor.v1"}

# S3 Sink 컨슈머 그룹 Lag
kafka_consumergroup_group_lag{groupname="cg.user-activity.s3-ingest.v1"}
```

Lag이 지속적으로 증가하면 Consumer가 따라가지 못하는 것. 원인:
1. BE 앱 인스턴스 중 Consumer가 비정상 (로그 확인)
2. FCM/SES 외부 API 응답 지연 (처리 속도 저하)
3. 메시지 발행 속도가 처리 속도보다 빠름 → `KAFKA_CONSUMER_CONCURRENCY` 증가 고려

**DLQ 증가** (데이터 유실 신호):

```promql
# DLQ 오프셋 증가율 (5분 기준)
rate(kafka_topic_partition_current_offset{topic=~".*\\.dlq"}[5m]) > 0
```

DLQ에 메시지가 쌓이면 BE 팀에 즉시 알려야 한다. 처리 실패 원인이 있다.

**Connect 태스크 상태**:

```promql
kafka_connect_connector_task_running_ratio{connector="user-activity-s3-sink"} < 1
```

태스크가 RUNNING이 아니면 S3 적재가 중단된 것.

### 알림 규칙 (Prometheus AlertManager)

```yaml
groups:
  - name: kafka-alerts
    rules:
      - alert: KafkaConsumerLagHigh
        expr: kafka_consumergroup_group_lag{groupname="cg.notification.processor.v1"} > 1000
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "알림 Consumer Lag 과다"
          description: "cg.notification.processor.v1 Lag이 5분간 1000 초과"

      - alert: KafkaDLQMessageReceived
        expr: rate(kafka_topic_partition_current_offset{topic=~".*\\.dlq"}[5m]) > 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "DLQ 메시지 발생"
          description: "{{ $labels.topic }} DLQ에 메시지가 쌓이고 있음"

      - alert: KafkaConnectTaskFailed
        expr: kafka_connect_connector_task_running_ratio < 1
        for: 2m
        labels:
          severity: critical
        annotations:
          summary: "Kafka Connect 태스크 실패"
          description: "S3 Sink 커넥터 태스크가 비정상 상태"
```

---

## 10. 구축 체크리스트

### Phase 1: 인프라 준비

```
[ ] VPC Private Subnet에 EC2 인스턴스 기동
    - 단일: Kafka 1대 + Connect 1대
    - 멀티: Controller 1대 + Broker 2대 + Connect 1대

[ ] Security Group 설정
    - sg-kafka-broker (또는 sg-kafka-controller, sg-kafka-broker 분리)
    - sg-kafka-connect
    - 포트 정책: 이 문서 섹션 3 참조

[ ] EBS 볼륨 마운트
    - Broker: /var/lib/kafka/data → gp3 50GB (단일) / 100GB (멀티)
    - Connect: /var/lib/kafka-connect → gp3 20GB

[ ] S3 버킷 생성
    - tasteam-analytics-prod
    - 퍼블릭 액세스 차단 확인

[ ] IAM 인스턴스 프로파일 생성 및 Connect EC2에 연결
    - S3SinkConnectorAccess 정책 (섹션 7 참조)

[ ] CLUSTER_ID 생성 (새로 생성, 로컬 값 재사용 금지)
    - 생성값을 모든 Kafka 노드 환경변수에 동일하게 설정
```

### Phase 2: Kafka 구동

```
[ ] Kafka 컨테이너 기동 (이미지: confluentinc/cp-kafka:7.6.1)
    - 환경변수: 섹션 4 참조
    - 멀티: Controller 먼저, 이후 Broker들 순서로 기동

[ ] 브로커 헬스체크 확인 (약 30초 대기)
    kafka-topics --bootstrap-server <broker>:9092 --list
    → 에러 없이 빈 목록이 출력되면 정상

[ ] 토픽 생성 (섹션 6의 모든 명령 실행)
    - 8개 토픽 모두 생성
    - 토픽 목록 재확인

[ ] 보존 기간 설정 (섹션 6 하단 명령 실행)
```

### Phase 3: Kafka Connect 구동

```
[ ] tasteam-kafka-connect 이미지 빌드 및 ECR 푸시 (섹션 5 참조)

[ ] Connect 컨테이너 기동
    - 환경변수: 섹션 5 참조

[ ] Connect 헬스체크 확인 (약 60초 대기, Connect 시작이 느림)
    curl http://<connect>:8083/connectors
    → [] 빈 배열이 반환되면 정상

[ ] Connect 내부 토픽 자동 생성 확인
    kafka-topics --bootstrap-server <broker>:9092 --list | grep tasteam.connect
    → tasteam.connect.configs, tasteam.connect.offsets, tasteam.connect.status 확인
```

### Phase 4: BE 앱 배포

```
[ ] BE 앱 환경변수 설정 (섹션 8 참조)
    - MQ_ENABLED=true
    - MQ_PROVIDER=kafka
    - KAFKA_BOOTSTRAP_SERVERS
    - KAFKA_CONNECT_URL
    - KAFKA_CONNECT_CONNECTOR_AUTO_REGISTER=true
    - 나머지 환경변수 전체

[ ] BE 앱 배포

[ ] 앱 기동 로그 확인
    → "알림 메시지큐 구독 등록 완료. topic=evt.notification.dispatch.v1" 로그 확인
    → "Kafka transactionIdPrefix 설정. prefix=tasteam-tx-<hostname>-" 로그 확인
    → "Kafka Connect 커넥터 등록 완료" (또는 "업데이트 완료") 로그 확인

[ ] S3 Sink 커넥터 등록 확인
    curl http://<connect>:8083/connectors
    → ["user-activity-s3-sink"] 반환 확인

    curl http://<connect>:8083/connectors/user-activity-s3-sink/status
    → "state": "RUNNING" 확인
```

### Phase 5: E2E 검증

```
[ ] 알림 파이프라인 테스트
    - 그룹 가입 등 알림 트리거 이벤트 발생
    - FCM/이메일/웹 알림 수신 확인
    - DLQ 토픽에 메시지 없음 확인:
      kafka-consumer-groups --bootstrap-server <broker>:9092 \
        --group cg.notification.processor.v1 --describe

[ ] S3 적재 파이프라인 테스트
    - 추천/검색 API 호출 (사용자 행동 이벤트 발생)
    - 약 10~30초 후 S3 경로 확인:
      aws s3 ls s3://tasteam-analytics-prod/raw/events/dt=$(date +%Y-%m-%d)/
    - JSON 파일이 생성됐는지 확인

[ ] Consumer Group 오프셋 정상 확인
    kafka-consumer-groups --bootstrap-server <broker>:9092 \
      --group cg.notification.processor.v1 --describe
    → LAG 열이 0 또는 낮은 수치

[ ] 모니터링 대시보드 확인 (Prometheus/Grafana 연동 시)
    - kafka_consumergroup_group_lag 정상 범위
    - DLQ rate = 0
```

---

## 11. 장애 대응 가이드

### 시나리오 1: 알림이 전달되지 않음

```bash
# 1. Consumer Group 상태 확인
kafka-consumer-groups --bootstrap-server <broker>:9092 \
  --group cg.notification.processor.v1 --describe

# CONSUMER-ID가 없으면 Consumer가 연결되지 않은 것
# → BE 앱 로그에서 "알림 메시지큐 구독 등록 완료" 로그 없는지 확인
# → MQ_ENABLED, MQ_PROVIDER 환경변수 재확인

# 2. DLQ 메시지 확인
kafka-console-consumer --bootstrap-server <broker>:9092 \
  --topic evt.notification.dispatch.v1.dlq \
  --from-beginning --max-messages 10
# → DLQ에 메시지가 있으면 처리 실패 내용 확인 후 BE 팀에 전달
```

### 시나리오 2: S3에 데이터가 쌓이지 않음

```bash
# 1. Connect 태스크 상태 확인
curl http://<connect>:8083/connectors/user-activity-s3-sink/status | python3 -m json.tool

# "state": "FAILED"면 에러 메시지 확인
# 주로: S3 권한 없음, 버킷 이름 오타, 네트워크 문제

# 2. 태스크 재시작
curl -X POST http://<connect>:8083/connectors/user-activity-s3-sink/tasks/0/restart

# 3. 커넥터 재시작 (전체)
curl -X POST http://<connect>:8083/connectors/user-activity-s3-sink/restart
```

### 시나리오 3: Kafka 브로커 재시작 후 복구

```bash
# 1. 브로커 기동 후 헬스체크 (완전히 기동까지 30초~1분)
kafka-topics --bootstrap-server <broker>:9092 --list

# 2. 컨슈머 그룹 Lag 확인 (브로커 다운 동안 쌓인 메시지)
kafka-consumer-groups --bootstrap-server <broker>:9092 --all-groups --describe

# 3. Lag이 매우 크면 BE 팀에 알림 (재처리 필요 여부 협의)

# 4. Connect 커넥터가 RUNNING인지 확인
curl http://<connect>:8083/connectors/user-activity-s3-sink/status
```

### 시나리오 4: transactionIdPrefix 관련 에러 (ProducerFencedException)

BE 앱 로그에 `ProducerFencedException`이 보이면 두 인스턴스가 동일한 `transactional.id`를 사용한 것.

```bash
# 증상 확인
# 로그: "Producer attempted an operation with an old epoch"

# 원인: HOSTNAME 환경변수 미설정 또는 동일한 HOSTNAME 두 인스턴스가 사용
# 확인: 두 BE 인스턴스의 로그에서 "Kafka transactionIdPrefix 설정" 로그 비교
# → prefix가 동일하면 문제

# 해결: 각 인스턴스의 HOSTNAME 환경변수가 유일한지 확인
# ECS: 태스크 ID가 자동으로 HOSTNAME 됨 (자동 해결)
# EC2: hostname -s 로 호스트명 확인
```

### 시나리오 5: Rebalance가 자주 발생함

```bash
# 증상: Kafka 브로커 로그에 "Rebalance" 빈번
# 원인 1: session.timeout.ms가 너무 짧아 GC pause 시 오탐
# 원인 2: max.poll.interval.ms 초과 (처리가 너무 느림)

# Consumer 설정 확인 (BE 앱 기동 로그)
# "ConsumerConfig values: session.timeout.ms = 30000" 확인

# session.timeout.ms 늘리기 (임시 조치)
KAFKA_CONSUMER_SESSION_TIMEOUT_MS=45000

# max.poll.interval.ms 초과 에러면
KAFKA_CONSUMER_MAX_POLL_RECORDS=10  # 더 줄여서 처리 시간 단축
```

---

## 관련 문서

- [[Kafka] Consumer 클러스터링 Phase 1 — 최소 요건]([Kafka]-Consumer-클러스터링-Phase1-최소-요건)
- [[Troubleshooting] P1 — Kafka Consumer Kafka 조건 누락]([Troubleshooting]-P1-Kafka-Consumer-Kafka-조건-누락)
- [[Troubleshooting] P2 — transactionIdPrefix 멀티 인스턴스 충돌]([Troubleshooting]-P2-Kafka-transactionIdPrefix-멀티인스턴스-충돌)
- [[Troubleshooting] P3 — CooperativeStickyAssignor 미설정]([Troubleshooting]-P3-Kafka-CooperativeStickyAssignor-미설정)
- [[Troubleshooting] P4 — max.poll.records 과다 설정]([Troubleshooting]-P4-Kafka-max-poll-records-과다-설정)
- [[Troubleshooting] P5 — Session/Heartbeat/MaxPollInterval 미설정]([Troubleshooting]-P5-Kafka-Session-Heartbeat-MaxPollInterval-미설정)
- [[BE] Kafka & Kafka Connect 모니터링 설계]([BE]-Kafka---Kafka-Connect-모니터링-설계)
- [[BE] 사용자 이벤트 Kafka → S3 적재 파이프라인 설계]([BE]-사용자-이벤트-Kafka-→-S3-적재-파이프라인-설계)
