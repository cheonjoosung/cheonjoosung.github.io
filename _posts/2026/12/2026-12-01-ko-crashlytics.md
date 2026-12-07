---
title: (Android/Firebase) Firebase Crashlytics 연동 및 이슈 추적
tags: [ Android, Firebase ]
style: fill
color: dark
description: Firebase Crashlytics를 Android 앱에 연동하고 커스텀 키, 로그, 사용자 ID, Non-fatal 예외 기록으로 크래시 원인을 빠르게 추적하는 방법을 정리합니다.
---

---

## 1. Crashlytics란?

**Firebase Crashlytics**는 앱에서 발생한 크래시를 실시간으로 수집하고 **원인별로 그룹화**해 보여주는 크래시 리포팅 도구입니다.

```
사용자 기기에서 크래시 발생
   ↓ (다음 앱 실행 시 전송)
Crashlytics 서버 → 스택트레이스 그룹화 → 콘솔에서 이슈 확인
                                       → 영향 받은 사용자 수, 기기, OS 버전
```

| 기능 | 설명 |
|------|------|
| 크래시 수집 | Fatal 크래시 자동 기록 |
| Non-fatal | `try-catch`로 잡은 예외도 기록 가능 |
| 커스텀 키/로그 | 크래시 직전 상태를 함께 기록 |
| 크래시 없는 사용자 비율 | 앱 안정성 지표 |
| 속도 알림 | 특정 이슈가 급증하면 알림 |

---

## 2. 설정

### 2-1. 프로젝트 수준 build.gradle.kts

```kotlin
plugins {
    id("com.google.gms.google-services") version "4.4.2" apply false
    id("com.google.firebase.crashlytics") version "3.0.2" apply false
}
```

### 2-2. 앱 수준 build.gradle.kts

```kotlin
plugins {
    id("com.android.application")
    id("com.google.gms.google-services")        // google-services.json 처리
    id("com.google.firebase.crashlytics")       // 매핑 파일 업로드 등
}

dependencies {
    implementation(platform("com.google.firebase:firebase-bom:33.5.1"))   // 버전을 BOM이 관리
    implementation("com.google.firebase:firebase-crashlytics")
    implementation("com.google.firebase:firebase-analytics")              // 브레드크럼(사용자 행동 기록)용 권장
}
```

- Firebase 콘솔에서 앱을 등록하고 받은 `google-services.json`을 `app/` 폴더에 넣습니다
- **BOM**을 사용하면 각 라이브러리 버전을 따로 적지 않아도 호환되는 버전이 맞춰집니다

> 설정만 하면 **별도 초기화 코드 없이** Fatal 크래시가 자동 수집됩니다.

---

## 3. 연동 테스트

```kotlin
binding.crashButton.setOnClickListener {
    throw RuntimeException("Crashlytics 테스트 크래시")   // 의도적으로 앱 종료
}
```

1. 앱 실행 → 버튼 클릭 → 앱 종료
2. **앱을 다시 실행** (크래시 리포트는 다음 실행 시 전송됨)
3. 몇 분 뒤 Firebase 콘솔 → Crashlytics에서 확인

> 디버거가 연결된 상태에서는 크래시가 디버거에 잡혀 전송되지 않을 수 있습니다. 디버거를 분리하고 테스트하세요.

---

## 4. 크래시 원인 추적을 돕는 정보

스택트레이스만으로는 "왜" 발생했는지 모를 때가 많습니다. 크래시 직전 상태를 함께 남겨두면 재현이 훨씬 쉬워집니다.

```kotlin
val crashlytics = Firebase.crashlytics

// 1) 사용자 식별자 — 특정 사용자 문의 시 해당 크래시 찾기
crashlytics.setUserId(user.hashedId)          // 이메일 등 개인정보는 넣지 마세요

// 2) 커스텀 키 — 크래시 시점의 상태값 (마지막 값만 유지)
crashlytics.setCustomKey("screen", "OrderDetail")
crashlytics.setCustomKey("order_count", 3)
crashlytics.setCustomKey("is_premium", true)

// 3) 로그 — 크래시 직전까지의 흐름 (최근 64KB 보관)
crashlytics.log("결제 버튼 클릭 orderId=$orderId")
crashlytics.log("PG 응답 수신 code=$code")
```

| API | 용도 | 예시 |
|-----|------|------|
| `setUserId` | 사용자별 크래시 조회 | 해시된 회원 ID |
| `setCustomKey` | 현재 상태 스냅샷 | 화면, 설정값, 실험 그룹 |
| `log` | 시간 순서의 이벤트 기록 | 버튼 클릭, API 응답 |

---

## 5. Non-fatal 예외 기록

앱은 죽지 않았지만 **잡아서 처리한 예외**도 추적하고 싶을 때 사용합니다.

```kotlin
try {
    val response = api.fetchOrders()
    render(response)
} catch (e: JsonDataException) {
    // 사용자에게는 에러 화면을 보여주고
    showError()
    // 개발자는 Crashlytics에서 빈도를 확인
    Firebase.crashlytics.recordException(e)
}
```

코루틴 전역에서 놓친 예외를 기록하는 방법:

```kotlin
val handler = CoroutineExceptionHandler { _, throwable ->
    Firebase.crashlytics.recordException(throwable)   // Non-fatal로 기록
}
viewModelScope.launch(handler) { /* ... */ }
```

> 모든 예외를 기록하면 노이즈가 됩니다. **예상하지 못한 예외**(파싱 실패, 불가능한 상태)만 기록하고, 네트워크 끊김처럼 예상 가능한 예외는 제외하세요.

---

## 6. 난독화(R8) 매핑 파일

R8로 난독화하면 스택트레이스가 `a.b.c()`처럼 읽을 수 없게 됩니다. Crashlytics Gradle 플러그인이 **release 빌드 시 매핑 파일을 자동 업로드**해 원래 이름으로 복원해줍니다.

```kotlin
android {
    buildTypes {
        release {
            isMinifyEnabled = true
            // 기본값으로 매핑 파일 업로드가 켜져 있음
            configure<com.google.firebase.crashlytics.buildtools.gradle.CrashlyticsExtension> {
                mappingFileUploadEnabled = true
            }
        }
    }
}
```

NDK(C/C++) 코드가 있다면 `firebase-crashlytics-ndk`와 `nativeSymbolUploadEnabled = true`를 추가합니다.

---

## 7. 수집 켜고 끄기 — 디버그 빌드 / 사용자 동의

```xml
<!-- AndroidManifest.xml: 기본 자동 수집 끄기 -->
<meta-data
    android:name="firebase_crashlytics_collection_enabled"
    android:value="false" />
```

```kotlin
// 사용자 동의를 받은 후 / 릴리즈 빌드에서만 켜기
Firebase.crashlytics.setCrashlyticsCollectionEnabled(!BuildConfig.DEBUG && userAgreed)
```

디버그 빌드의 크래시가 섞이면 실제 사용자 이슈를 찾기 어려우므로 **디버그에서는 끄는 것**을 권장합니다.

---

## 8. 콘솔에서 이슈 다루기

| 항목 | 활용 |
|------|------|
| 이슈 목록 | 영향 받은 사용자 수 기준으로 우선순위 결정 |
| 버전 필터 | 특정 릴리즈에서 새로 생긴 이슈 확인 |
| 키/로그 탭 | 크래시 직전 상태 확인 |
| 이슈 상태 | 해결(Closed) 처리 후 재발하면 **회귀(Regressed)** 로 표시 |
| 알림 | Slack/Jira 연동으로 신규·급증 이슈 알림 |

---

## 9. 정리

- 플러그인 + 의존성만 추가하면 Fatal 크래시가 **자동 수집**
- `setUserId`, `setCustomKey`, `log`로 크래시 직전 상태를 남겨 원인 추적
- 잡은 예외는 `recordException`으로 Non-fatal 기록 (예상 못한 예외만)
- 난독화 빌드는 매핑 파일 업로드로 스택트레이스 복원
- 디버그 빌드/개인정보는 수집하지 않도록 주의
