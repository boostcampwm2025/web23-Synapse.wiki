# ADR-009: Google OAuth 로그인 시나리오 및 보안 설계

* Status: Accepted
* Date: 2026-01-27
* Deciders: 팀 전체
* Context/Scope: Google OAuth 로그인 시나리오 및 BFF(Next.js) 기반의 보안 설계 정의

---

## 1. Context (맥락)
* 우리 프로젝트는 **Next.js를 BFF(Backend For Frontend)** 로 두고, **NestJS 백엔드를 외부에 노출하지 않는 구조**를 지향한다.
* 이에 따라 Google OAuth 로그인 또한 브라우저가 NestJS를 직접 호출하지 않고, **Next.js를 경유하는 안전한 인증 흐름**으로 진행해야 한다.
* 인증 과정에서의 보안 위협(CSRF, 토큰 탈취 등)을 방지하기 위한 명확한 표준 시나리오가 필요하다.

---

## 2. Decision (결정)

### 2.1 시스템 구성
* **Client**: Browser
* **BFF**: Next.js (외부 노출)
* **Backend**: NestJS (외부 비노출, Private Subnet 권장)
* **Auth Provider**: Google OAuth 2.0

### 2.2 설계 원칙
* **NestJS 비노출**: 브라우저는 Next.js 엔드포인트만 접근한다.
* **Server-side Code Handling**: OAuth `code` 교환은 NestJS 서버 내부에서만 수행한다.
* **HttpOnly Cookie**: 최종 발급된 Access/Refresh Token은 브라우저의 JS가 접근할 수 없는 HttpOnly 쿠키로 관리한다.
* **State Parameter**: CSRF 방지를 위해 난수화된 `state` 값을 검증한다.

### 2.3 OAuth 로그인 시나리오 상세

#### 1️⃣ 로그인 시작
1. **Client**: 사용자가 "구글 로그인" 버튼 클릭.
2. **Client → Next.js**: `GET /api/auth/login/google` 요청.
3. **Next.js → NestJS**: `GET /auth/google` 요청 (Proxy).
4. **NestJS**:
    * `state` 값 생성 및 서버 저장소(Redis/Memory)에 저장 (TTL 설정).
    * Google OAuth 인증 URL 생성 (state 포함).
5. **NestJS → Next.js**: 인증 URL 반환.
6. **Next.js → Client**: Google 로그인 페이지로 리다이렉트.

#### 2️⃣ Google 인증 및 권한 승인
1. **User**: Google 계정 로그인 및 권한 승인.
2. **Google → Client**: Next.js API Route로 리다이렉트 (`/api/auth/google/callback?code=...&state=...`).

#### 3️⃣ 인증 코드 전달 및 검증
1. **Client → Next.js**: 리다이렉트된 URL(`callback`) 요청.
2. **Next.js → NestJS**: `POST /auth/google/callback` 요청 (Body: code, state).
3. **NestJS**:
    * `state` 유효성 검증 (불일치 시 예외 발생, 1회 사용 후 폐기).
    * Google OAuth 서버에 `code` 전달하여 Token 교환.
    * 획득한 Google 사용자 정보로 회원가입/로그인 처리.

#### 4️⃣ 토큰 발급 및 세션 확정
1. **NestJS**: 서비스 전용 **Access Token / Refresh Token** 생성.
2. **NestJS → Next.js**: JWT 토큰 응답.
3. **Next.js**: Access/Refresh Token을 **HttpOnly, Secure 쿠키**로 설정.
4. **Next.js → Client**: 메인 페이지로 리다이렉트.

---

## 3. Sequence Diagram (시퀀스 다이어그램)

<img width="7197" height="6370" alt="OAuth Sequence Diagram" src="https://github.com/user-attachments/assets/e195050a-d0ef-42d4-8bbc-875b12718444" />

---

## 4. Drivers (결정 요인)
* **Security (보안)**: 백엔드 서버를 숨기고(Hide Backend), 토큰을 쿠키로 관리하여 XSS 및 탈취 위험을 최소화함.
* **Integrity (무결성)**: `state` 검증을 통해 CSRF 공격을 방어하고, 로그인 요청의 정합성을 보장함.
* **Separation of Concerns (관심사 분리)**: Next.js는 라우팅과 쿠키 설정에 집중하고, 비즈니스 로직(인증 처리)은 NestJS가 전담함.

---

## 5. Consequences (영향)
* **Positive**: 보안성이 강화되고, 프론트엔드-백엔드 간의 역할이 명확해짐.
* **Negative**: 단순한 Client-Side OAuth보다 네트워크 홉(Hop)이 늘어나고 구현 복잡도가 다소 증가함.

---

## 6. Considered Options (대안)

### Option 1: Client-Side Direct OAuth
* **설명**: 브라우저에서 직접 Google Auth를 처리하고, 백엔드에 토큰만 전달.
* **장점**: 구현이 매우 간단함.
* **단점**: Access Token이 브라우저에 노출되어 탈취 위험이 큼.
* **결과**: **Rejected** (보안성 부족).

---

## 7. Follow-ups (후속 액션)
* **API 구현**: Next.js API Route 및 NestJS Auth Controller 구현.
* **인프라**: Redis 등 Session Store 구성 (State/Refresh Token 관리).
