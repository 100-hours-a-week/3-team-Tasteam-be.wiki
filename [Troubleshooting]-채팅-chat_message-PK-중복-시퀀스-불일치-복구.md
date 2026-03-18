| 항목 | 내용 |
|---|---|
| 문서 제목 | 채팅 chat_message PK 중복 시퀀스 불일치 복구 |
| 문서 식별자 | CH-004-01 |
| 문서 목적 | 요약: chat_message PK 중복 예외의 원인을 시퀀스 이중화로 특정하고 chat 계열 시퀀스를 하나로 정렬한다 |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.14 |
| 최종 수정일 | 2026.03.14 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# 채팅 chat_message PK 중복 시퀀스 불일치 복구

요약: `chat_message_pkey` 중복 예외의 원인은 `chat_message.id` 기본 시퀀스와 JPA 엔티티 시퀀스가 서로 갈라진 상태였다.

## 증상

- 스테이징 환경에서 채팅 메시지 전송 시 500 에러 발생
- 로그:

```text
ERROR: duplicate key value violates unique constraint "chat_message_pkey"
Detail: Key (id)=(7812) already exists.
```

- 호출 경로:
  - `ChatController.sendMessage(..)`
  - `ChatService.sendMessage(..)`

## 원인

### 1. chat 시퀀스가 두 벌로 분리됨

- `V1__init.sql`에서 chat 계열 시퀀스를 먼저 생성했다.
- 이후 `V202602111000__create_chat_tables.sql`에서 `BIGSERIAL`로 테이블을 만들었다.
- PostgreSQL이 기존 시퀀스 이름과 충돌을 피하려고 `chat_message_id_seq1` 같은 새 기본 시퀀스를 만들었다.

결과:

- JPA 엔티티: `chat_message_id_seq`
- 실제 컬럼 기본값: `chat_message_id_seq1`

### 2. 스테이징 DB 확인 결과

```sql
SELECT COUNT(*), MAX(id) FROM chat_message;
-- 33233, 33233

SELECT last_value, is_called FROM chat_message_id_seq;
-- 7812, true

SELECT pg_get_serial_sequence('chat_message', 'id');
-- public.chat_message_id_seq1

SELECT column_default
FROM information_schema.columns
WHERE table_schema = 'public'
  AND table_name = 'chat_message'
  AND column_name = 'id';
-- nextval('chat_message_id_seq1'::regclass)
```

즉, 애플리케이션은 7804, 7805, 7806처럼 이미 존재하는 PK를 계속 시도하고 있었고, 그 결과 중복 예외가 발생했다.

### 3. 왜 `setval`만으로는 부족한가

`chat_message_id_seq`만 `MAX(id)`에 맞추면 단기적으로는 insert가 통과할 수 있다. 하지만:

- 테이블 기본값은 계속 `chat_message_id_seq1`
- JPA는 계속 `chat_message_id_seq`
- SQL 직접 insert와 JPA insert가 서로 다른 시퀀스를 사용

따라서 `setval`은 응급조치일 뿐, 근본 해결은 아니다.

## 조치 (2026-03-14)

### 1. chat 테이블 4종의 기본 시퀀스를 하나로 통일

다음 테이블을 함께 정리했다.

- `chat_room`
- `chat_room_member`
- `chat_message`
- `chat_message_file`

추가한 마이그레이션:

- `app-api/src/main/resources/db/migration/V202603141730__align_chat_sequence_defaults.sql`

이 마이그레이션은 각 테이블에 대해:

1. `MAX(id)`를 조회
2. 애플리케이션이 참조하는 `*_id_seq`를 `MAX(id)`로 보정
3. `id` 컬럼 기본값을 해당 시퀀스로 변경
4. `OWNED BY`를 다시 연결

### 2. 회귀 테스트 추가

- `app-api/src/test/java/com/tasteam/domain/chat/repository/ChatSequenceAlignmentRepositoryTest.java`

검증 내용:

- `*_seq1` 기본값과 JPA 시퀀스 분리 상태를 테스트 DB에서 재현
- 마이그레이션 SQL 실행
- JPA 저장과 SQL 직접 insert가 같은 시퀀스를 타는지 확인

실행 명령:

```bash
./gradlew :app-api:test --tests com.tasteam.domain.chat.repository.ChatSequenceAlignmentRepositoryTest
```

## 적용 파일

- `app-api/src/main/resources/db/migration/V202603141730__align_chat_sequence_defaults.sql`
- `app-api/src/test/java/com/tasteam/domain/chat/repository/ChatSequenceAlignmentRepositoryTest.java`
- `docs/troubleshooting/troubleshooting-chat-message-sequence-mismatch.md`

## 재발 방지 체크리스트

- 시퀀스를 먼저 만들었다면 이후 테이블 생성도 같은 시퀀스를 명시적으로 사용한다.
- `BIGSERIAL` 도입 시 기존 시퀀스와 이름 충돌이 없는지 확인한다.
- 운영 DB 점검 시 `setval` 전에 `pg_get_serial_sequence`, `column_default`, `MAX(id)`를 같이 본다.
- 유사 패턴이 보이면 한 테이블만 땜질하지 말고 관련 테이블을 묶어서 정리한다.

<br>

---

<br>

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.03.14 | Devon.woo - BE | chat_message PK 중복 시퀀스 불일치 원인 및 복구 절차 문서화 | - |
