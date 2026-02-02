# 2026-01-08 오전 회의록 상세 요약

## 1. 회의 개요
**일시:** 2026-01-08 오전

**참석자:** @J113_박영규, @J225_임건혁, @J007_강범창, @J232_임장혁

**주요 안건:** 인증(Authentication) 아키텍처 결정(BFF), 영상 녹화/재생 기술 검토, 백로그(Backlog) 점검 및 개발 일정 논의

---

## 2. 상세 논의 및 결정 사항

### 🔐 인증 아키텍처 (Auth Architecture)
#### 1) BFF (Backend for Frontend) 패턴 도입
- **결정:** Next.js를 인증 및 API Gateway 역할을 하는 **BFF**로 활용하기로 결정.
- **구조:**
    - `Client(Browser)` <-> `Next.js (BFF)`: Session/Cookie 기반 통신.
    - `Next.js (BFF)` <-> `Nest.js (Backend)`: JWT/Token 기반 통신.
- **장점:**
    - 보안 강화 (토큰 및 백엔드 URL 은폐).
    - Next.js의 Caching 기능 활용 가능.
    - 클라이언트 로직 단순화 (단일 도메인 통신).
- **소셜 로그인 (Google OAuth):**
    - Next.js에서 OAuth Callback을 처리하고, Google과 통신하여 토큰 교환 후 세션 생성.

### 📹 영상 녹화 및 저장 (Video Recording)
#### 1) 기술적 이슈 및 검토
- **Browser Resource:** 브라우저 내에서 인코딩/녹화 시 리소스 소모가 커서 저사양 기기에서 크래시 발생 가능성 우려.
- **Storage:**
    - **Google Drive:** API 대역폭 제한(Blocking) 우려로 스트리밍 서비스에 부적합할 수 있음.
    - **AWS S3:** 비용 문제는 있으나 가장 안정적인 대안.
- **Replay (다시보기):**
    - 브라우저 부하가 크다면 리플레이 기능을 제외하거나, 서버에서 인코딩 후 S3 URL만 제공하는 방식 고려.

### 📅 개발 일정 및 백로그 (Backlog & Schedule)
#### 1) 백로그 확정
- **필수 기능:** 로그인/로그아웃, 회원탈퇴, 토큰 갱신(Refresh).
- **인프라/DevOps:**
    - **Logging:** `winston` 라이브러리를 사용하여 간단하게 구성. (Prometheus/Grafana 등 복잡한 모니터링은 현재 단계에서 제외)
    - **CI/CD:** 기본 설정 완료, 배포 파이프라인 마무리 필요.
    - **Testing:** 테스트 코드(Jest 등) 작성 필요성은 공감하나, 일정상 UI/UX 및 핵심 기능 구현을 우선순위에 둠.

---

## 3. 액션 아이템 & 향후 계획 (Next Steps)

1.  **영상 기술 검증 (PoC):**
    - **담당:** @J007_강범창 (주말 진행 예정)
    - **내용:** 다양한 기기(Mac, 저사양 노트북, 모바일 등)에서 웹 브라우저 녹화 성능 테스트.
2.  **API 명세 마무리:**
    - 인증 로직 확정에 따른 API 명세 구체화.
3.  **개발 환경 세팅:**
    - 공통 설정(Linter, Formatter, 기본 라이브러리) 확정 후 본격적인 개발 착수.
