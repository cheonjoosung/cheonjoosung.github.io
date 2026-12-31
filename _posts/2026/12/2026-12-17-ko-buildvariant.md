---
title: (Android/Build) Build Variant — productFlavor로 환경 분리
tags: [ Android, Gradle ]
style: fill
color: dark
description: Gradle의 buildTypes와 productFlavors로 개발, 스테이징, 운영 환경을 분리하는 방법과 flavorDimensions, 소스셋, 리소스 덮어쓰기, Variant 필터링까지 정리합니다.
---

---

## 1. Build Variant란?

**빌드 타입(buildTypes)** 과 **제품 플레이버(productFlavors)** 를 조합해 만들어지는 빌드 결과물의 종류입니다.

```
flavor(환경)  ×  buildType(빌드 방식)  =  Variant
  dev              debug                  devDebug
  dev              release                devRelease
  prod             debug                  prodDebug
  prod             release                prodRelease
```

| 구분 | 질문 | 예시 |
|------|------|------|
| `buildTypes` | **어떻게** 빌드하나? | debug, release (난독화, 서명, 디버깅) |
| `productFlavors` | **무엇을** 빌드하나? | dev/staging/prod, free/paid |

---

## 2. 환경 분리 설정

```kotlin
// app/build.gradle.kts
android {
    defaultConfig {
        applicationId = "com.example.shop"
    }

    buildTypes {
        debug {
            isDebuggable = true
        }
        release {
            isMinifyEnabled = true
            isShrinkResources = true
        }
    }

    flavorDimensions += "environment"          // 플레이버를 묶는 차원 (필수)

    productFlavors {
        create("dev") {
            dimension = "environment"
            applicationIdSuffix = ".dev"        // com.example.shop.dev → 운영 앱과 동시 설치
            versionNameSuffix = "-dev"
        }
        create("staging") {
            dimension = "environment"
            applicationIdSuffix = ".staging"
            versionNameSuffix = "-staging"
        }
        create("prod") {
            dimension = "environment"           // 운영은 접미사 없음
        }
    }
}
```

```bash
./gradlew assembleDevDebug        # dev + debug
./gradlew bundleProdRelease       # prod + release (스토어 업로드용)
```

Android Studio에서는 **Build Variants** 창에서 현재 작업할 Variant를 선택합니다.

---

## 3. 소스셋 — Variant별로 코드와 리소스 분리

폴더 이름만 맞추면 Gradle이 자동으로 합쳐줍니다.

```
app/src/
 ├─ main/            ← 공통 코드와 리소스
 ├─ dev/             ← dev 플레이버 전용
 │   ├─ res/values/strings.xml      (앱 이름: "Shop DEV")
 │   └─ java/.../Environment.kt
 ├─ prod/
 │   └─ java/.../Environment.kt     ← 같은 클래스를 다르게 구현
 ├─ debug/           ← debug 빌드타입 전용
 └─ devDebug/        ← 특정 Variant 전용
```

### 병합 우선순위

```
Variant(devDebug) > buildType(debug) > flavor(dev) > main
```

```xml
<!-- src/dev/res/values/strings.xml — main의 app_name을 덮어씀 -->
<resources>
    <string name="app_name">Shop DEV</string>
</resources>
```

> **리소스는 덮어쓰기가 되지만, Java/Kotlin 클래스는 안 됩니다.** `main`과 `dev`에 같은 이름의 클래스가 있으면 중복 오류가 납니다. 환경별 클래스는 `main`에 두지 말고 **모든 플레이버 폴더에 각각** 만들어야 합니다.

```kotlin
// src/dev/java/com/example/shop/Environment.kt
object Environment {
    const val NAME = "DEV"
    fun installDebugTools(app: Application) { /* 개발 도구 초기화 */ }
}

// src/prod/java/com/example/shop/Environment.kt
object Environment {
    const val NAME = "PROD"
    fun installDebugTools(app: Application) = Unit      // 운영에서는 아무것도 안 함
}
```

---

## 4. 플레이버 전용 의존성

```kotlin
dependencies {
    implementation("com.squareup.retrofit2:retrofit:2.11.0")        // 모든 Variant

    debugImplementation("com.squareup.leakcanary:leakcanary-android:2.14")
    "devImplementation"("com.github.chuckerteam.chucker:library:4.0.0")   // dev 전용 네트워크 로그
}
```

---

## 5. 여러 차원 조합

환경과 요금제처럼 **서로 독립적인 구분**이 있으면 차원을 늘립니다.

```kotlin
flavorDimensions += listOf("environment", "tier")

productFlavors {
    create("dev")  { dimension = "environment" }
    create("prod") { dimension = "environment" }
    create("free") { dimension = "tier" }
    create("paid") { dimension = "tier" }
}
// 결과: devFreeDebug, devPaidDebug, prodFreeRelease ... (2 × 2 × 2 = 8개)
```

차원이 늘면 Variant가 **곱으로 증가**해 빌드와 관리 부담이 커집니다.

---

## 6. 필요 없는 Variant 제거

```kotlin
androidComponents {
    beforeVariants { variant ->
        val env = variant.productFlavors.firstOrNull { it.first == "environment" }?.second
        // dev 환경의 release 빌드는 사용하지 않음
        if (env == "dev" && variant.buildType == "release") {
            variant.enable = false
        }
    }
}
```

---

## 7. Firebase 설정 파일 분리

`applicationId`가 다르면 Firebase에도 앱을 각각 등록하고 설정 파일을 플레이버 폴더에 둡니다.

```
app/src/dev/google-services.json
app/src/staging/google-services.json
app/src/prod/google-services.json
```

---

## 8. 정리

- **Variant = productFlavor × buildType**
- 환경(dev/staging/prod)은 `productFlavors`, 빌드 방식(debug/release)은 `buildTypes`
- `applicationIdSuffix`로 한 기기에 여러 환경을 동시 설치
- 소스셋 폴더로 리소스/코드/설정 파일 분리 (클래스는 덮어쓰기 불가)
- 차원이 늘면 Variant가 급증하므로 `beforeVariants`로 정리
