# ADR-008: CI E2E 테스트 전략 수립

* Status: Accepted
* Date: 2026-01-26
* Deciders: 팀 전체
* Context/Scope: PR 단계에서의 API 검증 및 사이드 이펙트 방지를 위한 CI 테스트 전략 결정

---

## 1. Context (맥락)
* 프로젝트가 커짐에 따라 스쿼시 머지 전략을 사용하고 있으나, 코드 충돌 해결 과정에서 의도치 않은 사이드 이펙트가 발생하는 경우가 빈번해졌다.
* 단위 테스트(Unit)만으로는 이러한 연동 오류를 잡기에 불충분하여, PR 단계에서 API의 동작을 검증할 수 있는 추가적인 테스트 레이어가 필요하다.
* 프론트엔드 연동 전에 백엔드 API의 정확성을 보장하는 "인증서" 역할의 테스트 보고서가 필요하다.

---

## 2. Decision (결정)

### **[방식 A: Jest + Supertest]** 를 채택하여 CI 파이프라인에 통합한다.

* **테스트 범위**: 핵심 CRUD, 인증/인가, Health Check 등 주요 비즈니스 로직.
* **실행 시점**: GitHub Actions의 PR Check 단계.
* **인프라 구성**:
    * GitHub Actions Service로 **MySQL** 컨테이너만 구동.
    * NestJS 앱은 **In-Memory**로 실행하여 `supertest`로 API 호출 검증.

---

## 3. Drivers (결정 요인)
* **Monorepo 호환성 (TurboRepo)**
    * `TurboRepo`의 캐싱 메커니즘을 100% 활용하기 위해, 외부 스크립트(Newman)보다는 코드 기반의 `Jest`가 유리하다.
* **빠른 피드백 (Fast Feedback)**
    * 실제 서버를 띄우고 기다리는(E2E Blackbox) 방식보다, In-Memory 실행 방식(Whitebox Integration)이 훨씬 빠르다. PR 단계에서는 속도가 중요하다.
* **타입 안전성 (Type Safety)**
    * TypeScript 기반이므로 DTO 변경 시 테스트 코드에서도 컴파일 에러가 발생하여 빠른 대응이 가능하다.

---

## 4. Considered Options (대안)

### Option 1: White-box (Jest + Supertest)
* **설명**: NestJS 내부 모듈을 메모리에 올리고 HTTP 요청을 모킹.
* **장점**: 실행 속도 빠름, 유지보수 용이(IDE 지원), 디버깅 쉬움.
* **단점**: 실제 네트워크 환경과는 다소 차이가 있음.
* **결과**: **Accepted**.

### Option 2: Black-box (Postman/Newman)
* **설명**: 실제 서버를 띄우고 외부에서 HTTP 요청 수행.
* **장점**: 실제 환경과 가장 유사, 기획자/QA 협업 용이.
* **단점**: 실행 속도 느림(서버 부팅 대기), CI 설정 복잡, Turbo 캐싱 어려움.
* **결과**: **Rejected** (CI 단계에서는 비효율적).

---

## 5. Consequences (영향)
* **Positive**: PR 머지 전에 API의 정상 동작을 보장하여 메인 브랜치의 안정성이 향상된다. 프론트엔드 팀은 "통과된 API"라는 신뢰를 가질 수 있다.
* **Negative**: 테스트 코드 작성 비용이 발생한다.

---

## 6. Follow-ups (후속 액션)
* `test/app.e2e-spec.ts` 등 주요 E2E 테스트 파일 작성.
* GitHub Actions Workflow에 `npm run test:e2e` 단계 추가.
* PR 코멘트에 테스트 결과 리포트 연동 (선택 사항).
