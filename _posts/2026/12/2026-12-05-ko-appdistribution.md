---
title: (Android/Firebase) Firebase App Distribution — 테스트 배포 자동화
tags: [ Android, Firebase, CI ]
style: fill
color: dark
description: Firebase App Distribution으로 QA와 테스터에게 APK/AAB를 배포하는 방법과 Gradle 플러그인 설정, 테스터 그룹, 릴리즈 노트, GitHub Actions 자동 배포, 인앱 새 버전 알림을 정리합니다.
---

---

## 1. App Distribution이란?

개발 중인 앱을 **스토어 심사 없이** 테스터에게 빠르게 배포하는 Firebase 서비스입니다.

```
개발자/CI ──업로드──▶ App Distribution ──이메일 초대──▶ 테스터
                                                     └ 테스터 앱(App Tester)에서 설치
```

| 비교 | App Distribution | Play 내부 테스트 |
|------|------------------|------------------|
| 심사 | 없음 | 없음 (내부 테스트) |
| 파일 | APK, AAB | AAB |
| 디버그 빌드 배포 | **가능** | 불가 (서명 키 제약) |
| 테스터 | 이메일 초대 | Play 계정 등록 |
| 용도 | 개발 중 QA, 기획/디자인 확인 | 출시 직전 검증 |

---

## 2. 수동 업로드

1. Firebase 콘솔 → **App Distribution** → 시작하기
2. APK 또는 AAB를 드래그해 업로드
3. 테스터 이메일 또는 그룹 선택, 릴리즈 노트 작성 → 배포

> AAB 배포를 쓰려면 Firebase 프로젝트를 **Google Play 계정과 연결**해야 합니다. 개발 중에는 APK가 간편합니다.

---

## 3. Gradle 플러그인으로 업로드

```kotlin
// 프로젝트 수준 build.gradle.kts
plugins {
    id("com.google.firebase.appdistribution") version "5.0.0" apply false
}
```

```kotlin
// 앱 수준 build.gradle.kts
plugins {
    id("com.android.application")
    id("com.google.gms.google-services")
    id("com.google.firebase.appdistribution")
}

android {
    buildTypes {
        create("qa") {
            initWith(getByName("debug"))
            applicationIdSuffix = ".qa"                     // 운영 앱과 동시 설치 가능
            versionNameSuffix = "-qa"

            firebaseAppDistribution {
                artifactType = "APK"
                groups = "qa-team, designers"               // 콘솔에서 만든 테스터 그룹 별칭
                releaseNotesFile = "release-notes.txt"      // 또는 releaseNotes = "..."
            }
        }
    }
}
```

```bash
# 빌드 후 업로드
./gradlew assembleQa appDistributionUploadQa
```

- 태스크 이름은 `appDistributionUpload<빌드타입/Variant>` 형태입니다
- 인증은 로컬에서는 `firebase login`, CI에서는 **서비스 계정 키**를 사용합니다

---

## 4. 테스터 관리

| 개념 | 설명 |
|------|------|
| 테스터 | 이메일로 초대받은 사용자 |
| 그룹 | QA팀, 기획팀처럼 묶어서 관리 (별칭으로 지정) |
| 초대 링크 | 링크로 누구나 테스터 등록 (인원 제한 가능) |

테스터는 이메일의 초대를 수락한 뒤 **App Tester 앱**(또는 웹)에서 빌드를 설치합니다. 처음 한 번은 "출처를 알 수 없는 앱 설치" 허용이 필요합니다.

---

## 5. 릴리즈 노트 자동 생성

테스터가 "이 빌드에서 뭘 확인해야 하지?"를 알 수 있도록 릴리즈 노트를 남깁니다.

```bash
# 최근 커밋 메시지를 릴리즈 노트로
git log -10 --pretty=format:"- %s" > app/release-notes.txt
```

```kotlin
firebaseAppDistribution {
    releaseNotes = "브랜치: ${System.getenv("GITHUB_REF_NAME") ?: "local"}\n" +
        file("release-notes.txt").readText()
}
```

---

## 6. GitHub Actions로 자동 배포

`develop` 브랜치에 머지될 때마다 QA 빌드를 자동 배포하는 예시입니다.

{% raw %}
```yaml
# .github/workflows/qa-distribution.yml
name: QA Distribution

on:
  push:
    branches: [ develop ]

jobs:
  distribute:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 20                       # 릴리즈 노트용 커밋 기록

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17

      - name: google-services.json 복원
        run: echo '${{ secrets.GOOGLE_SERVICES_JSON }}' > app/google-services.json

      - name: 서비스 계정 키 복원
        run: echo '${{ secrets.FIREBASE_SERVICE_ACCOUNT }}' > firebase-sa.json

      - name: 릴리즈 노트 생성
        run: git log -10 --pretty=format:"- %s" > app/release-notes.txt

      - name: 빌드 및 업로드
        env:
          GOOGLE_APPLICATION_CREDENTIALS: ${{ github.workspace }}/firebase-sa.json
        run: ./gradlew assembleQa appDistributionUploadQa
```
{% endraw %}

- **서비스 계정**: Google Cloud 콘솔에서 `Firebase App Distribution Admin` 역할로 생성 후 JSON 키를 GitHub Secrets에 저장
- `GOOGLE_APPLICATION_CREDENTIALS` 환경 변수만 지정하면 플러그인이 자동으로 인증합니다

> 키 파일, `google-services.json`, 서명 키는 저장소에 커밋하지 말고 **Secrets**로 관리하세요.

---

## 7. 인앱 새 버전 알림 (SDK)

테스터가 오래된 빌드를 계속 쓰지 않도록, 앱 안에서 새 빌드를 알려줄 수 있습니다.

```kotlin
// QA 빌드에만 포함 — 운영 빌드에 넣으면 안 됨
dependencies {
    "qaImplementation"("com.google.firebase:firebase-appdistribution:16.0.0-beta14")
}
```

```kotlin
// QA 빌드의 시작 화면에서
Firebase.appDistribution.updateIfNewReleaseAvailable()
    .addOnProgressListener { progress ->
        // 다운로드 진행 상태 표시
    }
    .addOnFailureListener { e ->
        Log.w("AppDist", "업데이트 확인 실패", e)
    }
```

`updateIfNewReleaseAvailable()`은 테스터 로그인 → 새 버전 확인 → 다운로드/설치 안내까지 처리합니다.

> 이 SDK는 **스토어 정책상 운영 빌드에 포함하면 안 됩니다.** 빌드 타입별 의존성(`qaImplementation`)으로 분리하세요.

---

## 8. 운영 팁

- 빌드 타입/플레이버별로 `applicationIdSuffix`를 다르게 해 **운영 앱과 함께 설치**
- 앱 아이콘이나 이름에 `QA` 표시를 넣어 테스터가 헷갈리지 않게 하기
- Crashlytics와 함께 사용하면 테스트 빌드 크래시도 버전별로 추적 가능
- 빌드 번호는 CI의 실행 번호(`GITHUB_RUN_NUMBER`)로 자동 증가시키면 편리합니다

```kotlin
defaultConfig {
    versionCode = System.getenv("GITHUB_RUN_NUMBER")?.toInt() ?: 1
}
```

---

## 9. 정리

- App Distribution은 **심사 없이** 테스터에게 APK/AAB를 배포 (디버그 빌드도 가능)
- Gradle 플러그인의 `appDistributionUpload<Variant>` 태스크로 업로드
- 테스터는 **그룹**으로 관리하고 릴리즈 노트로 변경사항 전달
- GitHub Actions + 서비스 계정으로 브랜치 머지 시 **자동 배포**
- 인앱 업데이트 SDK는 QA 빌드에만 포함
