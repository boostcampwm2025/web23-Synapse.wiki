# MSW와 환경변수로 프론트엔드-백엔드 개발 독립성 확보하기

프론트엔드와 백엔드 개발을 독립적으로 진행할 수 있도록 **MSW(Mock Service Worker)** 를 도입하여, 실제 API 서버 없이도 프론트엔드 개발과 테스트가 가능한 환경을 구축하였습니다.

> **요약**
>
> - Next.js의 Server/Client 혼재 환경에서 MSW Service Worker(클라이언트)와 조건부 분기(서버) 이중 전략으로 완벽한 Mocking 구현
> - 환경변수 한 줄(`API_MOCK=true`)로 Mock/Real API 즉시 전환 가능
> - 절대/상대 경로 이중 핸들러 등록으로 다양한 배포 환경에서 일관된 동작 보장
> - 결과적으로 백엔드 의존성 없이 프론트엔드 개발이 가능하고, 오프라인 환경에서도 전체 기능 테스트가 가능한 독립적인 개발 환경 구축

---

## 🚩 문제 상황

프론트엔드와 백엔드가 병렬로 개발되는 환경에서 다음과 같은 문제들이 있었습니다:

1.  **백엔드 의존성**: 실제 API 서버를 띄워야만 프론트엔드 개발이 가능한 상황
2.  **로컬 개발의 번거로움**: 개발 시 항상 백엔드 서버를 띄워야 하는 불편함
3.  **네트워크 의존성**: 네트워크 상태에 따라 개발 효율이 저하되는 문제
4.  **테스트의 어려움**: 실제 API 없이 UI/UX 검증이 불가능한 상황
5.  **Mock 데이터 관리의 어려움**: `process.env.NODE_ENV === 'development'` 조건으로 각 함수마다 Mock 데이터를 직접 반환하는 방식을 사용했으나, 코드가 복잡해지고 팀원들이 개발 과정에서 해당 코드를 삭제해버리는 일이 반복됨

**프론트엔드 팀이 독립적으로 개발할 수 있으면서도, Mock 데이터를 중앙에서 체계적으로 관리할 수 있는 환경이 필요했습니다.**

## 💭 고민

MSW를 도입하기 전, 다음과 같은 고민들이 있었습니다:

*   어떻게 **실제 API 서버 없이** 프론트엔드 개발을 진행할 수 있을까?
*   Next.js의 **Server Component와 Client Component 모두에서** Mock API가 동작하게 하려면 어떻게 해야 할까?
*   Mock과 Real API를 **쉽게 전환**할 수 있는 방법은 무엇일까?
*   다양한 **배포 환경(절대 경로/상대 경로)** 에서도 일관되게 동작하려면 어떻게 해야 할까?
*   각 함수에 흩어진 **Mock 데이터를 중앙에서 관리**하려면?

## ✨ 해결 과정

### 초기 상태: 인라인 Mock 데이터

초기에는 각 Server Action마다 개발 환경 체크 후 Mock 데이터를 직접 반환하는 방식을 사용했습니다.



```
export async function generateQuestion({ interviewId }) {
  const { user } = await getUserSession();

  // 개발 환경에서는 Mock 데이터 반환
  if (process.env.NODE_ENV === "development") {
    return {
      questionId: `mock-${Date.now()}`,
      question: "[MOCK] 예시 질문입니다.",
      createdAt: new Date().toISOString(),
      isLast: false,
    };
  }

  // 실제 API 호출
  const response = await fetch(/* ... */);
  return await response.json();
}
```



**하지만 이 방식은 문제가 많았습니다:**

*   Mock 로직이 비즈니스 로직과 섞여 코드가 복잡해짐
*   각 함수마다 Mock 데이터를 개별 관리해야 해서 일관성 유지가 어려움
*   프로덕션 배포 시 Mock 코드 제거를 깜빡할 위험
*   **팀원들이 개발하다가 불편해서 해당 조건문을 삭제해버리는 일이 반복됨**

## 첫 번째 시도: MSW만 사용

Mock 데이터를 중앙에서 관리하고 비즈니스 로직과 분리하기 위해 MSW를 도입했습니다.


```
export const worker = setupWorker(...handlers);
worker.start();
```



**하지만 곧 문제를 발견했습니다:**

*   Service Worker는 **브라우저 API**이기 때문에 서버 사이드에서 동작하지 않음
*   Next.js의 Server Actions와 Server Components에서 발생하는 요청은 intercept가 불가능
*   결과적으로 클라이언트 요청만 Mocking되고 서버 요청은 실패하는 상황 발생

> **Next.js App Router의 Server/Client 하이브리드 구조를 제대로 고려하지 못했던 것입니다.**

## 두 번째 시도: 조건부 분기 추가

MSW가 서버 사이드를 커버하지 못하는 문제를 해결하기 위해, Server Actions에 조건부 분기를 추가했습니다. 하지만 이번에는 `NODE_ENV`가 아닌 **명시적인 Mock 활성화 플래그**를 사용하여 개발 환경에서도 선택적으로 Mock을 끄고 킬 수 있도록 개선했습니다.



```
export function isApiMockEnabled(): boolean {
  return process.env.API_MOCK === "true";
}

export async function generateQuestion({ interviewId }) {
  const { user } = await getUserSession();

  if (isApiMockEnabled()) {
    // Mock 데이터 즉시 반환
    return {
      questionId: `mock-${Date.now()}`,
      question: "[MOCK] 예시 질문입니다.",
      createdAt: new Date().toISOString(),
      isLast: false,
    };
  }

  // 실제 API 호출
  const response = await fetch(/* ... */);
  return await response.json();
}
```



**이전 방식과의 차이점:**

*   `NODE_ENV === 'development'` 대신 `API_MOCK === 'true'` 사용
*   개발 환경에서도 실제 API와 Mock API를 자유롭게 전환 가능
*   Mock 데이터가 `mocks/` 디렉토리에 중앙 관리되어 일관성 유지

**이로써 이중 계층 전략이 완성되었습니다:**

*   **클라이언트 요청** → MSW Service Worker가 intercept하여 처리
*   **서버 요청** → `isApiMockEnabled()` 조건부 분기로 Mock 데이터 반환

## 세 번째 시도: 절대/상대 경로 이중 등록

배포 환경에 따라 API 호출이 절대 경로 또는 상대 경로로 달라질 수 있다는 점을 고려하여, MSW 핸들러를 두 가지 패턴 모두에 등록했습니다.



```
const API_URL = process.env.NEXT_PUBLIC_API_URL || "";
function absolute(path: string) {
  return `${API_URL}${path}`;
}
export const handlers = [
  // 절대 경로 (https://api.web23psi.shop/interview/tech/create)
  http.post(absolute("/interview/tech/create"), async () => {
    return HttpResponse.json({ interviewId: `mock-${Date.now()}` });
  }),

  // 상대 경로 (/interview/tech/create)
  http.post(`/interview/tech/create`, async () => {
    return HttpResponse.json({ interviewId: `mock-${Date.now()}` });
  }),
];
```



## 네 번째 시도: 환경변수 기반 제어

`.env.local` 파일에서 간단히 Mock 모드를 켜고 끌 수 있도록 구성했습니다.



```
# Server-side Mock 활성화
API_MOCK=true

# Client-side MSW 활성화 
NEXT_PUBLIC_API_MOCK=true
```




```
export default function MSWWorker() {
  useEffect(() => {
    if (process.env.NEXT_PUBLIC_API_MOCK === "true") {
      startWorker();
    }
  }, []);
  return null;
}
// app/layout.tsx
export default function RootLayout({ children }) {
  return { children };
}
```

## 다섯번째 시도: 서버사이드에서도 MSW를 사용하도록 개선

### 핵심 아이디어:
- 브라우저에서는 MSW가 fetch를 가로챔.
- Node.js(서버) 에서는 MSW Node.js 서버가 http/https 모듈을 가로챔
- 비즈니스 로직은 항상 순수한 fetch만 사용, Mock 여부는 MSW가 네트워크 레벨에서 처리

**1. MSW Node.js 서버 설정**
```
import { setupServer } from "msw/node";
import { handlers } from "./handlers";

export const server = setupServer(...handlers);
```

**2. Next.js Instrumentation Hook 활용**
```
export async function register() {
  if (process.env.NEXT_RUNTIME === "nodejs") {
    if (process.env.NEXT_PUBLIC_API_MOCK === "true") {
      const { server } = await import("./mocks/server");
      server.listen({ onUnhandledRequest: "bypass" });
    }
  }
}
```
Next.js 16부터 제공되는 `instrumentation.ts`는 서버가 시작될 때 자동으로 실행됩니다. 이를 통해 서버 런타임에서 MSW를 초기화할 수 있었습니다.

**3. 비즈니스 로직에서 조건부 분기 완전 제거**
```
// Before: 조건부 분기 포함
export async function generateQuestion({ interviewId }) {
  const { user } = await getUserSession();

  if (isApiMockEnabled()) {
    return { questionId: `mock-${Date.now()}`, ... };
  }

  const response = await fetch(`${API_URL}/interview/question`, {
    method: "POST",
    body: JSON.stringify({ interviewId }),
  });
  return await response.json();
}

// After: 순수한 fetch만 사용
export async function generateQuestion({ interviewId }) {
  const { user } = await getUserSession();

  const response = await fetch(`${API_URL}/interview/question`, {
    method: "POST",
    body: JSON.stringify({ interviewId }),
  });
  return await response.json();
}
```

모든 Server Action에서 `isApiMockEnabled()` 조건문을 제거하고, MSW가 네트워크 레벨에서 요청을 가로채도록 변경했습니다.

**4. 환경 변수 통합
```
# .evn.local
NEXT_PUBLIC_API_MOCK=true # 브라우저 + 서버 모두에서 MSW 활성화
```
하나의 환경 변수로 브라우저와 서버 양쪽의 MSW를 제어합니다.


## 🚀 결과

최종 아키텍처:
```
┌─────────────────────────────────────────────────────┐
│              NEXT_PUBLIC_API_MOCK=true              │
└─────────────────────────────────────────────────────┘
                         │
        ┌────────────────┴────────────────┐
        │                                 │
   ┌────▼─────┐                     ┌─────▼────┐
   │ Browser  │                     │  Server  │
   │          │                     │          │
   │  MSW     │                     │   MSW    │
   │ Service  │                     │  Node.js │
   │ Worker   │                     │  Server  │
   └────┬─────┘                     └─────┬────┘
        │                                  │
        │  Intercept fetch()               │  Intercept http/https
        │                                  │
   ┌────▼─────────────────────────────────▼────┐
   │         mocks/handlers.ts                 │
   │   (모든 API 엔드포인트의 Mock 응답 정의)     │
   └───────────────────────────────────────────┘
```
### 주요 개선 사항

- ✅ 개발 독립성 확보: 실제 API 서버 없이도 프론트엔드 개발이 가능해짐
- ✅ Mock 데이터 중앙 관리: 모든 Mock 데이터를 mocks/handlers.ts에서 일괄 관리
- ✅ 환경 전환의 용이성: 환경변수 한 줄로 Mock/Real API를 즉시 전환 가능
- ✅ 비즈니스 로직과 완전 분리: Mock 로직이 비즈니스 로직에 전혀 섞이지 않음
- ✅ 타입 안전성: Mock 응답도 실제 API 타입을 재사용하여 타입 불일치를 방지
- ✅ 오프라인 개발: 네트워크 없이도 전체 기능을 테스트할 수 있는 환경 구축
- ✅ 다양한 환경 대응: 절대/상대 경로 모두 지원하여 배포 환경 변화에 유연하게 대응
- ✅ 팀 협업 개선: 팀원들이 실수로 Mock 코드를 삭제하는 문제 완전 해결
- ✅ 코드 간결성: 조건부 분기 제거로 383줄 추가, 209줄 삭제

### 기술적 인사이트

Next.js App Router의 Server/Client 하이브리드 구조에서는 단일 Mocking 전략만으로는 충분하지 않다는 것을 배웠습니다. Service Worker는 브라우저 API이기 때문에 서버 사이드를 커버할 수 없습니다.

처음에는 조건부 분기로 서버 사이드를 커버하려 했지만, 이는 비즈니스 로직과 Mock 로직을 혼재시켜 유지보수를 어렵게 만들었습니다.

최종 해결책은 MSW Node.js 서버를 도입하여 네트워크 레벨에서 완전히 분리하는 것이었습니다:

- 관심사의 완전한 분리: 비즈니스 로직은 fetch만 신경 쓰고, Mock 처리는 MSW가 담당
- 단일 진실 공급원: Mock 데이터가 한 곳(mocks/handlers.ts)에만 존재
- 선언적 제어: NEXT_PUBLIC_API_MOCK=true 하나로 전체 앱의 Mock 모드 전환

또한, Next.js 16의 instrumentation.ts 기능을 활용하여 서버 시작 시점에 MSW를 초기화함으로써, 추가적인 설정 없이도 모든 서버 요청을 자동으로 가로챌 수 있게 되었습니다.

결과적으로 비즈니스 로직에서 Mock 코드를 완전히 제거하면서도, 브라우저와 서버 양쪽에서 일관되게 작동하는 완벽한 Mocking 환경을 구축할 수 있었습니다.