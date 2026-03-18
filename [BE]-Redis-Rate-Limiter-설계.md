## 0. 목적

이메일 인증/초대 메일 발송 API가 악용되어:

* 스팸 발송
* 비용(SES) 폭증
* 서비스 장애(큐 적체, SMTP/SES throttling)

로 이어지는 것을 방지한다.

**Redis 기반 Rate Limiting**을 적용하여, 이메일 발송 요청을 제한한다.

---

# 1. 적용 범위

## 1.1 대상 API (예시)

* `POST /api/groups/{groupId}/invite` (그룹 초대 메일 발송)
* `POST /api/auth/email/verification/send` (회원가입 이메일 인증 발송)

> “메일을 보내는 모든 엔드포인트”에 공통 적용한다.

## 1.2 Rate Limit key 기준

* Email
* IP
* UserId (로그인 사용자 기준)

---

# 2. 정책

## 2.1 기본 정책

| 기준     | 윈도우 |  제한 |
| ------ | --: | --: |
| Email  |  1분 |  1회 |
| IP     |  1분 |  5회 |
| Email  |  1일 | 10회 |
| UserId |  1분 |  5회 |

## 2.2 점진적 차단 (Progressive Block)

* Email 기준으로 **하루 10회 초과 시 24시간 차단**

> “하루 제한 초과 = 즉시 24시간 블록”으로 단순화한다.
> (별도의 단계/가중치 없음)

---

# 3. 설계 원칙

## 3.1 Fixed Window 선택 이유

* 인증 메일은 고TPS가 아니며
* 정책이 단순하고
* 구현/운영 난이도가 낮다.

Fixed Window의 경계 버스트는 존재하지만, 이메일 발송 정책(1분 1회 등)에서는 실질적 위험이 낮다.

## 3.2 원자성 보장

* “카운트 확인 → 증가 → TTL 설정”은 반드시 **원자적으로** 수행한다.
* Redis `EVAL` 기반 Lua Script로 처리한다.

## 3.3 장애 전략

* Redis 장애/타임아웃 시 **Fail-Closed**

  * 즉, 레이트 리미터가 동작하지 않으면 **메일 발송을 차단**
* 이유: 스팸/비용 폭증 방지 및 보안 API 보호

---

# 4. 키 설계

## 4.1 공통 네이밍

* Prefix: `rl:mail`
* 목적: `send`
* 기준: `email` / `ip` / `user`
* 윈도우: `1m` / `1d`
* 값: 정규화된 식별자(이메일, IP, userId)
* 날짜가 필요한 경우 `yyyyMMdd` 사용 (KST 기준 권장)

---

## 4.2 키 목록

### 1) 이메일 1분 1회

* Key: `rl:mail:send:email:1m:{email}`
* TTL: 60초
* Limit: 1

### 2) IP 1분 5회

* Key: `rl:mail:send:ip:1m:{ip}`
* TTL: 60초
* Limit: 5

### 3) 사용자 1분 5회

* Key: `rl:mail:send:user:1m:{userId}`
* TTL: 60초
* Limit: 5

### 4) 이메일 1일 10회

* Key: `rl:mail:send:email:1d:{email}:{yyyyMMdd}`
* TTL: 86400초 (또는 “오늘 남은 초”)
* Limit: 10

### 5) 이메일 24시간 차단 키 (점진적 차단)

* Key: `rl:mail:block:email:{email}`
* TTL: 86400초
* Value: `1`

> “일일 제한 초과”가 발생하면 block 키를 세팅한다.

---

# 5. 입력 데이터 정규화

## 5.1 이메일 정규화 (필수)

* `trim()`
* `lowercase`
* 내부 공백 제거(옵션)
* 유효성 검증은 별도로 수행(이메일 포맷)
* Gmail `+alias` 제거/`.` 제거

## 5.2 IP 추출 (필수)

* 프록시/LB 환경 고려:

  * `X-Forwarded-For` 첫 번째 값
  * 없으면 `request.getRemoteAddr()`

> 보안상 신뢰 가능한 프록시 설정이 선행되어야 하며,
> 애플리케이션은 “신뢰 프록시 목록”을 기반으로 XFF를 해석해야 한다.

## 5.3 UserId

* 인증된 요청에 한해 userId 사용

---

# 6. 처리 흐름

## 6.1 요청 처리 순서 (권장)

1. 입력 정규화 (email, ip, userId)
2. **Block Key 검사** (email 24h block)
3. Fixed Window Rate Limit 검사 (email1m, ip1m, user1m, email1d)
4. 모두 통과 시 메일 발송 로직 진행
5. 발송 성공/실패와 무관하게 카운트는 유지 (악용 방지 관점)

> 카운트를 “발송 성공시에만 증가”로 하면 장애 상황에서 재시도가 폭발할 수 있어 권장하지 않음.

---

# 7. Redis Lua Script 설계 (구현 상세)

## 7.1 요구사항

* 여러 키를 한 번에 검사
* limit 초과 여부 판단
* 최초 생성 시 TTL 설정
* (일일 limit 초과 시) block 키 세팅

## 7.2 KEYS/ARGV 정의

* KEYS:

  1. email_1m_key
  2. ip_1m_key
  3. user_1m_key (없으면 더미 키 or 호출 시 제외)
  4. email_1d_key
  5. email_block_key

* ARGV:

  1. nowEpochSeconds (옵션: 로그/디버그용)
  2. limit_email_1m (=1)
  3. limit_ip_1m (=5)
  4. limit_user_1m (=5)
  5. limit_email_1d (=10)
  6. ttl_1m (=60)
  7. ttl_1d (=86400 또는 오늘 남은 초)
  8. ttl_block (=86400)

## 7.3 동작 규칙

1. block_key 존재하면 즉시 reject (BLOCKED)
2. 각 카운터 키에 대해

   * 현재 값 조회
   * `current >= limit`이면 reject (RATE_LIMIT)
3. 모든 키가 허용이면

   * 각 키 `INCR`
   * 새로 생성된 키면 TTL 설정
4. `email_1d` 증가 후 `> limit_email_1d`가 되면

   * `SET block_key 1 EX ttl_block`
   * reject (BLOCKED_24H)

> **중요:** “일일 카운트 초과 = 24h 블록”은 즉시 적용한다.
> 즉, 10회까지만 허용, 11번째 요청부터 24시간 block.

---

# 8. 애플리케이션 구조 (Spring Boot)

## 8.1 구성 요소

* `RateLimitPolicy` (정책 값 정의)
* `RateLimitKeyFactory` (키 생성 + 정규화)
* `RedisRateLimiter` (Lua 호출)
* `MailSendFacade` (메일 발송 진입점, rate limit 적용)
* `RateLimitException` (에러 코드/메시지)

### 패키지 예시

```
mail/
  rate/
    RateLimitPolicy.java
    RateLimitKeyFactory.java
    RedisRateLimiter.java
    RateLimitResult.java
    RateLimitException.java
  service/
    MailSendFacade.java
```

## 8.2 호출 위치

* 메일 발송 “최상단”에서 한번만 호출하도록 한다.
* 컨트롤러마다 중복 적용하지 말고 공통 facade에서 수행.

---

# 9. 응답/에러 스펙

## 9.1 HTTP 상태 코드

* 제한 초과: `429 Too Many Requests`
* 24시간 차단: `429 Too Many Requests` (별도 code로 구분)

## 9.2 Response Body 예시

```json
{
  "code": "RATE_LIMITED",
  "message": "잠시 후 다시 시도해 주세요.",
  "retryAfterSeconds": 42
}
```

차단(24시간) 예시:

```json
{
  "code": "EMAIL_BLOCKED_24H",
  "message": "요청이 너무 많아요. 24시간 후 다시 시도해 주세요."
}
```

## 9.3 retryAfterSeconds 계산

* Fixed window 특성상 “정확한 남은 시간”을 내려주려면 TTL 조회가 필요.
* 구현 단순화를 위해:

  * 1분 제한은 `ttl(key)`를 조회해서 제공하거나
  * 제공하지 않아도 됨(선택)

> UX 향상을 위해 `PTTL` 조회를 권장하지만, Redis round-trip 추가 비용이 있음.
> (필요하면 Lua에서 TTL도 함께 반환하도록 설계)

---

# 10. 운영/모니터링

## 10.1 필수 메트릭

* rate_limited_count (reason별: email1m/ip1m/user1m/email1d/block)
* mail_send_request_count
* redis_eval_latency
* redis_errors_count

## 10.2 로그 주의

* 이메일, IP는 개인정보이므로:

  * 원문 로그 금지(또는 마스킹)
  * 보안 규정에 맞춰 해시 처리 가능

---

# 11. 테스트 시나리오

## 11.1 단위 테스트

* Lua 결과 파싱
* 키 생성/정규화

## 11.2 통합 테스트 (Testcontainers Redis 권장)

* email 1분 1회 초과 → 429
* ip 1분 5회 초과 → 429
* user 1분 5회 초과 → 429
* email 일일 10회 초과(11번째) → 즉시 24시간 block 생성 + 429(EMAIL_BLOCKED_24H)
* block 상태에서 추가 요청 → 항상 429(EMAIL_BLOCKED_24H)
* TTL 만료 후 정상 복구

---

# 12. 주의사항 요약

* **원자성**: 반드시 Lua/EVAL로 처리
* **프록시 IP**: XFF 해석 제대로
* **시간대**: 일일 키 날짜 기준(KST/UTC) 명확히
* **정규화**: 이메일 lower-case 필수
* **장애 전략**: Fail-Closed
* **일일 초과 시 24h 차단**: block key로 강제
