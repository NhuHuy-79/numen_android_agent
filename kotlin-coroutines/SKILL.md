---
name: kotlin-coroutines
description: |
  Kotlin Coroutines cho Android — hàm suspend, an toàn khi hủy (cancellation safety), structured concurrency, thực thi song song, đồng bộ hóa, coroutine scope, bọc code blocking và hủy hợp tác (cooperative cancellation). Sử dụng skill này bất cứ khi nào viết hoặc review coroutine, hàm suspend, coroutine scope, hoặc bất kỳ đoạn code Kotlin bất đồng bộ nào KHÔNG tập trung chủ yếu vào Flow. Kích hoạt với các cụm từ như "coroutine", "suspend", "async", "launch", "withContext", "Dispatchers", "ensureActive", "NonCancellable", "Mutex", "limitedParallelism", "coroutineScope", "supervisorScope", "viewModelScope", "application scope", "thực thi song song", "parallel execution", "blocking code", "runBlocking", "cancellation", "hủy coroutine", hoặc "yield".
---

# Kotlin Coroutines Trong Android

> Đối với các loại Flow, toán tử (operator), `stateIn`/`shareIn`, backpressure và thu thập gắn với vòng đời (lifecycle-aware collection), xem skill **kotlin-flow**.

## An Toàn Khi Hủy (Cancellation Safety): `ensureActive()`

Khi bắt `Exception` hoặc `Throwable` trong ngữ cảnh `suspend` có chứa nhiều lời gọi `suspend` tuần tự, **luôn** gọi `coroutineContext.ensureActive()` ở **dòng đầu tiên** của khối `catch`. Điều này ngăn việc vô tình nuốt mất `CancellationException` — nguyên nhân khiến coroutine vẫn tiếp tục chạy sau khi đã bị hủy và gây ra trạng thái dữ liệu không nhất quán.

**Đúng:**
```kotlin
suspend fun syncData() {
    try {
        val data = remoteDataSource.fetch()   // lời gọi suspend 1
        localDataSource.insert(data)          // lời gọi suspend 2
    } catch (e: Exception) {
        coroutineContext.ensureActive()       // ← DÒNG ĐẦU TIÊN — ném lại nếu đã bị hủy
        // Xử lý lỗi thực sự (mạng, DB, v.v.)
        logger.error("Sync failed", e)
    }
}
```

**Sai — nuốt mất `CancellationException`:**
```kotlin
suspend fun syncData() {
    try {
        val data = remoteDataSource.fetch()
        localDataSource.insert(data)
    } catch (e: Exception) {
        // LỖI: Nếu coroutine bị hủy giữa fetch() và insert(),
        // CancellationException sẽ bị bắt ở đây và nuốt mất một cách âm thầm.
        logger.error("Sync failed", e)
    }
}
```

Nếu khối `try` chỉ chứa một lời gọi `suspend` duy nhất hoặc không có lời gọi `suspend` nào, gọi `ensureActive()` vẫn là thói quen tốt dù ít nghiêm trọng hơn.

---

## `NonCancellable` Và Các Thao Tác Nguyên Tử (Atomic Operations)

| Tình huống | Cách tiếp cận |
|---|---|
| Công việc dọn dẹp (đóng tài nguyên, flush log) | `withContext(NonCancellable) { ... }` |
| Chuỗi nhiều lời gọi `suspend` bắt buộc phải hoàn thành hết | Inject `applicationScope`, khởi chạy trong scope đó |
| Nhiều thao tác ghi database phải đảm bảo tính nguyên tử | Room `withTransaction { }` |

**Dọn dẹp — `NonCancellable`:**
```kotlin
suspend fun disconnect() {
    withContext(NonCancellable) {
        socket.sendCloseFrame()
        socket.awaitClose()
    }
}
```

**Thao tác nhiều bước phải hoàn tất — `applicationScope`:**
```kotlin
class SyncRepository(
    private val applicationScope: CoroutineScope,
    private val remoteDataSource: RemoteDataSource,
    private val localDataSource: LocalDataSource
) {
    suspend fun syncAndNotify() {
        // Chạy độc lập với vòng đời của bên gọi.
        // Nếu ViewModel bị clear giữa chừng, quá trình này vẫn hoàn tất.
        applicationScope.launch {
            val data = remoteDataSource.fetch()
            localDataSource.insert(data)
            notificationService.notifyComplete()
        }.join() // tùy chọn: suspend cho đến khi xong
    }
}
```

**Database transaction — ưu tiên hơn `applicationScope` cho các thao tác DB:**
```kotlin
suspend fun moveNote(noteId: String, targetFolderId: String) {
    db.withTransaction {
        noteDao.removeFromCurrentFolder(noteId)
        noteDao.insertIntoFolder(noteId, targetFolderId)
    }
}
```

**Không bao giờ** dùng `withContext(NonCancellable)` cho logic nghiệp vụ hoặc các thao tác nhiều bước — nó ngăn coroutine bị hủy trong suốt khối lệnh đó, nên chỉ phù hợp cho tác vụ dọn dẹp ngắn gọn.

---

## Code Blocking Và Main Safety

**Quy tắc:** Không bao giờ gọi trực tiếp code blocking bên trong hàm `suspend` hoặc coroutine. Luôn bọc nó trong một class chuyên biệt cung cấp hàm `suspend` với dispatcher phù hợp.

| Loại công việc | Dispatcher |
|---|---|
| File I/O, mạng, database, đọc/ghi stream | `Dispatchers.IO` |
| Tác vụ nặng CPU (nén ảnh, parse JSON lớn, sắp xếp danh sách lớn) | `Dispatchers.Default` |

```kotlin
class FileReader(private val ioDispatcher: CoroutineDispatcher = Dispatchers.IO) {
    suspend fun readFile(path: Path): ByteArray = withContext(ioDispatcher) {
        path.toFile().readBytes()   // lệnh blocking — an toàn bên trong withContext(IO)
    }
}
```

```kotlin
class ImageCompressor(private val defaultDispatcher: CoroutineDispatcher = Dispatchers.Default) {
    suspend fun compress(bitmap: Bitmap, quality: Int): ByteArray = withContext(defaultDispatcher) {
        val stream = ByteArrayOutputStream()
        bitmap.compress(Bitmap.CompressFormat.JPEG, quality, stream)
        stream.toByteArray()
    }
}
```

**Không bao giờ dùng `Thread.sleep()` trong coroutine.** Hãy dùng `delay()` — nó tạm dừng (suspend) mà không chặn luồng (thread).

---

## Thực Thi Song Song (Parallel Execution)

**Quy tắc:** Không bao giờ chạy tuần tự hai hàm `suspend` độc lập nhau. Hãy dùng `async` hoặc các khối `launch` riêng biệt.

### Fail-fast — `coroutineScope + async`

Nếu một tác vụ lỗi, tất cả các tác vụ anh em (sibling) đều bị hủy:

```kotlin
suspend fun loadDashboard(): Dashboard = coroutineScope {
    val userDeferred = async { userRepository.getUser() }
    val statsDeferred = async { statsRepository.getStats() }
    val notificationsDeferred = async { notificationRepository.getRecent() }

    Dashboard(
        user = userDeferred.await(),
        stats = statsDeferred.await(),
        notifications = notificationsDeferred.await()
    )
}
```

### Độc lập — `supervisorScope + async`

Nếu một tác vụ lỗi, các tác vụ còn lại vẫn tiếp tục chạy:

```kotlin
suspend fun loadDashboard(): Dashboard = supervisorScope {
    val userDeferred = async { userRepository.getUser() }
    val statsDeferred = async {
        try {
            statsRepository.getStats()
        } catch (e: Exception) {
            coroutineContext.ensureActive()
            null  // stats là dữ liệu tùy chọn
        }
    }

    Dashboard(
        user = userDeferred.await(),
        stats = statsDeferred.await()
    )
}
```

### `awaitAll` để gom danh sách kết quả

```kotlin
suspend fun fetchAllPages(urls: List<String>): List<Page> = coroutineScope {
    urls.map { url ->
        async { api.fetchPage(url) }
    }.awaitAll()
}
```

### Các khối `launch` riêng biệt — khi không cần giá trị trả về

```kotlin
viewModelScope.launch {
    launch { analyticsTracker.trackScreenView("profile") }
    launch { prefetchService.prefetchRelatedData(userId) }
    // Cả hai chạy song song, không chặn lẫn nhau
}
```

---

## Đồng Bộ Hóa (Synchronization)

| Nhu cầu | Công cụ |
|---|---|
| Bảo vệ vùng tranh chấp (critical section) chỉ gồm code **`suspend`** | `Mutex` |
| Giới hạn **toàn bộ** việc thực thi (kể cả code không phải `suspend`) trên một luồng duy nhất | `limitedParallelism(1)` |

### `Mutex` — cho critical section chỉ có code `suspend`

```kotlin
class InMemoryCache<K, V> {
    private val mutex = Mutex()
    private val map = mutableMapOf<K, V>()

    suspend fun getOrPut(key: K, compute: suspend () -> V): V {
        mutex.withLock {
            map[key]?.let { return it }
            val value = compute()
            map[key] = value
            return value
        }
    }
}
```

### `limitedParallelism(1)` — giới hạn thực thi trên 1 luồng (thread confinement)

```kotlin
class TokenStorage(
    private val prefs: SharedPreferences
) {
    // Dispatcher đơn luồng — an toàn cho các lời gọi SharedPreferences không phải suspend
    private val dispatcher = Dispatchers.IO.limitedParallelism(1)

    suspend fun saveToken(token: String) = withContext(dispatcher) {
        prefs.edit().putString("token", token).commit()
    }

    suspend fun getToken(): String? = withContext(dispatcher) {
        prefs.getString("token", null)
    }
}
```

Dùng `Dispatchers.IO.limitedParallelism(1)` cho tác vụ I/O cần giới hạn đơn luồng, và `Dispatchers.Default.limitedParallelism(1)` cho tác vụ CPU cần giới hạn đơn luồng.

---

## Custom Scope Và Application Scope

Các coroutine scope tự tạo nên dùng `SupervisorJob()` để lỗi của một coroutine con không làm hủy toàn bộ scope:

```kotlin
val myScope = CoroutineScope(SupervisorJob() + Dispatchers.Default)
```

### Application Scope Trong Android

Khởi tạo trong class `Application` và inject qua DI (Hilt/Koin):

```kotlin
class MyApp : Application() {
    val applicationScope = CoroutineScope(SupervisorJob() + Dispatchers.Default)
}
```

```kotlin
// Ví dụ cung cấp qua DI (Koin / Hilt)
val appModule = module {
    single<CoroutineScope>(named("applicationScope")) {
        (androidApplication() as MyApp).applicationScope
    }
}
```

```kotlin
// Inject tại nơi cần dùng
class SyncRepository(
    @Named("applicationScope") private val applicationScope: CoroutineScope,
    private val api: Api,
    private val dao: NoteDao
) {
    suspend fun syncNotes() {
        applicationScope.launch {
            val notes = api.fetchNotes()
            dao.upsertAll(notes)
        }.join()
    }
}
```

**Khi nào dùng `applicationScope`:** Các thao tác nhiều bước cần sống lâu hơn vòng đời của `ViewModel` hoặc màn hình (ví dụ: tác vụ đồng bộ được kích hoạt từ một màn hình nhưng bắt buộc phải chạy xong ngay cả khi người dùng rời khỏi màn hình đó). Nếu các bước chỉ thuần túy là thao tác database, hãy ưu tiên dùng Room transaction thay vì `applicationScope`.

---

## Hủy Hợp Tác (Cooperative Cancellation)

### `ensureActive()` — kiểm tra nhẹ trong vòng lặp

```kotlin
suspend fun processItems(items: List<Item>) {
    for (item in items) {
        ensureActive()  // ném CancellationException nếu đã bị hủy — chi phí thấp, không nhường luồng
        processItem(item)
    }
}
```

### `yield()` — khi chuyển đổi code blocking sang `suspend`

```kotlin
suspend fun processLargeFile(file: File) = withContext(Dispatchers.IO) {
    file.bufferedReader().useLines { lines ->
        lines.forEach { line ->
            yield()  // kiểm tra trạng thái hủy VÀ nhường luồng cho các coroutine khác
            parseLine(line)
        }
    }
}
```

**Chọn `ensureActive()` cho vòng lặp** (nhẹ hơn — chỉ kiểm tra cờ trạng thái). **Chọn `yield()` khi bọc code blocking** (nhường luồng để các coroutine khác trên cùng dispatcher có cơ hội chạy).

---

## `runBlocking`

`runBlocking` **chỉ** được phép dùng trong các trường hợp sau:

1. **Test** — ưu tiên `runTest`, nhưng `runBlocking` có thể dùng cho các trường hợp đơn giản.
2. **Hàm `main()` thuần Kotlin** — điểm khởi chạy làm cầu nối vào thế giới `suspend`.
3. **Ngữ cảnh không thể launch coroutine VÀ chắc chắn đang chạy trên background thread** — ví dụ: Retrofit/OkHttp `Interceptor` (OkHttp đảm bảo chạy trên thread pool riêng của nó).

```kotlin
// Retrofit interceptor — hợp lệ vì OkHttp chạy interceptor trên background thread
class AuthInterceptor(private val tokenProvider: TokenProvider) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val token = runBlocking { tokenProvider.getToken() }
        val request = chain.request().newBuilder()
            .addHeader("Authorization", "Bearer $token")
            .build()
        return chain.proceed(request)
    }
}
```

**KHÔNG BAO GIỜ** dùng `runBlocking`:
- Trên Android main thread — sẽ làm đóng băng UI (ANR).
- Bên trong một coroutine đang chạy — chặn luồng và dễ gây deadlock.
- Trong bất kỳ code production Android nào đã có sẵn coroutine scope.

---

## Kiểm Thử (Testing)

Áp dụng các mẫu kiểm thử coroutine chuẩn gồm `runTest`, Turbine, `UnconfinedTestDispatcher` và `Dispatchers.setMain()`.

**Quy tắc để dễ test:** Inject `CoroutineDispatcher` vào mọi class có chuyển sang dispatcher khác Main **và** cần viết unit test. Nhờ đó bài test có thể thay thế `Dispatchers.IO` / `Dispatchers.Default` bằng test dispatcher:

```kotlin
class NoteRepository(
    private val api: NoteApi,
    private val dao: NoteDao,
    private val ioDispatcher: CoroutineDispatcher = Dispatchers.IO
) {
    suspend fun refreshNotes() = withContext(ioDispatcher) {
        val notes = api.fetchNotes()
        dao.upsertAll(notes)
    }
}
```

---

## Các Lỗi Thường Gặp (Common Mistakes)

| Lỗi thường gặp | Cách khắc phục |
|---|---|
| Bắt `Exception` mà không gọi `ensureActive()` | Thêm `coroutineContext.ensureActive()` ở dòng đầu tiên trong khối `catch` |
| Gọi tuần tự các hàm `suspend` độc lập | Dùng `async` + `awaitAll` hoặc các khối `launch` song song |
| Dùng `Thread.sleep()` trong coroutine | Thay bằng `delay()` |
| Dùng `withContext(NonCancellable)` cho logic nghiệp vụ | Dùng `applicationScope` hoặc Room DB transaction |
| Gọi `runBlocking` trên main thread | Dùng `viewModelScope.launch` hoặc scope phù hợp |
| Dùng `GlobalScope.launch` | Inject `applicationScope` thông qua DI |

---

## Checklist: Khi Viết Code Coroutine

- [ ] `ensureActive()` nằm ở dòng đầu tiên trong mọi `catch(e: Exception)` / `catch(e: Throwable)` ở ngữ cảnh `suspend` có nhiều lời gọi `suspend` tuần tự
- [ ] Không gọi code blocking nếu chưa bọc trong `withContext(Dispatchers.IO)` hoặc `withContext(Dispatchers.Default)`
- [ ] Các lời gọi `suspend` độc lập được chạy song song (`async` / `launch`), không chạy tuần tự
- [ ] `NonCancellable` chỉ dùng cho dọn dẹp (cleanup) — không dùng cho logic nghiệp vụ
- [ ] Các thao tác DB nhiều bước dùng Room transaction thay vì `applicationScope`
- [ ] Không dùng `runBlocking` trên main thread hoặc bên trong coroutine
- [ ] Dùng `delay()` thay cho `Thread.sleep()` trong mọi ngữ cảnh coroutine
- [ ] Đồng bộ hóa dùng đúng công cụ (`Mutex` cho code thuần `suspend`, `limitedParallelism(1)` cho thread confinement)
- [ ] Custom scope dùng `SupervisorJob()` kết hợp dispatcher phù hợp
- [ ] Không dùng `GlobalScope` — dùng `applicationScope` được inject qua DI
- [ ] Các vòng lặp có gọi `ensureActive()` để hỗ trợ hủy hợp tác
- [ ] Khi chuyển code blocking sang `suspend` có gọi `yield()` để hỗ trợ hủy hợp tác
