# cal.guidejung.com (척척계산) 운영 안내

자주 쓰는 계산기를 모은 정적 사이트입니다. life.guidejung.com(`D:\guidejung\life-site`)과 같은 방식(빌드 스크립트 하나 → GitHub Pages)으로 운영합니다.

## 구조
- `calcs.mjs`: 계산기 페이지 내용(제목·설명·입력칸·FAQ). 한 항목 = `/slug/` 한 페이지. 분류는 `CATS`.
- `guides.mjs`: 계산기 아래 설명글(계산 공식 → 기준표 → 상황별 가이드). 있으면 calcs.mjs의 `sections` 대신 씀. 예시 표 숫자는 core.js로 계산해 넣어 계산기와 항상 같음. 빌드가 페이지별 글자수를 출력하고 1,500자 미만이면 경고.
- `static/core.js`: 계산 로직과 연도별 요율 `RATES`(최저임금·국민연금·건강·장기요양·고용·실업급여 상한). 화면 코드 없음.
- `static/app.js`: 화면 동작. `<form data-calc="이름">` 입력이 바뀌면 `R[이름]`이 결과를 그림.
- `test.mjs`: 계산 검사. `build.mjs`가 먼저 실행하므로 검사가 틀리면 빌드가 멈춤.
- 빌드: `node build.mjs` → `dist/` (첫 화면·계산기·소개·개인정보·404·sitemap·robots·llms.txt·ads.txt·CNAME). 미리보기: launch.json `cal`(포트 8797).
- 배포: `main`에 push하면 `.github/workflows/pages.yml`이 GitHub Pages로 배포. 도메인은 Cloudflare DNS `cal` CNAME → kenshin240919-web.github.io(**12/2 19:25부터 프록시 켬**, 아래 'Cloudflare 프록시').

## Cloudflare 프록시 (2026-12-02 19:25 KST 켬 — 애드센스 무효 트래픽 제한 동안 봇 차단)
- 꺼 두었던 이유: 11/16 연결할 때 life와 같은 방식(DNS 전용)으로 넣었고, GitHub 인증서 갱신 실패·반복 리디렉션을 피하려던 것(다른 이유 없음).
- 켜기·끄기(되돌리기)·상태: data-platform 저장소 Actions `cf-cal-proxy.yml`(`gh workflow run cf-cal-proxy.yml -f action=on|off|status`) — cal 레코드 하나만 바꿈. 또는 Cloudflare → guidejung.com → DNS → 레코드 → cal → 프록시 구름.
- 영역 SSL 모드 `Full`(strict 아님), Always Use HTTPS 끔 → 리디렉션 반복 없음. **영역을 Flexible로 바꾸면 무한 리디렉션, Full (strict)로 바꾸면 GitHub 인증서가 끝났을 때 526** — 바꾸지 말 것. GitHub Pages 사용자 지정 도메인·Enforce HTTPS는 그대로.
- **인증서**: 방문자는 Cloudflare 인증서(자동 갱신)를 봄. GitHub 쪽 Let's Encrypt는 **2027-02-14** 만료이고 프록시 뒤에서는 갱신이 안 될 수 있음(GitHub가 DNS에서 Cloudflare IP만 봄 — 여러 사례, 12/2 Pages 상태 `is_proxied: true`·`is_https_eligible: false`). 만료돼도 `Full`이면 원본 인증서를 검증하지 않아 방문자는 정상으로 알려짐. **2027년 1월 중순**에 `action=off` → `gh api repos/kenshin240919-web/cal/pages`의 `https_certificate.expires_at`이 늘었는지 확인 → `action=on`. 안 늘면 Pages 설정에서 도메인을 지웠다 다시 넣기. 프록시를 끈 채로 만료되면 방문자에게 인증서 오류가 보이므로 만료 뒤에는 갱신 전에 끄지 말 것.
- 적용되는 것: Bot Fight Mode(켬, HTML에 Cloudflare 감지 스크립트 약 1KB 추가)·Cloudflare 관리 규칙. 영역 사용자 지정 규칙은 12/2 현재 0개. 다른 21개 사이트의 '옛 Windows 크롬 403'은 Worker 코드라 cal에는 없음.
- 속도: Cloudflare 무료 요금제라 이 PC(국내)에서 미국(LAX·SEA)을 거침 — 첫 응답 0.05초 → 0.5초(12/2 curl 5번). HTML은 캐시 안 함(DYNAMIC).

## 계산기 추가
1. `core.js`에 계산 함수, `test.mjs`에 검사 1~2줄
2. `app.js`의 `R`에 같은 이름 렌더 함수(숫자 입력 이름은 `NUMS`에 추가)
3. `calcs.mjs`에 페이지 항목 → `node build.mjs`

## 지킬 것
- 요율·금액은 정부 발표·법령으로 확인한 것만 넣고, 바꾸면 `build.mjs`의 `SITE.updated`(기준일)도 바꿈. 매년 1월 1일 전후로 최저임금·4대보험 요율, 7월 국민연금 상·하한 확인.
- 국회 확정 전 제도(예: 2027 실업급여 상한 개편안)는 확정 전이라고 화면에 표시.
- 입력값은 브라우저 안에서만 계산(서버 전송·저장 없음). 환율만 open.er-api.com에서 받음(출처 표시 필수).
- 숫자는 천 단위 콤마, 줄바꿈은 `word-break:keep-all`.
- GA·Clarity·네이버 인증값은 `build.mjs`의 `SITE`에 사용자가 받은 값을 넣음. 문의 메일은 환경변수 `CAL_EMAIL`(없으면 life 문의 페이지로 연결).
- 2차 후보: 부동산 세금(product.guidejung.com의 종부세·양도세·취득세·상속세·증여세 이식), 연차, 임신 주수·출산 예정일, BMI, 학점, 전기요금.
