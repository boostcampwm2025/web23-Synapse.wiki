사용자가 면접을 진행하기 위해 사용되는 포트폴리오를 등록하기 위해, text로 직접 입력을 해야하는 불편함을 해소해보고자 해당 작업을 진행하게 되었습니다.

##  요약

*   CLOVA API는 텍스트 입력만 지원하여 PDF를 직접 전달할 수 없음 → 사용자가 수동으로 복붙하기엔 비현실적
*   서버 처리 시 OCR 비용 폭증 + Vercel 4.5MB 페이로드 제한 → 클라이언트 사이드 처리 결정
*   PDF.js(텍스트 레이어) + Tesseract.js(OCR) 하이브리드 전략으로 모든 형태의 PDF 처리
*   유효 텍스트 품질 필터링으로 노이즈 제거, Lazy Loading으로 초기 로딩 속도 최적화

## 🚩 문제 상황: 왜 굳이 '직접' 만들었나?

우리 서비스의 핵심은 지원자 서류 기반 맞춤형 면접 질문 생성입니다.

Gemini나 GPT 같은 모델은 파일 API를 자체 지원하지만, 우리가 메인 모델로 채택한 CLOVA API는 오직 텍스트 입력만 가능합니다.

사용자에게 수십 페이지 포트폴리오를 직접 복사해서 붙여넣으라고 할 수는 없었기에, 자체 PDF 텍스트 추출 기능을 넣기로 했습니다.

### 직면한 문제들

*   **API 제약:** CLOVA API는 파일 업로드를 지원하지 않고 텍스트만 입력 가능
*   **사용자 부담:** 수십 페이지 포트폴리오를 수동으로 복사-붙여넣기 요구는 비현실적
*   **PDF 다양성:** 텍스트 레이어가 있는 PDF와 이미지로만 구성된 스캔 PDF가 혼재
*   **처리 위치 결정:** 서버에서 처리할지, 클라이언트에서 처리할지 선택 필요

## 💭 고민: 왜 '브라우저'에서 처리하는가?

### 서버 사이드 처리를 고려했으나...

처음에는 Python 서버 기반 처리를 생각했습니다. 하지만 두 가지 문제가 예상되었습니다.

**첫째, 비용과 확장성 문제:**

*   OCR 작업은 CPU 부하가 매우 큼
*   사용자가 늘어날수록 서버 인프라 비용이 기하급수적으로 증가
*   특히 동시 업로드가 발생하면 서버 처리 능력 한계 도달

**둘째, 환경적 제약:**

*   Vercel 배포 환경에서는 4.5MB 이상의 페이로드를 서버로 보낼 수 없음
*   고화질 포트폴리오 PDF는 이 제한을 가볍게 초과

### 클라이언트 사이드 처리 결정

결국 이 모든 문제를 해결하는, 사용자의 브라우저에서 처리하는 방식으로 진행하게 되었습니다.

**장점:**

*   서버 비용 없음
*   Vercel 4.5MB 페이로드 제한 우회 (파일이 서버로 전송되지 않음)

**단점:**

*   사용자 디바이스 성능에 의존
*   대용량 라이브러리 로딩 시간

## ✨ 해결 과정

## 1단계: 텍스트 레이어 추출 - PDF.js 도입

먼저 `pdfjs-dist` 라이브러리를 사용해 PDF의 텍스트 레이어를 추출하는 방식으로 시작했습니다.

```
const pdf = await pdfjsLib.getDocument(file).promise;

for (let pageNum = 1; pageNum <= pdf.numPages; pageNum++) {
  const page = await pdf.getPage(pageNum);
  const textContent = await page.getTextContent();
  const pageText = textContent.items.map((item) => item.str).join(" ");

  extractedText += pageText + "\n";
}
```



하지만 문제가 발생했습니다.

*   디자인 위주의 포트폴리오는 대부분 이미지로 구성되어 텍스트 레이어가 없음
*   스캔한 PDF는 완전히 빈 값을 반환
*   일부 PDF는 텍스트 레이어가 있어도 깨진 문자만 추출됨

텍스트 레이어만으로는 실제 사용자의 다양한 PDF를 처리할 수 없었습니다.

## 2단계: OCR 결합 - Tesseract.js 추가

이미지형 PDF를 처리하기 위해 OCR 라이브러리인 `tesseract.js`를 추가했습니다.


```
const page = await pdf.getPage(pageNum);
const canvas = document.createElement("canvas");
const context = canvas.getContext("2d")!;
const viewport = page.getViewport({ scale: 2.0 });

canvas.width = viewport.width;
canvas.height = viewport.height;

await page.render({ canvasContext: context, viewport }).promise;

const {
  data: { text: ocrText },
} = await Tesseract.recognize(canvas.toDataURL(), "kor+eng", {
  logger: (info) => {
    if (info.status === "recognizing text") {
      onProgress(pageNum, info.progress);
    }
  },
});

extractedText += ocrText + "\n";
```




새로운 문제가 발생했습니다.

*   이미지의 선, 로고, 아이콘을 특수문자로 잘못 인식하여 데이터 노이즈 발생
*   예: "●■◆※★▣▨▶◀↑↓→←◎○●" 같은 무의미한 기호들이 대량 추출됨

이런 노이즈가 LLM에 전달되면 답변 품질이 저하됨은 물론, 무의미한 토큰 소모가 이루어짐.


<img width="676" height="359" alt="image" src="https://github.com/user-attachments/assets/d90c365f-d25d-42fd-a3fe-ca97b22ff6fe" />




OCR은 이미지를 읽을 수 있지만, 무엇이 의미 있는 텍스트인지 구분하지 못했습니다.

## 3단계: 데이터 정제 - 유효 텍스트 품질 필터링

의미 없는 데이터를 필터링 하기 위해 텍스트 품질 필터링 로직을 구현했습니다.


```
function calculateTextQuality(text: string): number {
  if (!text || text.length < 30) return 0;

  // 한글, 영문, 숫자의 비율 계산
  const korean = (text.match(/[가-힣]/g) || []).length;
  const english = (text.match(/[a-zA-Z]/g) || []).length;
  const numbers = (text.match(/[0-9]/g) || []).length;
  const validChars = korean + english + numbers;

  // 전체 텍스트 중 유효 문자 비율 반환 (0.0 ~ 1.0)
  return validChars / text.length;
}
```




하이브리드 전략 완성

```
// 1단계: 텍스트 레이어 우선 추출
let pageText = textContent.items.map((item: any) => item.str).join(" ");

// 2단계: 품질 검증
const quality = calculateTextQuality(pageText);

// 3단계: 품질이 낮으면 OCR 실행
if (pageText.length < 30 || quality < 0.3) {
  // Canvas에 PDF 페이지 렌더링
  const canvas = document.createElement("canvas");
  const context = canvas.getContext("2d")!;
  const viewport = page.getViewport({ scale: 2.0 });

  canvas.width = viewport.width;
  canvas.height = viewport.height;

  await page.render({ canvasContext: context, viewport }).promise;

  // OCR 실행
  const {
    data: { text: ocrText },
  } = await Tesseract.recognize(canvas.toDataURL(), "kor+eng");

  // OCR 결과도 품질 검증
  const ocrQuality = calculateTextQuality(ocrText);
  if (ocrQuality >= 0.3) {
    pageText = ocrText;
    ocrPagesCount++;
  } else {
    // 품질이 낮으면 해당 페이지 건너뛰기
    pageText = "";
  }
}

extractedText += pageText + "\n";
```

## 4단계: 문장 단위 정제 및 검증 시스템

기존에는 페이지 전체 품질이 낮으면 통째로 제외했지만, 이번에는 **문장 단위로 품질을 검토**해서 최대한의 텍스트 변환이 되도록 개선했습니다.

**1. 문장 단위 필터링**

페이지 전체를 버린다는 건 곧 사용자가 PDF의 데이터를 Text로 옮기는 수작업을 진행해야 한다는것과 같습니다. 따라서 문장 단위의 필터링으로 개선하여, 더 많은 문장들이 Text로 변환될 수 있게 개선해보았습니다.
```
function filterLowQualitySentences(text: string): string {
  const sentences = splitIntoSentences(text); // 문장 단위 split

  const filteredSentences = sentences.filter((sentence) => {
    const quality = calculateTextQuality(sentence);
    return quality >= MIN_QUALITY_THRESHOLD;
  });

  return filteredSentences.join(" ");
}
```

**2. OCR 사용 페이지 검증 로직, 시각적 피드백 강화 (UX 개선)**

사용자가 "어느 부분이 OCR로 읽혔는지" 모르면 오탈자를 검수하기가 힘든 문제가 있었습니다. 따라서 이를 해결하기 위해 OCR이 사용된 페이지를 화면에 표시하도록 했고, 사용자가 검증을 놓치지 않고 쉽게 진행할 수 있는 기능들을 추가했씁니다.

<img width="1417" height="739" alt="image" src="https://github.com/user-attachments/assets/225af746-bebf-4246-86ac-585637cff16f" />

- **출처 마킹**: OCR로 추출된 텍스트 상단에 [📄 페이지 n - OCR 추출] 라는 마커를 삽입하여, 어느 페이지에서 추출된 텍스트인지 확인이 쉽게 하였습니다.
- **페이지 네비게이션**: 상단 알림창에 OCR 페이지 버튼을 배치, 클릭 시 해당 텍스트 위치로 즉시 포커스 이동 하도록 구현하여 검수 편의성을 높였습니다.
- **검수 확인 시스템**: 각 페이지별로 '검수 완료' 상태를 확인하여, 모든 페이지가 검수 되어야만 서버로 전송 가능하게 하여 사용자의 검수 누락을 방지하고자 했습니다.



**핵심 개선 사항:**

*   텍스트 레이어 우선 추출 → 빠른 처리
*   품질 일정 수준 미만이면 OCR 실행 → 이미지 PDF 처리
*   OCR 결과도 품질 검증 → 노이즈 페이지 제외
*   페이지별 독립 판단 → 혼합형 PDF 대응

## 🎯 성능 최적화: 사용자 경험(UX) 고려

**문제:** OCR 라이브러리의 무게

`tesseract.js`는 다국어 지원을 위해 약 20MB 이상의 언어 데이터를 로드합니다. 이를 초기 로딩 시 무조건 불러오면 서비스 전체의 로딩 속도가 느려집니다.

**해결:** Lazy Loading 적용

PDF 업로드 기능을 실제로 사용하는 시점에만 라이브러리를 동적으로 로드하도록 설계했습니다.

```
// Lazy Loading으로 필요할 때만 Tesseract 로드
let Tesseract = null;

async function loadTesseract() {
  if (!Tesseract) {
    Tesseract = await import("tesseract.js");
  }
  return Tesseract;
}

// PDF 업로드 버튼 클릭 시
async function handlePdfUpload(file: File) {
  setIsExtracting(true);

  // 이 시점에 Tesseract 로드
  const tesseract = await loadTesseract();

  // ... 텍스트 추출 로직
}
```



**최적화 효과:**

*   일반 사용자: OCR 라이브러리 로드 안 함 → 빠른 초기 로딩
*   PDF 업로드 사용자: 필요한 시점에만 로드 → 이탈률 방어
*   전체 서비스 성능: 불필요한 리소스 로딩 제거

## 🚀 결과

완성된 클라이언트 사이드 PDF 추출 기능

- 하이브리드 추출: PDF.js(텍스트 레이어)를 우선하되, 품질이 낮으면 Tesseract.js(OCR)를 선택적으로 실행함.
- 문장 단위 정밀 정제: 페이지 전체를 버리는 대신 문장 단위로 품질을 평가하여 유효 데이터 확보를 극대화함.
- 검수 UI: OCR 추출 구간에 마커를 삽입하고, 클릭 시 해당 위치로 이동하는 내비게이션과 검수 시스템을 구축함.
- 성능 및 비용 최적화: Lazy Loading으로 초기 부하를 줄이고, 클라이언트 사이드 처리로 서버 비용과 페이로드 제한을 해결함.

## 기술적 인사이트

이 트러블 슈팅을 통해 "제약을 창의적으로 우회하는 것"의 중요성을 배웠습니다.

CLOVA API의 텍스트 입력 제약이라는 문제에 직면했을 때, "사용자에게 수동 입력을 요구하자"같은 단순한 선택 대신, 브라우저의 계산 능력을 활용하는 방안을 생각했습니다.

서버 사이드 처리의 비용 문제와 Vercel의 페이로드 제한이라는 두 가지 장벽도, 클라이언트 사이드 처리라는 관점 전환으로 동시에 해결할 수 있었습니다.

또한 "실용성"을 추구한 것도 중요한 교훈이었습니다. OCR은 완벽할 수 없지만, 문장 단위 필터링과 검수 UI를 통해 "충분히 신뢰할 수 있는" 데이터를 확보할 수 있었습니다.

마지막으로 품질을 수치화한 것이 핵심이었습니다. calculateTextQuality() 함수로 데이터 유효성을 판단하고 이를 검수 시스템과 연결함으로써, 불필요한 토큰 소모를 막고 AI 면접관의 질문 품질을 보장할 수 있었습니다.