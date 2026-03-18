# [Tech-Specs] 문서 매핑표 (원본-복사본)
## 운영 규칙
- 원본(Source of Truth)은 GitHub Wiki의 `[Tech-Specs]` 문서이다.
- BE/docs, root `docs/`, `project/`에 존재하는 복사본 문서는 **본문을 제거하고 원본 링크만 남긴 스텁**으로 통일한다.
- 복사본에서 변경이 필요하면, 복사본을 수정하지 말고 **원본(Wiki)을 먼저 수정**한 뒤 필요 시 링크/스텁만 유지한다.
- Wiki 내부 중복 문서는 정식 파일 1개만 본문을 유지하고, 나머지는 원본 링크만 남기는 스텁으로 통일한다.
- 예외: Flyway 문서는 운영/로컬 작업 편의를 위해 **BE에도 원문을 유지**할 수 있다. (원본은 Wiki)

## 매핑표
| 원본(Wiki) | 복사본 경로들 | 처리 | 비고 |
|---|---|---|---|
| [`[Tech-Specs]-Flyway-사용-가이드`]([Tech-Specs]-Flyway-사용-가이드) | `3-team-Tasteam-be/docs/spec/tech/flyway/README.md` | kept | 예외: BE 원문 유지 |
| [`[Tech-Specs]-Flyway-컨벤션`]([Tech-Specs]-Flyway-컨벤션) | `3-team-Tasteam-be/docs/convention/flyway/README.md` | kept | 예외: BE 원문 유지 |
| [`[Tech-Specs]-검색(Search)-도메인-테크-스펙`]([Tech-Specs]-검색(Search)-도메인-테크-스펙) | `3-team-Tasteam-be/docs/spec/tech/sarch/Readme.md`<br>`project/도메인 설계서/검색(Search)/검색(Search)_테크스펙.md` | stubbed | Wiki 내 중복은 1개로 통일(유지) |
| [`[Tech-Specs]-그룹-하위그룹(그룹가입)`]([Tech-Specs]-그룹-하위그룹(그룹가입)) | (없음) | - |  |
| [`[Tech-Specs]-그룹‐서브그룹(Group‐Subgroup)-테크-스펙`]([Tech-Specs]-그룹‐서브그룹(Group‐Subgroup)-테크-스펙) | `3-team-Tasteam-be/docs/spec/tech/group/README.md`<br>`project/도메인 설계서/그룹(Group)/그룹+하위그룹(+그룹가입)_테크스펙.md` | stubbed |  |
| [`[Tech-Specs]-리뷰(Review)-테크-스펙`]([Tech-Specs]-리뷰(Review)-테크-스펙) | (없음) | - |  |
| [`[Tech-Specs]-메시지-큐(Message-Queue)-모듈-테크-스펙`]([Tech-Specs]-메시지-큐(Message-Queue)-모듈-테크-스펙) | `3-team-Tasteam-be/docs/spec/tech/message-queue/README.md` | stubbed |  |
| [`[Tech-Specs]-분석(Analytics)-테크-스펙`]([Tech-Specs]-분석(Analytics)-테크-스펙) | `project/도메인 설계서/분석(Analytics)/분석(Analytics)_테크스펙.md` | stubbed |  |
| [`[Tech-Specs]-비동기(Async)-아키택처-설계`]([Tech-Specs]-비동기(Async)-아키택처-설계) | `project/도메인 설계서/async/비동기_아키텍처_테크_스펙.md`<br>`project/도메인 설계서/async/비동기_아키텍처_초안.md`<br>`project/도메인 설계서/async/비동기_아키택처_고려사항.md`<br>`project/도메인 설계서/async/비동기_아키책터_이벤트_분리_설계.md`<br>`project/도메인 설계서/async/Kafka_개요.md`<br>`project/도메인 설계서/async/MQ_개요.md` | stubbed |  |
| [`[Tech-Specs]-사용자-이벤트-수집(User-Activity)-구현-현황`]([Tech-Specs]-사용자-이벤트-수집(User-Activity)-구현-현황) | `3-team-Tasteam-be/docs/spec/tech/user-activity/README.md` | stubbed |  |
| [`[Tech-Specs]-사용자-이벤트-수집(User-Activity)-운영-런북`]([Tech-Specs]-사용자-이벤트-수집(User-Activity)-운영-런북) | `3-team-Tasteam-be/docs/spec/tech/user-activity/RUNBOOK.md` | stubbed |  |
| [`[Tech-Specs]-사용자-이벤트-수집(User-Activity)-추적성-Traceability`]([Tech-Specs]-사용자-이벤트-수집(User-Activity)-추적성-Traceability) | `3-team-Tasteam-be/docs/spec/tech/user-activity/TRACEABILITY.md` | stubbed |  |
| [`[Tech-Specs]-사용자-이벤트-수집(User-Activity)-테크-스펙`]([Tech-Specs]-사용자-이벤트-수집(User-Activity)-테크-스펙) | (없음) | - |  |
| [`[Tech-Specs]-알림(Notification)-테크-스펙`]([Tech-Specs]-알림(Notification)-테크-스펙) | `3-team-Tasteam-be/docs/spec/tech/notification/README.md`<br>`docs/spec/tech/notification/README.md`<br>`docs/spec/tech/notification/architecture.md`<br>`project/도메인 설계서/알림(Notification)/알림(Notification)_테크스펙.md` | stubbed |  |
| [`[Tech-Specs]-음식점(Restaurant)-테크-스펙`]([Tech-Specs]-음식점(Restaurant)-테크-스펙) | `3-team-Tasteam-be/docs/spec/tech/restaurant/README.md` | stubbed |  |
| [`[Tech-Specs]-음식점·리뷰(Restaurant·Review)-테크-스펙`]([Tech-Specs]-음식점·리뷰(Restaurant·Review)-테크-스펙) | `project/도메인 설계서/음식점+리뷰(Restaurant+Review)/음식점+리뷰(Restaurant+Review)_테크스펙.md`<br>`project/도메인 설계서/음식점+리뷰(Restaurant+Review)/음식점.md` | stubbed |  |
| [`[Tech-Specs]-이벤트-공지(Event-Notice)-테크-스펙`]([Tech-Specs]-이벤트-공지(Event-Notice)-테크-스펙) | `3-team-Tasteam-be/docs/spec/tech/event/README.md` | stubbed |  |
| [`[Tech-Specs]-이벤트-드리븐-아키텍처-설계`]([Tech-Specs]-이벤트-드리븐-아키텍처-설계) | `project/도메인 설계서/async/이벤트_드리븐_아키텍처_설계.md` | stubbed |  |
| [`[Tech-Specs]-인증(Auth)-테크-스펙`]([Tech-Specs]-인증(Auth)-테크-스펙) | `3-team-Tasteam-be/docs/spec/tech/auth/README.md`<br>`project/도메인 설계서/인증(Auth)/인증(Auth) 테크 스펙.md`<br>`project/도메인 설계서/인증(Auth)/review/인증(Auth)_테크스펙_점검_메모.md` | stubbed |  |
| [`[Tech-Specs]-채팅(Chat)-테크-스펙`]([Tech-Specs]-채팅(Chat)-테크-스펙) | `3-team-Tasteam-be/docs/spec/tech/chat/README.md`<br>`project/도메인 설계서/채팅(Chat)/채팅(Chat)_테크스펙.md`<br>`project/도메인 설계서/채팅(Chat)/채팅(Chat)_실시간_멀티인스턴스_확장_논의.md` | stubbed |  |
| [`[Tech-Specs]-추천(Recommendation)-테크-스펙`]([Tech-Specs]-추천(Recommendation)-테크-스펙) | `project/도메인 설계서/추천(Recommendation)/추천(Recommendation)_테크스펙.md`<br>`project/도메인 설계서/추천(Recommendation)/AI팀_추천시스템_데이터명세.md` | stubbed |  |
| [`[Tech-Specs]-파일(File)-도메인`]([Tech-Specs]-파일(File)-도메인) | `3-team-Tasteam-be/docs/spec/tech/file/README.md`<br>`project/도메인 설계서/파일(File)/파일(File)_테크스팩.md` | stubbed |  |
| [`[Tech-Specs]-회원(Member)-테크-스펙`]([Tech-Specs]-회원(Member)-테크-스펙) | `3-team-Tasteam-be/docs/spec/tech/member/README.md`<br>`project/도메인 설계서/회원(Member)/회원(Member)_테크스펙.md` | stubbed |  |
