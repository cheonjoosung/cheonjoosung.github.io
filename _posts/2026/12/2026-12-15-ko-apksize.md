---
title: (Android/Performance) APK 크기 줄이기 — R8, 리소스 최적화, App Bundle
tags: [ Android, Performance ]
style: fill
color: dark
description: 앱 크기가 설치 전환율에 미치는 영향과 APK Analyzer로 용량을 분석하는 방법, R8 코드 축소, 리소스 축소, 이미지와 폰트 최적화, App Bundle과 Dynamic Feature로 다운로드 크기를 줄이는 방법을 정리합니다.
---

---

## 1. 왜 앱 크기가 중요한가?

앱이 클수록 **다운로드 전환율이 떨어지고**, 저사양 기기와 저용량 환경에서 설치/업데이트 실패가 늘어납니다.

```
APK/AAB 크기      ← 개발자가 올리는 파일
다운로드 크기      ← 사용자가 실제 내려받는 압축 크기 (Play 스토어에 표시)
설치 크기         ← 기기에서 차지하는 용량
```

> Play 스토어 기준으로 **AAB 업로드 한도는 200MB**(압축 다운로드 크기)이며, 용량이 작을수록 설치 이탈이 줄어듭니다.

---

## 2. 먼저 분석하기 — APK Analyzer

줄이기 전에 **무엇이 큰지**부터 확인합니다.

```
Android Studio → Build → Analyze APK... → APK/AAB 선택
```

| 확인 항목 | 보는 법 |
|-----------|---------|
| `classes.dex` | 코드 크기 (메서드 수, 라이브러리별) |
| `res/`, `resources.arsc` | 이미지, 레이아웃 |
| `lib/` | 네이티브 라이브러리 (ABI별: arm64-v8a, armeabi-v7a, x86...) |
| `assets/` | 폰트, JSON, 모델 파일 |

```bash
# 두 버전의 크기 비교 (어떤 변경이 크기를 늘렸는지)
# Android Studio에서 APK Analyzer → Compare with previous APK...
```

**보통 큰 비중을 차지하는 것은 이미지/네이티브 라이브러리/불필요한 라이브러리**입니다. 감으로 줄이지 말고 상위 항목부터 처리하세요.

---

## 3. R8 — 코드 축소, 난독화, 최적화

```kotlin
android {
    buildTypes {
        release {
            isMinifyEnabled = true              // R8: 미사용 코드 제거 + 난독화 + 최적화
            isShrinkResources = true            // 미사용 리소스 제거 (minify 활성화 필요)
            proguardFiles(
                getDefaultProguardFile("proguard-android-optimize.txt"),
                "proguard-rules.pro"
            )
        }
    }
}
```

| 기능 | 효과 |
|------|------|
| Shrinking | 호출되지 않는 클래스/메서드/필드 제거 |
| Optimization | 인라인화, 불필요한 코드 제거 |
| Obfuscation | 이름을 `a.b.c`로 줄여 크기 감소 + 분석 어렵게 |
| Resource Shrinking | 코드에서 참조하지 않는 리소스 제거 |

### 규칙 작성 (keep)

R8은 리플렉션으로 접근하는 코드를 알 수 없어 **필요한 것을 지워버릴 수 있습니다.** 이때 keep 규칙을 추가합니다.

```pro
# proguard-rules.pro

# JSON 직렬화 모델 (Gson 등 리플렉션 사용)
-keep class com.example.app.data.model.** { *; }

# 필드 이름이 JSON 키와 매칭되어야 하는 경우
-keepclassmembers class com.example.app.data.model.** {
    @com.google.gson.annotations.SerializedName <fields>;
}

# 스택트레이스 복원을 위한 줄 번호 유지
-keepattributes SourceFile,LineNumberTable
```

> keep 규칙을 `-keep class com.example.** { *; }`처럼 **넓게 잡으면 축소 효과가 사라집니다.** 필요한 패키지만 좁게 지정하세요. 대부분의 최신 라이브러리(Retrofit, Room, Hilt, kotlinx.serialization)는 자체 규칙을 포함합니다.

### 문제 확인

```bash
# 어떤 클래스가 제거/유지되었는지
app/build/outputs/mapping/release/usage.txt    # 제거된 코드
app/build/outputs/mapping/release/seeds.txt    # keep으로 유지된 코드
app/build/outputs/mapping/release/mapping.txt  # 난독화 매핑 (Crashlytics에 업로드)
```

R8 적용 후에는 **release 빌드로 전체 기능을 테스트**하세요. 리플렉션 관련 크래시가 이 단계에서 드러납니다.

---

## 4. 리소스 최적화

### 4-1. 이미지

| 방법 | 설명 |
|------|------|
| **WebP 사용** | PNG 대비 약 25~35% 작음 (Android Studio: 우클릭 → Convert to WebP) |
| **VectorDrawable** | 아이콘은 PNG 여러 해상도 대신 벡터 하나 |
| 큰 원본 제거 | 필요 이상의 고해상도 이미지를 번들에 넣지 않기 |
| 서버에서 받기 | 큰 이미지는 앱에 넣지 않고 네트워크로 로드 |

```kotlin
// build.gradle.kts — 해상도별 폴더 정리 (필요한 언어/밀도만)
android {
    defaultConfig {
        resourceConfigurations += listOf("ko", "en")        // 사용하는 언어만 포함 (라이브러리의 불필요한 번역 제거)
    }
}
```

> AAB로 배포하면 Play가 **기기 해상도/언어에 맞는 리소스만** 내려주므로 `resourceConfigurations`와 밀도별 분리 효과는 AAB에서 자동으로 적용됩니다.

### 4-2. 사용하지 않는 리소스 찾기

```
Android Studio → Refactor → Remove Unused Resources...
또는 Analyze → Run Inspection by Name → "Unused resources"
```

### 4-3. 폰트, 사운드, 애니메이션

- 폰트는 **필요한 굵기만** 포함 (Regular, Bold만 있으면 되는데 9종을 넣지 않기)
- Lottie JSON, 효과음 등 큰 에셋을 점검하고 압축 포맷 사용

---

## 5. 라이브러리 다이어트

```
APK Analyzer → classes.dex → 패키지별 크기 확인
```

| 점검 | 조치 |
|------|------|
| 같은 기능의 중복 라이브러리 | 하나로 통합 (이미지 로더 Glide + Coil 등) |
| 일부 기능만 쓰는 큰 라이브러리 | 가벼운 대안이나 직접 구현 |
| Google Play Services 전체 | 필요한 모듈만 개별 의존성으로 |
| 사용하지 않는 의존성 | `./gradlew dependencies`로 확인 후 제거 |
| 네이티브 라이브러리 ABI | 지원 ABI 정리 (아래 참고) |

```kotlin
// APK로 배포할 때(AAB가 아닐 때) ABI 필터
android {
    defaultConfig {
        ndk { abiFilters += listOf("arm64-v8a", "armeabi-v7a") }   // x86 제외
    }
}
```

---

## 6. App Bundle (AAB) — 가장 큰 효과

**AAB**를 업로드하면 Play가 각 사용자 기기에 **필요한 부분만 조합한 APK**를 만들어 전달합니다.

```
APK 한 개 (모든 해상도/언어/ABI 포함)
   vs
AAB → 사용자 기기: xxhdpi + 한국어 + arm64-v8a 만 다운로드
```

```bash
./gradlew bundleRelease      # app/build/outputs/bundle/release/app-release.aab
```

```kotlin
android {
    bundle {
        language { enableSplit = true }     // 언어별 분리 (기본 true)
        density  { enableSplit = true }     // 해상도별 분리
        abi      { enableSplit = true }     // ABI별 분리
    }
}
```

> 2021년 8월 이후 신규 앱은 **AAB 업로드가 필수**입니다. 일반적으로 APK 대비 **다운로드 크기가 15~30% 감소**합니다.

---

## 7. Dynamic Feature — 필요할 때 다운로드

모든 사용자가 쓰지 않는 기능을 별도 모듈로 분리해 **설치 후 필요할 때 내려받습니다.**

```kotlin
// :feature_ar 모듈을 dynamic-feature로 구성
// 요청 시 설치
val manager = SplitInstallManagerFactory.create(context)
val request = SplitInstallRequest.newBuilder().addModule("feature_ar").build()

manager.startInstall(request)
    .addOnSuccessListener { /* 설치 시작됨 */ }
    .addOnFailureListener { /* 실패 처리 */ }

manager.registerListener { state ->
    if (state.status() == SplitInstallSessionStatus.INSTALLED) openArScreen()
}
```

AR, 고객센터 챗봇, 특정 지역 전용 기능처럼 **사용 비율이 낮고 용량이 큰 기능**에 적합합니다.

---

## 8. 크기 모니터링

```bash
# CI에서 AAB 크기를 기록해 PR마다 증가량을 확인
ls -l app/build/outputs/bundle/release/app-release.aab
```

- 릴리즈마다 **크기 추이를 기록**하고 급증하면 원인(새 라이브러리, 큰 에셋)을 즉시 확인
- Play Console → **앱 크기** 보고서에서 기기별 다운로드 크기 확인

---

## 9. 체크리스트

| 순서 | 작업 | 기대 효과 |
|------|------|-----------|
| 1 | APK Analyzer로 분석 | 대상 파악 |
| 2 | **AAB로 배포** | 큼 |
| 3 | **R8 + 리소스 축소** 활성화 | 큼 |
| 4 | 이미지 WebP/Vector 변환, 큰 원본 제거 | 중~큼 |
| 5 | 불필요한 라이브러리/ABI/언어 제거 | 중 |
| 6 | Dynamic Feature로 선택 기능 분리 | 상황에 따라 큼 |

---

## 10. 정리

- 앱 크기는 **다운로드 전환율**에 영향, 줄이기 전에 **APK Analyzer로 측정**
- `isMinifyEnabled` + `isShrinkResources`로 **R8 축소**, keep 규칙은 좁게
- 이미지는 **WebP/Vector**, 사용하지 않는 리소스/언어/라이브러리 제거
- **App Bundle**로 기기별 맞춤 다운로드, 큰 기능은 **Dynamic Feature**로 분리
- 릴리즈 빌드 전체 기능 테스트와 크기 추이 모니터링
