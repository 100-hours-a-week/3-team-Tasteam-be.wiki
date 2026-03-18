| 항목 | 내용 |
|---|---|
| 문서 제목 | 백엔드 기술 의사결정 기록 (Architecture Decision Record) |
| 문서 목적 | 본 문서는 백엔드 시스템의 기술적 의사결정, 설계 선택의 근거, 트레이드오프를 기록하여 <br> 장애 대응이 아닌 **구조적 설계 판단**의 맥락을 팀 내에서 공유·유지하는 것을 목표로 한다. |
| 작성자 | Devon(우승화)_@ImGdevel |
| 작성 및 관리 | Tasteam Team |
| 관련 서비스 / 시스템 | 이미지 파일 시스템 구축 |
| 관련 이슈 / 티켓 | TBD |
| 의사결정 유형 | 아키텍처 결정 |
| 결정 필요 데드라인 | 2026.01.12 |
| 최초 작성일 | 2026.01.11 |
| 최종 수정일 | 2026.01.11 |
| 문서 버전 | v1.0 |

<br>

---

# 1. 요약 (Executive Summary)

- **문제 한 줄 요약**
    
    > 업로드 방식(Multi-Part ↔ Presigned URL) 전환 가능성을 고려할 때, 도메인에 결합된 이미지 구조는 변경 비용을 키우고 Presigned URL 도입 시 미사용 이미지/상태 관리(정리·삭제) 문제를 구조적으로 해결하기 어렵다.
    > 
- **최종 결정 사항**
    
    > Image(File) 도메인을 분리하고, Presigned URL 발급 시 `Image(id)`를 먼저 생성한 뒤 도메인 저장 시점에 `DomainImage`로 연결하며 `Image(PENDING → ACTIVE → DELETED)` 생명주기를 Image 도메인에서 관리한다.
    > 
- **핵심 근거 / 트레이드오프**
    - 업로드 방식 변경 시 도메인 수정 범위를 최소화하고, 도메인별 이미지 로직 중복을 방지한다.
    - 미사용 이미지 정리, Soft Delete 등 운영 정책을 Image 도메인에서 일관되게 적용한다.
    - (트레이드오프) ERD 변경 및 Join 구조가 증가한다. 조회는 “분리 조회 + In-memory Join” 전략으로 완화한다.
- **적용 범위 / 리스크**
    - 범위: Review/Restaurant 등 도메인 이미지 첨부(업로드/연결/조회) 전반
    - 리스크: `PENDING` 미정리 이미지 누적 → 정리 배치/TTL 정책으로 대응

## 목차

- [1. 요약 (Executive Summary)](#1-요약-executive-summary)
- [2. 문제 정의 및 배경 (Problem Statement & Context)](#2-문제-정의-및-배경-problem-statement--context)
- [3. 고려한 대안 및 트레이드오프](#3-고려한-대안-및-트레이드오프)
- [4. 핵심 설계 쟁점 및 판단 기준 (Key Design Questions & Decision Rationale)](#4-핵심-설계-쟁점-및-판단-기준-key-design-questions--decision-rationale)
- [5. 설계 결과 (To-Be Design)](#5-설계-결과-to-be-design)
- [6. 실행 계획 (Implementation Plan)](#6-실행-계획-implementation-plan)
- [7. 기대 효과 (Expected Outcomes)](#7-기대-효과-expected-outcomes)
- [8. 향후 고려 사항](#8-향후-고려-사항)
- [변경 이력](#변경-이력)

<br>

---

# 2. 문제 정의 및 배경 (Problem Statement & Context)

## 2.1 문제 정의 (Why & What)

### 현재 상황

현재 이미지 저장 방식은 **Multi-Part 업로드**와 **S3 Presigned URL** 중 확정되지 않은 상태이다. Presigned URL 방식에 대해 클라우드 측에서는 도메인 미생성으로 인한 미사용 이미지 관리 및 Soft Delete 필요성과 이에 따른 운영 복잡도와 비용 증가를 주요 리스크로 제기하고 있다. 이로 인해 본 논의는 단순한 업로드 방식 선택을 넘어, **이미지 관리 책임을 어디에 둘 것인가에 대한 구조적 검토**로 확장되었다.

### 핵심 문제

**도메인 결합도**

이미지 업로드 로직이 도메인 비즈니스 로직과 결합될 경우, Restaurant / Review 도메인별 업로드 로직 중복, 업로드 시점과 도메인 저장 시점의 강결합, 업로드 방식 변경 시 도메인 전반 수정 필요와 같은 구조적 문제가 발생한다. 이는 업로드 방식 변경이 곧 도메인 구조 변경으로 이어지는 취약한 설계를 의미한다.

**전환 가능성**

현재 트래픽 규모에서는 Presigned URL 방식의 효용이 절대적이지 않으며, 향후 상황에 따라 **Multi-Part ↔ Presigned URL 전환 필요성**이 존재한다. 특정 업로드 방식에 고정된 설계는 장기적인 운영 및 확장 관점에서 리스크가 된다.

<br>


## 2.2 설계 목표

본 설계에서 달성하고자 하는 목표는 다음과 같다.

- **이미지 업로드 방식을 Restaurant / Review 도메인 비즈니스 로직에서 분리한다**
- 업로드 방식 변경 시 **변경 지점을 최소화한다**
- 이미지 업로드를 **확장 가능하고 교체 가능한 컴포넌트로 설계한다**

<br>


## 2.3 현재 시스템 상태 (As-Is)

현재 시스템은 다음과 같은 도메인–이미지 구조를 가진다.


<img width="800" alt="스크린샷 2026-01-11 15 13 12" src="https://github.com/user-attachments/assets/806e7169-cf0a-4d5b-b16d-afb1133c01ec" />


```
Review ──1:N ──ReviewImage
Restaurant ──1:N ──RestaurantImage

```

ReviewImage 및 RestaurantImage는 이미지 파일 메타데이터와 도메인 전용 정보를 동시에 책임지고 있으며, 이미지 업로드는 Multi-Part 방식 중심으로 이루어지고 있다. 이 구조에서는 파일을 독립적으로 관리할 수 없고, 이미지 상태(PENDING, ACTIVE, DELETED)를 표현할 수 있는 개념이 부재하며, 도메인 추가 시 이미지 관련 로직이 반복적으로 증가할 가능성이 존재한다.

<br>

---

# 3. 고려한 대안 및 트레이드오프

<br>


## 3.1 대안 A — 도메인 결합 유지 + Presigned URL (File 도메인 없음)

### 개요

File(Image) 도메인을 분리하지 않고, 기존처럼 `ReviewImage`/`RestaurantImage`가 파일 메타데이터와 정책을 계속 책임지는 방식이다. Presigned URL을 적용하기 위해 업로드 식별자(예: UUID)를 발급하고, 도메인 저장 시점에 해당 식별자를 도메인 이미지 엔티티에 연결(또는 임시 엔티티를 활성화)한다.

```
Review ──1:N ──ReviewImage
Restaurant ──1:N ──RestaurantImage
```

### 저장 흐름

1. Presigned URL 발급 요청 시 업로드 식별자(UUID) 생성
2. 클라이언트가 S3로 직접 이미지 업로드
3. 도메인 저장 시점에 도메인 이미지 엔티티에 식별자 연결(또는 임시 엔티티 활성화)

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant API as Backend API
    participant DIMG as Domain Image (ReviewImage/RestaurantImage)
    participant S3 as S3

    C ->> API: Presigned URL 요청
    API ->> API: UUID 생성
    API ->> S3: Presigned URL 생성
    API -->> C: Presigned URL + UUID 반환

    C ->> S3: 이미지 업로드
    S3 -->> C: Upload Success

    C ->> API: 도메인 저장 요청 (Review/Restaurant + UUID)
    API ->> DIMG: 도메인 이미지 연결(또는 활성화)
    API -->> C: 도메인 저장 완료
```

### 평가

이 방식은 기존 ERD/도메인 구조를 크게 변경하지 않으면서 Presigned URL을 도입할 수 있어 빠른 적용이 가능하다. 다만 파일 정책(상태 관리, 정리, 삭제 등)이 `ReviewImage`/`RestaurantImage`에 계속 분산되며, 도메인 추가 시 중복이 누적된다. 단기 대응에는 유리하지만 장기적인 운영(미사용 이미지 정리/일관 정책 적용)에는 한계가 있다.

<br>


## 3.2 대안 B — File(Image) 도메인 분리

### 개요

Image(File)를 독립 도메인으로 분리하고, Review / Restaurant와의 관계는 매핑 엔티티를 통해 관리한다.

```
Review ──1:N ──ReviewImage ──N:1 ──Image
Restaurant ──1:N ──RestaurantImage ──N:1 ──Image
```

### 저장 흐름

1. Presigned URL 발급 시 Image 엔티티를 `PENDING`으로 생성하고 `imageId`를 반환
2. 클라이언트가 `imageId` 기반 key로 S3에 이미지 업로드
3. 도메인 저장 시 `imageId` 전달
4. DomainImage 매핑 생성 및 Image 상태 전환 (`ACTIVE`)

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant API as Backend API
    participant S3 as S3
    participant DOM as Domain (Review/Restaurant)
    participant IMG as Image Domain

    C ->> API: Presigned URL 요청
    API ->> IMG: Image 생성 (PENDING)
    IMG -->> API: imageId 반환
    API ->> S3: Presigned URL 생성 (imageId 기반 key)
    API -->> C: Presigned URL + imageId 반환

    C ->> S3: 이미지 업로드
    S3 -->> C: Upload Success

    C ->> API: 도메인 저장 요청 (Review/Restaurant + imageId)
    API ->> DOM: 도메인 객체 생성
    DOM ->> IMG: DomainImage 생성
    DOM ->> IMG: Image 활성화 (PENDING → ACTIVE)
    API -->> C: 도메인 저장 완료
```

### 평가

이 구조는 파일 관리 책임을 Image 도메인으로 명확히 분리함으로써 Presigned URL, 상태 관리, 미사용 이미지 정리, 정책 확장 등을 일관되게 처리할 수 있다. 초기 설계 및 ERD 변경 비용과 Join 구조 증가라는 부담은 존재하지만, 중장기 운영과 확장성을 고려할 때 가장 구조적으로 안정적인 선택이다.

<br>


## 3.3 대안 비교 요약

```mermaid
flowchart LR
    A[대안 X <br> 현 구조 유지] -->|변경 비용 최소| ProsA[단기 단순성]
    A -->|확장성 부족| ConsA[운영 한계]

    B[대안 A<br/>도메인 결합 유지 + Presigned] -->|빠른 도입| ProsB[낮은 전환 비용]
    B -->|정책 분산| ConsB[파일 관리 비일관성]

    C[대안 B<br/>File 도메인 분리] -->|책임 분리| ProsC[운영/확장 유연성]
    C -->|초기 비용| ConsC[설계 변경 필요]

%% 레이어/역할 기반 색상
classDef layerClient fill:#E3F2FD,stroke:#1D4ED8,color:#0F172A,stroke-width:1.2px;
classDef layerApi fill:#ECFDF3,stroke:#16A34A,color:#0F172A,stroke-width:1.2px;
classDef layerService fill:#FFF7ED,stroke:#EA580C,color:#0F172A,stroke-width:1.2px;
classDef layerData fill:#FEF2F2,stroke:#DC2626,color:#0F172A,stroke-width:1.2px;
classDef layerExternal fill:#F8FAFC,stroke:#475569,color:#0F172A,stroke-width:1.2px;
classDef layerDecision fill:#FFF1F2,stroke:#E11D48,color:#0F172A,stroke-width:1.2px;
classDef layerCore fill:#F1F5F9,stroke:#334155,color:#0F172A,stroke-width:1.2px;
class A,B layerClient;
class C layerData;
class ConsA,ConsB,ConsC,ProsA,ProsB,ProsC layerExternal;

linkStyle default stroke:#64748B,stroke-width:1.1px;
```

대안 X는 단기 비용 최소화에 유리하지만 구조적 한계가 명확하며, 대안 A는 전환 비용은 낮으나 파일 관리 책임이 도메인에 남는다. 대안 B는 초기 비용을 감수하는 대신, 파일 관리와 업로드 방식 변경에 대한 구조적 유연성을 확보할 수 있다.

<br>

---

# 4. 핵심 설계 쟁점 및 판단 기준 (Key Design Questions & Decision Rationale)

<br>


## 4.1 책임 분리 수준

**설계 쟁점**

파일을 도메인에 종속된 개념으로 유지할 것인가, 아니면 독립된 도메인으로 분리할 것인가는 본 설계의 가장 근본적인 쟁점이다.

**판단 근거**

- 파일은 Restaurant / Review 등 여러 도메인에서 공통적으로 사용될 수 있는 자산이다.
- 업로드 방식, 저장소 구성, 파일 정책은 도메인 모델과 무관하게 변경될 가능성이 높다.
- 파일을 특정 도메인에 귀속시킬 경우, 도메인 변경이 곧 파일 정책 변경으로 전파된다.

**판단 결과**

이러한 특성을 고려할 때, 파일은 특정 도메인의 내부 구현이 아니라 **독립적인 도메인으로 분리하는 것이 구조적으로 타당하다**고 판단하였다.

<br>


## 4.2 업로드 시점과 도메인 저장 시점

**설계 쟁점**

이미지 업로드 시점과 도메인 저장 시점을 동기화할 것인지, 아니면 분리할 것인지에 대한 판단이 필요하였다.

**판단 근거**

- 업로드와 도메인 저장을 강하게 결합할 경우, 업로드 실패 시 롤백 처리와 상태 정합성 유지가 어려워진다.
- 미사용 이미지 관리, 재시도, 정리 정책을 구현하기 위해서는 이미지의 생명주기를 명확히 표현할 필요가 있다.

**판단 결과**

이에 따라 본 설계에서는 업로드 시점과 도메인 저장 시점을 분리하고, 이미지의 생명주기 상태(PENDING → ACTIVE → DELETED)는 **Image 도메인에서 명시적으로 관리**하는 구조를 판단 기준으로 삼았다.

<br>


## 4.3 성능 및 조회 전략

**설계 쟁점**

Domain–Image 분리로 인한 Join 비용 증가가 실제로 문제가 되는지 검토한다.

<br>


**문제되는 접근 (단일 Join)**

```sql
SELECT r.id, r.content, i.id AS image_id
FROM review r
JOIN domain_image di ON di.domain_id = r.id
JOIN image i ON i.id = di.image_id
WHERE r.restaurant_id = :restaurantId;

```

이 방식은 Review가 여러 Image를 가질 경우, Review 본문(대용량 텍스트)이 이미지 개수만큼 반복되어 반환된다.

| 리뷰 ID | 리뷰 내용 | 이미지 |
| --- | --- | --- |
| 리뷰 1 | 리뷰 내용 (1000자) | 이미지 1 |
| 리뷰 1 | 리뷰 내용 (1000자) | 이미지 2 |
| 리뷰 1 | 리뷰 내용 (1000자) | 이미지 3 |

→ 카티션 곱 형태의 결과셋 증가, 메모리·네트워크 비용 상승

**선택한 전략 (분리 조회 + In-memory Join)**

```sql
-- Review 단독 조회
SELECT id, content
FROM review
WHERE restaurant_id = :restaurantId;

-- Image 조회
SELECT di.domain_id, i.storage_key
FROM domain_image di
JOIN image i ON i.id = di.image_id
WHERE di.domain_id IN (:reviewIds);

```

- Review 본문은 한 번만 로딩
- Image는 필요한 만큼만 조회
- 애플리케이션에서 ID 기준으로 In-memory Join 수행


**판단 요약**

- 문제는 Join 자체가 아니라 **대용량 엔티티를 DB에서 Join하는 방식**
- Review와 같은 “뚱뚱한 엔티티”는 DB Join 대상이 아님
- 1,000건 이하 범위에서는 애플리케이션 In-memory Join이 충분히 효율적

판단 근거는 아래와 실제로 진행한 연구를 통해 증빙한다.

<img width="771" alt="스크린샷 2026-01-11" src="https://github.com/user-attachments/assets/cbca3bef-c9a5-4533-a45e-a68ea4f088da" />

### [조회 최적화 연구 Repo](https://github.com/ImGdevel/spring-JPA-optimization-lab/tree/main/3.%20data-query-optimization)


- DB 부하를 줄이고, 조회 책임을 명확히 분리할 수 있음

<br>


## 4.4 운영 관점 판단

**운영 상 주요 고려 사항**

- Image의 상태(PENDING, ACTIVE, DELETED)를 구조적으로 관리할 수 있어야 한다.
- 도메인과 무관하게 미사용 이미지 정리 및 Soft Delete 정책을 적용할 수 있어야 한다.
- 업로드 방식 변경 시 도메인 구조 수정 없이 대응 가능해야 한다.

이러한 운영 요구사항을 구조적으로 수용할 수 있는지 여부를 대안 평가의 핵심 기준으로 삼았다.

<br>

---

# 5. 설계 결과 (To-Be Design)

<br>


## 5.1 전체 구조 요약

최종 설계에서는 파일 관리 책임을 Image 도메인으로 분리하고, 각 도메인과의 관계는 매핑 엔티티를 통해 관리한다.

```
Domain ──1:N ──DomainImage ──N:1 ──Image

```

각 구성 요소의 책임은 다음과 같이 정의한다.

- **Image**
    - 실제 파일에 대한 메타데이터 관리
    - 업로드 상태 및 생명주기 관리 (PENDING / ACTIVE / DELETED)
    - 저장소(S3)와의 직접적인 연계 책임
- **DomainImage**
    - Domain과 Image 간의 관계 관리
    - 정렬 순서(sort_order) 및 도메인별 표현 책임
    - 파일 자체에 대한 정책이나 상태 관리 책임은 가지지 않음

이 구조를 통해 도메인은 “이미지가 연결된다”는 사실만 인지하며, 파일 관리의 세부 사항에는 관여하지 않는다.

<br>


## 5.2 이미지 업로드 및 연결 플로우

이미지 저장은 업로드 단계와 도메인 저장 단계를 분리하여 처리하며, Image 도메인을 중심으로 상태를 관리한다. 전체 흐름은 다음과 같다.

1. 클라이언트가 이미지 업로드를 위해 Presigned URL을 요청한다.
2. 백엔드에서는 Image 엔티티를 `PENDING` 상태로 생성하고, 생성된 `imageId`를 기반으로 Presigned URL을 발급한다.
4. 클라이언트는 Presigned URL을 통해 S3에 직접 이미지를 업로드한다. (**POST 방식**)
5. 이후 클라이언트가 Review 또는 Restaurant 저장 요청 시 `imageId`를 함께 전달한다.
6. 도메인 저장이 완료되면 DomainImage 매핑을 생성하고, Image 상태를 `ACTIVE`로 전환한다.

이 흐름을 통해 이미지 업로드 성공 여부와 도메인 생성 여부를 명확히 분리하며, 미사용 이미지에 대한 관리 여지를 확보한다.

<br>


## 5.3 시퀀스 다이어그램

```mermaid
sequenceDiagram
    autonumber
    participant C as Client (Frontend)
    participant API as Backend API
    participant S3 as S3
    participant IMG as Image Domain
    participant DOM as Domain (Review/Restaurant)

    C ->> API: POST PresignedURL 요청 (file metadata)
    API ->> IMG: Image 생성 (metadata, status=PENDING)
    IMG -->> API: imageId 반환
    API ->> S3: Presigned URL 생성 (imageId 기반 key)
    API -->> C: Presigned URL + imageId 반환

    C ->> S3: 이미지 업로드 (POST, Presigned URL)
    S3 -->> C: Upload Success

    C ->> API: 도메인 저장 요청 (Review/Restaurant + imageId)
    API ->> DOM: 도메인 객체 생성
    API ->> IMG: DomainImage 매핑 생성 (domain_id ↔ image_id)
    API ->> IMG: Image 상태 변경 (PENDING → ACTIVE)
    API -->> C: 도메인 저장 완료
```

<br>


## 5.4 ERD 요약 (Table Definition)

### Image 테이블 정의

| 컬럼명 | 타입 | 설명 |
| --- | --- | --- |
| `id` | bigint (PK) | 이미지 식별자 (`API` 반환/연동용) |
| `file_name` | varchar | 원본 파일명 |
| `file_size` | bigint | 파일 크기 (bytes) |
| `file_type` | varchar | MIME Type |
| `storage_key` | varchar | S3 Object Key (실제 저장 경로) |
| `status` | enum | 이미지 상태 (`PENDING`, `ACTIVE`, `DELETED`) |
| `created_at` | timestamp | 이미지 생성 시각 |
| `deleted_at` | timestamp | 이미지 삭제 시각 (Soft Delete) |

**설계 의도**

- Image는 파일 자체와 상태를 관리하는 **독립 도메인**
- 업로드 완료 여부 및 미사용 이미지 관리 책임을 가짐
- 도메인과의 관계는 직접 가지지 않음 (관계는 DomainImage가 담당)

<br>


### DomainImage 테이블

(ReviewImage / RestaurantImage 등 도메인별 매핑 엔티티)

| 컬럼명 | 타입 | 설명 |
| --- | --- | --- |
| `id` | bigint (PK) | 내부 식별자 |
| `domain_id` | bigint | Review / Restaurant ID |
| `image_id` | bigint (FK) | Image.id (내부 관계용 FK) |
| `sort_order` | int | 도메인 내 이미지 정렬 순서 |
| `created_at` | timestamp | 매핑 생성 시각 |

**설계 의도**

- Domain과 Image 간의 **관계 전담 엔티티**
- 정렬, 노출 순서 등 도메인 표현 책임만 가짐
- 파일 상태, 저장소 정보에는 관여하지 않음

<br>

### API (Presigned POST 업로드)

**POST** `/api/v1/image/uploads`

**Request**

```json
{
  "purpose": "REVIEW_IMAGE",
  "files": [
    {
      "fileName": "a.jpg",
      "contentType": "image/jpeg",
      "size": 345123
    },
    {
      "fileName": "b.png",
      "contentType": "image/png",
      "size": 812334
    }
  ]
}
```

**Response**

```json
{
  "data": {
    "uploads": [
      {
        "imageId": "a3f1c9e0-7a9b-4e9c-bc2e",
        "objectKey": "uploads/temp/a3f1c9e0-7a9b-4e9c-bc2e.jpg",
        "url": "https://my-bucket.s3.ap-northeast-2.amazonaws.com",
        "fields": {
          "key": "uploads/temp/a3f1c9e0-7a9b-4e9c-bc2e.jpg",
          "policy": "base64-policy",
          "x-amz-algorithm": "AWS4-HMAC-SHA256",
          "x-amz-credential": "...",
          "x-amz-date": "20260111T150000Z",
          "x-amz-signature": "abc123",
          "Content-Type": "image/jpeg"
        },
        "expiresAt": "2026-01-11T15:05:00Z"
      },
      {
        "imageId": "b92...",
        "objectKey": "uplo....",
        "url": "https://....",
        "fields": {
          "......": "......"
        },
        "expiresAt": "2026-01-11T15:05:00Z"
      }
    ]
  }
}
```

<br>


## 5.5 설계 의도 요약

본 설계는 다음을 의도한다.

- 업로드 방식(Multi-Part / Presigned URL) 변경 시 도메인 구조 변경을 최소화한다.
- 파일 상태 및 정책 관리를 Image 도메인으로 집중시킨다.
- 도메인은 비즈니스 로직에 집중하고, 파일 관리 책임을 갖지 않는다.
- 미사용 이미지 정리, Soft Delete, 정책 확장을 구조적으로 가능하게 한다.

<br>

---

# 6. 실행 계획 (Implementation Plan)

## 6.1 작업 항목

| 단계 | 작업 내용 | 산출물 |
| --- | --- | --- |
| 1 | ERD 수정 | ERD |
| 2 | Presigned URL API 추가 | API Spec |
| 3 | Image 상태 관리 로직 | 코드 |

## 6.2 예상 공수

- 개발: 1~2시간
- 리뷰: 30분

<br>

---

# 7. 기대 효과 (Expected Outcomes)

본 설계 결정을 통해 이미지 업로드 및 파일 관리 영역에서 다음과 같은 효과를 기대한다.

## 7.1 구조적 효과

- 이미지 업로드 및 파일 관리 책임이 Image 도메인으로 분리되어, Review / Restaurant 도메인의 결합도가 감소한다.
- 업로드 방식(Multi-Part, Presigned URL) 변경 시 도메인 모델 및 비즈니스 로직 수정이 최소화된다.
- DomainImage를 통해 도메인별 표현 책임(정렬, 노출)을 파일 정책과 분리할 수 있다.

<br>


## 7.2 확장성 및 유지보수 효과

- 파일 정책(상태 관리, 삭제, 저장소 변경)을 도메인과 독립적으로 확장할 수 있다.
- 파일 타입 추가(동영상 등) 시 기존 도메인 구조를 유지한 채 확장이 가능하다.
- 이미지 관련 정책 변경이 개별 도메인에 중복 구현되지 않는다.

<br>


## 7.3 운영 관점 효과

- Image 상태(PENDING / ACTIVE / DELETED)를 중심으로 미사용 이미지 및 Soft Delete 정책 수립이 가능해진다.
- Presigned URL 도입 시 우려되었던 미사용 이미지 관리 문제가 구조적으로 해소된다.
- 파일 관리 로직이 명확해져 운영 판단 및 장애 분석이 용이해진다.

<br>


## 7.4 기술 부채 관점 효과

- 업로드 방식 변경을 위한 임시방편적 설계를 예방한다.
- 도메인별 이미지 처리 로직 중복을 제거하여 장기적인 기술 부채 누적을 방지한다.
- 설계 의도가 명확히 문서화되어 이후 개발 시 의사결정 맥락을 유지할 수 있다.

<br>

---

# 8. 향후 고려 사항

- 트래픽 증가 시 Presigned URL 최적화
- 파일 타입(동영상 등) 확장 가능성
- 이미지 정리 배치 정책 수립

<br>

---

# 변경 이력

| 버전 | 일자 | 작성자 | 비고 |
|---|---|---|---|
| v1.0 | 2026.01.11 | devon(우승화) - Backend | 문서 초안 작성 |
