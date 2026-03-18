| 항목 | 내용 |
|---|---|
| 문서 제목 | Reverse Geocode 엔드포인트 성능 개선 — Caffeine 캐시 + Virtual Thread |
| 문서 식별자 | - |
| 문서 목적 | `GET /api/v1/geocode/reverse`에서 발생한 중복 외부 호출과 스레드 점유 문제 대응 과정을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.09 |
| 최종 수정일 | 2026.03.16 |
| 문서 버전 | v1.1 |

<br />

---

<br />

# Reverse Geocode 엔드포인트 성능 개선 — Caffeine 캐시 + Virtual Thread

## 1. 요약

`GET /api/v1/geocode/reverse`는 Nominatim 외부 API를 동기 `RestClient`로 호출한다.
동일 좌표 요청이 반복되어도 외부 호출이 매번 발생했고, 응답 대기 동안 Tomcat 스레드가 block 됐다.

대응:

- Caffeine 캐시로 동일 좌표 재호출 제거
- Virtual Thread로 대기 중 carrier thread 반납

## 2. 상황

### 2.1 엔드포인트 흐름

```text
클라이언트
  -> GeocodeController
  -> GeocodeService
  -> NominatimClient (RestClient)
  -> Nominatim API
```

- `NominatimClient`는 동기 HTTP 호출이다.
- 응답 지연이 생기면 요청 스레드가 반환될 때까지 묶여 있다.
- 클라이언트 좌표는 소수점 3자리 수준으로 반복되는 경우가 많다.

### 2.2 확인된 병목

| 병목 | 설명 |
|---|---|
| 중복 외부 호출 | 동일 좌표에도 Nominatim 호출 반복 |
| 스레드 점유 | 동기 HTTP 대기 동안 Tomcat 스레드 점유 |

## 3. 목표

1. 동일 좌표 재호출 시 외부 API 호출 횟수 줄이기
2. 대기 중 요청 스레드 점유 줄이기
3. 기존 인프라와 설정을 최대한 재사용하기

### 3.1 검토한 대안

| 옵션 | 설명 | 결정 |
|---|---|---|
| Caffeine 캐시 | 기존 `LocalCacheConfig` 재사용 | 채택 |
| Redis 분산 캐시 | 다중 인스턴스 일관성 확보 | 단일 인스턴스 기준 보류 |
| WebClient 전환 | non-blocking 호출 | 코드 변경량이 커서 보류 |
| Virtual Thread | 설정만으로 blocking 대기 비용 완화 | 채택 |

## 4. 구현

### 4.1 `@Cacheable` 적용

```java
@Cacheable(cacheNames = "reverse-geocode", key = "T(String).format('%.3f_%.3f', #lat, #lon)")
public ReverseGeocodeResponse reverseGeocode(double lat, double lon) { ... }
```

### 4.2 캐시 키 설계

캐시 키는 `String.format("%.3f_%.3f", lat, lon)`으로 고정했다.

이유:

- `double` 값은 미세한 부동소수점 차이로 false miss가 날 수 있다.
- 클라이언트도 소수점 3자리 단위 좌표를 자주 보낸다.
- 실제 요청 패턴과 캐시 키 공간을 맞추는 편이 hit율이 높다.

별도 캐시 서비스 빈을 만들지 않은 이유:

- `GeocodeService.reverseGeocode()`는 public 메서드라 Spring AOP 프록시가 그대로 동작한다.
- self-invocation 문제가 없는 구조라 추가 분리가 필요하지 않았다.

### 4.3 TTL 등록

```yaml
tasteam:
  local-cache:
    ttl:
      presigned-url:
        ttl: ${LOCAL_CACHE_PRESIGNED_URL_TTL:240s}
      reverse-geocode:
        ttl: ${LOCAL_CACHE_REVERSE_GEOCODE_TTL:24h}
```

- 24시간 TTL을 기본값으로 둔다.
- 주소 정보는 단시간에 자주 바뀌는 데이터가 아니다.
- 운영 환경에서는 `LOCAL_CACHE_REVERSE_GEOCODE_TTL`로 조정할 수 있다.

### 4.4 Virtual Thread 활성화

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

- 설정 한 줄로 서버 전체 요청 처리 스레드를 virtual thread로 전환한다.
- 외부 API 대기 중 carrier thread를 반납할 수 있다.
- 기존 async executor들도 virtual thread 패턴을 사용 중이라 방향이 맞는다.

## 5. 결과

| 항목 | before | after |
|---|---|---|
| 동일 좌표 Nominatim 호출 | 매 요청마다 1회 | 최초 1회 후 캐시 재사용 |
| 대기 중 스레드 | Tomcat 스레드 block | carrier thread 반납 |
| 인프라 추가 | 별도 없음 | 기존 Caffeine 재사용 |

## 6. 한계와 후속 점검

### 6.1 한계

- Caffeine은 프로세스 로컬 캐시라 인스턴스가 늘면 각 인스턴스가 개별 워밍업된다.
- TTL 만료 전 주소 정보 변경은 바로 반영되지 않는다.
- `spring.threads.virtual.enabled`는 서버 전체 설정이라 호환성 점검이 필요하다.

### 6.2 후속 모니터링

1. `reverse-geocode` 캐시 hit / miss 비율 확인
2. 실제 좌표 패턴 기준 24시간 TTL 적정성 점검
3. 다중 인스턴스 전환 시 Redis 캐시 필요성 재검토

## 7. 적용 파일

- `app-api/src/main/java/com/tasteam/domain/location/service/GeocodeService.java`
- `app-api/src/main/resources/application.yml`

### 상위/연관 문서

- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 8. 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.1 | 2026.03.16 | Devon.woo - BE | 캐시 키 설계 근거, 대안 비교, 후속 모니터링 항목 보강 | - |
| v1.0 | 2026.03.09 | Devon.woo - BE | Reverse Geocode 성능 개선 트러블슈팅 문서 최초 등록 | - |
