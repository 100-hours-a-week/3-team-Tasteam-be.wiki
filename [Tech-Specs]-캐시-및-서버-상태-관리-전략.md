# [Tech-Specs] 캐시 및 서버 상태 관리 전략

## 배경

기존 FE의 API 호출은 `useState + useEffect` 수동 패턴으로 관리되어 캐싱 없음, 중복 요청, 뮤테이션 후 수동 상태 동기화 문제가 있었다.
TanStack Query를 도입하여 서버 상태를 선언적으로 관리한다.

---

## 계층 구조

```
Layer 1 — Service Worker (Workbox)
Layer 2 — TanStack Query
Layer 3 — 로컬 영구 저장소
```

## 계층별 역할

| 계층 | 대상 | 전략 |
|------|------|------|
| Service Worker | 이미지, 정적 자산 | CacheFirst 30일 (이미 설정됨) |
| TanStack Query | API JSON 응답 | staleTime별 차등 |
| localStorage | deviceId, 위치, 검색 히스토리 | 현행 유지 |

---

## staleTime 정책 (4종)

상수 파일: `src/shared/lib/queryConstants.ts`

| 상수 | 값 | 대상 |
|------|---|------|
| `STALE_USER` | 3분 | 개인 사용자 데이터 (즐겨찾기, 알림 수, 내 정보) |
| `STALE_CONTENT` | 5분 | ID 기반 콘텐츠 (식당 상세, 그룹 상세) — QueryClient 기본값 |
| `STALE_REFERENCE` | 30분 | 반정적 공유 데이터 (카테고리, 키워드, 공지) |
| `STALE_REALTIME` | 0 | 위치 기반 / 실시간 데이터 (SW 관리 대상 제외) |

---

## 뮤테이션 정책

- 모든 POST/PATCH/DELETE 후에는 관련 queryKey를 `invalidateQueries`로 무효화한다.
- 낙관적 업데이트(optimistic update)는 UX 임팩트가 큰 경우(찜 토글 등)에만 적용한다.

---

## queryKey 팩토리 패턴

각 도메인 엔티티에 `{domain}Keys.ts` 파일을 두고 쿼리키를 중앙 관리한다.

```typescript
// 예시: favoriteKeys.ts
export const favoriteKeys = {
  all: ['favorite'] as const,
  myList: () => [...favoriteKeys.all, 'my-list'] as const,
  status: (restaurantId: number) => [...favoriteKeys.all, 'status', restaurantId] as const,
  targets: () => [...favoriteKeys.all, 'targets'] as const,
  subgroup: (subgroupId: number) => [...favoriteKeys.all, 'subgroup', subgroupId] as const,
}
```

---

## 마이그레이션 제외 대상

| 대상 | 이유 |
|------|------|
| `searchAll` | POST 요청 + debounce 패턴, useQuery와 맞지 않음 |
| `getChatMessages` | WebSocket과 혼용, cursor 페이지네이션 복잡 |
| `getRestaurants` | 무한 스크롤 cursor pagination → 향후 `useInfiniteQuery` 별도 작업 |
| `getMainPage` | 위치 파라미터 조합 → 향후 별도 작업 |

---

## Phase별 마이그레이션 순서

| Phase | 대상 분류 | staleTime | 브랜치 |
|-------|---------|----------|--------|
| 0 | 인프라 설치 및 상수 정의 | — | `perf/#185-follow/query-infra` |
| 1 | Reference Data (카테고리, 키워드, 공지) | 30분 | `perf/#185-p1/reference-queries` |
| 2 | User Data (내 정보, 찜, 알림 수) | 3분 | `perf/#185-p2/user-queries` |
| 3 | Content by ID (식당, 그룹, 리뷰) | 5분 | `perf/#185-p3/content-queries` |

---

## 검증 방법

각 Phase 완료 후:

1. `npm run build` — 타입 에러 없음 확인
2. 브라우저 DevTools → Network 탭: 동일 queryKey 2회 호출 시 두 번째는 네트워크 요청 없음 (캐시 히트)
3. 뮤테이션 후: Network 탭에서 관련 GET 재호출 발생 확인
4. 로그아웃 → 재로그인: `queryClient.clear()` 후 fresh 데이터 재요청 확인
