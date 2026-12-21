---
title: (Android/Security) Network Security Config — 인증서 고정, 클리어텍스트 차단
tags: [ Android, Security ]
style: fill
color: dark
description: Network Security Config XML로 HTTP 평문 통신을 차단하고, 도메인별 인증서 고정(Pinning)과 디버그 빌드 전용 신뢰 설정, 사용자 CA 허용 범위를 선언적으로 관리하는 방법을 정리합니다.
---

---

## 1. Network Security Config란?

앱의 **네트워크 보안 정책을 코드 대신 XML로 선언**하는 기능입니다 (Android 7.0, API 24+).

```
코드로 TrustManager 구현 (위험, 실수하기 쉬움)
        ↓
res/xml/network_security_config.xml 에 선언 (안전, 한 곳에서 관리)
```

| 기능 | 설명 |
|------|------|
| 클리어텍스트(HTTP) 차단 | 평문 통신을 시스템 차원에서 막음 |
| 인증서 고정 (Pinning) | 특정 인증서만 신뢰 → 중간자 공격 방어 |
| 커스텀 CA | 사내 CA, 개발 서버 인증서 신뢰 |
| 빌드별 설정 | debug에서만 프록시 허용 |

---

## 2. 등록

```xml
<!-- AndroidManifest.xml -->
<application
    android:networkSecurityConfig="@xml/network_security_config"
    android:usesCleartextTraffic="false"
    ... >
```

> `targetSdk 28` 이상에서는 클리어텍스트가 **기본적으로 차단**됩니다. HTTP 서버에 접속하면 `Cleartext HTTP traffic not permitted` 오류가 납니다.

---

## 3. 클리어텍스트 차단과 예외

```xml
<!-- res/xml/network_security_config.xml -->
<network-security-config>

    <!-- 기본: 모든 도메인에서 HTTP 금지 -->
    <base-config cleartextTrafficPermitted="false" />

    <!-- 예외: 로컬 개발 서버만 HTTP 허용 -->
    <domain-config cleartextTrafficPermitted="true">
        <domain includeSubdomains="false">10.0.2.2</domain>     <!-- 에뮬레이터에서 호스트 PC -->
        <domain includeSubdomains="false">localhost</domain>
    </domain-config>

</network-security-config>
```

> **운영 빌드에서는 HTTP 예외를 두지 마세요.** 예외 설정을 `debug` 폴더에만 두는 방법은 5번에서 설명합니다.

---

## 4. 인증서 고정 (Certificate Pinning)

기본적으로 안드로이드는 **시스템이 신뢰하는 모든 CA**가 발급한 인증서를 믿습니다. 공격자가 신뢰받는 CA에서 가짜 인증서를 발급받거나 기기에 악성 CA를 설치하면 HTTPS도 가로챌 수 있습니다. **Pinning**은 "우리 서버의 인증서(공개키)만 신뢰"하도록 좁힙니다.

```xml
<network-security-config>
    <domain-config>
        <domain includeSubdomains="true">api.example.com</domain>

        <pin-set expiration="2027-12-31">
            <!-- 현재 서버 인증서(또는 중간 CA)의 공개키 SHA-256 해시 -->
            <pin digest="SHA-256">AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=</pin>
            <!-- 반드시 백업 핀 포함 (인증서 교체 대비) -->
            <pin digest="SHA-256">BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB=</pin>
        </pin-set>
    </domain-config>
</network-security-config>
```

### 핀 값 구하는 방법

```bash
openssl s_client -servername api.example.com -connect api.example.com:443 < /dev/null 2>/dev/null \
  | openssl x509 -pubkey -noout \
  | openssl pkey -pubin -outform der \
  | openssl dgst -sha256 -binary \
  | openssl enc -base64
```

### 반드시 지킬 안전장치

| 항목 | 이유 |
|------|------|
| **백업 핀** 포함 | 서버 인증서가 갱신/교체되면 핀이 안 맞아 **모든 사용자 통신이 끊김** |
| `expiration` 설정 | 만료 후에는 핀 검증을 건너뛰어 앱이 완전히 막히는 사고를 방지 |
| 리프/중간 CA 선택 | 리프 인증서는 자주 바뀌므로 **중간 CA 공개키**를 고정하면 갱신에 유연 |
| 앱 업데이트 주기 고려 | 인증서 교체 전에 새 핀이 포함된 앱을 먼저 배포 |

> 핀을 잘못 설정하면 **앱이 서버와 통신할 수 없는 장애**가 됩니다. 강제 업데이트 수단(Remote Config 등)이 없다면 신중히 도입하세요.

---

## 5. 디버그 빌드 전용 설정

개발 중에는 Charles/Proxyman 같은 프록시로 트래픽을 확인하고 싶을 수 있습니다. **debug 소스셋에만** 별도 설정을 둡니다.

```
app/src/
 ├─ main/res/xml/network_security_config.xml        ← 운영 설정 (엄격)
 └─ debug/res/xml/network_security_config.xml       ← 디버그에서 덮어씀
```

```xml
<!-- app/src/debug/res/xml/network_security_config.xml -->
<network-security-config>
    <debug-overrides>
        <trust-anchors>
            <certificates src="system" />
            <certificates src="user" />      <!-- 사용자가 설치한 프록시 CA 신뢰 -->
        </trust-anchors>
    </debug-overrides>
</network-security-config>
```

`<debug-overrides>`는 **디버그 가능한 빌드(`android:debuggable=true`)에서만** 적용되므로 운영 빌드에 실수로 남아도 무시됩니다.

---

## 6. 사용자 설치 CA

Android 7.0+에서 앱은 기본적으로 **시스템 CA만** 신뢰하고 사용자가 설치한 CA는 신뢰하지 않습니다. 이것이 프록시로 HTTPS 트래픽이 보이지 않는 이유입니다.

```xml
<base-config>
    <trust-anchors>
        <certificates src="system" />
        <!-- <certificates src="user" />  ← 운영에서는 추가하지 않기 -->
    </trust-anchors>
</base-config>
```

사내 CA를 쓰는 환경이라면 CA 인증서를 `res/raw/`에 넣고 해당 도메인에만 신뢰를 추가합니다.

```xml
<domain-config>
    <domain includeSubdomains="true">intra.company.com</domain>
    <trust-anchors>
        <certificates src="@raw/company_ca" />
    </trust-anchors>
</domain-config>
```

---

## 7. OkHttp CertificatePinner와 비교

OkHttp도 코드로 핀을 지정할 수 있습니다.

```kotlin
val client = OkHttpClient.Builder()
    .certificatePinner(
        CertificatePinner.Builder()
            .add("api.example.com", "sha256/AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=")
            .build()
    )
    .build()
```

| 비교 | Network Security Config | OkHttp CertificatePinner |
|------|-------------------------|--------------------------|
| 적용 범위 | **앱 전체** (WebView, 다른 라이브러리 포함) | 해당 OkHttpClient만 |
| 설정 위치 | XML | 코드 |
| 동적 변경 | 불가 (앱 업데이트 필요) | 코드/서버 값으로 가능 |
| 만료 처리 | `expiration` 지원 | 직접 구현 |

두 방식을 함께 쓸 수도 있습니다. 같은 핀을 중복 관리하게 되므로 **한 곳을 기준**으로 정하세요.

---

## 8. 테스트와 디버깅

- 핀이 틀린 상태로 요청하면 `SSLPeerUnverifiedException: Certificate pinning failure!`가 발생합니다
- 일부러 잘못된 핀을 넣어 **통신이 실패하는지** 확인해 Pinning이 동작함을 검증하세요
- Charles 프록시를 켜고 운영 빌드에서 통신이 막히는지(= 가로채기 방어)도 확인합니다

---

## 9. 정리

- Network Security Config는 **네트워크 보안 정책을 XML로 선언**
- 운영에서는 `cleartextTrafficPermitted="false"`, 예외는 개발 서버에만
- **Pinning**은 중간자 공격을 막지만, **백업 핀과 expiration** 없이는 장애 위험
- 프록시 확인용 사용자 CA 신뢰는 `debug-overrides` 또는 debug 소스셋에만
- OkHttp `CertificatePinner`와 중복되지 않게 기준 위치를 정하기
