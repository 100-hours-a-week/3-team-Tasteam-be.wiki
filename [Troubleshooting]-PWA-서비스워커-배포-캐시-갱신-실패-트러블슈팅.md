| 항목 | 내용 |
|---|---|
| 문서 제목 | PWA 서비스워커 배포 캐시 갱신 실패 트러블슈팅 |
| 문서 식별자 | - |
| 문서 목적 | 배포 후 기존 설치 클라이언트에서 오래된 프론트 코드를 계속 사용하는 장애를 재현, 진단, 수정한 이력을 기록한다. |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.03.21 |
| 최종 수정일 | 2026.03.21 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# PWA 서비스워커 배포 캐시 갱신 실패 트러블슈팅

## 1. 증상

- 배포 후에도 사용자 브라우저에 설치된 앱이 `service worker` 캐시를 계속 사용해 새 기능이 반영되지 않음.
- CI에서 `quick-check`와 `full-check`가 연속으로 실패:
  - 타입 오류: `NavigationRoute` 핸들러에 `url` 인자 누락 (`Argument of type ... url missing`)
  - 빌드 오류: `package.json:110:2` Syntax error `n`
- 배포된 앱이 실제로 바뀐 커밋을 따라가지 못해 사용자에게 이전 화면이 노출됨.

## 2. 영향도

- 운영 중 최신 배포 반영 지연
- 기존 설치 사용자에서 업데이트 확인 불가 또는 토스트 미노출 반복
- CI 배포 파이프라인 중단 (Full Check/Quick Check fail)
- 긴급 Hotfix 필요성 증가

## 3. Root Cause

### 3.1. 런타임 캐시 버전 고정

- 페이지/이미지 런타임 캐시 이름이 코드 버전과 분리돼 있지 않아 SW 갱신 후에도 과거 캐시가 남음.
- `NavigationRoute` 예외 처리에서 타입/핸들러 호출이 불안정해 빌드 타임에서도 실패 가능성이 노출됨.

### 3.2. 빌드 버전 주입 스크립트 오타

- `scripts/prepare-build-version.mjs`에서 `package.json`에 개행을 `{'\\n'}`로 기록.
- CI가 해당 파일을 파싱하지 못해 Vite 설정 로드가 실패하고 빌드가 중단됨.

## 4. 조치

1. `3-team-Tasteam-fe/src/app/pwa/sw.ts`: `__APP_VERSION__` 기반 캐시명 적용(`pages`/`images`), `activate` 훅에서 기존 런타임 캐시 정리 로직 추가, `NavigationRoute` 핸들러에 `url` 전달 반영.

2. `3-team-Tasteam-fe/src/app/pwa/usePwaUpdatePrompt.ts`: 앱 진입/포커스/온라인/포커스 복귀 시 `registration.update()`로 갱신 체크 강화, 새 SW 감지 시 사용자 승인형 토스트 흐름 유지.

3. `3-team-Tasteam-fe/scripts/prepare-build-version.mjs`: CI에서만 실행되는 버전 주입 방식 유지, `package.json` 쓰기 시 실제 개행 문자 `\n` 사용으로 수정.

4. `3-team-Tasteam-fe/docs/PWA/README.md`: 배포 후 갱신 동작 및 체크리스트 항목 보강.

5. CI 재검증
- `Frontend Feature CI - Quick Check` 재실행 성공
- `Frontend Feature CI - Full Check` 재실행 성공

## 5. 결과

- PR: <https://github.com/100-hours-a-week/3-team-Tasteam-fe/pull/273>
- 브랜치: `hotfix/#271/optimized-image-full-size`
- 연속 커밋 반영 순서: `1b63b84` → `bd233fe` → `d4d1a90` → `51894f8`
- 최종 상태: 서비스워커 캐시 갱신 실패 이슈 차단, 배포 빌드 통과

## 6. 재발 방지 체크리스트

- SW 런타임 캐시명에 앱 버전이 들어가는지 정기 확인
- `activate`에서 과거 캐시 제거 로직이 동작하는지 확인
- 배포 버전 주입 스크립트에서 JSON 생성 포맷(개행/인코딩) 테스트 포함
- `npm run build` 실패 시 에러 로그를 타입/파싱 단계별로 구분해 바로 대응
- 신규 SW 버전 배포 시 사용자 재접속 경로를 기본 UX로 유도

## 7. 상위/연관 문서

- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)
- [PWA 설정 가이드](https://github.com/100-hours-a-week/3-team-Tasteam-fe/blob/main/docs/PWA/README.md)
