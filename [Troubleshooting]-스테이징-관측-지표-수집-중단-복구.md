| 항목 | 내용 |
|---|---|
| 문서 제목 | 스테이징 관측 지표 수집 중단 복구 |
| 문서 식별자 | OB-001-01 |
| 문서 목적 | 해당 트러블슈팅 이슈의 원인과 해결 과정을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.07 |
| 최종 수정일 | 2026.03.07 |
| 문서 버전 | v1.1 |

<br>

---

<br>

# 스테이징 관측 지표 수집 중단 복구

## 1. 어떤 문제가 외부적으로 발생했는지
- Grafana 대시보드는 로드되지만 주요 패널이 비어 보임.
- Prometheus `spring` 타깃에서 `connection refused`, `EOF`가 반복됨.
- 일부 대시보드 변수(`env`, `instance`)가 기대값 없이 비거나, 선택 시 값이 매칭되지 않음.
- Grafana 로그인도 초기 예상값(`admin/admin`)으로는 실패.

에러/징후(발췌):
```text
Get "http://host.docker.internal:18080/actuator/prometheus": connect: connection refused
```

```text
Get "http://host.docker.internal:18081/actuator/prometheus": EOF
```

```json
{"message":"Invalid username or password","statusCode":401}
```

## 2. 원인이 무엇이었는지
- 1차 원인: Spring 앱 자체가 죽어 있어서 scrape할 endpoint가 없었음.
- 2차 원인: Prometheus scrape 설정에서 target label `environment=stg`가 없어, Grafana 변수 쿼리(`label_values(up{job="spring"}, environment)`)가 기대한 형태로 동작하지 않음.
- 3차 원인: Grafana는 persistent volume을 사용 중이라, 환경변수 `GF_SECURITY_ADMIN_PASSWORD=admin`이 이미 생성된 계정 비밀번호를 덮어쓰지 못함.

관련 설정:
- https://github.com/100-hours-a-week/3-team-Tasteam-cloud/blob/main/v1-mvp/monitoring/plg/prometheus/prometheus.yml
- https://github.com/100-hours-a-week/3-team-Tasteam-cloud/blob/main/v1-mvp/monitoring/plg/docker-compose.yml

## 3. 어떻게 해결할 것인지
- Spring 앱 정상 기동을 먼저 확보한 뒤 관측을 연결.
- Prometheus `spring` scrape target에 label(`environment`, `service`, `role`) 추가.
- Prometheus 재시작으로 설정 반영.
- Grafana admin 비밀번호는 `grafana cli admin reset-admin-password`로 명시 재설정.
- 대시보드 프로비저닝 JSON은 `job="spring"` 기준으로 통일.

트레이드오프:
- target label을 Prometheus에서 부여하면 대시보드 필터 일관성은 좋아지지만, 앱에서 동일 label을 이미 내보내는 경우 라벨 충돌 가능성을 항상 점검해야 함.
- Grafana 비밀번호를 강제로 리셋하면 즉시 접근성은 좋아지지만, 팀 내 기존 비밀번호 정책이 있다면 운영 절차와 충돌할 수 있음.

## 4. 해결과정
1. Grafana/Prometheus 컨테이너는 `up`인데 Spring scrape target이 `down`인 상태 확인.
2. Spring 컨테이너 로그로 기동 실패 원인(빈 충돌/순환 참조) 해결.
3. Prometheus 설정에 `environment: stg` 등 라벨 추가.
4. Prometheus 재시작 후 `up{job="spring", environment="stg"}` 쿼리값 확인.
5. Grafana 인증 실패 확인 후 admin 비밀번호 리셋.
6. Grafana API(`/api/ds/query`)로 패널 PromQL 직접 검증.

## 5. 결과 / 성과
- Grafana `:3000`, Prometheus `:9090` 정상 동작.
- Prometheus `job=spring` 2개 타깃 모두 `up`.
- Grafana에서 `notification_outbox_pending`, `analytics_user_activity_source_outbox_pending` 등 패널 쿼리 값 확인.

## 6. 느낀점 / 배운점
- “대시보드가 비어 있음”은 시각화 문제라기보다 대부분 scrape/label/target 상태 문제였다.
- 대시보드 변수 설계(`env`, `instance`)는 Prometheus label 설계와 함께 검증해야 한다.

## 7. 참고자료
- 운영 런북: https://github.com/100-hours-a-week/3-team-tasteam-wiki.wiki/blob/master/[Runbook]-비동기-이벤트드리븐-관측-운영-가이드.md
- Redis 모니터링 가이드: [Troubleshooting]-Redis-모니터링-지표-해석-가이드
- RDS 모니터링 가이드: https://github.com/100-hours-a-week/3-team-tasteam-wiki.wiki/blob/master/RDS-PostgreSQL-모니터링-장애-대응-가이드-DevOps.md

<br>

---

<br>

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.1 | 2026.03.07 | Devon.woo - BE | 문서 템플릿(헤더/하단) 반영 및 제목 간소화 | - |
