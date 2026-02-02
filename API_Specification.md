# API 명세서

## 목차
- [인증 (Auth)](#인증-auth)
- [기술 면접 (Tech Interview)](#기술-면접-tech-interview)
- [면접 서류 (Documents)](#면접-서류-documents)
- [면접 공통 (Interview Common)](#면접-공통-interview-common)
- [유저 (User)](#유저-user)

---

## 인증 (Auth)

### 구글 로그인 진행
구글 로그인을 진행하고 액세스 토큰과 리프레시 토큰을 발급받습니다.

- **URL**: `/auth/signup/oauth`
- **Method**: `GET`
- **Query Parameters**:
  - `code`: string (구글 인증 코드)
- **Response**:
  ```json
  {
    "accessToken": "string",
    "refreshToken": "string"
  }
  ```

### 구글 로그인 폼 주소 조회
구글 로그인을 위한 리다이렉트 URL을 조회합니다.

- **URL**: `/auth/login/url/google`
- **Method**: `GET`
- **Response**:
  ```json
  {
    "url": "string"
  }
  ```

---

## 기술 면접 (Tech Interview)

### 기술 면접 상세 정보 조회 (미구현)
- **URL**: `/interview/:interviewId`
- **Method**: `GET`
- **Description**: 파편화된 API들을 조합해서 사용할지 고민 중.
- **Request Parameters**:
  - `interviewId`: string
- **Response**:
  ```json
  {
    "interviewId": "string",
    "interviewType": "tech" | "coding",
    "interviewTitle": "string"
  }
  ```

### 새로운 기술 면접 생성
새로운 기술 면접을 생성하고 첫 번째 질문을 반환받습니다.

- **URL**: `/interview/tech/create`
- **Method**: `POST`
- **Request Body**:
  ```json
  {
    "simulationTitle": "string",
    "documentIds": ["string", "string"]
  }
  ```
- **Response**:
  ```json
  {
    "interviewId": "string",
    "questionId": "string",
    "question": "string",
    "createdAt": "date"
  }
  ```

### 새로운 기술 면접 질문 생성
면접 진행 중에 새로운 꼬리 질문을 생성합니다. 마지막 질문 여부는 `isLast`로 확인합니다.

- **URL**: `/interview/tech/question`
- **Method**: `POST`
- **Request Body**:
  ```json
  {
    "interviewId": "string"
  }
  ```
- **Response**:
  ```json
  {
    "questionId": "string",
    "question": "string",
    "createdAt": "date",
    "isLast": "boolean"
  }
  ```

### 면접 삭제하기
- **URL**: `/interview/:interviewId`
- **Method**: `DELETE`
- **Response Status**: `204 No Content`

---

## 면접 서류 (Documents)

### 면접 서류 목록 조회
자기소개서 또는 포트폴리오 목록을 조회합니다.

- **URL**: `/document`
- **Method**: `GET`
- **Query Parameters**:
  - `page`: number (default: 1)
  - `take`: number (default: 6)
  - `type`: "COVER" | "PORTFOLIO"
  - `sort`: "DESC" | "ASC"
- **Response**:
  ```json
  {
    "documents": [
      {
        "documentId": "string",
        "title": "string",
        "type": "PORTFOLIO" | "COVER",
        "createdAt": "date",
        "modifiedAt": "date"
      }
    ],
    "totalPage": 2
  }
  ```

### 서류 다중 삭제
여러 개의 문서를 한 번에 삭제합니다.

- **URL**: `/document/bulk-delete`
- **Method**: `DELETE`
- **Request Body**:
  ```json
  {
    "documentIds": ["1", "2"]
  }
  ```
- **Response**:
  ```json
  {
    "success": true,
    "requestedCount": 2,
    "deletedCount": 2,
    "failedDocuments": []
  }
  ```

### 포트폴리오 생성 (텍스트)
- **URL**: `/document/portfolio/create`
- **Method**: `POST`
- **Request Body**:
  ```json
  {
    "title": "string",
    "content": "string"
  }
  ```
- **Response**:
  ```json
  {
    "documentId": "string",
    "portfolioId": "string",
    "type": "string",
    "title": "string",
    "content": "string",
    "createdAt": "date"
  }
  ```

### 포트폴리오 상세 조회
- **URL**: `/document/{documentId}/portfolio`
- **Method**: `GET`
- **Response**:
  ```json
  {
    "documentId": "string",
    "portfolioId": "string",
    "type": "string",
    "title": "string",
    "content": "string",
    "createdAt": "date",
    "modifiedAt": "date"
  }
  ```

### 포트폴리오 수정
- **URL**: `/document/{documentId}/portfolio`
- **Method**: `PATCH`
- **Request Body**:
  ```json
  {
    "title": "string (optional)",
    "content": "string (optional)"
  }
  ```
- **Response**:
  ```json
  {
    "documentId": "string",
    "portfolioId": "string",
    "type": "string",
    "title": "string",
    "content": "string",
    "createdAt": "date",
    "modifiedAt": "date"
  }
  ```

### 포트폴리오 삭제
- **URL**: `/document/{documentId}/portfolio`
- **Method**: `DELETE`
- **Response Status**: `204 No Content`

### 자기소개서 생성
- **URL**: `/document/cover-letter/create`
- **Method**: `POST`
- **Request Body**:
  ```json
  {
    "title": "string",
    "content": [
      {
        "question": "string",
        "answer": "string"
      }
    ]
  }
  ```
- **Response**:
  ```json
  {
    "documentId": "string",
    "coverletterId": "string",
    "type": "string",
    "title": "string",
    "content": [
      {
        "question": "string",
        "answer": "string"
      }
    ],
    "createdAt": "date"
  }
  ```

### 자기소개서 상세 조회
- **URL**: `/document/{documentId}/cover-letter`
- **Method**: `GET`
- **Response**:
  ```json
  {
    "documentId": "string",
    "coverletterId": "string",
    "type": "string",
    "title": "string",
    "content": "string", // Note: Original request says string, create says array. Assuming structure matches create but checking inconsistency.
    "createdAt": "string",
    "modifiedAt": "date"
  }
  ```

### 자기소개서 수정
- **URL**: `/document/{documentId}/cover-letter`
- **Method**: `PUT`
- **Request Body**:
  ```json
  {
    "title": "string (optional)",
    "content": [
      {
        "question": "string",
        "answer": "string"
      }
    ]
  }
  ```
- **Response**:
  ```json
  {
    "documentId": "string",
    "coverletterId": "string",
    "type": "string",
    "title": "string",
    "content": [
      {
        "question": "string",
        "answer": "string"
      }
    ],
    "createdAt": "date",
    "modifiedAt": "date"
  }
  ```

### 자기소개서 삭제
- **URL**: `/document/{documentId}/cover-letter`
- **Method**: `DELETE`
- **Response Status**: `204 No Content`

---

## 면접 공통 (Interview Common)

### 면접 리스트 조회 (대시보드)
- **URL**: `/interview`
- **Method**: `GET`
- **Query Parameters**:
  - `page`: number (default: 1)
  - `take`: number (default: 6)
  - `type`: "COVER" | "PORTFOLIO"
  - `sort`: "DESC" | "ASC"
- **Response**:
  ```json
  {
    "interviews": [
      {
        "interviewId": "string",
        "title": "string",
        "type": "TECH" | "CODE",
        "createdAt": "date",
        "score": "string | null"
      }
    ],
    "totalPage": 2
  }
  ```

### 면접 피드백 조회
- **URL**: `/interview/:interviewId/feedback`
- **Method**: `GET`
- **Response**:
  ```json
  {
    "score": "string",
    "feedback": "string"
  }
  ```

### 면접 피드백 생성
- **URL**: `/interview/feedback`
- **Method**: `POST`
- **Response**:
  ```json
  {
    "score": "string",
    "feedback": "string"
  }
  ```

### 면접 종료
면접 진행 시간을 계산해서 등록합니다 (`now() - createdAt()`).

- **URL**: `/interview/stop`
- **Method**: `POST`
- **Request Body**:
  ```json
  {
    "interviewId": "string"
  }
  ```

### 면접 진행 시간 조회
- **URL**: `/interview/:interviewId/time`
- **Method**: `GET`
- **Response**:
  ```json
  {
    "createdAt": "Date",
    "duringTime": "number"
  }
  ```

### 면접 질의응답 내역 조회
- **URL**: `/interview/:interviewId/chat/history`
- **Method**: `GET`
- **Response**:
  ```json
  {
    "history": [
      {
        "question": "string",
        "questionCreatedAt": "date",
        "answer": "string",
        "answerCreatedAt": "date",
        "code": "string"
      }
    ]
  }
  ```

### 면접관 질문에 채팅으로 답변
- **URL**: `/interview/answer/chat`
- **Method**: `POST`
- **Request Body**:
  ```json
  {
    "interviewId": "string",
    "answer": "string"
  }
  ```
- **Response**:
  ```json
  {
    "answer": "string"
  }
  ```

### 면접관 질문에 음성으로 답변
- **URL**: `/interview/answer/voice`
- **Method**: `POST`
- **Request Body**:
  - `interviewId`: string
  - `file`: media (음성 녹음 파일)
- **Response**:
  ```json
  {
    "answer": "string"
  }
  ```

---

## 유저 (User)

### 사용자 정보 조회
- **URL**: `/user/me`
- **Method**: `GET`
- **Response**:
  ```json
  {
    "userId": "string",
    "email": "string",
    "profileUrl": "string"
  }
  ```
