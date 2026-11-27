# 스페셜솔져 (Special Soldier) — Android WebView APK

`https://xn--wk4b2dw7aj7n6zp.com/game/` (스페셜솔져 온라인 팀전 웹게임)을 그대로 불러오는 안드로이드 WebView 래퍼 앱입니다.

- 앱 이름: **스페셜솔져**
- 패키지: `com.kangjongmin.specialsoldier`
- minSdk 24 / targetSdk 34 / compileSdk 34
- 가로 고정(`sensorLandscape`), 전체화면 몰입 모드, 상태바·내비게이션바 숨김
- JavaScript · DOM Storage · 자동 미디어 재생 허용, `INTERNET` 권한

## APK 내려받기

- 최신 Release: https://github.com/jongmingang534-cpu/special-soldier-apk/releases/download/v1.0.0/special-soldier.apk

debug 서명 APK이므로 설치할 때 **"출처를 알 수 없는 앱 설치 허용"** 을 켜야 합니다.

## 빌드

GitHub Actions(`.github/workflows/build.yml`)가 `main` 브랜치 push 또는 수동 실행 시 `assembleDebug`로 APK를 만들고 Release `v1.0.0`에 `special-soldier.apk`를 첨부합니다.

## 아이콘

`android/app/src/main/res/mipmap-*/ic_launcher.png` (십자선 엠블럼, 다크 배경)
