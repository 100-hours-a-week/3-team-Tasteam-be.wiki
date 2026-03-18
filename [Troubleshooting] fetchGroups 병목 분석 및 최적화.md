| 항목 | 내용 |
|---|---|
| 문서 제목 | fetchGroups 병목 분석 및 최적화 |
| 문서 식별자 | SQ-013-01 |
| 문서 목적 | fetchGroups 메서드 병목 원인 분석, 실행계획 기반 쿼리 비교, 최적화 결정 과정을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.18 |
| 최종 수정일 | 2026.03.18 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# fetchGroups 병목 분석 및 최적화

## 개요

검색 API(`POST /api/v1/search`)의 `fetchGroups` 메서드에서 병목이 발생하고 있었다.
`fetchGroups`는 `fetchRestaurants`와 병렬로 실행되지만 그 자체에서도 불필요한 비용이 발생하고 있어 전체 검색 응답 지연에 기여하고 있었다.

**핵심 문제**: `fetchGroups`가 내부에서 DB를 2번 왕복하고 있었다.

<br>

## 구조 분석

### 호출 흐름

```
POST /api/v1/search
  └─ SearchService.search()
       ├─ [병렬] CompletableFuture: searchDataService.fetchGroups()   ← 병목
       └─ [병렬] CompletableFuture: searchDataService.fetchRestaurants()
```

### fetchGroups 코드 (변경 전)

```java
// SearchDataService.java
@Transactional(readOnly = true)
public GroupData fetchGroups(String keyword, int pageSize) {
    // 쿼리 1: Group 전체 엔티티 조회
    List<Group> groups = searchGroupRepository.searchByKeyword(keyword, GroupStatus.ACTIVE, pageSize);
    List<Long> groupIds = groups.stream().map(Group::getId).toList();

    // 쿼리 2: 멤버 수 집계 (별도 DB 왕복)
    Map<Long, Long> memberCounts = groupIds.isEmpty()
        ? Map.of()
        : searchGroupRepository.findMemberCounts(groupIds).stream()
            .collect(Collectors.toMap(
                GroupMemberCountProjection::getGroupId,
                GroupMemberCountProjection::getMemberCount));

    return new GroupData(groups, groupIds, memberCounts);
}
```

**쿼리 1** — `GroupQueryRepositoryImpl.searchByKeyword`:
```sql
SELECT g.*
FROM "group" g
WHERE g.deleted_at IS NULL
  AND g.status = 'ACTIVE'
  AND (lower(g.name) LIKE :pattern OR lower(g.address) LIKE :pattern)
ORDER BY g.updated_at DESC, g.id DESC
LIMIT :pageSize
```

**쿼리 2** — `GroupMemberRepository.findMemberCounts`:
```sql
SELECT gm.group_id, count(gm.id)
FROM group_member gm
WHERE gm.group_id IN :groupIds
  AND gm.deleted_at IS NULL
GROUP BY gm.group_id
```

<br>

## 실행계획 측정

> 측정 환경: 로컬 Docker PostgreSQL (postgis/postgis:17-3.4), group 1,201건 / group_member 34,999건

### 쿼리 1: searchByKeyword

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT, VERBOSE, SETTINGS, WAL)
SELECT g.*
FROM "group" g
WHERE g.deleted_at IS NULL
  AND g.status = 'ACTIVE'
  AND (lower(g.name) LIKE '%서울%' OR lower(g.address) LIKE '%서울%')
ORDER BY g.updated_at DESC, g.id DESC
LIMIT 10;
```

```
Limit  (cost=84.03..84.04 rows=1 width=306) (actual time=5.705..5.789 rows=10 loops=1)
  Output: created_at, deleted_at, id, updated_at, join_type, status, type,
          email_domain, name, logo_image_url, address, detail_address, location
  Buffers: shared hit=63
  ->  Sort  (cost=84.03..84.04 rows=1 width=306) (actual time=5.542..5.545 rows=10 loops=1)
        Sort Key: g.updated_at DESC, g.id DESC
        Sort Method: top-N heapsort  Memory: 29kB
        Buffers: shared hit=63
        ->  Seq Scan on public."group" g  (cost=0.00..84.02 rows=1 width=306)
                                          (actual time=0.830..3.703 rows=1201 loops=1)
              Filter: deleted_at IS NULL AND status='ACTIVE'
                      AND (lower(name) ~~ '%서울%' OR lower(address) ~~ '%서울%')
              Buffers: shared hit=57
Settings: search_path = '"$user", public, topology'
Planning Time: 34.685 ms
Execution Time: 7.584 ms
```

**관찰:**
- Seq Scan 발생: GIN trigram 인덱스(`idx_group_name_trgm_active`, `idx_group_address_trgm_active`)가 있지만 선행 와일드카드(`%서울%`) 패턴에서 플래너가 Seq Scan을 선택 (테이블이 소규모라 인덱스 비용보다 Seq Scan이 저렴하다고 판단)
- 전체 컬럼 로드: `location (geometry)`, `email_domain`, `detail_address` 등 응답에 불필요한 컬럼까지 fetch
- **Execution Time: 7.6ms**

---

### 쿼리 2: findMemberCounts

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT, VERBOSE, SETTINGS, WAL)
SELECT gm.group_id, count(gm.id)
FROM group_member gm
WHERE gm.group_id IN (271451, 253201, 2002, 271501, 253251, 235001, 271551, 253301, 235051, 271601)
  AND gm.deleted_at IS NULL
GROUP BY gm.group_id;
```

```
HashAggregate  (cost=510.85..518.73 rows=788 width=16) (actual time=11.127..11.484 rows=10 loops=1)
  Output: group_id, count(id)
  Group Key: gm.group_id
  Batches: 1  Memory Usage: 49kB
  Buffers: shared hit=101 read=8
  I/O Timings: shared read=3.760
  ->  Bitmap Heap Scan on public.group_member gm  (cost=132.69..504.56)
                                                   (actual time=6.595..8.614 rows=1269 loops=1)
        Recheck Cond: gm.group_id = ANY ('{...}'::bigint[])
        Filter: gm.deleted_at IS NULL
        Heap Blocks: exact=98
        Buffers: shared hit=101 read=8
        I/O Timings: shared read=3.760
        ->  Bitmap Index Scan on uk_group_member_group_id_member_id
              Index Cond: gm.group_id = ANY ('{...}'::bigint[])
              Buffers: shared hit=3 read=8
              I/O Timings: shared read=3.760
Planning Time: 22.193 ms
Execution Time: 16.052 ms
```

**관찰:**
- `uk_group_member_group_id_member_id` unique constraint를 인덱스로 활용 중
- 그러나 `deleted_at IS NULL` 조건에 대한 partial index 없음 → Filter 단계에서 추가 처리
- 디스크 read 발생(`read=8`): cold cache에서 I/O 비용 발생
- **Execution Time: 16.1ms**

---

### 현재 합계

| 쿼리 | Execution Time | Buffers |
|------|----------------|---------|
| searchByKeyword | 7.6ms | hit=63 |
| findMemberCounts | 16.1ms | hit=101, read=8 |
| **합계** | **~23.7ms** | **DB 왕복 2회** |

<br>

## 최적화 후보 탐색

### 후보 A: 단순 JOIN으로 통합

쿼리 2를 제거하고 Group과 group_member를 한 번에 JOIN하는 방식을 먼저 시도했다.

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT, VERBOSE, SETTINGS, WAL)
SELECT g.id, g.name, COUNT(gm.id) AS member_count
FROM "group" g
LEFT JOIN group_member gm ON gm.group_id = g.id AND gm.deleted_at IS NULL
WHERE g.deleted_at IS NULL
  AND g.status = 'ACTIVE'
  AND (lower(g.name) LIKE '%서울%' OR lower(g.address) LIKE '%서울%')
GROUP BY g.id, g.name
ORDER BY g.updated_at DESC, g.id DESC
LIMIT 10;
```

```
Limit  (cost=178.47..178.48 rows=1 width=42) (actual time=86.113..86.219 rows=10 loops=1)
  Buffers: shared hit=36326 read=150
  I/O Timings: shared read=27.792
  ->  Sort  (actual time=85.960..85.966 rows=10 loops=1)
        ->  GroupAggregate  (actual time=78.831..85.156 rows=1201 loops=1)
              ->  Sort  (actual time=77.650..79.558 rows=34999 loops=1)
                    Sort Method: quicksort  Memory: 3250kB
                    ->  Nested Loop Left Join  (actual time=1.827..68.005 rows=34999 loops=1)
                          ->  Seq Scan on "group" g  (rows=1201 loops=1)
                                Filter: deleted_at IS NULL AND status='ACTIVE' AND ...
                          ->  Bitmap Heap Scan on group_member gm  (rows=29 loops=1201)
                                Heap Blocks: exact=34008
Execution Time: 90.387 ms
```

**결과: 90.4ms — 기존 23.7ms 대비 4배 악화**

**원인 분석**: PostgreSQL 플래너가 WHERE 필터 조건(`deleted_at IS NULL AND status='ACTIVE'`)의 선택도(selectivity)를 낮게 예측하여 모든 group 1,201건에 대해 Nested Loop을 실행한다. `GROUP BY + LIMIT` 구조에서 LIMIT은 집계 완료 후에 적용되므로, 결과 집합을 10건으로 줄이기 전에 group_member 34,999건을 모두 JOIN하게 된다.

---

### 후보 B: 서브쿼리 파생 테이블 방식

LIMIT을 먼저 적용한 소규모 집합에 대해서만 JOIN하는 방식:

```sql
EXPLAIN (ANALYZE, BUFFERS, FORMAT TEXT, VERBOSE, SETTINGS, WAL)
SELECT g.id, g.name, COUNT(gm.id) AS member_count, g.updated_at
FROM (
  SELECT id, name, updated_at
  FROM "group"
  WHERE deleted_at IS NULL
    AND status = 'ACTIVE'
    AND (lower(name) LIKE '%서울%' OR lower(address) LIKE '%서울%')
  ORDER BY updated_at DESC, id DESC
  LIMIT 10
) g
LEFT JOIN group_member gm ON gm.group_id = g.id AND gm.deleted_at IS NULL
GROUP BY g.id, g.name, g.updated_at
ORDER BY g.updated_at DESC, g.id DESC;
```

```
GroupAggregate  (actual time=8.337..10.005 rows=10 loops=1)
  Buffers: shared hit=367
  ->  Incremental Sort  (actual time=7.381..8.806 rows=1269 loops=1)
        ->  Nested Loop Left Join  (actual time=5.460..7.169 rows=1269 loops=1)
              ->  Limit  (actual time=4.088..4.133 rows=10 loops=1)
                    ->  Sort  (actual time=3.972..3.976 rows=10 loops=1)
                          ->  Seq Scan on "group"  (rows=1201 loops=1)
              ->  Bitmap Heap Scan on group_member gm  (rows=127 loops=10)
                    Heap Blocks: exact=278
Planning Time: 36.519 ms
Execution Time: 13.653 ms
```

**결과: 13.7ms — 기존 대비 42% 개선**

Nested Loop이 1,201번 → **10번**으로 줄었다. Derived table로 먼저 10건을 확정한 후 JOIN하므로 group_member 탐색 범위가 대폭 축소된다.

---

### 후보 C: IN 서브쿼리 방식 (JPQL 표현 가능 형태)

JPQL에서 FROM 서브쿼리를 지원하지 않으므로, IN 서브쿼리로 동일 효과를 내는 방식도 검토했다:

```sql
SELECT g.id, g.name, COUNT(gm.id) AS memberCount, g.updated_at
FROM "group" g
LEFT JOIN group_member gm ON gm.group_id = g.id AND gm.deleted_at IS NULL
WHERE g.id IN (
    SELECT sub.id FROM "group" sub
    WHERE sub.deleted_at IS NULL AND sub.status = 'ACTIVE'
      AND (lower(sub.name) LIKE '%서울%' OR lower(sub.address) LIKE '%서울%')
    ORDER BY sub.updated_at DESC, sub.id DESC
    LIMIT 10
)
GROUP BY g.id, g.name, g.updated_at
ORDER BY g.updated_at DESC, g.id DESC;
```

**Execution Time: 22.8ms** — 기존과 거의 동일. PostgreSQL이 서브쿼리를 HashAggregate + Nested Loop으로 처리해 효율 차이가 없었다.

<br>

## 쿼리 비교 요약

| 방식 | Execution Time | Buffers | 비고 |
|------|----------------|---------|------|
| 기존: 쿼리 2개 | ~23.7ms | hit=164, read=8 | DB 왕복 2회 |
| 후보 A: 단순 JOIN | 90.4ms | hit=36326, read=150 | **4배 악화** — LIMIT 적용 전 전체 JOIN |
| 후보 B: 서브쿼리 파생 테이블 | 13.7ms | hit=367 | 42% 개선 — Nested Loop 10회로 감소 |
| 후보 C: IN 서브쿼리 | 22.8ms | hit=388, read=3 | 기존과 유사 |

<br>

## 최종 결정: memberCount 사용 여부 재검토

최적화 방향을 논의하는 과정에서 `memberCount` 필드의 실제 사용처를 확인했다.

- 프론트엔드 타입 정의에 `memberCount: number`가 선언되어 있음
- 그러나 **현재 화면에서 실제로 렌더링하지 않음**
- 정렬에도 사용되지 않음 (현재 정렬 기준: `updated_at DESC, id DESC`)

**결론**: `memberCount`를 API 응답에서 제거하면 쿼리 2(`findMemberCounts`, 16.1ms)가 완전히 불필요해진다.

서브쿼리 파생 테이블 방식(13.7ms)보다 단순히 불필요한 쿼리를 제거하는 것이 더 빠르고 코드도 단순해진다.

<br>

## 적용된 최적화

### 1. findMemberCounts 쿼리 제거

`fetchGroups`에서 `findMemberCounts` 호출을 완전히 제거:

```java
// 변경 후
@Transactional(readOnly = true)
public GroupData fetchGroups(String keyword, int pageSize) {
    List<Group> groups = searchGroupRepository.searchByKeyword(keyword, GroupStatus.ACTIVE, pageSize);
    List<Long> groupIds = groups.stream().map(Group::getId).toList();
    return new GroupData(groups, groupIds);
}
```

### 2. 관련 코드 정리

| 파일 | 변경 내용 |
|------|----------|
| `SearchGroupRepository` | `findMemberCounts()` 메서드 제거 |
| `SearchGroupRepositoryImpl` | `GroupMemberRepository` 의존성 제거 |
| `SearchDataService.GroupData` | `memberCounts: Map<Long, Long>` 필드 제거 |
| `SearchResultAssembler.buildGroupSummaries()` | `memberCount` 파라미터 제거 |
| `SearchGroupSummary` | `memberCount: long` 필드 제거 |
| `GroupMemberRepository` | `findMemberCounts()` JPQL 쿼리 메서드 제거 |
| `GroupMemberCountProjection` | 인터페이스 파일 삭제 |

### 3. group_member.group_id 인덱스 추가

`findMemberCounts`를 제거했지만, `group_member` 테이블의 `group_id` 컬럼에 partial index가 없는 상태는 다른 쿼리에도 영향을 줄 수 있다. 기존 `uk_group_member_group_id_member_id` unique constraint가 존재하나 `deleted_at IS NULL` partial 조건이 없어 성능이 저하될 수 있다.

```sql
-- V202603181000__add_index_group_member_group_id.sql
CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_group_member_group_id_active
    ON group_member (group_id)
    WHERE deleted_at IS NULL;
```

<br>

## 최종 성능

| 지표 | 변경 전 | 변경 후 |
|------|---------|---------|
| DB 쿼리 수 | 2회 | 1회 |
| Execution Time 합계 | ~23.7ms | ~7.6ms |
| 성능 개선율 | — | **68% 단축** |

<br>

## 교훈

### 1. JOIN 통합이 항상 빠르지 않다

단순히 쿼리 개수를 줄이는 것이 목표가 아니다. `GROUP BY + LIMIT` 패턴에서 JOIN을 포함하면 PostgreSQL 플래너가 LIMIT을 집계 전에 적용하지 못해 전체 테이블을 처리하게 된다. 최적화 전에 반드시 `EXPLAIN ANALYZE`로 실행계획을 확인해야 한다.

### 2. 실행계획 분석 시 확인 항목

- **Planning Time vs Execution Time**: Planning Time이 과도하게 길면 플래너 통계가 오래됐을 수 있다
- **Nested Loop loops 수**: `loops=1201`처럼 높으면 JOIN 순서를 의심하라
- **Buffers read vs hit**: `read` 값이 높으면 cold cache 상태이거나 인덱스가 부족한 것
- **Sort Method Memory**: `quicksort Memory: 3250kB`처럼 크면 work_mem 조정 또는 인덱스 정렬 활용을 고려

### 3. 불필요한 데이터를 실제로 사용하는지 확인하라

API 응답에 포함된 모든 필드가 프론트엔드에서 실제로 사용되는지 주기적으로 검토가 필요하다. 사용되지 않는 필드가 DB 쿼리를 유발하고 있다면 제거가 최선이다.

<br>

## 상위/연관 문서

- [[Troubleshooting] 검색 API 병목 포인트 정리 (SQ-002-01)]([Troubleshooting]-검색-API-병목-포인트-정리)
- [[Troubleshooting] 검색 API 최적화 이슈 정리 (SQ-001-01)]([Troubleshooting]-검색-API-최적화-이슈-정리)
- [[Tech Specs] 검색(Search) 도메인 테크 스펙]([Tech-Specs]-검색(Search)-도메인-테크-스펙)

<br>

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.03.18 | Devon.woo - BE | 트러블슈팅 문서 작성 | - |
