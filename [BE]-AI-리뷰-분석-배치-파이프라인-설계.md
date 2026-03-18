## 목차

- [1. 문서 목적](#1-문서-목적)
- [2. 설계 철학](#2-설계-철학)
- [3. 전체 처리 흐름](#3-전체-처리-흐름)
  - [3.1 Job 실행 단위 정의](#31-job-실행-단위-정의)
  - [3.2 벡터 업로드 흐름 (24시간)](#32-벡터-업로드-흐름-24시간)
  - [3.3 리뷰 감정/요약 분석 흐름](#33-리뷰-감정요약-분석-흐름)
  - [3.4 음식점 비교 분석 흐름 (1주일)](#34-음식점-비교-분석-흐름-1주일)
- [4. 데이터 모델](#4-데이터-모델)
  - [4.1 Restaurant](#41-restaurant)
  - [4.2 Review](#42-review)
  - [4.3 BatchExecution 테이블](#43-batchexecution-테이블)
  - [4.4 AI Job 테이블](#44-ai-job-테이블)
  - [4.5 리뷰 감정 분석 테이블](#45-리뷰-감정-분석-테이블)
  - [4.6 리뷰 요약 테이블](#46-리뷰-요약-테이블)
  - [4.7 음식점 비교 분석 테이블](#47-음식점-비교-분석-테이블)
- [5. 벡터 업로드 설계](#5-벡터-업로드-설계)
  - [5.1 실행 주기](#51-실행-주기)
  - [5.2 업로드 대상 판단](#52-업로드-대상-판단)
  - [5.3 업로드 성공 처리](#53-업로드-성공-처리)
- [6. 분석 설계](#6-분석-설계)
  - [6.1 리뷰 감정 분석](#61-리뷰-감정-분석)
  - [6.2 리뷰 요약 분석](#62-리뷰-요약-분석)
  - [6.3 음식점 비교 분석](#63-음식점-비교-분석)
  - [6.4 무효화 전략 (Epoch 기반)](#64-무효화-전략-epoch-기반)
- [7. 동시성 및 실행 제어](#7-동시성-및-실행-제어)
  - [7.1 Restaurant 단위 실행 제한](#71-restaurant-단위-실행-제한)
  - [7.2 전역 실행 제한](#72-전역-실행-제한)
- [8. 실패 처리 전략](#8-실패-처리-전략)
- [9. 트랜잭션 경계](#9-트랜잭션-경계)
- [10. 옵저버빌리티 및 리포트 정책](#10-옵저버빌리티-및-리포트-정책)
- [11. 시스템 특성 요약](#11-시스템-특성-요약)
- [12. 확장 고려사항](#12-확장-고려사항)
- [최종 아키텍처 한 줄 요약](#최종-아키텍처-한-줄-요약)

---

# 1. 문서 목적

본 문서는 Tasteam 서비스의 AI 벡터 업로드 및 분석 파이프라인의 확정 아키텍처를 정의한다.

분석 작업은 다음 세 가지로 구성된다.

1. 리뷰 감정 분석 (긍정/부정/중립 비율)
2. 리뷰 요약
3. 음식점 비교 분석

---

# 2. 전체 아키텍처 개요

## 2.1 처리 단계 요약

시스템은 다음 3단계로 구성된다.

1. 벡터 업로드 (24시간 주기)
2. 벡터 갱신 음식점 대상 감정/요약 분석
3. 음식점 비교 분석 (1주일 주기)

## 2.2 전체 처리 흐름

```mermaid
flowchart LR
    A[24시간 스케줄러] --> B[VECTOR_UPLOAD_JOB 생성]
    B --> C[벡터 업로드 실행]
    C --> D[vector_epoch++]

    D --> E[REVIEW_SENTIMENT_JOB 생성]
    D --> F[REVIEW_SUMMARY_JOB 생성]

    E --> G[감정 분석 실행]
    F --> H[요약 분석 실행]

    I[1주일 스케줄러] --> J[RESTAURANT_COMPARISON_JOB 생성]
    J --> K[음식점 비교 분석 실행]

%% 레이어/역할 기반 색상
classDef layerClient fill:#E3F2FD,stroke:#1D4ED8,color:#0F172A,stroke-width:1.2px;
classDef layerApi fill:#ECFDF3,stroke:#16A34A,color:#0F172A,stroke-width:1.2px;
classDef layerService fill:#FFF7ED,stroke:#EA580C,color:#0F172A,stroke-width:1.2px;
classDef layerData fill:#FEF2F2,stroke:#DC2626,color:#0F172A,stroke-width:1.2px;
classDef layerExternal fill:#F8FAFC,stroke:#475569,color:#0F172A,stroke-width:1.2px;
classDef layerDecision fill:#FFF1F2,stroke:#E11D48,color:#0F172A,stroke-width:1.2px;
classDef layerCore fill:#F1F5F9,stroke:#334155,color:#0F172A,stroke-width:1.2px;
class A,I layerClient;
class B,J layerApi;
class C,D,K layerService;
class E,F layerData;
class G,H layerExternal;

linkStyle default stroke:#64748B,stroke-width:1.1px;
```
---

# 3. 전체 처리 흐름

## 3.1 Job 실행 단위 정의

### Job 단위

* 모든 Job은 레스토랑 단위로 생성된다.
* 모든 Job은 `restaurant_id`를 포함한다.
* 동일 `restaurant_id`에 대해 RUNNING 상태 Job은 1개만 허용된다.

### Job 종류

| job_type              | 설명        | 주기      |
| --------------------- | --------- | ------- |
| VECTOR_UPLOAD         | 벡터 업로드    | 24시간    |
| REVIEW_SENTIMENT      | 리뷰 감정 분석  | 벡터 갱신 시 |
| REVIEW_SUMMARY        | 리뷰 요약 분석  | 벡터 갱신 시 |
| RESTAURANT_COMPARISON | 음식점 비교 분석 | 1주일     |

## 3.2 벡터 업로드 흐름 (24시간)

VECTOR_DAILY는 데이터 동기화 계층이다.
벡터 업로드는 24시간 주기로 실행되며, 성공한 음식점만 다음 분석 단계로 전달된다.

```mermaid
flowchart LR
    A[24시간 스케줄러] --> B[BatchExecution(VECTOR_DAILY) 생성]
    B --> C[VECTOR_UPLOAD_JOB 생성]
    C --> D[벡터 업로드 실행]
    D --> E{업로드 성공?}
    E -- Yes --> F[vector_epoch 증가]
    E -- No --> G[FAILED 기록]
    F --> H[Batch 종료 집계]
    G --> H
    H --> I[ANALYSIS_DAILY 트리거]

%% 레이어/역할 기반 색상
classDef layerClient fill:#E3F2FD,stroke:#1D4ED8,color:#0F172A,stroke-width:1.2px;
classDef layerApi fill:#ECFDF3,stroke:#16A34A,color:#0F172A,stroke-width:1.2px;
classDef layerService fill:#FFF7ED,stroke:#EA580C,color:#0F172A,stroke-width:1.2px;
classDef layerData fill:#FEF2F2,stroke:#DC2626,color:#0F172A,stroke-width:1.2px;
classDef layerExternal fill:#F8FAFC,stroke:#475569,color:#0F172A,stroke-width:1.2px;
classDef layerDecision fill:#FFF1F2,stroke:#E11D48,color:#0F172A,stroke-width:1.2px;
classDef layerCore fill:#F1F5F9,stroke:#334155,color:#0F172A,stroke-width:1.2px;
class A,F,G layerClient;
class B,C,D,H,I layerService;
class E layerDecision;

linkStyle default stroke:#64748B,stroke-width:1.1px;
```

### 설계 원칙

* VECTOR_DAILY는 분석을 직접 수행하지 않는다.
* 업로드 성공한 restaurant만 ANALYSIS 대상으로 전달된다.
* 실패한 restaurant는 ANALYSIS 대상에 포함되지 않는다.
* VECTOR_DAILY 완료 후 ANALYSIS_DAILY BatchExecution이 생성된다.

## 3.3 리뷰 감정/요약 분석 흐름

ANALYSIS_DAILY는 VECTOR_DAILY의 성공 결과를 기반으로 생성된다.
감정 분석과 요약 분석은 서로 독립된 Job으로 실행된다.

```mermaid
flowchart LR
    A[VECTOR_DAILY 완료] --> B[성공 restaurant 목록 수집]
    B --> C[BatchExecution(ANALYSIS_DAILY) 생성]
    C --> D[REVIEW_SENTIMENT_JOB 생성]
    C --> E[REVIEW_SUMMARY_JOB 생성]
    D --> F[감정 분석 실행]
    E --> G[요약 분석 실행]
    F --> H[Batch 집계]
    G --> H

%% 레이어/역할 기반 색상
classDef layerClient fill:#E3F2FD,stroke:#1D4ED8,color:#0F172A,stroke-width:1.2px;
classDef layerApi fill:#ECFDF3,stroke:#16A34A,color:#0F172A,stroke-width:1.2px;
classDef layerService fill:#FFF7ED,stroke:#EA580C,color:#0F172A,stroke-width:1.2px;
classDef layerData fill:#FEF2F2,stroke:#DC2626,color:#0F172A,stroke-width:1.2px;
classDef layerExternal fill:#F8FAFC,stroke:#475569,color:#0F172A,stroke-width:1.2px;
classDef layerDecision fill:#FFF1F2,stroke:#E11D48,color:#0F172A,stroke-width:1.2px;
classDef layerCore fill:#F1F5F9,stroke:#334155,color:#0F172A,stroke-width:1.2px;
class A layerClient;
class B layerApi;
class C,D,E,H layerService;
class F,G layerData;

linkStyle default stroke:#64748B,stroke-width:1.1px;
```

### 생성 기준

* 대상: VECTOR_DAILY에서 업로드 성공한 `restaurant_id`
* 각 restaurant에 대해:

  * REVIEW_SENTIMENT_JOB 1개
  * REVIEW_SUMMARY_JOB 1개

### 구조적 특징

* VECTOR_DAILY와 ANALYSIS_DAILY는 서로 다른 BatchExecution이다.
* 서로 다른 워커에서 실행 가능하다.
* 배치 간 책임이 명확히 분리된다.
* 실행 시간과 장애가 상호 영향을 주지 않는다.

# 3.4 음식점 비교 분석 흐름 (1주일)

음식점 비교 분석은 1주일 주기로 실행되는 독립 배치이다.
벡터 업로드 및 감정/요약 분석과는 완전히 분리된 실행 단위를 가진다.

비교 분석은 모든 활성 음식점에 대해 수행된다.

```mermaid id="u5h1el"
flowchart TD
    A[1주일 스케줄러] --> B[BatchExecution(COMPARISON_WEEKLY) 생성]
    B --> C[음식점 목록 조회]
    C --> D[비교 대상 쌍 생성]
    D --> E[RESTAURANT_COMPARISON_JOB 생성]
    E --> F[비교 분석 실행]
    F --> G[결과 저장]
    G --> H[Batch 집계]
```

---

# 4. 데이터 모델

## 4.1 Restaurant

| 필드               | 타입        | 설명         |
| ---------------- | --------- | ---------- |
| id               | BIGINT    | PK         |
| vector_epoch     | BIGINT    | 벡터 버전      |
| vector_synced_at | TIMESTAMP | 마지막 업로드 시각 |

### 원칙

* 업로드 성공 시 `vector_epoch++`
* 실패 시 증가 없음
* 벡터 갱신된 음식점만 감정/요약 수행

## 4.2 Review

| 필드               | 타입        | 설명       |
| ---------------- | --------- | -------- |
| id               | BIGINT    | PK       |
| restaurant_id    | BIGINT    | FK       |
| vector_synced_at | TIMESTAMP | 벡터 반영 시각 |

# 4.3 BatchExecution 테이블

## 4.3.1 목적

BatchExecution은 하나의 배치 실행 세션을 정의한다.

* 배치 시작/종료 시각 기록
* 실행 단위 통계 집계
* 리포트 생성 기준 제공
* Job 실행 그룹화

BatchExecution은 상위 실행 단위이며, 실제 처리 단위는 AI Job이다.

## 4.3.2 스키마

```sql
batch_execution
-----------------------------------------
id                  BIGINT PK
batch_type          VARCHAR(50)
status              VARCHAR(32)
started_at          TIMESTAMP NOT NULL
finished_at         TIMESTAMP
total_jobs          INT
success_count       INT
failed_count        INT
stale_count         INT
created_at          TIMESTAMP
updated_at          TIMESTAMP
```

## 4.3.3 batch_type 정의

| batch_type        | 설명       | 주기       |
| ----------------- | -------- | -------- |
| VECTOR_DAILY      | 벡터 업로드   | 24시간     |
| ANALYSIS_DAILY    | 감정/요약 분석 | 벡터 성공 대상 |
| COMPARISON_WEEKLY | 음식점 비교   | 1주일      |


## 4.4 AI Job 테이블

| 필드            | 설명                                             |
| ------------- | ---------------------------------------------- |
| job_type      | 4종                                             |
| restaurant_id | 작업 단위                                          |
| status        | PENDING / RUNNING / COMPLETED / FAILED / STALE |
| base_epoch    | 생성 시점 epoch                                    |
| attempt_count | 실행 횟수                                          |
| created_at    | 생성 시각                                          |

즉시 재시도는 수행하지 않는다.

---

# 5. 분석 결과 저장 구조

기존 통합 Snapshot 테이블은 제거한다.

분석 작업별 별도 행으로 저장한다.

## 5.1 리뷰 감정 분석 테이블

```sql
restaurant_review_sentiment
-----------------------------------------
restaurant_id      BIGINT
vector_epoch       BIGINT
model_version      BIGINT

positive_count     INT
negative_count     INT
neutral_count      INT
total_count        INT

positive_ratio     NUMERIC(5,2)
negative_ratio     NUMERIC(5,2)
neutral_ratio      NUMERIC(5,2)

analyzed_at        TIMESTAMP
```

## 5.2 리뷰 요약 테이블

```sql
restaurant_review_summary
-----------------------------------------
restaurant_id      BIGINT
vector_epoch       BIGINT
model_version      BIGINT

summary_json       JSONB

analyzed_at        TIMESTAMP
```

## 5.3 음식점 비교 테이블

```sql
restaurant_comparison_analysis
-----------------------------------------
restaurant_id      BIGINT
model_version      BIGINT

comparison_json    JSONB

analyzed_at        TIMESTAMP
```

### 비교 분석 특징

* vector_epoch 기준 아님
* 1주일 주기 실행
* 최신 모델 기준 저장

---

# 6. 벡터 업로드 설계

## 6.1 실행 주기

* 24시간 주기
* 증분 업로드

## 6.2 성공 처리

```sql
UPDATE restaurant
SET vector_epoch = vector_epoch + 1,
    vector_synced_at = NOW()
WHERE id = ?
```

---

# 7. 분석 실행 조건

## 7.1 감정/요약 분석

조건:

```text
restaurant.vector_epoch 변경된 경우
```

* base_epoch 기록
* 저장 직전 epoch 재검증

## 7.2 비교 분석

* 1주일 주기
* 벡터 갱신 여부와 무관
* 모든 레스토랑 대상 실행 가능

---

# 8. 무효화 전략

```mermaid
flowchart LR
    A[ANALYSIS 시작] --> B[base_epoch 기록]
    B --> C[AI 호출]
    C --> D{vector_epoch 동일?}
    D -- No --> E[STALE]
    D -- Yes --> F[결과 저장]

%% 레이어/역할 기반 색상
classDef layerClient fill:#E3F2FD,stroke:#1D4ED8,color:#0F172A,stroke-width:1.2px;
classDef layerApi fill:#ECFDF3,stroke:#16A34A,color:#0F172A,stroke-width:1.2px;
classDef layerService fill:#FFF7ED,stroke:#EA580C,color:#0F172A,stroke-width:1.2px;
classDef layerData fill:#FEF2F2,stroke:#DC2626,color:#0F172A,stroke-width:1.2px;
classDef layerExternal fill:#F8FAFC,stroke:#475569,color:#0F172A,stroke-width:1.2px;
classDef layerDecision fill:#FFF1F2,stroke:#E11D48,color:#0F172A,stroke-width:1.2px;
classDef layerCore fill:#F1F5F9,stroke:#334155,color:#0F172A,stroke-width:1.2px;
class A,E,F layerClient;
class B layerApi;
class C layerService;
class D layerDecision;

linkStyle default stroke:#64748B,stroke-width:1.1px;
```

비교 분석은 epoch 무효화 대상이 아님.

---

# 9. 트랜잭션 전략

| 단계             | 트랜잭션         |
| -------------- | ------------ |
| Job RUNNING 표시 | REQUIRES_NEW |
| AI 호출          | 없음           |
| 결과 저장          | REQUIRES_NEW |
| 실패 처리          | REQUIRES_NEW |

---

# 10. 실패 처리

BatchExecution 종료 시 다음 정보를 기반으로 리포트를 생성한다.

* batch_type
* 실행 시간 (finished_at - started_at)
* total_jobs
* success_count
* failed_count
* stale_count

VECTOR_DAILY와 ANALYSIS_DAILY는 각각 별도 리포트를 생성한다.

---

# 11. 시스템 특성

* 벡터 업로드와 분석 책임 분리
* 분석 작업 간 완전 독립
* 작업별 데이터 독립 저장
* 정합성은 epoch 기반으로 보장
* 비교 분석은 비동기 독립 주기 운영

---

# 12. 확장 고려사항

* 멀티 인스턴스 진입 시 MQ 도입 검토
* AI 서버 처리량 기반 동시성 조정
* 모델 변경 시 수동 전체 재분석 전략
