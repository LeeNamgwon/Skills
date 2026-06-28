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
