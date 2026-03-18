# [BE] Redis 캐시 장애 패턴 모니터링 런북

## 범위
- 대상: Redis 캐시 운영 시 자주 만나는 장애/품질 이슈 50개
- 형식: 각 이슈를 한 줄로 `발생 원인·현상 / 모니터링 지표 / 간단 대응` 정리

## 이슈 목록
| 번호 | 문제 | 보통 발생 원인·현상 | 모니터링 지표(예시) | 간단 대응 |
|---|---|---|---|---|
| 1 | Cache Stampede(Dogpile) | 동일 키 TTL 만료 시 동시 미스가 몰려 DB 급증 | `keyspace_misses`, DB QPS, API p95/p99 | 단일 비행(single-flight) + jitter TTL + 백그라운드 재생성 |
| 2 | Cache Breakdown(Hot Key 만료) | 핫키 1개 만료로 원본 저장소가 순간 과부하 | 상위 키 요청 비중, 핫키 miss율, DB CPU | 핫키 사전 갱신(warm-up) + 더 긴 TTL + 논리 만료 |
| 3 | Cache Avalanche | 다수 키 TTL 동기 만료로 전 구간 미스 폭증 | `expired_keys`, `keyspace_misses`, DB 커넥션 사용률 | TTL 랜덤 분산 + 계층 캐시 + 서킷브레이커 |
| 4 | Cache Penetration | 존재하지 않는 키 반복 조회로 캐시 우회 | 404/empty 응답 QPS, miss 중 not-found 비율 | Bloom Filter + null 캐시(짧은 TTL) + 입력 검증 |
| 5 | Cold Start Herd | 재시작/배포 직후 캐시 비어 DB로 트래픽 직행 | 배포 직후 hit ratio 급락, DB read IOPS 급증 | 기동 시 프리워밍 + 점진 트래픽 유입 |
| 6 | Retry Storm | 타임아웃 후 재시도 중첩으로 Redis/DB 동시 악화 | 재시도 횟수, 타임아웃율, in-flight 요청 수 | 지수 백오프 + 재시도 상한 + 요청 코얼레싱 |
| 7 | Stale Data | 원본 변경 후 캐시 갱신 누락으로 구버전 응답 | 데이터 신선도 지연, 캐시-DB 값 불일치율 | 이벤트 기반 무효화 + 버전 필드 비교 |
| 8 | Read-after-write 불일치 | 쓰기 직후 읽기에서 이전 값 반환 | write 직후 stale read율, 사용자 재조회율 | write-through/우선 무효화 + 짧은 강제 bypass |
| 9 | Cache-Aside 삭제 실패 | DB 반영 성공 후 캐시 삭제 실패로 오래된 값 노출 | 캐시 삭제 에러 건수, update 후 stale 응답율 | 재시도 큐 + outbox 기반 무효화 + 알람 |
| 10 | 갱신 순서 역전 | 느린 요청이 늦게 도착해 최신 캐시를 덮어씀 | `updatedAt` 역행 건수, 버전 충돌 건수 | CAS(버전 비교) + 오래된 쓰기 거부 |
| 11 | 부분 무효화 누락 | 연관 키 일부만 삭제되어 화면/API 결과 불일치 | 연관 키 버전 불일치율, 도메인 정합성 체크 실패 | 키 태깅(tag) + fan-out 무효화 표준화 |
| 12 | Negative Cache 오염 | 없음(null) 캐시가 길어 생성된 데이터도 미존재로 응답 | null-hit 건수, null-hit 후 DB 존재 비율 | null TTL 단축 + 생성 이벤트 즉시 무효화 |
| 13 | 복제 지연(Replica Lag) | replica 읽기 시 최신 반영 지연으로 stale read | replication lag sec, `master_repl_offset` 차이 | 읽기 일관성 등급 분리 + 중요 조회는 primary |
| 14 | 직렬화 스키마 불일치 | 배포 버전 차이로 역직렬화 실패/의미 왜곡 | 역직렬화 예외 건수, fallback miss율 | 스키마 버전 키(prefix vN) + 점진 롤링 |
| 15 | 키 충돌 | 네임스페이스/버전 미분리로 타 도메인 값 덮어쓰기 | 동일 키 패턴 다중 서비스 접근 건수 | `service:domain:vN:id` 키 규약 강제 |
| 16 | 키 폭발(High Cardinality) | 사용자/쿼리별 키 무제한 생성으로 메모리 급증 | 키 개수 증가율, 메모리 증가 기울기 | 키 상한/샘플링 + TTL 의무화 |
| 17 | Big Key | 단일 키 값이 커서 GET/DEL/복제 시 지연 확대 | bigkey 탐지, command latency, 네트워크 대역폭 | 데이터 분할(shard field) + 페이징 저장 |
| 18 | Hot Key | 일부 키로 요청 편중되어 단일 샤드 병목 | 상위 1% 키 QPS 비중, 노드 CPU 편차 | 로컬 캐시 L1 + 키 복제/분산 + 읽기 스로틀 |
| 19 | TTL 설계 실패 | TTL 과대면 stale, 과소면 miss 폭증 | hit ratio, freshness SLA 위반율, DB fallback율 | 도메인별 TTL 정책표 + 주기적 재튜닝 |
| 20 | TTL 동기화 | 동일 TTL 배치 저장으로 같은 시각 만료 집중 | 만료 히스토그램 피크, 미스 피크 | TTL에 랜덤 jitter(예: ±20%) |
| 21 | 셔드 불균형 | 해시 분포 불량으로 일부 노드만 과부하 | 노드별 `ops/sec`, 메모리, 지연 편차 | 키 해시태그 재설계 + 리샤딩 |
| 22 | Cross-slot 제약 | 다중 키 연산이 슬롯 분산으로 실패/복잡화 | `CROSSSLOT` 에러, MOVED/ASK 빈도 | 같은 해시태그 사용 + 연산 단일키화 |
| 23 | TTL 누락 누적 | 만료 없는 키가 누적되어 maxmemory 도달 | no-expire 키 비율, `used_memory` 추세 | TTL 기본값 강제 + 무TTL 키 정리 배치 |
| 24 | Eviction 정책 부적합 | 워크로드와 정책 불일치로 중요한 키가 축출 | `evicted_keys`, 주요 키 miss율 | 정책 재선정(`allkeys-lfu` 등) + 메모리 증설 |
| 25 | Eviction Storm | 메모리 임계 구간에서 축출 연쇄 발생 | `evicted_keys` 급증, p99 지연 상승 | headroom 확보(20%+) + 조기 스케일아웃 |
| 26 | 메모리 파편화 | RSS 과대 사용으로 OOM 유사 상태 | `mem_fragmentation_ratio`, RSS-사용량 차이 | 재시작 창구 운영 + allocator/버전 튜닝 |
| 27 | Lazy Expire 잔존 | 만료 키 정리가 지연돼 메모리 즉시 반환 안 됨 | `expired_keys` 패턴, active expire CPU | active-expire 튜닝 + 주기 스캔 정리 |
| 28 | Fork COW 급증 | RDB/AOF rewrite 중 COW로 메모리 순간 폭증 | `latest_fork_usec`, rewrite 시 메모리 피크 | 여유 메모리 확보 + rewrite 시간 분산 |
| 29 | 블로킹 명령 사용 | `KEYS`/대형 `HGETALL`로 이벤트 루프 정체 | slowlog, command latency, `blocked_clients` | `SCAN` 전환 + 결과 페이징 |
| 30 | 긴 Lua 스크립트 | `EVAL` 장시간 점유로 전체 지연 전파 | slowlog 내 EVAL 비중, p99 지연 | 스크립트 분할 + 타임아웃/복잡도 제한 |
| 31 | 연결 풀 고갈 | 앱/Redis 커넥션 풀이 부족해 대기/타임아웃 | pool wait time, `connected_clients`, `rejected_connections` | 풀 크기 재산정 + 커넥션 재사용 최적화 |
| 32 | 직렬화·압축 오버헤드 | CPU를 직렬화가 소모해 캐시 이점 상쇄 | 앱 CPU, 직렬화 시간, Redis QPS 대비 처리량 | 포맷 단순화 + 선택적 압축 |
| 33 | 네트워크 지연·패킷 손실 | RTT/손실로 짧은 타임아웃이 연쇄 실패 유발 | RTT, timeout율, TCP retransmit | 타임아웃 재조정 + 네트워크 경로 점검 |
| 34 | 파이프라인 과사용 | 과도한 배치로 버퍼·메모리 스파이크 | 요청/응답 바이트, output buffer 사용량 | 배치 크기 상한 + chunk 전송 |
| 35 | AOF fsync 지연 | 디스크 I/O 병목으로 명령 처리 지연 | `aof_delayed_fsync`, 디스크 util, latency spike | 스토리지 성능 개선 + fsync 정책 조정 |
| 36 | SPOF(단일 인스턴스) | 단일 Redis 장애 시 캐시 기능 전체 중단 | 가용성 SLA, 다운타임, 에러율 | Sentinel/Cluster 이중화 |
| 37 | 비동기 복제 데이터 손실 | failover 시 최신 write 일부 유실 | failover 직후 write-loss 건수, offset gap | 중요 쓰기 동기화 강화(`WAIT`) + 재처리 큐 |
| 38 | Split-brain | 네트워크 분할로 이중 primary처럼 동작 | role 변동 이벤트, 상충 write 건수 | quorum 튜닝 + fencing token 적용 |
| 39 | Failover 순간 오류 | 전환 구간 연결 재수립 지연으로 오류 급증 | failover 이벤트 시점 5xx/timeout | 클라이언트 재연결 정책 + 짧은 보호 캐시 |
| 40 | Reshard/Migration 충격 | 슬롯 이동 중 리다이렉트 증가로 지연 | MOVED/ASK 비율, migration 중 p99 | 저부하 시간대 이동 + 점진 리밸런싱 |
| 41 | 분산락 오용 | 락 구현 부정확으로 중복 실행/데드락 | 동일 잡 중복 실행 건수, lock 잔존 시간 | `SET key val NX PX` + 토큰 검증 해제 |
| 42 | 락 만료 선행 | 작업 시간 > 락 TTL이라 동시 실행 발생 | 작업시간 분포 vs lock TTL, overlap 실행율 | lock 갱신(heartbeat) + TTL 재산정 |
| 43 | 잘못된 Unlock | 소유자 확인 없이 unlock해 타 작업 락 해제 | unlock 실패/오해제 건수 | Lua로 value 일치 시만 `DEL` |
| 44 | 카운터 경쟁 상태 | `INCR`와 `EXPIRE` 분리 호출로 TTL 누락 | TTL 없는 rate-limit 키 수, 한도 이상 허용율 | Lua 원자화(INCR+EXPIRE) |
| 45 | 고정 윈도우 버스트 | 윈도우 경계에서 허용량 2배 근접 버스트 | 경계 시점 요청 폭, 허용률 급변 | sliding window/token bucket 전환 |
| 46 | 보안 설정 미흡 | 외부 노출·약한 ACL/TLS 미사용으로 침해 위험 | 비인가 접속 시도, ACL deny 로그 | VPC 격리 + ACL 최소권한 + TLS |
| 47 | 민감정보 평문 저장 | PII/토큰 평문 캐시로 덤프·로그 유출 위험 | 민감 키 패턴 탐지, 접근 감사 로그 | 민감정보 비캐시 또는 암호화/마스킹 |
| 48 | 캐시 오염(Poisoning) | 검증 안 된 입력을 키/값에 사용해 오염 | 값 검증 실패율, 이상 키 패턴 증가 | 입력 정규화 + 스키마 검증 + 서명값 사용 |
| 49 | 관측성 부족 | 핵심 지표 부재로 이상 징후 조기 탐지 실패 | 대시보드/알람 커버리지, MTTD | 최소 SLI 세트 표준화 + 알람 룰 운영 |
| 50 | 운영 실수(FLUSH/대량삭제) | 수동 명령 오사용으로 광역 캐시 손실 | `cmdstat_flushall`, hit ratio 급락, 배포 이벤트 | 위험 명령 권한 분리 + 변경 승인 절차 |

## 기본 대시보드 지표
- Redis: `keyspace_hits`, `keyspace_misses`, hit ratio, `used_memory`, `evicted_keys`, `expired_keys`, `connected_clients`, `rejected_connections`, `blocked_clients`, `mem_fragmentation_ratio`, latency, `aof_delayed_fsync`, replication lag
- 애플리케이션: Redis 호출 p95/p99, timeout율, retry 횟수, fallback(DB) QPS, 5xx 비율
- 원본 저장소(DB): read QPS, CPU, connection usage, slow query 수

## 알람 시작점(초안)
- hit ratio 급락(예: 10분 이동평균이 기준 대비 20%p 하락)
- `evicted_keys`/`expired_keys` 급증과 API p99 동반 상승
- Redis timeout율 1% 초과 5분 지속
- replication lag 임계치(예: 2초) 초과 3분 지속
