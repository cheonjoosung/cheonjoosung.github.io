---
title: (Android/UI) 다크 모드 대응 — Night Mode, color selector
tags: [ Android, DarkMode ]
style: fill
color: dark
description: Android 앱에서 다크 모드를 지원하는 방법으로 values-night 리소스, DayNight 테마, AppCompatDelegate로 사용자 설정 제공, color selector와 이미지 대응, Compose의 isSystemInDarkTheme까지 정리합니다.
---

---

## 1. 다크 모드란?

시스템 설정(Android 10+)이나 앱 설정에 따라 **어두운 배경의 UI 테마**를 사용하는 기능입니다. 눈의 피로를 줄이고, OLED 화면에서는 배터리도 절약됩니다.

```
라이트 모드: 밝은 배경 + 어두운 글자
다크 모드  : 어두운 배경 + 밝은 글자  ← 단순히 색을 반전하는 것이 아님
```

핵심 구조: **같은 이름의 리소스를 라이트/다크 폴더에 각각 정의**하고, 시스템이 현재 모드에 맞는 쪽을 자동 선택합니다.

---

## 2. 리소스 구조 — `values-night`

```
res/
 ├─ values/
 │   ├─ colors.xml          ← 라이트 모드 값
 │   └─ themes.xml
 ├─ values-night/
 │   ├─ colors.xml          ← 다크 모드 값 (같은 이름)
 │   └─ themes.xml
 ├─ drawable/               ← 라이트용
 └─ drawable-night/         ← 다크용
```

```xml
<!-- res/values/colors.xml -->
<resources>
    <color name="background">#FFFFFF</color>
    <color name="on_background">#1C1B1F</color>
    <color name="surface">#F5F5F5</color>
    <color name="primary">#6750A4</color>
</resources>

<!-- res/values-night/colors.xml -->
<resources>
    <color name="background">#121212</color>
    <color name="on_background">#E6E1E5</color>
    <color name="surface">#1E1E1E</color>
    <color name="primary">#D0BCFF</color>      <!-- 다크에서는 채도/명도를 조정 -->
</resources>
```

레이아웃에서는 **이름만 참조**합니다. 다크 모드가 켜지면 자동으로 `values-night`의 값이 사용됩니다.

```xml
<TextView
    android:textColor="@color/on_background"
    android:background="@color/surface" />
```

---

## 3. DayNight 테마

```xml
<!-- res/values/themes.xml -->
<style name="Theme.MyApp" parent="Theme.Material3.DayNight.NoActionBar">
    <item name="colorPrimary">@color/primary</item>
    <item name="android:colorBackground">@color/background</item>
    <item name="colorSurface">@color/surface</item>
    <item name="colorOnSurface">@color/on_background</item>
</style>
```

- 부모를 `Theme.Material3.DayNight`로 지정하면 라이트/다크에 맞춰 **기본 색 체계를 자동 전환**합니다
- 하드코딩한 `#FFFFFF`, `Color.BLACK`, `android:textColor="#000"`은 다크 모드에서 **안 보이는 글자**의 주범이므로 모두 리소스로 바꿉니다

> 화면에서 색이 안 바뀌는 곳을 찾으려면 코드/XML에서 `#`으로 시작하는 색상 값과 `Color.WHITE/BLACK`을 검색해 보세요.

---

## 4. 앱 안에서 사용자가 모드 선택하기

시스템 설정을 따르는 것이 기본이지만, 앱 설정에서 **라이트 / 다크 / 시스템 설정 따르기**를 고르게 하는 경우가 많습니다.

```kotlin
object ThemeManager {

    fun apply(mode: ThemeMode) {
        AppCompatDelegate.setDefaultNightMode(
            when (mode) {
                ThemeMode.LIGHT -> AppCompatDelegate.MODE_NIGHT_NO
                ThemeMode.DARK -> AppCompatDelegate.MODE_NIGHT_YES
                ThemeMode.SYSTEM -> AppCompatDelegate.MODE_NIGHT_FOLLOW_SYSTEM
            }
        )
    }
}

enum class ThemeMode { LIGHT, DARK, SYSTEM }
```

```kotlin
// 앱 시작 시 저장된 설정을 적용 — Application.onCreate에서
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        ThemeManager.apply(settingsRepository.themeModeBlocking())    // DataStore 등에서 읽기
    }
}
```

| 상수 | 동작 |
|------|------|
| `MODE_NIGHT_NO` | 항상 라이트 |
| `MODE_NIGHT_YES` | 항상 다크 |
| `MODE_NIGHT_FOLLOW_SYSTEM` | 시스템 설정 따름 (**기본 권장**) |
| `MODE_NIGHT_AUTO_BATTERY` | 절전 모드일 때 다크 |

`setDefaultNightMode`를 호출하면 **실행 중인 Activity가 재생성(recreate)** 되어 즉시 반영됩니다. 이 때문에 화면 상태를 `ViewModel`/`rememberSaveable`로 유지해야 합니다.

---

## 5. color selector — 상태별 색상

버튼/텍스트의 **눌림, 비활성** 같은 상태별 색도 다크 모드에 맞춰야 합니다.

```xml
<!-- res/color/text_selector.xml (라이트) -->
<selector xmlns:android="http://schemas.android.com/apk/res/android">
    <item android:state_enabled="false" android:color="#61000000" />
    <item android:state_pressed="true"  android:color="@color/primary" />
    <item android:color="@color/on_background" />
</selector>
```

```
res/color/text_selector.xml          ← 라이트
res/color-night/text_selector.xml    ← 다크 (필요 시 별도 정의)
```

가능하면 selector 안에서도 **하드코딩 대신 `@color/...` 참조**를 사용하면 `values-night`만 바꿔도 한 번에 대응됩니다.

```xml
<!-- 알파값을 조합하는 방식: Material Theme 속성 활용 -->
<selector xmlns:android="http://schemas.android.com/apk/res/android"
          xmlns:app="http://schemas.android.com/apk/res-auto">
    <item android:state_enabled="false" android:color="?attr/colorOnSurface" android:alpha="0.38" />
    <item android:color="?attr/colorOnSurface" />
</selector>
```

`?attr/colorOnSurface`처럼 **테마 속성**을 쓰면 라이트/다크 모두 자동으로 맞습니다.

---

## 6. 이미지와 아이콘

| 대상 | 방법 |
|------|------|
| 단색 아이콘 | VectorDrawable + `android:tint="?attr/colorOnSurface"` (한 파일로 두 모드 대응) |
| 컬러 일러스트 | `drawable-night/`에 다크용 이미지 별도 제공 |
| 로고 | 배경이 어두울 때 안 보이면 밝은 버전 별도 제공 |
| 지도 | `MapStyleOptions`로 다크 스타일 적용 |

```xml
<ImageView
    android:src="@drawable/ic_settings"
    app:tint="?attr/colorOnSurface" />
```

> 흰 배경을 가정하고 만든 **투명 PNG(검정 아이콘)** 는 다크 모드에서 거의 안 보입니다. 아이콘은 틴트를 쓰거나 모드별로 분리하세요.

---

## 7. 코드에서 현재 모드 확인

```kotlin
fun Context.isDarkMode(): Boolean =
    (resources.configuration.uiMode and Configuration.UI_MODE_NIGHT_MASK) == Configuration.UI_MODE_NIGHT_YES

// 모드가 바뀔 때 직접 처리하고 싶다면 (Activity 재생성을 막은 경우)
override fun onConfigurationChanged(newConfig: Configuration) {
    super.onConfigurationChanged(newConfig)
    // manifest에 android:configChanges="uiMode" 가 있어야 호출됨
}
```

WebView는 별도 처리가 필요합니다.

```kotlin
if (WebViewFeature.isFeatureSupported(WebViewFeature.ALGORITHMIC_DARKENING)) {
    WebSettingsCompat.setAlgorithmicDarkeningAllowed(webView.settings, true)   // 웹 콘텐츠 자동 다크화
}
```

---

## 8. Jetpack Compose 대응

```kotlin
@Composable
fun MyAppTheme(
    darkTheme: Boolean = isSystemInDarkTheme(),        // 시스템 설정 읽기
    dynamicColor: Boolean = true,                      // Android 12+ 배경화면 기반 색상
    content: @Composable () -> Unit
) {
    val colorScheme = when {
        dynamicColor && Build.VERSION.SDK_INT >= Build.VERSION_CODES.S -> {
            val context = LocalContext.current
            if (darkTheme) dynamicDarkColorScheme(context) else dynamicLightColorScheme(context)
        }
        darkTheme -> darkColorScheme(primary = Color(0xFFD0BCFF), background = Color(0xFF121212))
        else -> lightColorScheme(primary = Color(0xFF6750A4), background = Color.White)
    }

    MaterialTheme(colorScheme = colorScheme, content = content)
}

@Composable
fun ProfileCard() {
    // Color.White 대신 테마 색상을 사용해야 다크 모드에서 자동 전환
    Surface(color = MaterialTheme.colorScheme.surface) {
        Text("안녕하세요", color = MaterialTheme.colorScheme.onSurface)
    }
}
```

앱에서 직접 모드를 고르는 경우 `isSystemInDarkTheme()` 대신 **저장된 설정 상태**를 `darkTheme`에 넘깁니다.

```kotlin
val themeMode by viewModel.themeMode.collectAsStateWithLifecycle()
val dark = when (themeMode) {
    ThemeMode.LIGHT -> false
    ThemeMode.DARK -> true
    ThemeMode.SYSTEM -> isSystemInDarkTheme()
}
MyAppTheme(darkTheme = dark) { AppNavHost() }
```

---

## 9. 다크 모드 색상 설계 팁

- 배경은 순수 검정(`#000000`)보다 **짙은 회색(`#121212`)** 이 눈이 편하고 그림자 표현이 가능합니다 (OLED 절전 목적이면 순검정도 선택)
- 라이트의 채도 높은 색을 그대로 쓰면 눈부시므로 **채도를 낮추고 밝게** (`primary`를 더 연한 톤으로)
- 글자 대비는 WCAG 기준(일반 텍스트 **4.5:1**)을 지키기
- 높이(Elevation)는 그림자 대신 **표면을 조금 더 밝게**해서 표현 (Material 방식)
- 그라데이션/반투명 오버레이는 다크에서 따로 확인

---

## 10. 테스트 방법

```
1) 에뮬레이터/기기: 설정 → 디스플레이 → 어두운 테마 토글
2) 개발자 옵션 → "다크 모드 강제 적용" (미지원 앱 확인용)
3) Android Studio 레이아웃 프리뷰 상단 → Night Mode 토글
4) Compose: @Preview(uiMode = Configuration.UI_MODE_NIGHT_YES)
```

```kotlin
@Preview(name = "Light")
@Preview(name = "Dark", uiMode = Configuration.UI_MODE_NIGHT_YES)
@Composable
fun ProfileCardPreview() = MyAppTheme { ProfileCard() }
```

화면별로 라이트/다크 스크린샷 테스트를 두면 하드코딩 색상으로 인한 회귀를 막을 수 있습니다.

---

## 11. 정리

- 다크 모드는 `values-night`, `drawable-night` 등에 **같은 이름의 리소스를 따로 정의**하면 시스템이 자동 선택
- 테마는 `DayNight` 계열을 부모로, 색상은 **하드코딩 금지 → 리소스/테마 속성(`?attr`)** 사용
- 앱 내 선택은 `AppCompatDelegate.setDefaultNightMode`, 기본은 **시스템 따르기**
- 아이콘은 틴트, 컬러 이미지는 night 리소스, selector도 테마 속성으로
- Compose는 `isSystemInDarkTheme()` + `lightColorScheme/darkColorScheme`, `@Preview(uiMode)`로 확인
