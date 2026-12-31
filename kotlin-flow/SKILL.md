---
name: kotlin-flow
description: |
  Kotlin Flow cho Android — các loại Flow (StateFlow, SharedFlow, callbackFlow, Channel), stateIn/shareIn, toán tử (operators), flowOn, backpressure, thu thập gắn với vòng đời (lifecycle-aware collection) và mô hình offline-first. Sử dụng skill này bất cứ khi nào viết hoặc review Flow, chuỗi xử lý reactive, các toán tử Flow, hoặc chuyển đổi callback sang Flow. Kích hoạt với các cụm từ như "Flow", "StateFlow", "SharedFlow", "MutableStateFlow", "MutableSharedFlow", "Channel", "callbackFlow", "stateIn", "shareIn", "flowOn", "collectLatest", "flatMapLatest", "flatMapConcat", "combine", "zip", "merge", "debounce", "distinctUntilChanged", "conflate", "buffer", "backpressure", "receiveAsFlow", "awaitClose", "reactive", "offline-first flow", "onStart", "onCompletion", "collectAsStateWithLifecycle", hoặc "repeatOnLifecycle".
---

# Kotlin Flow Trong Android

> Đối với an toàn khi hủy (cancellation safety), thực thi song song, đồng bộ hóa, coroutine scope và bọc code blocking, xem skill **kotlin-coroutines**.

## Lựa Chọn Loại Flow Phù Hợp

| Nhu cầu | Loại Flow |
|---|---|
| Lưu giữ trạng thái tại mọi thời điểm (UI state) | `MutableStateFlow` / `StateFlow` |
| Sự kiện có nhiều subscriber cùng lắng nghe (Bluetooth, WebSocket) | `MutableSharedFlow` / `SharedFlow` |
| Chuyển đổi callback hệ thống (cảm biến, vị trí, BLE) | `callbackFlow` — bắt buộc có `awaitClose` |
| Sự kiện một lần cho một subscriber duy nhất (điều hướng, snackbar) | `Channel` + `receiveAsFlow()` |
| Luồng reactive từ thư viện (Room, DataStore) | Trả về trực tiếp `Flow` có sẵn của thư viện |
| Luồng reactive tùy chỉnh thực sự cần phát nhiều giá trị | Builder `flow { }` — CHỈ dùng khi không có lựa chọn tốt hơn |

### `StateFlow` cho trạng thái được lưu giữ

```kotlin
private val _state = MutableStateFlow(ProfileState())
val state = _state.asStateFlow()

// Luôn cập nhật bằng .update { } — không bao giờ thay thế instance Flow
_state.update { it.copy(isLoading = true) }
```

### `SharedFlow` cho sự kiện nhiều subscriber

```kotlin
private val _bluetoothMessages = MutableSharedFlow<BluetoothMessage>(
    replay = 0,
    extraBufferCapacity = 64,
    onBufferOverflow = BufferOverflow.DROP_OLDEST
)
val bluetoothMessages = _bluetoothMessages.asSharedFlow()
```

- `replay = 0` — subscriber mới sẽ không nhận lại các sự kiện cũ.
- `extraBufferCapacity` — bộ đệm lưu tạm giá trị phát ra khi collector xử lý chậm.
- `onBufferOverflow` — chiến lược xử lý khi bộ đệm đầy.

### `callbackFlow` để chuyển đổi callback

```kotlin
fun observeLocationUpdates(
    locationClient: FusedLocationProviderClient,
    request: LocationRequest
): Flow<Location> = callbackFlow {
    val callback = object : LocationCallback() {
        override fun onLocationResult(result: LocationResult) {
            result.lastLocation?.let { trySend(it) }
        }
    }
    locationClient.requestLocationUpdates(request, callback, Looper.getMainLooper())

    awaitClose {                              // ← BẮT BUỘC
        locationClient.removeLocationUpdates(callback)
    }
}
```

**`awaitClose` là bắt buộc trong mọi `callbackFlow`.** Nếu thiếu, flow sẽ kết thúc ngay lập tức.

### `Channel` cho sự kiện một subscriber

```kotlin
private val _events = Channel<ProfileEvent>()
val events = _events.receiveAsFlow()
```

### Anti-pattern: Gọi tác vụ một lần (one-shot) trong `flow { }` builder

```kotlin
// SAI — đây chỉ là hàm suspend giả dạng thành Flow
fun getNotes(): Flow<List<Note>> = flow {
    val notes = repository.fetchNotes()
    emit(notes)
}

// ĐÚNG — viết thành hàm suspend bình thường
suspend fun getNotes(): List<Note> = repository.fetchNotes()
```

### Mô hình Offline-First

Trả về `Flow` reactive của Room làm nguồn dữ liệu duy nhất (Single Source of Truth). Kích hoạt cập nhật dữ liệu thông qua hàm `upsert`/`insert` ở nơi khác — không bao giờ gói thao tác tải-rồi-lưu vào trong `flow { }` builder:

```kotlin
// Repository
fun observeNotes(): Flow<List<Note>> = noteDao.observeAll()  // Flow reactive từ Room

suspend fun refreshNotes() {
    val remote = api.fetchNotes()
    noteDao.upsertAll(remote.map { it.toEntity() })
    // Flow của Room sẽ tự động phát ra dữ liệu mới
}
```

---

## `stateIn` Và `shareIn`

### Tầng `ViewModel` — luôn dùng `WhileSubscribed`

```kotlin
val state: StateFlow<ProfileState> = combine(
    userRepository.observeUser(userId),
    settingsRepository.observeSettings()
) { user, settings ->
    ProfileState(user = user.toUi(), settings = settings.toUi())
}
    .stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5_000L),
        initialValue = ProfileState()
    )
```

`WhileSubscribed(5_000L)` dừng upstream flow sau 5 giây kể từ khi subscriber cuối cùng ngắt kết nối. Điều này giúp vượt qua các thay đổi cấu hình (như xoay màn hình) mà không phải khởi động lại flow, đồng thời vẫn dọn dẹp tài nguyên khi màn hình thực sự đóng.

### Ngoài `ViewModel` — ưu tiên `Lazily`

```kotlin
class BluetoothRepository(
    private val applicationScope: CoroutineScope,
    private val bluetoothAdapter: BluetoothAdapter
) {
    val connectionState: StateFlow<ConnectionState> = observeConnectionState()
        .stateIn(
            scope = applicationScope,
            started = SharingStarted.Lazily,      // bắt đầu khi có collector đầu tiên, giữ nóng suốt vòng đời scope
            initialValue = ConnectionState.Disconnected
        )
}
```

Dùng `Lazily` ở ngoài `ViewModel` — chỉ khởi chạy khi có collector đầu tiên và duy trì nóng trong suốt vòng đời của scope. Chỉ dùng `Eagerly` nếu flow **bắt buộc** phải chạy ngay lập tức bất kể có collector hay không (rất hiếm).

### Chỉ có một subscriber? Đừng dùng `shareIn`

Nếu biết chắc chỉ có một subscriber duy nhất, hãy dùng `Channel` + `receiveAsFlow()` thay vì `shareIn`:

```kotlin
// SAI — dùng shareIn cho 1 subscriber duy nhất gây lãng phí tài nguyên
val events = eventFlow.shareIn(scope, SharingStarted.Lazily)

// ĐÚNG — dùng Channel cho 1 subscriber
private val _events = Channel<Event>()
val events = _events.receiveAsFlow()
```

### Cấu hình `SharedFlow` với `shareIn`

```kotlin
val messages: SharedFlow<Message> = messageFlow.shareIn(
    scope = applicationScope,
    started = SharingStarted.Lazily,
    replay = 1                                   // subscriber mới nhận lại giá trị phát ra gần nhất
)
```

- `replay = 0` — không phát lại, chỉ nhận các giá trị mới trong tương lai (mặc định).
- `replay = 1` — subscriber mới nhận ngay giá trị gần nhất.
- Cân nhắc kỹ xem `replay > 0` có thực sự phù hợp với ngữ cảnh sử dụng hay không.

---

## Các Toán Tử Flow (Flow Operators)

| Nhu cầu | Toán tử |
|---|---|
| Kết hợp các giá trị mới nhất từ N flow | `combine` |
| Ghép cặp 1:1 các giá trị từ hai flow | `zip` |
| Gộp tất cả giá trị phát ra thành một luồng chung | `merge` |
| Chuyển sang flow mới mỗi khi có giá trị mới (tìm kiếm) | `flatMapLatest` |
| Xử lý tuần tự từng flow con của mỗi giá trị phát ra | `flatMapConcat` |
| Chờ ngừng phát trong một khoảng thời gian (nhập liệu) | `debounce` |
| Bỏ qua các giá trị trùng lặp liên tiếp | `distinctUntilChanged` |

### Ví dụ pipeline tìm kiếm

```kotlin
val searchResults: StateFlow<List<Result>> = searchQuery
    .debounce(300L)                               // chờ người dùng tạm ngừng gõ
    .distinctUntilChanged()                       // bỏ qua nếu từ khóa không đổi
    .flatMapLatest { query ->                     // hủy lượt tìm kiếm cũ khi có từ khóa mới
        if (query.isBlank()) flowOf(emptyList())
        else searchRepository.search(query)
    }
    .stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5_000L),
        initialValue = emptyList()
    )
```

### `combine` — kết hợp giá trị mới nhất từ nhiều flow

```kotlin
val dashboardState: StateFlow<DashboardState> = combine(
    userRepository.observeUser(),
    notificationRepository.observeUnreadCount(),
    settingsRepository.observeTheme()
) { user, unreadCount, theme ->
    DashboardState(user = user, unreadCount = unreadCount, theme = theme)
}
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000L), DashboardState())
```

### `onStart` / `onCompletion` — xử lý side effect

```kotlin
repository.observeNotes()
    .onStart { _state.update { it.copy(isLoading = true) } }
    .onCompletion { _state.update { it.copy(isLoading = false) } }
    .collect { notes -> _state.update { it.copy(notes = notes) } }
```

---

## Vị Trí Đặt `flowOn`

**`flowOn` chỉ ảnh hưởng đến các toán tử PHÍA TRÊN (upstream).** Hãy đặt nó ngay sau các toán tử cần đổi dispatcher.

```kotlin
// ĐÚNG — flow{} và map{} chạy trên IO, collect() chạy trên dispatcher của bên gọi (Main)
flow { emit(readFromDisk()) }
    .map { parse(it) }
    .flowOn(Dispatchers.IO)       // ← ảnh hưởng đến flow{} và map{} ở phía trên
    .collect { updateUi(it) }     // chạy trên dispatcher của bên gọi (Main)

// SAI — map{} nằm phía dưới flowOn nên KHÔNG chạy trên Dispatchers.IO
flow { emit(readFromDisk()) }
    .flowOn(Dispatchers.IO)
    .map { parseHeavy(it) }       // ← chạy trên dispatcher của bên gọi (Main), không phải IO!
    .collect { updateUi(it) }
```

---

## Xử Lý Backpressure

| Chiến lược | Tình huống sử dụng | Hành vi |
|---|---|---|
| `collectLatest` | Tìm kiếm / cập nhật UI | Hủy lần xử lý trước đó khi có giá trị mới đến |
| `conflate` | Dữ liệu cảm biến, cập nhật liên tục | Bỏ qua các giá trị trung gian, chỉ giữ giá trị mới nhất |
| `buffer()` | Pipeline producer-consumer | Tách rời tốc độ phát và tốc độ tiêu thụ |

```kotlin
// Tìm kiếm — hủy thao tác xử lý đã lỗi thời
searchResults.collectLatest { results ->
    // Nếu có giá trị mới đến trong khi khối này đang chạy, khối này sẽ bị hủy
    renderResults(results)
}

// Cảm biến — chỉ quan tâm giá trị mới nhất
sensorFlow
    .conflate()
    .collect { reading -> updateDisplay(reading) }

// Producer-consumer — không làm chậm bên phát dữ liệu
dataStream
    .buffer(capacity = 64)
    .collect { item -> slowProcess(item) }
```

---

## Thu Thập Gắn Với Vòng Đời (Lifecycle-Aware Collection)

### Activity / Fragment — `repeatOnLifecycle`

```kotlin
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.state.collect { state ->
            // Chỉ thu thập khi lifecycle đạt ít nhất trạng thái STARTED.
            // Tự động hủy khi onStop và khởi động lại khi onStart.
            updateUi(state)
        }
    }
}
```

### Jetpack Compose — `collectAsStateWithLifecycle`

```kotlin
@Composable
fun ProfileScreen(viewModel: ProfileViewModel) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    // Tự động gắn với lifecycle — dừng thu thập khi composable rời khỏi composition hoặc app vào background
    ProfileContent(state = state)
}
```

---

## Kiểm Thử (Testing)

Áp dụng các mẫu kiểm thử Flow chuẩn gồm Turbine (`.test { awaitItem() }`), `runTest` và `UnconfinedTestDispatcher`.

---

## Các Lỗi Thường Gặp (Common Mistakes)

| Lỗi thường gặp | Cách khắc phục |
|---|---|
| `flow { emit(oneShot()) }` | Viết thành hàm `suspend fun` bình thường |
| Thiếu `awaitClose` trong `callbackFlow` | Luôn thêm `awaitClose { cleanup() }` |
| Đặt `flowOn` sai vị trí trong chuỗi | Đặt ngay phía dưới các toán tử upstream cần đổi dispatcher |
| Dùng `shareIn` khi chỉ có một subscriber | Dùng `Channel` + `receiveAsFlow()` |
| Dùng `stateIn(SharingStarted.Eagerly)` trong `ViewModel` | Dùng `WhileSubscribed(5_000L)` |
| Collect Flow không gắn với lifecycle | Dùng `repeatOnLifecycle` hoặc `collectAsStateWithLifecycle` |

---

## Checklist: Khi Viết Code Flow

- [ ] Loại Flow khớp với mục đích sử dụng (`StateFlow` cho state, `Channel` cho sự kiện 1 subscriber, `callbackFlow` cho callback)
- [ ] Mọi `callbackFlow` đều có `awaitClose`
- [ ] `stateIn` trong `ViewModel` sử dụng `WhileSubscribed(5_000L)`
- [ ] `stateIn` / `shareIn` ngoài `ViewModel` sử dụng `Lazily` trừ khi có lý do rõ ràng cho `Eagerly`
- [ ] `flowOn` được đặt ngay sau các toán tử upstream cần chuyển dispatcher
- [ ] Luồng chỉ có một subscriber dùng `Channel` + `receiveAsFlow()`, không dùng `shareIn`
- [ ] Không dùng `flow { emit(singleCall()) }` cho tác vụ một lần — dùng `suspend fun`
- [ ] Đã chọn chiến lược backpressure phù hợp khi producer nhanh hơn consumer
- [ ] Thu thập Flow ở tầng UI có gắn với lifecycle (`repeatOnLifecycle` hoặc `collectAsStateWithLifecycle`)
- [ ] Cấu hình `replay` và `extraBufferCapacity` của `SharedFlow` có chủ đích rõ ràng
