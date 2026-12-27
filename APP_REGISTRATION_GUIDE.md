# 새 앱 등록 및 수정 규칙 (`APP_REGISTRATION_GUIDE.md`)

이 문서는 `smallthingsbigmoney.github.io` 저장소에 새 iOS 앱의 **홈 소개 카드 · 개인정보 처리방침 · 지원 페이지**를 추가하거나 수정할 때 따라야 하는 공통 규칙입니다.

---

## 1. 폴더 및 파일 네이밍 규칙

- 앱 폴더명(`<app-slug>`)은 **소문자 영문(공백·하이픈 없이 붙임)**을 사용합니다.
  - 예: `barotodo`, `parkedhere`, `howmuch`, `percentcalculator`, `clockwhiz`, `gongyoungparking`
- 폴더 안에 아래 파일을 배치합니다.
  1. `index.html` — 개인정보 처리방침 (Privacy Policy)
  2. `support.html` — 지원 페이지 (Support)
  3. `app-icon.png` — 앱 아이콘 (Light 모드 정사각형 PNG, 로딩 속도를 위해 **256×256 또는 512×512** 크기 권장)
- `app-ads.txt`는 저장소 루트(`/app-ads.txt`) 하나만 유지하며, 앱별 하위 폴더에는 복사하지 않습니다.

### App Store Connect 입력 URL 공식
- **개인정보 처리방침 URL**: `https://smallthingsbigmoney.github.io/<app-slug>/`
- **지원 URL**: `https://smallthingsbigmoney.github.io/<app-slug>/support.html`

---

## 2. 앱 유형별 기준 템플릿 선택

새 앱을 만들 때는 성격이 가장 비슷한 기존 앱 폴더를 복제해 수정합니다.

| 앱 유형 | 참고할 기준 폴더 | 주의 사항 |
| --- | --- | --- |
| **일반 앱 (AdMob 광고 O)** | `barotodo/`, `parkedhere/`, `gongyoungparking/` | 광고 섹션 포함 *(루트 `app-ads.txt` 공통 사용)* |
| **일반 앱 (광고 X / NoAds 출시)** | `percentcalculator/` | AdMob 광고 문구 제외 *(광고 SDK가 없는데 광고 안내가 있으면 심사 질문 사유)* |
| **어린이 / 교육 앱** | `clockwhiz/` | 아동 대상 처리(COPPA), 비맞춤형(문맥) 광고, 아동 개인정보 섹션 필수 |
| **인앱 결제 / 구독 앱** *(추후 추가 시)* | 위 템플릿 + 결제 섹션 추가 | Apple App Store 결제 처리(결제 정보 미보관), 구독 해지·복원·환불(Apple 지원) 안내 추가 |

---

## 3. 공통 디자인 · 다국어 · 메타 태그 규칙

모든 페이지는 루트의 공통 에셋을 그대로 사용합니다. (별도 인라인 CSS/JS 작성 금지)

- **스타일시트**:
  - 루트 `index.html`: `<link rel="stylesheet" href="assets/styles.css">`
  - 앱 하위 페이지: `<link rel="stylesheet" href="../assets/styles.css">`
  - 라이트 / 다크 모드는 `styles.css`의 `prefers-color-scheme`으로 자동 대응됩니다.
- **다국어 스크립트 (`assets/lang.js`)**:
  - `?lang=ko|en|ja` > `localStorage('site-lang')` > 기기 언어(`ko`/`ja` 외 기본 `en`) 순으로 표시 언어를 결정합니다.
  - 모든 페이지는 **한국어(`.l.l-ko`) · 영어(`.l.l-en`) · 일본어(`.l.l-ja`)** 3개 블록을 반드시 모두 포함합니다.
  - 각 언어 블록에 `data-title="..."` 속성을 지정해야 언어 전환 시 브라우저 탭 제목(`<title>`)이 함께 바뀝니다.
  - `<noscript><style>.l-en { display: block; }</style></noscript>`를 `<head>`에 유지합니다.
- **복붙 시 반드시 교체할 `<head>` 및 앱명 디테일**:
  - `<meta name="description" content="<앱 이름> iOS app – Privacy Policy">` (지원 페이지는 `Support`)
  - `<title><앱 이름> – Privacy Policy</title>` (지원 페이지는 `Support`)
  - `<link rel="icon" href="app-icon.png">`
  - 영문·일문 현지화 앱명이 있는 경우(예: `주차 여기` → `Parked Here` / `駐車ココ`, `시계 박사` → `Clock Whiz` / `とけいはかせ`) 각 언어 블록에 현지화 이름을 사용합니다.

---

## 4. 홈 화면(`index.html`) 등록 규칙

루트 `index.html`의 `.l-ko`, `.l-en`, `.l-ja` **3개 언어 블록 모두**의 `<ul class="app-grid">` 안에 새 `<li class="app-card">`를 추가합니다.

### 4-1. 출시 전 (임시 등록, App Store ID 미발급)
`.app-main`의 `href`를 `<app-slug>/`로 연결해 깨진 링크가 없도록 합니다.

```html
<li class="app-card">
  <a class="app-main" href="<app-slug>/">
    <img class="app-icon" src="<app-slug>/app-icon.png" alt="<앱 이름> 앱 아이콘" width="96" height="96">
    <span class="app-name"><앱 이름></span>
    <span class="app-tag"><한 줄 설명></span>
  </a>
  <p class="app-links">
    <a href="<app-slug>/">개인정보 처리방침</a>
    <a href="<app-slug>/support.html">지원</a>
  </p>
</li>
```

### 4-2. 출시 후 (App Store ID 발급 시 업데이트)
1. 루트 `index.html`의 3개 언어 블록에서 `.app-main`의 `href`를 `https://apps.apple.com/app/id<APP_ID>` (한국 전용 앱이면 `https://apps.apple.com/kr/app/id<APP_ID>`)로 변경합니다.
2. `<app-slug>/index.html`과 `<app-slug>/support.html`의 `.brand` 내부 끝에 아래 버튼을 추가합니다.
   ```html
   <a class="store-link" href="https://apps.apple.com/app/id<APP_ID>">App Store</a>
   ```

---

## 5. 앱 상세 페이지 공통 구조 (`index.html`, `support.html`)

### 5-1. 헤더 & 탭 (`<header class="app-header">`)
- `.app-icon` 크기는 `width="56" height="56"`으로 통일합니다.
- `<nav class="tabs">`에 `index.html`(개인정보 처리방침)과 `support.html`(지원) 두 링크를 두고, 현재 페이지에 `aria-current="page"`를 지정합니다.
  - 한국어: `개인정보 처리방침` / `지원`
  - 영어: `Privacy Policy` / `Support`
  - 일본어: `プライバシーポリシー` / `サポート`

### 5-2. 푸터 (`<footer class="site-footer">`)
페이지 하단에 언어 전환 메뉴와 홈 링크를 동일하게 유지합니다.

```html
<footer class="site-footer">
  <p>© 2026 Sanghyuk Moon</p>
  <details class="lang-menu">
    <summary aria-label="Language"><span data-lang-label>Language</span></summary>
    <div class="menu">
      <button type="button" data-set-lang="en" lang="en">English</button>
      <button type="button" data-set-lang="ko" lang="ko">한국어</button>
      <button type="button" data-set-lang="ja" lang="ja">日本語</button>
      <hr>
      <a href="https://smallthingsbigmoney.github.io">Home</a>
    </div>
  </details>
</footer>
```

---

## 6. 개인정보 처리방침 (`<app-slug>/index.html`) 작성 기준

1. **인트로 (`.intro`)**:
   - `<h1>개인정보 처리방침</h1>`
   - `.lead`: 핵심 요약 1~2문장 (기기 내 처리 여부 + AdMob 광고 유무 명시)
   - `.meta`: `시행일 YYYY년 M월 D일 · 운영자 Sanghyuk Moon`
2. **필수 섹션 (`<section>`)**:
   - **수집하는 개인정보**: 회원가입/로그인 여부, 개발자 직접 수집 없음 명시
   - **앱 데이터 처리**: 위치·사진·설정·즐겨찾기 등 앱이 다루는 데이터가 기기 내부에서만 처리되는지 설명
   - **기기 권한 사용**: `<dl class="details"><dt>권한명</dt><dd>사용 목적</dd></dl>` 형식으로 `Info.plist`에 선언된 권한만 정확히 기재
   - **외부 데이터 / API 연동** *(해당 시)*: 공공데이터 API, 지도/검색 API, 외부 내비게이션 연동 등
   - **광고** *(AdMob 사용 앱만)*:
     - Google AdMob 배너 광고 노출, Google이 수집할 수 있는 항목(기기 정보, IP, 식별자, 조회/클릭), 앱 사용자 데이터는 광고에 미사용, ATT 비요청(추적 미사용) 명시
     - 링크 3개 포함:
       - `https://policies.google.com/privacy`
       - `https://policies.google.com/technologies/partner-sites`
       - `https://adssettings.google.com/`
   - **아동의 개인정보** *(어린이/교육 앱만)*: 아동 대상 처리, 문맥 광고, 보호자 문의 안내
   - **결제 및 구독** *(인앱 결제/구독 앱만)*: Apple 결제 처리, 구독 관리·복원·환불 안내
   - **제3자 제공 및 외부 전송**
   - **문의**: `<a href="support.html">지원 페이지</a>` 연결
   - **방침 변경**: 개정 시 이 페이지에서 안내

---

## 7. 지원 페이지 (`<app-slug>/support.html`) 작성 기준

1. **인트로 (`.intro`)**: `<h1>지원</h1>` + 안내 문구
2. **문의하기 (`<section>`)**:
   - 기종, iOS 버전, 앱 버전, 문제 상황을 함께 보내달라는 안내
   - 문의 버튼(`.button`):
     ```html
     <a class="button" href="mailto:smallthings.bigmoney@gmail.com?subject=%5B<URL인코딩_앱이름>%5D%20%EB%AC%B8%EC%9D%98">문의 남기기</a>
     ```
     - 영어: `subject=%5B<URL인코딩_앱이름>%5D%20Inquiry` / 버튼 `Contact Us`
     - 일본어: `subject=%5B<URL인코딩_앱이름>%5D%20%E3%81%8A%E5%95%8F%E3%81%84%E5%90%88%E3%82%8F%E3%81%9B` / 버튼 `問い合わせる`
   - `.note`: 버튼이 열리지 않을 때 `smallthings.bigmoney@gmail.com` 직접 발송 안내
3. **사용 안내 (`<section>`)**: 주요 기능 4~5개를 `<ul><li>`로 간결하게 정리
4. **개인정보 안내 (`<section>`)**: 핵심 요약 + `<a href="index.html">개인정보 처리방침</a>` 링크

---

## 8. AdMob `app-ads.txt` 규칙

- AdMob 크롤러는 App Store Connect의 **지원 URL 또는 마케팅 URL의 루트 도메인**(`https://smallthingsbigmoney.github.io/app-ads.txt`)만 확인합니다.
- 따라서 **루트 `app-ads.txt` 하나만** 최신 퍼블리셔 ID로 유지하며, 같은 AdMob 계정을 쓰는 새 앱을 추가할 때 하위 폴더에 `app-ads.txt`를 복사하거나 파일을 갱신할 필요가 없습니다.
- AdMob을 쓰지 않는 앱(또는 `NoAds` 배포)에는 개인정보 처리방침에서 광고 섹션을 제외합니다.

---

## 9. 앱 이름·슬러그 변경 시 리다이렉트 규칙 (`404` 방지)

App Store에 이미 등록된 뒤 폴더명(슬러그)을 변경해야 할 경우(예: `barotodo-support → barotodo`, `parkinghere → parkedhere`), 기존 폴더를 바로 삭제하지 않고 `index.html`과 `support.html`에 아래 리다이렉트 파일을 남겨둡니다.

```html
<!doctype html>
<html lang="ko">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title><새 앱 이름></title>
  <link rel="canonical" href="https://smallthingsbigmoney.github.io/<new-slug>/">
  <meta http-equiv="refresh" content="0; url=../<new-slug>/">
</head>
<body>
  <p><a href="../<new-slug>/">페이지가 이동했습니다. 여기를 눌러주세요.</a></p>
</body>
</html>
```
*(지원 페이지 `support.html`은 `../<new-slug>/support.html`로 연결)*

---

## 10. 로컬 미리보기 및 등록 완료 체크리스트

### 로컬 미리보기
푸시 전 저장소 루트에서 아래 명령을 실행해 `http://localhost:8000`으로 확인합니다.
```bash
python3 -m http.server 8000
```
- `?lang=ko`, `?lang=en`, `?lang=ja` 전환 및 라이트/다크 모드 표시 확인

### 최종 체크리스트
- [ ] `<app-slug>/index.html`, `<app-slug>/support.html`, `<app-slug>/app-icon.png` 생성 완료
- [ ] AdMob 사용 앱인 경우 루트 `app-ads.txt` 존재 여부 확인 *(하위 폴더 복사 불필요)*
- [ ] `<head>`의 `description`, `title`, `favicon(app-icon.png)`이 새 앱으로 교체되었는지 확인
- [ ] 루트 `index.html`의 `ko` / `en` / `ja` 3개 블록 모두에 앱 카드 추가 완료
- [ ] 상세 페이지의 `ko` / `en` / `ja` 3개 블록과 `data-title` 모두 일치 확인
- [ ] `mailto:` 제목에 새 앱 이름이 URL 인코딩되어 반영되었는지 확인
- [ ] `README.md`의 등록된 앱 목록 표에 새 앱 추가
- [ ] `git push origin main` 후 아래 두 URL이 정상 열리는지 확인
  - `https://smallthingsbigmoney.github.io/<app-slug>/`
  - `https://smallthingsbigmoney.github.io/<app-slug>/support.html`
- [ ] *(출시 후)* 앱 이름 확정 및 App Store ID 발급 시 `index.html`, `<app-slug>/index.html`, `<app-slug>/support.html` 업데이트 (슬러그 변경 시 9번 리다이렉트 유지)
