---
title: (Android/Performance) Android Profiler 사용법 — CPU, Memory, Network
tags: [ Android, Performance ]
style: fill
color: dark
description: Android Studio Profiler로 CPU 사용량과 메서드 호출, 메모리 할당과 힙 덤프, 네트워크 요청을 분석하는 방법과 성능 문제를 찾는 실전 흐름, Perfetto와 StrictMode 보조 도구를 정리합니다.
---

---

## 1. Android Profiler란?

Android Studio에서 **실행 중인 앱의 CPU, 메모리, 네트워크, 에너지** 사용을 실시간으로 보여주는 도구입니다.

```
Android Studio 하단 → Profiler 탭 → 앱 프로세스 선택
  ├─ CPU      : 어떤 함수가 시간을 쓰는가?
  ├─ Memory   : 객체가 얼마나 생성/유지되는가? 누수는?
  ├─ Network  : 어떤 요청이 느리고 크기는?
  └─ Energy   : 배터리를 많이 쓰는 원인은?
```

> 정확한 성능 측정을 위해 **실기기 + release와 비슷한 빌드**를 사용하세요. debug 빌드는 최적화가 꺼져 있어 실제보다 느립니다. 프로파일링용으로는 `debuggable` 상태의 release 빌드(`profileable`)가 적합합니다.

```xml
<!-- 릴리즈 빌드를 프로파일링 가능하게 (성능 영향 최소) -->
<application ...>
    <profileable android:shell="true" />
</application>
```

---

## 2. 시작하기

1. 기기 연결 후 앱 실행
2. **View → Tool Windows → Profiler** (또는 하단 Profiler 탭)
3. `+` → 기기와 프로세스 선택
4. 타임라인에서 CPU/Memory/Network를 클릭해 상세 화면으로 진입

---

## 3. CPU 프로파일링 — 느린 구간 찾기

### 3-1. 기록 방식

| 방식 | 설명 | 용도 |
|------|------|------|
| **Callstack Sample (Java/Kotlin)** | 주기적으로 호출 스택을 샘플링 | 가벼움, 전체 흐름 파악 |
| **Trace System Calls** | 시스템 수준(스케줄러, 프레임) 추적 | Jank, 스레드 상태 분석 |
| **Trace Java Methods** | 모든 메서드 진입/종료 기록 | 정확하지만 오버헤드 큼 |

### 3-2. 사용 흐름

```
Record 시작 → 느린 동작 수행 (스크롤, 화면 진입) → Stop
   ↓
Flame Chart / Top Down / Bottom Up 으로 분석
```

| 보기 | 읽는 법 |
|------|---------|
| **Flame Chart** | 가로=시간, 세로=호출 깊이. **넓은 막대**가 시간을 많이 쓰는 함수 |
| **Top Down** | 호출한 쪽에서 아래로 (어디서 시작됐나) |
| **Bottom Up** | 가장 시간 많이 쓴 함수부터 위로 (범인이 누구인가) |

### 3-3. 흔한 발견

```kotlin
// 메인 스레드의 무거운 작업이 Flame Chart에 넓게 보임
override fun onBindViewHolder(holder: VH, position: Int) {
    val bitmap = BitmapFactory.decodeFile(items[position].path)   // ❌ 바인딩 중 디코딩
    holder.image.setImageBitmap(bitmap)
}
// → 이미지 로더(Coil/Glide) 또는 백그라운드로 이동
```

- 메인 스레드(`main`)에서 **16ms(60fps)** 를 넘기는 작업이 Jank의 원인
- 같은 함수가 반복 호출되는지(불필요한 재계산, 재구성) 확인

### 3-4. 코드에 구간 이름 붙이기

```kotlin
// androidx.tracing:tracing-ktx
trace("loadFeed") {                 // Profiler/Perfetto에 구간으로 표시됨
    repository.loadFeed()
}
```

---

## 4. Memory 프로파일링 — 사용량과 누수

### 4-1. 타임라인 읽기

```
Java      : Kotlin/Java 객체 힙
Native    : C/C++ 메모리
Graphics  : 비트맵, GPU 버퍼
Stack/Code/Others
```

화면을 열고 닫는 동작을 **반복했을 때 그래프가 계속 올라가기만** 한다면 누수 가능성이 큽니다. 톱니 모양(GC로 내려옴)이면 정상입니다.

### 4-2. 주요 기능

| 기능 | 용도 |
|------|------|
| **Force GC** (휴지통 아이콘) | 강제 GC 후 남는 메모리 확인 |
| **Capture heap dump** | 특정 시점의 모든 객체 스냅샷 |
| **Record native/Java allocations** | 어느 코드에서 객체를 얼마나 생성하는지 |

### 4-3. 힙 덤프로 누수 찾기

```
1. 문제 화면 열었다 닫기를 3~5번 반복
2. Force GC
3. Capture heap dump
4. 클래스 필터에 "DetailActivity" 입력
   → Instance Count가 1 이상이면 (이미 닫았는데) 누수
5. 인스턴스 선택 → References 탭에서 누가 잡고 있는지 확인
```

> 누수 탐지는 LeakCanary가 더 편하지만, **메모리가 왜 이렇게 큰지**(큰 비트맵, 중복 객체) 분석할 때는 힙 덤프가 유용합니다.

### 4-4. 할당(Allocation) 추적

```kotlin
// 스크롤 중 초당 수천 개의 객체를 생성하면 GC가 자주 돌아 프레임이 끊김
override fun onDraw(canvas: Canvas) {
    val paint = Paint()                  // ❌ 매 프레임 객체 생성
    canvas.drawCircle(x, y, r, paint)
}
// → Paint를 필드로 한 번만 생성
```

Allocation 기록에서 **짧은 시간에 가장 많이 할당되는 클래스**를 찾아 재사용하도록 바꿉니다.

---

## 5. Network 프로파일링

(Android Studio 최신 버전에서는 **Network Inspector**로 분리되어 App Inspection 안에 있습니다.)

| 항목 | 확인 내용 |
|------|-----------|
| 타임라인 | 시간대별 송수신량 |
| 요청 목록 | URL, 상태 코드, 크기, 소요 시간 |
| 요청 상세 | 헤더, 바디(JSON), 응답 미리보기, 호출 스택 |

### 점검 포인트

- **같은 API를 반복 호출**하는가? → 캐싱, 중복 요청 제거
- 응답이 **불필요하게 큰가?** → 필드 줄이기, 페이징, 압축(gzip)
- 이미지 원본을 그대로 내려받는가? → 썸네일/리사이즈 URL 사용
- 요청이 **순차적으로 직렬 실행**되는가? → 독립적인 요청은 병렬 처리(`async`)

> OkHttp 사용 시 앱 코드 변경 없이 자동으로 요청이 잡힙니다. 직접 소켓/다른 클라이언트는 보이지 않을 수 있습니다.

---

## 6. 보조 도구

### 6-1. StrictMode — 메인 스레드 위반을 개발 중 즉시 발견

```kotlin
class MyApp : Application() {
    override fun onCreate() {
        super.onCreate()
        if (BuildConfig.DEBUG) {
            StrictMode.setThreadPolicy(
                StrictMode.ThreadPolicy.Builder()
                    .detectDiskReads()            // 메인 스레드 디스크 읽기
                    .detectDiskWrites()
                    .detectNetwork()              // 메인 스레드 네트워크
                    .penaltyLog()                 // Logcat에 경고
                    .build()
            )
            StrictMode.setVmPolicy(
                StrictMode.VmPolicy.Builder()
                    .detectLeakedClosableObjects()
                    .detectActivityLeaks()
                    .penaltyLog()
                    .build()
            )
        }
    }
}
```

### 6-2. 화면 렌더링 확인

- 개발자 옵션 → **GPU 렌더링 프로파일(막대로 표시)**: 프레임마다 16ms 선을 넘는지 시각화
- **Layout Inspector**: 뷰 계층 깊이, 과도한 중첩 확인

### 6-3. Perfetto / System Trace

CPU 스케줄링, 프레임 타임라인, 바인더 호출까지 보는 **시스템 수준 추적 도구**입니다. 시작 시간이나 Jank 원인이 앱 밖(시스템 호출, 락 경합)에 있을 때 사용합니다 (Profiler의 Trace System Calls 또는 `ui.perfetto.dev`).

---

## 7. 실전 분석 흐름

```
증상: "목록 화면 스크롤이 버벅인다"

1) CPU → Trace System Calls로 스크롤하며 기록
   → 메인 스레드에서 onBindViewHolder가 20ms 이상 → 이미지 디코딩 발견
2) Memory → 스크롤 중 Allocation 기록
   → Bitmap/ArrayList 생성이 폭증 → GC 빈번
3) Network → 같은 이미지를 반복 다운로드 → 캐시 미적용
4) 수정 후 같은 시나리오로 다시 측정해 개선 확인 (측정 → 수정 → 재측정)
```

> **추측하지 말고 측정하세요.** 느리다고 느끼는 부분과 실제 병목이 다른 경우가 많습니다. 수정 전/후를 같은 방법으로 비교해야 개선을 증명할 수 있습니다.

---

## 8. 정리

- Profiler는 **CPU, Memory, Network(Energy)** 를 실기기에서 분석하는 Android Studio 도구
- CPU는 **Flame Chart/Bottom Up**으로 메인 스레드의 긴 작업(16ms 초과)을 찾기
- Memory는 **Force GC + 힙 덤프**로 누수와 큰 객체, **Allocation 추적**으로 불필요한 생성 찾기
- Network는 중복 호출, 큰 응답, 직렬 요청을 점검
- StrictMode, Perfetto를 병행하고 **측정 → 수정 → 재측정** 순서를 지키기
