# 2026-01-19 회의록

## 1. 요약 (Summary)
- FE: 시뮬레이션 생성/종료 페이지 UI 및 API 연동 계획, 에러 핸들링.
- BE: 더미 데이터 세팅, 평가 프롬프트/API, CI/CD 구축.
- Clova API 과도 요청 대비 전략 논의.

## 2. 주요 논의 사항 (Discussion)
- **Clova API Rate Limit**:
    - 테스트 키 사용량 한계 시, 키 3개까지 활용 고려.
- **CI/CD 전략**:
    - Vercel 빌드만으로는 PR 단계 검증이 어려움.
    - GitHub Actions에서 CI(Lint/Build) 수행 후 PR 검증.
    - CD는 특정 브랜치(develop 등) 트리거로 Vercel 배포.
- **에러 핸들링**:
    - Nest 서버 다운 시 프롬프트에서 `Application Error` 또는 `500` 발생 확인.
    - 대화 기록 로딩 실패 시 UI 처리 방안 논의.

## 3. 결정 사항 (Decisions)
- **CI/CD**: GitHub Actions(CI) + Vercel(CD) 방식으로 분리 운영.
- **개발 서버**: CI/CD용 개발 서버와 배포 서버를 나누어 구축.

## 4. 액션 아이템 (Action Items)
- **FE**:
    - 지난주 코드 정리.
    - 시뮬레이션 생성/시작/종료 페이지 구현.
    - 서버 다운 시 예외 처리 UI 추가.
- **BE**:
    - CI/CD 구축 (Dev/Prod 분리).
    - 면접 진행 시간 조회 API, 파일 Validation 및 로깅 추가.
    - 라이브 코딩 리서치.
