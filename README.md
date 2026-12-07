# ChronoBinder (크로노바인더) v1.9 — 웹앱 (PWA)

갤럭시 탭·iPad **1D2P 양면 7공 바인더** 및 스마트폰 **1D1P 프랭클린 하이브리드 오거나이저** v1.9 PWA 배포 저장소입니다.

- **실행 주소 (GitHub Pages)**: https://likealways012-cell.github.io/chronobinder-pwa/

## 포함된 배포 파일 (`ChronoBinder_AppBundle.zip` / `docs/`)
- `index.html` — ChronoBinder v1.9 올인원 오프라인 웹앱
- `manifest.json` — PWA 매니페스트 (`v1.9.0`, 앱 바로가기 4종 포함)
- `sw.js` — 오프라인 우선 Service Worker (`chronobinder-v1.9`)
- `icon.svg` — 앱 아이콘
- `.nojekyll` — GitHub Pages 정적 파일 그대로 서빙 설정

## 주요 기능 (v1.9)
- **1D2P 오리지널 2단 병렬 양면 바인더** (태블릿·데스크톱) 및 **1D1P 모바일 모드** 자동 전환
- **Google 생태계 연동**: Google Drive 클라우드 백업·복원, Google 캘린더 & Google Tasks 양방향 동기화
- **✨ Gemini AI 일정·업무 제안**: Google 읽기 전용 연동 또는 메모 기반 ABC 우선순위 및 타임블록 추천
- **S Pen · Apple Pencil 지원**: 호버 펜촉 링 및 롱프레스 원형 퀵 팔레트, Undo/Redo 필기
- **위젯 스튜디오 & 스마트 가계부**: iOS `Scriptable` 위젯 스냅샷 연동, 카드·은행 결제문자 자동 분류

## 기기별 풀스크린 앱 설치 방법
- **iPad / iPhone**: **Safari**에서 위 GitHub Pages 주소 접속 → **`공유(↑)` > `홈 화면에 추가`** (`웹 앱으로 열기` 켜짐 확인)
- **갤럭시 탭 / Android**: **Chrome** 또는 **삼성 인터넷**에서 위 주소 접속 → 우측 상단 메뉴 **`홈 화면에 추가` / `앱 설치`**

> **Google OAuth 연동 참고**: 웹앱에서 Google 계정 로그인을 사용할 때는 Google Cloud Console OAuth 클라이언트(`웹 애플리케이션`)의 **승인된 JavaScript 원본**에 `https://likealways012-cell.github.io` 를 등록하세요.
