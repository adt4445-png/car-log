# 차계부

주유·정비·세차·통행료 기록과 약정 주행거리(장기렌트 초과 정산)를 관리하는 정적 웹앱(PWA)입니다.

- 설치: Android Chrome에서 페이지를 연 뒤 메뉴 → **앱 설치** / **홈 화면에 추가**
- 모든 기록은 사용하는 기기의 브라우저 `localStorage`에만 저장됩니다. 서버로 보내는 데이터가 없습니다.
- 설정 안의 백업 기능(JSON 파일 / 백업 코드)으로 기기를 옮길 수 있습니다.
- 이 저장소에는 앱 코드만 있습니다. 개인 기록·설정 데이터는 포함되어 있지 않습니다.

빌드 결과물: `index.html`, `manifest.webmanifest`, `sw.js`, 아이콘 PNG.
GitHub Pages(`main` 브랜치 루트)로 배포됩니다.

빌드: `python3 build.py` (원본은 `../car-log/index.html`)
