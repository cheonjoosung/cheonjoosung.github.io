---
title: (Android/Performance) Android Baseline Profiles — 앱 시작 속도 최적화
tags: [ Android, Performance ]
style: fill
color: dark
description: Baseline Profile로 앱 첫 실행의 JIT 컴파일 지연을 줄이는 원리와 Macrobenchmark 모듈로 프로파일을 생성하는 방법, 적용 확인과 성능 측정, CI 갱신 방법을 정리합니다.
---

---

## 1. 왜 첫 실행이 느린가?

안드로이드는 앱 코드를 **ART**가 실행합니다. 앱을 막 설치했거나 업데이트한 직후에는 대부분의 코드가 **미리 컴파일되어 있지 않아** 인터프리터/JIT으로 느리게 실행됩니다.

```
설치 직후:  바이트코드 → 인터프리터/JIT (느림) → 자주 쓰는 코드는 점차 컴파일
며칠 후:    자주 쓰는 코드가 AOT 컴파일되어 빠름

Baseline Profile 사용:
설치 시점에 "이 코드들은 미리 컴파일해둬" 라고 알려줌 → 첫 실행부터 빠름
```

| 항목 | 효과 (구글 사례 기준 일반적인 범위) |
|------|--------------------------------------|
| 앱 시작 시간 | 약 **20~30%** 단축 |
| 첫 화면 스크롤/애니메이션 | 프레임 드롭 감소 (Jank 개선) |
| 적용 대상 | Android 7(API 24) 이상 (Play 스토어 설치 시 사전 컴파일) |

---

## 2. Baseline Profile이란?

앱 안에 포함되는 **`baseline-prof.txt`** 파일로, **미리 컴파일할 클래스/메서드 목록**입니다.

```
HSPLcom/example/app/MainActivity;->onCreate(Landroid/os/Bundle;)V
HSPLcom/example/app/ui/HomeScreenKt;->HomeScreen(...)V
Lcom/example/app/ui/HomeViewModel;
```

- `H`(hot), `S`(startup), `P`(post startup) 플래그로 메서드의 중요도를 표시
- 개발자가 직접 쓰지 않고 **테스트를 실행해 자동 생성**합니다

---

## 3. 모듈 생성

Android Studio에서 **File → New → Module → Baseline Profile Generator**를 선택하면 `:baselineprofile` 모듈이 만들어지고 Gradle 설정도 자동으로 구성됩니다.

```
프로젝트
 ├─ app/                    ← Baseline Profile 플러그인 적용
 └─ baselineprofile/        ← 프로파일 생성 + 벤치마크 테스트 모듈
```

```kotlin
// app/build.gradle.kts
plugins {
    id("androidx.baselineprofile")
}

dependencies {
    implementation("androidx.profileinstaller:profileinstaller:1.4.1")   // 설치 시 프로파일 적용
    baselineProfile(project(":baselineprofile"))                         // 생성 결과를 앱에 포함
}
```

---

## 4. 프로파일 생성 시나리오 작성

**사용자가 실제로 가장 많이 쓰는 흐름**을 UI Automator로 실행하면, 그때 호출된 코드가 프로파일에 기록됩니다.

```kotlin
@RunWith(AndroidJUnit4::class)
class BaselineProfileGenerator {

    @get:Rule
    val rule = BaselineProfileRule()

    @Test
    fun generate() = rule.collect(
        packageName = "com.example.app",
        includeInStartupProfile = true          // 시작 프로파일 포함 (시작 속도 개선)
    ) {
        // 1) 앱 시작 (Cold Start)
        pressHome()
        startActivityAndWait()

        // 2) 핵심 사용자 흐름 — 자주 쓰는 화면
        device.wait(Until.hasObject(By.res("feed_list")), 5_000)
        val list = device.findObject(By.res("feed_list"))
        list.setGestureMargin(device.displayWidth / 5)
        list.fling(Direction.DOWN)                         // 스크롤 코드도 포함시키기
        device.waitForIdle()

        // 3) 상세 화면 진입
        device.findObject(By.res("feed_item")).click()
        device.wait(Until.hasObject(By.res("detail_title")), 3_000)
    }
}
```

> 시나리오에 **포함되지 않은 코드는 프로파일에 들어가지 않습니다.** 시작, 메인 화면 스크롤, 주요 화면 전환처럼 "사용자가 처음 1~2분 안에 하는 일"을 중심으로 구성하세요.

Compose 앱에서는 `Modifier.testTag`를 `semantics { testTagsAsResourceId = true }`와 함께 설정하면 `By.res("태그")`로 요소를 찾을 수 있습니다.

---

## 5. 프로파일 생성 실행

```bash
# 실기기 또는 userdebug 에뮬레이터 필요 (API 28+, 실기기 권장)
./gradlew :app:generateBaselineProfile
```

완료되면 `app/src/main/generated/baselineProfiles/baseline-prof.txt`가 만들어지고, release 빌드에 자동으로 포함됩니다.

| 환경 | 주의 |
|------|------|
| 에뮬레이터 | **루팅 가능한(userdebug) 이미지**에서만 생성 가능, Google Play 이미지는 불가 |
| 실기기 | 개발자 옵션에서 USB 디버깅 켜고 **개발자용 기기 사용** 권장 |
| 빌드 | `nonMinifiedRelease`(난독화 안 된 릴리즈) 빌드로 실행됨 |

---

## 6. 효과 측정 — Macrobenchmark

프로파일을 적용했을 때와 아닐 때의 **시작 시간**을 비교합니다.

```kotlin
@RunWith(AndroidJUnit4::class)
class StartupBenchmark {

    @get:Rule
    val rule = MacrobenchmarkRule()

    @Test
    fun startupNoCompilation() = benchmark(CompilationMode.None())          // 프로파일 없음

    @Test
    fun startupBaselineProfile() = benchmark(CompilationMode.Partial())     // Baseline Profile 적용

    private fun benchmark(compilationMode: CompilationMode) = rule.measureRepeated(
        packageName = "com.example.app",
        metrics = listOf(StartupTimingMetric()),
        compilationMode = compilationMode,
        iterations = 10,                                  // 반복해서 중앙값 확인
        startupMode = StartupMode.COLD
    ) {
        pressHome()
        startActivityAndWait()
    }
}
```

결과 예시:

```
startupNoCompilation       timeToInitialDisplayMs   min 640,  median 702,  max 780
startupBaselineProfile     timeToInitialDisplayMs   min 470,  median 512,  max 561   ← 약 27% 개선
```

> 벤치마크는 **반드시 실기기**에서, 가능하면 충전/발열 상태가 일정한 환경에서 측정하세요. 에뮬레이터 수치는 신뢰할 수 없습니다.

---

## 7. 적용 확인

```bash
# 설치된 앱의 컴파일 상태 확인
adb shell dumpsys package dexopt | grep -A 3 "com.example.app"
#   status=speed-profile  ← 프로파일 기반 컴파일 적용됨
```

- Play 스토어 배포 시 **Cloud Profile**과 합쳐져 최적화됩니다
- 사이드로드 설치 시에는 `profileinstaller` 라이브러리가 앱 시작 후 백그라운드에서 프로파일을 적용합니다

---

## 8. 운영 팁

- **릴리즈마다 갱신**: 코드가 바뀌면 메서드 시그니처가 달라져 오래된 프로파일은 효과가 줄어듭니다. CI에서 릴리즈 브랜치마다 재생성하세요
- 라이브러리도 프로파일을 제공합니다 (Compose, Room, Coil 등은 자체 프로파일 포함)
- 프로파일 크기가 커져도 앱 크기 영향은 작지만, **너무 많은 코드를 포함하면** 오히려 설치 시 컴파일 부담이 늘 수 있습니다 — 핵심 흐름만 담기
- 시작 속도 외에 **스크롤 Jank**도 `FrameTimingMetric`으로 측정 가능

```kotlin
metrics = listOf(StartupTimingMetric(), FrameTimingMetric())
```

---

## 9. 정리

- 설치 직후에는 코드가 컴파일되어 있지 않아 느리고, **Baseline Profile**은 핵심 코드를 **설치 시점에 미리 컴파일**
- `:baselineprofile` 모듈에서 **사용자 흐름 테스트**를 실행하면 프로파일이 자동 생성
- `profileinstaller` + 플러그인으로 앱에 포함, 효과는 **Macrobenchmark**(실기기)로 수치 확인
- 릴리즈마다 갱신하고, 핵심 시나리오(시작, 주요 스크롤/전환) 위주로 구성
