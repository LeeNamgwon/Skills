---
name: korean-privacy-compliance
description: |
  Apply Korean Personal Information Protection Act (개인정보보호법 / PIPA),
  Network Act (정보통신망법), and 안전성 확보조치 기준 when writing Spring (Spring Boot / Spring MVC / Spring Security / Spring Data JPA) backend code.

  Invoke whenever the user writes Spring backend code that touches personal data of Korean users — and assume Korean users unless the user has explicitly said otherwise. Triggers include:
    - Korean phrases: 개인정보, 회원가입, 로그인, 본인인증, 주민등록번호, 휴대폰번호, 위치정보, 위치추적, 동의, 마이페이지, 회원탈퇴, 개인정보처리방침, 가명처리, 비식별, 익명처리, 마이데이터.
    - Code patterns: @Entity/JPA mapping for User/Member/Customer; password hashing; field types for `phone`, `mobile`, `email`, `rrn`/`jumin`, `ssn`, `card`, `account`, `address`, `birth`, `lat`/`lng`/`latitude`/`longitude`/`location`/`geohash`/`coordinate`; OAuth/SNS login; CI/DI handling; consent flags; signup/login/회원탈퇴 endpoints; audit logs; data export.
    - Spring artifacts: `application.yml` with datasource for a Korean service; logback masking; Spring Security config; `@RestController` for `/api/users`, `/api/members`, `/api/auth`, `/api/location`, `/api/track`.

  Do NOT invoke for: non-Korean services (the user explicitly named a non-KR market), pure infrastructure code with no personal data, or general Spring questions unrelated to user data.
---

# 한국 개인정보보호법 준수 — Spring 백엔드 SKILL

이 SKILL은 한국 시장 대상 Spring 백엔드 코드 작성 시 **개인정보보호법(PIPA)**, **정보통신망법**, 그리고 **개인정보의 안전성 확보조치 기준(개인정보보호위원회 고시)** 을 자동으로 반영하기 위한 기준을 제공한다.

법령 인용은 `references/pipa-law-summary.md`, 구체적 Spring 코드 패턴은 `references/spring-patterns.md`, 사전 점검 체크리스트는 `references/compliance-checklist.md` 를 참고한다.

---

## 0. 작업 시작 전 — 항상 확인할 것

코드를 쓰기 전에 아래 4가지를 **내부적으로** 판단한다. 사용자에게 매번 물어볼 필요는 없지만, 모호하면 한 번에 모아서 묻는다.

1. **수집하는 개인정보 항목**: 이메일/이름/휴대폰/주소/생년월일/주민등록번호/계좌/카드/사진/위치/CI·DI/SNS ID — 각각 식별정보·민감정보·고유식별정보 중 무엇인가?
2. **수집 목적**: 회원관리 / 서비스 제공 / 마케팅 / 본인확인 — 목적별로 동의가 분리되어야 한다.
3. **보유기간**: 회원 탈퇴 후 즉시 파기? 법령상 보존(전자상거래법 5년, 통신비밀보호법 3개월 등)?
4. **국외이전·제3자 제공 여부**: AWS 리전, 외부 SaaS(SendGrid, Twilio, OpenAI 등) 사용 시 국외이전 동의 필요.

---

## 1. 절대 규칙 (Hard Rules)

코드를 쓸 때 아래는 **예외 없이** 지킨다. 어기는 코드를 생성하지 않는다.

### 1-1. 비밀번호
- 평문 저장 금지. 양방향 암호화 금지.
- **단방향 해시 + salt**: BCrypt(권장, strength ≥ 10), SCrypt, Argon2 중 택일.
- Spring Security `PasswordEncoder` (`BCryptPasswordEncoder`) 사용. MD5/SHA-1/SHA-256 단독 사용 금지.
- DB 컬럼명 `password`, `passwd`, `pwd` 그대로 두지 말고 `password_hash` 사용 권장.

### 1-2. 고유식별정보 (주민등록번호·여권·운전면허·외국인등록번호)
- **저장 자체를 피한다.** 법률에 근거 없으면 수집·이용 자체가 위법(법 제24조의2).
- 본인확인이 필요하면 **본인확인기관(KISA, NICE, KCB 등) 의 CI/DI** 를 사용한다. 원본 주민번호를 DB에 두지 않는다.
- 부득이 저장 시: **양방향 암호화(AES-256 등)** 필수, 컬럼 분리, 접근권한 최소화, 접속기록 보관.
- 로그·예외 메시지·응답 JSON에 절대 노출 금지. 주민번호 정규식 패턴은 마스킹 필터를 통과해야 한다.

### 1-3. 민감정보 / 의무 암호화 항목
다음은 저장·전송 시 **반드시 암호화**:
- 비밀번호 → 일방향 해시 (위 1-1)
- 주민등록번호, 여권번호, 운전면허번호, 외국인등록번호 → 양방향 암호화
- 신용카드번호, 계좌번호 → 양방향 암호화
- 바이오정보(지문·얼굴·홍채 템플릿) → 양방향 암호화
- **휴대폰번호** → 양방향 암호화 + 검색용 HMAC 해시 (`references/spring-patterns.md` §12)
- **위치정보(개인위치정보)** → 양방향 암호화 또는 일반화/클로킹 (`references/spring-patterns.md` §13). 위치정보법 별도 적용.
- 인터넷 구간 전송 → **TLS 1.2 이상** (HTTP 노출 엔드포인트 만들지 않기)

JPA에서는 `@Convert(converter = AesCryptoConverter.class)` 같은 **AttributeConverter** 패턴 사용. 예제는 `references/spring-patterns.md` §2.

### 1-3-bis. 휴대폰번호 / 위치정보 비식별화 우선 원칙

원본 정확도가 필요 없으면 **수집 시점에 비식별화** 한다. 원본을 저장한 뒤 익명화하는 것보다, 처음부터 일반화/클로킹된 값만 받는 편이 안전하다.

- **휴대폰번호**: 발송·본인확인 용도면 암호화 저장 + HMAC 해시 검색. 분석·로그 용도면 가명처리(`pseudonymize`) 또는 마스킹(`010-****-5678`). 통계용이면 일반화(`010-12**-****`). 패턴: §12.
- **위치정보**: 정확도 요구를 분류한다. 배달·내비(정밀) → 암호화 + 즉시 파기 / 추천(동네) → geohash 5~6자리 일반화 / 분석(집계) → 공간 클로킹 + k-익명성(k≥5). 패턴: §13. 위치정보법상 **수집 사실 확인자료는 6개월 보관** → 자동 파기 배치 필수.

### 1-4. 로그
- 개인정보를 **로그에 그대로 찍지 않는다**. `log.info("user = {}", user)` 같이 toString 으로 노출되는 코드를 만들지 않는다.
- 엔티티의 `toString()` / Lombok `@ToString` 사용 시 PII 필드는 `@ToString.Exclude` 처리.
- Logback `PatternLayout` 또는 MDC 필터 단계에서 **이메일·휴대폰·주민번호 마스킹** 적용. 예제 §5.
- 접속기록(개인정보처리시스템 접근 로그)은 **1년 이상**, 5만 명 이상 또는 민감/고유식별정보 처리 시 **2년 이상** 보관.

### 1-5. 응답 마스킹
API 응답에서 본인 외의 사용자 정보를 보여줄 때:
- 이메일: `ho***@gmail.com`
- 휴대폰: `010-****-1234`
- 이름: `홍*동`
Jackson `@JsonSerialize(using = MaskingSerializer.class)` 또는 DTO 분리로 처리. 엔티티를 그대로 반환하지 않는다.

---

## 2. 동의 (Consent) 처리

법 제15조·제22조: 동의는 **항목별·목적별로 분리**되어야 하고, 필수와 선택을 구분해야 한다.

### 2-1. 동의 모델 설계
```
ConsentRecord {
  userId
  consentType   // SERVICE_TOS, PRIVACY_REQUIRED, PRIVACY_OPTIONAL,
                // MARKETING_EMAIL, MARKETING_SMS, MARKETING_PUSH,
                // THIRD_PARTY_PROVIDE, OVERSEAS_TRANSFER, SENSITIVE_INFO
  version       // 약관·처리방침 버전 (이력 보존)
  agreed        // boolean
  agreedAt
  withdrawnAt   // 철회 시각
  ipAddress     // 동의 시점 IP (분쟁 대비)
}
```
- 마케팅 동의는 **선택**이며, 거부해도 서비스 가입은 가능해야 한다. 회원가입 폼에서 필수와 같은 줄에 강제 체크하면 위법.
- 만 14세 미만은 **법정대리인 동의** 필요. 가입 플로우에 `birthDate` 검증 분기를 둔다.

### 2-2. 철회
- 동의 철회는 동의보다 **쉬워야** 한다. `/api/me/consents/{type}` DELETE 같은 단일 호출로 가능해야 함.
- 마케팅 수신 거부는 **즉시** 반영 (24시간 이내, 광고성정보 발송 시점에 다시 확인).

---

## 3. 보관·파기

### 3-1. 보존기간
- 회원 탈퇴 시 **즉시 파기**가 원칙. 다른 법령상 보존 의무가 있는 경우만 보존.
- 보존이 필요한 항목은 **별도 테이블**로 분리(예: `withdrawn_member_archive`), 접근권한 분리.
- 자주 인용되는 법정 보존:
  - 전자상거래법: 계약·청약철회 5년, 대금결제·재화공급 5년, 소비자 불만 3년
  - 통신비밀보호법: 로그인기록 등 3개월
  - 국세기본법: 거래기록 5년

### 3-2. 파기 구현
- **물리적 삭제(`DELETE FROM`)** 또는 **복원 불가능한 익명처리**. Soft delete(`is_deleted=true`)로 두면 파기 미이행으로 위반될 수 있다.
- 1년 이상 미접속 회원은 **휴면 처리 또는 파기** (정보통신망법 폐지로 의무는 아니나 처리방침에 명시한 경우 그대로 시행).
- 파기 배치는 스케줄러(Spring `@Scheduled`)로 자동화하고, 파기 결과를 별도 감사로그로 남긴다.

---

## 4. 접근통제 / 감사로그

법 제29조 및 안전성 확보조치 기준 제5조·제8조.

- **접속기록**(누가 / 언제 / 어떤 정보주체의 / 어떤 개인정보를 / 어떤 처리)을 남길 것.
- Spring AOP `@Around` 또는 Servlet Filter로 `AccessLog` 엔티티에 자동 기록 (`references/spring-patterns.md` §4).
- 관리자 페이지에는 **2단계 인증(OTP/SMS)** 적용, IP 화이트리스트 권장.
- 접속기록 자체는 위·변조 방지를 위해 별도 DB/append-only 테이블 또는 WORM 스토리지로.

---

## 5. 제3자 제공 / 위탁 / 국외이전

- **제3자 제공**(법 제17조): 제공받는 자·목적·항목·보유기간 명시 후 별도 동의.
- **처리위탁**(법 제26조): 수탁자 공개, 위탁계약서 필요. 동의는 필수 아님(처리방침 공개).
- **국외이전**(법 제28조의8, 2023 개정): 이전받는 자·국가·일시·방법·항목·이용자권리행사 방법 고지 후 동의.
  - AWS Seoul(ap-northeast-2) 사용은 국외이전 아님.
  - AWS Tokyo, OpenAI(미국), SendGrid(미국), Twilio(미국) 등은 국외이전 → 동의 또는 표준계약 필요.
- 코드에서 외부 SaaS 호출 시 주석에 **국외이전 여부**를 명시하면 리뷰가 쉬워진다.

---

## 6. 가명처리 / 익명처리

- 통계·연구·공익적 기록보존 목적은 **가명처리** 후 동의 없이 처리 가능(법 제28조의2).
- 가명처리는 식별자(이름·주민번호 등) 제거 또는 대체. 결합키는 분리 보관.
- 익명처리는 복원 불가능해야 하며, 익명처리 후에는 개인정보가 아님.
- 분석용 데이터 파이프라인(Kafka → 분석 DB) 구성 시 **원천 PII 를 그대로 흘리지 말 것**. 가명처리 단계를 거친다.

---

## 7. 침해사고 통지

- 개인정보 유출 인지 시 **72시간 이내** 정보주체에게 통지하고, **개인정보보호위원회·KISA**에 신고.
- 1천 명 이상 유출 시 신고 의무. 통지·신고 누락은 과징금 사유.
- 코드 레벨에서: 비정상 대량 조회·다운로드를 탐지하는 **rate limit + alerting** 을 두는 것이 권장. (Spring `@RateLimiter`, Bucket4j, Resilience4j)

---

## 8. 정보주체 권리 (열람·정정·삭제·처리정지)

법 제35조~제37조. 다음 API 를 사용자 본인이 사용할 수 있어야 한다:

- `GET  /api/me/personal-data`     — 열람(다운로드 포함, 마이데이터 형식 권장)
- `PATCH /api/me`                  — 정정
- `DELETE /api/me`                 — 삭제(=탈퇴)
- `POST /api/me/processing-stop`   — 처리정지 요구

응답 시간 **10일 이내** 처리. 거부 시 사유와 이의제기 방법 안내 필수.

---

## 9. 처리방침 / 책임자

- **개인정보 처리방침**을 홈페이지 첫 화면에서 1회 클릭으로 접근 가능해야 한다(`/privacy-policy`).
- **개인정보보호책임자(CPO)** 의 성명·부서·연락처를 처리방침에 게시.
- 처리방침 변경 시 **이력 보존**. 사용자가 변경 전후를 비교할 수 있어야 한다.

---

## 10. 작업 흐름 (Claude 가 따라야 할 순서)

Spring 백엔드 작업 요청을 받으면:

1. **`references/compliance-checklist.md`** 의 체크리스트를 머릿속으로 통과시킨다.
2. 사용자 요청을 **데이터 흐름** 관점으로 정리: 수집 → 저장 → 이용 → 제공 → 파기 중 어느 단계인가?
3. 해당 단계의 절대 규칙(§1) 위반 가능성을 먼저 차단한다.
4. 동의·보존기간·국외이전이 모호하면 사용자에게 **한 번에** 묻는다 (AskUserQuestion 1회).
5. 코드 생성 시 `references/spring-patterns.md` 의 패턴을 그대로 따른다 — 즉, 새로 짜지 말고 기존 패턴을 복제·수정한다.
6. 코드 위에 **법령 근거 주석** 한 줄을 단다. 예: `// 법 제24조의2: 주민등록번호는 본인확인기관 CI 로 대체`.
7. 작업 완료 후, 사용자에게 **남은 비-기술적 액션**(처리방침 갱신, 동의 화면 추가, CPO 지정 등)을 짧게 알려준다.

---

## 11. 무엇을 하지 말 것

- 사용자에게 한국법 적용 여부를 매번 묻지 말 것 — 한국 사용자 대상이면 기본 적용.
- 코드 위에 법령 전문을 길게 인용하지 말 것 — 조문 번호만.
- "TODO: encryption later" 같은 미완성 보안 코드 생성 금지. 보안 필드는 처음부터 암호화 또는 해시.
- GDPR 패턴(예: cookie banner consent)을 그대로 이식하지 말 것 — 한국법은 항목별 분리 동의 등 별도 요건이 있다.
