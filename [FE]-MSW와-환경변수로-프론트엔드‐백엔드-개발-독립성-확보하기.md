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



## 🚀 결과

### 완성된 이중 계층 Mock 전략

1.  **클라이언트 사이드**: MSW Service Worker가 브라우저 레벨에서 네트워크 요청을 intercept
2.  **서버 사이드**: `isApiMockEnabled()` 함수로 조건부 분기하여 Mock 데이터를 반환

### 주요 개선 사항

*   **개발 독립성 확보**: 실제 API 서버 없이도 프론트엔드 개발이 가능해짐
*   **Mock 데이터 중앙 관리**: 흩어져 있던 Mock 데이터를 `mocks/` 디렉토리에서 일괄 관리
*   **환경 전환의 용이성**: 환경변수 한 줄로 Mock/Real API를 즉시 전환 가능
*   **비즈니스 로직과 분리**: Mock 로직이 비즈니스 로직에 섞이지 않아 코드가 깔끔해짐
*   **타입 안전성**: Mock 응답도 실제 API 타입을 재사용하여 타입 불일치를 방지
*   **오프라인 개발**: 네트워크 없이도 전체 기능을 테스트할 수 있는 환경 구축
*   **다양한 환경 대응**: 절대/상대 경로 모두 지원하여 배포 환경 변화에 유연하게 대응
*   **팀 협업 개선**: 팀원들이 실수로 Mock 코드를 삭제하는 문제 해결

### 기술적 인사이트

Next.js App Router의 Server/Client 하이브리드 구조에서는 **단일 Mocking 전략만으로는 충분하지 않다**는 것을 배웠습니다. Service Worker는 브라우저 API이기 때문에 서버 사이드를 커버할 수 없고, 조건부 분기만으로는 클라이언트 fetch 요청을 처리하기 어렵습니다.

결국 **두 가지 전략을 병행**하는 것이 Next.js 환경에서 완벽한 Mocking을 구현하는 최선의 방법이었습니다.

또한, `NODE_ENV`에 의존하는 대신 **명시적인 Mock 플래그**를 도입함으로써 개발 환경에서도 유연하게 Mock/Real API를 전환할 수 있게 되었고, Mock 데이터를 중앙에서 관리하여 팀 협업 시 발생하던 문제들을 해결할 수 있었습니다.