---
title: (Android/Firebase) Firebase Remote Config — A/B 테스트
tags: [ Android, Firebase ]
style: fill
color: dark
description: Firebase Remote Config로 앱 업데이트 없이 설정값을 바꾸는 방법과 기본값, fetch 전략, 실시간 업데이트, 조건부 배포, A/B Testing 실험 설계까지 정리합니다.
---

---

## 1. Remote Config란?

**앱을 재배포하지 않고** 서버에서 앱의 동작/모양을 바꿀 수 있는 키-값 설정 서비스입니다.

```
Firebase 콘솔에서 값 변경
  welcome_message = "겨울 세일 진행 중!"
  new_checkout_enabled = true
        ↓ fetch & activate
앱이 새 값으로 동작
```

| 활용 | 예시 |
|------|------|
| 기능 플래그 | 새 기능 점진적 오픈, 문제 시 즉시 끄기 (킬 스위치) |
| 문구/이미지 변경 | 이벤트 배너, 공지 |
| 강제 업데이트 | `min_version_code` 비교 |
| **A/B 테스트** | 버튼 색, 가격 표시 방식 비교 |

---

## 2. 설정

```kotlin
dependencies {
    implementation(platform("com.google.firebase:firebase-bom:33.5.1"))
    implementation("com.google.firebase:firebase-config")
    implementation("com.google.firebase:firebase-analytics")    // A/B 테스트 및 조건에 필요
}
```

---

## 3. 기본값 — 반드시 설정

네트워크가 없거나 처음 실행할 때는 서버 값을 받기 전이므로 **앱 내 기본값**이 사용됩니다.

```xml
<!-- res/xml/remote_config_defaults.xml -->
<defaultsMap>
    <entry>
        <key>welcome_message</key>
        <value>환영합니다</value>
    </entry>
    <entry>
        <key>new_checkout_enabled</key>
        <value>false</value>
    </entry>
    <entry>
        <key>min_version_code</key>
        <value>1</value>
    </entry>
</defaultsMap>
```

```kotlin
val remoteConfig = Firebase.remoteConfig

remoteConfig.setConfigSettingsAsync(
    remoteConfigSettings {
        // fetch 최소 간격 (기본 12시간). 개발 중에는 짧게
        minimumFetchIntervalInSeconds = if (BuildConfig.DEBUG) 0 else 3600
    }
)
remoteConfig.setDefaultsAsync(R.xml.remote_config_defaults)
```

> 기능 플래그의 기본값은 **안전한 쪽(false)** 으로 두세요. 서버 값을 못 받았을 때 검증 안 된 기능이 켜지면 안 됩니다.

---

## 4. 값 가져오기와 적용

```kotlin
remoteConfig.fetchAndActivate()
    .addOnCompleteListener { task ->
        if (task.isSuccessful) {
            val updated = task.result      // 새 값이 적용되었으면 true
            Log.d("RC", "적용됨: $updated")
        }
        applyConfig()
    }

fun applyConfig() {
    binding.welcome.text = remoteConfig.getString("welcome_message")
    binding.newCheckout.isVisible = remoteConfig.getBoolean("new_checkout_enabled")
}
```

| 메서드 | 동작 |
|--------|------|
| `fetch()` | 서버에서 값을 받아 **보관만** 함 |
| `activate()` | 받아둔 값을 **적용** (get 호출 시 반환됨) |
| `fetchAndActivate()` | 둘을 한번에 |

### fetch 전략

```
전략 A: 시작 시 fetchAndActivate 후 화면 표시
   → 항상 최신 값, 하지만 시작이 느려질 수 있음 (로딩 필요)

전략 B: 시작 시 activate(이전에 받은 값) + 백그라운드 fetch
   → 빠른 시작, 새 값은 다음 실행 때 반영 (UI가 갑자기 바뀌지 않음)
```

> 사용 중인 화면의 값이 갑자기 바뀌면 사용자가 혼란스럽습니다. **전략 B**가 일반적으로 권장됩니다.

코루틴에서는 `kotlinx-coroutines-play-services`의 `await()`로 깔끔하게 쓸 수 있습니다.

```kotlin
val updated = remoteConfig.fetchAndActivate().await()
```

---

## 5. 실시간 업데이트

콘솔에서 값을 게시하면 **앱이 실행 중일 때 즉시** 알림을 받을 수 있습니다. 킬 스위치에 유용합니다.

```kotlin
remoteConfig.addOnConfigUpdateListener(object : ConfigUpdateListener {
    override fun onUpdate(configUpdate: ConfigUpdate) {
        if ("new_checkout_enabled" in configUpdate.updatedKeys) {
            remoteConfig.activate().addOnCompleteListener { applyConfig() }
        }
    }
    override fun onError(error: FirebaseRemoteConfigException) {
        Log.w("RC", "실시간 업데이트 오류", error)
    }
})
```

---

## 6. 타입 안전하게 감싸기

키 문자열을 여기저기 쓰면 오타가 나기 쉽습니다.

```kotlin
class AppConfig(private val rc: FirebaseRemoteConfig) {
    val welcomeMessage: String get() = rc.getString("welcome_message")
    val isNewCheckoutEnabled: Boolean get() = rc.getBoolean("new_checkout_enabled")
    val minVersionCode: Long get() = rc.getLong("min_version_code")

    fun needsForceUpdate(): Boolean = BuildConfig.VERSION_CODE < minVersionCode
}
```

JSON 값을 받아 파싱할 수도 있습니다 (`getString` 후 kotlinx.serialization 등으로 디코딩).

---

## 7. 조건부 값 (Conditions)

콘솔에서 조건별로 다른 값을 줄 수 있습니다.

| 조건 | 예시 |
|------|------|
| 앱 버전 | 3.2.0 이상만 새 기능 |
| 국가/언어 | 한국 사용자만 이벤트 문구 |
| 사용자 속성 | `membership == premium` |
| **사용자 비율(%)** | 무작위 10%에게만 새 기능 → 점진적 배포 |

```
new_checkout_enabled
  ├─ 조건 "rollout_10pct" (사용자 무작위 10%) → true
  └─ 기본값                                    → false
```

문제가 없으면 10% → 50% → 100%로 늘리고, 크래시가 늘면 즉시 false로 되돌립니다.

---

## 8. A/B 테스트

**Firebase A/B Testing**은 Remote Config 값을 그룹별로 다르게 주고, Analytics 이벤트로 어느 쪽이 나은지 통계적으로 비교합니다.

### 8-1. 실험 설계

```
가설: 결제 버튼 문구를 "구매하기" → "지금 바로 받기"로 바꾸면 결제 전환율이 오른다

키: checkout_button_text
그룹 A (기준, 50%): "구매하기"
그룹 B (변형, 50%): "지금 바로 받기"
목표 측정항목: purchase 이벤트
보조 측정항목: 크래시 없는 사용자, 리텐션
```

### 8-2. 앱 코드

```kotlin
// 앱은 값을 읽기만 하면 됨 — 어느 그룹인지 신경 쓸 필요 없음
binding.checkoutButton.text = remoteConfig.getString("checkout_button_text")

// 목표 이벤트 기록
analytics.logEvent(FirebaseAnalytics.Event.PURCHASE) { /* ... */ }
```

### 8-3. 콘솔 진행

1. A/B Testing → 실험 만들기 → Remote Config
2. 대상(앱, 노출 비율), 변형 값, 목표 이벤트 설정
3. 실험 시작 → 충분한 기간(보통 1~2주) 데이터 수집
4. 결과에서 **리더(유의미하게 나은 변형)** 확인 후 배포

> 실험 중에는 **한 번에 하나의 변수만** 바꾸고, 결과가 나오기 전에 중간에 멈추거나 조건을 바꾸지 마세요. 요일 효과를 피하려면 최소 1주는 유지합니다.

---

## 9. 주의사항

- **민감 정보(API 키, 비밀번호)를 넣지 마세요.** 앱에서 읽을 수 있는 값입니다
- fetch를 너무 자주 하면 **스로틀링**(요청 제한)이 걸립니다 — 운영 환경은 최소 간격 유지
- 결제 금액처럼 **보안이 중요한 판단**은 서버에서 해야 합니다 (클라이언트 값은 조작 가능)
- 쓰지 않는 키는 정리해서 콘솔과 코드의 불일치를 막으세요

---

## 10. 정리

- Remote Config는 앱 업데이트 없이 **키-값 설정**을 바꾸는 서비스
- **기본값 필수**, 기능 플래그는 안전한 값(false)으로
- `fetchAndActivate` 또는 "이전 값 activate + 백그라운드 fetch" 전략
- 조건(버전, 국가, 비율)으로 점진적 배포와 킬 스위치 구현
- A/B Testing은 Remote Config + Analytics 목표 이벤트로 **변형 간 효과를 통계적으로 비교**
