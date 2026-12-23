# 대한미디어그룹 (daehanmedia.kr) — 온라인 광고대행사 웹사이트

## 기준 문서

**DESIGN.md**와 **CONTENT.md**가 유일한 판단 기준이다.
모든 작업 전에 반드시 두 문서를 먼저 읽는다.

- DESIGN.md — 색, 폰트, 레이아웃, 모션, 로고 규칙
- CONTENT.md — 카피, 사이트맵, 페이지별 콘텐츠, SEO
- PRODUCT.md — 제품 정의, 포지셔닝, 원칙

## 절대 규칙

### 디자인
DESIGN.md에 없는 색·폰트·효과는 절대 쓰지 않는다.

### 카피 금지 (CONTENT.md §0)
다음을 포함하거나 암시하는 문구는 절대 쓰지 않는다:
- 가격·단가·비용 (금액, 최소 예산, 수수료율, "합리적인 비용" 같은 완곡 표현 포함)
- 실적 숫자 (업력, 관리 광고주 수, 누적 집행액, 재계약률, 만족도 %)
- 인원수
- 성과 보장 ("매출 보장", "1위 보장", "○○% 상승", "무조건", "확실히")
- 리포트·명세 약속 ("매달 리포트 드립니다", "지출을 명세합니다")
- 추적·데이터 강조 ("데이터 기반", "실시간 추적", "대시보드")

## 방향과 진단 규칙 (2026-11-19)

- 사이트는 "무조건 구글"로 읽히지 않게, 13개 매체 전체를 한 팀이 다루는 회사로 말한다. "종합 광고대행사" 같은 상투적 표현은 쓰지 않는다(DESIGN.md §0, §11).
- 마케팅 진단 순위: 매체 전체(네이버 · 구글 · 유튜브 · 메타 · 카카오 · 틱톡 · 당근 · 쿠팡 · 배달앱 · AI 답변 노출)에서 점수로 고른다. 1순위는 업종·상황에 맞는 매체가 차지한다. **구글 상품은 반드시 4순위 안에 들어간다**(1순위 고정 아님). 한 매체에서 최대 2개까지. 점수표는 공용 JS의 `BASE` · `MOD_*` · `rank()`.
- IndexNow 키 파일 site/b8d0732c99ede0326abc9c1c64850b22.txt 는 지우지 말 것. 페이지를 추가하거나 고쳐서 배포한 뒤에는 바뀐 URL을 IndexNow(빙·네이버)로 제출한다.
- 매체별 페이지 13개가 site/services/<매체>/index.html 에 있다. 서비스 페이지(site/services/index.html)의 광고 상품을 고치면 해당 매체 페이지의 상품 목록도 같이 고친다.
- 공용 CSS는 site/assets/site.20261223.css 다.
- 상단 버튼: 홈페이지 제작 문의(외부, https://homepage.daehanmedia.kr/) · 상담 문의
- 광고 가이드는 site/guide/ 에 있다(목록 1개 + 글 5개). 글에도 홈페이지와 같은 문구 금지 규칙(성과 보장, 실적 숫자, 최상급 등)을 지킨다.

## 배포 (현재 구조)

- **이제 `site/` 폴더가 원본이다. 디자인은 DESIGN.md 기준, 예전 build_site.py 방식으로 다시 생성하지 말 것.**
- CONTENT.md는 예전 도감 컨셉 시절 문서다. 카피 금지 규칙(§0)만 유효하고, 문구의 기준은 `site/`의 현재 문구다
- **운영 사이트 = `site/` 폴더** (페이지 26개(7개 + site/services/ 아래 매체별 13개 + site/guide/ 아래 광고 가이드 6개) + 공용 `site/assets/site.<날짜>.css`·`.js`, `site/intro-20261120.mp4`). 영상처럼 1년 캐시가 걸린 파일을 바꿀 때는 파일 이름의 날짜를 바꾸고 `site/index.html`과 `vercel.json`의 경로도 같이 바꾼다
- **인트로 = 미니게임**(2026-12-15부터). 본체는 `site/intro-game/<날짜>/index.html`과 `art/` 그림이고, 여는 스크립트는 `site/index.html`의 `<body>` 바로 아래에 있다. 그림은 1년 캐시라 바꿀 때는 폴더 이름의 날짜를 올리고 두 HTML 안의 경로도 같이 바꾼다. 예전 영상(`site/intro-20261120.mp4`)과 공용 JS·CSS의 `.opening` 코드는 지금 쓰이지 않는다(되돌리기용으로 남김)
- `vercel.json` 설정대로 빌드 없이 `site/`를 그대로 Vercel에 배포한다
  (`installCommand`·`buildCommand`는 `echo skip`, `outputDirectory: "site"`)
- **`main`에 push하면 Vercel이 자동 배포**한다
- 페이지마다 실제 주소(`/services`, `/about` 등)가 있다. 예전 주소는 두 갈래로 넘긴다: ① 서버 쪽 — `vercel.json` redirects: `/media` → `/services`, `/index.html` → `/`(영구 이동 308). ② 브라우저 쪽 — 해시는 서버에 오지 않으므로, 홈에서 공용 JS의 `go()`가 예전 해시 주소 `/#/services/naver` 같은 것을 새 주소 `/services#naver`로 `location.replace` 한다(이때 인트로는 건너뜀)
- 디자인·동작은 `site/assets/`의 공용 CSS·JS를, 문구·메타는 각 페이지 HTML을 수정한다. CSS·JS를 바꾸면 파일 이름의 날짜를 올리고 26개 페이지(7개 + 매체별 13개 + 광고 가이드 6개)의 링크를 모두 바꾼다. Astro 소스(`src/` 등)를 고쳐도 배포에 반영되지 않는다

### 되돌리기

`vercel.json`과 `site/` 폴더를 지우고 push하면 예전 사이트로 돌아간다.

## 예전 Astro 소스 (배포에 안 씀)

`src/`, `public/`, `astro.config.mjs`, `package.json` 등은 예전 버전으로 남겨둔 것이며 현재 배포에 쓰이지 않는다.
아래는 그 Astro 버전 기준 내용이다.

- Astro 정적 빌드 전용. SSR 금지. `output: 'static'`

## 금지 사항

- **브라우저 storage API 사용 금지** (localStorage, sessionStorage, IndexedDB)
  - **예외 하나만 허용:** 인트로를 세션당 한 번만 보여주기 위한 `sessionStorage`의 `dmgIntro` 값.
    이 외의 키나 다른 storage API는 쓰지 않는다
- SSR, 서버 렌더링 의존 금지
- 방문자 분석 도구·광고 픽셀 설치 금지

## 설치된 패키지 (예전 Astro 소스용)

```
motion
lenis
@fontsource/noto-serif-kr
wanted-sans
@fontsource/geist-mono
@fontsource/redaction-100
@fontsource/redaction-70
@fontsource/redaction-35
@fontsource/redaction-10
```

이것 외 새 라이브러리는 **먼저 물어보고** 추가한다.

## Development

Dev server는 background mode로 실행:

```
astro dev --background
```

`astro dev stop`, `astro dev status`, `astro dev logs`로 관리.

## Astro 문서

https://docs.astro.build
