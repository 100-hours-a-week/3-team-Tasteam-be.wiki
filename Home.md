# Tasteam - Backend Wiki

### [🍽️ Tasteam 서비스 바로가기](https://tasteam.kr)

![e72dbfc338ae3ec526611af0b5e03403abd5c5d5c2ef162542e789804ed2f34b](https://github.com/user-attachments/assets/bba907f7-0ccb-47de-97a2-72a176ac660b)


#### [ -> Tasteam Wiki Home](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki)
#### [ -> Backend Repository](https://github.com/100-hours-a-week/3-team-tasteam-be)



<br />

## 목차

> - [스프린트](#스프린트)
> - [도메인 테크 스팩](#도메인-테크-스팩)
> - [트러블슈팅 문서](#트러블슈팅-문서)
> - [ERD 및 테이블 정의서](#erd-및-테이블-정의서)
> - [API](#api)
> - [배포 환경 및 CI/CD 파이프라인](#배포-환경-및-cicd-파이프라인)
> - [코드 품질 관리 도구](#코드-품질-관리-도구)
> - [컨벤션 룰](#컨벤션-룰)
> - [참여자](#참여자)

<br />

## 스프린트

스프린트 | 기간 | 백엔드 개발 포커스 | 핵심 목적
-- | -- | -- | --
스프린트 1 | 2026.01.19 ~ 01.30 | 핵심 도메인 구축, 기본 API, 인증/권한 | MVP 동작 가능 상태
스프린트 2 | 2026.02.09 ~ 02.27 | 그룹 기반 추천 로직, 데이터 활용, 성능 개선 | 추천 서비스로서 가치 확보
스프린트 3 | 2026.03.09 ~ 03.20 | 개인화 추천, 반복 방지 로직, 운영 준비 | 완성도 및 확장성 확보

<br />

## 도메인 테크 스팩

| 링크 | 문서 제목 |
|---|---|
| [바로가기]([Tech-Specs]-문서-매핑표(원본-복사본)) | 문서 매핑표(원본-복사본) |
| [바로가기]([Tech-Specs]-인증(Auth)-테크-스펙) | 인증(Auth) 테크 스펙 |
| [바로가기]([Tech-Specs]-회원(Member)-테크-스펙) | 회원(Member) 테크 스펙 |
| [바로가기]([Tech-Specs]-음식점(Restaurant)-테크-스펙) | 음식점(Restaurant) 테크 스펙 |
| [바로가기]([Tech-Specs]-리뷰(Review)-테크-스펙) | 리뷰(Review) 테크 스펙 |
| [바로가기]([Tech-Specs]-음식점·리뷰(Restaurant·Review)-테크-스펙) | 음식점·리뷰(Restaurant·Review) 테크 스펙 |
| [바로가기]([Tech-Specs]-추천(Recommendation)-테크-스펙) | 추천(Recommendation) 테크 스펙 |
| [바로가기]([Tech-Specs]-검색(Search)-도메인-테크-스펙) | 검색(Search) 도메인 테크 스펙 |
| [바로가기]([Tech-Specs]-그룹-하위그룹(그룹가입)) | 그룹-하위그룹(그룹가입) |
| [바로가기]([Tech-Specs]-그룹‐서브그룹(Group‐Subgroup)-테크-스펙) | 그룹-서브그룹(Group-Subgroup) 테크 스펙 |
| [바로가기]([Tech-Specs]-채팅(Chat)-테크-스펙) | 채팅(Chat) 테크 스펙 |
| [바로가기]([Tech-Specs]-알림(Notification)-테크-스펙) | 알림(Notification) 테크 스펙 |
| [바로가기]([Tech-Specs]-이벤트-공지(Event-Notice)-테크-스펙) | 이벤트-공지(Event-Notice) 테크 스펙 |
| [바로가기]([Tech-Specs]-파일(File)-도메인) | 파일(File) 도메인 |
| [바로가기]([Tech-Specs]-분석(Analytics)-테크-스펙) | 분석(Analytics) 테크 스펙 |
| [바로가기]([Tech-Specs]-사용자-이벤트-수집(User-Activity)-테크-스펙) | 사용자 이벤트 수집(User-Activity) 테크 스펙 |

<br />

## 트러블슈팅 문서

- [트러블슈팅 로그]([BE]-트러블슈팅-로그)

<br />

## ERD 및 테이블 정의서

| 구분 | 문서 | 링크 |
|---|---|---|
| ERD | ERD 설계 컨벤션 / 도메인 설계 가이드 | [바로가기]([Backend]-ERD-설계--규약-및-컨벤션-문서) |
| ERD | Tasteam ERD (ERDCloud) | [바로가기](https://www.erdcloud.com/d/TXZ3CApePpKwEyacT) |
| 테이블 정의서 | 설계 규약 및 작성 가이드 | [바로가기]([ERD]-테이블-정의서-설계-규약-및-작성-가이드) |
| 테이블 정의서 | Tasteam 테이블 정의서 (Wiki) | [바로가기]([ERD]-테이블-정의서) |
| SQL | SQL | [바로가기](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BERD%5D-SQL) |

<br />

## API

- [API 명세서]([BE-‐-API]-API-명세서)
- [API 설계 문서]([BE-‐-API]-API-설계-문서)
- [API 설계 컨벤션 인터페이스 규약]([BE-‐-API]-API-설계-컨벤션-인터페이스-규약)

<br />

## 배포 환경 및 CI/CD 파이프라인

- [배포 (Docker, ECR, CodeDeploy, CI-CD)](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%EB%B0%B0%ED%8F%AC-%28Docker%2C-ECR%2C-CodeDeploy%2C-CI-CD%29)
- [현재 상태 기준 배포 운영 런북](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%ED%98%84%EC%9E%AC-%EC%83%81%ED%83%9C-%EA%B8%B0%EC%A4%80-%EB%B0%B0%ED%8F%AC-%EC%9A%B4%EC%98%81-%EB%9F%B0%EB%B6%81)

<br />

## 코드 품질 관리 도구

| 도구 | 적용 위치 | 용도 |
|------|-------------|------|
| Spotless | `build.gradle`, `.husky/pre-commit` | Java 포맷 강제(`spotlessApply`, `spotlessCheck`) |
| Checkstyle | `build.gradle`, `config/checkstyle/*` | 네이버 룰 기반 스타일/정적 규칙 검사 |
| JaCoCo | `build.gradle`, `app-api/build.gradle` | 테스트 커버리지 리포트 생성 + 최소 커버리지 검증 |
| SpotBugs + FindSecBugs | `app-api/build.gradle`, `.github/workflows/ci-cd-full.yml` | 잠재 버그/보안 취약 패턴 정적 분석 |
| Java Test Fixtures | `app-api/build.gradle`, `src/testFixtures/java` | 공용 테스트 픽스처 모듈화 및 재사용 |

### 로컬 점검 명령

```bash
./gradlew spotlessCheck
./gradlew checkstyleMain checkstyleTest
./gradlew test jacocoTestReport jacocoTestCoverageVerification
./gradlew :app-api:spotbugsMain
```

### CI 기준

- `ci-quick-check`: feature/hotfix 브랜치에서 `build -x test` 중심 빠른 검증
- `ci-cd-full`: PR 기준 테스트 + SpotBugs 보안 분석 + 리포트 아티팩트 업로드
- `security-daily`: CodeQL 정기 보안 스캔

<br />

## 컨벤션 룰

- [Code 스타일 컨벤션]([BE]-Code-스타일-컨벤션)
- [Common 커밋 · 브랜치 컨벤션](https://github.com/100-hours-a-week/3-team-tasteam-wiki/wiki/%5BCommon%5D-%EC%BB%A4%EB%B0%8B-%C2%B7-%EB%B8%8C%EB%9E%9C%EC%B9%98-%EC%BB%A8%EB%B2%A4%EC%85%98)
- [테스트 컨벤션 맵]([BE]-테스트-컨벤션-맵)

<br />

## 참여자

| Sei.Jang | Devon.woo | Gayeon Lee |
|---|---|---|
| <img src="https://github.com/Y0unse0.png" width="128" alt="Y0unse0" /> | <img src="https://github.com/ImGdevel.png" width="128" alt="ImGdevel" /> | <img src="https://github.com/GY102912.png" width="128" alt="GY102912" /> |
| [@Y0unse0](https://github.com/Y0unse0) | [@ImGdevel](https://github.com/ImGdevel) | [@GY102912](https://github.com/GY102912) |
| Backend | Backend | Backend |
