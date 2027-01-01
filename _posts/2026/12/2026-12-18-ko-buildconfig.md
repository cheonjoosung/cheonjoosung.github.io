---
title: (Android/Build) buildConfig 필드 활용 — API 키, 환경별 설정
tags: [ Android, Gradle ]
style: fill
color: dark
description: BuildConfig 필드와 resValue, manifestPlaceholders로 환경별 설정을 주입하는 방법과 local.properties, CI 환경 변수로 API 키를 관리하는 방법 그리고 APK 내 키 노출의 한계를 정리합니다.
---

---

## 1. BuildConfig란?

빌드할 때 Gradle이 **자동 생성하는 상수 클래스**입니다.

```java
public final class BuildConfig {
    public static final boolean DEBUG = true;
    public static final String APPLICATION_ID = "com.example.shop.dev";
    public static final String BUILD_TYPE = "debug";
    public static final String FLAVOR = "dev";
    // + 우리가 추가한 필드
}
```

AGP 8.0부터는 **기본적으로 꺼져 있어** 직접 켜야 합니다.

```kotlin
android {
    buildFeatures {
        buildConfig = true
    }
}
```

---

## 2. 환경별 필드 추가

```kotlin
android {
    productFlavors {
        create("dev") {
            dimension = "environment"
            // buildConfigField("타입", "이름", "값")  — 문자열은 따옴표까지 포함해야 함
            buildConfigField("String", "BASE_URL", "\"https://dev-api.example.com/\"")
            buildConfigField("boolean", "ENABLE_LOG", "true")
        }
        create("prod") {
            dimension = "environment"
            buildConfigField("String", "BASE_URL", "\"https://api.example.com/\"")
            buildConfigField("boolean", "ENABLE_LOG", "false")
        }
    }
}
```

```kotlin
// 코드에서 사용
val retrofit = Retrofit.Builder()
    .baseUrl(BuildConfig.BASE_URL)
    .build()

if (BuildConfig.ENABLE_LOG) {
    client.addInterceptor(HttpLoggingInterceptor().apply { level = HttpLoggingInterceptor.Level.BODY })
}
```

> `"\"https://...\""`처럼 **이스케이프된 따옴표**가 빠지면 생성된 코드가 `String BASE_URL = https://...;`가 되어 컴파일 오류가 납니다.

---

## 3. API 키를 소스에서 분리하기

키를 `build.gradle.kts`에 직접 쓰면 **Git에 그대로 올라갑니다.** `local.properties`에 두고 읽어옵니다.

```properties
# local.properties (.gitignore에 포함)
MAPS_API_KEY=AIza...
PAYMENT_CLIENT_KEY=test_ck_...
```

```kotlin
import java.util.Properties

val localProps = Properties().apply {
    val file = rootProject.file("local.properties")
    if (file.exists()) file.inputStream().use { load(it) }
}

// local.properties → 없으면 CI 환경 변수에서 읽기
fun secret(name: String): String =
    localProps.getProperty(name) ?: System.getenv(name) ?: ""

android {
    defaultConfig {
        buildConfigField("String", "PAYMENT_CLIENT_KEY", "\"${secret("PAYMENT_CLIENT_KEY")}\"")
    }
}
```

팀원을 위해 **키 이름만 있는 예시 파일**을 커밋해두면 좋습니다.

```properties
# local.properties.example
MAPS_API_KEY=
PAYMENT_CLIENT_KEY=
```

---

## 4. resValue와 manifestPlaceholders

코드가 아닌 **XML이나 Manifest**에서 값이 필요할 때 사용합니다.

```kotlin
productFlavors {
    create("dev") {
        dimension = "environment"
        resValue("string", "app_name", "Shop DEV")          // @string/app_name 생성
        manifestPlaceholders["deepLinkHost"] = "dev.example.com"
    }
}
```

```xml
<!-- AndroidManifest.xml : ${이름} 자리에 값이 치환됨 -->
<intent-filter android:autoVerify="true">
    <data android:scheme="https" android:host="${deepLinkHost}" />
</intent-filter>
```

| 방법 | 사용 위치 |
|------|-----------|
| `buildConfigField` | Kotlin/Java 코드 |
| `resValue` | 리소스 참조 (`@string/...`) |
| `manifestPlaceholders` | AndroidManifest |

> `resValue`로 만든 이름이 `strings.xml`에도 있으면 **중복 리소스 오류**가 납니다.

---

## 5. 버전 정보 자동화

```kotlin
defaultConfig {
    versionCode = System.getenv("GITHUB_RUN_NUMBER")?.toInt() ?: 1
    versionName = "2.3.0"
    buildConfigField("long", "BUILD_TIME", "${System.currentTimeMillis()}L")
}
```

> 빌드 시각처럼 **매번 바뀌는 값**은 증분 빌드와 캐시를 무효화합니다. release에서만 넣는 편이 좋습니다.

---

## 6. 중요 — BuildConfig는 비밀 저장소가 아닙니다

`local.properties`로 분리해도 **최종 APK 안에는 값이 문자열로 들어갑니다.** 디컴파일하면 볼 수 있고, R8 난독화도 문자열 값은 숨기지 않습니다.

```
local.properties  → Git 유출 방지 ✅
APK 디컴파일      → 막지 못함 ❌
```

| 키 종류 | 처리 |
|---------|------|
| 공개를 전제한 클라이언트 키 (Maps 등) | 앱에 포함하되 **패키지명/SHA-1 제한** |
| 서버 비밀 키 (결제 secret, 관리자 토큰) | **앱에 절대 넣지 않기** — 서버에서만 사용 |
| 사용자별 토큰 | 로그인 후 서버에서 발급, 암호화 저장 |

---

## 7. 주입해서 테스트하기 쉽게

`BuildConfig`를 코드 곳곳에서 직접 읽으면 테스트에서 바꿀 수 없습니다.

```kotlin
data class AppConfig(val baseUrl: String, val enableLog: Boolean)

@Module
@InstallIn(SingletonComponent::class)
object ConfigModule {
    @Provides
    fun provideConfig() = AppConfig(BuildConfig.BASE_URL, BuildConfig.ENABLE_LOG)
}
```

---

## 8. 정리

- AGP 8+에서는 `buildFeatures { buildConfig = true }` 필요
- 환경별 값은 `buildConfigField`, XML은 `resValue`, Manifest는 `manifestPlaceholders`
- 키는 `local.properties`/CI 환경 변수에서 읽어 **Git에 올리지 않기**
- 하지만 APK에 들어간 값은 **추출 가능** → 서버 비밀 키는 넣지 않기
- 설정 객체로 감싸 주입하면 테스트가 쉬워짐
