# 2026-01-14 회의록

## 1. 요약 (Summary)
- API 명세서 Notion 작성 공유.
- 면접 질문 수신 방식(Polling vs Long Timeout) 및 TTS 도입 비용 논의.
- CI 과정의 Lint 검사 정책 토론.

## 2. 주요 논의 사항 (Discussion)
- **질문 수신 방식**:
    - Short Polling vs Long Polling(Timeout 고려).
    - Vercel Response Timeout을 고려해 60초로 늘리고, 일반 HTTP Response 방식 사용(React Query 등 활용)으로 잠정 합의.
    - 추후 Text/Event-Stream (SSE) 고려 가능.
- **LLM/TTS**:
    - 질문 생성 LLM Timeout: 5초 → 10초로 연장.
    - TTS 비용: CLOVA(유료), Google(무료 모델은 품질 낮음) → 도입 신중 검토.
- **CI/CD**:
    - CI에서 Lint 검사 실패 시 머지 차단 vs 로컬 Pre-commit 훅 사용. (시간 절약 관점)

## 3. 결정 사항 (Decisions)
- **통신 방식**: 초기 구현은 일반 HTTP Response (Timeout 60s) 방식으로 진행.
- **API Spec**: Notion에 정리된 명세를 기준으로 개발 진행.

## 4. 액션 아이템 (Action Items)
- **FE**:
    - 기술 면접 시뮬레이션 기능 구현 및 적용.
- **BE**:
    - [1순위] 기술면접 질문 생성 API (마지막 질문 기능 + 포트폴리오 텍스트 처리).
    - [2순위] 더미데이터 삽입 자동화.
    - 음성/채팅 답변 API 구현.
