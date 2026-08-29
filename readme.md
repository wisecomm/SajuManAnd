# SajuMan 안드로이드 웹뷰 앱 (SajuManAnd)

사주만(SajuMan) Next.js 웹 애플리케이션을 감싸는 안드로이드 웹뷰 래퍼 프로젝트입니다.

---

## 1. 개발 및 빌드 명령어

### 디바이스 연결 확인
```bash
adb devices
```

### 폰 앱에서 개발 서버(localhost:3000) 접속 포트포워딩
```bash
adb reverse tcp:3000 tcp:3000
```

### 디버그 앱 빌드 및 설치
```bash
./gradlew installDebug
```

### 설치 후 즉시 실행
```bash
./gradlew installDebug && adb shell am start -n kr.co.wizecom.sajuman/.MainActivity
```

### 릴리즈 APK / AAB 빌드
```bash
# 직접 설치용 릴리즈 APK 생성
./gradlew assembleRelease
# 생성 경로: app/build/outputs/apk/release/app-release.apk

# 구글 플레이스토어 제출용 AAB 생성
./gradlew bundleRelease
# 생성 경로: app/build/outputs/bundle/release/app-release.aab
```

### 서명키(Keystore) 정보
* 파일 경로: `release.jks` (또는 `추가자료/keystore.jks`)
* 별칭 (Alias): `key0`
* 비밀번호: `123456`

---

## 2. 웹뷰(WebView) 원격 디버깅 가이드 (크롬 개발자 도구)

1. 안드로이드 기기와 Mac을 USB 케이블로 연결합니다.
2. 디버깅 모드가 켜진 상태에서 앱을 실행합니다.
3. Mac의 Chrome 브라우저에서 `chrome://inspect/#devices` 로 이동합니다.
4. 목록에 연결된 기기와 WebView 인스턴스가 나타나면 **inspect** 버튼을 누릅니다.
5. 데스크톱 크롬 개발자 도구(F12)와 동일하게 **Console, Network, Elements, Sources**를 실시간으로 확인 및 제어할 수 있습니다.

---

## 3. 로그 확인 (Logcat)

```bash
# 패키지 기준 필터링
adb logcat --pid=$(adb shell pidof -s kr.co.wizecom.sajuman)

# WebView 및 Javascript 브릿지 로그 필터링
adb logcat | grep -E "MainActivity|WebViewManager|WebAppInterface|WebViewConsole"
```

---

## 4. 맥 IP 확인 (Wi-Fi 직접 연결 시)

```bash
ipconfig getifaddr en0
```
