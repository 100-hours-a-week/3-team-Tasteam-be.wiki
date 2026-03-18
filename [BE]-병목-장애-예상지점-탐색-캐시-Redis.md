# [BE] 병목/장애 예상지점 탐색 - 캐시/Redis

## 범위
- Redis 키/자료구조 사용 코드
- RateLimiter Lua 실행 경로
- Local cache(Caffeine)와 Redis 역할 경계

## 후보 목록

### BTL-CACHE-001
1. BTL-ID: `BTL-CACHE-001`
2. 경로(Controller→Service→Repo/Infra): `GroupAuthService.sendGroupEmailVerification -> RedisRateLimiter.checkMailSend -> Lua eval`
3. 병목 유형(DB/Txn/Async/Cache/IO): `Cache`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/domain/group/service/GroupAuthService.java`, `app-api/src/main/java/com/tasteam/global/ratelimit/RedisRateLimiter.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `Redis Total Commands / sec`, `Redis Average Time Spent by Command / sec`, `Redis Connected/Blocked Clients`
6. 영향도(1~5): `4`
7. 발생 가능성(1~5): `4`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `32`
10. 권장 대응(즉시/차기스프린트/측정필수): `차기스프린트`

### BTL-CACHE-002
1. BTL-ID: `BTL-CACHE-002`
2. 경로(Controller→Service→Repo/Infra): `WebSocket session lifecycle -> ChatRoomPresenceRegistry -> Redis set/string 연산`
3. 병목 유형(DB/Txn/Async/Cache/IO): `Cache`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/domain/chat/presence/ChatRoomPresenceRegistry.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `Redis Total Items per DB`, `Redis Memory Usage`, `Redis Network I/O`
6. 영향도(1~5): `4`
7. 발생 가능성(1~5): `4`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `32`
10. 권장 대응(즉시/차기스프린트/측정필수): `차기스프린트`

### BTL-CACHE-003
1. BTL-ID: `BTL-CACHE-003`
2. 경로(Controller→Service→Repo/Infra): `ChatStreamSubscriber.recoverPendingMessages -> Redis Stream pending/claim/ack`
3. 병목 유형(DB/Txn/Async/Cache/IO): `Cache`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/domain/chat/stream/ChatStreamSubscriber.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `Redis Connected/Blocked Clients`, `Redis Total Time Spent by Command / sec`, `Redis Expired/Evicted Keys`
6. 영향도(1~5): `3`
7. 발생 가능성(1~5): `3`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `18`
10. 권장 대응(즉시/차기스프린트/측정필수): `측정필수`

### BTL-CACHE-004
1. BTL-ID: `BTL-CACHE-004`
2. 경로(Controller→Service→Repo/Infra): `FileService -> PresignedUrlCacheService(@Cacheable) -> StorageClient.createPresignedGetUrl`
3. 병목 유형(DB/Txn/Async/Cache/IO): `Cache`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/infra/storage/PresignedUrlCacheService.java`, `app-api/src/main/java/com/tasteam/global/config/LocalCacheConfig.java`, `app-api/src/main/resources/application.yml`
5. 관측 지표(Redis/RDS/Actuator 패널): `Actuator /caches`, `Redis Hits / Misses per Sec`, `Redis Network I/O`
6. 영향도(1~5): `4`
7. 발생 가능성(1~5): `3`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `24`
10. 권장 대응(즉시/차기스프린트/측정필수): `측정필수`

### BTL-CACHE-005
1. BTL-ID: `BTL-CACHE-005`
2. 경로(Controller→Service→Repo/Infra): `infra.redis.RedisClientImpl.keys(pattern)`
3. 병목 유형(DB/Txn/Async/Cache/IO): `Cache`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/infra/redis/RedisClientImpl.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `Redis Total Time Spent by Command / sec`, `Redis Connected/Blocked Clients`, `Redis CPU`
6. 영향도(1~5): `3`
7. 발생 가능성(1~5): `3`
8. 탐지 난이도(1~3): `3`
9. 우선순위 점수: `27`
10. 권장 대응(즉시/차기스프린트/측정필수): `차기스프린트`

## 패널 매핑 메모
- 명령 지연: `Average Time Spent by Command / sec`, `Total Time Spent by Command / sec`
- 키 폭증: `Total Items per DB`, `Expiring vs Not-Expiring Keys`
- 메모리 압박: `Memory Usage`, `Expired/Evicted Keys`
