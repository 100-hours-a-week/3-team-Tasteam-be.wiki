# 이미지 최적화 배치 트랜잭션 안전성 설계

## 개요
이미지 최적화 배치 작업의 트랜잭션 실패 시나리오와 롤백 메커니즘을 설명합니다.
이 문서는 S3(외부 시스템)와 DB(트랜잭션 관리) 간의 데이터 정합성 보장 전략을 다룹니다.

## 핵심 설계 원칙

### 1. Image 상태 기반 안전성
모든 새로운 이미지는 `PENDING` 상태로 시작하여 트랜잭션 커밋 시에만 `ACTIVE`로 전환됩니다.

```java
public enum ImageStatus {
    PENDING,   // 생성됨, 아직 활성화 안 됨
    ACTIVE,    // 사용 중
    DELETED    // 삭제됨 (cleanup 배치에서 실제 삭제)
}
```

### 2. Soft Delete를 통한 복구 가능성
원본 이미지는 즉시 삭제하지 않고 `deletedAt` 타임스탬프만 설정합니다.

```java
originalImage.markDeletedAt(Instant.now());
```

트랜잭션 롤백 시 `deletedAt`도 함께 롤백되어 원본 이미지가 자동으로 복구됩니다.

### 3. Cleanup 배치를 통한 최종 정리
`FileCleanupScheduler`가 주기적으로 다음을 정리합니다:
- `PENDING` 상태 + `deletedAt` 설정된 이미지 (orphan 또는 롤백된 이미지)
- `PENDING` 상태 + 생성된 지 TTL 이상 경과한 이미지

## 트랜잭션 처리 흐름

### 정상 처리 시퀀스

```mermaid
sequenceDiagram
    participant Batch as ImageOptimizationService
    participant DB as Database
    participant S3 as AWS S3
    participant Cleanup as FileCleanupScheduler

    Note over Batch: @Transactional 시작

    Batch->>DB: 1. Image.create() (PENDING)
    DB-->>Batch: newImage (id=456, status=PENDING)

    Batch->>DB: 2. imageRepository.save(newImage)

    Batch->>S3: 3. uploadObject(storageKey, optimizedData)
    S3-->>Batch: 업로드 성공

    Batch->>DB: 4. domainImage.replaceImage(newImage)
    Note over DB: originalImage(id=123) → newImage(id=456)

    Batch->>DB: 5. newImage.activate() (ACTIVE)

    Batch->>DB: 6. originalImage.markDeletedAt(now())

    Note over Batch: 트랜잭션 커밋
    DB-->>Batch: 커밋 성공

    Note over Cleanup: 다음 스케줄 실행 시
    Cleanup->>DB: findAllByStatusAndDeletedAtBefore(PENDING, cutoff)
    DB-->>Cleanup: [originalImage(id=123)]
    Cleanup->>S3: deleteObject(originalImage.storageKey)
    Cleanup->>DB: originalImage.cleanup() (DELETED)
```

### 실패 시나리오별 처리

```mermaid
flowchart TD
    Start[processSingleDomainImage 시작]

    Start --> Step1[1. Image.create PENDING]
    Step1 --> Step2[2. imageRepository.save]
    Step2 --> Step3[3. S3 업로드]

    Step3 -->|실패| Catch1[IOException 캐치]
    Catch1 --> Rollback1[트랜잭션 롤백]
    Rollback1 --> End1[원본 이미지 유지 ✅]

    Step3 -->|성공| Step4[4. domainImage.replaceImage]
    Step4 --> Step5[5. newImage.activate]
    Step5 --> Step6[6. originalImage.markDeletedAt]

    Step6 -->|트랜잭션 커밋 시도|Commit{커밋 성공?}

    Commit -->|성공| End2[최적화 완료 ✅]

    Commit -->|실패| Rollback2[트랜잭션 롤백]
    Rollback2 --> State1[DB: newImage 삭제됨]
    State1 --> State2[DB: domainImage는 originalImage 참조]
    State2 --> State3[DB: originalImage.deletedAt = null]
    State3 --> State4[S3: 새 파일은 남아있음 orphan]
    State4 --> Cleanup1[FileCleanupScheduler가 TTL 후 정리]
    Cleanup1 --> End3[원본 이미지 복구됨 ✅<br/>orphan 파일은 추후 정리]
```

## 실패 시나리오 상세 분석

### 시나리오 A: S3 업로드 실패

**발생 지점**: `storageClient.uploadObject()` 호출 중

**처리 흐름**:
```java
try {
    storageClient.uploadObject(newStorageKey, optimizedData, WEBP_CONTENT_TYPE);
} catch (IOException e) {
    log.error("Failed to optimize image {}: {}", originalImage.getId(), e.getMessage());
    job.markFailed("IO error: " + e.getMessage());
    return OptimizationOutcome.FAILED;
}
```

**결과**:
- DB 상태: 트랜잭션 롤백 → `newImage` 레코드 삭제
- S3 상태: 파일 업로드 안 됨
- DomainImage: 여전히 `originalImage` 참조
- 원본 이미지: 영향 없음 ✅

**복구**: 자동 (롤백으로 원상태 복구)

### 시나리오 B: S3 업로드 성공 후 트랜잭션 커밋 실패

**발생 지점**: `domainImage.replaceImage()`, `newImage.activate()` 또는 커밋 시점

**DB 상태** (롤백 후):
```
newImage (id=456)           → 삭제됨 (롤백)
domainImage.image_id        → 123 (원본 ID 유지)
originalImage.deleted_at    → NULL (롤백)
originalImage.status        → ACTIVE
```

**S3 상태**:
```
/review/original-uuid.jpg   → 존재 (원본)
/review/new-uuid.webp       → 존재 (orphan) ⚠️
```

**복구 메커니즘**:
1. **즉시 복구**: DB 롤백으로 원본 이미지 자동 복구 ✅
2. **orphan 정리**: FileCleanupScheduler가 처리

하지만 S3에 업로드된 새 파일은 DB에 레코드가 없으므로 orphan 상태입니다.
이는 다음과 같은 이유로 **허용 가능한 트레이드오프**입니다:

**orphan 파일 정리가 어려운 이유**:
- `newImage`가 롤백되어 DB에서 사라짐
- `storage_key`를 조회할 방법이 없음
- S3 파일명은 UUID 기반이라 예측 불가

**대응 방안**:
1. **S3 Lifecycle Policy** (권장)
   - Tagging: 업로드 시 `optimization=pending` 태그 추가
   - Rule: pending 태그가 있고 7일 경과 시 자동 삭제

2. **정기 reconciliation 배치**
   - S3 객체 목록과 DB Image 테이블 비교
   - DB에 없는 storage_key를 가진 S3 객체 삭제

### 시나리오 C: 최적화 불필요

**발생 조건**: 이미지가 이미 WebP이고 크기가 정책 범위 내

**처리**:
```java
if (!needsOptimization(originalImage, originalWidth, originalHeight)) {
    job.markSkipped("Image already meets optimization criteria");
    return OptimizationOutcome.SKIPPED;
}
```

**결과**:
- DB: Job 레코드만 생성 (status=SKIPPED)
- S3: 변화 없음
- 원본 이미지: 유지 ✅

## FileCleanupScheduler 역할

### 정리 대상

```java
List<Image> targets = imageRepository.findAllByStatusAndDeletedAtBefore(
    ImageStatus.PENDING,
    deletionCutoff  // now() - TTL (기본 24시간)
);
```

**정리 조건**:
- `status = PENDING` AND
- `deletedAt IS NOT NULL` AND
- `deletedAt < (now - TTL)`

### PENDING 이미지가 deletedAt을 가지는 경우

1. **정상적으로 교체된 원본 이미지**
   - 최적화 성공 → 원본이 `deletedAt` 설정됨
   - 하지만 원본은 이미 `ACTIVE`이므로 위 쿼리에 안 걸림 ❌

2. **생성만 되고 활성화 안 된 이미지** (현재 cleanup 로직)
   ```java
   List<Image> expired = imageRepository
       .findAllByStatusAndDeletedAtIsNullAndCreatedAtBefore(
           ImageStatus.PENDING,
           cutoff
       );
   for (Image img : expired) {
       img.markDeletedAt(Instant.now());
   }
   ```

3. **롤백으로 orphan이 된 파일**
   - DB 레코드는 롤백되어 사라짐
   - 이 경우 DB 기반 정리 불가능 → S3 Lifecycle Policy 필요

### 정리 프로세스

```mermaid
sequenceDiagram
    participant Scheduler as FileCleanupScheduler
    participant DB as Database
    participant S3 as AWS S3

    Note over Scheduler: @Scheduled 실행

    Scheduler->>DB: 1. markExpiredPendingImages(cutoff)
    Note over DB: PENDING + deletedAt=NULL + createdAt < cutoff
    DB->>DB: SET deletedAt = now()

    Scheduler->>DB: 2. findAllByStatusAndDeletedAtBefore(PENDING, cutoff)
    DB-->>Scheduler: [Image(id=123, storageKey="review/old.jpg")]

    loop 각 이미지
        Scheduler->>S3: deleteObject(storageKey)
        S3-->>Scheduler: 삭제 성공

        Scheduler->>DB: image.cleanup() → status=DELETED
    end

    Scheduler->>Scheduler: log.info("Cleaned {} images", count)
```

## 설정

### Image Optimization
```yaml
tasteam:
  image:
    optimization:
      enabled: true
      cron: "0 0 3 * * ?"
      batch-size: 100
```

### File Cleanup
```yaml
tasteam:
  file:
    cleanup:
      fixed-delay-ms: 3600000  # 1시간마다
      ttl-duration: PT24H      # 24시간 TTL
```

## 트랜잭션 경계 설계

### 배치 레벨: 트랜잭션 없음
```java
public OptimizationResult processOptimizationBatch(int batchSize) {
    List<DomainImage> unoptimizedDomainImages = findUnoptimizedDomainImages(batchSize);

    for (DomainImage domainImage : unoptimizedDomainImages) {
        try {
            processSingleDomainImage(domainImage);
        } catch (Exception e) {
            log.error("Unexpected error: {}", e.getMessage());
            failedCount++;
        }
    }
}
```

### 개별 이미지 레벨: 트랜잭션 적용
```java
@Transactional
public OptimizationOutcome processSingleDomainImage(DomainImage domainImage) {
    Image originalImage = domainImage.getImage();
    ImageOptimizationJob job = ImageOptimizationJob.createPending(originalImage);
    optimizationJobRepository.save(job);

    try {
        return optimizeAndReplaceImage(domainImage, originalImage, job);
    } catch (Exception e) {
        job.markFailed("Unexpected error: " + e.getMessage());
        return OptimizationOutcome.FAILED;
    }
}
```

**이유**:
- 개별 이미지 실패가 전체 배치에 영향을 주지 않음
- DB 커넥션을 장시간 점유하지 않음
- 실패 시 해당 이미지만 롤백

## 상태 다이어그램

```mermaid
stateDiagram-v2
    [*] --> PENDING: Image.create()

    PENDING --> ACTIVE: newImage.activate()<br/>(트랜잭션 커밋 성공)
    PENDING --> [*]: 트랜잭션 롤백<br/>(레코드 삭제)

    ACTIVE --> ACTIVE: deletedAt 설정<br/>(원본 이미지 마킹)
    ACTIVE --> DELETED: Cleanup 배치<br/>(TTL 경과 후)

    PENDING --> DELETED: Cleanup 배치<br/>(생성 후 TTL 경과)

    DELETED --> [*]: S3 파일 삭제 완료

    note right of PENDING
        새로 생성된 최적화 이미지
        아직 활성화되지 않음
    end note

    note right of ACTIVE
        현재 사용 중인 이미지
        deletedAt 있으면 곧 삭제 예정
    end note

    note right of DELETED
        S3 파일 삭제됨
        DB 레코드는 감사용으로 유지
    end note
```

## 데이터 정합성 보장 전략 요약

| 측면 | 전략 | 근거 |
|------|------|------|
| **원본 이미지 보호** | Soft delete (deletedAt) | 트랜잭션 롤백 시 자동 복구 |
| **새 이미지 안전성** | PENDING → ACTIVE 전환 | 커밋 전까지 임시 상태 유지 |
| **S3 orphan 처리** | Cleanup 배치 / Lifecycle Policy | DB 레코드 없는 파일 자동 정리 |
| **트랜잭션 범위** | 개별 이미지 단위 | 실패 격리 및 리소스 효율성 |
| **실패 시 복구** | 자동 (롤백) | 원본 이미지로 자동 복귀 |

## 개선 방안 (Optional)

### 1. S3 Tagging을 통한 orphan 추적
```java
PutObjectRequest request = PutObjectRequest.builder()
    .bucket(bucket)
    .key(newStorageKey)
    .tagging(Tagging.builder()
        .tagSet(Tag.builder()
            .key("optimization")
            .value("pending")
            .build())
        .build())
    .build();

storageClient.putObject(request, RequestBody.fromBytes(optimizedData));
```

트랜잭션 커밋 성공 시:
```java
storageClient.putObjectTagging(PutObjectTaggingRequest.builder()
    .bucket(bucket)
    .key(newStorageKey)
    .tagging(Tagging.builder()
        .tagSet(Tag.builder()
            .key("optimization")
            .value("completed")
            .build())
        .build())
    .build());
```

S3 Lifecycle Policy:
```json
{
  "Rules": [{
    "ID": "CleanupPendingOptimizations",
    "Status": "Enabled",
    "Filter": {
      "Tag": {
        "Key": "optimization",
        "Value": "pending"
      }
    },
    "Expiration": {
      "Days": 7
    }
  }]
}
```

### 2. Reconciliation 배치 (주간 실행)
```java
@Scheduled(cron = "0 0 2 * * SUN")
public void reconcileS3AndDatabase() {
    Set<String> dbKeys = imageRepository.findAllStorageKeys();
    List<String> s3Keys = storageClient.listAllKeys();

    Set<String> orphanKeys = s3Keys.stream()
        .filter(key -> !dbKeys.contains(key))
        .filter(key -> isOlderThan(key, Duration.ofDays(7)))
        .collect(Collectors.toSet());

    for (String orphanKey : orphanKeys) {
        storageClient.deleteObject(orphanKey);
        log.info("Deleted orphan S3 object: {}", orphanKey);
    }
}
```

## 관련 코드

- [ImageOptimizationService.java](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/develop/app-api/src/main/java/com/tasteam/batch/image/optimization/service/ImageOptimizationService.java)
- [ImageOptimizationScheduler.java](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/develop/app-api/src/main/java/com/tasteam/batch/image/optimization/scheduler/ImageOptimizationScheduler.java)
- [FileCleanupScheduler.java](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/develop/app-api/src/main/java/com/tasteam/domain/file/scheduler/FileCleanupScheduler.java)
- [FileService.java](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/develop/app-api/src/main/java/com/tasteam/domain/file/service/FileService.java)
- [Image.java](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/develop/app-api/src/main/java/com/tasteam/domain/file/entity/Image.java)
- [ImageStatus.java](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/develop/app-api/src/main/java/com/tasteam/domain/file/entity/ImageStatus.java)

## 참고 문서

- [이미지 최적화 배치 트러블슈팅]([Troubleshooting] 이미지 최적화 배치 작업 트러블슈팅)
- [이미지 정리 배치 트러블슈팅]([Troubleshooting] 이미지 정리 배치 작업)
- [이미지 정책](https://github.com/100-hours-a-week/3-team-tasteam-be/blob/develop/docs/policy/image-policy.md)
