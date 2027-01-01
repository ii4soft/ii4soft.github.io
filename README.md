# ii4soft.com — ii4soft / RivalRace 홈페이지

정적 HTML/CSS 사이트입니다(영어 단일). 빌드 도구·JavaScript·외부 글꼴·쿠키·방문자 분석이 없습니다(방문자 추적 요소를 넣지 않았습니다).

## 구성

| 경로 | 내용 |
|---|---|
| `/` | ii4soft 회사 홈(로고, 게임 목록, 문의) |
| `/rivalrace/` | RivalRace 소개(조작, 특징, 안심 안내) |
| `/rivalrace/privacy/` | RivalRace 개인정보처리방침 (Play Console에 넣을 URL) |
| `/support/` | 자주 묻는 질문과 문의처 |
| `/404.html` | 없는 주소 |
| `assets/css/style.css` | 모든 페이지 공통 스타일 |
| `assets/img/` | 게임 아이콘(원본: 게임 저장소 `Art/Icon/icon.png`), 공유 이미지, ii4soft 로고(원본: `logo/`) |
| `assets/img/courses/`, `assets/img/rivals/` | 코스 그림과 라이벌 초상(원본: 게임 저장소 `Resources/TrackArt`, `Resources/RivalFaces`, WebP로 줄인 사본) |
| `app-ads.txt` | AdMob 게시자 인증(ii4soft 모든 게임 공통) |
| `CNAME` | GitHub Pages 사용자 도메인 `ii4soft.com` |
| `logo/` | 소유자가 만든 원본 로고. 사이트는 `assets/img/ii4soft-logo-*.png`(잘라서 줄인 사본)을 씀 |

내용의 근거: 게임 저장소(`C:\codeagent\claude\RivalRace`)의 `docs/DECISIONS.md`, `docs/RELEASE_CHECKLIST.md`, `docs/maps/REPORT.md`와 게임 데이터(`Resources/Content`)·코드. 2027-01-01 기준. 코스·경기·라이벌·자동차 수, 광고 규칙, 저장 방식이 바뀌면 사이트와 방침도 고치세요.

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
- [x] **Android 백업(allowBackup)**: 게임에서 껐고(2026-12-28) 방침도 맞췄습니다.
- [ ] **구매 검증 서버**: 지금은 `Content/store.json`의 `verifyUrl`이 비어 있어 방침에 “다른 서버로 보내지 않음”이라고 적었습니다. 서버를 켜기 전에 방침 1·4장(요약 포함)과 데이터 보안 신고를 고치세요.
- [ ] **권한 목록**: 방침은 “위치·카메라·마이크·연락처·사진/파일 권한 없음”이라고 적었습니다. 출시 AAB의 병합 매니페스트로 확인하세요.
- [ ] **시행일**: 방침의 시행일(2027-01-02)을 실제 게시일로 맞추고, 내용이 바뀌면 날짜와 `sitemap.xml`의 `lastmod`를 갱신하세요.
- [x] **app-ads.txt**: 사이트 루트에 있습니다. ii4soft의 모든 게임이 같은 AdMob 게시자 계정을 쓰므로 이 파일 하나로 관리합니다. 각 게임의 Play Console 개발자 웹사이트는 `https://ii4soft.com`으로 등록하세요. 내용:
  `google.com, pub-8714773310988536, DIRECT, f08c47fec0942fa0`
- [ ] **출시 후**: 홈의 “Google Play 출시 준비 중” 표시를 Play 스토어 링크(`https://play.google.com/store/apps/details?id=com.ii4soft.rivalrace`) 버튼으로 바꾸고, 출시 빌드에서 찍은 실제 플레이 스크린샷을 넣으세요. 스토어용 스크린샷(2026-12-27)은 옛 맵이라 넣지 않았습니다.
- [ ] 게임 이름·로고 상표 검색(RELEASE_CHECKLIST)은 아직입니다.
