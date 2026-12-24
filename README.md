# 연차·입고 알림 보드 (웹앱 / PWA)

## 10초 무료 배포 방법 (Netlify Drop)
1. PC 브라우저에서 https://app.netlify.com/drop 열기
2. 이 폴더(`work-tracker-pwa`)를 그대로 드래그해서 올리기
3. 발급된 `https://...netlify.app` 주소를 휴대폰 Chrome으로 열기
4. 우측 상단 `⋮` → **홈 화면에 추가** (또는 **앱 설치**) 누르면 끝!

## 기능 추가·수정 반영 방법
- 이후에 `index.html`만 새 파일로 교체해 올리면 **재설치 없이** 새로고침 한 번으로 모든 휴대폰에 즉시 반영됩니다.
- 서비스 워커가 **네트워크 우선(Network-first)** 방식이라 앱을 다시 열기만 하면 최신 버전이 바로 뜹니다.

## 참고
- 현재 버전은 기기별 `localStorage` 저장 방식입니다. (여러 직원 폰에서 실시간 공유가 필요하면 Firebase 또는 Google Sheets 연동을 추가하면 됩니다.)
- `sw.js`는 `https://` 주소(또는 `localhost`)에서만 동작합니다.
