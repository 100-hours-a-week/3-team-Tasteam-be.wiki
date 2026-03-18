| 항목 | 내용 |
|---|---|
| 문서 제목 | Hibernate 6 ST_DWithin 조건식 처리 문제 |
| 문서 식별자 | DB-001-01 |
| 문서 목적 | 검색 API 반경 필터를 JPQL과 QueryDSL로 구성하는 과정에서 Hibernate 6이 `ST_DWithin(geography(...))` 호출을 boolean predicate로 해석하지 못한 문제를 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.08 |
| 최종 수정일 | 2026.03.08 |
| 문서 버전 | v1.1 |

<br>

---

<br>

# Hibernate 6 ST_DWithin 조건식 처리 문제

검색 API 반경 필터를 JPQL과 QueryDSL로 구성하는 과정에서 Hibernate 6이 `ST_DWithin(geography(...))` 호출을 boolean predicate로 해석하지 못한 문제를 기록한다.

## 문제 상황

`ST_DWithin` 을 JPQL WHERE 절의 boolean predicate로 직접 사용했을 때 다음 예외가 발생했다.

```
org.hibernate.query.SemanticException: The type of the expression 'ST_DWithin(...)' is
not boolean but must be for use as a predicate
```

## 원인 분석

Hibernate 6의 JPQL 파서(SQM, Semantic Query Model)는 WHERE 절에 오는 식의 반환 타입을 정적으로 검사한다.
PostgreSQL의 `ST_DWithin` 은 SQL 레벨에서 `BOOLEAN` 을 반환하지만, Hibernate는 이를 boolean predicate로 인식하지 못한다.

- Hibernate 6에서 PostGIS 공간 함수들은 별도 SPI 없이 사용할 경우 반환 타입이 등록되지 않은 상태로 처리된다.
- Hibernate Spatial 모듈이 일부 함수를 등록하지만 `geography` 타입을 사용하는 `ST_DWithin` 오버로드는 포함되지 않는다.
- JPQL 파서는 반환 타입을 boolean으로 판단하지 못하면 predicate 자리에 사용을 거부한다.

## 해결 방법

`FunctionContributor` SPI를 이용해 커스텀 함수를 `CASE WHEN ... THEN 1 ELSE 0 END` 패턴으로 등록하고, INTEGER 반환값과 `.eq(1)` 비교로 boolean 판단을 우회했다.

`SpatialFunctionContributor` 등록 (`app-api/src/main/java/com/tasteam/global/config/SpatialFunctionContributor.java`)

```java
public class SpatialFunctionContributor implements FunctionContributor {

    @Override
    public void contributeFunctions(FunctionContributions functionContributions) {
        functionContributions.getFunctionRegistry().registerPattern(
            "st_dwithin_geo",
            "CASE WHEN ST_DWithin(geography(?1), geography(ST_MakePoint(?2, ?3)), ?4) THEN 1 ELSE 0 END",
            functionContributions.getTypeConfiguration()
                .getBasicTypeRegistry()
                .resolve(StandardBasicTypes.INTEGER));
    }
}
```

SPI 파일 등록 (`app-api/src/main/resources/META-INF/services/org.hibernate.boot.model.FunctionContributor`)

```
com.tasteam.global.config.SpatialFunctionContributor
```

QueryDSL에서 사용 (`SearchQueryRepositoryImpl.java:266`)

```java
private BooleanExpression distanceFilter(QRestaurant r, Double latitude, Double longitude, Double radiusMeters) {
    if (radiusMeters == null || latitude == null || longitude == null) {
        return null;
    }
    return Expressions.numberTemplate(Integer.class,
        "function('st_dwithin_geo', {0}, {1}, {2}, {3})",
        r.location, longitude, latitude, radiusMeters).eq(1);
}
```

## 핵심 원칙

| 방법 | 결과 |
|------|------|
| `ST_DWithin(...)` 을 WHERE에 직접 사용 | SemanticException (boolean predicate 불인식) |
| `CASE WHEN ST_DWithin(...) THEN 1 ELSE 0 END` + `.eq(1)` | 정상 동작 |

Hibernate 6 JPQL에서 PostGIS 공간 함수를 boolean 조건으로 사용하려면 `FunctionContributor` SPI로 함수를 등록하거나 INTEGER 래핑을 통해 우회해야 한다.

<br>

---

<br>

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.1 | 2026.03.08 | Devon.woo - BE | 문서 템플릿(헤더/하단) 반영 및 제목 간소화 | - |
