| 항목 | 내용 |
|---|---|
| 문서 제목 | User Activity Outbox 스키마 불일치 복구 |
| 문서 식별자 | DB-002-01 |
| 문서 목적 | User Activity Outbox 스키마와 코드 계약이 어긋나 메트릭 수집 오류가 반복되던 문제의 원인과 복구 과정을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.07 |
| 최종 수정일 | 2026.03.07 |
| 문서 버전 | v1.1 |

<br>

---

<br>

# User Activity Outbox 스키마 불일치 복구

## 문제 상황
- 앱은 기동되더라도 User Activity Dispatch 관련 메트릭 수집 로그에서 예외가 반복.
- `analytics_user_activity_dispatch_outbox_snapshot_error_total` 증가.
- 관측 대시보드에서 dispatch outbox 패널이 신뢰하기 어려운 상태로 표시.

에러 메시지(발췌):
```text
column "dispatch_target" does not exist
```

## 문제 원인
- DB 테이블은 `sink_type` 컬럼 기준으로 생성되어 있었고,
- 코드/메트릭 쿼리는 `dispatch_target` 컬럼을 사용하도록 이미 전환되어 있었음.
- 즉, 마이그레이션 상태와 코드 계약이 어긋난 상태.

확인 근거:
- 기존 마이그레이션: `V202602181100__create_user_activity_event_tables.sql` (`sink_type`)
- 코드 쿼리: `UserActivityDispatchOutboxJdbcRepository` (`dispatch_target`)

관련 링크:
- https://github.com/100-hours-a-week/3-team-Tasteam-be/blob/develop/app-api/src/main/resources/db/migration/V202602181100__create_user_activity_event_tables.sql
- https://github.com/100-hours-a-week/3-team-Tasteam-be/blob/develop/app-api/src/main/java/com/tasteam/domain/analytics/dispatch/UserActivityDispatchOutboxJdbcRepository.java

## 해결 과정
- Flyway 마이그레이션을 추가해 스키마를 코드 계약에 맞춰 정렬.
  - `sink_type` -> `dispatch_target` rename
  - 기존 데이터의 `status='SENT'` -> `DISPATCHED` 치환
- 마이그레이션은 조건부(`IF EXISTS`)로 작성해 이미 정렬된 환경에서도 안전 실행.

트레이드오프:
- 스키마를 즉시 정렬하면 코드 단순성은 유지되지만, 기존 쿼리/리포트가 `sink_type`를 직접 참조하고 있다면 영향 범위 점검이 필요.
- 대안으로 애플리케이션 쿼리를 양쪽 컬럼(`sink_type`, `dispatch_target`) 모두 지원하도록 구현할 수 있으나, 코드 복잡도와 유지비가 증가.

실행 단계:
1. `\d+ user_activity_dispatch_outbox`로 실제 컬럼(`sink_type`) 확인.
2. 코드 쿼리와 스키마 불일치 확인.
3. 새 Flyway 스크립트 추가:
   - `V202603071200__align_user_activity_dispatch_outbox_schema.sql`
4. 앱 재기동으로 Flyway 자동 반영 확인.
5. 메트릭 endpoint에서 snapshot error 지표가 더 이상 생성되지 않는지 확인.

## 결과/결론
- `flyway_schema_history`에 `202603071200` 반영 완료.
- `user_activity_dispatch_outbox` 컬럼이 `dispatch_target` 기준으로 정렬됨.
- dispatch outbox 메트릭 수집 오류 로그가 중단됨.
- 비동기/관측 기능은 “코드 배포”만으로 끝나지 않고 “스키마 계약 동기화”가 필수였다.
- 메트릭 에러 카운터는 기능 장애의 조기 신호로 활용 가치가 높았다.

## 참고자료
- Flyway 가이드: https://github.com/100-hours-a-week/3-team-tasteam-wiki.wiki/blob/master/[Tech-Specs]-Flyway-사용-가이드.md
- Flyway 컨벤션: https://github.com/100-hours-a-week/3-team-tasteam-wiki.wiki/blob/master/[Tech-Specs]-Flyway-컨벤션.md
- 사용자 이벤트 구현 현황: https://github.com/100-hours-a-week/3-team-tasteam-wiki.wiki/blob/master/[Tech-Specs]-사용자-이벤트-수집(User-Activity)-구현-현황.md

<br>

---

<br>

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.1 | 2026.03.07 | Devon.woo - BE | 섹션명 정리(문제 상황/문제 원인/해결 과정/결과/결론) | - |
