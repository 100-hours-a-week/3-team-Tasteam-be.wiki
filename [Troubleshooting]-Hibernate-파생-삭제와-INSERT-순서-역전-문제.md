| 항목 | 내용 |
|---|---|
| 문서 제목 | Hibernate 파생 삭제와 INSERT 순서 역전 문제 |
| 문서 식별자 | - |
| 문서 목적 | 파생 삭제와 INSERT 동시 수행에서 발생한 제약키 중복 오류의 실행 순서 원인과 해결을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.10 |
| 최종 수정일 | 2026.03.10 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# Hibernate 파생 삭제와 INSERT 순서 역전 문제

## 1. 에러

어드민 식당 수정 API 호출 시 아래 오류가 반복됐다.

```text
ERROR o.h.e.j.s.SqlExceptionHelper : ERROR: duplicate key value violates unique constraint "ukikxii0i8ctnnet12us8m8v8xf"
Detail: Key (restaurant_id, food_category_id)=(15, 2) already exists.
```

상황은 음식 카테고리 변경 또는 이미지 교체 시점에 재현되었다.

## 2. 원인

Hibernate 액션 큐는 flush 시 `INSERT → UPDATE → DELETE` 순서로 처리될 수 있다.

파생 삭제(`deleteByXxx`)는 즉시 실행되는 SQL이 아니라, 내부적으로 먼저 조회/`remove()`를 통해
`EntityDeleteAction`을 큐에 쌓는 방식이다.  
문제 구간에서 삭제 큐와 이후 `saveAll()`이 생성한 `EntityInsertAction`이 섞이면서 flush 시 INSERT가 먼저 나가
중복 키 충돌이 발생했다.

### 예시 실행 순서(요약)

1) `deleteByRestaurantId()` 호출로 기존 매핑 삭제 액션 등록  
2) 새 매핑 `saveAll()` 호출로 INSERT 액션 등록  
3) flush에서 INSERT가 먼저 실행되며 기존 PK 조합을 다시 INSERT 시도해 중복 충돌

## 3. 해결

`deleteByRestaurantId()` / `deleteAllByDomainTypeAndDomainId()`를 파생 삭제에서
`@Modifying @Query` 기반 bulk DELETE로 전환해 즉시 SQL 실행 경로로 교체했다.

### 변경 전/후 예시

```java
// Before
void deleteByRestaurantId(Long restaurantId);

// After
@Modifying
@Query("DELETE FROM RestaurantFoodCategory r WHERE r.restaurant.id = :restaurantId")
void deleteByRestaurantId(@Param("restaurantId") Long restaurantId);
```

```java
// Before
void deleteAllByDomainTypeAndDomainId(DomainType domainType, Long domainId);

// After
@Modifying
@Query("DELETE FROM DomainImage d WHERE d.domainType = :domainType AND d.domainId = :domainId")
void deleteAllByDomainTypeAndDomainId(
    @Param("domainType") DomainType domainType,
    @Param("domainId") Long domainId);
```

## 4. 주의사항

`@Modifying @Query`는 영속성 컨텍스트를 즉시 동기화하지 않는다.
동일 트랜잭션에서 바로 다시 조회할 수 있는 패턴이면 `clearAutomatically = true`를 고려해야 한다.

## 5. 적용 파일

- `app-api/src/main/java/com/tasteam/domain/restaurant/repository/RestaurantFoodCategoryRepository.java`
- `app-api/src/main/java/com/tasteam/domain/image/repository/DomainImageRepository.java`

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 6. 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.03.10 | Devon.woo - BE | 파생 삭제 + INSERT 순서 역전 트러블슈팅 문서 최초 등록 | - |
