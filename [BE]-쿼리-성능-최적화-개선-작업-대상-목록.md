| 항목 | 내용 |
|---|---|
| 문서 제목 | 쿼리 성능 최적화 개선 작업 대상 목록 |
| 문서 목적 | 주요 쿼리 병목 원인과 개선 방안을 팀이 빠르게 이해·적용하도록 정리한다 |
| 작성 및 관리 | Tasteam Team |
| 최초 작성일 | 2026.02.05 |
| 최종 수정일 | 2026.02.08 |
| 문서 버전 | v2.0 |

<br>

---

## 1. 부분 문자열 검색 시 인덱스 미사용 (lower() + LIKE '%keyword%' + OR)

### 문제 원인
- `lower()` 함수가 컬럼에 걸리면 일반 B-tree 인덱스를 사용하기 어렵다
- `LIKE '%키워드%'`는 앞에 와일드카드가 있어 인덱스 활용이 거의 불가능하다
- `OR` 조건은 스캔 범위를 더 넓혀, 테이블 전체를 읽는 계획이 선택될 가능성이 크다
- 데이터가 늘수록 전체 스캔 비용이 급격히 커진다

### 해결 방안
1. `pg_trgm`(트라이그램) 인덱스 도입 또는 FTS(Full-Text Search) 전환
2. 유지한다면 `lower(col)` 함수 인덱스 추가
3. 검색 정확도가 중요하면 컬럼별 분리 인덱스로 관리
4. 검색 구현을 한 곳으로 통합하면 최적화 관리가 쉬워진다

### 효과
- `pg_trgm`/FTS는 부분 매칭(`%keyword%`)도 인덱스로 처리할 수 있게 한다
- 함수 인덱스는 `lower(col)` 조건을 인덱스에서 직접 처리할 수 있게 한다
- 분리 인덱스는 특정 컬럼 검색에 더 효율적인 실행 계획을 선택하게 한다
- 구현 통합은 성능 정책 일관성을 보장한다

### 해당 쿼리

- **RestaurantRepository.searchByKeyword**
  - `lower(r.name) like %:keyword%`
  - `lower(r.fullAddress) like %:keyword%`
  - 두 조건을 `OR`로 결합
  - 키셋 페이징(`updated_at`, `id`)을 하더라도 이를 받쳐줄 복합 인덱스가 없으면 정렬 비용이 증가
  - 추가 개선: 키셋 페이징용 복합 인덱스 `(deleted_at, updated_at desc, id desc)` 추가

- **SearchQueryRepositoryImpl.searchRestaurantsByKeyword**
  - `r.name.lower().like("%" + keyword + "%")`
  - `r.fullAddress.lower().like("%" + keyword + "%")`
  - 위와 동일한 SQL 패턴이 생성되므로 동일한 문제 발생

- **GroupQueryRepositoryImpl.searchByKeyword**
  - `group.name.lower().like("%" + keyword + "%")`
  - `group.address.lower().like("%" + keyword + "%")`
  - `OR` 조건 결합

- **SubgroupRepository.searchSubgroupsByGroup, findMySubgroupsByGroup**
  - `s.name like %:keyword%` 검색
  - `memberCount` 정렬 + 커서 조건
  - 추가 개선: `(group_id, status, deleted_at, member_count desc, id asc)` 복합 인덱스 고려

---

## 2. 공간 함수(ST_Distance, ST_DWithin) 중복 계산 및 GiST 인덱스 부재

### 문제 원인
- `ST_Distance`는 계산 비용이 큰 함수로, SELECT/커서 비교에서 여러 번 계산되면 CPU 비용이 증가한다
- `ST_DWithin`은 GiST 인덱스가 없으면 거의 전체 스캔을 수행한다
- 카테고리 조인으로 같은 레스토랑이 여러 번 나타나면 정렬/중복 처리 비용이 커진다

### 해결 방안
1. `(location::geography)` GiST 인덱스 추가
2. LATERAL/CTE로 거리 1회 계산 후 재사용
3. 중복 가능성이 있으면 `DISTINCT ON (r.id)` 또는 `GROUP BY` 적용
4. 가능하면 `<->` 연산자 기반 KNN 정렬 검토

### 효과
- GiST 인덱스는 공간 검색 범위를 빠르게 줄여 I/O를 감소시킨다
- 거리 계산 1회로 CPU 비용을 줄인다
- 중복 제거는 정렬/전송 비용을 줄인다

### 해당 쿼리

- **RestaurantQueryRepositoryImpl.findRestaurantsWithDistance (2개 오버로드)**
  - `ST_Distance`가 SELECT/커서 비교에서 여러 번 계산됨
  - 카테고리 조인으로 중복 레스토랑 발생 가능
  - `ST_DWithin`이 `geography`에 적용됨(인덱스 없으면 전체 스캔)

- **RestaurantRepository.findNearbyRestaurants, findNewRestaurants**
  - `ST_DWithin`/`ST_Distance` 중복 계산
  - `created_at`/`id` 정렬
  - 추가 개선: `(deleted_at, created_at desc, id desc)` 복합 인덱스 추가

---

## 3. 런타임 집계(JOIN + COUNT + ORDER BY) 비용 과다

### 문제 원인
- 대형 테이블과 조인 후 집계하므로 스캔 비용이 증가한다
- `count`로 정렬하려면 집계 결과를 모두 만든 뒤 정렬해야 한다
- 결과적으로 큰 테이블에서 매우 무거운 쿼리가 된다

### 해결 방안
1. 사전 집계(물리화 뷰 또는 카운터 컬럼) 사용
2. 조인 대상 테이블에 적절한 인덱스 추가
3. 핫 경로에서는 `count` 정렬 대신 사전 집계 결과 사용

### 효과
- 사전 집계는 런타임 조인/집계를 제거해 응답 시간을 크게 단축한다
- 적절한 인덱스는 집계 갱신/조인 비용을 줄인다

### 해당 쿼리

- **RestaurantRepository.findHotRestaurants, findHotRestaurantsAll**
  - `left join review` + `count` + `order by count`
  - `group by r.id`
  - 추가 개선: `review(restaurant_id, deleted_at)` 인덱스 추가

---

## 4. 상관 서브쿼리(Correlated Subquery)로 인한 반복 집계

### 문제 원인
- 각 행마다 서브쿼리가 실행되는 형태라, 데이터가 많아질수록 반복 비용이 커진다
- 집계를 한 번만 하면 될 일을 여러 번 수행한다

### 해결 방안
1. 조인 + 그룹 집계로 변경
2. 사전 집계 컬럼/테이블 사용
3. 집계 대상 컬럼에 인덱스 추가

### 효과
- 한 번의 집계로 전체를 계산하므로 반복 비용이 제거된다
- 인덱스는 집계 대상 범위를 줄여준다

### 해당 쿼리

- **GroupMemberRepository.findMemberGroupDetailSummaries**
  - 멤버 수를 상관 서브쿼리로 row마다 계산
  - 추가 개선: `group_member(group_id, deleted_at)` 인덱스 확인

---

## 5. ORDER BY random()으로 인한 전체 정렬

### 문제 원인
- 모든 후보 행에 대해 난수를 생성하고 이를 기준으로 정렬한다
- 정렬은 전 행을 대상으로 수행되므로 데이터가 늘수록 O(N log N) 비용이 커진다
- 인덱스를 거의 활용하지 못한다

### 해결 방안
1. 랜덤 키 컬럼을 사전 생성하고 인덱스 추가
2. `TABLESAMPLE` 등 샘플링 방식 사용
3. 카운트 기반 랜덤 오프셋 방식 사용

### 효과
- 랜덤 키 컬럼 + 인덱스는 인덱스 스캔으로 빠르게 일부를 선택할 수 있다
- 샘플링은 전체 정렬 없이 일부 블록만 읽는다
- 랜덤 오프셋은 전체 정렬을 피하지만 정확한 균등 분포는 보장하지 않는다

### 해당 쿼리

- **RestaurantRepository.findRandomRestaurants**
  - `order by random()` + `limit`

---

## 6. 키셋 페이징/정렬용 복합 인덱스 부재

### 문제 원인
- 키셋 페이징을 하더라도 이를 받쳐줄 복합 인덱스가 없으면 정렬 비용이 증가한다
- 복합 인덱스가 없으면 정렬 비용이 증가한다

### 해결 방안
- 정렬/필터 조건에 맞는 복합 인덱스 추가

### 효과
- 정렬과 필터가 인덱스로 해결되어 페이지 탐색이 빨라진다
- 키셋 페이징 인덱스는 정렬을 줄이고 필요한 범위만 빠르게 탐색한다

### 해당 쿼리

- **MenuRepository.findByRestaurantIdOrderByNameWithCursor**
  - `(name, id)` 키셋 페이징 정렬
  - 추가 개선: `(restaurant_id, name, id)` 복합 인덱스 추가

- **RestaurantRepository.findAiRecommendRestaurants, findAiRecommendRestaurantsAll**
  - `ai_restaurant_review_analysis` 조인 후 `positive_review_ratio` 정렬
  - 정렬 인덱스가 없으면 풀 정렬이 발생
  - 추가 개선: `ai_restaurant_review_analysis(positive_review_ratio desc, restaurant_id)` 인덱스 추가, `restaurant(deleted_at)` 인덱스 확인

---

## 7. 대량 NOT IN 리스트 비교 비용

### 문제 원인
- 리스트가 크면 비교 비용이 커지고 실행 계획이 불리해진다
- NULL이 포함되면 결과가 예상과 다르게 나올 수 있다

### 해결 방안
1. `NOT EXISTS` + `unnest(:excludeIds)` 방식
2. 임시 테이블 사용
3. `excludeIds` 크기 제한 및 NULL 제거

### 효과
- `NOT EXISTS`는 실행 계획이 더 안정적이다
- `unnest`/임시 테이블은 대량 리스트 비교를 효율화한다

### 해당 쿼리

- **RestaurantRepository.find*All 계열의 `r.id not in (:excludeIds)`**
  - 대량 `NOT IN` 리스트

---

## 8. NULL 포함 범위 조건으로 인한 인덱스 비효율

### 문제 원인
- NULL 포함 범위 조건은 인덱스 선택이 어려워진다

### 해결 방안
1. 유효 기간을 항상 채우는 방식으로 정규화
2. 범위 조건에 맞는 복합 인덱스 추가

### 효과
- 범위 조건이 명확해져 인덱스를 더 잘 활용한다

### 해당 쿼리

- **RestaurantWeeklyScheduleRepository.findEffectiveSchedules**
  - `effectiveFrom`/`effectiveTo`가 NULL 허용인 범위 조건
  - 추가 개선: `(restaurant_id, day_of_week, effective_from, effective_to)` 인덱스 추가

---

## 요약

| 문제 유형 | 핵심 원인 | 주요 해결 방안 |
|---|---|---|
| 부분 문자열 검색 | `lower()` + `LIKE '%keyword%'` + `OR` | pg_trgm/FTS, 함수 인덱스 |
| 공간 함수 비효율 | ST_Distance 중복 계산, GiST 인덱스 부재 | GiST 인덱스, LATERAL/CTE, KNN 연산자 |
| 런타임 집계 비용 | JOIN + COUNT + ORDER BY | 사전 집계(물리화 뷰/카운터 컬럼) |
| 상관 서브쿼리 | row마다 서브쿼리 실행 | JOIN + GROUP BY 집계로 변경 |
| 랜덤 정렬 | ORDER BY random() | 랜덤 키 컬럼, TABLESAMPLE |
| 페이징/정렬 인덱스 부재 | 복합 인덱스 없음 | 정렬/필터 조건 복합 인덱스 |
| 대량 NOT IN | 리스트 비교 비용 | NOT EXISTS + unnest |
| NULL 범위 조건 | 인덱스 선택 어려움 | 정규화, 복합 인덱스 |

<br>

---

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.02.05 | devon.woo - Backend | 공통 템플릿 적용 및 내용 초안 작성 | - |
| v2.0 | 2026.02.08 | devon.woo - Backend | 문제-해결 방법 기준으로 문서 재구성 | - |
