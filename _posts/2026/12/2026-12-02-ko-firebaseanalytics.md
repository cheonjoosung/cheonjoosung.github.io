---
title: (Android/Firebase) Firebase Analytics 이벤트 설계
tags: [ Android, Firebase ]
style: fill
color: dark
description: Firebase Analytics의 자동 수집 이벤트와 추천 이벤트, 커스텀 이벤트와 파라미터 설계 원칙, 사용자 속성, 화면 추적, DebugView 검증 방법을 정리합니다.
---

---

## 1. Firebase Analytics란?

사용자가 앱에서 **무엇을 하는지**를 이벤트 단위로 수집하는 무료 분석 도구입니다 (Google Analytics 4 기반).

```
이벤트 = 이름 + 파라미터
  예) purchase { value: 15000, currency: "KRW", item_id: "A01" }

이벤트 → Firebase/GA4 콘솔 → 퍼널, 리텐션, 잠재고객, BigQuery 내보내기
```

---

## 2. 설정

```kotlin
dependencies {
    implementation(platform("com.google.firebase:firebase-bom:33.5.1"))
    implementation("com.google.firebase:firebase-analytics")
}
```

```kotlin
// 어디서든 인스턴스를 얻어 사용
private val analytics: FirebaseAnalytics = Firebase.analytics
```

의존성만 추가해도 `first_open`, `session_start`, `screen_view`, `app_update` 등 **자동 수집 이벤트**가 기록됩니다.

---

## 3. 이벤트 종류

| 종류 | 설명 | 예시 |
|------|------|------|
| 자동 수집 | SDK가 알아서 기록 | `first_open`, `session_start` |
| **추천 이벤트** | Google이 이름/파라미터를 정의 | `login`, `sign_up`, `purchase`, `search` |
| 커스텀 이벤트 | 직접 정의 | `coupon_apply`, `tutorial_skip` |

> 추천 이벤트로 표현할 수 있다면 **추천 이벤트를 우선 사용**하세요. 콘솔 보고서와 광고 연동에서 자동으로 의미를 인식합니다.

---

## 4. 이벤트 기록

```kotlin
// 추천 이벤트 — 상수 사용
analytics.logEvent(FirebaseAnalytics.Event.LOGIN) {
    param(FirebaseAnalytics.Param.METHOD, "kakao")
}

analytics.logEvent(FirebaseAnalytics.Event.PURCHASE) {
    param(FirebaseAnalytics.Param.TRANSACTION_ID, order.id)
    param(FirebaseAnalytics.Param.VALUE, order.totalPrice.toDouble())   // 숫자 파라미터는 Long/Double
    param(FirebaseAnalytics.Param.CURRENCY, "KRW")
}

// 커스텀 이벤트
analytics.logEvent("coupon_apply") {
    param("coupon_type", "percent")
    param("discount_rate", 10L)
    param("screen", "cart")
}
```

`logEvent { param(...) }`은 KTX 확장 함수로, 내부적으로 `Bundle`을 만들어 전달합니다.

---

## 5. 이벤트 설계 원칙

### 5-1. 이름 규칙

```
✅ snake_case, 동사+목적어 또는 목적어+동사로 통일
   coupon_apply, cart_add, video_play_complete

❌ 화면/버튼마다 이벤트 생성
   home_banner1_click, home_banner2_click, event_banner_click ...
```

**이벤트는 행동, 차이는 파라미터로** 표현합니다.

```kotlin
// ❌ 이벤트 폭발
analytics.logEvent("home_banner_1_click", null)

// ✅ 하나의 이벤트 + 파라미터
analytics.logEvent("banner_click") {
    param("screen", "home")
    param("position", 1L)
    param("banner_id", banner.id)
}
```

### 5-2. 제한사항

| 항목 | 제한 |
|------|------|
| 이벤트 종류 | 앱당 고유 이벤트 이름 500개 |
| 이벤트 이름 길이 | 40자, 영문/숫자/밑줄, 영문으로 시작 |
| 이벤트당 파라미터 | 25개 |
| 파라미터 값 길이 | 문자열 100자 |
| 예약어 | `firebase_`, `google_`, `ga_` 접두사 사용 불가 |

### 5-3. 이벤트 명세서를 먼저 만들기

| 이벤트 | 시점 | 파라미터 | 분석 목적 |
|--------|------|----------|-----------|
| `sign_up` | 가입 완료 | method | 가입 경로별 전환율 |
| `cart_add` | 장바구니 담기 | item_id, price | 상품별 관심도 |
| `purchase` | 결제 완료 | value, currency | 매출 |

> "나중에 필요할지도 몰라서" 모든 것을 기록하지 말고, **답하고 싶은 질문**(어디서 이탈하나?)부터 정한 뒤 이벤트를 설계하세요.

---

## 6. 사용자 속성 (User Property)

이벤트가 아니라 **사용자의 특징**을 기록해 세그먼트 분석에 사용합니다.

```kotlin
analytics.setUserProperty("membership", "premium")     // 최대 25개, 값 36자
analytics.setUserProperty("preferred_theme", "dark")
analytics.setUserId(user.hashedId)                     // 기기 간 사용자 연결 (개인정보 금지)
```

콘솔에서 사용자 속성을 **커스텀 측정기준으로 등록**해야 보고서에서 필터로 쓸 수 있습니다.

---

## 7. 화면 추적

Activity 전환은 자동 수집되지만, **Fragment/Compose 화면**은 직접 기록하는 것이 정확합니다.

```kotlin
// Compose Navigation 예시
navController.addOnDestinationChangedListener { _, destination, _ ->
    analytics.logEvent(FirebaseAnalytics.Event.SCREEN_VIEW) {
        param(FirebaseAnalytics.Param.SCREEN_NAME, destination.route ?: "unknown")
        param(FirebaseAnalytics.Param.SCREEN_CLASS, "MainActivity")
    }
}
```

---

## 8. 래퍼로 감싸기

Analytics 호출을 화면 코드에 흩뿌리면 이벤트 이름 오타, 테스트 어려움이 생깁니다.

```kotlin
interface AnalyticsTracker {
    fun track(event: AnalyticsEvent)
}

sealed class AnalyticsEvent(val name: String, val params: Map<String, Any> = emptyMap()) {
    data class CouponApply(val type: String, val rate: Long) :
        AnalyticsEvent("coupon_apply", mapOf("coupon_type" to type, "discount_rate" to rate))
    data class BannerClick(val screen: String, val position: Long) :
        AnalyticsEvent("banner_click", mapOf("screen" to screen, "position" to position))
}

class FirebaseTracker(private val analytics: FirebaseAnalytics) : AnalyticsTracker {
    override fun track(event: AnalyticsEvent) {
        analytics.logEvent(event.name) {
            event.params.forEach { (k, v) ->
                when (v) {
                    is String -> param(k, v)
                    is Long -> param(k, v)
                    is Double -> param(k, v)
                }
            }
        }
    }
}
```

- 이벤트 정의가 **한 곳**에 모여 명세서와 비교하기 쉬움
- 테스트에서는 `FakeTracker`로 교체해 "이 버튼을 누르면 이 이벤트가 기록되는가" 검증 가능
- 다른 분석 도구(Amplitude 등)를 함께 쓰기도 쉬움

---

## 9. 검증 — DebugView

이벤트는 기본적으로 **약 1시간 단위로 묶어 전송**되므로 바로 보이지 않습니다. 개발 중에는 DebugView를 사용합니다.

```bash
# 디버그 모드 켜기 (실시간 전송)
adb shell setprop debug.firebase.analytics.app com.example.myapp

# 끄기
adb shell setprop debug.firebase.analytics.app .none.
```

Firebase 콘솔 → Analytics → **DebugView**에서 이벤트와 파라미터를 실시간으로 확인합니다.

---

## 10. 정리

- 자동 수집 → **추천 이벤트** → 커스텀 이벤트 순으로 고려
- 이벤트는 **행동 단위**, 세부 차이는 **파라미터**로 (이벤트 수 500개 제한)
- 사용자 특징은 사용자 속성, 화면은 `screen_view`
- 래퍼 클래스로 이벤트 정의를 한 곳에 모아 관리/테스트
- 개발 중에는 **DebugView**로 실시간 검증, 개인정보는 기록하지 않기
