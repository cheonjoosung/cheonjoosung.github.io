---
title: (Android/Security) EncryptedSharedPreferences — 민감 데이터 암호화
tags: [ Android, Security ]
style: fill
color: dark
description: SharedPreferences에 저장한 토큰과 개인정보를 Android Keystore 기반 EncryptedSharedPreferences로 암호화하는 방법과 MasterKey 설정, 마이그레이션, 대안인 DataStore와 Tink 사용법을 정리합니다.
---

---

## 1. 왜 암호화가 필요한가?

일반 `SharedPreferences`는 앱 전용 폴더에 **평문 XML**로 저장됩니다.

```
/data/data/com.example.app/shared_prefs/auth.xml

<string name="access_token">eyJhbGciOiJIUzI1NiJ9...</string>   ← 그대로 보임
```

일반 사용자는 접근할 수 없지만 **루팅된 기기, 백업 추출, 디버그 빌드**에서는 읽힐 수 있습니다. 토큰, 비밀번호 해시, 개인정보는 암호화해서 저장해야 합니다.

---

## 2. EncryptedSharedPreferences 구조

```
앱 코드 → EncryptedSharedPreferences → (키/값을 AES로 암호화) → 파일
                  ▲
          MasterKey (Android Keystore에 보관, 앱이 키 값을 직접 볼 수 없음)
```

| 대상 | 암호화 방식 |
|------|-------------|
| 키(key 이름) | AES-256-SIV (결정적 암호화) |
| 값(value) | AES-256-GCM |
| 마스터 키 | Android Keystore (하드웨어 보호 지원 기기에서는 TEE/StrongBox) |

> 사용법은 일반 SharedPreferences와 **동일**해서 기존 코드를 거의 바꾸지 않고 적용할 수 있습니다.

---

## 3. 의존성과 생성

```kotlin
dependencies {
    implementation("androidx.security:security-crypto:1.1.0-alpha06")
}
```

```kotlin
fun createSecurePrefs(context: Context): SharedPreferences {
    // 1) 마스터 키 생성 (이미 있으면 재사용)
    val masterKey = MasterKey.Builder(context)
        .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
        .build()

    // 2) 암호화된 SharedPreferences 생성
    return EncryptedSharedPreferences.create(
        context,
        "secure_prefs",                                                    // 파일 이름
        masterKey,
        EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,     // 키 암호화
        EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM    // 값 암호화
    )
}
```

---

## 4. 사용 — 기존 방식과 동일

```kotlin
class TokenStorage(context: Context) {
    private val prefs = createSecurePrefs(context)

    var accessToken: String?
        get() = prefs.getString("access_token", null)
        set(value) = prefs.edit { putString("access_token", value) }     // core-ktx의 edit 확장

    fun clear() = prefs.edit { clear() }
}
```

실제 파일에는 키와 값이 모두 알아볼 수 없는 문자열로 저장됩니다.

---

## 5. 무엇을 저장해야 하나?

| 저장 대상 | 권장 |
|-----------|------|
| 액세스/리프레시 토큰 | ✅ 암호화 저장 |
| 사용자 PIN, 생체 인증 관련 값 | ✅ |
| 개인정보(전화번호 등) 캐시 | ✅ (필요 최소한만) |
| 비밀번호 평문 | ❌ **저장하지 마세요** (토큰으로 대체) |
| 앱 설정(다크 모드 여부 등) | 일반 prefs/DataStore로 충분 |

> 암호화 저장소는 **일반 설정값보다 느립니다.** 민감한 값만 담고, 화면 설정처럼 자주 읽는 값은 일반 저장소에 두세요.

---

## 6. 주의사항과 흔한 오류

### 6-1. 초기화 비용 — 메인 스레드 금지

처음 생성할 때 키 생성/로드가 일어나 **수십~수백 ms**가 걸릴 수 있습니다.

```kotlin
// Hilt로 싱글톤 제공 + 백그라운드 초기화 권장
@Provides @Singleton
fun provideSecurePrefs(@ApplicationContext context: Context): SharedPreferences =
    createSecurePrefs(context)
```

앱 시작 시 바로 만들지 말고 **처음 필요할 때 lazy**로 만들거나 백그라운드에서 미리 만들어 두세요.

### 6-2. 복호화 실패 (`AEADBadTagException`, `InvalidProtocolBufferException`)

백업 복원, 기기 변경, Keystore 키 손상 등으로 **파일은 남아 있는데 키가 없는** 경우 발생합니다.

```kotlin
fun createSecurePrefsSafely(context: Context): SharedPreferences = try {
    createSecurePrefs(context)
} catch (e: GeneralSecurityException) {
    // 복구 불가 → 파일 삭제 후 재생성 (재로그인 유도)
    context.deleteSharedPreferences("secure_prefs")
    createSecurePrefs(context)
}
```

### 6-3. 자동 백업 제외

암호화 파일을 다른 기기로 백업/복원하면 키가 없어 복호화에 실패합니다.

```xml
<!-- res/xml/backup_rules.xml (Android 12+: data_extraction_rules) -->
<full-backup-content>
    <exclude domain="sharedpref" path="secure_prefs.xml" />
</full-backup-content>
```

---

## 7. 기존 데이터 마이그레이션

```kotlin
fun migrateToSecure(context: Context) {
    val old = context.getSharedPreferences("auth", Context.MODE_PRIVATE)
    if (!old.contains("access_token")) return

    val secure = createSecurePrefs(context)
    secure.edit {
        putString("access_token", old.getString("access_token", null))
        putString("refresh_token", old.getString("refresh_token", null))
    }
    old.edit { clear() }                              // 평문 데이터 삭제
    context.deleteSharedPreferences("auth")           // 파일 자체도 삭제
}
```

---

## 8. 대안과 현재 상태

- `security-crypto`는 **더 이상 활발히 개선되지 않는 상태**(deprecated 방향)입니다. 신규 프로젝트는 아래를 고려하세요
- **DataStore + Tink**: 값을 Tink(AEAD)로 암호화한 뒤 DataStore에 저장
- **Android Keystore 직접 사용**: 키만 Keystore에 두고 `Cipher`로 암호화/복호화

```kotlin
// 개념 예시: Keystore 키로 값을 암호화한 뒤 DataStore에 문자열(Base64)로 저장
class CryptoManager {
    private val keyStore = KeyStore.getInstance("AndroidKeyStore").apply { load(null) }

    private fun getKey(): SecretKey =
        (keyStore.getEntry("data_key", null) as? KeyStore.SecretKeyEntry)?.secretKey
            ?: KeyGenerator.getInstance(KeyProperties.KEY_ALGORITHM_AES, "AndroidKeyStore").apply {
                init(
                    KeyGenParameterSpec.Builder("data_key", KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT)
                        .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
                        .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
                        .build()
                )
            }.generateKey()

    fun encrypt(plain: ByteArray): Pair<ByteArray, ByteArray> {
        val cipher = Cipher.getInstance("AES/GCM/NoPadding").apply { init(Cipher.ENCRYPT_MODE, getKey()) }
        return cipher.iv to cipher.doFinal(plain)      // IV와 암호문을 함께 저장해야 복호화 가능
    }
}
```

---

## 9. 정리

- 일반 SharedPreferences는 **평문**이므로 토큰/개인정보는 암호화 저장소에 보관
- `MasterKey`(Keystore) + `EncryptedSharedPreferences.create`로 기존 API 그대로 사용
- 생성 비용이 있으므로 **메인 스레드를 피하고** 싱글톤으로 재사용
- 복호화 실패에 대비한 **복구 로직**과 백업 제외 설정 필요
- 비밀번호 평문은 저장하지 않고, 장기적으로는 DataStore + Tink 또는 Keystore 직접 사용 고려
