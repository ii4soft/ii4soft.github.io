# ii4soft.com — ii4soft / RivalRace 홈페이지

정적 HTML/CSS 사이트입니다. 빌드 도구·JavaScript·외부 글꼴·쿠키·방문자 분석이 없습니다(방문자 추적 요소를 넣지 않았습니다).

## 구성

| 경로 | 내용 |
|---|---|
| `/` · `/en/` | ii4soft 회사 홈(로고, 게임 목록, 문의) |
| `/rivalrace/` · `/en/rivalrace/` | RivalRace 소개(조작, 특징, 안심 안내) |
| `/rivalrace/privacy/` · `/en/rivalrace/privacy/` | RivalRace 개인정보처리방침 (Play Console에 넣을 URL) |
| `/support/` · `/en/support/` | 자주 묻는 질문과 문의처 |
| `/404.html` | 없는 주소 |
| `assets/css/style.css` | 모든 페이지 공통 스타일 |
| `assets/img/` | 게임 아이콘(원본: game_race `Art/Icon/icon.png`), 공유 이미지, ii4soft 로고(원본: `logo/`) |
| `CNAME` | GitHub Pages 사용자 도메인 `ii4soft.com` |
| `logo/` | 소유자가 만든 원본 로고. 사이트는 `assets/img/ii4soft-logo-*.png`(잘라서 줄인 사본)을 씀 |

내용의 근거: game_race 저장소의 `docs/DECISIONS.md`(U-49 광고·광고 없애기, U-51 AdMob·결제, U-56·U-60 광고 SDK 진단 전송), `docs/RELEASE_CHECKLIST.md`, `AGENTS.md` 14~16장. 2026-12-05 기준.

## GitHub Pages 배포 (계정 ii4soft)

1. GitHub에서 `ii4soft/ii4soft.github.io` 저장소를 만들고 이 폴더를 푸시합니다.
   ```
   git init -b main
   git add .
   git commit -m "Initial site"
   git remote add origin https://github.com/ii4soft/ii4soft.github.io.git
   git push -u origin main
   ```
2. 저장소 Settings → Pages: Source = Deploy from a branch, Branch = `main` / `(root)`. Custom domain = `ii4soft.com`(CNAME 파일이 이미 있음).
3. 도메인 DNS 설정:
   - `ii4soft.com` A 레코드 4개: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - (선택) AAAA 4개: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
   - `www` CNAME → `ii4soft.github.io`
4. DNS가 반영되면 Pages 설정에서 **Enforce HTTPS**를 켭니다.
5. (권장) GitHub 계정 Settings → Pages → Verified domains에서 `ii4soft.com`을 인증해 도메인 탈취를 막습니다.

로컬 미리보기: `python -m http.server 8000` 후 http://localhost:8000 (절대 경로 `/assets/...`를 쓰므로 파일을 직접 열면 스타일이 안 보입니다).

## 공개 전에 할 일

- 문의처: 사이트 전체와 개인정보처리방침의 문의 메일은 `ii4soft.studio@gmail.com`입니다. 바꾸려면 모든 HTML에서 이 주소를 찾아 바꾸면 됩니다.
- [ ] **개인정보처리방침을 실제 출시 빌드와 맞추기**: Google Mobile Ads SDK가 보내는 항목은 [Google의 데이터 공개 안내](https://developers.google.com/admob/android/privacy/play-data-disclosure)로 다시 확인하고, Play Console 데이터 보안 신고와 같은 내용이 되게 하세요(RELEASE_CHECKLIST U-60 항목).
- [ ] **Android 백업(allowBackup)**: 게임 프로젝트에 `allowBackup` 설정이 없어 Android 기본값(켜짐)일 가능성이 큽니다. 방침에는 “기기 백업을 켜면 Google 계정 백업에 포함될 수 있음”이라고 적었습니다. 끄기로 하면 그 문장을 지우세요.
- [ ] **권한 목록**: 방침은 “위치·카메라·마이크·연락처·사진/파일 권한 없음”이라고 적었습니다. 출시 AAB의 병합 매니페스트로 확인하세요.
- [ ] **시행일**: 방침의 시행일(2026-12-05)을 실제 게시일로 맞추고, 내용이 바뀌면 날짜와 `sitemap.xml`의 `lastmod`를 갱신하세요.
- [ ] **app-ads.txt**: AdMob 계정이 생기면 사이트 루트에 `app-ads.txt`를 만들고, Play Console의 개발자 웹사이트를 `https://ii4soft.com`으로 등록하세요. 내용은 AdMob이 알려 주는 한 줄입니다:
  `google.com, pub-XXXXXXXXXXXXXXXX, DIRECT, f08c47fec0942fa0`
- [ ] **출시 후**: 홈의 “Google Play 출시 준비 중” 표시를 Play 스토어 링크 버튼으로 바꾸고, 출시 빌드에서 찍은 실제 플레이 스크린샷을 넣으세요. 지금 저장소의 스크린샷은 “Development Build” 표시가 있고 이미 없앤 기능(“먼저 복귀!”, U-65)이 보여서 넣지 않았습니다.
- [ ] 게임 이름·로고 상표 검색(RELEASE_CHECKLIST)은 아직입니다.
