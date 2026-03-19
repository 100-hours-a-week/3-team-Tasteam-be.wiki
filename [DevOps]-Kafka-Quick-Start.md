# [DevOps] Kafka Quick Start

> 이유 설명 없이 순서대로 따라가는 버전.
> 설정 배경이 필요하면 → [[DevOps] Kafka 최소 운용 인프라 구축 가이드]([DevOps]-Kafka-최소-운용-인프라-구축-가이드)

---

### Step 1 — CLUSTER_ID 생성

```bash
kafka-storage random-uuid
# 출력값을 메모해둔다. 이후 모든 Kafka 노드에 동일값 사용.
```

---

### Step 2 — EC2 기동

**단일 브로커** (개발/스테이징):

| 역할 | 타입 | EBS |
|------|------|-----|
| Kafka Broker | t3.medium | gp3 50GB |
| Kafka Connect | t3.medium | gp3 20GB |

**멀티 브로커** (프로덕션 권장):

| 역할 | 타입 | EBS | 수량 |
|------|------|-----|------|
| KRaft Controller | t3.small | gp3 20GB | 1 |
| Kafka Broker | t3.medium | gp3 100GB | 2 |
| Kafka Connect | t3.medium | gp3 20GB | 1 |

---

### Step 3 — Security Group

| SG | 포트 | 허용 소스 |
|----|------|----------|
| sg-kafka-broker | 9092 | sg-be-app, sg-kafka-connect, sg-kafka-broker |
| sg-kafka-broker | 9093 | sg-kafka-broker, sg-kafka-controller |
| sg-kafka-broker | 9101 | sg-monitoring |
| sg-kafka-connect | 8083 | sg-be-app |
| sg-kafka-connect | 9102 | sg-monitoring |

---

### Step 4 — Kafka 브로커 기동

**단일 브로커** 환경변수:

```bash
KAFKA_NODE_ID=1
KAFKA_PROCESS_ROLES=broker,controller
KAFKA_LISTENERS=PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://<broker-private-ip>:9092
KAFKA_LISTENER_SECURITY_PROTOCOL_MAP=PLAINTEXT:PLAINTEXT,CONTROLLER:PLAINTEXT
KAFKA_CONTROLLER_LISTENER_NAMES=CONTROLLER
KAFKA_INTER_BROKER_LISTENER_NAME=PLAINTEXT
KAFKA_CONTROLLER_QUORUM_VOTERS=1@<broker-ip>:9093
KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=1
KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR=1
KAFKA_TRANSACTION_STATE_LOG_MIN_ISR=1
KAFKA_AUTO_CREATE_TOPICS_ENABLE=false
CLUSTER_ID=<Step 1에서 생성한 UUID>
KAFKA_HEAP_OPTS="-Xms2g -Xmx2g"
```

**멀티 브로커 — Controller** 환경변수:

```bash
KAFKA_NODE_ID=1
KAFKA_PROCESS_ROLES=controller
KAFKA_LISTENERS=CONTROLLER://0.0.0.0:9093
KAFKA_LISTENER_SECURITY_PROTOCOL_MAP=CONTROLLER:PLAINTEXT
KAFKA_CONTROLLER_LISTENER_NAMES=CONTROLLER
KAFKA_CONTROLLER_QUORUM_VOTERS=1@<controller-ip>:9093
CLUSTER_ID=<UUID>
```

**멀티 브로커 — Broker #1** 환경변수:

```bash
KAFKA_NODE_ID=2
KAFKA_PROCESS_ROLES=broker
KAFKA_LISTENERS=PLAINTEXT://0.0.0.0:9092,CONTROLLER://0.0.0.0:9093
KAFKA_ADVERTISED_LISTENERS=PLAINTEXT://<broker1-private-ip>:9092
KAFKA_LISTENER_SECURITY_PROTOCOL_MAP=PLAINTEXT:PLAINTEXT,CONTROLLER:PLAINTEXT
KAFKA_CONTROLLER_LISTENER_NAMES=CONTROLLER
KAFKA_INTER_BROKER_LISTENER_NAME=PLAINTEXT
KAFKA_CONTROLLER_QUORUM_VOTERS=1@<controller-ip>:9093
KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR=2
KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR=2
KAFKA_TRANSACTION_STATE_LOG_MIN_ISR=1
KAFKA_DEFAULT_REPLICATION_FACTOR=2
KAFKA_MIN_INSYNC_REPLICAS=1
KAFKA_AUTO_CREATE_TOPICS_ENABLE=false
CLUSTER_ID=<Controller와 동일한 UUID>
KAFKA_HEAP_OPTS="-Xms2g -Xmx2g"
```

> **Broker #2**: 위와 동일, `KAFKA_NODE_ID=3` + `KAFKA_ADVERTISED_LISTENERS`만 자신의 IP로 변경.

헬스체크:
```bash
kafka-topics --bootstrap-server <broker-ip>:9092 --list
# 에러 없이 빈 목록이 나오면 정상
```

---

### Step 5 — 토픽 생성

```bash
BROKER=<broker-ip>:9092
RF=1   # 멀티 브로커이면 2로 변경

for TOPIC in \
  evt.notification.dispatch.v1 \
  evt.user-activity.s3-ingest.v1 \
  domain.group.member-joined \
  evt.search.completed.v1; do
  kafka-topics --bootstrap-server $BROKER \
    --create --if-not-exists --topic $TOPIC \
    --partitions 3 --replication-factor $RF
done

for DLQ in \
  evt.notification.dispatch.v1.dlq \
  evt.user-activity.s3-ingest.v1.dlq \
  domain.group.member-joined.dlq \
  evt.search.completed.v1.dlq; do
  kafka-topics --bootstrap-server $BROKER \
    --create --if-not-exists --topic $DLQ \
    --partitions 1 --replication-factor $RF
done

kafka-topics --bootstrap-server $BROKER --list  # 8개 토픽 확인
```

---

### Step 6 — S3 버킷 생성 & IAM

```bash
aws s3api create-bucket \
  --bucket tasteam-analytics-prod \
  --region ap-northeast-2 \
  --create-bucket-configuration LocationConstraint=ap-northeast-2

aws s3api put-public-access-block \
  --bucket tasteam-analytics-prod \
  --public-access-block-configuration \
    BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true
```

Kafka Connect EC2에 아래 정책을 가진 IAM 인스턴스 프로파일 연결:

```json
{
  "Effect": "Allow",
  "Action": [
    "s3:PutObject", "s3:GetObject", "s3:ListBucket",
    "s3:DeleteObject", "s3:AbortMultipartUpload", "s3:ListMultipartUploadParts"
  ],
  "Resource": [
    "arn:aws:s3:::tasteam-analytics-prod",
    "arn:aws:s3:::tasteam-analytics-prod/*"
  ]
}
```

---

### Step 7 — Kafka Connect 이미지 빌드 & 기동

```bash
# BE 레포 루트에서 실행
docker build -f docker/kafka-connect/Dockerfile -t tasteam-kafka-connect:prod .

# ECR 푸시
aws ecr get-login-password --region ap-northeast-2 | \
  docker login --username AWS --password-stdin <ACCOUNT_ID>.dkr.ecr.ap-northeast-2.amazonaws.com
docker tag tasteam-kafka-connect:prod \
  <ACCOUNT_ID>.dkr.ecr.ap-northeast-2.amazonaws.com/tasteam-kafka-connect:prod
docker push \
  <ACCOUNT_ID>.dkr.ecr.ap-northeast-2.amazonaws.com/tasteam-kafka-connect:prod
```

Connect 컨테이너 환경변수:

```bash
CONNECT_BOOTSTRAP_SERVERS=<broker-ip>:9092       # 멀티: broker1-ip:9092,broker2-ip:9092
CONNECT_REST_PORT=8083
CONNECT_GROUP_ID=tasteam-connect-cluster
CONNECT_CONFIG_STORAGE_TOPIC=tasteam.connect.configs
CONNECT_OFFSET_STORAGE_TOPIC=tasteam.connect.offsets
CONNECT_STATUS_STORAGE_TOPIC=tasteam.connect.status
CONNECT_CONFIG_STORAGE_REPLICATION_FACTOR=1      # 멀티: 2
CONNECT_OFFSET_STORAGE_REPLICATION_FACTOR=1      # 멀티: 2
CONNECT_STATUS_STORAGE_REPLICATION_FACTOR=1      # 멀티: 2
CONNECT_KEY_CONVERTER=org.apache.kafka.connect.storage.StringConverter
CONNECT_VALUE_CONVERTER=org.apache.kafka.connect.json.JsonConverter
CONNECT_VALUE_CONVERTER_SCHEMAS_ENABLE=false
CONNECT_REST_ADVERTISED_HOST_NAME=<connect-private-ip>
CONNECT_PLUGIN_PATH=/usr/share/java,/usr/share/confluent-hub-components,/etc/kafka-connect/plugins
KAFKA_HEAP_OPTS="-Xms1g -Xmx1g"
```

헬스체크:
```bash
curl http://<connect-ip>:8083/connectors   # [] 반환되면 정상
```

---

### Step 8 — BE 서버 환경변수 설정

```bash
MQ_ENABLED=true
MQ_PROVIDER=kafka
KAFKA_BOOTSTRAP_SERVERS=<broker-ip>:9092          # 멀티: broker1-ip:9092,broker2-ip:9092
KAFKA_CLIENT_ID=tasteam-api
KAFKA_CONNECT_URL=http://<connect-ip>:8083
KAFKA_CONNECT_CONNECTOR_AUTO_REGISTER=true
NOTIFICATION_MQ_TOPIC=evt.notification.dispatch.v1
NOTIFICATION_MQ_CONSUMER_GROUP=cg.notification.processor.v1
NOTIFICATION_MQ_DLQ_TOPIC=evt.notification.dispatch.v1.dlq
USER_ACTIVITY_S3_INGEST_MQ_TOPIC=evt.user-activity.s3-ingest.v1
USER_ACTIVITY_S3_INGEST_MQ_DLQ_TOPIC=evt.user-activity.s3-ingest.v1.dlq
ANALYTICS_S3_BUCKET=tasteam-analytics-prod
AWS_REGION=ap-northeast-2
KAFKA_PRODUCER_ACKS=all
KAFKA_PRODUCER_RETRIES=3
KAFKA_TX_ID_PREFIX=tasteam-tx-
KAFKA_CONSUMER_CONCURRENCY=1
KAFKA_CONSUMER_MAX_POLL_RECORDS=50
KAFKA_CONSUMER_SESSION_TIMEOUT_MS=30000
KAFKA_CONSUMER_HEARTBEAT_INTERVAL_MS=10000
KAFKA_CONSUMER_MAX_POLL_INTERVAL_MS=300000
KAFKA_CONSUMER_PARTITION_ASSIGNMENT_STRATEGY=org.apache.kafka.clients.consumer.CooperativeStickyAssignor
```

---

### Step 9 — 배포 후 검증

```bash
# 1. BE 앱 로그에서 아래 2개 확인
# → "알림 메시지큐 구독 등록 완료. topic=evt.notification.dispatch.v1"
# → "Kafka transactionIdPrefix 설정. prefix=tasteam-tx-<hostname>-"

# 2. 커넥터 등록 확인
curl http://<connect-ip>:8083/connectors/user-activity-s3-sink/status
# → "state": "RUNNING"

# 3. Consumer Group Lag 확인
kafka-consumer-groups --bootstrap-server <broker>:9092 \
  --group cg.notification.processor.v1 --describe

# 4. S3 적재 확인 (사용자 이벤트 발생 후 10~30초 대기)
aws s3 ls s3://tasteam-analytics-prod/raw/events/dt=$(date +%Y-%m-%d)/
```
