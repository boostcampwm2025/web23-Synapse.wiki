# ADR-000: ADR 운영 규칙 및 인덱스 (ADR Decision Record)

* Status: Accepted
* Date: 2025-12-17
* Deciders: 팀 전체
* Context: 프로젝트의 아키텍처 의사결정 기록(ADR)을 체계적으로 관리하기 위한 규칙 정의

---

## 1. ADR 운영 규칙 (Rules)

### 1.1 목적 (Purpose)
* 주요 아키텍처 결정 사항, 기술 스택 선정, 컨벤션 등 "중요한 결정"의 맥락(Context)과 결과(Decision)를 기록하여 히스토리를 관리한다.
* 나중에 합류하는 팀원이나 외부 인원이 프로젝트의 결정 이유를 이해하는 데 도움을 준다.

### 1.2 파일 구조 및 명명 규칙
* **위치:** 위키 루트 디렉토리 (또는 `/ADR` 폴더)
* **파일명 포맷:** `ADR-{번호}-{제목}.md` (예: `ADR-001-메인-서비스-메타프레임워크-선택.md`)
* **번호:** 000부터 시작하며, 순차적으로 증가시킨다. (000은 운영 규칙 및 인덱스)

### 1.3 상태(Status) 값 정의
* **Proposed:** 제안됨 (아직 논의 중)
* **Accepted:** 승인됨 (결정 완료, 실행)
* **Rejected:** 반려됨 (제안되었으나 채택되지 않음)
* **Deprecated:** 반대됨 (이전에는 유효했으나 더 이상 사용되지 않음)
* **Superseded:** 대체됨 (새로운 ADR에 의해 효력을 잃음, 예: "Superseded by ADR-005")

### 1.4 작성 및 승인 프로세스
1. 이슈 발생 또는 결정 필요 시 ADR 초안 작성 (Status: Proposed)
2. 팀 회의 또는 PR을 통해 리뷰
3. 합의가 이루어지면 Status를 `Accepted`로 변경하고 병합
4. 내용이 변경되거나 새로운 결정으로 뒤집힐 경우, 기존 문서를 수정하지 않고 **새로운 ADR**을 작성하며 기존 문서는 `Superseded` 처리

---

## 2. ADR 템플릿 (Template)

새로운 ADR 작성 시 아래 포맷을 사용하세요.

```markdown
# ADR-{번호}: {제목}

* Status: {Proposed | Accepted | Rejected | Deprecated | Superseded}
* Date: YYYY-MM-DD
* Deciders: {결정 참여자}
* Context/Scope: {결정의 배경 및 범위}
* Supersedes: {이전 ADR 번호 (해당 없으면 생략)}

---

## 1. Context (맥락)
{해결해야 할 문제, 제약 사항, 요구 사항 등을 기술}

---

## 2. Decision (결정)
{최종 결정 사항, 무엇을 하기로 했는지 명확히 기술}

---

## 3. Drivers (결정 요인)
{이 결정을 내리게 된 주된 이유, 동기}

---

## 4. Considered Options (대안)
{고려했던 다른 옵션들과 장단점 비교}

* **Option 1:** ...
* **Option 2:** ...

---

## 5. Consequences (영향)
{결정으로 인해 발생할 긍정적/부정적 효과, Trade-off}

---

## 6. Follow-ups (후속 액션)
{결정 이후 수행해야 할 구체적인 작업}
```

---

## 3. ADR 인덱스 (Catalog)

| 번호 | 제목 | 상태 | 날짜 |
| :-- | :-- | :-- | :-- |
| [[ADR-000-ADR-운영-규칙]] | ADR 운영 규칙 및 인덱스 | Accepted | 2025-12-17 |
| [[ADR-001-메인-서비스-메타프레임-워크-선택]] | 메인 서비스 메타프레임워크 선택 | Accepted | 2025-12-18 |
| [[ADR-002-repo-아키텍처-결정]] | 레포지토리 아키텍처 결정 | Accepted | 2025-12-19 |
| [[ADR-003-Vercel-Timeout-대응-및-API-처리-구조]] | Vercel Timeout 대응 및 API 처리 구조 | Accepted | 2026-01-11 |
| [[ADR-004-CLOVA-Speech-STT-도입]] | CLOVA Speech 모델의 STT 도입 | Accepted | 2026-01-12 |
| [[ADR-005-백엔드-커스텀-로거-도입]] | 백엔드 커스텀 로거 도입 | Accepted | 2026-01-13 |
| [[ADR-006-질문-생성-프롬프트-및-검증]] | 질문 생성 프롬프트 및 검증 전략 | Accepted | 2026-01-13 |
| [[ADR-007-라이브-코딩-기술면접-기능-설계]] | 라이브 코딩 기술면접 기능 설계 | Rejected | 2026-01-20 |
| [[ADR-008-CI-E2E-테스트-전략-수립]] | CI E2E 테스트 전략 수립 | Accepted | 2026-01-26 |
| [[ADR-009-Google-OAuth-로그인-시나리오-및-보안-설계]] | Google OAuth 로그인 시나리오 및 보안 설계 | Accepted | 2026-01-27 |
| [[ADR-010-AI-인터뷰-종료-조건-및-흐름-제어]] | AI 인터뷰 종료 조건 및 흐름 제어 | Accepted | 2026-01-27 |
