# ADR-003: Vercel Timeout 대응 및 API 처리 구조

* Status: Accepted
* Date: 2026-01-11
* Deciders: 팀 전체
* Context/Scope: 질문 생성 API의 안정성 및 응답 지연 처리 정책 결정

---

## 1. Context (맥락)
* 우리 프로젝트는 `Client` → `Next.js (BFF)` → `NestJS (Core)` 구조를 따른다.
* 질문 생성 로직이 LLM을 사용하지만, 실제 생성 시간은 길지 않을 것으로 판단된다.
* Vercel의 Serverless Timeout은 설정(최대 60초)을 통해 충분히 확보 가능하므로 인프라 제약은 문제가 되지 않는다.
* 단, 예기치 않은 지연으로 인해 사용자가 무한정 대기하는 상황을 방지하고 빠른 실패(Fail-fast)를 보장할 필요가 있다.

---

## 2. Decision (결정)
* **기존 아키텍처 동일 적용**
    * 질문 생성 API도 다른 일반 API와 동일하게 `Client` → `Next.js` → `NestJS` 흐름으로 동기 처리한다.
* **서버 측 어플리케이션 타임아웃 (10초) 설정**
    * 인프라(Vercel) 레벨의 타임아웃에 의존하지 않고, **서버(Backend/BFF) 로직 내에서 10초 타임아웃**을 명시적으로 설정한다.
    * 10초 내에 질문이 생성되지 않으면 실패로 간주하고 즉시 에러를 반환하여, 시스템의 리소스 점유를 막고 사용자에게 빠른 피드백을 제공한다.

---

## 3. Drivers (결정 요인)
* **안정성 (Stability)**
    * 외부 LLM의 응답 지연이 전체 시스템의 스레드/리소스를 장시간 점유하는 것을 방지한다.
* **사용자 경험 (UX)**
    * 무한 로딩 대신 빠르게 실패를 알리고 재시도를 유도하는 것이 낫다.
* **일관성 (Consistency)**
    * 별도의 비동기/폴링/스트리밍 구조를 도입하지 않고 표준 아키텍처를 유지하여 개발 및 유지보수 효율성을 높인다.

---

## 4. Considered Options (대안)

### Option 1: Polling / Streaming
* **설명**: 응답이 매우 길어질 것을 대비해 구조를 변경.
* **결과**: **Rejected**. (질문 생성이 생각보다 빠르며, 굳이 복잡한 구조를 도입할 필요가 없음)

### Option 2: 인프라 타임아웃(Vercel 기본값) 의존
* **설명**: 별도 설정 없이 Vercel이 끊어줄 때까지 기다림.
* **결과**: **Rejected**. (불필요하게 긴 대기 시간 발생 가능, 명시적인 제어가 어려움)

---

## 5. Consequences (영향)
* **Positive**: 아키텍처가 단순하며, 예외 상황에서도 시스템이 빠르게 회복된다.
* **Negative**: 10초를 초과하는 정상적인 지연(네트워크 일시 지연 등)도 실패 처리될 수 있다.

---

## 6. Implementation Checks (구현 상세)
* **Timeout**: `AbortController`를 사용하여 10초(10,000ms) 강제 종료 타임아웃 적용.
* **Retry Policy**: 실패 시 최대 1회 재시도 (Transient Failure 대응).
* **Exception Handling**: 타임아웃 발생 시 `InternalServerErrorException`을 반환하여 클라이언트가 즉시 에러 상황을 인지하도록 함.

---

## 7. Follow-ups (후속 액션)
* Backend/BFF 코드 내 HTTP Client(fetch)에 `signal` 옵션 적용.
