---
title: (Android/Performance) LeakCanary — 메모리 누수 탐지와 수정
tags: [ Android, Performance ]
style: fill
color: dark
description: LeakCanary로 Activity와 Fragment, ViewModel 메모리 누수를 자동 탐지하는 방법과 Leak Trace 읽는 법, 흔한 누수 원인과 수정 패턴, 릴리즈 빌드 제외 설정을 정리합니다.
---

---

## 1. 메모리 누수란?

더 이상 쓰지 않는 객체를 **다른 객체가 계속 참조**해서 GC가 회수하지 못하는 상태입니다.

```
Activity 종료 (더 이상 필요 없음)
   ↓
하지만 static 변수/싱글턴/스레드가 Activity를 참조하고 있음
   ↓
GC가 못 지움 → Activity와 연결된 View, 이미지까지 메모리에 남음
   ↓
화면을 반복해서 열수록 메모리 증가 → OutOfMemoryError, 앱 끊김
```

---

## 2. LeakCanary 설정

```kotlin
dependencies {
    // debug 빌드에만 포함 — 릴리즈 APK에는 들어가지 않음
    debugImplementation("com.squareup.leakcanary:leakcanary-android:2.14")
}
```

**이것으로 끝입니다.** 초기화 코드 없이 앱을 실행하면 자동으로 감시를 시작합니다.

### 자동 감시 대상

| 대상 | 감시 시점 |
|------|-----------|
| `Activity` | `onDestroy` 후 |
| `Fragment` / Fragment의 `View` | `onDestroy` / `onDestroyView` 후 |
| `ViewModel` | `onCleared` 후 |
| `RootView`, `Service` | 제거 후 |

---

## 3. 동작 원리

```
① 객체가 destroy되면 WeakReference로 감시 등록
② 5초 후 GC 실행
③ 여전히 살아있다면 → "누수 의심"
④ 힙 덤프(.hprof) 생성 → 분석
⑤ 누수 경로(Leak Trace) 알림 표시
```

화면을 열고 닫은 뒤 몇 초 기다리면 알림이 뜨고, 눌러서 **Leak Trace**를 확인합니다.

> 누수 알림이 뜨는 동안 앱이 잠시 멈출 수 있습니다 (힙 덤프 생성). 이것은 **debug 빌드에서만** 발생합니다.

---

## 4. Leak Trace 읽는 법

```
┬───
│ GC Root: Static field MyApp.currentActivity
│
├─ com.example.MyApp class
│    Leaking: NO (a class is never leaking)
│    ↓ static MyApp.currentActivity
│                  ~~~~~~~~~~~~~~~
├─ com.example.DetailActivity instance
│    Leaking: YES (Activity#mDestroyed is true)
│    ↓ DetailActivity.adapter
╰→ ...
```

| 표시 | 의미 |
|------|------|
| `GC Root` | 누수 경로의 시작 (static 필드, 스레드, 시스템 객체) |
| `Leaking: YES` | 이미 destroy된 객체 (잡혀 있으면 안 됨) |
| `Leaking: NO` | 아직 살아 있어야 하는 정상 객체 |
| `~~~~~~` 밑줄 | **누수를 일으킨 참조** — 이 참조를 끊어야 함 |

읽는 방법: 위(GC Root)에서 아래(누수 객체)로 이어진 **참조 사슬**을 따라가며 `Leaking: NO`에서 `Leaking: YES`로 바뀌는 지점의 참조(밑줄 표시)가 원인입니다.

---

## 5. 흔한 누수 원인과 수정

### 5-1. static/싱글턴에 Context 저장

```kotlin
// ❌ 누수: Activity가 싱글턴에 영원히 잡힘
object Analytics {
    lateinit var context: Context
    fun init(context: Context) { this.context = context }
}
Analytics.init(this)                       // this = Activity

// ✅ applicationContext 사용
Analytics.init(applicationContext)
```

### 5-2. 리스너/콜백 해제 누락

```kotlin
// ❌ 싱글턴에 리스너를 등록하고 해제하지 않음
class MainActivity : AppCompatActivity() {
    private val listener = OnLocationChanged { /* Activity 참조 */ }

    override fun onStart() { super.onStart(); LocationHub.register(listener) }
    // onStop에서 해제 누락 → LocationHub가 Activity를 계속 잡음
}

// ✅ 대칭으로 해제
override fun onStop() { super.onStop(); LocationHub.unregister(listener) }
```

### 5-3. Fragment의 ViewBinding 해제 누락

```kotlin
// ❌ Fragment는 살아있지만 View는 destroy됐는데 binding이 View를 계속 잡음
class ProfileFragment : Fragment() {
    private lateinit var binding: FragmentProfileBinding
}

// ✅ onDestroyView에서 null 처리
class ProfileFragment : Fragment() {
    private var _binding: FragmentProfileBinding? = null
    private val binding get() = _binding!!

    override fun onCreateView(...): View {
        _binding = FragmentProfileBinding.inflate(inflater, container, false)
        return binding.root
    }
    override fun onDestroyView() { super.onDestroyView(); _binding = null }   // 핵심
}
```

### 5-4. 코루틴/스레드가 Activity를 잡고 계속 실행

```kotlin
// ❌ GlobalScope는 Activity 종료와 무관하게 계속 실행
GlobalScope.launch { delay(60_000); textView.text = "done" }     // textView → Activity 참조

// ✅ 생명주기에 묶인 스코프
lifecycleScope.launch { delay(60_000); binding.text.text = "done" }
```

### 5-5. 내부 클래스/익명 객체와 Handler

```kotlin
// ❌ 익명 Runnable이 바깥 Activity를 암묵적으로 참조, 지연 메시지가 남아 있음
handler.postDelayed({ updateUi() }, 60_000)

// ✅ 종료 시 제거
override fun onDestroy() { super.onDestroy(); handler.removeCallbacksAndMessages(null) }
```

### 5-6. RecyclerView 어댑터 / 외부 라이브러리

- RecyclerView가 destroy된 뒤에도 어댑터가 Fragment를 참조하는 경우 → `onDestroyView`에서 `recyclerView.adapter = null`
- 타사 SDK 콜백은 `WeakReference`나 해제 API 확인

---

## 6. 누수 예외 처리 — 우리 코드가 아닌 경우

라이브러리나 OS 버그로 인한 누수는 직접 고칠 수 없습니다. 알려진 누수는 **무시 목록**에 넣어 노이즈를 줄입니다.

```kotlin
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        LeakCanary.config = LeakCanary.config.copy(
            referenceMatchers = AndroidReferenceMatchers.appDefaults +
                AndroidReferenceMatchers.instanceFieldLeak(
                    className = "com.thirdparty.SdkManager",
                    fieldName = "context",
                    description = "SDK 버그: 알려진 누수"
                )
        )
    }
}
```

LeakCanary는 이미 **안드로이드 프레임워크의 알려진 누수**는 기본 목록으로 무시합니다.

---

## 7. 테스트에서 활용

```kotlin
// androidTestImplementation("com.squareup.leakcanary:leakcanary-android-instrumentation:2.14")
class LeakTest {
    @get:Rule val rule = DetectLeaksAfterTestSuccess()      // 테스트가 끝난 뒤 누수가 있으면 실패 처리
}
```

CI에서 UI 테스트를 돌리면 **누수가 PR 단계에서 자동으로 걸러집니다.**

---

## 8. 사용 팁

- 새 화면을 만들 때마다 **열고 닫기를 반복**해 알림이 뜨는지 확인하는 습관
- 누수는 대부분 **"수명이 긴 객체가 수명이 짧은 객체를 참조"** 하는 구조 → Trace에서 이 관계를 찾기
- LeakCanary는 **debug 전용**: `debugImplementation`으로만 추가, release에 포함되면 안 됨
- 메모리 사용량 증가 원인을 더 깊이 볼 때는 Android Profiler의 힙 덤프와 병행

---

## 9. 정리

- 메모리 누수는 **destroy된 객체가 참조 때문에 GC되지 못하는 것**
- LeakCanary는 `debugImplementation` 한 줄로 Activity/Fragment/ViewModel 누수를 **자동 감지**
- Leak Trace에서 `Leaking: NO → YES`로 바뀌는 지점의 **밑줄 참조**가 원인
- 흔한 원인: Context 저장, 리스너 미해제, Binding 미해제, GlobalScope/Handler
- `applicationContext`, 생명주기 스코프, 대칭 해제로 수정하고 CI 테스트에도 연결
