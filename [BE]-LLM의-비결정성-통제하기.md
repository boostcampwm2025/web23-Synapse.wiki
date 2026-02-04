# [BE] LLM의 비결정성 통제하기: 'Overwrite Engine' 패턴을 통한 면접 흐름 제어

## 1. 문제 정의 (Problem Definition)

AI 면접 시뮬레이션의 '면접관' 역할을 수행하는 LLM(Large Language Model)은 자연스러운 대화를 생성하지만, 상용 서비스로 제공하기에는 **비결정론적(Non-deterministic)**인 특성으로 인해 다음과 같은 치명적인 결함을 보였습니다.

1. **세션 종료 제어 불능 (Infinite Loop):** 프롬프트에 "5번째 질문 후 종료하라"는 지침을 명시했음에도, 대화 흐름에 따라 6회, 7회 이상 질문을 계속 던져 면접이 끝나지 않는 현상.
2. **질문 중복 및 품질 저하:** 사용자의 답변이 짧거나 모호할 경우, AI가 심화 질문을 생성하지 못하고 이전에 했던 질문과 유사한 질문을 다시 던져 면접의 긴장감을 떨어뜨림.
3. **응답 구조의 비정형성:** JSON 포맷 응답을 지시했으나, 모델이 서두에 "네, 알겠습니다."와 같은 서술형 문장을 포함하여 백엔드 `JSON.parse` 단계에서 런타임 에러 발생.

## 2. AS-IS vs TO-BE 분석

| 구분 | AS-IS (기존 문제점) | TO-BE (해결 전략) |
| :--- | :--- | :--- |
| **턴 제어 권한** | **LLM에 위임**<br>(프롬프트로 종료 지시) | **Backend 서버가 장악**<br>(카운터 기반 강제 종료) |
| **응답 포맷** | 불안정한 텍스트/JSON 혼용 | **Regex 추출기**를 통한<br>Strict JSON 보장 |
| **에러 대응** | 런타임 에러 또는 무한 루프 | 1회 재시도(Retry) 후<br>**Fallback 질문** 제공 |
| **사용자 경험** | 면접이 안 끝나거나 같은 질문 반복 | **정확한 타이밍에 종료** 및<br>다양한 질문 보장 |

## 3. 원인 분석 (Root Cause Analysis)

* **어텐션 분산 (Attention Drift):** 대화 맥락이 길어질수록 LLM은 초기 '시스템 프롬프트'에 담긴 제약 조건(턴 제한 등)보다 최근에 주고받은 '사용자 메시지'에 더 높은 가중치를 두어 규칙을 무시하게 됩니다.
* **변압기 모델의 확률적 특성:** LLM은 로직을 연산하는 것이 아니라 확률적으로 가장 적절한 다음 토큰을 생성하는 것이므로, 엄격한 비즈니스 로직(예: 턴 카운팅)을 100% 보장할 수 없습니다.
* **프롬프트 누적 부하:** 모든 대화 이력을 프롬프트에 담을 경우, 정보량이 많아져 AI가 핵심 주제를 놓치고 지엽적인 대화에 매몰되는 현상이 발생합니다.

## 4. 시도 및 대안 (Attempts & Alternatives)

* **대안 1: 강력한 Few-shot 프롬프팅 적용**
* *결과:* 종료 사례를 학습시켜 오류율을 낮췄으나, 토큰 소모량이 증가하고 여전히 '환각(Hallucination)' 현상이 발생하여 완전한 해결책이 되지 못했습니다.


* **대안 2: 외부 LLM 에이전트 기반 검증 (Validator Agent)**
* *Trade-off:* 응답 생성 후 다른 모델이 종료 여부를 판단하게 설계했으나, **비용이 2배**로 들고 유저가 다음 질문을 받기까지의 **지연 시간(Latency)이 3~4초 이상** 길어져 실시간성이 훼손되었습니다.



## 5. 최종 해결 (Final Solution)

### 5.1. 정책 집행을 위한 'Overwrite Engine' 구축

AI의 응답을 그대로 믿지 않고, 서버가 비즈니스 정책에 따라 응답을 최종 결정(Overwrite)하는 구조를 설계했습니다.

* **결정론적 턴 관리:** `packages/backend/src/interview/interview.constants.ts`에 `MAX_INTERVIEW_TURNS = 5`를 정의하고, 서비스 레이어에서 현재 턴수를 추적합니다.
* **isLast 플래그 강제 주입:** AI가 질문을 생성했더라도 서버 내 카운터가 임계치에 도달하면, 응답 객체의 `isLast` 속성을 무조건 `true`로 설정하여 전송합니다. 클라이언트는 이 신호를 바탕으로 인터뷰를 우아하게 종료(Graceful Shutdown)합니다.

### 5.2. Bounded Retry 및 중복 질문 감지 로직

면접의 질을 유지하기 위해 '질문 재검증' 레이어를 도입했습니다.

* **유사도 검사:** 생성된 질문이 이전 질문 리스트와 임계치 이상의 유사도를 보일 경우, 이를 실패로 간주합니다.
* **Bounded Retry (1회 제한):** 실패 시 딱 **1회만** LLM에 재요청을 보냅니다.
* *Engineering Trade-off:* 무한 재시도는 품질을 높일 수 있지만 API 비용과 Latency 폭증을 유발합니다. 따라서 **'1회 재시도 후에도 실패 시, 미리 준비된 주제별 Fallback 질문 세트에서 추출'**하는 정책을 채택하여 안정성과 비용의 균형을 맞췄습니다.



### 5.3. 정규표현식 기반의 외과적 데이터 추출 (`interview-ai.service.ts`)

`JSON.parse` 에러를 방지하기 위해 정형 데이터만 골라내는 전처리기를 구현했습니다.

```typescript
// interview-ai.service.ts 내 실제 적용된 로직 개념
private extractJson(rawResponse: string) {
  const jsonRegex = /\{[\s\S]*\}/; // 중괄호 사이의 모든 내용을 추출
  const match = rawResponse.match(jsonRegex);
  return match ? JSON.parse(match[0]) : null;
}

```

모델이 사족을 붙이더라도 유효한 페이로드만 정확히 추출함으로써 시스템의 결함 허용(Fault Tolerance) 능력을 극대화했습니다.

## 6. 생각해볼 점 (Lessons Learned)

* **AI는 도구일 뿐, 주도권은 시스템에 있다:** 핵심 비즈니스 로직(종료, 턴 제한)을 비결정적인 AI 모델에 맡기는 것은 설계상 결함입니다. 시스템 가드레일이 모델의 자유도를 제한할 때 비로소 상용 수준의 신뢰도가 확보됩니다.
* **사용자 경험(UX)과 비용의 트레이드오프:** 완벽한 AI 응답을 위해 무한히 대기하게 만드는 것보다, 정해진 횟수(1회) 내에 해결되지 않으면 안정적인 Fallback(준비된 질문)으로 전환하는 것이 더 성숙한 엔지니어링 의사결정입니다.

---

## 📚 참고 자료 (References)

### 1. 관련 소스 코드

* `packages/backend/src/interview/interview-ai.service.ts`: LLM 응답 추출 및 재시도 로직 담당.
* `packages/backend/src/interview/interview.constants.ts`: `MAX_INTERVIEW_TURNS` 등 정책 임계치 관리.
* `packages/backend/src/interview/interview.service.ts`: 전체 면접 흐름 및 턴 상태 관리.

### 2. 기술적 개념

* **Hallucination in LLMs:** 모델이 사실이 아니거나 지침에 어긋나는 내용을 확신을 가지고 생성하는 현상.
* **Graceful Shutdown (UX):** 비정상적인 종료가 아닌, 시스템 신호에 따라 사용자가 자연스럽게 결과 화면으로 이동하게 하는 설계 기법.
