# [BE] 멀티 모듈 전환 설계 상세 명세

이 문서는 `app/common/domain` 과도기 구조를 기준으로 작성한 초기 전환 기록이다.
현재 최신 설계는 [Tasteam 멀티 모듈 설계]([BE]-멀티-모듈-아키택처)를 본다.

## 남겨두는 이유

- `sourceSets` 기반 과도기 ownership 분리 기록
- `domain:rdb`, `common:web`, `common:security`, `common:infra` 시점의 구현 판단 메모
- Phase 1 구현 당시 검증 기준 보존

## 주의

- 이 문서는 정식 최신 설계 문서가 아니다
- 여기의 모듈 이름은 최종 구조가 아니라 과도기 구조다
- 최종 목표는 `app / domain:core / internal / infra / common:support` 기준이다
