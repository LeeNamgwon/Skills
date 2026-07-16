# 요구사항 분석 (Requirements Analysis)

## 1. 유스케이스 다이어그램 (Use Case Diagram)

```mermaid
graph TB
    subgraph "음성인식 시스템"
        UC1["로그인"]
        UC2["접속"]
        UC3["음성인식"]
        UC4["음성 처리"]
        UC5["결과 반환"]
    end
    
    User["사용자"]
    System["시스템"]
    
    User -->|사용| UC1
    User -->|사용| UC2
    User -->|사용| UC3
    UC3 -->|포함| UC4
    UC4 -->|포함| UC5
    UC1 -->|선행조건| UC2
```

## 2. 기능적 요구사항 (Functional Requirements)

### 2.1 로그인 화면 (Login Screen)
- **ID/패스워드 입력**: 사용자 인증 정보 입력
- **인증 검증**: 사용자 정보 검증
- **로그인 성공/실패 처리**: 인증 결과에 따른 처리

### 2.2 접속 화면 (Access Screen)
- **메인 대시보드 표시**: 로그인 후 메인 화면 표시
- **음성인식 기능 제공**: 음성 입력 인터페이스 제공
- **사용자 정보 표시**: 로그인한 사용자 정보 표시
- **세션 관리**: 사용자 세션 유지

### 2.3 음성인식 (Voice Recognition)
- **음성 입력 캡처**: 사용자의 음성 입력 수집
- **음성 처리**: 음성 신호 처리 및 변환
- **텍스트 변환**: 음성을 텍스트로 변환
- **결과 반환**: 인식 결과를 사용자에게 반환

## 3. 클래스 다이어그램 (Class Diagram)

```mermaid
classDiagram
    class User {
        +String userId
        +String password
        +String email
        +Boolean isLoggedIn
        +login(userId, password)
        +logout()
    }
    
    class LoginManager {
        +authenticate(User)
        +validateCredentials(userId, password)
        +createSession(User)
    }
    
    class VoiceRecognitionEngine {
        -List audioBuffer
        +captureAudio()
        +processAudio()
        +convertToText()
        +getRecognitionResult()
    }
    
    class AccessScreen {
        +User currentUser
        +VoiceRecognitionEngine voiceEngine
        +displayDashboard()
        +initializeVoiceRecognition()
        +handleVoiceInput()
    }
    
    class Session {
        +String sessionId
        +User user
        +DateTime createdTime
        +DateTime expiryTime
        +isValid()
    }
    
    User "1" --> "1" Session
    LoginManager --> User
    LoginManager --> Session
    AccessScreen --> User
    AccessScreen --> VoiceRecognitionEngine
    Session --> User
```

## 4. 시퀀스 다이어그램 (Sequence Diagram)

```mermaid
sequenceDiagram
    actor User as 사용자
    participant LoginUI as 로그인 화면
    participant LoginMgr as 로그인 관리자
    participant Database as 데이터베이스
    participant AccessScreen as 접속 화면
    participant VoiceEngine as 음성인식 엔진

    User->>LoginUI: ID/패스워드 입력
    LoginUI->>LoginMgr: 인증 요청
    LoginMgr->>Database: 사용자 정보 조회
    Database-->>LoginMgr: 사용자 정보 반환
    LoginMgr->>LoginMgr: 인증 검증
    LoginMgr-->>LoginUI: 인증 결과
    LoginUI-->>User: 인증 완료 알림
    
    User->>AccessScreen: 접속
    AccessScreen-->>User: 대시보드 표시
    
    User->>VoiceEngine: 음성 입력 시작
    VoiceEngine->>VoiceEngine: 음성 캡처
    VoiceEngine->>VoiceEngine: 음성 처리
    VoiceEngine->>VoiceEngine: 텍스트 변환
    VoiceEngine-->>AccessScreen: 인식 결과
    AccessScreen-->>User: 결과 표시
```

## 5. 비기능적 요구사항 (Non-Functional Requirements)

### 5.1 성능 (Performance)
| 요구사항 | 목표값 | 설명 |
|---------|--------|------|
| 로그인 응답시간 | < 1초 | 사용자 인증 완료까지의 시간 |
| 접속 화면 로딩 | < 2초 | 메인 화면 표시까지의 시간 |
| 음성인식 응답 | < 3초 | 음성 입력 후 텍스트 변환까지의 시간 |
| 처리량 | 1000+ TPS | 초당 처리 가능한 트랜잭션 수 |
| 메모리 사용 | < 500MB | 애플리케이션 메모리 사용량 |

### 5.2 저지연 (Low Latency)
| 요구사항 | 목표값 | 설명 |
|---------|--------|------|
| 네트워크 레이턴시 | < 200ms | 클라이언트-서버 왕복 시간 |
| 데이터베이스 쿼리 | < 100ms | DB 조회 응답시간 |
| 음성 처리 지연 | < 500ms | 음성 입력부터 처리 시작까지 |
| UI 반응성 | < 100ms | 사용자 입력에 대한 UI 반응시간 |
| 엔드-투-엔드 지연 | < 1초 | 사용자 요청부터 응답까지 총 시간 |

## 6. 시스템 아키텍처 다이어그램

```mermaid
graph TB
    subgraph "클라이언트 계층"
        LoginUI["로그인 화면"]
        AccessUI["접속 화면"]
        VoiceUI["음성인식 UI"]
    end
    
    subgraph "애플리케이션 계층"
        LoginMgr["로그인 관리자"]
        SessionMgr["세션 관리자"]
        VoiceProcessor["음성 처리 엔진"]
    end
    
    subgraph "데이터 계층"
        UserDB["사용자 DB"]
        SessionCache["세션 캐시"]
    end
    
    subgraph "외부 서비스"
        STT["음성-텍스트 변환 서비스"]
    end
    
    LoginUI -->|인증요청| LoginMgr
    LoginMgr -->|조회| UserDB
    LoginMgr -->|생성| SessionMgr
    SessionMgr -->|저장| SessionCache
    
    AccessUI -->|검증| SessionMgr
    AccessUI -->|시작| VoiceProcessor
    
    VoiceUI -->|음성입력| VoiceProcessor
    VoiceProcessor -->|변환요청| STT
    STT -->|결과| VoiceProcessor
    VoiceProcessor -->|결과| AccessUI
```

## 7. 요구사항 추적 행렬 (Requirements Traceability Matrix)

| ID | 요구사항 | 타입 | 우선순위 | 성능 목표 | 상태 |
|----|---------|----|--------|---------|------|
| FR-001 | 로그인 화면 | 기능 | 높음 | < 1초 | 요구사항 |
| FR-002 | 접속 화면 | 기능 | 높음 | < 2초 | 요구사항 |
| FR-003 | 음성인식 | 기능 | 높음 | < 3초 | 요구사항 |
| NFR-001 | 로그인 성능 | 비기능 | 높음 | < 1초 | 요구사항 |
| NFR-002 | 음성인식 성능 | 비기능 | 높음 | < 3초 | 요구사항 |
| NFR-003 | 저지연 | 비기능 | 높음 | < 200ms | 요구사항 |
| NFR-004 | 처리량 | 비기능 | 중간 | 1000+ TPS | 요구사항 |
| NFR-005 | 메모리 효율 | 비기능 | 중간 | < 500MB | 요구사항 |

## 8. 상태 다이어그램 (State Diagram)

```mermaid
stateDiagram-v2
    [*] --> 미로그인
    
    미로그인 --> 로그인_대기
    로그인_대기 --> 로그인_검증
    로그인_검증 --> 로그인_성공 : 인증 성공
    로그인_검증 --> 로그인_실패 : 인증 실패
    로그인_실패 --> 로그인_대기
    
    로그인_성공 --> 접속_화면
    접속_화면 --> 음성인식_대기
    음성인식_대기 --> 음성_입력
    음성_입력 --> 음성_처리
    음성_처리 --> 결과_표시
    결과_표시 --> 음성인식_대기
    
    접속_화면 --> 로그아웃
    로그아웃 --> 미로그인
    
    미로그인 --> [*]
```

## 9. 배포 구성도 (Deployment Diagram)

```mermaid
graph TB
    subgraph "사용자 장치"
        ClientApp["클라이언트 애플리케이션<br/>(로그인, 접속, 음성인식)"]
    end
    
    subgraph "API 서버"
        AuthAPI["인증 API<br/>(로그인 처리)"]
        VoiceAPI["음성인식 API<br/>(음성 처리)"]
    end
    
    subgraph "데이터 서버"
        UserDB["사용자 DB<br/>(PostgreSQL)"]
    end
    
    subgraph "외부 서비스"
        STTSVC["STT 서비스<br/>(Google Cloud Speech-to-Text)"]
    end
    
    ClientApp -->|HTTP/HTTPS| AuthAPI
    ClientApp -->|HTTP/HTTPS| VoiceAPI
    AuthAPI -->|쿼리| UserDB
    VoiceAPI -->|API 호출| STTSVC
    VoiceAPI -->|로깅| UserDB
```

---

### 문서 작성 정보
- **작성일**: 2026-07-16
- **시스템명**: 음성인식 시스템
- **버전**: 1.0
