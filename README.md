# smallthingsbigmoney.github.io

Sanghyuk Moon이 개발한 iOS 앱들의 **홈 소개, 개인정보 처리방침(Privacy Policy), 지원(Support)** 및 **AdMob `app-ads.txt`**를 통합 관리하는 GitHub Pages 저장소입니다.

- **사이트 주소**: https://smallthingsbigmoney.github.io/
- **문의 이메일**: smallthings.bigmoney@gmail.com
- **새 앱 등록 규칙 문서**: [APP_REGISTRATION_GUIDE.md](./APP_REGISTRATION_GUIDE.md)

---

## 등록된 앱 목록

| 앱 이름 | 슬러그(폴더) | 개인정보 처리방침 URL | 지원 URL | AdMob |
| --- | --- | --- | --- | --- |
| **뭐 먹을까?** *(출시 준비)* | `whattoeat` | https://smallthingsbigmoney.github.io/whattoeat/ | https://smallthingsbigmoney.github.io/whattoeat/support.html | O |
| **공영주차장** *(임시)* | `gongyoungparking` | https://smallthingsbigmoney.github.io/gongyoungparking/ | https://smallthingsbigmoney.github.io/gongyoungparking/support.html | O |
| **바로 할 일** | `barotodo` | https://smallthingsbigmoney.github.io/barotodo/ | https://smallthingsbigmoney.github.io/barotodo/support.html | O |
| **주차 여기** | `parkedhere` | https://smallthingsbigmoney.github.io/parkedhere/ | https://smallthingsbigmoney.github.io/parkedhere/support.html | O |
| **지금 얼마!?** | `howmuch` | https://smallthingsbigmoney.github.io/howmuch/ | https://smallthingsbigmoney.github.io/howmuch/support.html | O |
| **몇 퍼센트?** | `percentcalculator` | https://smallthingsbigmoney.github.io/percentcalculator/ | https://smallthingsbigmoney.github.io/percentcalculator/support.html | - |
| **시계 박사** | `clockwhiz` | https://smallthingsbigmoney.github.io/clockwhiz/ | https://smallthingsbigmoney.github.io/clockwhiz/support.html | O |

---

## 디렉터리 구조

```text
smallthingsbigmoney.github.io/
├── .nojekyll                   # GitHub Pages Jekyll 비활성화 (정적 HTML 그대로 서빙)
├── README.md                   # 저장소 개요 (현재 문서)
├── APP_REGISTRATION_GUIDE.md   # 새 앱 추가·수정 시 참고하는 공식 규칙 문서
├── app-ads.txt                 # 루트 AdMob 인증 파일 (모든 AdMob 앱 공통 사용)
├── index.html                  # 전체 앱 소개 홈 (한국어·영어·일본어)
├── assets/
│   ├── styles.css              # 공통 스타일 (라이트/다크 모드 자동 대응)
│   └── lang.js                 # 다국어 자동 감지 및 언어 전환 스크립트
└── <app-slug>/                 # 앱별 폴더 (예: gongyoungparking, parkedhere)
    ├── index.html              # 개인정보 처리방침 (ko / en / ja)
    ├── support.html            # 지원 페이지 (ko / en / ja)
    └── app-icon.png            # 앱 아이콘 (PNG)
```

---

## 새 앱 추가 방법 (요약)

1. 자세한 규칙과 HTML 템플릿은 **[APP_REGISTRATION_GUIDE.md](./APP_REGISTRATION_GUIDE.md)** 를 참고합니다.
2. 새 앱 폴더 `<app-slug>/` 생성 후 `index.html`, `support.html`, `app-icon.png` 추가 *(AdMob `app-ads.txt`는 루트 파일 공통 사용)*
3. 루트 `index.html`의 3개 언어 블록(`.l-ko`, `.l-en`, `.l-ja`) 모두에 앱 카드 추가
4. `main` 브랜치에 커밋 & 푸시 (1~2분 내 GitHub Pages 자동 반영)

> **Tip**: 다음 앱을 추가할 때 AI 에이전트에게 *"이 저장소의 `APP_REGISTRATION_GUIDE.md` 규칙에 맞춰 `<앱 이름>`을 등록해 줘"*라고 요청하면 기존 앱들과 동일한 스타일·구조로 한 번에 추가할 수 있습니다.
