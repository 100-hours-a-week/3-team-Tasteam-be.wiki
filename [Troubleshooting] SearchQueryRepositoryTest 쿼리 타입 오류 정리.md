| 항목 | 내용 |
|---|---|
| 문서 제목 | SearchQueryRepositoryTest 쿼리 타입 오류 정리 |
| 문서 식별자 | SQ-008-01 |
| 문서 목적 | 해당 트러블슈팅 이슈의 원인과 해결 과정을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.02.08 |
| 최종 수정일 | 2026.02.08 |
| 문서 버전 | v1.1 |

<br>

---

<br>

# SearchQueryRepositoryTest 쿼리 타입 오류 정리

## 1) `%` 연산자 오류 (mod)
- **증상**: `FunctionArgumentException: Parameter 1 of function 'mod()' has type 'INTEGER'`
- **원인**: HQL에서 `%`가 `pg_trgm`가 아니라 **mod 연산**으로 해석됨
- **조치**: `lower(name) % keyword` 제거 → `similarity(name, keyword) >= 0.3`로 대체
- **파일**: `app-api/src/main/java/com/tasteam/domain/search/repository/impl/SearchQueryRepositoryImpl.java`

## 2) `+` 연산 타입 오류
- **증상**: `SemanticException: Operand of + is of type 'java.lang.Object'`
- **원인**: `similarity()/greatest()` 결과 타입이 Hibernate에서 `Object`로 추론
- **조치**: `cast(function('similarity', ...) as double)` + `cast(greatest(...) as double)`로 명시 캐스팅
- **파일**: `app-api/src/main/java/com/tasteam/domain/search/repository/impl/SearchQueryRepositoryImpl.java`

## 3) `-` 연산 타입 오류
- **증상**: `SemanticException: Operand of - is of type 'java.lang.Object'`
- **원인**: `1.0 - (distance / radius)`에서 하위 타입 추론 실패
- **조치**: 분자/분모를 `cast(... as double)`로 명시 캐스팅
- **파일**: `app-api/src/main/java/com/tasteam/domain/search/repository/impl/SearchQueryRepositoryImpl.java`

## 4) 재실행 결과
- **테스트**: `./gradlew :app-api:test --tests com.tasteam.domain.search.repository.SearchQueryRepositoryTest`
- **결과**: BUILD SUCCESSFUL

<br>

---

<br>

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.1 | 2026.02.08 | Devon.woo - BE | 문서 템플릿(헤더/하단) 반영 및 제목 간소화 | - |
