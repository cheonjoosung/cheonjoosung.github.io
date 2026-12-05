---
title: (Android/System) App Widget 만들기 — RemoteViews
tags: [ Android, Widget ]
style: fill
color: dark
description: 홈 화면 App Widget의 AppWidgetProvider, RemoteViews, 위젯 정보 XML 구성과 클릭 처리, 주기적 갱신, Glance로 Compose 스타일 위젯 만드는 방법을 정리합니다.
---

---

## 1. App Widget이란?

홈 화면에 놓이는 **작은 정보 창**입니다 (날씨, 일정, 메모). 앱이 실행 중이 아니어도 홈 화면 프로세스에 표시되므로 **RemoteViews**로 UI를 전달합니다.

```
내 앱 프로세스                       홈 화면(런처) 프로세스
AppWidgetProvider ──RemoteViews──▶  위젯 표시
   (UI 구성 명령 전달)                 (제한된 뷰만 사용 가능)
```

---

## 2. 구성 요소

| 구성 | 역할 |
|------|------|
| `AppWidgetProvider` | 위젯 생명주기 이벤트 수신 (생성/갱신/삭제) |
| 위젯 레이아웃 XML | RemoteViews가 사용하는 UI |
| `appwidget-provider` XML | 크기, 갱신 주기, 미리보기 등 메타정보 |
| Manifest 등록 | Provider를 `<receiver>`로 등록 |

---

## 3. 위젯 정보 XML

```xml
<!-- res/xml/memo_widget_info.xml -->
<appwidget-provider xmlns:android="http://schemas.android.com/apk/res/android"
    android:minWidth="180dp"
    android:minHeight="110dp"
    android:targetCellWidth="3"
    android:targetCellHeight="2"
    android:updatePeriodMillis="0"
    android:initialLayout="@layout/widget_memo"
    android:previewLayout="@layout/widget_memo"
    android:resizeMode="horizontal|vertical"
    android:widgetCategory="home_screen" />
```

> `updatePeriodMillis`의 **최소 간격은 30분**이며 배터리를 위해 시스템이 더 늦출 수 있습니다. 정확한/빠른 갱신은 WorkManager나 앱 이벤트에서 직접 갱신 요청을 보내세요. `0`으로 두면 자동 갱신을 사용하지 않습니다.

---

## 4. 레이아웃 — RemoteViews가 지원하는 뷰만

```xml
<!-- res/layout/widget_memo.xml -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="12dp"
    android:background="@drawable/widget_bg">

    <TextView android:id="@+id/title" android:layout_width="wrap_content" android:layout_height="wrap_content"
        android:text="오늘의 메모" android:textStyle="bold" />
    <TextView android:id="@+id/content" android:layout_width="match_parent" android:layout_height="0dp"
        android:layout_weight="1" />
    <Button android:id="@+id/refresh" android:layout_width="wrap_content" android:layout_height="wrap_content"
        android:text="새로고침" />
</LinearLayout>
```

사용 가능한 뷰: `FrameLayout`, `LinearLayout`, `RelativeLayout`, `GridLayout`, `TextView`, `ImageView`, `Button`, `ProgressBar`, `ListView`, `GridView`, `StackView` 등 **제한적**입니다. 커스텀 뷰와 `ConstraintLayout`은 사용할 수 없습니다.

---

## 5. AppWidgetProvider

```kotlin
class MemoWidgetProvider : AppWidgetProvider() {

    // 위젯이 추가되거나 갱신 주기가 될 때
    override fun onUpdate(context: Context, manager: AppWidgetManager, appWidgetIds: IntArray) {
        appWidgetIds.forEach { id -> updateWidget(context, manager, id) }
    }

    override fun onReceive(context: Context, intent: Intent) {
        super.onReceive(context, intent)
        if (intent.action == ACTION_REFRESH) {
            val manager = AppWidgetManager.getInstance(context)
            val ids = manager.getAppWidgetIds(ComponentName(context, MemoWidgetProvider::class.java))
            onUpdate(context, manager, ids)
        }
    }

    companion object {
        const val ACTION_REFRESH = "com.example.widget.ACTION_REFRESH"

        fun updateWidget(context: Context, manager: AppWidgetManager, id: Int) {
            val views = RemoteViews(context.packageName, R.layout.widget_memo)
            views.setTextViewText(R.id.content, loadLatestMemo(context))

            // 위젯 클릭 → 앱 열기
            val openApp = PendingIntent.getActivity(
                context, 0, Intent(context, MainActivity::class.java), PendingIntent.FLAG_IMMUTABLE
            )
            views.setOnClickPendingIntent(R.id.title, openApp)

            // 버튼 클릭 → 위젯 갱신
            val refresh = PendingIntent.getBroadcast(
                context, 0,
                Intent(context, MemoWidgetProvider::class.java).setAction(ACTION_REFRESH),
                PendingIntent.FLAG_IMMUTABLE
            )
            views.setOnClickPendingIntent(R.id.refresh, refresh)

            manager.updateAppWidget(id, views)       // 갱신 적용
        }
    }
}
```

> `onUpdate`/`onReceive`는 **메인 스레드에서 짧게** 끝나야 합니다. DB나 네트워크 작업은 WorkManager나 `goAsync()`로 처리하고 완료 후 `updateAppWidget`을 호출하세요.

---

## 6. Manifest 등록

```xml
<receiver android:name=".MemoWidgetProvider" android:exported="false">
    <intent-filter>
        <action android:name="android.appwidget.action.APPWIDGET_UPDATE" />
    </intent-filter>
    <meta-data
        android:name="android.appwidget.provider"
        android:resource="@xml/memo_widget_info" />
</receiver>
```

---

## 7. 앱에서 위젯 갱신하기

데이터가 바뀌었을 때 위젯에도 즉시 반영합니다.

```kotlin
fun refreshWidgets(context: Context) {
    val manager = AppWidgetManager.getInstance(context)
    val ids = manager.getAppWidgetIds(ComponentName(context, MemoWidgetProvider::class.java))
    ids.forEach { MemoWidgetProvider.updateWidget(context, manager, it) }
}
```

---

## 8. 목록 위젯 — RemoteViewsService

```kotlin
class MemoListService : RemoteViewsService() {
    override fun onGetViewFactory(intent: Intent) = MemoListFactory(applicationContext)
}

class MemoListFactory(private val context: Context) : RemoteViewsService.RemoteViewsFactory {
    private var items = emptyList<Memo>()

    override fun onDataSetChanged() { items = loadMemos(context) }       // 백그라운드에서 호출됨
    override fun getCount() = items.size
    override fun getViewAt(position: Int) =
        RemoteViews(context.packageName, R.layout.widget_memo_item).apply {
            setTextViewText(R.id.itemText, items[position].text)
        }
    override fun onCreate() {}
    override fun onDestroy() {}
    override fun getLoadingView(): RemoteViews? = null
    override fun getViewTypeCount() = 1
    override fun getItemId(position: Int) = items[position].id
    override fun hasStableIds() = true
}
```

```kotlin
views.setRemoteAdapter(R.id.listView, Intent(context, MemoListService::class.java))
```

---

## 9. Glance — Compose 스타일 위젯

**Jetpack Glance**를 쓰면 RemoteViews를 직접 다루지 않고 Compose와 유사한 문법으로 위젯을 만듭니다.

```kotlin
class MemoWidget : GlanceAppWidget() {
    override suspend fun provideGlance(context: Context, id: GlanceId) {
        provideContent {
            Column(GlanceModifier.fillMaxSize().padding(12.dp).background(Color.White)) {
                Text("오늘의 메모", style = TextStyle(fontWeight = FontWeight.Bold))
                Text(loadLatestMemo(context))
                Button("새로고침", onClick = actionRunCallback<RefreshAction>())
            }
        }
    }
}

class MemoWidgetReceiver : GlanceAppWidgetReceiver() {
    override val glanceAppWidget = MemoWidget()
}
```

새 위젯은 Glance를 우선 고려하세요. 단, 모든 Compose 컴포넌트를 쓸 수 있는 것은 아니고 **Glance 전용 컴포저블**을 사용해야 합니다.

---

## 10. 설계 팁

- 위젯은 **한눈에 보이는 핵심 정보와 한 번의 동작**에 집중하세요 (복잡한 입력 UI는 앱으로)
- 크기 변경(`resizeMode`)과 다양한 셀 크기에서 깨지지 않게 테스트하세요
- 갱신을 자주 하면 배터리를 소모하므로 **변경이 있을 때만 갱신**하세요
- Android 12+의 둥근 모서리/동적 색상(`@android:dimen/system_app_widget_background_radius`)을 지원하면 자연스럽습니다
- 위젯 설정 화면(`configure` Activity)으로 사용자가 옵션을 고르게 할 수 있습니다

---

## 11. 정리

- App Widget은 홈 화면에서 동작하며 **RemoteViews**로 UI를 전달 (사용 가능한 뷰가 제한적)
- `appwidget-provider` XML + `AppWidgetProvider` + Manifest `<receiver>` 로 구성
- `onUpdate`에서 `RemoteViews`를 만들고 `updateAppWidget`으로 적용, 클릭은 `PendingIntent`
- 자동 갱신은 최소 30분, 즉시 갱신은 앱에서 직접 요청
- 목록은 `RemoteViewsService`, 최신 방식은 **Jetpack Glance**
