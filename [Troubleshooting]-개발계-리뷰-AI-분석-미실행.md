| 항목 | 내용 |
|---|---|
| 문서 제목 | 개발계 리뷰 AI 분석 미실행 |
| 문서 식별자 | AP-007-01 |
| 문서 목적 | 개발계 리뷰 AI 분석 경로에서 LLM 연동 실패 이슈 기록 |
| 책임자 | Devon.woo(@ImGdevel) |
| 최초 작성일 | 2026.02.11 |
| 최종 수정일 | 2026.02.11 |
| 문서 버전 | v1.0 |

<br>

---

<br>

# 개발계 리뷰 AI 분석 미실행

## 로그 샘플

```text
{
  "@timestamp": "2026-02-11T02:12:07.429527032Z",
  "message": "AI summarize timeout. requestId=6d52e9ff-8e35-4f94-9d1e-2f3c8f9b75dd, message=I/O error on POST request for \"http://localhost:8001/api/v1/llm/summarize\": finishConnect(..) failed with error(-111): Connection refused: localhost/127.0.0.1:8001",
  "logger_name": "com.tasteam.infra.ai.AiClient",
  "thread_name": "ai-analysis-1",
  "level": "ERROR"
}
{
  "@timestamp": "2026-02-11T02:12:07.430020097Z",
  "message": "Summary/Sentiment AI analysis failed. restaurantId=8010",
  "logger_name": "com.tasteam.domain.restaurant.service.analysis.RestaurantReviewAnalysisService",
  "thread_name": "ai-analysis-1",
  "level": "WARN"
}
```

## 조치

- AI 서버 의존성 점검: `localhost:8001` 연결 상태 및 종속 서비스 상태 확인
- 요약/감정 분석 실패 경로에 대한 재시도/예외 처리 정책을 명확화
- 장애 시 알림 및 감사 로그 이력 정책 보강

### 상위/연관 문서

- [BE 트러블슈팅 로그]([BE]-트러블슈팅-로그)

## 변경이력

| 버전 | 일자 | 작성자 | 변경 내역 | 비고 |
|---|---|---|---|---|
| v1.0 | 2026.02.11 | Devon.woo - BE | 트러블슈팅 문서 작성 | - |
