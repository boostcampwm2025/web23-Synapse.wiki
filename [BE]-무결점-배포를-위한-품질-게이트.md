# [BE] 무결점 배포를 위한 품질 게이트: CI 통합 E2E 테스트 인프라 구축

## 1. 문제 정의 (Problem Definition)

PSI 프로젝트는 모노레포(Monorepo) 구조 내에서 백엔드와 프론트엔드가 긴밀하게 상호작용합니다. 개발 과정에서 다음과 같은 품질 저하 요소가 식별되었습니다.

1. **환경 파편화에 따른 'Flaky Test':** 개발자의 로컬 MySQL 설정과 배포 환경(Staging/Production)의 미세한 설정 차이로 인해, 특정 환경에서만 테스트가 실패하거나 성공하는 현상 발생.
2. **테스트 간 데이터 간섭:** 이전 테스트 케이스가 DB에 남긴 잔재 데이터가 다음 테스트의 검증(Assertion) 결과에 영향을 주어 테스트의 신뢰도를 떨어뜨림.
3. **API 작동 오류:** DTO(Data Transfer Object) 정의와 실제 유입 데이터 간의 괴리 혹은 머지 전략으로 인한 충돌 해결에 의한 사이드 이펙트로 인해 런타임에 예상치 못한 `500 Internal Server Error`가 빈번하게 발생.

## 2. AS-IS vs TO-BE 분석

| 구분 | AS-IS (기존 문제점) | TO-BE (해결 전략) |
| :--- | :--- | :--- |
| **테스트 환경** | 로컬/Staging 불일치 (Flaky) | **Docker Service Container**<br>(Prod와 동일한 격리 환경) |
| **데이터 상태** | 잔재 데이터로 인한 간섭 발생 | **Atomic TRUNCATE**<br>(`seed-db`로 완벽 초기화) |
| **검증 시점** | 서비스 로직 실행 중 에러 발견 | **DTO Validation Pipe**<br>(요청 진입 즉시 차단) |
| **배포 신뢰도** | "내 로컬에선 되는데요" | **CI 파이프라인 통과 = 배포 보장** |

## 3. 원인 분석 (Root Cause Analysis)

* **상태 보존의 문제:** DB를 사용하는 테스트는 기본적으로 '상태(State)'를 가집니다. 외래 키 제약 조건(FK) 때문에 단순한 `DELETE` 문으로는 테이블을 깨끗하게 비우기 어렵고, `Auto-increment` 값이 초기화되지 않아 ID 기반 검증 코드가 깨지는 것이 근본 원인이었습니다.
* **검증 레이어의 부재:** NestJS의 `ValidationPipe`가 느슨하게 설정되어 있어, 잘못된 형식의 데이터가 서비스 로직 깊숙이 침투한 뒤에야 에러가 발견되었습니다.

## 4. 시도 및 대안 (Attempts & Alternatives)

### 대안 1: In-memory DB (SQLite) 사용

* **장점:** 속도가 매우 빠르고 별도의 인프라 설정이 필요 없음.
* **단점/Trade-off:** MySQL 고유의 문법이나 제약 조건 동작 방식이 달라, 실제 운영 DB에서의 장애를 사전에 발견하기 어려움 (**Environment Parity** 위배).

### 대안 2: 개별 테스트 코드 내 수동 Cleanup

* **장점:** 추가적인 유틸리티 구현이 필요 없음.
* **단점/Trade-off:** 모든 테스트 파일에 중복된 삭제 로직이 들어가며, 테이블이 추가될 때마다 모든 테스트 코드를 수정해야 하는 유지보수 지옥 발생.

## 5. 최종 해결 (Final Solution)

### 5.1. 완전 격리(Isolation)를 위한 `seed-db.ts` 유틸리티 구현

테스트 실행 전 DB를 가장 빠르고 확실하게 초기화하는 전략을 수립했습니다.

* **기술적 도전:** 외래 키 제약 조건을 무시하고 모든 테이블을 원자적으로 비우는 로직을 구현했습니다.
* **핵심 로직:** `SET FOREIGN_KEY_CHECKS = 0` 명령어를 통해 제약 조건을 일시 해제한 뒤, 모든 테이블에 대해 `TRUNCATE`를 수행하여 데이터 삭제와 동시에 `Auto-increment` 값을 초기화합니다.
* **위치:** `packages/backend/test/utils/seed-db.ts`

### 5.2. CI 파이프라인 내 MySQL Service Container 통합

GitHub Actions 환경을 프로덕션과 동일하게 맞추기 위해 인프라를 코드로 제어했습니다.

* **동작 원리:** `.github/workflows/ci.yml`에서 `services` 항목을 정의하여, 테스트 러너 옆에 실제 MySQL 컨테이너를 구동합니다.
* **이점:** 인메모리 DB가 아닌 '진짜 DB' 위에서 테스트를 수행하므로, DB 제약 조건 위반이나 데이터 타입 불일치 문제를 배포 전에 100% 잡아낼 수 있습니다.

### 5.3. DTO 기반의 엄격한 전역 검증 가드레일 (`main.ts`)

데이터 유입 단계에서 품질을 강제하기 위해 `ValidationPipe` 설정을 고도화했습니다.

```typescript
// packages/backend/src/main.ts
app.useGlobalPipes(new ValidationPipe({
  whitelist: true,      // DTO에 없는 속성은 제거
  forbidNonWhitelisted: true, // 없는 속성 유입 시 에러 발생
  transform: true,      // 요청 데이터를 DTO 타입으로 자동 변환
}));

```

* **결과:** 잘못된 API 요청은 컨트롤러에 도달하기도 전에 차단되어 서비스 로직의 순수성을 보장합니다.

## 6. 생각해볼 점 (Lessons Learned)

* **품질은 프로세스에서 나온다:** 엔지니어의 주의력에 의존하는 대신, CI 파이프라인이라는 **강제적인 품질 게이트**를 두는 것이 장기적인 개발 생산성을 높이는 길임을 배웠습니다.
* **Fail Fast:** 에러는 운영 서버가 아닌 CI 단계에서, 그리고 서비스 로직 깊은 곳이 아닌 엔트리 포인트(DTO Validation)에서 발견될수록 수정 비용이 저렴해집니다.
* **Trade-off의 이해:** 실제 DB 컨테이너를 띄우는 방식은 테스트 속도를 다소 희생시키지만, **배포 신뢰도**라는 더 큰 가치를 얻기 위한 합리적인 선택이었습니다.
* **머지 전략에 맞게:** 단순히 이런 파이프 라인이 테스트, 환경, 리팩토링을 위한 준비 등에 영향을 받지만 이렇게까지 품질 게이트를 견고하게 구축한 것은 squash merge를 사용하면서 발생한 문제도 반영되었다. 협업을 하는 관점에서 같은 파일을 수정할 일이 많았기 때문에 충돌이 많이 일어났고, 이 과정에서의 사이드 이펙트로 자잘한 api 버그가 일어나기도 했다. 이런 팀의 협업 문화 등도 영향을 주는 결정이었다.

---

## 📚 참고 자료 (References)

### 1. 관련 소스 코드 및 설정

* `packages/backend/test/utils/seed-db.ts`: DB 초기화 유틸리티.
* `.github/workflows/ci.yml`: MySQL 서비스 컨테이너 및 CI 자동화 설정.
* `packages/backend/src/main.ts`: 전역 Validation 가드 설정.
* `packages/backend/test/e2e/interview.e2e-test.ts`: 실제 구축된 인프라 위에서 구동되는 E2E 테스트 케이스.

### 2. 기술적 배경지식

* **Environment Parity (12-Factor App):** [12factor.net/dev-prod-parity](https://12factor.net/dev-prod-parity) - 개발, 테스트, 운영 환경을 최대한 유사하게 유지해야 한다는 원칙.
* **Database Truncate vs Delete:** `TRUNCATE`가 성능적으로 왜 유리하고 ID 초기화에 왜 필수적인지에 대한 이해.
* **GitHub Actions Service Containers:** [Official Docs](https://docs.github.com/en/actions/using-containerized-services/about-service-containers) - CI 상에서 독립적인 서비스 환경을 구축하는 방법.
