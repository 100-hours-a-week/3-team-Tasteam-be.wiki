
항목 | 내용
-- | --
문서 제목 | 그룹–하위그룹(Group–Subgroup) 테크 스펙
문서 목적 | 그룹 및 하위그룹 도메인의 요구사항·데이터 모델·API 계약·정책을 정의하여 구현/리뷰/테스트 기준으로 활용한다.
작성 및 관리 | Backend Team
최초 작성일 | YYYY.MM.DD
최종 수정일 | YYYY.MM.DD
문서 버전 | v1.0

# 그룹-서브그룹(Group-Subgroup) - BE 테크스펙

---

# [1] 배경 (Background)

## [1-1] 프로젝트 목표 (Objective)

사용자가 그룹의 기본 정보를 확인하고, 음식점 카테고리별로 해당 그룹이 리뷰를 작성한 음식점 목록을 탐색한다.또한 해당 그룹의 하위그룹 목록을 확인하고,이름 기반 검색을 통해 원하는 하위그룹을 탐색할 수 있다.

- 핵심 결과 (Key Result) 1: 그룹 상세 조회(GET /api/v1/groups/{groupId}) p95 TBDms 달성(그룹 기본 정보 + 카테고리별 음식점 목록)
- 핵심 결과 (Key Result) 2: 그룹 기준 음식점 목록 조회(GET /api/v1/groups/{groupId}/restaurants) p95 TBDms 달성(카테고리 필터 적용)
- 핵심 결과 (Key Result) 3: 하위그룹 목록 및 검색(GET /api/v1/groups/{groupId}/subgroups) p95 TBDms 달성(이름 기반 검색 포함)

## [1-2] 문제 정의 (Problem)

- 그룹 상세 화면에서 **그룹 단위 데이터**와 **하위그룹 단위 활동 결과**가 함께 노출된다.
    
    → 책임 경계가 명확하지 않으면 도메인 복잡도가 급격히 증가한다.
    
- 리뷰는 항상 **그룹 컨텍스트**를 가지지만 실제 활동 단위는 **하위그룹**일 수 있다.
    
    → 이를 동일 도메인으로 단순 처리하면 권한 검증·에러 기준이 혼재된다.
    
- 하위그룹을 단순 컬럼이나 옵션으로 모델링할 경우 인원수 기반 정렬, 이름 검색, 하위그룹 단위 권한 확장을 안정적으로 제공하기 어렵다.
- 그룹 상태 변경(ACTIVE/INACTIVE/DELETED) 시 하위그룹·하위그룹 멤버·리뷰 노출 정책이 불명확해질 수 있다.
- 조회 중심(Group)과 활동 중심(Subgroup)을 분리하지 않으면 성능 지표(p95), 에러 지표(403/409/5xx), 운영 책임 범위를 정의하기 어렵다.

## [1-3] 가설 (Hypothesis)

그룹과 하위그룹을 **독립 도메인(단, 강한 관계)**으로 모델링하고 조회 중심(Group)과 참여/행위 중심(Subgroup)을 분리하면 권한·상태·성능 기준이 명확해지고, 구현/테스트/운영 안정성이 향상된다.

---

# [2] 목표가 아닌 것 (Non-goals)

- 하위그룹 채팅(실시간/읽음/알림)
- 음식점 찜 등록/해제/목록
- 그룹 추천/랭킹/AI 자동 분류
- 관리자용 그룹/하위그룹 운영 백오피스
- 알림 전송 파이프라인(푸시/이메일)
- 그룹/하위그룹 탈퇴

---

# [3] 설계 및 기술 자료 (Architecture and Technical Documentation)

## [3-1] 도메인 모델 개요

- 그룹–하위그룹 관계 정의
    - `Group 1 : N Subgroup`
    - `Group 1 : N GroupMember`
    - `Subgroup 1 : N SubgroupMember`
- 핵심 식별자
    - Group: `group.id`
    - Subgroup: `subgroup.id`
- 상태 모델 요약
    - Group: `ACTIVE | INACTIVE`
    - Subgroup: `ACTIVE | INACTIVE`

---

## [3-2] 권한 및 책임 모델

- 그룹 레벨 권한
    - 그룹 상세/음식점 목록: `PUBLIC`
    - 그룹 가입: 정책에 따라 `PUBLIC` 또는 인증 필요
    - 그룹 생성: `ADMIN`
- 하위그룹 레벨 권한
    - 하위그룹 목록 조회: 그룹 멤버
    - 하위그룹 상세: 하위 그룹 멤버
    - 하위그룹 참여: 그룹 멤버
- 관리자/운영자 역할
    - 그룹 생성
        - 현재 정책 기준으로 그룹 생성은 관리자(ADMIN) 권한으로 제한한다.
        - 향후 운영 정책 변경에 따라, 그룹 생성 권한을 사용자(USER)에게 위임하는 확장 가능성을 고려한다.
    - 그룹 비활성화(INACTIVE)
        - 운영 정책 또는 문제 발생시 그룹을 `INACTIVE`상태로 전환할 수 있다.
        - 비활성화된 그룹은 사용자 조회, 참여대상에서 제외된다.
    - 비정상 하위그룹 관리
        - 정책 위반 또는 문제 발생 하위그룹을 `INACTIVE` 상태로 전환할 수 있다.
- 인증(Auth) 도메인과의 경계
    - 인증/토큰 검증: Auth 도메인
    - 그룹/하위그룹 멤버 여부 판단: 본 도메인 책임

---

## [3-3] 모듈 구성

- group 모듈
    - 그룹 생성 및 기본 정보 관리
    - 그룹 상태 관리(`ACTIVE / INACTIVE`)
    - 그룹 가입 정책(`EMAIL / PASSWORD`) 적용
    - 그룹 노출 여부 판단
- subgroup 모듈
    - 하위그룹 생성 및 기본 정보 관리
    - 하위그룹 상태 관리(`ACTIVE / INACTIVE`)
    - 하위그룹 참여 정책(`FREE / PASSWORD`) 적용
- membership 모듈
    - 그룹 멤버십 관리: `group_member`
    - 하위그룹 멤버십 관리: `subgroup_member`
    - 그룹/하위그룹 소속 여부 검증
    - 중복 가입 방지 및 권한 판단 기준 제공

**외부 의존**
```mermaid
flowchart LR

subgraph Domains["Core Domains"]
  Group[Group Domain]
  Subgroup[Subgroup Domain]
  Membership[Membership]
end

subgraph Auth["Auth Domain"]
  AUTH[Auth / Security]
end

subgraph Restaurant["Restaurant Context"]
  REST[Restaurant Domain]
  REVIEW[Review Domain]
end

AUTH -->|memberId, role| Group
AUTH -->|memberId| Membership

Group --> Subgroup
Group --> Membership
Subgroup --> Membership

Group -->|context-based read| REST
Group -->|context-based read| REVIEW

%% 레이어/역할 기반 색상
classDef layerClient fill:#E3F2FD,stroke:#1D4ED8,color:#0F172A,stroke-width:1.2px;
classDef layerApi fill:#ECFDF3,stroke:#16A34A,color:#0F172A,stroke-width:1.2px;
classDef layerService fill:#FFF7ED,stroke:#EA580C,color:#0F172A,stroke-width:1.2px;
classDef layerData fill:#FEF2F2,stroke:#DC2626,color:#0F172A,stroke-width:1.2px;
classDef layerExternal fill:#F8FAFC,stroke:#475569,color:#0F172A,stroke-width:1.2px;
classDef layerDecision fill:#FFF1F2,stroke:#E11D48,color:#0F172A,stroke-width:1.2px;
classDef layerCore fill:#F1F5F9,stroke:#334155,color:#0F172A,stroke-width:1.2px;
class AUTH,Group layerApi;
class REST,REVIEW,Subgroup layerService;
class Membership layerExternal;

%% 서브그래프 강조
style Domains fill:#EFF6FF,stroke:#2563EB,stroke-width:1px,color:#0F172A;
style Auth fill:#F0FDF4,stroke:#16A34A,stroke-width:1px,color:#0F172A;
style Restaurant fill:#FFF7ED,stroke:#EA580C,stroke-width:1px,color:#0F172A;

linkStyle default stroke:#64748B,stroke-width:1.1px;
```

---

## [3-4] 정책(Policy)

- 그룹 생성 정책
    - 그룹 생성은 관리자(ADMIN) 권한으로만 허용한다.
    - 그룹은 생성 시 가입 방식(`join_type`)을 반드시 지정해야 한다.
        - `EMAIL` : 이메일 도메인 기반 가입
        - `PASSWORD` : 비밀번호 기반 가입
    - `EMAIL` 유형 그룹 생성 시:
        - `email_domain` 값은 필수이다.
        - 가입 시 사용자의 이메일 도메인이 그룹의 `email_domain`과 일치해야 한다.
        - 이메일 인증 절차를 통과하지 못한 사용자는 가입할 수 없다.
    - `PASSWORD` 유형 그룹 생성 시:
        - 그룹 비밀번호는 필수이며, 서버에 해시 처리하여 저장한다.
        - 가입 시 입력한 비밀번호 검증 성공 시에만 가입을 허용한다.
    - 그룹은 생성 직후 기본 상태를 `ACTIVE`로 가진다.
    - 동일한 이름의 그룹 중복 생성은 허용하지 않는다(정책 기준, 제약 방식은 DB/애플리케이션 레벨에서 강제).
- 하위그룹 생성 정책
    - 하위그룹은 해당 그룹의 멤버만 생성할 수 있다.
    - 하위그룹 생성 시 반드시 **참여 방식(`join_type`)**을 지정해야 한다.
        - `OPEN` : 별도 검증 없이 즉시 참여 가능
        - `PASSWORD` : 비밀번호 검증 성공 시 참여 가능
    - `PASSWORD` 유형 하위그룹 생성 시:
        - 하위그룹 비밀번호는 필수이며, 서버에 해시 처리하여 저장한다.
    - 하위그룹은 생성 시 자동으로 `ACTIVE` 상태가 된다.
    - 동일 그룹 내에서 하위그룹 이름은 중복될 수 없다.
    - 비활성화(`INACTIVE`) 상태의 그룹에서는 하위그룹을 생성할 수 없다.
- 가입/노출 정책
    - 그룹 노출 정책
        - `status=ACTIVE` 인 그룹만 사용자에게 노출된다.
        - `INACTIVE` 그룹은 목록/검색/직접 접근 모두에서 제외된다.
    - 그룹 가입 정책
        - 그룹의 `join_type` 에 따라 가입 방식이 결정된다.
            - `EMAIL` : 지정된 이메일 도메인 인증 성공 시 가입 가능
            - `PASSWORD` : 그룹 비밀번호 검증 성공 시 가입 가능
    - 하위그룹 노출 정책
        - `status=ACTIVE` 인 하위그룹만 그룹 멤버에게 노출된다.
        - 그룹 멤버가 아닌 경우 하위그룹 목록/상세 접근이 불가능하다.
    - **하위그룹 가입 정책**
        - 그룹 멤버만 하위그룹 가입을 시도할 수 있다.
        - 하위그룹의 `join_type` 에 따라 참여 방식이 결정된다.
            - `OPEN` : 검증 없이 즉시 참여
            - `PASSWORD` : 하위그룹 비밀번호 검증 성공 시 참여
    - **공통 제한**
        - 비활성화(`INACTIVE`) 상태의 그룹/하위그룹에는 신규 가입이 불가능하다.
        - 이미 가입된 멤버의 기존 소속 정보는 유지하되, 신규 활동은 제한된다.
- 중복 방지 정책
    - **그룹 중복 방지**
        - 동일한 이름의 그룹은 중복 생성할 수 없다.
        - 그룹 이름 중복 여부는 생성 시점에 검증한다.
        - 중복 기준은 `group.name` 단일 기준으로 한다.
    - **하위그룹 중복 방지**
        - 동일 그룹 내에서 하위그룹 이름은 중복될 수 없다.
        - 중복 기준은 `(group_id, subgroup.name)` 조합이다.
        - 그룹이 다른 경우에는 동일한 하위그룹 이름을 허용한다.
    - **멤버십 중복 방지**
        - 하나의 사용자는 동일 그룹에 중복 가입할 수 없다.
        - 하나의 사용자는 동일 하위그룹에 중복 참여할 수 없다.
        - 중복 가입/참여 요청은 멱등하게 처리하거나 오류로 응답한다(정책 고정).
- 삭제/비활성 정책
    - **공통 원칙**
        - 그룹 및 하위그룹은 **물리 삭제를 수행하지 않는다.**
        - 모든 삭제 개념은 `status` 기반의 **소프트 비활성화(INACTIVE)** 로 처리한다.
    - **그룹 비활성화 정책**
        - 그룹이 `INACTIVE` 상태로 전환되면:
            - 그룹 상세/목록/검색에서 노출되지 않는다.
            - 신규 그룹 가입 및 하위그룹 생성이 불가능하다.
        - 그룹 비활성화 시, 소속된 모든 하위그룹은 자동으로 `INACTIVE` 처리된다.
    - **하위그룹 비활성화 정책**
        - 하위그룹이 `INACTIVE` 상태로 전환되면:
            - 하위그룹 목록/상세에서 노출되지 않는다.
            - 신규 하위그룹 참여가 불가능하다.
        - 기존 하위그룹 멤버십 데이터는 유지한다.
    - **멤버십 데이터 정책**
        - `group_member`, `subgroup_member` 데이터는 비활성화 시 삭제하지 않는다.
        - 상태 변경 이후에도 이력 및 참조 목적의 조회는 가능하다.
        - 활동성 판단 시에는 항상 상위 그룹/하위그룹의 `status=ACTIVE` 여부를 함께 검증한다.

---

## [3-5] 생명주기 / 상태 관리

- 그룹 생명주기
    - `ACTIVE` → `INACTIVE`
    - 그룹은 생성 직후 `ACTIVE` 상태가 된다.
    - `INACTIVE` 상태의 그룹은 사용자에게 노출되지 않는다.
- 하위그룹 생명주기
    - `ACTIVE` → `INACTIVE`
    - 하위그룹은 생성 직후 `ACTIVE` 상태가 된다.
    - `INACTIVE` 상태의 하위그룹은 사용자에게 노출되지 않는다.
- 상태 전이 규칙
    - `ACTIVE` → `INACTIVE`
        - 관리자 또는 운영 정책에 의해 전환 가능
    - `INACTIVE` → `ACTIVE`
        - 기본 정책상 허용하지 않는다(재활성화 불가)
    - 상위 그룹이 `INACTIVE` 인 경우:
        - 소속된 모든 하위그룹은 자동으로 `INACTIVE` 처리된다.
    - 하위그룹의 상태는 상위 그룹의 상태를 초과할 수 없다.
- Soft Delete 정책
    - 그룹 및 하위그룹은 물리 삭제하지 않는다.
    - 삭제 개념은 `status=INACTIVE` 전환으로 처리한다.
    - `INACTIVE` 데이터는:
        - 사용자 조회/목록/검색 대상에서 제외된다.
        - 운영 목적의 조회에서는 접근 가능하다.
    - 멤버십(`group_member`, `subgroup_member`) 데이터는 삭제하지 않는다.
    - 모든 조회 쿼리는 기본적으로 `status=ACTIVE` 조건을 포함해야 한다.

---

## [3-6] 핵심 Flow

- 그룹 생성 Flow
- 하위그룹 생성 Flow
- 그룹 가입 Flow
- 하위그룹 참여 Flow
- 예외/실패 Flow

---

## [3-7] 데이터베이스 스키마 (ERD)

[ERD 링크](https://www.erdcloud.com/d/TXZ3CApePpKwEyacT)
```mermaid
erDiagram
    Group ||--o{ GroupMember : has
    Group ||--o{ Subgroup : has
    Group ||--o{ GroupAuthCode : issues

    Subgroup ||--o{ SubgroupMember : has
```
---

## [3-8] 테이블 정의

[테이블 정의서]([ERD]-테이블-정의서)

### [3-8-1] **group**

**역할**

- 그룹 도메인의 **마스터 테이블**
- 모든 그룹 단위 기능(가입, 하위그룹, 리뷰, 권한)의 **기준 엔티티**

**핵심 구현 전제**

- 그룹은 항상 `ACTIVE / INACTIVE` 상태로만 관리한다.
- 사용자 대상 조회는 `status = 'ACTIVE'` 조건을 기본으로 한다.
- 그룹은 물리 삭제하지 않는다.
- 그룹은 하위그룹, 그룹 멤버, 가입 인증 코드의 **상위 컨텍스트**다.

**삭제/비활성 정책**

- `status = INACTIVE` 전환으로 소프트 비활성화
- 비활성화된 그룹은 사용자 조회/가입/하위그룹 생성 대상에서 제외
- 그룹이 `INACTIVE` 되면 모든 하위그룹은 자동으로 `INACTIVE`

**설계 근거**

- 그룹을 기준 엔티티로 유지하여 하위 도메인 확장 시 결합도 최소화
- 상태 기반 관리로 이력 보존 및 운영 대응 용이

**인덱스**

- `PRIMARY KEY (id)`
- `PARTIAL INDEX (status = 'ACTIVE')`
- `INDEX (name)`
- `GIST INDEX (location) WHERE status = 'ACTIVE'`
- 전제
    - 모든 사용자 대상 조회는 `status = 'ACTIVE'` 조건을 포함한다.
    - 위치 기반 조회는 활성 그룹만 대상으로 한다.

### [3-8-2] **group_member**

**역할**

- 그룹과 회원 간 **N:M 관계를 해소하는 멤버십 테이블**
- 회원의 그룹 가입/탈퇴 이력 관리

**핵심 구현 전제**

- 동일 회원은 동일 그룹에 중복 가입할 수 없다.
- 탈퇴는 `deleted_at` 기반 소프트 삭제로 처리한다.
- 재가입 시 기존 레코드를 재사용한다.

**삭제 정책**

- 물리 삭제 지양
- 그룹 소프트 삭제 시 함께 소프트 삭제
- 이력 분석 목적의 데이터는 유지한다.

**설계 근거**

- 그룹 단위 권한, 역할 확장을 고려한 독립 멤버십 구조

**인덱스**

- `UNIQUE INDEX (group_id, member_id)`
- `PARTIAL INDEX (group_id) WHERE deleted_at IS NULL`
- `PARTIAL INDEX (member_id) WHERE deleted_at IS NULL`
- 전제
    - 멤버 목록 조회 및 소속 그룹 조회 모두 소프트 삭제 제외 조건을 기본으로 한다.

### [3-8-3] **group_auth_code**

**역할**

- 그룹 가입을 위한 인증 코드 관리

**핵심 구현 전제**

- 인증 코드는 만료 시 자동 무효화된다.
- 그룹당 여러 인증 코드 발급이 가능하다.
- 인증 코드는 가입 검증 용도로만 사용된다.

**삭제 정책**

- 만료 데이터는 배치 작업으로 정리 가능

**설계 근거**

- 공식/비공식 그룹 가입 방식 확장 대응
- 비밀번호·이메일 인증과의 역할 분리

**인덱스**

- `UNIQUE INDEX (code)`
- `INDEX (group_id, created_at DESC)`
- `INDEX (expires_at)`
- 전제
    - 최신 코드 조회 및 만료 코드 정리가 주요 조회 패턴이다.

### [3-8-4] **subgroup**

**역할**

- 그룹 내부 활동 단위인 **하위그룹 관리 테이블**

**핵심 구현 전제**

- 하위그룹은 반드시 하나의 그룹에 종속된다.
- 하위그룹은 단독으로 존재할 수 없다.
- 상태는 `ACTIVE / INACTIVE` 로만 관리한다.

**삭제/비활성 정책**

- 물리 삭제 없음
- 상위 그룹이 `INACTIVE` 되면 자동으로 `INACTIVE`

**설계 근거**

- 그룹 내부 커뮤니티/활동 단위 확장에 유연
- 그룹 컨텍스트를 벗어나지 않도록 강한 종속 관계 유지

**인덱스**

- `PARTIAL INDEX (group_id, created_at DESC) WHERE status = 'ACTIVE'`
- `PARTIAL INDEX (name, created_at DESC) WHERE status = 'ACTIVE'`
- **전제**
    - 사용자 노출 대상은 항상 활성 하위그룹만 포함한다.

### [3-8-5] **subgroup_member**

**역할**

- 하위그룹과 회원 간의 참여 관계 관리

**핵심 구현 전제**

- 하위그룹 참여는 그룹 멤버에게만 허용된다.
- 중복 참여는 허용하지 않는다.
- 탈퇴는 소프트 삭제로 처리한다.

**삭제 정책**

- 물리 삭제 지양
- 그룹/하위그룹 비활성화 시 소프트 삭제

**설계 근거**

- 하위그룹 단위 권한·활동 확장 고려
- 참여 이력 보존을 통한 운영·분석 대응

**인덱스**

- `UNIQUE INDEX (subgroup_id, member_id)`
- `PARTIAL INDEX (subgroup_id) WHERE deleted_at IS NULL`
- `PARTIAL INDEX (member_id) WHERE deleted_at IS NULL`
- **전제**
    - 참여 여부 및 참여 목록 조회 시 소프트 삭제 제외가 기본이다.

---

## [3-9] API 명세 (API Specifications)

### [3-9-1] 그룹 생성 (관리자)

**POST /groups**

권한

- ADMIN

요청/응답 및 에러 코드

- 그룹 생성 (관리자) (POST /api/v1/groups)

처리 로직

- 요청 Body의 필수 필드(name, joinType)를 검증한다.
- joinType에 따라 이메일 도메인 또는 비밀번호 정책을 검증한다.
- 주소 및 위치 정보가 포함된 경우 형식 유효성을 검증한다.
- 그룹 엔티티를 생성한다.
- 그룹 상태를 `ACTIVE`로 설정한다.
- 생성된 그룹 정보를 DTO로 구성하여 반환한다.

트랜잭션 범위

- 단일 트랜잭션
- 그룹 기본 정보 생성은 원자적으로 처리된다.

동시성/멱등성

- 멱등하지 않음
- 동일 요청 반복 시 중복 그룹이 생성될 수 있다.

---

### [3-9-2] 그룹 상세 조회

**GET /groups/{groupId}**

권한

- PUBLIC

요청/응답 및 에러 코드

- 그룹 상세 조회 (GET /api/v1/groups/{groupId})

처리 로직

- groupId 유효성을 검증한다.
- 그룹 존재 여부를 확인한다.
- 그룹 상태가 `ACTIVE`인지 확인한다.
- 그룹 기본 정보를 조회한다.
- 그룹에 속한 하위그룹 요약 정보를 조회한다.
- 그룹 상세 DTO를 구성하여 반환한다.

트랜잭션 범위

- 없음 (Read-only)

동시성/멱등성

- Read API로서 멱등
- 조회 시점 기준 스냅샷을 반환한다.

---

### [3-9-3] 그룹 정보 수정 (관리자)

**PATCH /groups/{groupId}**

권한

- ADMIN

요청/응답 및 에러 코드

- 그룹 정보 수정 (PATCH /api/v1/groups/{groupId})

처리 로직

- groupId 유효성을 검증한다.
- 그룹 존재 여부를 확인한다.
- 요청 Body의 수정 가능 필드를 검증한다.
- 그룹 기본 정보를 갱신한다.
- 수정된 그룹 정보를 반환한다.

트랜잭션 범위

- 단일 트랜잭션

동시성/멱등성

- 멱등하지 않음
- 동일 요청이라도 수정 시각은 갱신된다.

---

### [3-9-4] 그룹 삭제 (비활성화)

**DELETE /groups/{groupId}**

권한

- ADMIN

요청/응답 및 에러 코드

- 그룹 삭제 (DELETE /api/v1/groups/{groupId})

처리 로직

- groupId 유효성을 검증한다.
- 그룹 존재 여부를 확인한다.
- 그룹 상태를 `INACTIVE`로 변경한다.
- 해당 그룹에 속한 모든 하위그룹을 `INACTIVE`로 일괄 변경한다.

트랜잭션 범위

- 단일 트랜잭션
- 그룹 및 하위그룹 상태 변경은 원자적으로 처리된다.

동시성/멱등성

- 멱등
- 이미 비활성화된 그룹에 대한 재요청도 동일하게 처리된다.

---

### [3-9-5] 그룹 멤버 목록 조회 (관리자)

**GET /groups/{groupId}/members**

권한

- ADMIN

요청/응답 및 에러 코드

- 그룹 멤버 목록 조회 (GET /api/v1/groups/{groupId}/members)

처리 로직

- groupId 유효성을 검증한다.
- 그룹 존재 여부를 확인한다.
- 그룹에 속한 활성 멤버 목록을 조회한다.
- cursor 기반 페이징 조건을 적용한다.
- 멤버 요약 DTO 목록을 반환한다.

트랜잭션 범위

- 없음 (Read-only)

동시성/멱등성

- Read API로서 멱등

---

### [3-9-6] 하위그룹 생성

**POST /groups/{groupId}/subgroups**

권한

- GROUP_MEMBER

요청/응답 및 에러 코드

- 하위그룹 생성 (POST /api/v1/groups/{groupId}/subgroups)

처리 로직

- groupId 유효성을 검증한다.
- 그룹 존재 여부 및 상태(`ACTIVE`)를 확인한다.
- 요청 사용자가 그룹 멤버인지 확인한다.
- 하위그룹 생성 요청 필드를 검증한다.
- 하위그룹 엔티티를 생성한다.
- 하위그룹 상태를 `ACTIVE`로 설정한다.

트랜잭션 범위

- 단일 트랜잭션

동시성/멱등성

- 멱등하지 않음
- 동일 요청 반복 시 중복 하위그룹이 생성될 수 있다.

---

### [3-9-7] 하위그룹 상세 조회

**GET /subgroups/{subgroupId}**

권한

- PUBLIC

요청/응답 및 에러 코드

- 하위그룹 상세 조회 (GET /api/v1/subgroups/{subgroupId})

처리 로직

- subgroupId 유효성을 검증한다.
- 하위그룹 존재 여부를 확인한다.
- 하위그룹 상태가 `ACTIVE`인지 확인한다.
- 하위그룹 기본 정보를 조회하여 반환한다.

트랜잭션 범위

- 없음 (Read-only)

동시성/멱등성

- Read API로서 멱등

---

### [3-9-8] 그룹 리뷰 기반 음식점 목록 조회

**GET /groups/{groupId}/reviews**

권한

- PUBLIC

요청/응답 및 에러 코드

- 그룹 리뷰 기반 음식점 목록 조회 (GET /api/v1/groups/{groupId}/reviews)

처리 로직

- groupId 유효성을 검증한다.
- 그룹 존재 여부 및 상태를 확인한다.
- 그룹 멤버가 작성한 리뷰를 기준으로 음식점 목록을 조회한다.
- category 필터가 존재할 경우 조건에 포함한다.
- cursor 기반 페이징 조건을 적용한다.
- 요약 DTO 목록을 반환한다.

트랜잭션 범위

- 없음 (Read-only)
- 동시성/멱등성
- Read API로서 멱등
- 리뷰 생성/삭제와 동시 발생 시 조회 시점 기준 결과를 반환한다.

---

## [3-10] 기술 스택 (Technology Stack)

### Backend

- **Java 21**
- **Spring Boot 3**
- Spring Web (REST API)
- Spring Validation
- Spring Transaction

### Persistence / ORM

- Spring Data JPA (Hibernate)
- QueryDSL
    - 그룹/하위그룹 목록
    - 멤버십 기반 조건 조회
    - 상태(`ACTIVE / INACTIVE`) 필터링

### Database

- **PostgreSQL**
- Partial Index
    - `status = 'ACTIVE'` 조건 인덱싱
- Cursor 기반 페이징 전략

### Cache

- **Redis**
    - 그룹/하위그룹 목록 캐싱
    - 멤버십 조회 결과 캐싱(읽기 부하 완화)
    - 캐시 미스 시 RDB fallback

### Security / Authorization

- Spring Security
- JWT 기반 인증
- 그룹/하위그룹 권한 검증 로직 분리
- 역할 기반 접근 제어 (ADMIN / GROUP_MEMBER)

### External Dependency

- Authentication Domain
    - 인증된 `memberId`, `role` 정보 신뢰
- Restaurant / Review Domain
    - 그룹 컨텍스트 기반 읽기 전용 의존

# [4] 이외 고려사항 (Other Considerations)

## [4-1] 고려사항 체크리스트

- **정합성**
    - 그룹–하위그룹–멤버십 간 상태 불일치 방지
    - 비활성 그룹/하위그룹에 대한 접근 차단 일관성
- **권한 충돌**
    - 그룹 권한과 하위그룹 권한 간 충돌 가능성
    - 관리자/일반 멤버 권한 경계
- **성능**
    - 대규모 그룹 멤버 수 증가 시 조회 성능
    - 하위그룹 목록/검색 쿼리 부하
- **확장성**
    - 그룹 내 역할(Role) 확장 가능성
    - 그룹 유형(공식/비공식) 정책 확장
- **운영/관측성**
    - 그룹 생성/비활성화 이력 추적
    - 가입/탈퇴 패턴 분석 가능성

---

## [4-2] 리스크 및 대응 (Risks & Mitigations)

- 그룹–하위그룹 권한 충돌
    - **리스크**
        - 그룹 멤버가 아니지만 하위그룹에 접근하는 케이스 발생 가능
    - **대응**
        - 모든 하위그룹 접근 시 상위 그룹 멤버십 선검증
        - 권한 검증을 Membership 모듈로 일원화
- 대규모 그룹 확장 리스크
    - **리스크**
        - 그룹 멤버 수 증가에 따른 조회 성능 저하
    - **대응**
        - Partial Index 기반 ACTIVE 데이터만 조회
        - 페이징/검색 쿼리 표준화
- 데이터 정합성 리스크
    - **리스크**
        - 그룹 비활성화 후 하위그룹/멤버 데이터 노출
    - **대응**
        - 상태 전이 규칙 강제
        - 모든 조회에 status 조건 명시

---

# [5] 테스트 (Testing)

- **정상 시나리오**
    - 그룹 생성 → 가입 → 하위그룹 생성 → 참여
- **권한 실패 시나리오**
    - 비멤버의 하위그룹 접근
    - 비활성 그룹 접근
- **상태 전이 테스트**
    - 그룹 ACTIVE → INACTIVE 전환 시 하위그룹 상태 확인
- **동시성 테스트**
    - 다수 사용자 동시 가입/탈퇴 시 중복 방지 검증

---

# [6] 함께 논의할 사항 (Open Questions)

- 그룹 가입 비밀번호 관리는 어떻게 할 것인가?
- 하위그룹 관리자(Role)를 별도로 둘 것인가?
- 그룹 비활성화 시 데이터 접근 허용 범위는 어디까지로 할 것인가?

---

# [7] 용어 정의 (Glossary)

- **Group**
    - 서비스 내 최상위 모임 단위
- **Subgroup**
    - 그룹 내부의 활동 단위
- **Membership**
    - 회원과 그룹/하위그룹 간 소속 관계
- **Role**
    - 회원의 권한 수준(USER, ADMIN)
- **Status**
    - 엔티티의 활성/비활성 상태(ACTIVE, INACTIVE)

---

# [8] 변경 이력 (Change Log)

버전 | 일자 | 작성자 | 변경 내역 | 비고
-- | -- | -- | -- | --
v1.0 | 2026.01.17 | sei | 최초 작성 | -

