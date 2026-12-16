---
title: (Android/Maps) Google Maps SDK 연동 — 마커, 경로, 커스텀
tags: [ Android, GoogleMaps ]
style: fill
color: dark
description: Google Maps SDK for Android를 연동해 지도 표시, 마커와 정보창, 커스텀 마커 아이콘, Polyline 경로, 카메라 이동, 지도 스타일, 마커 클러스터링, Maps Compose 사용법을 정리합니다.
---

---

## 1. 준비 — API 키

1. Google Cloud 콘솔에서 프로젝트 생성 → **Maps SDK for Android** 사용 설정
2. 사용자 인증 정보 → API 키 생성
3. 키 제한: **Android 앱**(패키지명 + SHA-1)으로 제한

```properties
# local.properties (Git에 커밋하지 않음)
MAPS_API_KEY=AIza...
```

```kotlin
// 프로젝트 수준: Secrets Gradle Plugin으로 local.properties 값을 Manifest에 주입
plugins {
    id("com.google.android.libraries.mapsplatform.secrets-gradle-plugin") version "2.0.1" apply false
}
// 앱 수준
plugins { id("com.google.android.libraries.mapsplatform.secrets-gradle-plugin") }

dependencies {
    implementation("com.google.android.gms:play-services-maps:19.0.0")
    implementation("com.google.maps.android:android-maps-utils:3.8.2")   // 클러스터링, 유틸
}
```

```xml
<!-- AndroidManifest.xml -->
<application>
    <meta-data
        android:name="com.google.android.geo.API_KEY"
        android:value="${MAPS_API_KEY}" />
</application>
```

> API 키를 제한하지 않으면 유출 시 다른 사람이 사용해 **요금이 청구**될 수 있습니다. 반드시 패키지명/SHA-1 제한을 거세요.

---

## 2. 지도 표시

```xml
<androidx.fragment.app.FragmentContainerView
    android:id="@+id/map"
    android:name="com.google.android.gms.maps.SupportMapFragment"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

```kotlin
class MapActivity : AppCompatActivity(), OnMapReadyCallback {

    private lateinit var map: GoogleMap

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_map)

        val fragment = supportFragmentManager.findFragmentById(R.id.map) as SupportMapFragment
        fragment.getMapAsync(this)                    // 지도가 준비되면 onMapReady 호출
    }

    override fun onMapReady(googleMap: GoogleMap) {
        map = googleMap

        val seoul = LatLng(37.5665, 126.9780)
        map.moveCamera(CameraUpdateFactory.newLatLngZoom(seoul, 14f))   // 줌: 1(세계) ~ 21(건물)

        map.uiSettings.apply {
            isZoomControlsEnabled = true              // +/- 버튼
            isCompassEnabled = true
            isMapToolbarEnabled = false               // 마커 클릭 시 길찾기 툴바 숨김
        }
    }
}
```

> 모든 지도 조작은 **`onMapReady` 이후**에만 가능합니다. 그 전에 `map`에 접근하면 초기화되지 않은 상태입니다.

---

## 3. 마커와 정보창

```kotlin
val marker = map.addMarker(
    MarkerOptions()
        .position(LatLng(37.5796, 126.9770))
        .title("경복궁")                                  // 정보창 제목
        .snippet("조선 왕조의 법궁")                       // 정보창 내용
        .icon(BitmapDescriptorFactory.defaultMarker(BitmapDescriptorFactory.HUE_AZURE))
)
marker?.tag = place                                       // 마커에 데이터 연결

// 마커 클릭
map.setOnMarkerClickListener { m ->
    val place = m.tag as? Place
    showBottomSheet(place)
    true                     // true: 기본 동작(정보창 + 카메라 이동) 막기 / false: 기본 동작 수행
}

// 정보창 클릭
map.setOnInfoWindowClickListener { m -> openDetail(m.tag as Place) }
```

---

## 4. 커스텀 마커 아이콘

```kotlin
// 벡터 드로어블 → BitmapDescriptor 변환
fun Context.vectorToBitmap(@DrawableRes id: Int, @ColorInt tint: Int? = null): BitmapDescriptor {
    val drawable = ContextCompat.getDrawable(this, id)!!
    tint?.let { DrawableCompat.setTint(drawable, it) }
    val bitmap = Bitmap.createBitmap(drawable.intrinsicWidth, drawable.intrinsicHeight, Bitmap.Config.ARGB_8888)
    Canvas(bitmap).also { drawable.setBounds(0, 0, it.width, it.height); drawable.draw(it) }
    return BitmapDescriptorFactory.fromBitmap(bitmap)
}

map.addMarker(
    MarkerOptions()
        .position(latLng)
        .icon(vectorToBitmap(R.drawable.ic_cafe_pin))
        .anchor(0.5f, 1f)                 // 아이콘의 하단 중앙이 좌표를 가리키도록
)
```

가격표처럼 **텍스트가 들어간 마커**는 레이아웃을 inflate → measure → Bitmap으로 그린 뒤 같은 방식으로 사용합니다.

> 마커마다 Bitmap을 새로 만들면 메모리를 많이 씁니다. 같은 아이콘은 **캐시해서 재사용**하세요.

---

## 5. 경로 — Polyline / Polygon / Circle

```kotlin
// 경로선
val route = listOf(
    LatLng(37.5665, 126.9780),
    LatLng(37.5700, 126.9830),
    LatLng(37.5796, 126.9770)
)
map.addPolyline(
    PolylineOptions()
        .addAll(route)
        .width(12f)
        .color(Color.parseColor("#1E88E5"))
        .jointType(JointType.ROUND)           // 꺾이는 부분 둥글게
        .startCap(RoundCap()).endCap(RoundCap())
)

// 영역 (배달 가능 구역 등)
map.addPolygon(
    PolygonOptions().addAll(areaPoints)
        .fillColor(0x331E88E5)                // 반투명 채우기
        .strokeColor(0xFF1E88E5.toInt())
)

// 반경 원
map.addCircle(CircleOptions().center(center).radius(500.0))   // 미터 단위
```

> 실제 도로를 따라가는 경로는 **Directions API(Routes API)** 를 서버에서 호출해 받은 인코딩된 polyline을 `PolyUtil.decode()`로 풀어 그립니다.

```kotlin
val points: List<LatLng> = PolyUtil.decode(encodedPolyline)   // android-maps-utils
```

---

## 6. 카메라 이동

```kotlin
// 애니메이션 이동
map.animateCamera(CameraUpdateFactory.newLatLngZoom(target, 16f), 800, null)

// 여러 지점이 모두 보이도록
val bounds = LatLngBounds.builder().apply { route.forEach { include(it) } }.build()
map.animateCamera(CameraUpdateFactory.newLatLngBounds(bounds, 100))   // 100px 패딩

// 카메라가 멈췄을 때 → 화면 범위 안의 장소 다시 조회
map.setOnCameraIdleListener {
    val visible = map.projection.visibleRegion.latLngBounds
    viewModel.loadPlaces(visible)
}
```

---

## 7. 지도 스타일 커스텀

[Google Maps 스타일 마법사](https://mapstyle.withgoogle.com/) 등으로 JSON을 만들어 적용합니다.

```kotlin
// res/raw/map_style_dark.json
map.setMapStyle(MapStyleOptions.loadRawResourceStyle(this, R.raw.map_style_dark))
```

다크 모드에 맞춰 스타일을 바꾸거나, POI(가게 아이콘)를 숨겨 내 마커를 돋보이게 할 수 있습니다. (클라우드 기반 스타일링은 Map ID로 콘솔에서 관리)

---

## 8. 마커 클러스터링

마커가 수백 개면 겹치고 느려집니다. **가까운 마커를 묶어** 개수로 표시합니다.

```kotlin
data class PlaceItem(val place: Place) : ClusterItem {
    override fun getPosition() = LatLng(place.lat, place.lng)
    override fun getTitle() = place.name
    override fun getSnippet() = place.address
    override fun getZIndex(): Float? = null
}

val clusterManager = ClusterManager<PlaceItem>(this, map)
map.setOnCameraIdleListener(clusterManager)       // 줌 변경 시 다시 묶기
map.setOnMarkerClickListener(clusterManager)

clusterManager.addItems(places.map(::PlaceItem))
clusterManager.cluster()

clusterManager.setOnClusterItemClickListener { item -> showBottomSheet(item.place); true }
```

---

## 9. Compose — Maps Compose

```kotlin
// implementation("com.google.maps.android:maps-compose:6.1.2")
@Composable
fun PlaceMap(places: List<Place>, onPlaceClick: (Place) -> Unit) {
    val cameraState = rememberCameraPositionState {
        position = CameraPosition.fromLatLngZoom(LatLng(37.5665, 126.9780), 13f)
    }

    GoogleMap(
        modifier = Modifier.fillMaxSize(),
        cameraPositionState = cameraState,
        uiSettings = MapUiSettings(zoomControlsEnabled = false)
    ) {
        places.forEach { place ->
            Marker(
                state = rememberMarkerState(position = LatLng(place.lat, place.lng)),
                title = place.name,
                onClick = { onPlaceClick(place); true }
            )
        }
        Polyline(points = routePoints, color = Color.Blue, width = 10f)
    }
}
```

마커/경로가 **상태(State)에 따라 자동으로 갱신**되므로 View 방식보다 관리가 간단합니다.

---

## 10. 정리

- API 키는 `local.properties` + Secrets 플러그인으로 관리하고 **패키지명/SHA-1 제한** 필수
- 지도 조작은 `onMapReady` 이후, 마커는 `tag`로 데이터 연결
- 커스텀 아이콘은 Bitmap 변환 후 **캐시**, 앵커 위치 주의
- 경로는 `Polyline`, 실제 도로 경로는 Directions/Routes API + `PolyUtil.decode`
- 마커가 많으면 **클러스터링**, Compose는 **Maps Compose** 사용
