# Spring 코드 패턴 — 한국 개인정보보호법 준수

> 코드 생성 시 **이 문서의 패턴을 그대로 복제·수정** 한다. 새로 짜지 않는다.
> 모든 예제는 Spring Boot 3.x / Java 17+ / Spring Security 6.x / Spring Data JPA 기준.

---

## §1. 비밀번호 — BCrypt

```java
// SecurityConfig.java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

    @Bean
    public PasswordEncoder passwordEncoder() {
        // 안전성 확보조치 기준 제7조: 비밀번호는 일방향 암호화
        // strength 12 (2^12 라운드) — 2026년 기준 권장
        return new BCryptPasswordEncoder(12);
    }
}

// MemberService.java
@Service
@RequiredArgsConstructor
public class MemberService {

    private final PasswordEncoder passwordEncoder;
    private final MemberRepository memberRepository;

    public void signup(SignupRequest req) {
        // 평문 비밀번호는 즉시 해시. 변수에 오래 두지 않는다.
        String hashed = passwordEncoder.encode(req.getPassword());
        Member member = Member.create(req.getEmail(), hashed);
        memberRepository.save(member);
    }

    public boolean matches(String raw, String hashed) {
        return passwordEncoder.matches(raw, hashed);
    }
}
```

DB 컬럼은 `password_hash` (VARCHAR(60) for BCrypt). 절대 `password` 평문 컬럼 두지 않는다.

---

## §2. 양방향 암호화 — JPA AttributeConverter (AES-256-GCM)

주민등록번호, 휴대폰, 계좌번호, 카드번호 등 식별·고유식별 정보에 적용.

```java
// AesGcmCryptoConverter.java
// 법 제24조·제24조의2 / 안전성 확보조치 제7조: 고유식별정보 암호화
@Component
@Converter
public class AesGcmCryptoConverter implements AttributeConverter<String, String> {

    private static final String ALGO = "AES/GCM/NoPadding";
    private static final int IV_LEN = 12;
    private static final int TAG_LEN = 128;

    // 키는 KMS / Vault / 환경변수로 주입. 코드에 하드코딩 금지.
    @Value("${app.crypto.key}")
    private String base64Key;

    private SecretKey key() {
        return new SecretKeySpec(Base64.getDecoder().decode(base64Key), "AES");
    }

    @Override
    public String convertToDatabaseColumn(String plain) {
        if (plain == null) return null;
        try {
            byte[] iv = new byte[IV_LEN];
            SecureRandom.getInstanceStrong().nextBytes(iv);
            Cipher c = Cipher.getInstance(ALGO);
            c.init(Cipher.ENCRYPT_MODE, key(), new GCMParameterSpec(TAG_LEN, iv));
            byte[] cipher = c.doFinal(plain.getBytes(StandardCharsets.UTF_8));
            ByteBuffer buf = ByteBuffer.allocate(iv.length + cipher.length);
            buf.put(iv).put(cipher);
            return Base64.getEncoder().encodeToString(buf.array());
        } catch (GeneralSecurityException e) {
            throw new IllegalStateException("encryption failed", e);
        }
    }

    @Override
    public String convertToEntityAttribute(String stored) {
        if (stored == null) return null;
        try {
            byte[] all = Base64.getDecoder().decode(stored);
            byte[] iv = Arrays.copyOfRange(all, 0, IV_LEN);
            byte[] cipher = Arrays.copyOfRange(all, IV_LEN, all.length);
            Cipher c = Cipher.getInstance(ALGO);
            c.init(Cipher.DECRYPT_MODE, key(), new GCMParameterSpec(TAG_LEN, iv));
            return new String(c.doFinal(cipher), StandardCharsets.UTF_8);
        } catch (GeneralSecurityException e) {
            throw new IllegalStateException("decryption failed", e);
        }
    }
}

// Member.java
@Entity
@Table(name = "member")
@Getter
@ToString(onlyExplicitlyIncluded = true)
public class Member {

    @Id @GeneratedValue
    @ToString.Include
    private Long id;

    @ToString.Include
    private String email;            // 평문 — 검색 빈도 높음 (별도 정책 필요)

    // 휴대폰번호: 양방향 암호화
    @Convert(converter = AesGcmCryptoConverter.class)
    private String phoneEnc;

    // 검색용 해시 (HMAC-SHA256 with pepper) — 부분일치는 불가
    private String phoneHash;

    @Column(name = "password_hash")
    private String passwordHash;

    // 주민등록번호는 가급적 저장하지 않는다.
    // 본인확인기관 CI 만 저장 (이미 단방향 변환된 값)
    private String ci;               // 88 bytes (Base64)
    private String di;               // 64 bytes (Base64)
}
```

### 검색이 필요한 암호화 컬럼
- 정확 일치 검색이 필요한 컬럼은 `xxx_hash` 컬럼을 추가하고 HMAC-SHA256(value, pepper) 저장. pepper는 KMS.
- 부분 일치(LIKE %010-1234%) 검색은 원천적으로 위험 — 검색용 별도 정책 협의.

---

## §3. 응답 마스킹 — Jackson Serializer

```java
// MaskingSerializers.java
public class EmailMaskingSerializer extends JsonSerializer<String> {
    @Override
    public void serialize(String v, JsonGenerator gen, SerializerProvider s) throws IOException {
        if (v == null || !v.contains("@")) { gen.writeString(v); return; }
        String[] parts = v.split("@", 2);
        String local = parts[0];
        String masked = local.length() <= 2
            ? local.charAt(0) + "*"
            : local.substring(0, 2) + "***";
        gen.writeString(masked + "@" + parts[1]);
    }
}

public class PhoneMaskingSerializer extends JsonSerializer<String> {
    @Override
    public void serialize(String v, JsonGenerator gen, SerializerProvider s) throws IOException {
        if (v == null) { gen.writeNull(); return; }
        // 010-1234-5678 → 010-****-5678
        gen.writeString(v.replaceAll("(\\d{3})-?\\d{4}-?(\\d{4})", "$1-****-$2"));
    }
}

public class NameMaskingSerializer extends JsonSerializer<String> {
    @Override
    public void serialize(String v, JsonGenerator gen, SerializerProvider s) throws IOException {
        if (v == null) { gen.writeNull(); return; }
        if (v.length() == 1) gen.writeString(v);
        else if (v.length() == 2) gen.writeString(v.charAt(0) + "*");
        else gen.writeString(v.charAt(0) + "*".repeat(v.length()-2) + v.charAt(v.length()-1));
    }
}

// PublicProfileDto.java — 본인이 아닌 사용자에게 보여줄 때
public record PublicProfileDto(
        Long id,
        @JsonSerialize(using = NameMaskingSerializer.class) String name,
        @JsonSerialize(using = EmailMaskingSerializer.class) String email,
        @JsonSerialize(using = PhoneMaskingSerializer.class) String phone
) {}
```

엔티티(`Member`)를 컨트롤러에서 그대로 반환하지 않는다. **DTO 분리** 필수.

---

## §4. 접속기록 / 감사로그 — AOP

```java
// AccessLog.java — append-only
@Entity
@Table(name = "access_log", indexes = @Index(columnList = "actorId, createdAt"))
public class AccessLog {
    @Id @GeneratedValue private Long id;
    private Long actorId;             // 누가 (관리자 또는 사용자)
    private String actorRole;
    private String action;            // READ_MEMBER, UPDATE_MEMBER, EXPORT, ...
    private Long targetSubjectId;     // 어떤 정보주체의
    private String targetFields;      // 어떤 필드 (name,phone,...)
    private String ip;
    private String userAgent;
    private LocalDateTime createdAt;
}

// @AuditPersonalData 마커
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface AuditPersonalData {
    String action();
    String fields() default "";
}

// AccessLogAspect.java
@Aspect
@Component
@RequiredArgsConstructor
public class AccessLogAspect {

    private final AccessLogRepository repo;
    private final HttpServletRequest request;

    // 법 제29조 / 안전성 확보조치 제8조: 접속기록 보관
    @AfterReturning(pointcut = "@annotation(audit)", returning = "ret", argNames = "jp,audit,ret")
    public void log(JoinPoint jp, AuditPersonalData audit, Object ret) {
        Long subjectId = extractSubjectId(jp.getArgs(), ret);
        AccessLog log = new AccessLog();
        log.setActorId(SecurityContextHolder.getContext()
                       .getAuthentication() != null
                       ? currentUserId() : null);
        log.setAction(audit.action());
        log.setTargetSubjectId(subjectId);
        log.setTargetFields(audit.fields());
        log.setIp(clientIp(request));
        log.setUserAgent(request.getHeader("User-Agent"));
        log.setCreatedAt(LocalDateTime.now());
        repo.save(log);
    }

    private String clientIp(HttpServletRequest r) {
        String h = r.getHeader("X-Forwarded-For");
        return h == null ? r.getRemoteAddr() : h.split(",")[0].trim();
    }
    // ...
}

// 사용 예
@RestController
@RequestMapping("/api/admin/members")
public class AdminMemberController {

    @GetMapping("/{id}")
    @AuditPersonalData(action = "READ_MEMBER", fields = "name,email,phone")
    public MemberDetailDto get(@PathVariable Long id) { ... }
}
```

접속기록 보관기간: 1년 (기본) / 2년 (민감·고유식별 또는 5만 명 이상). 별도 파티션 / cold storage 권장.

---

## §5. 로그 마스킹 — Logback

```xml
<!-- logback-spring.xml -->
<configuration>
  <appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
    <encoder class="ch.qos.logback.classic.encoder.PatternLayoutEncoder">
      <pattern>%d{ISO8601} %-5level [%thread] %logger - %replace(%msg){'(\d{2,3})-?(\d{3,4})-?(\d{4})', '$1-****-$3'}%n</pattern>
    </encoder>
  </appender>
  <!-- 더 견고한 패턴 — converter 등록 -->
  <conversionRule conversionWord="maskmsg" converterClass="com.example.log.PiiMaskingConverter"/>
  <root level="INFO">
    <appender-ref ref="STDOUT"/>
  </root>
</configuration>
```

```java
// PiiMaskingConverter.java
public class PiiMaskingConverter extends MessageConverter {

    // 주민번호 6-7자리 패턴
    private static final Pattern RRN  = Pattern.compile("\\d{6}-?[1-4]\\d{6}");
    private static final Pattern PHONE = Pattern.compile("01\\d-?\\d{3,4}-?\\d{4}");
    private static final Pattern EMAIL = Pattern.compile("([\\w.+-]{1,2})[\\w.+-]*@([\\w.-]+)");
    private static final Pattern CARD = Pattern.compile("\\d{4}-?\\d{4}-?\\d{4}-?\\d{4}");

    @Override
    public String convert(ILoggingEvent event) {
        String msg = event.getFormattedMessage();
        if (msg == null) return "";
        msg = RRN.matcher(msg).replaceAll("******-*******");
        msg = PHONE.matcher(msg).replaceAll(m -> m.group().substring(0,3) + "-****-" + m.group().substring(m.group().length()-4));
        msg = EMAIL.matcher(msg).replaceAll("$1***@$2");
        msg = CARD.matcher(msg).replaceAll("****-****-****-****");
        return msg;
    }
}
```

`@ToString(exclude = {...})` 으로 엔티티 toString 도 함께 정리.

---

## §6. 동의 관리

```java
@Entity
@Table(name = "consent_record")
public class ConsentRecord {
    @Id @GeneratedValue private Long id;
    private Long memberId;

    @Enumerated(EnumType.STRING)
    private ConsentType type;       // PRIVACY_REQUIRED, PRIVACY_OPTIONAL,
                                    // MARKETING_EMAIL, MARKETING_SMS,
                                    // MARKETING_NIGHT, THIRD_PARTY_PROVIDE,
                                    // OVERSEAS_TRANSFER, SENSITIVE_INFO
    private String policyVersion;
    private boolean agreed;
    private LocalDateTime agreedAt;
    private LocalDateTime withdrawnAt;
    private String ip;
}

public enum ConsentType {
    PRIVACY_REQUIRED(true),    // 법 제15조
    PRIVACY_OPTIONAL(false),
    MARKETING_EMAIL(false),    // 정보통신망법 제50조
    MARKETING_SMS(false),
    MARKETING_NIGHT(false),    // 야간(21~08) 별도 동의
    THIRD_PARTY_PROVIDE(false),// 법 제17조
    OVERSEAS_TRANSFER(false),  // 법 제28조의8
    SENSITIVE_INFO(false);     // 법 제23조

    private final boolean required;
    ConsentType(boolean required) { this.required = required; }
    public boolean isRequired() { return required; }
}

@Service
@RequiredArgsConstructor
public class ConsentService {

    private final ConsentRecordRepository repo;

    /** 동의 — 항목별 분리 동의 (법 제22조) */
    public void agree(Long memberId, ConsentType type, String policyVersion, String ip) {
        repo.save(new ConsentRecord(memberId, type, policyVersion, true, LocalDateTime.now(), null, ip));
    }

    /** 철회 — 동의보다 쉬워야 함 (단일 호출) */
    public void withdraw(Long memberId, ConsentType type) {
        repo.findActive(memberId, type).ifPresent(r -> {
            r.setWithdrawnAt(LocalDateTime.now());
            r.setAgreed(false);
        });
    }

    public boolean has(Long memberId, ConsentType type) {
        return repo.existsActive(memberId, type);
    }
}
```

### 가입 폼 검증
```java
public class SignupRequest {
    @NotNull private boolean tosAgreed;
    @NotNull private boolean privacyRequiredAgreed;   // 필수
    private boolean privacyOptionalAgreed;            // 선택
    private boolean marketingEmailAgreed;             // 선택
    private boolean marketingSmsAgreed;               // 선택
    private LocalDate birthDate;                      // 14세 미만 분기

    @AssertTrue(message = "필수 동의가 필요합니다")
    public boolean isRequiredAgreed() {
        return tosAgreed && privacyRequiredAgreed;
    }
}
```

---

## §7. 정보주체 권리 API

```java
@RestController
@RequestMapping("/api/me")
@RequiredArgsConstructor
public class SelfServiceController {

    private final MemberService memberService;
    private final ConsentService consentService;
    private final DataExportService exportService;

    /** 법 제35조: 열람 — 다운로드 형식 권장 */
    @GetMapping("/personal-data")
    public ResponseEntity<Resource> export(@AuthenticationPrincipal MemberPrincipal me) {
        Resource zip = exportService.buildPersonalDataPackage(me.getId());
        return ResponseEntity.ok()
                .header(HttpHeaders.CONTENT_DISPOSITION, "attachment; filename=my-data.zip")
                .body(zip);
    }

    /** 법 제36조: 정정 */
    @PatchMapping
    public void update(@AuthenticationPrincipal MemberPrincipal me,
                       @RequestBody @Valid MemberUpdateRequest req) {
        memberService.update(me.getId(), req);
    }

    /** 법 제36조: 삭제 (회원 탈퇴) */
    @DeleteMapping
    @AuditPersonalData(action = "WITHDRAW", fields = "ALL")
    public void withdraw(@AuthenticationPrincipal MemberPrincipal me) {
        memberService.withdraw(me.getId());
    }

    /** 법 제37조: 처리정지 */
    @PostMapping("/processing-stop")
    public void stopProcessing(@AuthenticationPrincipal MemberPrincipal me,
                               @RequestBody ProcessingStopRequest req) {
        memberService.stopProcessing(me.getId(), req.getScope());
    }

    /** 동의 철회 — 단일 DELETE 로 */
    @DeleteMapping("/consents/{type}")
    public void revokeConsent(@AuthenticationPrincipal MemberPrincipal me,
                              @PathVariable ConsentType type) {
        consentService.withdraw(me.getId(), type);
    }
}
```

---

## §8. 회원 탈퇴 / 파기

```java
@Service
@RequiredArgsConstructor
public class WithdrawalService {

    private final MemberRepository memberRepo;
    private final OrderRepository orderRepo;
    private final WithdrawnArchiveRepository archiveRepo;

    @Transactional
    public void withdraw(Long memberId) {
        Member m = memberRepo.findById(memberId).orElseThrow();

        // 1) 법정 보존 항목만 분리 보관 (전자상거래법 5년 등)
        boolean hasOrders = orderRepo.existsByMemberId(memberId);
        if (hasOrders) {
            archiveRepo.save(WithdrawnArchive.fromForLegal(m));
        }

        // 2) 원본 즉시 파기 — 물리적 DELETE
        memberRepo.delete(m);

        // soft-delete (is_deleted=true) 는 사용하지 않는다. 파기 의무 미이행 위험.
    }
}

// 파기 배치 — 보존기간 경과 시
@Component
@RequiredArgsConstructor
public class ArchivePurgeJob {

    private final WithdrawnArchiveRepository archiveRepo;

    @Scheduled(cron = "0 0 4 * * *")  // 매일 새벽 4시
    @Transactional
    public void purge() {
        LocalDate fiveYearsAgo = LocalDate.now().minusYears(5);
        int n = archiveRepo.deleteAllByWithdrawnDateBefore(fiveYearsAgo);
        log.info("purged archives = {}", n);
    }
}
```

---

## §9. TLS / 헤더

```java
// application.yml
server:
  ssl:
    enabled: true
    protocol: TLS
    enabled-protocols: TLSv1.2,TLSv1.3
  forward-headers-strategy: native

// SecurityHeadersConfig
http.headers(h -> h
    .httpStrictTransportSecurity(hsts -> hsts.includeSubDomains(true).maxAgeInSeconds(31536000))
    .contentTypeOptions(Customizer.withDefaults())
    .frameOptions(f -> f.deny())
    .referrerPolicy(r -> r.policy(ReferrerPolicy.SAME_ORIGIN))
);
```

---

## §10. 광고성 정보 발송

```java
@Service
@RequiredArgsConstructor
public class MarketingSender {

    private final ConsentService consentService;

    /** 정보통신망법 제50조 */
    public void send(Long memberId, MarketingMessage msg) {
        if (!consentService.has(memberId, ConsentType.MARKETING_SMS)) {
            return;  // 미동의자에게는 발송하지 않음
        }
        LocalTime now = LocalTime.now();
        boolean isNight = now.isAfter(LocalTime.of(20, 59)) || now.isBefore(LocalTime.of(8, 0));
        if (isNight && !consentService.has(memberId, ConsentType.MARKETING_NIGHT)) {
            return;  // 야간 별도 동의 없으면 보류
        }
        // (광고) 표시 및 수신거부 방법 필수 포함
        String body = "(광고) " + msg.body() + "\n수신거부: 080-XXX-XXXX";
        smsClient.send(memberId, body);
    }
}
```

---

## §11. 자주 묻는 안티패턴

| 안티패턴 | 문제 | 대안 |
|---|---|---|
| `entity.toString()` 으로 로그 출력 | PII 노출 | `@ToString(onlyExplicitlyIncluded=true)` |
| 회원 엔티티 그대로 컨트롤러 반환 | 응답에 비밀번호 해시·CI 포함 위험 | DTO 분리 |
| `is_deleted=true` soft delete 회원 탈퇴 | 파기 미이행 | 물리 삭제 + 법정보존만 별도 테이블 |
| 주민번호 컬럼 평문 | 법 제24조의2 위반 | CI/DI 또는 미저장 |
| 비밀번호 SHA-256 단독 해시 | 무차별 대입 취약 | BCrypt/SCrypt/Argon2 |
| 마케팅 체크박스 기본 ON | 분리 동의 위반 | 기본 OFF, 명시 선택 |
| 광고성 SMS에 (광고) 누락 | 정보통신망법 위반 | 본문 시작에 (광고) 포함 |
| AWS Tokyo 리전에 PII 저장 후 미고지 | 국외이전 미동의 | 동의 또는 Seoul 리전 |
| 관리자가 회원 전체 조회 가능 | 접근권한 최소화 위반 | 권한별 view 분리, AccessLog 필수 |
| 휴대폰 평문 컬럼으로 LIKE 검색 | 암호화 의무 위반 + 검색 가능 = 누출 위험 | 암호화 + HMAC 검색 컬럼 |
| 위도/경도 raw 저장 | 위치정보법 + 개보법 위반 | geohash 일반화 + 암호화 |
| 위치 이력 무기한 보관 | 위치정보법 6개월 의무 위반 | 자동 파기 배치 |

---

## §12. 휴대폰번호 — 암호화 + 비식별화

휴대폰번호는 한국에서 사실상의 식별자(본인확인·간편로그인·알림톡). 다음 4가지 패턴을 상황별로 조합한다.

| 용도 | 권장 |
|---|---|
| 원본 저장 (발송·본인확인용) | **AES-GCM 양방향 암호화** + **HMAC 해시(검색용)** |
| 로그·응답 표시 | **마스킹** (`010-****-5678`) |
| 분석·통계 (재식별 불가) | **가명처리**: HMAC + 키 폐기 또는 **일반화** (`010-12**-****`) |
| 외부 제공·공유 | **익명처리** 또는 **토큰화** (Tokenization) |

### 12-1. PhoneCryptoService — 통합 서비스

```java
// PhoneCryptoService.java
// 법 제29조 / 안전성 확보조치 제7조: 휴대폰번호는 가명/익명처리 또는 암호화 권장
@Service
@RequiredArgsConstructor
public class PhoneCryptoService {

    private final AesGcmCryptoConverter aesConverter;  // §2 의 컨버터 재사용
    private final HmacHasher hmac;                     // §12-2

    /** 입력 정규화: '+82 10-1234-5678' → '01012345678' */
    public String normalize(String raw) {
        if (raw == null) return null;
        String digits = raw.replaceAll("\\D", "");
        if (digits.startsWith("82")) digits = "0" + digits.substring(2);
        if (!digits.matches("01[016789]\\d{7,8}")) {
            throw new IllegalArgumentException("invalid Korean mobile number");
        }
        return digits;
    }

    /** 저장용 암호문 (AES-256-GCM) */
    public String encrypt(String normalized) {
        return aesConverter.convertToDatabaseColumn(normalized);
    }

    public String decrypt(String stored) {
        return aesConverter.convertToEntityAttribute(stored);
    }

    /** 정확 일치 검색용 — HMAC-SHA256 + pepper */
    public String searchHash(String normalized) {
        return hmac.hash(normalized);
    }

    /** UI/로그 마스킹: 01012345678 → 010-****-5678 */
    public String mask(String normalized) {
        if (normalized == null || normalized.length() < 8) return normalized;
        String head = normalized.substring(0, 3);
        String tail = normalized.substring(normalized.length() - 4);
        return head + "-****-" + tail;
    }

    /** 부분 일반화: 010-1234-5678 → 010-12**-**** (k-익명성 그룹용) */
    public String generalize(String normalized) {
        if (normalized == null || normalized.length() < 8) return normalized;
        return normalized.substring(0, 5) + "**-****";
    }

    /** 가명처리: HMAC 토큰 — 결합키(pepper)는 별도 보관, 폐기 시 비식별 완료 */
    public String pseudonymize(String normalized) {
        return "PHN_" + hmac.hash(normalized).substring(0, 16);
    }
}
```

### 12-2. HmacHasher — 검색·가명처리 공용

```java
// HmacHasher.java
@Component
public class HmacHasher {

    // pepper 는 DB·암호키와 다른 별도 KMS/Vault 슬롯에 보관
    @Value("${app.hmac.pepper}")
    private String base64Pepper;

    public String hash(String value) {
        if (value == null) return null;
        try {
            Mac mac = Mac.getInstance("HmacSHA256");
            mac.init(new SecretKeySpec(Base64.getDecoder().decode(base64Pepper), "HmacSHA256"));
            byte[] out = mac.doFinal(value.getBytes(StandardCharsets.UTF_8));
            return HexFormat.of().formatHex(out);
        } catch (GeneralSecurityException e) {
            throw new IllegalStateException(e);
        }
    }
}
```

### 12-3. Member 엔티티에 적용

```java
@Entity
public class Member {

    @Id @GeneratedValue
    private Long id;

    /** 암호화된 휴대폰 — 발송·본인확인 시 복호화 */
    @Column(name = "phone_enc", length = 256)
    private String phoneEnc;

    /** 정확 일치 검색용 해시 (인덱스 부여) */
    @Column(name = "phone_hash", length = 64, unique = true)
    private String phoneHash;

    /** 분석/관리자 화면 표시용 일반화 값 (선택) */
    @Column(name = "phone_generalized", length = 16)
    private String phoneGeneralized;

    public void setPhone(String raw, PhoneCryptoService svc) {
        String n = svc.normalize(raw);
        this.phoneEnc = svc.encrypt(n);
        this.phoneHash = svc.searchHash(n);
        this.phoneGeneralized = svc.generalize(n);
    }
}

// Repository — 평문 없이 검색
public interface MemberRepository extends JpaRepository<Member, Long> {
    Optional<Member> findByPhoneHash(String phoneHash);
}

@Service
@RequiredArgsConstructor
public class MemberLookupService {
    private final MemberRepository repo;
    private final PhoneCryptoService phoneCrypto;

    public Optional<Member> findByPhone(String rawPhone) {
        String n = phoneCrypto.normalize(rawPhone);
        return repo.findByPhoneHash(phoneCrypto.searchHash(n));
    }
}
```

### 12-4. 분석 파이프라인 — 가명처리

```java
// 원천 → 분석 DB 적재 시 휴대폰은 가명 토큰으로만 흘림
@Component
@RequiredArgsConstructor
public class AnalyticsExporter {

    private final PhoneCryptoService phoneCrypto;

    public AnalyticsEvent toAnalytics(Event src) {
        return AnalyticsEvent.builder()
                .phoneToken(phoneCrypto.pseudonymize(phoneCrypto.normalize(src.getPhone())))
                .eventType(src.getEventType())
                .occurredAt(src.getOccurredAt())
                .build();
    }
}
```

가명처리의 비식별 강도는 **pepper 의 분리 보관·관리** 에 달려 있다. pepper 가 분석 DB 와 같은 저장소에 있으면 가명처리로 인정되지 않을 수 있다.

---

## §13. 위치정보 — 암호화 + 비식별화

위치정보는 **위치정보법** 적용 대상. 「개인위치정보」(개인을 식별할 수 있는 위치)는 **별도 동의** + 6개월 자료 보관 등 강한 규제. 따라서 처음부터 비식별화·일반화하여 「개인위치정보 아님」으로 만드는 설계가 효율적이다.

| 용도 | 권장 |
|---|---|
| 실시간 배달·내비 (정확도 필수) | 짧은 보관 + **AES-GCM 암호화** + 사용 후 즉시 파기 |
| 통계/히트맵 (집계 가능) | **geohash 일반화** (5~6자리) + 익명처리 |
| 외부 제공/공유 | **K-익명성 보장 격자** + 노이즈 추가 |
| 분석 (재식별 불가 목표) | **공간 클로킹** (반경 N미터 내 무작위) |

### 13-1. 정밀도 vs 식별 가능성 (lat/lng 소수점)

| 소수점 | 대략적 정확도 | 식별 위험 |
|---|---|---|
| 5–6자리 | ~1m | 매우 높음 (개인위치정보) |
| 4자리 | ~11m | 높음 |
| 3자리 | ~110m | 중간 |
| 2자리 | ~1.1km | 낮음 |
| 1자리 | ~11km | 매우 낮음 |

용도에 맞는 최소 정밀도만 저장한다. 카페 추천이면 3자리, 도시 통계면 2자리.

### 13-2. LocationCryptoService

```java
// LocationCryptoService.java
// 위치정보법 제16조 + 개보법 안전성 확보조치 제7조
@Service
@RequiredArgsConstructor
public class LocationCryptoService {

    private final AesGcmCryptoConverter aesConverter;

    /** 원본 좌표 저장 (실시간 배달·내비처럼 정확도 필수 시) */
    public String encrypt(double lat, double lng) {
        String joined = lat + "," + lng;
        return aesConverter.convertToDatabaseColumn(joined);
    }

    public double[] decrypt(String enc) {
        String[] parts = aesConverter.convertToEntityAttribute(enc).split(",");
        return new double[]{ Double.parseDouble(parts[0]), Double.parseDouble(parts[1]) };
    }

    /** 일반화: 소수점 자릿수 truncation */
    public double[] generalize(double lat, double lng, int decimals) {
        double f = Math.pow(10, decimals);
        return new double[]{ Math.floor(lat * f) / f, Math.floor(lng * f) / f };
    }

    /** geohash 일반화 — precision 5 ≒ 4.9km, 6 ≒ 1.2km, 7 ≒ 153m */
    public String geohash(double lat, double lng, int precision) {
        return GeoHash.encodeHash(lat, lng, precision);  // davidmoten/geo
    }

    /** 공간 클로킹 — 반경 N미터 내 균등분포 노이즈 */
    public double[] cloak(double lat, double lng, double radiusMeters) {
        double r = radiusMeters * Math.sqrt(ThreadLocalRandom.current().nextDouble());
        double theta = ThreadLocalRandom.current().nextDouble() * 2 * Math.PI;
        // 1도 ≒ 위도 111,320m
        double dLat = (r * Math.cos(theta)) / 111_320d;
        double dLng = (r * Math.sin(theta)) / (111_320d * Math.cos(Math.toRadians(lat)));
        return new double[]{ lat + dLat, lng + dLng };
    }

    /** 차분 프라이버시 — Laplace 노이즈 */
    public double[] differentialPrivacy(double lat, double lng, double epsilon) {
        double sensitivityMeters = 100;
        double scale = (sensitivityMeters / 111_320d) / epsilon;
        return new double[]{
            lat + laplace(scale),
            lng + laplace(scale)
        };
    }

    private double laplace(double scale) {
        double u = ThreadLocalRandom.current().nextDouble() - 0.5;
        return -scale * Math.signum(u) * Math.log(1 - 2 * Math.abs(u));
    }
}
```

### 13-3. UserLocation 엔티티

```java
@Entity
@Table(name = "user_location")
public class UserLocation {

    @Id @GeneratedValue
    private Long id;

    private Long memberId;

    /** 원본 좌표 — 암호화 (정확도 필요 시에만) */
    @Column(name = "coord_enc", length = 256)
    private String coordEnc;

    /** 일반화 좌표 (소수 2~3자리) — 분석·UI 표시 */
    private Double latGeneral;
    private Double lngGeneral;

    /** geohash — 집계·인덱싱 */
    @Column(length = 12)
    private String geohash;

    @Column(name = "collected_at")
    private LocalDateTime collectedAt;

    /** 위치정보법: 자료 보관 6개월. 만료시각 인덱싱하여 자동 파기 */
    @Column(name = "expires_at")
    private LocalDateTime expiresAt;
}
```

### 13-4. 수집 시점 비식별화

```java
@Service
@RequiredArgsConstructor
public class LocationIngestService {

    private final LocationCryptoService loc;
    private final ConsentService consent;
    private final UserLocationRepository repo;

    /** 위치정보법 제18조: 수집 시 별도 동의 필수 */
    @Transactional
    public void ingest(Long memberId, double lat, double lng, LocationPurpose purpose) {
        if (!consent.has(memberId, ConsentType.LOCATION)) {
            throw new ConsentMissingException("LOCATION");
        }
        UserLocation u = new UserLocation();
        u.setMemberId(memberId);

        switch (purpose) {
            case REALTIME_DELIVERY -> {
                u.setCoordEnc(loc.encrypt(lat, lng));  // 정밀 보존
                double[] g = loc.generalize(lat, lng, 3);
                u.setLatGeneral(g[0]); u.setLngGeneral(g[1]);
                u.setGeohash(loc.geohash(lat, lng, 7));
            }
            case RECOMMENDATION -> {
                // 동네 단위 추천이면 원본 저장 자체를 피한다
                double[] g = loc.generalize(lat, lng, 2);
                u.setLatGeneral(g[0]); u.setLngGeneral(g[1]);
                u.setGeohash(loc.geohash(lat, lng, 5));
            }
            case ANALYTICS -> {
                // 노이즈 추가 후 격자만 저장
                double[] c = loc.cloak(lat, lng, 500);
                u.setGeohash(loc.geohash(c[0], c[1], 6));
            }
        }
        u.setCollectedAt(LocalDateTime.now());
        u.setExpiresAt(LocalDateTime.now().plusMonths(6));  // 위치정보법
        repo.save(u);
    }
}

public enum LocationPurpose {
    REALTIME_DELIVERY,   // 정확도 필수 — 사용 후 즉시 파기 권장
    RECOMMENDATION,      // 일반화로 충분
    ANALYTICS            // 클로킹 + 익명
}
```

### 13-5. 위치정보법 — 6개월 자동 파기

```java
// 위치정보법 제16조: 위치정보 수집·이용·제공 사실 확인자료 6개월 보관
@Component
@RequiredArgsConstructor
public class LocationPurgeJob {

    private final UserLocationRepository repo;

    @Scheduled(cron = "0 30 4 * * *")
    @Transactional
    public void purgeExpired() {
        int n = repo.deleteAllByExpiresAtBefore(LocalDateTime.now());
        log.info("purged expired locations = {}", n);
    }
}
```

### 13-6. K-익명성 격자 집계 — 외부 제공·대시보드

```java
// k-익명성 보장: 한 셀에 정보주체 < k 이면 마스킹
@Service
@RequiredArgsConstructor
public class LocationAggregator {

    private final UserLocationRepository repo;
    private static final int K = 5;  // 최소 5명

    /** geohash 격자별 집계 — k 미만은 출력 제외 */
    public List<GridStat> aggregate(int geohashPrecision) {
        return repo.countByGeohashPrefix(geohashPrecision).stream()
                .filter(row -> row.distinctMembers() >= K)
                .map(row -> new GridStat(row.geohash(), row.count()))
                .toList();
    }
}
```

### 13-7. 동의·고지 항목 (위치정보법 제18조)

위치정보 수집 동의 시 반드시 고지:
- 이용약관 명칭
- 위치정보 수집·이용·제공 목적
- 위치정보 보관 근거 및 기간 (6개월)
- 위치정보 제3자 제공 시 받는 자·목적·항목
- 위치정보주체의 권리(열람·정정·삭제·동의철회)
- 수집·이용·제공에 동의하지 않을 권리

```java
public enum ConsentType {
    // ... 기존
    LOCATION(false),               // 위치정보법 제18조
    LOCATION_THIRD_PARTY(false);   // 위치정보 제3자 제공
}
```

