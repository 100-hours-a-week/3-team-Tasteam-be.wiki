| 항목 | 내용 |
|---|---|
| 문서 제목 | 이미지 업로드 500 에러 및 상세 조회 시 URL Null 반환 이슈 해결 |
| 문서 식별자 | IM-005-01 |
| 문서 목적 | 해당 트러블슈팅 이슈의 원인과 해결 과정을 기록한다. |
| 책임자 | Sei.Jang(@Y0unse0) |
| 최초 작성일 | 2026.02.10 |
| 최종 수정일 | 2026.02.10 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# 이미지 업로드 500 에러 및 상세 조회 시 URL Null 반환 이슈 해결

이미지 업로드 API 연동 중 발생한 DB 제약 조건 이슈와 조회 시 데이터 누락 문제 해결 과정

---

## 1. 이미지 업로드 시 500 에러 (DB 레이어 예외)

### 1.1 배경 및 문제 발생
- **배경**: 하위그룹(Subgroup) 생성 시 프로필 이미지 업로드 API 연동.
- **현상**: HTTP Status 500 에러 발생. Spring의 일반적인 ExceptionHandler가 잡지 못하는 하부 레이어의 예외가 발생함을 확인.

### 1.2 원인 분석 및 해결

#### A. 컬럼 길이 초과 (Data Integrity)
- **원인**: 그라파나 로그 확인 결과, `value too long for type character varying(500)` 확인. Presigned URL을 조합하여 저장하는 과정에서 DB 컬럼 사이즈(`500`)를 초과함.
- **해결**: URL 전체를 저장하는 구조는 저장소 효율과 유지보수 면에서 비효율적이라 판단.
    - **변경**: DB에는 최소한의 식별 정보만 저장하고, 조회 시점에 URL을 동적으로 생성하도록 로직 전환.
    - **결과**: 컬럼 길이 이슈 해결 및 DB 저장 공간 최적화. ([PR #176](https://github.com/100-hours-a-week/3-team-Tasteam-be/pull/176))

#### B. DB CHECK 제약 조건 위반
- **원인**: 로직 수정 후에도 500 에러 지속. 로그 확인 결과 `SQLState: 23514 (CHECK constraint violation)` 발생.
- **분석**: 신규 도메인인 `SUBGROUP`, `GROUP` 타입이 DB의 `domain_type` 및 `purpose` 제약 조건 리스트에 누락되어 발생.
- **해결**: DDL 수정을 통해 허용 가능한 타입을 추가.
```sql
-- domain_image 테이블의 도메인 타입 제약조건 갱신
ALTER TABLE domain_image
  DROP CONSTRAINT IF EXISTS chk_domain_image_domain_type,
  ADD CONSTRAINT chk_domain_image_domain_type
    CHECK (domain_type IN ('REVIEW', 'RESTAURANT', 'PROMOTION', 'GROUP', 'MENU', 'SUBGROUP', 'MEMBER'));
```
```sql
-- image 테이블의 목적(purpose) 제약조건 갱신
ALTER TABLE image
  DROP CONSTRAINT IF EXISTS chk_image_purpose,
  ADD CONSTRAINT chk_image_purpose
    CHECK (purpose IN ('REVIEW_IMAGE', 'RESTAURANT_IMAGE', 'MENU_IMAGE', 'COMMON_ASSET', 'PROFILE_IMAGE', 'GROUP_IMAGE'));
```

## 2. 하위그룹 상세 조회 시 이미지 URL Null 이슈

### 2.1 배경 및 문제 발생
* **배경**: 앞서 해결한 업로드 로직 정상화 이후, 실제로 데이터가 잘 조회되는지 상세 페이지 동작을 확인.
* **현상**: 이미지 업로드 및 도메인 연결(DomainImage)은 성공적으로 수행되었으나, 상세 조회 API 응답에서 `profileImageUrl`이 계속해서 `null`로 반환됨.

---

### 2.2 원인 분석 (JPA 영속성 컨텍스트 관리 이슈)

#### 🔍 문제의 근원: @Modifying(clearAutomatically = true)
`SubgroupService`에서 새로운 이미지를 연결하기 전 기존 연결을 끊기 위해 `domainImageRepository.deleteAllByDomainTypeAndDomainId(...)`를 호출했는데, 이 메서드에 설정된 옵션이 문제의 원인이었습니다.

[Image of JPA Entity Lifecycle states: Managed, Detached, Removed]

#### ⚙️ 장애 발생 메커니즘
1.  **영속성 컨텍스트 초기화**: `@Modifying(clearAutomatically = true)`가 선언된 벌크 연산이 실행되면서, 벌크 연산 직후 **영속성 컨텍스트가 완전히 비워짐(clear)**.
2.  **엔티티의 준영속화(Detached)**: 이전에 조회해 두었던 `image` 엔티티들은 영속성 컨텍스트가 비워짐에 따라 관리 대상에서 제외된 **준영속 상태**가 됨.
3.  **더티 체킹 불능**: 이후 코드에서 `image.activate()`를 호출하여 상태를 변경(PENDING -> ACTIVE)했으나, 준영속 상태의 엔티티는 더 이상 JPA의 변경 감지(Dirty Checking) 대상이 아님.
4.  **DB 반영 실패**: 결과적으로 `UPDATE` 쿼리가 DB로 전송되지 않았고, 이미지는 DB상에 여전히 `PENDING` 상태로 남게 됨.
5.  **조회 필터링**: 상세 조회 로직은 `ACTIVE` 상태인 이미지 URL만 가져오도록 설계되어 있어, `null`이 반환되는 결과로 이어짐.

---

### 2.3 해결 방법

#### ✅ 영속성 컨텍스트 관리 전략 수정
* **사이드 이펙트 제거**: `clearAutomatically = true` 옵션이 포함된 벌크 삭제 대신, 영속성 컨텍스트를 유지하면서 개별 엔티티를 삭제하거나 영속성을 관리하는 **파생 쿼리 메서드(Derived Query Method)**로 로직을 변경함.
* **명시적 동기화**: 상태 변경의 확실한 반영을 위해 `image.activate()` 호출 직후 `imageRepository.save(image)`를 명시적으로 수행하여 준영속 상태 문제를 방지함.

---

## 3. 학습 및 시사점

### 📊 모니터링의 중요성
* Spring Application 레벨에서 잡히지 않는 DB 제약 조건 오류나 런타임 예외는 **그라파나(Grafana) 및 로키(Loki)** 같은 중앙 집중식 로그 관리를 통해야만 정확한 원인(SQLState, SQL 에러 코드 등)을 파악할 수 있음을 재확인함.

### 💡 JPA 활용 주의사항
* `@Modifying(clearAutomatically = true)`는 벌크 연산 후 1차 캐시와 DB의 데이터 불일치를 해결해 주는 유용한 도구이지만, 동일 트랜잭션 내에서 **다른 엔티티와의 연관 관계나 상태 변경이 필요한 경우**에는 오히려 독이 될 수 있음.
* 영속성 컨텍스트의 생명 주기를 명확히 이해하고, 연산의 범위를 고려하여 옵션을 사용해야 함.

### 상위/연관 문서

- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.02.10 | Sei.Jang - BE | 트러블슈팅 문서 작성 | - |
