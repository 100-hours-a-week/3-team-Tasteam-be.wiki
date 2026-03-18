## 1) SES 리전 활성화

* 사용할 AWS 리전에서 SES 활성화
* Sandbox 여부 확인 및 유지
5. Sandbox 수신자 허용 이메일 등록 (추가)

Sandbox에서는:
모든 수신자 이메일을 Verified Identity로 등록해야 함

작업:
운영 DB의 공식 그룹의 이메일 목록 조회 후 SES에 등록 및 인증 완료 처리

운영상 고려:
신규 수신자 추가 시 매번 등록 필요

---

## 2) Verified Identity 설정

### 권장: 도메인 단위 인증

* `tasteam.com` 도메인 Identity 생성
* DKIM 활성화
* 도메인 전체 발신 허용

도메인 인증 시 `no-reply@tasteam.com`처럼 실제 메일함이 없어도 발신 가능.

---

## 3) DNS 설정

### DKIM

* SES가 제공한 CNAME 3개 추가

### SPF

예시:

```
v=spf1 include:amazonses.com ~all
```

### DMARC

예시:

```
v=DMARC1; p=none; rua=mailto:dmarc@yourdomain.com
```

---

## 4) IAM Role 구성

애플리케이션 실행 주체(EC2/ECS/EKS)에 다음 권한 부여:

```
ses:SendEmail
ses:SendRawEmail
```

Access Key 사용 대신 IAM Role 방식 권장.

---

## 5) 네트워크 확인

* 애플리케이션이 SES API 엔드포인트로 아웃바운드 가능한지 확인
* NAT / 보안그룹 / 방화벽 정책 점검

---

## 6) 모니터링 설정 (권장)

CloudWatch에서 다음 지표 알람 구성:

* Bounce
* Complaint
* Reject
* Sending

---

## 7) Bounce / Complaint 이벤트 구성 (확장)

* SES Configuration Set 생성
* SNS 또는 SQS 연결
* Bounce / Complaint 이벤트 전달 설정

---

## 8) 참조

* [AWS SES 사전준비사항](https://smilesharkhelp.zendesk.com/hc/ko/articles/13545142722575-AWS-SES-%EC%82%AC%EC%A0%84%EC%A4%80%EB%B9%84%EC%82%AC%ED%95%AD?utm_source=chatgpt.com)