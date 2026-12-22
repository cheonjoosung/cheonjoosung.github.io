---
title: (Android/Security) Android Security — Root 감지 및 무결성 검증
tags: [ Android, Security ]
style: fill
color: dark
description: 루팅 기기와 앱 변조를 감지하는 기존 방식의 한계를 짚고, Play Integrity API로 기기와 앱 무결성을 서버에서 검증하는 흐름과 nonce 처리, 판정 결과 해석, 현실적인 대응 전략을 정리합니다.
---

---

## 1. 왜 Root 감지와 무결성 검증이 필요한가?

금융, 결제, 게임 앱은 다음 위협을 고려해야 합니다.

| 위협 | 예시 |
|------|------|
| **루팅 기기** | 다른 앱의 메모리/파일 접근, 앱 데이터 조작 |
| **앱 변조(리패키징)** | APK를 수정해 결제/광고 로직 우회 후 재배포 |
| **에뮬레이터/자동화** | 계정 대량 생성, 이벤트 어뷰징 |
| **후킹 도구** | Frida, Xposed로 런타임에 함수 가로채기 |

> 중요한 원칙: **클라이언트에서 한 검사는 우회될 수 있습니다.** 검사 결과를 신뢰하고 판단하는 것은 **서버**여야 합니다.

---

## 2. 전통적인 Root 감지 (로컬 검사)

```kotlin
object RootChecker {

    // 1) su 바이너리 존재 여부
    private val suPaths = listOf(
        "/system/bin/su", "/system/xbin/su", "/sbin/su",
        "/system/app/Superuser.apk", "/data/local/bin/su"
    )
    fun hasSuBinary() = suPaths.any { File(it).exists() }

    // 2) 빌드 태그에 test-keys (비공식 ROM)
    fun hasTestKeys() = Build.TAGS?.contains("test-keys") == true

    // 3) 루팅 관리 앱 설치 여부
    fun hasRootApps(context: Context): Boolean {
        val packages = listOf("com.topjohnwu.magisk", "eu.chainfire.supersu")
        return packages.any {
            try { context.packageManager.getPackageInfo(it, 0); true }
            catch (e: PackageManager.NameNotFoundException) { false }
        }
    }

    // 4) su 실행 가능 여부
    fun canExecuteSu(): Boolean = try {
        Runtime.getRuntime().exec(arrayOf("which", "su")).inputStream.bufferedReader().readLine() != null
    } catch (e: Exception) { false }

    fun isRooted(context: Context) =
        hasSuBinary() || hasTestKeys() || hasRootApps(context) || canExecuteSu()
}
```

### 한계

- Magisk의 **Zygisk/DenyList**는 특정 앱에서 루트를 **숨깁니다**
- 검사 함수 자체를 Frida로 `return false` 하도록 후킹하면 끝입니다
- 오탐: 커스텀 ROM을 쓰는 일반 사용자를 막을 수 있습니다

그래서 로컬 검사는 **보조 수단(가벼운 억제책)** 으로만 사용하고, 핵심은 아래의 서버 검증으로 둡니다.

---

## 3. Play Integrity API

Google Play가 **"이 요청이 정상 기기에서, 정상 설치된 원본 앱이 보냈는가"** 를 판정해 서명된 토큰으로 돌려줍니다.

```
앱                         Google Play 서비스              내 서버
 │ ① nonce 요청 ─────────────────────────────────────────▶│
 │◀──────────────────────────────── nonce(일회용 값) ───────│
 │ ② 무결성 토큰 요청(nonce) ▶│
 │◀── ③ 암호화된 토큰 ────────│
 │ ④ 토큰 전달 ──────────────────────────────────────────▶│
 │                                                        │ ⑤ Google 서버에 토큰 복호화 요청
 │                                                        │ ⑥ 판정 결과 확인 후 허용/거부
```

### 판정 항목

| 항목 | 의미 |
|------|------|
| `appRecognitionVerdict` | `PLAY_RECOGNIZED`: Play에 등록된 **원본 앱 바이너리** (변조 시 UNRECOGNIZED) |
| `deviceRecognitionVerdict` | `MEETS_DEVICE_INTEGRITY`: 정상 인증된 기기 / `MEETS_STRONG_INTEGRITY`: 최신 보안 패치 포함 |
| `appLicensingVerdict` | `LICENSED`: Play에서 구매/설치한 사용자 |
| `requestDetails.nonce` | 요청 시 보낸 nonce와 일치하는지 (재전송 공격 방지) |

---

## 4. 앱 코드

```kotlin
// implementation("com.google.android.play:integrity:1.4.0")
class IntegrityChecker(private val context: Context, private val api: AuthApi) {

    private val manager = IntegrityManagerFactory.create(context)

    suspend fun requestToken(): String {
        // ① 서버에서 일회용 nonce를 받아옴 (요청마다 새로 발급)
        val nonce = api.getNonce().nonce

        // ② 무결성 토큰 요청
        val response = manager.requestIntegrityToken(
            IntegrityTokenRequest.builder()
                .setNonce(nonce)                                   // Base64 URL-safe, 16~500바이트
                .setCloudProjectNumber(CLOUD_PROJECT_NUMBER)       // Google Cloud 프로젝트 번호
                .build()
        ).await()

        return response.token()                                    // ③ 이 토큰을 서버로 전달
    }
}

// 중요한 작업 직전에 검증 — 예: 로그인, 결제, 쿠폰 사용
suspend fun login(id: String, pw: String) {
    val token = integrityChecker.requestToken()
    api.login(LoginRequest(id, pw, integrityToken = token))
}
```

> 토큰은 **앱 시작 시 한 번**이 아니라 **민감한 요청마다** 새로 받아 서버로 보내야 합니다. 앱에서 "검증 통과" 값을 저장해두고 쓰면 의미가 없습니다.

---

## 5. 서버에서 해야 할 일

토큰은 암호화되어 있어 **앱에서는 내용을 볼 수 없고**, 서버가 Google API로 복호화합니다.

```
POST https://playintegrity.googleapis.com/v1/{packageName}:decodeIntegrityToken
Body: { "integrity_token": "<앱에서 받은 토큰>" }
```

복호화된 결과 예시:

```json
{
  "requestDetails": { "requestPackageName": "com.example.app", "nonce": "...", "timestampMillis": "..." },
  "appIntegrity": { "appRecognitionVerdict": "PLAY_RECOGNIZED", "certificateSha256Digest": ["..."] },
  "deviceIntegrity": { "deviceRecognitionVerdict": ["MEETS_DEVICE_INTEGRITY"] },
  "accountDetails": { "appLicensingVerdict": "LICENSED" }
}
```

### 서버 검증 체크리스트

1. `requestPackageName`이 내 패키지명인가
2. `nonce`가 **내가 발급한 값**과 일치하고 아직 사용하지 않았는가 (재사용 방지)
3. `timestampMillis`가 최근인가 (오래된 토큰 거부)
4. `certificateSha256Digest`가 내 앱 서명 키와 일치하는가
5. `deviceRecognitionVerdict`에 `MEETS_DEVICE_INTEGRITY`가 있는가

---

## 6. nonce의 역할

```
nonce가 없거나 고정값이면?
  → 공격자가 정상 기기에서 받은 토큰을 복사해 다른 환경에서 계속 재사용 (Replay Attack)

nonce를 요청 내용과 묶으면?
  → nonce = Base64( SHA256(사용자ID + 금액 + 서버가 준 랜덤값) )
  → 이 토큰은 "이 요청"에만 유효
```

결제처럼 중요한 요청은 **요청 내용의 해시를 nonce에 포함**해 변조를 막습니다.

---

## 7. 현실적인 대응 전략

판정이 실패했을 때 무조건 차단하면 정상 사용자가 피해를 봅니다. 위험도에 따라 단계적으로 대응하세요.

| 판정 결과 | 대응 예시 |
|-----------|-----------|
| 모두 통과 | 정상 처리 |
| 기기 무결성 실패 (루팅) | 일반 기능 허용, **결제/송금 같은 고위험 기능만 제한** |
| 앱 UNRECOGNIZED (변조) | 로그인 차단 + 스토어 설치 안내 |
| 토큰 요청 자체 실패 | 일시 오류(네트워크, Play 서비스 없음) → 재시도, 낮은 한도로 허용 등 정책 결정 |

보조 방어책:

- **R8 난독화**, 문자열/키 하드코딩 금지 (키는 서버에서 발급)
- 디버거/후킹 탐지는 **억제책**일 뿐 완벽하지 않다는 점을 인정
- 서버 측 이상 행동 탐지(짧은 시간 대량 요청, 비정상 패턴)와 병행

---

## 8. 정리

- 클라이언트 로컬 Root 검사는 **우회가 쉬워** 보조 수단으로만 사용
- **Play Integrity API**로 기기/앱 무결성을 **서버에서** 검증
- 요청마다 **일회용 nonce**를 사용하고 서버에서 nonce, 패키지명, 서명 해시, 시간을 확인
- 판정 실패 시 전면 차단보다 **위험도별 단계적 대응**
- 보안은 한 가지 방법이 아니라 **난독화 + 서버 검증 + 이상 탐지**의 조합
