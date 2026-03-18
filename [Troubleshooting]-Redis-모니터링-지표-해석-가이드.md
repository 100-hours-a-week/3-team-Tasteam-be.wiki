| 항목 | 내용 |
|---|---|
| 문서 제목 | Redis 모니터링 지표 해석 가이드 |
| 문서 식별자 | OB-002-01 |
| 문서 목적 | 해당 트러블슈팅 이슈의 원인과 해결 과정을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.06 |
| 최종 수정일 | 2026.03.06 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# Redis 모니터링 지표 해석 가이드

## 전제
- 첨부된 스크린샷 패널명은 Grafana 공개 템플릿 `Redis Dashboard for Prometheus Redis Exporter 1.x`(ID 763) 구성과 동일하다.
- `monitoring/redis-monito.json`의 패널 구조도 동일 기준으로 작성되어 있다.
- 아래 내용은 현재 대시보드 패널/쿼리 기준 해석 가이드다.

## 패널별로 무엇을 봐야 하는가
| 패널 | 사용 지표/쿼리(핵심) | 이렇게 해석 | 관측 가능한 문제 |
|---|---|---|---|
| Max Uptime | `max_over_time(redis_uptime_in_seconds)` | 값이 계속 증가하면 정상, 갑자기 작아지면 재시작/재배포/장애 전환 | Redis 프로세스 재시작, OOM 재기동, failover |
| Clients | `sum(redis_connected_clients)` | 완만한 범위 유지가 정상, 급증/급락은 연결 이상 신호 | 연결 누수, 트래픽 급증, 네트워크 단절 |
| Memory Usage | `redis_memory_used_bytes / redis_memory_max_bytes` | 70% 이내 안정권, 80% 경고, 90% 이상 위험 | 메모리 압박, eviction 임박, OOM 위험 |
| Total Commands / sec | `sum(rate(redis_commands_total[1m])) by (cmd)` | 총 처리량과 명령어 분포를 같이 본다 | 트래픽 급변, 특정 명령어 폭증, 비정상 패턴 |
| Hits / Misses per Sec | `irate(redis_keyspace_hits_total[5m])`, `irate(redis_keyspace_misses_total[5m])` | hit 우세가 정상, miss 급증은 캐시 효율 저하 | 캐시 스탬피드, TTL 정책 실패, 키 누락 |
| Total Memory Usage | `redis_memory_used_bytes`, `redis_memory_max_bytes` | used와 max 간 여유(headroom)를 확인 | 메모리 누수성 증가, maxmemory 설정 부적절 |
| Network I/O | `rate(redis_net_input_bytes_total[5m])`, `rate(redis_net_output_bytes_total[5m])` | 명령량 대비 I/O가 과도하면 비효율 가능성 | big key 전송, 네트워크 병목, 대량 재동기화 |
| Total Items per DB | `sum(redis_db_keys) by (db,instance)` | 키 수 추세를 본다(완만 증가/주기적 감소) | 키 폭증, TTL 누락, 배치 누적 오류 |
| Expiring vs Not-Expiring Keys | `redis_db_keys_expiring`, `redis_db_keys - redis_db_keys_expiring` | expiring 비중이 너무 낮으면 만료 정책 미흡 가능성 | TTL 미적용 데이터 누적, 장기 stale 위험 |
| Expired/Evicted Keys | `rate(redis_expired_keys_total[5m])`, `rate(redis_evicted_keys_total[5m])` | expired는 정책적 만료, evicted는 메모리 압박 신호 | eviction 폭증, 캐시 품질 하락, DB fallback 증가 |
| Connected/Blocked Clients | `redis_connected_clients`, `redis_blocked_clients` | blocked가 0에 가깝게 유지되어야 정상 | 느린 명령, 블로킹 연산, 서버 과부하 |
| Average Time Spent by Command / sec | `irate(redis_commands_duration_seconds_total[1m]) / irate(redis_commands_total[1m])` by `cmd` | 명령어별 평균 지연을 비교해 느린 명령 찾기 | 특정 명령 병목, 스크립트/집계 쿼리 지연 |
| Total Time Spent by Command / sec | `irate(redis_commands_duration_seconds_total[1m])` by `cmd` | 전체 시간 점유율이 큰 명령어를 우선 추적 | Redis CPU 점유 편중, 성능 저하 원인 명령 식별 |

## 문제별 관측 시그널(조합)
| 의심 문제 | 먼저 볼 패널/지표 | 같이 확인할 보조 지표 |
|---|---|---|
| 캐시 스탬피드 | Hits/Misses에서 miss 급증 | Total Commands/sec, DB read QPS, API p95 |
| hot key 만료/집중 | Total Commands/sec에서 특정 `cmd` 급증 + Hits/Misses 변동 | Average/Total Time Spent by Command, Network I/O |
| 메모리 압박 | Memory Usage 80%+ | Evicted Keys 발생 여부, used/max 격차 |
| TTL 정책 실패 | Expiring 비중 낮음, Total Items 지속 증가 | Hits/Misses 저하, stale 데이터 제보 |
| Redis 재시작/장애 전환 | Max Uptime 급락 | Clients 급락, Commands/sec 0 근접 |
| 블로킹 명령 문제 | Blocked Clients 상승 | Average Time Spent by Command 급증 |
| 키 폭증/누수 | Total Items per DB 가파른 증가 | Total Memory Usage 증가, evicted 증가 |
| 네트워크 병목 | Network I/O 급증/급락 | Timeout, Clients 변동, replication 지연 |

## 알람 기준(초안)
- `Memory Usage > 80%` 5분 지속: 경고, `> 90%` 5분 지속: 심각
- `rate(redis_evicted_keys_total[5m]) > 0` 10분 지속: 경고
- `miss ratio = misses / (hits + misses) > 0.2` 10분 지속: 경고
- `redis_blocked_clients > 0` 3분 지속: 경고
- `uptime reset`(Max Uptime 급락) 감지 시 즉시 이벤트 생성

## 운영 메모
- `Memory Usage`가 `∞`로 보이면 `redis_memory_max_bytes=0`(maxmemory 미설정) 가능성이 높다.
- 스크린샷처럼 `00:00` 전후로 다수 지표가 동시 0으로 떨어지면 재시작/재배포/수집 중단 이벤트와 시간축을 반드시 대조한다.

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.03.06 | Devon.woo - BE | 트러블슈팅 문서 작성 | - |
