---
title: (Android/System) MediaStore — 사진/동영상 접근 (Scoped Storage)
tags: [ Android, MediaStore ]
style: fill
color: dark
description: Scoped Storage 환경에서 MediaStore로 사진과 동영상을 조회하고 저장하는 방법과 Photo Picker, 미디어 권한 변화, IS_PENDING 처리를 정리합니다.
---

---

## 1. Scoped Storage란?

Android 10(API 29)부터 앱은 **자신의 전용 폴더 외의 저장소에 자유롭게 접근할 수 없습니다.**
공유 저장소의 사진/동영상/오디오는 **MediaStore API**를 통해서만 접근합니다.

```
앱 전용 저장소 (filesDir, getExternalFilesDir)  → 권한 없이 자유롭게 사용
공유 미디어 (갤러리, 음악)                       → MediaStore 사용
문서/다운로드 등 일반 파일                       → Storage Access Framework (SAF)
```

> 파일 경로(`File`)로 직접 접근하던 코드는 동작하지 않습니다. **Uri**를 기준으로 다루세요.

---

## 2. 권한 정리

| 상황 | Android 13+ | Android 10~12 |
|------|-------------|---------------|
| 내가 저장한 미디어 쓰기/읽기 | 권한 불필요 | 권한 불필요 |
| **다른 앱의** 사진/동영상 읽기 | `READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO` | `READ_EXTERNAL_STORAGE` |
| 사용자가 직접 선택 | **Photo Picker (권한 불필요)** | Photo Picker |

```xml
<!-- Android 13+ -->
<uses-permission android:name="android.permission.READ_MEDIA_IMAGES" />
<uses-permission android:name="android.permission.READ_MEDIA_VIDEO" />
<!-- Android 12 이하 -->
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" android:maxSdkVersion="32" />
```

Android 14+에서는 사용자가 "일부 사진만 허용"을 선택할 수 있습니다(`READ_MEDIA_VISUAL_USER_SELECTED`).

---

## 3. 사진 선택 — Photo Picker (권장)

**권한 없이** 사용자가 선택한 사진/동영상만 받습니다. 가장 간단하고 프라이버시에 유리합니다.

```kotlin
val pickMedia = registerForActivityResult(ActivityResultContracts.PickVisualMedia()) { uri ->
    if (uri != null) showImage(uri)
}

pickMedia.launch(PickVisualMediaRequest(ActivityResultContracts.PickVisualMedia.ImageOnly))

// 여러 장
val pickMultiple = registerForActivityResult(ActivityResultContracts.PickMultipleVisualMedia(5)) { uris ->
    uris.forEach { /* ... */ }
}
```

선택만 필요하다면 **갤러리 전체를 조회하는 권한을 요청하지 마세요.**

---

## 4. 이미지 목록 조회

```kotlin
data class Image(val id: Long, val name: String, val uri: Uri)

fun loadImages(context: Context): List<Image> {
    val collection = MediaStore.Images.Media.EXTERNAL_CONTENT_URI
    val projection = arrayOf(
        MediaStore.Images.Media._ID,
        MediaStore.Images.Media.DISPLAY_NAME,
        MediaStore.Images.Media.DATE_ADDED
    )
    val sort = "${MediaStore.Images.Media.DATE_ADDED} DESC"

    val images = mutableListOf<Image>()
    context.contentResolver.query(collection, projection, null, null, sort)?.use { cursor ->
        val idCol = cursor.getColumnIndexOrThrow(MediaStore.Images.Media._ID)
        val nameCol = cursor.getColumnIndexOrThrow(MediaStore.Images.Media.DISPLAY_NAME)
        while (cursor.moveToNext()) {
            val id = cursor.getLong(idCol)
            images += Image(
                id,
                cursor.getString(nameCol),
                ContentUris.withAppendedId(collection, id)    // 이 Uri로 이미지를 로드
            )
        }
    }
    return images
}
```

> 쿼리는 **백그라운드 스레드**(코루틴 `Dispatchers.IO`)에서 실행하세요. 많은 항목은 Paging으로 나눠 가져오는 것이 좋습니다.

---

## 5. 이미지 저장 — 갤러리에 추가

```kotlin
suspend fun saveImage(context: Context, bitmap: Bitmap, name: String): Uri? = withContext(Dispatchers.IO) {
    val values = ContentValues().apply {
        put(MediaStore.Images.Media.DISPLAY_NAME, "$name.jpg")
        put(MediaStore.Images.Media.MIME_TYPE, "image/jpeg")
        if (Build.VERSION.SDK_INT >= 29) {
            put(MediaStore.Images.Media.RELATIVE_PATH, "${Environment.DIRECTORY_PICTURES}/MyApp")   // 저장 폴더
            put(MediaStore.Images.Media.IS_PENDING, 1)      // 쓰는 동안 다른 앱에 노출하지 않음
        }
    }

    val resolver = context.contentResolver
    val uri = resolver.insert(MediaStore.Images.Media.EXTERNAL_CONTENT_URI, values) ?: return@withContext null

    resolver.openOutputStream(uri)?.use { out ->
        bitmap.compress(Bitmap.CompressFormat.JPEG, 95, out)
    }

    if (Build.VERSION.SDK_INT >= 29) {
        values.clear()
        values.put(MediaStore.Images.Media.IS_PENDING, 0)   // 완료 → 갤러리에 보임
        resolver.update(uri, values, null, null)
    }
    uri
}
```

- 자신이 저장한 파일은 **권한 없이** 읽고 쓸 수 있습니다
- `IS_PENDING = 1`로 쓰는 동안 미완성 파일이 갤러리에 보이는 것을 막습니다
- `RELATIVE_PATH`는 `Pictures`, `DCIM`, `Movies` 등 해당 컬렉션의 허용된 폴더만 가능

---

## 6. 삭제/수정 — 다른 앱의 파일

내가 만들지 않은 미디어를 삭제/수정하려면 **사용자 확인**이 필요합니다 (Android 11+).

```kotlin
val pendingIntent = MediaStore.createDeleteRequest(contentResolver, listOf(uri1, uri2))
deleteLauncher.launch(IntentSenderRequest.Builder(pendingIntent.intentSender).build())
```

`createWriteRequest`, `createTrashRequest`도 같은 방식입니다. Android 10에서는 `RecoverableSecurityException`을 잡아 확인 창을 띄웁니다.

---

## 7. Uri 사용 팁

```kotlin
// 이미지 로드 (Glide/Coil은 Uri를 직접 지원)
Glide.with(this).load(uri).into(imageView)

// Bitmap으로 디코딩 (Android 9+)
val bitmap = ImageDecoder.decodeBitmap(ImageDecoder.createSource(contentResolver, uri))

// 스트림으로 읽기
contentResolver.openInputStream(uri)?.use { input -> /* ... */ }
```

`uri.path`로 파일 경로를 뽑아 `File`로 쓰려는 시도는 **Scoped Storage에서 실패**합니다. 필요하면 스트림을 앱 캐시로 복사해서 사용하세요.

---

## 8. 정리

- Android 10+는 공유 미디어를 **MediaStore(Uri)** 로만 접근, 파일 경로 직접 접근은 불가
- 사진 선택은 **Photo Picker**(권한 불필요)를 우선 사용
- 다른 앱의 미디어를 목록으로 읽으려면 Android 13+는 `READ_MEDIA_*`, 이하는 `READ_EXTERNAL_STORAGE`
- 저장은 `insert` + `RELATIVE_PATH` + **`IS_PENDING`** 으로 안전하게, 내 파일은 권한이 필요 없음
- 다른 앱 파일의 수정/삭제는 `createWriteRequest`/`createDeleteRequest`로 사용자 확인
