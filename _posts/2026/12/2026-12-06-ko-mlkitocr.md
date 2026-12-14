---
title: (Android/ML Kit) ML Kit — 텍스트 인식 (OCR) 기초
tags: [ Android, MLKit ]
style: fill
color: dark
description: ML Kit Text Recognition v2로 이미지와 카메라 프레임에서 한글/영문 텍스트를 인식하는 방법과 결과 구조(Block, Line, Element), CameraX 연동, 정확도를 높이는 팁을 정리합니다.
---

---

## 1. ML Kit 텍스트 인식이란?

**ML Kit**은 Google의 온디바이스 머신러닝 SDK입니다. **Text Recognition v2**는 이미지 속 글자를 **기기 안에서(오프라인)** 인식합니다.

```
이미지/카메라 프레임 → InputImage → TextRecognizer → Text 결과
                                                      ├─ TextBlock (문단)
                                                      │   └─ Line (줄)
                                                      │       └─ Element (단어)
```

| 특징 | 설명 |
|------|------|
| 온디바이스 | 서버 전송 없음, 오프라인 동작, 빠름 |
| 지원 문자 | 라틴, **한국어**, 중국어, 일본어, 데바나가리 |
| 비용 | 무료 |
| 활용 | 명함/영수증 읽기, 카드번호 입력 보조, 문서 스캔 |

---

## 2. 의존성

```kotlin
dependencies {
    // 라틴(영문/숫자) — 모델이 앱에 포함 (bundled)
    implementation("com.google.mlkit:text-recognition:16.0.1")

    // 한국어 — 한글 + 라틴 모두 인식
    implementation("com.google.mlkit:text-recognition-korean:16.0.1")
}
```

> 번들 모델은 앱 크기가 커지는 대신 **설치 직후 바로** 동작합니다. 앱 크기가 중요하면 Google Play 서비스를 통한 **비번들 버전**(`com.google.android.gms:play-services-mlkit-text-recognition-korean`)을 사용할 수 있습니다(첫 사용 시 모델 다운로드).

---

## 3. 기본 사용법

```kotlin
// 1) 인식기 생성 — 한국어 옵션
private val recognizer = TextRecognition.getClient(
    KoreanTextRecognizerOptions.Builder().build()
)

// 2) 이미지 준비 (Uri, Bitmap, MediaImage 등)
fun recognize(context: Context, uri: Uri) {
    val image = InputImage.fromFilePath(context, uri)     // EXIF 회전 정보도 처리

    // 3) 인식 실행 (비동기)
    recognizer.process(image)
        .addOnSuccessListener { result ->
            binding.resultText.text = result.text           // 전체 텍스트
        }
        .addOnFailureListener { e ->
            Log.e("OCR", "인식 실패", e)
        }
}

// 4) 사용이 끝나면 해제
override fun onDestroy() {
    super.onDestroy()
    recognizer.close()
}
```

`InputImage` 생성 방법:

| 메서드 | 입력 |
|--------|------|
| `fromFilePath(context, uri)` | 갤러리/카메라로 찍은 사진 |
| `fromBitmap(bitmap, rotation)` | Bitmap |
| `fromMediaImage(image, rotation)` | CameraX `ImageProxy.image` |

---

## 4. 결과 구조 다루기

```kotlin
recognizer.process(image).addOnSuccessListener { result ->
    for (block in result.textBlocks) {               // 문단 단위
        val blockText = block.text
        val box: Rect? = block.boundingBox           // 이미지 내 위치
        Log.d("OCR", "블록: $blockText @ $box")

        for (line in block.lines) {                  // 줄 단위
            Log.d("OCR", "  줄: ${line.text} (신뢰도 ${line.confidence})")

            for (element in line.elements) {         // 단어 단위
                Log.d("OCR", "    단어: ${element.text}")
            }
        }
    }
}
```

- `boundingBox`로 인식된 영역에 **사각형을 그려** 사용자에게 보여줄 수 있습니다
- `cornerPoints`는 기울어진 텍스트의 네 꼭짓점
- `recognizedLanguage`, `confidence`(줄/단어)로 결과를 걸러낼 수 있습니다

---

## 5. 코루틴으로 감싸기

```kotlin
// implementation("org.jetbrains.kotlinx:kotlinx-coroutines-play-services")
class OcrRepository(private val context: Context) {
    private val recognizer = TextRecognition.getClient(KoreanTextRecognizerOptions.Builder().build())

    suspend fun readText(uri: Uri): String {
        val image = InputImage.fromFilePath(context, uri)
        return recognizer.process(image).await().text      // Task → suspend
    }
}
```

---

## 6. 실전 예시 — 텍스트에서 정보 추출

OCR 결과는 **그냥 문자열**이므로, 필요한 정보는 정규식 등으로 뽑아냅니다.

```kotlin
// 명함에서 전화번호, 이메일 추출
fun parseBusinessCard(text: String): Pair<String?, String?> {
    val phone = Regex("""01[016789][-\s.]?\d{3,4}[-\s.]?\d{4}""").find(text)?.value
    val email = Regex("""[\w.+-]+@[\w-]+\.[\w.]+""").find(text)?.value
    return phone to email
}

// 영수증에서 합계 금액 찾기
fun findTotal(result: Text): String? =
    result.textBlocks.flatMap { it.lines }
        .firstOrNull { "합계" in it.text || "총액" in it.text }
        ?.text
        ?.let { Regex("""[\d,]+""").findAll(it).lastOrNull()?.value }
```

> OCR은 `0`과 `O`, `1`과 `l`, `-`와 `—`을 혼동하기 쉽습니다. 숫자만 필요한 필드는 **문자 치환 후 검증**하는 후처리를 넣으세요.

---

## 7. CameraX 실시간 인식

```kotlin
class TextAnalyzer(
    private val onResult: (String) -> Unit
) : ImageAnalysis.Analyzer {

    private val recognizer = TextRecognition.getClient(KoreanTextRecognizerOptions.Builder().build())

    @OptIn(ExperimentalGetImage::class)
    override fun analyze(imageProxy: ImageProxy) {
        val mediaImage = imageProxy.image ?: run { imageProxy.close(); return }
        val image = InputImage.fromMediaImage(mediaImage, imageProxy.imageInfo.rotationDegrees)

        recognizer.process(image)
            .addOnSuccessListener { result -> onResult(result.text) }
            .addOnCompleteListener { imageProxy.close() }     // 성공/실패 상관없이 반드시 close
    }
}
```

```kotlin
val analysis = ImageAnalysis.Builder()
    .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST)   // 처리 중 프레임은 버림
    .setTargetResolution(Size(1280, 720))
    .build()
    .also { it.setAnalyzer(cameraExecutor, TextAnalyzer { text -> viewModel.onText(text) }) }

cameraProvider.bindToLifecycle(this, CameraSelector.DEFAULT_BACK_CAMERA, preview, analysis)
```

> `imageProxy.close()`를 `addOnCompleteListener`에서 호출해야 **인식이 끝난 뒤** 다음 프레임을 받습니다. 바로 close하면 이미지가 해제되어 오류가 납니다.

---

## 8. 정확도를 높이는 팁

| 팁 | 이유 |
|----|------|
| 글자 크기가 충분히 크게 | 글자당 최소 16x16px 이상 권장 |
| 초점과 조명 확보 | 흐림/반사가 가장 큰 오류 원인 |
| 회전 정보 정확히 전달 | `rotationDegrees`가 틀리면 인식률 급감 |
| 관심 영역만 잘라서 인식 | 가이드 박스 안만 crop → 빠르고 정확 |
| 여러 프레임 결과 비교 | 실시간 인식은 2~3번 연속 같은 결과일 때 확정 |
| 해상도 과도하게 높이지 않기 | 처리 시간 증가, 720p~1080p면 충분 |

---

## 9. 정리

- ML Kit Text Recognition v2는 **온디바이스, 무료, 한국어 지원** OCR
- `InputImage` → `TextRecognizer.process()` → `Text`(Block → Line → Element)
- 결과는 문자열이므로 **정규식/후처리**로 필요한 정보 추출
- CameraX `ImageAnalysis`와 연동 시 인식 완료 후 `imageProxy.close()`
- 회전, 초점, 관심 영역 crop이 정확도에 큰 영향
