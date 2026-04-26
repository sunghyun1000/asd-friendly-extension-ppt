# ASD-Friendly Extension 발표 슬라이드

## 바로 열기 / PDF 저장

### 슬라이드 열기

1. 프로젝트 폴더에서 `index.html` 파일을 찾습니다.
2. `index.html`을 크롬, 엣지, 사파리 같은 브라우저로 그대로 엽니다.
   - 별도 서버 실행이 필요 없습니다.
   - 파일을 더블클릭하거나, 브라우저 창에 드래그해서 열면 됩니다.
3. 슬라이드는 전체 화면에 맞게 자동 확대/축소됩니다.

### 발표 조작

- 다음 슬라이드: `→`, `PageDown`, `Space`
- 이전 슬라이드: `←`, `PageUp`
- 첫 슬라이드: `Home` 또는 `R`
- 마지막 슬라이드: `End`
- 숫자 키: 해당 번호의 슬라이드로 이동

### PDF로 저장

1. 브라우저에서 `index.html`을 엽니다.
2. `Ctrl + P`를 누릅니다. macOS는 `Cmd + P`를 사용합니다.
3. 대상 프린터를 `PDF로 저장` 또는 `Save as PDF`로 선택합니다.
4. 옵션에서 `배경 그래픽` 또는 `Background graphics`를 켭니다.
5. 여백은 `없음` 또는 `기본값`으로 설정합니다.
6. 저장을 누르면 슬라이드가 한 장씩 PDF 페이지로 저장됩니다.

## 프로젝트 개요

이 프로젝트는 HTML/CSS/JavaScript 기반 발표 슬라이드입니다. AI를 사용해 슬라이드를 추가하거나 문구와 디자인을 편집한다는 전제로, 전체 발표 자료를 `index.html` 한 파일에 작성하고, 슬라이드 표시와 키보드 이동 같은 공통 기능은 `deck-stage.js`가 담당합니다.

일반적인 작업 흐름은 다음과 같습니다.

1. AI에게 추가할 슬라이드 내용이나 수정 방향을 요청합니다.
2. AI가 `index.html` 안의 `<section class="slide">` 블록을 추가하거나 수정합니다.
3. 이미지가 필요하면 `image/` 또는 `uploads/` 폴더에 넣고 HTML에서 상대 경로로 참조합니다.
4. 브라우저에서 `index.html`을 열어 레이아웃을 확인합니다.
5. 발표용 최종본은 브라우저 인쇄 기능으로 PDF 저장합니다.

## 파일 구조

```text
.
├── index.html
├── deck-stage.js
├── image/
│   └── result/
│       ├── after-image.png
│       ├── after.png
│       ├── before.png
│       ├── ui-1.png
│       ├── ui-2.png
│       └── ui-3.png
└── uploads/
    └── pasted-1777133560236-0.png
```

## 주요 파일 설명

### `index.html`

발표 슬라이드의 실제 내용과 디자인이 들어 있는 메인 파일입니다.

- `<head>` 영역: 제목, 폰트, `deck-stage.js` 연결, 전체 CSS 정의
- `<style>` 영역: 슬라이드 레이아웃, 색상, 코드 박스, 카드, 이미지 배치 등 디자인 규칙
- `<deck-stage>` 영역: 실제 슬라이드 묶음
- `<section class="slide">` 하나가 슬라이드 한 장입니다.

현재 슬라이드는 다음 순서로 구성되어 있습니다.

1. 전체 아키텍처
2. 기능 정책 & 분류기
3. AI 도우미 구현
4. 팝업 UI 구성
5. 실제 적용 화면
6. 구현 요약 & 한계점
7. 기말까지 할 일

AI로 슬라이드를 추가할 때는 `index.html`의 `<deck-stage>` 내부에 기존 `<section class="slide">` 형식을 참고해 새 섹션을 추가하면 됩니다.

### `deck-stage.js`

HTML 슬라이드를 발표 화면처럼 동작하게 만드는 웹 컴포넌트 파일입니다.

담당 기능은 다음과 같습니다.

- `<deck-stage>` 커스텀 태그 정의
- 슬라이드 자동 크기 조정
- 키보드 이동
- 모바일 터치 이동
- 하단 슬라이드 번호 오버레이
- 인쇄/PDF 저장 시 슬라이드를 한 페이지씩 배치
- `slidechange` 이벤트 발생

일반적인 슬라이드 내용 수정 작업에서는 이 파일을 수정하지 않아도 됩니다. 발표 방식, 키보드 조작, PDF 출력 방식 같은 공통 동작을 바꿀 때만 수정합니다.

### `image/result/`

발표 본문에서 사용하는 결과 이미지가 들어 있는 폴더입니다.

- `before.png`: 적용 전 화면
- `after.png`: 적용 후 화면
- `after-image.png`: 이미지 처리 결과
- `ui-1.png`, `ui-2.png`, `ui-3.png`: UI 예시 이미지

새 결과 이미지를 추가할 경우 이 폴더에 넣고 `index.html`에서 `image/result/파일명.png` 형태로 참조하면 됩니다.

### `uploads/`

붙여넣기나 임시 업로드로 들어온 이미지 리소스를 보관하는 폴더입니다. 발표에 계속 사용할 이미지라면 파일명을 알아보기 쉽게 바꾸거나 `image/result/` 같은 목적별 폴더로 옮기는 것이 좋습니다.

## AI로 슬라이드 추가하기

새 슬라이드는 `index.html`의 `<deck-stage>` 내부에 추가합니다.

기본 형태는 다음과 같습니다.

```html
<section class="slide" data-screen-label="08 새 슬라이드 제목">
  <div class="slide-header">
    <div class="slide-num">08</div>
    <div class="slide-title">새 슬라이드 제목</div>
    <div class="slide-sub">보조 설명</div>
  </div>

  <div class="slide-body">
    <!-- 슬라이드 내용 -->
  </div>
</section>
```

추가 후 확인할 점:

- `data-screen-label` 번호와 제목이 맞는지 확인합니다.
- `.slide-num` 번호가 실제 순서와 일치하는지 확인합니다.
- 텍스트가 1920x1080 슬라이드 안에서 넘치지 않는지 확인합니다.
- 이미지 경로가 올바른지 확인합니다.
- 브라우저에서 열어 다음/이전 이동과 PDF 저장 화면을 확인합니다.

## 편집 기준

- 발표 내용 수정: `index.html`의 해당 슬라이드 `<section>` 수정
- 슬라이드 디자인 수정: `index.html` 상단 `<style>` 수정
- 발표 조작 방식 수정: `deck-stage.js` 수정
- 이미지 교체/추가: `image/` 또는 `uploads/`에 파일 추가 후 `index.html` 경로 수정

## 주의사항

- `index.html`은 발표 내용과 디자인이 함께 들어 있으므로 수정 전후 브라우저 확인이 필요합니다.
- PDF 저장 시 `배경 그래픽` 옵션을 켜야 색상, 배경, 카드 디자인이 제대로 출력됩니다.
- 외부 폰트는 Google Fonts를 사용하므로 인터넷이 없는 환경에서는 기본 폰트로 보일 수 있습니다.
- `deck-stage.js`는 공통 발표 엔진 역할이므로 슬라이드 내용만 바꿀 때는 건드리지 않는 것이 좋습니다.
