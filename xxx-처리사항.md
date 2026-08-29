# 웹 프론트엔드 (Next.js / React) 연동 가이드

안드로이드 네이티브 앱과 Next.js 웹뷰 간 통신 브릿지 규격입니다.

---

## 1. Web -> Native 호출 (단방향 명령)

```javascript
// 웹 프론트엔드 유틸리티 함수
function sendToNative(action, data = {}) {
    const payload = { action, data };
    
    if (window.AndroidBridge) {
        // Android: JSON 문자열로 전송
        window.AndroidBridge.postMessage(JSON.stringify(payload));
    } else if (window.webkit?.messageHandlers?.AppBridge) {
        // iOS: 객체 그대로 전송 (iOS WKWebView 표준 방식)
        window.webkit.messageHandlers.AppBridge.postMessage(payload);
    }
}

// 사용 예시
sendToNative("LOGOUT");
sendToNative("EXIT_APP");
sendToNative("SHOW_TOAST", { message: "사주 분석이 완료되었습니다." });
sendToNative("ERROR_DIALOG", { message: "네트워크 연결을 확인해주세요." });
```

---

## 2. Web <-> Native 비동기 요청/응답 (Request-Response)

```javascript
let callbackSeq = 0;
const pendingCallbacks = new Map();

window.onNativeResponse = function(callbackId, jsonString) {
    if (pendingCallbacks.has(callbackId)) {
        const resolve = pendingCallbacks.get(callbackId);
        resolve(JSON.parse(jsonString));
        pendingCallbacks.delete(callbackId);
    }
};

function requestFromNative(action, data = {}) {
    return new Promise((resolve) => {
        const callbackId = `cb_${Date.now()}_${++callbackSeq}`;
        pendingCallbacks.set(callbackId, resolve);
        
        const payload = { action, data, callbackId };
        if (window.AndroidBridge) {
            window.AndroidBridge.postMessage(JSON.stringify(payload));
        }
    });
}

// 사용 예시
const appInfo = await requestFromNative("GET_APP_VERSION");
console.log("App Version:", appInfo.versionName, appInfo.versionCode);
```

---

## 3. Native -> Web 이벤트 수신 (Event-Listening)

```javascript
const eventListeners = new Map();

window.onNativeEvent = function(eventName, jsonString) {
    const data = JSON.parse(jsonString);
    const listeners = eventListeners.get(eventName) || [];
    listeners.forEach((callback) => callback(data));
};

export function subscribeNativeEvent(eventName, callback) {
    if (!eventListeners.has(eventName)) {
        eventListeners.set(eventName, []);
    }
    eventListeners.get(eventName).push(callback);

    return () => {
        const list = eventListeners.get(eventName) || [];
        eventListeners.set(eventName, list.filter((cb) => cb !== callback));
    };
}

// React 컴포넌트(useEffect)에서 사용 예시
useEffect(() => {
    const unsubscribe = subscribeNativeEvent("ALARM", (data) => {
        console.log("알람 발생:", data);
    });
    return () => unsubscribe();
}, []);
```
