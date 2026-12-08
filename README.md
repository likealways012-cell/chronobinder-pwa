# ChronoBinder (크로노바인더) v2.1 — 웹앱 (PWA)

4K PC · iPad **1D2P 양면 7공 바인더** · 갤럭시 탭 · 스마트폰 **1D1P 프랭클린 하이브리드 오거나이저** v2.1 PWA 배포 저장소입니다.

- **실행 주소 (GitHub Pages)**: https://likealways012-cell.github.io/chronobinder-pwa/

## 포함된 배포 파일 (`ChronoBinder_AppBundle.zip` / `docs/`)
- `index.html` — ChronoBinder v2.1 올인원 오프라인 웹앱
- `manifest.json` — PWA 매니페스트 (`v2.1.0`, 앱 바로가기 4종 포함)
- `sw.js` — 오프라인 우선 Service Worker (`chronobinder-v2.1`)
- `icon.svg` — 앱 아이콘
- `.nojekyll` — GitHub Pages 정적 파일 그대로 서빙 설정

## 주요 기능 및 v2.1 업데이트
- **선택형 iCloud · Google 달력 오버레이**: iCloud `.ics` 다중 달력 레이어 업로드(`X-WR-CALNAME` 자동 인식) 및 Google 캘린더 목록(`calendarList`) 레이어 선택으로 원하는 달력만 체크해 월간/미니/일간 일정표에 표시합니다.
- **좌측 2단 병렬(`1D2P`) 예정일정 풀하이트 정렬**: `오늘의 우선업무 + 기억해 두기` 열과 `예정일정(06~22시)` 열이 화면 하단까지 균등하게 꽉 찹니다.
- **4K 이상 대형 모니터 풀하이트 최적화**: 우측 하이브리드 노트(`split` / `penOnly` / `textOnly`) 및 서브페이지가 `ResizeObserver`와 함께 화면 끝까지 채워져 하단 빈 여백을 제거합니다.
- **무충돌 클라우드 연동 (`schemaVersion: 3` · Tombstone 병합)**: 네이티브 iPad/iPhone `iCloud` 및 Google Drive `ChronoBinder_CloudBackup.json` 포맷과 100% 호환되며 `2016.12 ~ 2036.12+` 기간을 동적 지원합니다.
- **Google 생태계 & ✨ Gemini AI 일정 제안**: Google Drive 백업·복원, Google 캘린더·Tasks 양방향 동기화, Gemini AI ABC·타임블록 제안, S Pen·Apple Pencil 원형 퀵 팔레트, 위젯 스튜디오 및 결제문자 자동 가계부를 지원합니다.

## 기기별 풀스크린 앱 설치 및 업데이트 방법
- **iPad / iPhone**: **Safari**에서 위 GitHub Pages 주소 접속 → **`공유(↑)` > `홈 화면에 추가`** (`웹 앱으로 열기` 켜짐 확인)
- **갤럭시 탭 / Android**: **Chrome** 또는 **삼성 인터넷**에서 위 주소 접속 → 우측 상단 메뉴 **`홈 화면에 추가` / `앱 설치`**
- **기존 v1.9 / v2.0 사용자 업데이트**: 온라인 상태에서 앱을 한 번 새로고침하면 새 `chronobinder-v2.1` 서비스 워커가 자동 활성화되며 기존 로컬 플래너 데이터는 그대로 유지됩니다.

> **Google OAuth 연동 참고**: 웹앱에서 Google 계정 로그인을 사용할 때는 Google Cloud Console OAuth 클라이언트(`웹 애플리케이션`)의 **승인된 JavaScript 원본**에 `https://likealways012-cell.github.io` 를 등록하세요.
