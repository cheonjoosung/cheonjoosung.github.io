---
title: (Android/System) CameraX 라이브러리 — 사진 촬영, 미리보기
tags: [ Android, CameraX ]
style: fill
color: dark
description: CameraX의 Preview, ImageCapture, ImageAnalysis 사용 사례를 조합해 미리보기와 사진 촬영을 구현하고 권한 처리, 카메라 전환, 저장까지 정리합니다.
---

---

## 1. CameraX란?

Camera2 API를 **쉽게 쓸 수 있도록 감싼 Jetpack 라이브러리**입니다. 기기별 호환성 문제를 라이브러리가 처리하고, **Lifecycle과 연동**되어 열기/닫기를 자동 관리합니다.

```
Camera2: 세션/캡처 요청/상태 직접 관리 (복잡)
CameraX: 사용 사례(Use Case)를 선택해 lifecycle에 바인딩 (간단)
```

| Use Case | 역할 |
|----------|------|
| `Preview` | 화면에 카메라 미리보기 |
| `ImageCapture` | 사진 촬영 |
| `ImageAnalysis` | 프레임 분석 (QR 스캔, ML) |
| `VideoCapture` | 동영상 녹화 |

---

## 2. 의존성과 권한

```kotlin
val cameraxVersion = "1.3.4"
implementation("androidx.camera:camera-core:$cameraxVersion")
implementation("androidx.camera:camera-camera2:$cameraxVersion")
implementation("androidx.camera:camera-lifecycle:$cameraxVersion")
implementation("androidx.camera:camera-view:$cameraxVersion")      // PreviewView
```

```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-feature android:name="android.hardware.camera.any" android:required="false" />
```

```kotlin
private val cameraPermission = registerForActivityResult(ActivityResultContracts.RequestPermission()) { granted ->
    if (granted) startCamera() else showPermissionGuide()
}

if (ContextCompat.checkSelfPermission(this, Manifest.permission.CAMERA) == PERMISSION_GRANTED) startCamera()
else cameraPermission.launch(Manifest.permission.CAMERA)
```

---

## 3. 레이아웃 — PreviewView

```xml
<androidx.camera.view.PreviewView
    android:id="@+id/previewView"
    android:layout_width="match_parent"
    android:layout_height="0dp"
    app:layout_constraintTop_toTopOf="parent"
    app:layout_constraintBottom_toTopOf="@id/captureButton" />

<Button android:id="@+id/captureButton" android:text="촬영" ... />
```

---

## 4. 미리보기와 촬영 바인딩

```kotlin
class CameraActivity : AppCompatActivity() {

    private var imageCapture: ImageCapture? = null
    private var cameraSelector = CameraSelector.DEFAULT_BACK_CAMERA

    private fun startCamera() {
        val providerFuture = ProcessCameraProvider.getInstance(this)

        providerFuture.addListener({
            val cameraProvider = providerFuture.get()

            val preview = Preview.Builder().build()
                .also { it.setSurfaceProvider(binding.previewView.surfaceProvider) }

            imageCapture = ImageCapture.Builder()
                .setCaptureMode(ImageCapture.CAPTURE_MODE_MINIMIZE_LATENCY)
                .build()

            try {
                cameraProvider.unbindAll()                      // 기존 바인딩 해제
                cameraProvider.bindToLifecycle(
                    this, cameraSelector, preview, imageCapture // 사용 사례를 lifecycle에 바인딩
                )
            } catch (e: Exception) {
                Log.e("Camera", "바인딩 실패", e)
            }
        }, ContextCompat.getMainExecutor(this))
    }
}
```

**`bindToLifecycle`** 한 번이면 Activity 상태에 맞춰 카메라가 자동으로 열리고 닫힙니다.

---

## 5. 사진 촬영

```kotlin
private fun takePhoto() {
    val imageCapture = imageCapture ?: return

    val values = ContentValues().apply {
        put(MediaStore.MediaColumns.DISPLAY_NAME, "IMG_${System.currentTimeMillis()}")
        put(MediaStore.MediaColumns.MIME_TYPE, "image/jpeg")
        if (Build.VERSION.SDK_INT >= 29) put(MediaStore.Images.Media.RELATIVE_PATH, "Pictures/MyApp")
    }
    val output = ImageCapture.OutputFileOptions.Builder(
        contentResolver, MediaStore.Images.Media.EXTERNAL_CONTENT_URI, values
    ).build()

    imageCapture.takePicture(
        output,
        ContextCompat.getMainExecutor(this),
        object : ImageCapture.OnImageSavedCallback {
            override fun onImageSaved(result: ImageCapture.OutputFileResults) {
                Toast.makeText(this@CameraActivity, "저장됨 ${result.savedUri}", Toast.LENGTH_SHORT).show()
            }
            override fun onError(e: ImageCaptureException) {
                Log.e("Camera", "촬영 실패", e)
            }
        }
    )
}
```

MediaStore에 바로 저장하면 별도 저장소 권한 없이 갤러리에 추가됩니다. 앱 전용 파일로 저장하려면 `OutputFileOptions.Builder(File(...))`을 사용하세요.

---

## 6. 전/후면 전환, 플래시, 줌

```kotlin
private var camera: Camera? = null     // bindToLifecycle의 반환값을 보관: camera = cameraProvider.bindToLifecycle(...)

// 카메라 전환
fun switchCamera() {
    cameraSelector = if (cameraSelector == CameraSelector.DEFAULT_BACK_CAMERA)
        CameraSelector.DEFAULT_FRONT_CAMERA else CameraSelector.DEFAULT_BACK_CAMERA
    startCamera()
}

// 플래시
imageCapture?.flashMode = ImageCapture.FLASH_MODE_AUTO     // ON, OFF, AUTO
camera?.cameraControl?.enableTorch(true)                   // 손전등

// 줌
camera?.cameraControl?.setZoomRatio(2f)
camera?.cameraControl?.setLinearZoom(0.5f)                 // 0~1

// 탭하여 초점
val point = binding.previewView.meteringPointFactory.createPoint(x, y)
camera?.cameraControl?.startFocusAndMetering(FocusMeteringAction.Builder(point).build())
```

---

## 7. ImageAnalysis — 프레임 분석

```kotlin
val analysis = ImageAnalysis.Builder()
    .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST)   // 처리 중이면 이전 프레임 폐기
    .build()
    .also {
        it.setAnalyzer(Executors.newSingleThreadExecutor()) { imageProxy ->
            // QR/바코드/ML Kit 처리
            val rotation = imageProxy.imageInfo.rotationDegrees
            process(imageProxy)
            imageProxy.close()                                          // 반드시 close (다음 프레임 수신)
        }
    }
cameraProvider.bindToLifecycle(this, cameraSelector, preview, analysis)
```

> `imageProxy.close()`를 호출하지 않으면 **다음 프레임이 오지 않아** 분석이 멈춥니다. ML Kit과 함께 QR 스캐너를 만들 때 가장 흔한 실수입니다.

---

## 8. Compose에서 사용

```kotlin
// camera-compose 또는 AndroidView로 PreviewView를 감싸서 사용
AndroidView(
    factory = { ctx ->
        PreviewView(ctx).also { previewView ->
            // 위와 동일하게 ProcessCameraProvider로 바인딩
        }
    },
    modifier = Modifier.fillMaxSize()
)
```

---

## 9. 주의사항

- 에뮬레이터는 카메라 동작이 제한적이므로 **실기기에서 테스트**하세요
- 화면 회전 시 `targetRotation`을 맞추지 않으면 사진이 돌아가 저장될 수 있습니다
- 카메라를 쓰는 화면에서는 필요 없을 때 `unbindAll()`로 자원을 해제 (Lifecycle 바인딩이 대부분 처리)
- 권한 거부 시 앱을 쓸 수 없게 막지 말고, **갤러리 선택** 같은 대안을 제공하세요

---

## 10. 정리

- CameraX는 **Use Case(Preview, ImageCapture, ImageAnalysis)** 를 lifecycle에 바인딩해 사용
- 미리보기는 `PreviewView`, 촬영은 `takePicture`, 저장은 MediaStore 또는 파일
- 전/후면 전환은 `CameraSelector`, 플래시/줌/초점은 `cameraControl`
- 분석은 `ImageAnalysis`에서 **`imageProxy.close()`** 필수
- CAMERA 권한 처리와 실기기 테스트가 필수
