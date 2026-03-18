| 항목 | 내용 |
|---|---|
| 문서 제목 | 메인 섹션 캐시 정교화 트러블슈팅 로그 (Round 3) |
| 문서 식별자 | AP-010-01 |
| 문서 목적 | 메인 섹션 캐시의 셀 크기, 거리 계산, TTL 정책을 조정한 이유와 검증 기준을 남긴다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.14 |
| 최종 수정일 | 2026.03.16 |
| 문서 버전 | v1.1 |

<br />

---

<br />

# 메인 섹션 캐시 정교화 트러블슈팅 로그 (Round 3)

> 작성일: 2026-03-14
> 대상 엔드포인트: `GET /api/v1/main/home`, `GET /api/v1/main/ai-recommend`
> 전편: [[Troubleshooting] 메인 API 성능 최적화 Round 2]([Troubleshooting]-메인-API-성능-최적화-Round-2)

## 1. 배경

Round 2에서 커넥션과 반경 확장 병목을 줄였지만,
Hot / New 섹션 캐시에는 아직 세 가지 문제가 남아 있었다.

| 문제 | 증상 |
|---|---|
| Geo 캐시 셀 크기 과대 | 같은 지역 재호출이어도 hit율 낮음 |
| 거리 계산 DB 부하 | geo 캐시 hit 후에도 거리 계산 SQL 반복 |
| 짧은 TTL과 동시 만료 | 5분 TTL + jitter 없음으로 stampede 위험 |

## 2. 분석

### 2.1 Geo 캐시 키가 너무 큼

기존 키:

```java
key = "T(String).format('%d_%d',
    T(java.lang.Math).round(#lat / 0.1),
    T(java.lang.Math).round(#lon / 0.1))"
```

- 0.1도는 대략 11km x 9km 셀이다.
- 실제 사용자는 같은 11km 셀 안에 있어도 동선이 너무 넓다.
- GPS 드리프트만으로도 셀 경계를 넘어 hit가 깨진다.

### 2.2 geo 캐시 hit 뒤에도 거리 계산 SQL이 남음

기존 흐름:

```text
fetchHotSectionByLocation
  -> fetchHotSectionIdsByLocation  (캐시 hit)
  -> findDistancesByIds            (매 요청 DB 실행)
```

ID 목록만 캐시했기 때문에 거리 계산은 여전히 매번 DB에서 했다.

### 2.3 TTL 5분과 동시 만료

기존 설정은 main 섹션 캐시 대부분이 5분 TTL이었다.
애플리케이션 기동 후 같은 시점에 만료가 겹치면 캐시 miss가 한 번에 몰린다.

## 3. 조치

### 3.1 Geo 캐시 키를 소수점 3자리 truncation으로 변경

```java
key = "T(String).format('%d_%d', (long)(#lat * 1000), (long)(#lon * 1000))"
```

| 항목 | 기존 | 변경 후 |
|---|---|---|
| 셀 크기 | 약 11km x 9km | 약 111m x 90m |
| 공유 범위 | 광역 셀 | 같은 블록 / 건물 수준 |
| 기대 hit 패턴 | 낮음 | 동일 장소 재방문 hit 증가 |

원본 좌표는 실제 DB 쿼리에 그대로 전달한다.
캐시 키만 양자화해서 hit율을 높인다.

### 3.2 음식점 좌표 캐시 + 앱 레이어 거리 계산

새 흐름:

```text
fetchHotSectionByLocation
  -> fetchHotSectionIdsByLocation     (geo 캐시)
  -> restaurant-location 캐시 조회
  -> missIds만 findLocationsByIds()
  -> GeoUtils.distanceMeter()로 거리 계산
```

좌표 조회 쿼리:

```sql
SELECT r.id AS id,
       r.name AS name,
       ST_Y(r.location::geometry) AS latitude,
       ST_X(r.location::geometry) AS longitude
FROM restaurant r
WHERE r.id IN (:ids)
```

의도:

- PostGIS `ST_Distance` 반복 호출 제거
- 캐시 워밍 후에는 DB 접근 없이 앱에서 거리 계산

### 3.3 TTL 상향과 Jitter 적용

```yaml
main-section-hot-all:
  ttl: ${LOCAL_CACHE_MAIN_SECTION_TTL:1h}
  jitter: ${LOCAL_CACHE_MAIN_SECTION_JITTER:30s}
```

- Hot / New 랭킹은 5분 단위로 급변하지 않는다.
- 1시간 TTL로도 실사용 신선도 문제는 크지 않다.
- `JitterExpiry`로 `[1h, 1h+30s]` 범위에 만료를 분산한다.

## 4. 변경 내용

### 4.1 변경 파일

| 파일 | 변경 내용 |
|---|---|
| `LocalCacheProperties.java` | `jitter`, `maximumSize` 필드 추가 |
| `JitterExpiry.java` | 항목별 TTL 분산 구현 |
| `LocalCacheConfig.java` | cache별 TTL / size 반영 |
| `application.yml` | main 섹션 TTL 1h + jitter 30s, `restaurant-location` 추가 |
| `RestaurantLocationProjection.java` | `(id, name, latitude, longitude)` projection |
| `RestaurantRepository.java` | `findLocationsByIds()` 추가 |
| `MainDataService.java` | geo 키 변경, 좌표 캐시 기반 거리 계산 |
| `LocalCacheMetricsBinder.java` | 관련 캐시 capacity / metrics 반영 |

### 4.2 캐시 구성

| 캐시 이름 | TTL | Jitter | maxSize | 저장 내용 |
|---|---|---|---|---|
| `main-section-hot-geo` | 1h | 30s | 1000 | `List<Long>` |
| `main-section-new-geo` | 1h | 30s | 1000 | `List<Long>` |
| `main-section-hot-all` | 1h | 30s | 1000 | `List<MainRestaurantDistanceProjection>` |
| `main-section-new-all` | 1h | 30s | 1000 | 동일 |
| `main-section-ai-all` | 1h | 30s | 1000 | 동일 |
| `restaurant-location` | 2h | 30s | 10000 | `CachedLocation(name, lat, lon)` |

### 4.3 메모리 예산

```text
restaurant-location
  maximumSize = 10000
  항목당 약 60~80B
  총 약 800KB 수준
```

Caffeine 로컬 캐시 기준으로 무리가 없는 수준이다.

## 5. 예상 효과

| 문제 | 기존 | 개선 후 기대 |
|---|---|---|
| Geo 캐시 hit율 | 셀 과대 / 경계 이탈 | 같은 장소 재방문 hit 증가 |
| 거리 계산 DB 쿼리 | 매 요청 `findDistancesByIds` | 워밍 후 DB 미접촉 |
| main 섹션 TTL | 5분 | 1시간 |
| 동시 만료 | 동일 시점 몰림 | 분산 만료 |
| 위치 캐시 miss | 없음 | `findLocationsByIds` 1회로 정리 |

## 6. 검증

### 6.1 기동 로그

```text
Registered custom cache 'main-section-hot-geo' TTL=PT1H jitter=PT30S maxSize=1000
Registered custom cache 'restaurant-location' TTL=PT2H jitter=PT30S maxSize=10000
```

### 6.2 Actuator 메트릭

```bash
curl http://localhost:8080/actuator/metrics/tasteam.cache.requests \
  --get --data-urlencode 'tag=cache:main-section-hot-geo' \
  --data-urlencode 'tag=result:hit'
```

```bash
curl http://localhost:8080/actuator/metrics/tasteam.cache.requests \
  --get --data-urlencode 'tag=cache:restaurant-location' \
  --data-urlencode 'tag=result:miss'
```

### 6.3 쿼리 감소 확인

```text
첫 호출
  -> findHotRestaurants + findLocationsByIds 발생

같은 3자리 좌표 두 번째 호출
  -> geo 캐시 hit
  -> restaurant-location hit
  -> Hibernate SQL 미발생 기대
```

### 6.4 Jitter 확인

```bash
curl http://localhost:8080/actuator/caches
```

캐시 등록 직후 expiry 시간이 항목마다 약간씩 다르게 잡히는지 본다.

### 상위/연관 문서

- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 7. 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.1 | 2026.03.16 | Devon.woo - BE | 메모리 예산, 예상 효과, Actuator / 쿼리 / Jitter 검증 절차 보강 | - |
| v1.0 | 2026.03.14 | Devon.woo - BE | 트러블슈팅 문서 작성 | - |
