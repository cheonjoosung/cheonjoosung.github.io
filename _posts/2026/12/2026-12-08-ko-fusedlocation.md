---
title: (Android/Location) Fused Location Provider — 정확한 위치 수집
tags: [ Android, Location ]
style: fill
color: dark
description: Fused Location Provider로 현재 위치와 위치 업데이트를 받는 방법과 정확/대략 위치 권한, 우선순위와 배터리, 위치 설정 확인, 백그라운드 위치, Flow로 감싸는 패턴을 정리합니다.
---

---

## 1. Fused Location Provider란?

Google Play 서비스가 제공하는 위치 API로, **GPS, Wi-Fi, 기지국, 센서**를 자동으로 조합(Fuse)해 요청한 정확도와 배터리 사용량에 맞는 위치를 제공합니다.

```
LocationManager (플랫폼 API)
  → GPS/네트워크 제공자를 직접 선택, 기기별 처리 필요

FusedLocationProviderClient (Play 서비스)
  → "정확도 높게" / "배터리 아끼게"만 지정하면 알아서 조합 ✅
```

```kotlin
dependencies {
    implementation("com.google.android.gms:play-services-location:21.3.0")
}
```

---

## 2. 위치 권한

```xml
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />  <!-- 대략 (약 3km) -->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />    <!-- 정확 -->
```

| 권한 | 정확도 | 용도 |
|------|--------|------|
| `COARSE` | 도시/동네 수준 | 날씨, 지역 추천 |
| `FINE` | 수 미터 | 길찾기, 운동 기록, 배달 |
| `BACKGROUND` | 앱이 안 보일 때 | 지오펜싱, 위치 기반 알림 |

> Android 12부터 사용자는 FINE을 요청해도 **"대략적 위치"만 허용**할 수 있습니다. 반드시 **COARSE와 FINE을 함께** 요청하고, 결과에 따라 동작을 나누세요.

```kotlin
private val locationPermission = registerForActivityResult(
    ActivityResultContracts.RequestMultiplePermissions()
) { result ->
    when {
        result[Manifest.permission.ACCESS_FINE_LOCATION] == true -> startPreciseTracking()
        result[Manifest.permission.ACCESS_COARSE_LOCATION] == true -> startApproximateMode()   // 대략적 위치만 허용
        else -> showLocationDeniedGuide()
    }
}

fun requestLocation() {
    locationPermission.launch(
        arrayOf(Manifest.permission.ACCESS_FINE_LOCATION, Manifest.permission.ACCESS_COARSE_LOCATION)
    )
}
```

---

## 3. 현재 위치 한 번 가져오기

```kotlin
private val fusedClient by lazy { LocationServices.getFusedLocationProviderClient(this) }

@SuppressLint("MissingPermission")     // 권한 확인 후 호출한다는 전제
fun fetchCurrentLocation() {
    val cts = CancellationTokenSource()

    fusedClient.getCurrentLocation(Priority.PRIORITY_HIGH_ACCURACY, cts.token)
        .addOnSuccessListener { location: Location? ->
            if (location != null) {
                showOnMap(location.latitude, location.longitude)
                Log.d("Loc", "정확도 ±${location.accuracy}m")
            } else {
                // 위치 서비스가 꺼져 있거나 일시적으로 위치를 얻지 못함
                showLocationUnavailable()
            }
        }
}
```

| 메서드 | 동작 | 특징 |
|--------|------|------|
| `lastLocation` | 마지막으로 알려진 위치 | 즉시 반환, **오래되었거나 null**일 수 있음 |
| `getCurrentLocation` | 새로 위치를 측정 | 약간 느리지만 **최신 값** |

> `lastLocation`은 빠르게 화면을 채우는 용도로만 쓰고, 정확한 현재 위치가 필요하면 `getCurrentLocation`을 사용하세요. `location.time`으로 얼마나 오래된 값인지 확인할 수 있습니다.

---

## 4. 위치 업데이트 받기

```kotlin
private val locationRequest = LocationRequest.Builder(
    Priority.PRIORITY_HIGH_ACCURACY,          // 정확도 우선순위
    5_000L                                    // 원하는 갱신 간격 5초
)
    .setMinUpdateIntervalMillis(2_000L)       // 다른 앱 요청으로 더 자주 올 때의 최소 간격
    .setMinUpdateDistanceMeters(10f)          // 10m 이상 움직였을 때만
    .setWaitForAccurateLocation(true)         // 처음엔 정확한 위치를 조금 기다림
    .build()

private val callback = object : LocationCallback() {
    override fun onLocationResult(result: LocationResult) {
        result.lastLocation?.let { viewModel.onLocation(it) }      // 여러 위치가 묶여 올 수 있음 (result.locations)
    }
    override fun onLocationAvailability(availability: LocationAvailability) {
        if (!availability.isLocationAvailable) showGpsWeakBanner()
    }
}

@SuppressLint("MissingPermission")
fun startUpdates() {
    fusedClient.requestLocationUpdates(locationRequest, callback, Looper.getMainLooper())
}

fun stopUpdates() {
    fusedClient.removeLocationUpdates(callback)     // 반드시 해제 — 안 하면 배터리 소모 + 누수
}
```

### Priority와 배터리

| Priority | 사용 센서 | 정확도 | 배터리 |
|----------|-----------|--------|--------|
| `PRIORITY_HIGH_ACCURACY` | GPS 중심 | 수 m | 높음 |
| `PRIORITY_BALANCED_POWER_ACCURACY` | Wi-Fi/기지국 | 약 100m | 보통 |
| `PRIORITY_LOW_POWER` | 기지국 | 약 10km | 낮음 |
| `PRIORITY_PASSIVE` | 다른 앱이 요청한 위치만 수신 | - | 거의 없음 |

> 화면이 보일 때만 필요한 위치라면 `onStart`에서 시작, `onStop`에서 해제하세요. 필요한 정확도 중 **가장 낮은 Priority**를 선택하는 것이 배터리에 좋습니다.

---

## 5. Flow로 감싸기

`callbackFlow`로 감싸면 수집이 끝날 때 **자동으로 업데이트가 해제**됩니다.

```kotlin
class LocationRepository(context: Context) {
    private val client = LocationServices.getFusedLocationProviderClient(context)

    @SuppressLint("MissingPermission")
    fun locationUpdates(request: LocationRequest): Flow<Location> = callbackFlow {
        val callback = object : LocationCallback() {
            override fun onLocationResult(result: LocationResult) {
                result.locations.forEach { trySend(it) }
            }
        }
        client.requestLocationUpdates(request, callback, Looper.getMainLooper())
            .addOnFailureListener { close(it) }           // 요청 실패 시 Flow 종료

        awaitClose { client.removeLocationUpdates(callback) }   // collect 취소 시 해제
    }
}
```

```kotlin
// 화면이 STARTED 이상일 때만 수집 → 백그라운드 가면 자동으로 위치 업데이트 중단
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        repository.locationUpdates(locationRequest).collect { location ->
            updateMarker(location)
        }
    }
}
```

---

## 6. 위치 설정(GPS) 확인

권한이 있어도 **기기의 위치 서비스가 꺼져 있으면** 위치를 받을 수 없습니다. 시스템 다이얼로그로 켜도록 요청할 수 있습니다.

```kotlin
private val resolutionLauncher = registerForActivityResult(
    ActivityResultContracts.StartIntentSenderForResult()
) { result ->
    if (result.resultCode == RESULT_OK) startUpdates()   // 사용자가 위치를 켬
}

fun checkLocationSettings() {
    val settingsRequest = LocationSettingsRequest.Builder()
        .addLocationRequest(locationRequest)
        .build()

    LocationServices.getSettingsClient(this)
        .checkLocationSettings(settingsRequest)
        .addOnSuccessListener { startUpdates() }                    // 이미 조건 충족
        .addOnFailureListener { e ->
            if (e is ResolvableApiException) {
                // "위치 사용을 켜시겠습니까?" 시스템 다이얼로그
                resolutionLauncher.launch(IntentSenderRequest.Builder(e.resolution).build())
            }
        }
}
```

---

## 7. 백그라운드 위치

앱이 보이지 않을 때 위치가 필요하면 두 가지 방법이 있습니다.

| 방법 | 언제 |
|------|------|
| **포그라운드 서비스** (`foregroundServiceType="location"`) | 운동 기록, 내비게이션처럼 사용자가 **시작한 작업**이 계속될 때 |
| `ACCESS_BACKGROUND_LOCATION` | 지오펜싱처럼 앱을 열지 않아도 동작해야 할 때 |

```xml
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" />
```

- Android 11+에서는 백그라운드 권한을 **포그라운드 권한과 따로**, 나중에 요청해야 합니다 (시스템 설정 화면으로 이동해 "항상 허용" 선택)
- Google Play는 백그라운드 위치 사용 시 **별도 심사와 사유 설명**을 요구합니다

> 대부분의 경우 "사용자가 시작한 작업"이므로 **포그라운드 서비스 + 알림**이 정답입니다. 백그라운드 위치 권한은 꼭 필요할 때만 요청하세요.

---

## 8. 테스트

- 에뮬레이터: Extended Controls(⋯) → **Location**에서 좌표 지정, GPX/KML 경로 재생
- 실기기: 실내에서는 GPS 정확도가 떨어지므로 `accuracy` 값을 함께 확인
- 권한 시나리오: 정확 허용 / 대략만 허용 / 거부 / "이번만 허용" 모두 테스트

---

## 9. 정리

- Fused Location Provider는 여러 센서를 조합해 **정확도와 배터리를 자동으로 조절**
- 권한은 **COARSE + FINE 함께** 요청하고 "대략적 위치만 허용"에 대응
- 한 번은 `getCurrentLocation`, 지속은 `requestLocationUpdates` (반드시 `removeLocationUpdates`)
- `callbackFlow` + `repeatOnLifecycle`로 생명주기에 맞춰 자동 해제
- 위치 서비스 꺼짐은 `SettingsClient`로 확인, 백그라운드는 **포그라운드 서비스 우선**
