| 항목 | 내용 |
|---|---|
| 문서 제목 | 사용자 이벤트 수집(User Activity Collection) - Wiki 원본 |
| 문서 목적 | “분석/추천” 테크 스펙과 “실제 구현/운영 문서”의 범위를 분리하고, 사용자 이벤트 수집 모듈의 원본 문서 링크를 제공한다. |
| 작성 및 관리 | Backend Team |
| 최초 작성일 | 2026.02.28 |
| 최종 수정일 | 2026.02.28 |
| 문서 버전 | v1.0 |

<br>

# 사용자 이벤트 수집(User Activity Collection)

---

## 1) 목표/관점/범위 차이 (왜 문서가 여러 개냐)

다음 2종류 문서는 **목표/관점/범위가 다르기 때문에** 동시에 존재한다.

### A. Wiki `[Tech-Specs]-분석(Analytics)-테크-스펙`

- 목표: 아키텍처/데이터 모델/정합성/확장 전략을 “설계 기준”으로 고정
- 관점: 설계 및 계약(Contract) 중심
- 범위: outbox 패턴, 테이블 설계, 멱등성, dispatch 설계, 이벤트 드리븐 전환 원칙 등

### B. “사용자 이벤트 수집” 구현/운영 문서 (본 묶음)

- 목표: 현재 브랜치 기준의 **실제 코드 구현**과 **운영 복구 절차**를 한 번에 역추적 가능하게 유지
- 관점: 패키지/클래스/런타임 플로우/운영 시그널/재처리 지점 중심
- 범위: 코드 책임 분리(패키지), 운영 런북, Traceability(이슈/PR/커밋/테스트 근거), 스펙-코드 불일치 갭 리포트

즉,
- “설계/정책/데이터 모델을 정하고 싶다” -> Analytics/Recommendation Tech-Spec을 본다.
- “지금 코드가 실제로 어떻게 동작/복구되나” -> 아래 구현/운영/추적성 문서를 본다.

---

## 2) 관련 원본 문서 링크

- 설계(테크 스펙)
  - [\[Tech-Specs\]-분석(Analytics)-테크-스펙]([Tech-Specs]-분석(Analytics)-테크-스펙)
  - [\[Tech-Specs\]-추천(Recommendation)-테크-스펙]([Tech-Specs]-추천(Recommendation)-테크-스펙)

- 구현/운영(원본)
  - [\[Tech-Specs\]-사용자-이벤트-수집(User-Activity)-구현-현황]([Tech-Specs]-사용자-이벤트-수집(User-Activity)-구현-현황)
  - [\[Tech-Specs\]-사용자-이벤트-수집(User-Activity)-운영-런북]([Tech-Specs]-사용자-이벤트-수집(User-Activity)-운영-런북)
  - [\[Tech-Specs\]-사용자-이벤트-수집(User-Activity)-추적성-Traceability]([Tech-Specs]-사용자-이벤트-수집(User-Activity)-추적성-Traceability)

---

## 3) MQ 설정 주의

`tasteam.message-queue.enabled`는 프로퍼티가 존재하지만, 현재 구현에서는 provider 분기(`tasteam.message-queue.provider != none`)가 실질적인 ON/OFF 역할을 한다.

