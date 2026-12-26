# 제주이준부동산중개 공식 홈페이지 — 정식 웹 배포 패키지 (2026-12-26)

`제주이준부동산중개` 공식 홈페이지를 GitHub Pages·Vercel 같은 무료 정적 호스팅에 그대로 올릴 수 있게 만든 배포용 패키지입니다.
`downloads/jejuejun-homepage-v2-20261226/index.html`(v2)을 바탕으로 정식 웹 전용 기능과 SEO 파일을 더했습니다. v2 원본과 기존 미니앱(`mini-apps/jejuejun-home/`)은 손대지 않았습니다.

## 폴더 구성

| 파일 | 내용 |
|---|---|
| `index.html` | 공식 홈페이지 본체 (단일 파일, 인라인 CSS·JS, 485,624바이트) |
| `robots.txt` | 검색엔진 크롤링 허용(`Allow: /`) + 사이트맵 주소 |
| `sitemap.xml` | 사이트맵 (`YOUR_DOMAIN` 치환 필요) |
| `404.html` | 없는 주소로 들어왔을 때 보이는 안내 페이지 (하늘색·딥네이비, 홈으로 돌아가기·전화·문자 버튼) |
| `README.md` | 이 문서 |

## v2와 달라진 점 (정식 웹 버전)

1. **오시는 길(#visit)에 실제 지도**
   - Google Maps 표준 임베드 iframe `https://maps.google.com/maps?q=33.278827,126.275308&z=16&output=embed` — 높이 360px, 폭은 화면에 맞춰 늘어납니다. API 키가 필요 없습니다.
   - 바로 아래에 `네이버 지도에서 열기 ↗`, `구글 지도에서 열기 ↗`, `카카오맵에서 열기 ↗` 버튼 3개를 나란히 달았습니다.
   - `index.html`의 `<head>` 끝 설정 스크립트에서 `JEJUEJUN_MAP_CONFIG.ncpClientId`에 NCP Maps Client ID를 넣고 `provider`를 `"naver"`로 바꾸면 실제 네이버 지도로 바로 바뀝니다. (아래 '네이버 지도(NCP Maps)로 전환' 참고)
   - 미니앱 전용 `embed/googlemap/...` 경로는 남아 있지 않습니다.
2. **매물 129건 개별 원문 링크**
   - 정식 웹에는 미니앱의 외부 링크 100개 한도가 없어서, 매물 카드마다 `네이버 보기 ↗` 버튼이 네이버페이 부동산 원문(`https://fin.land.naver.com/articles/매물번호`)으로 바로 열립니다. 129건 모두 서로 다른 링크이고 새 창 + `noopener noreferrer`로 엽니다.
   - 기존 '주소 복사' 버튼은 이 링크로 바뀌었고, 클립보드 복사(`navigator.clipboard`)는 상시 매물접수의 `접수 문구 복사` 버튼에 그대로 있습니다.
   - 매물 카드의 `전화`(tel:01072700696)·`문자`(sms:01072700696) 버튼은 그대로입니다.
3. **Pretendard 가변 폰트 CDN 연결**
   - `https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/variable/pretendardvariable-dynamic-subset.min.css`
4. **검색엔진(SEO) 파일**
   - `robots.txt`, `sitemap.xml`, `404.html`을 새로 만들고, `index.html`에 `canonical`·`og:url`·JSON-LD `url`·`geo`를 더했습니다. (주소는 `YOUR_DOMAIN` 자리표시자)
5. **첫 화면·메타·대표 소개 문구**
   - 히어로·메타 설명·OG·대표 소개(#story)를 네이버 스마트플레이스 '제주이준부동산중개'의 실제 정보 중심으로 정리했습니다: 100% 현장 검증 실매물, 정밀 권리분석, 4대 국제학교(NLCS·KIS·BHA·SJA) 통학·셔틀 동선, 학부모·교직원 맞춤 정주 케어, 무료주차(아이파크스위트 E동 1층), 월~토 10:00~20:00·일요일 휴무.
   - '반지하·곰팡이' 이야기는 첫 화면·상단·메타·OG에서 모두 빼고, 대표 소개 맨 끝 참고 한 줄에만 남겼습니다. (문서 전체 '곰팡이' 0건, '반지하' 1건 = #story 참고 한 줄)

## 배포 전 1분: YOUR_DOMAIN 바꾸기

도메인이 정해지면 `YOUR_DOMAIN`을 확정 도메인으로 한 번에 바꿔 주세요. (예: `jejuejun.com`)

| 파일 | 위치 |
|---|---|
| `index.html` | `canonical`, `og:url`, JSON-LD `url` 3곳 (+ 안내 주석 1곳) |
| `robots.txt` | `Sitemap: https://YOUR_DOMAIN/sitemap.xml` (+ 안내 주석 1곳) |
| `sitemap.xml` | `<loc>https://YOUR_DOMAIN/</loc>` (+ 안내 주석 1곳) |

명령줄에서 한 번에 바꾸려면 (예: 도메인 `jejuejun.com`):

```bash
cd downloads/jejuejun-web-release-20261226
grep -rl YOUR_DOMAIN . | xargs sed -i 's#YOUR_DOMAIN#jejuejun.com#g'
grep -rn YOUR_DOMAIN .   # 남은 곳이 없으면 OK
```

`YOUR_DOMAIN`을 바꾸지 않아도 페이지는 그대로 동작합니다. 다만 canonical·og:url·사이트맵 주소가 자리표시자로 남으니 검색엔진 등록 전에 바꿔 주세요.

## GitHub Pages 무료 배포

1. GitHub에서 새 저장소(Repository)를 만듭니다. 이름 예: `jejuejun-home` — **Public**.
2. 저장소 → **Add file → Upload files** 로 이 폴더의 파일 5개(`index.html`, `robots.txt`, `sitemap.xml`, `404.html`, `README.md`)를 한 번에 끌어다 놓고 **Commit changes**.
3. 저장소 → **Settings → Pages** → *Build and deployment* 에서 Source: **Deploy from a branch**, Branch: **main** / **/(root)** → **Save**.
4. 1~2분 뒤 `https://<GitHub 아이디>.github.io/<저장소 이름>/` 로 열립니다.

주의 — 프로젝트 저장소(`<아이디>.github.io/<저장소>/`)로 배포하면 `404.html`의 '홈으로 돌아가기' 링크(`href="/"`)가 저장소 첫 화면으로 가지 않습니다. `404.html`의 `href="/"` 두 곳을 `href="/<저장소 이름>/"`으로 바꿔 주세요. (개인 도메인을 연결하거나 `<아이디>.github.io` 저장소를 쓰면 그대로 두면 됩니다.)

## Vercel 무료 배포

1. [vercel.com](https://vercel.com) 가입 → **Add New → Project**.
2. 이 폴더를 끌어다 놓거나(드래그 앤 드롭), GitHub 저장소를 연결(Import)합니다.
3. Framework Preset: **Other**, Build Command 없음, Output Directory 없음 그대로 두고 **Deploy**.
4. `https://<프로젝트 이름>.vercel.app` 주소가 바로 나옵니다. `404.html`도 자동으로 404 페이지로 쓰입니다.

명령줄을 쓴다면 이 폴더에서:

```bash
npx vercel --prod
```

## 개인 도메인 연결 (나중에)

도메인을 산 뒤 DNS 설정 화면에서 아래처럼 연결합니다.

- **GitHub Pages**: 저장소 Settings → Pages → Custom domain에 도메인 입력 → DNS에 A 레코드 4개(`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`)와 `www` CNAME(`<아이디>.github.io`) 추가 → 인증서 발급 후 **Enforce HTTPS** 체크.
- **Vercel**: Project → Settings → Domains → Add에 도메인 입력 → 화면에 나오는 A 레코드(예: `76.76.21.21`) 또는 네임서버(NS) 안내대로 설정.
- 연결 후 위의 `YOUR_DOMAIN`을 새 도메인으로 바꿔 다시 올려 주세요.

## 네이버 지도(NCP Maps)로 전환

지금은 API 키가 필요 없는 Google 지도 임베드가 기본입니다. 네이버 지도로 바꾸려면:

1. [console.ncloud.com](https://console.ncloud.com) → **AI·NAVER API → Maps** 서비스 신청 → **Application 등록**.
   - 서비스 환경: **Web 서비스 URL** 에 배포 도메인 입력 (예: `https://jejuejun.com`, 테스트용 `http://localhost`)
2. 발급된 **Client ID**를 복사합니다.
3. `index.html`의 `</head>` 직전 `<script>` 안 `JEJUEJUN_MAP_CONFIG`에서 두 값만 바꿉니다:

```js
window.JEJUEJUN_MAP_CONFIG = {
  provider: "naver",          // "google" → "naver"
  ncpClientId: "발급받은 Client ID",
  lat: 33.278827,
  lng: 126.275308,
  zoom: 16,
  name: "제주이준부동산중개"
};
```

4. 저장 후 다시 배포하면 지도 스크립트(`https://oapi.map.naver.com/openapi/v3/maps.js?ncpKeyId=발급받은_ID`)가 자동으로 불려와 #visit 지도 영역이 실제 네이버 지도(마커 포함)로 바뀌고 Google iframe은 숨겨집니다.
   - Client ID가 비어 있거나 네이버 지도 로드에 실패하면 Google 지도가 그대로 남습니다.
   - 같은 안내가 `index.html`의 #visit 지도 영역 주석에도 적혀 있습니다.

## 검색엔진 등록 (배포 후)

- **네이버 서치어드바이저**(searchadvisor.naver.com): 사이트 추가 → 소유 확인(HTML meta 태그를 `index.html`의 `<head>`에 붙이기) → 사이트맵 제출 `https://<도메인>/sitemap.xml`.
- **Google Search Console**: 속성 추가 → 소유 확인 → Sitemaps에 `https://<도메인>/sitemap.xml` 제출.
- `robots.txt`에는 `Allow: /` 와 `Sitemap:` 주소가 들어 있습니다.

## 검증 결과 (2026-12-26, 로컬 HTTP 서버 + 헤드리스 Chromium)

- `http://` 혼합 콘텐츠 **0건** — `http://` 문자열 3건은 모두 파비콘·CSS 안 SVG 데이터 URI의 `xmlns='http://www.w3.org/2000/svg'` 네임스페이스
- 깨진 태그 **0건** (index.html·404.html 태그 짝 검사)
- `embed/googlemap/` 잔존 **0건**, '주소 복사'(data-copy-url) 잔존 **0건**, '미니앱' 문구 0건
- 초록색 **0** — 소스 색상값 0, 스크린샷 11장 픽셀 검사 0 (지도 iframe 영역 제외)
- 첫 화면·메타·OG·헤더에 '반지하'·'곰팡이' **0건** ('곰팡이'는 문서 전체 0건, '반지하'는 #story 맨 끝 참고 한 줄 1건)
- 매물 개별 원문 링크 **129건** (모두 `https://fin.land.naver.com/articles/…`, 서로 다른 매물, 새 창 + noopener/noreferrer)
- `tel:01072700696` 링크 141개 · `sms:01072700696` 링크 140개 · `접수 문구 복사` 버튼 → 클립보드에 미리보기와 같은 문구가 복사되는 것 확인
- 지도 iframe src·높이 360px·지도 버튼 3개(네이버/구글/카카오) 확인, Google 지도 정상 로드 확인, NCP Maps 전환 코드(스텁으로 시험) 정상 동작
- 동작: 초기 12건 표시 → 라온프라이빗에듀 11건 → 매매 7건 → 낮은 가격순 첫 카드 No.70(2억) → 검색 "한신 매매" 2건 → 더 보기 24건 → 초기화 129건, FAQ 아코디언 정상
- 가로 넘침 0 (데스크톱 1440·1280, 모바일 390), 글자 잘림 0, 콘솔·페이지 에러 0 (외부 요청은 Pretendard CDN과 Google 지도뿐)
- robots.txt / sitemap.xml HTTP 200, sitemap XML 파싱 정상, JSON-LD 2블록 파싱 정상

검증 스크린샷: `downloads/jejuejun-web-release-20261226-previews/` (데스크톱 1440·모바일 390 — 첫 화면, 지도, 대표 소개, 매물 카드, 404)

## 참고

- 데이터 기준: 네이버페이 부동산 2026.12.25 23:40 조회(매매 61 · 전세 16 · 월세·연세 52), 국토교통부 실거래가 2026.12.25 조회. 매물은 거래 완료·가격 변경으로 달라질 수 있습니다.
- 문의: 010-7270-0696 · 네이버 톡톡 talk.naver.com/w5zdls · 제주특별자치도 서귀포시 대정읍 에듀시티로239번길 8 아이파크스위트 E동 137호 · 월~토 10:00~20:00(일요일 휴무)
- 이 패키지는 v2 원본(`downloads/jejuejun-homepage-v2-20261226/index.html`)과 미니앱(`mini-apps/jejuejun-home/index.html`)을 수정하지 않고 새 폴더로 만들었습니다.
