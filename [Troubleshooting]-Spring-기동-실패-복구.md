| 항목 | 내용 |
|---|---|
| 문서 제목 | Spring 기동 실패 복구 |
| 문서 식별자 | AP-001-01 |
| 문서 목적 | 해당 트러블슈팅 이슈의 원인과 해결 과정을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.07 |
| 최종 수정일 | 2026.03.07 |
| 문서 버전 | v1.1 |

<br>

---

<br>

# Spring 기동 실패 복구

## 1. 어떤 문제가 외부적으로 발생했는지
- 앱 컨테이너 2개(`18080`, `18081`)가 기동 직후 `Exited (1)`로 종료됨.
- Prometheus `spring` 타깃이 `connection refused`로 `down`.
- Grafana 대시보드에서 Spring 계열 패널이 비어 보임.

에러 메시지(발췌):
```text
Parameter 0 of constructor in com.tasteam.domain.chat.stream.ChatStreamSubscriber required a single bean, but 2 were found:
- chatStreamListenerContainer
- messageQueueStreamListenerContainer
```

```text
The dependencies of some of the beans in the application context form a cycle:
userActivitySourceOutboxService <-> userActivitySourceOutboxMetricsCollector
```

```text
No default constructor found
(com.tasteam.domain.analytics.dispatch.UserActivityDispatchCircuitBreaker)
```

## 2. 원인이 무엇이었는지
- `MQ_ENABLED=false`이어도 `provider=redis-stream`이면 `messageQueueStreamListenerContainer` 빈이 생성되도록 조건이 열려 있었음.
- `ChatStreamSubscriber`가 `StreamMessageListenerContainer`를 타입 기반으로 주입받아, chat용/message-queue용 2개 빈이 생겼을 때 주입 모호성이 발생.
- Outbox Service와 Metrics Collector가 서로 직접 주입되어 순환 참조 발생.
- `UserActivityDispatchCircuitBreaker`가 다중 생성자 구조인데 주입 생성자 지정이 없어, 특정 설정 조합에서 생성자 선택 실패.

관련 코드:
- https://github.com/100-hours-a-week/3-team-Tasteam-be/blob/develop/app-api/src/main/java/com/tasteam/domain/chat/stream/ChatStreamSubscriber.java
- https://github.com/100-hours-a-week/3-team-Tasteam-be/blob/develop/app-api/src/main/java/com/tasteam/infra/messagequeue/MessageQueueStreamContainerConfig.java
- https://github.com/100-hours-a-week/3-team-Tasteam-be/blob/develop/app-api/src/main/java/com/tasteam/infra/messagequeue/MessageQueueConfig.java
- https://github.com/100-hours-a-week/3-team-Tasteam-be/blob/develop/app-api/src/main/java/com/tasteam/domain/analytics/resilience/UserActivitySourceOutboxService.java
- https://github.com/100-hours-a-week/3-team-Tasteam-be/blob/develop/app-api/src/main/java/com/tasteam/domain/analytics/dispatch/UserActivityDispatchOutboxService.java
- https://github.com/100-hours-a-week/3-team-Tasteam-be/blob/develop/app-api/src/main/java/com/tasteam/domain/analytics/dispatch/UserActivityDispatchCircuitBreaker.java

## 3. 어떻게 해결할 것인지
- 빈 충돌 방지
  - `ChatStreamSubscriber`에 `@Qualifier("chatStreamListenerContainer")` 적용.
  - `MessageQueueStreamContainerConfig`에 `enabled=true` 조건 추가.
- MQ 비활성화 시 안전 동작
  - `MessageQueueProperties.effectiveProviderType()` 도입, `enabled=false`면 `NONE`으로 강제.
  - `MessageQueueConfig`는 `effectiveProviderType()` 기준으로 producer/consumer 선택.
- 순환 의존 제거
  - Outbox Service -> Metrics Collector 직접 주입 제거.
  - `ObjectProvider<...MetricsCollector>` 기반 lazy 조회로 변경.
- 생성자 주입 안정화
  - `UserActivityDispatchCircuitBreaker` 주입 생성자에 `@Autowired` 명시.

트레이드오프:
- `ObjectProvider` 방식은 구조가 유연하지만, 의존 흐름을 코드만 보고 즉시 이해하기 어렵다.
- 대안으로 Metrics 이벤트를 별도 `ApplicationEvent`로 분리하면 결합도를 더 낮출 수 있으나, 구현량/복잡도가 증가한다.

## 4. 해결과정
1. 컨테이너 재기동 시도 -> 즉시 종료 확인.
2. 컨테이너 로그에서 `StreamMessageListenerContainer` 2개 충돌 확인.
3. chat/message-queue 빈 분리 주입(`@Qualifier`) 적용.
4. 재기동 후 추가 실패 확인: Outbox Service-MetricsCollector 순환 참조 발생.
5. Service 계층 주입을 `ObjectProvider`로 변경.
6. 추가로 CircuitBreaker 생성자 선택 오류 재현 -> `@Autowired` 지정.
7. 이미지 재빌드 및 컨테이너 재생성 후 정상 기동 확인.

## 5. 결과 / 성과
- Spring 인스턴스 2개 정상 기동.
- `/actuator/health` 2개 인스턴스 모두 `UP`.
- Prometheus `job=spring` 타깃 2개 모두 `up` 상태로 회복.

## 6. 느낀점 / 배운점
- `enabled` 플래그와 `provider` 조합은 런타임 빈 생성 조건까지 같이 설계해야 한다.
- 관측용 컴포넌트(Metrics Collector)도 런타임 실패의 원인이 될 수 있으므로, 본 서비스와 직접 순환을 만들지 않는 구조가 필요하다.

## 7. 참고자료
- 비동기 설계 문서: https://github.com/100-hours-a-week/3-team-tasteam-wiki.wiki/blob/master/[BE]-비동기-설계-테크-스펙-초안.md
- 이벤트드리븐 설계 문서: https://github.com/100-hours-a-week/3-team-tasteam-wiki.wiki/blob/master/[Tech-Specs]-이벤트-드리븐-아키텍처-설계.md
- 비동기 아키텍처 문서: https://github.com/100-hours-a-week/3-team-tasteam-wiki.wiki/blob/master/[Tech-Specs]-비동기(Async)-아키택처-설계.md

<br>

---

<br>

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.1 | 2026.03.07 | Devon.woo - BE | 문서 템플릿(헤더/하단) 반영 및 제목 간소화 | - |
