# [BE] 병목/장애 예상지점 탐색 - DB 쿼리/인덱스

## 범위
- QueryDSL 구현체
- Native SQL 리포지토리
- Flyway 인덱스/확장 설정

## 후보 목록

### BTL-DB-001
1. BTL-ID: `BTL-DB-001`
2. 경로(Controller→Service→Repo/Infra): `SearchController -> SearchService -> SearchQueryRepositoryImpl.searchOneStep/searchTwoStep`
3. 병목 유형(DB/Txn/Async/Cache/IO): `DB`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/domain/search/repository/impl/SearchQueryRepositoryImpl.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `RDS Fetch data (SELECT)`, `RDS Temp File (Bytes)`, `RDS Cache Hit Rate`
6. 영향도(1~5): `5`
7. 발생 가능성(1~5): `4`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `40`
10. 권장 대응(즉시/차기스프린트/측정필수): `즉시`

### BTL-DB-002
1. BTL-ID: `BTL-DB-002`
2. 경로(Controller→Service→Repo/Infra): `RestaurantController -> RestaurantService.searchNearby* -> RestaurantQueryRepositoryImpl.findRestaurantsWithDistance`
3. 병목 유형(DB/Txn/Async/Cache/IO): `DB`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/domain/restaurant/repository/impl/RestaurantQueryRepositoryImpl.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `RDS QPS`, `RDS Fetch data (SELECT)`, `RDS Temp File (Bytes)`
6. 영향도(1~5): `5`
7. 발생 가능성(1~5): `4`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `40`
10. 권장 대응(즉시/차기스프린트/측정필수): `즉시`

### BTL-DB-003
1. BTL-ID: `BTL-DB-003`
2. 경로(Controller→Service→Repo/Infra): `Main API -> RestaurantRepository.findHotRestaurants/findHotRestaurantsAll`
3. 병목 유형(DB/Txn/Async/Cache/IO): `DB`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/domain/restaurant/repository/RestaurantRepository.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `RDS Fetch data (SELECT)`, `RDS QPS`, `RDS Temp File (Bytes)`
6. 영향도(1~5): `4`
7. 발생 가능성(1~5): `4`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `32`
10. 권장 대응(즉시/차기스프린트/측정필수): `차기스프린트`

### BTL-DB-004
1. BTL-ID: `BTL-DB-004`
2. 경로(Controller→Service→Repo/Infra): `Main API -> RestaurantRepository.findRandomRestaurants`
3. 병목 유형(DB/Txn/Async/Cache/IO): `DB`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/domain/restaurant/repository/RestaurantRepository.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `RDS Temp File (Bytes)`, `RDS QPS`
6. 영향도(1~5): `4`
7. 발생 가능성(1~5): `4`
8. 탐지 난이도(1~3): `1`
9. 우선순위 점수: `16`
10. 권장 대응(즉시/차기스프린트/측정필수): `측정필수`

### BTL-DB-005
1. BTL-ID: `BTL-DB-005`
2. 경로(Controller→Service→Repo/Infra): `Main API -> RestaurantRepository.find*All (NOT IN :excludeIds)`
3. 병목 유형(DB/Txn/Async/Cache/IO): `DB`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/domain/restaurant/repository/RestaurantRepository.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `RDS Fetch data (SELECT)`, `RDS Cache Hit Rate`
6. 영향도(1~5): `3`
7. 발생 가능성(1~5): `3`
8. 탐지 난이도(1~3): `2`
9. 우선순위 점수: `18`
10. 권장 대응(즉시/차기스프린트/측정필수): `측정필수`

### BTL-DB-006
1. BTL-ID: `BTL-DB-006`
2. 경로(Controller→Service→Repo/Infra): `RestaurantController -> RestaurantService.getRestaurantDetail -> RestaurantReadService.readRestaurantDetail`
3. 병목 유형(DB/Txn/Async/Cache/IO): `DB`
4. 근거 코드 위치: `app-api/src/main/java/com/tasteam/domain/restaurant/service/RestaurantReadService.java`
5. 관측 지표(Redis/RDS/Actuator 패널): `RDS QPS`, `RDS Fetch data (SELECT)`
6. 영향도(1~5): `3`
7. 발생 가능성(1~5): `4`
8. 탐지 난이도(1~3): `1`
9. 우선순위 점수: `12`
10. 권장 대응(즉시/차기스프린트/측정필수): `측정필수`

## 인덱스 정합 메모
- `V202602081030__add_hybrid_indexes_restaurant.sql`에서 `pg_trgm`, `gin(lower(name/full_address))`, `gist(location/geography(location))`는 이미 반영됨.
- 현재 쿼리 구조가 인덱스를 충분히 타는지 여부는 2차에서 `EXPLAIN ANALYZE`로 검증한다.

## 연계 문서
- [[BE]-쿼리-성능-최적화-개선-작업-대상-목록]([BE]-쿼리-성능-최적화-개선-작업-대상-목록)
