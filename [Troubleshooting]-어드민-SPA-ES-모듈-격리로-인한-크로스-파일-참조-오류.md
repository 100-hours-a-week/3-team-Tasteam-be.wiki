| 항목 | 내용 |
|---|---|
| 문서 제목 | 어드민 SPA ES 모듈 격리로 인한 크로스 파일 참조 오류 |
| 문서 식별자 | - |
| 문서 목적 | ES 모듈 스코프에서 스크립트 간 전역 참조가 깨져 발생한 런타임 오류의 원인과 대응을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.10 |
| 최종 수정일 | 2026.03.10 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# 어드민 SPA ES 모듈 격리로 인한 크로스 파일 참조 오류

어드민 페이지 진입 시 렌더링이 멈추거나 이미지 업로드 처리 중 `ReferenceError`가 나는 문제를 정리한다.

## 1. 문제

- `ReferenceError: renderAdminLayout is not defined`
- `ReferenceError: ImageOptimizer is not defined`
- `ReferenceError: getFoodCategories is not defined`

## 2. 재현 조건

- `/admin` 진입 또는 음식점 등록/수정 화면에서 이미지 업로드 또는 카테고리 관련 동작 실행.
- `index.html`에서 여러 스크립트를 모두 `type="module"`로 로드.

## 3. 원인

`type="module"` 하에서는 파일마다 모듈 스코프가 분리된다.
`const`, `function` 선언이 전역 `window`로 노출되지 않기 때문에 다른 파일에서 이름만으로 호출하면 `ReferenceError`가 발생한다.

## 4. 해결

1. 모듈 파일에서 외부로 노출해야 하는 객체에 `window` 프로퍼티를 명시했다.

```js
window.ImageOptimizer = {
    optimizeImages: ...,
    optimizeRestaurantImage: ...,
    optimizeGroupLogo: ...,
};
```

2. 다른 파일 호출부에서 누락된 `window.` 접두사를 추가해 크로스 파일 참조를 명확히 했다.

```js
// 수정 전
const result = await getFoodCategories();
const optimized = await ImageOptimizer.optimizeImages();

// 수정 후
const result = await window.getFoodCategories();
const optimized = await window.ImageOptimizer.optimizeImages();
```

수정 대상 파일: `admin-router.js`, `restaurant-edit.view.js`, `restaurant-menu.view.js`, `groups.view.js`의 크로스 참조 지점.

## 5. 체크 포인트

- 브라우저 콘솔에서 `window.renderAdminLayout`, `window.ImageOptimizer`가 `undefined`가 아닌지 확인.
- 동일 패턴이 추가될 때는 `window` 노출 규칙을 누락하지 않는다.

## 6. 재발 방지

- 모듈 스코프 구조에서 암묵적 전역 의존을 만들지 않는다.
- 장기적으로는 실제 `import`/`export` 구조로 전환한다.

### 상위/연관 문서
- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 7. 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.03.10 | Devon.woo - BE | ES 모듈 격리로 인한 크로스 파일 참조 오류 트러블슈팅 문서 최초 등록 | - |
