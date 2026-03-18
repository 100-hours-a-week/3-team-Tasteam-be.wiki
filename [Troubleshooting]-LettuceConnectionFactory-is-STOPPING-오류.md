| 항목 | 내용 |
|---|---|
| 문서 제목 | LettuceConnectionFactory is STOPPING 오류 |
| 문서 식별자 | - |
| 문서 목적 | `LettuceConnectionFactory is STOPPING` 종료 예외의 재현 조건과 종료 순서 제어 대응을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.14 |
| 최종 수정일 | 2026.03.14 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# LettuceConnectionFactory is STOPPING 오류

## 1. 증상

- 애플리케이션 종료 또는 테스트 컨텍스트 종료 시 아래 로그가 출력됐다.
```text
java.lang.IllegalStateException: LettuceConnectionFactory is STOPPING
```
- 로그 스레드명에 `t-stream-*` 또는 `chat-stream-*`가 포함됐다.
- 프로세스 자체는 크래시하지 않고 정상 종료되었지만 예외 로그가 반복됐다.

## 2. 원인

종료 과정에서 다음 순서가 문제를 만들었다.

1. `LettuceConnectionFactory.destroy()`가 먼저 `STOPPING` 상태로 바뀐다.
2. `StreamMessageListenerContainer` 기반 `chat-stream` poll 스레드는 아직 실행 중이다.
3. poll 루프가 Redis 연결을 시도하면서 `STOPPING` 예외를 출력한다.

핵심은 `chatStreamListenerContainer` 빈에 `destroyMethod`가 없어 종료 순서를 보장하지 못했다는 점이다.

## 3. 조치

`chatStreamListenerContainer` 빈 선언에 `@Bean(destroyMethod = "stop")`을 추가해
Redis 연결 팩토리보다 컨테이너를 먼저 정리되도록 했다.

```java
@Bean(destroyMethod = "stop")
public StreamMessageListenerContainer<String, MapRecord<String, String, String>> chatStreamListenerContainer(
    RedisConnectionFactory connectionFactory,
    ThreadPoolTaskExecutor chatStreamExecutor) {
    ...
}
```

기존 `ChatStreamSubscriber`의 `@PreDestroy stop()`는 유지했다.
`StreamMessageListenerContainer.stop()`은 멱등 호출 가능해 이중 정리에도 무해했다.

## 4. 적용 파일

- `app-api/src/main/java/com/tasteam/domain/chat/stream/ChatStreamConfig.java`

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 5. 재발 방지 체크리스트

- `StreamMessageListenerContainer` 빈은 기본적으로 `@Bean(destroyMethod = "stop")`을 명시한다.
- RedisConnectionFactory를 참조해 내부 스레드를 운용하는 빈은 종료 순서를 명시적으로 제어한다.
- 유사 패턴의 다른 컨테이너 설정도 동일하게 통일한다.

## 6. 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.03.14 | Devon.woo - BE | STOPPING 예외 원인 분석 및 종료 순서 제어 문서 최초 등록 | - |
