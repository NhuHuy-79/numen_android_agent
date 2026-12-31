---
name: error-handling
description: |
  Wrapper Result tổng quát, các kiểu lỗi, ánh xạ UiText, helper safeCall cho Retrofit và các extension function dành cho Android & Jetpack Compose - Result<T, E>, DataError, EmptyResult, map, onSuccess, onFailure. Sử dụng skill này khi định nghĩa kiểu lỗi, tạo Result wrapper, bọc lời gọi Retrofit trong Repository, xử lý luồng thành công/thất bại, map lỗi sang UiText trong Compose, hoặc làm việc với typed error ở bất kỳ tầng nào (data, domain, validation, auth). Kích hoạt với các cụm từ như "Result wrapper", "error handling", "xử lý lỗi", "DataError", "onSuccess", "onFailure", "EmptyResult", "map result", "error type", "validation error", "safeCall", "UiText", hoặc "typed errors".
---

# Xử Lý Lỗi Trong Android (Android Error Handling)

## Result Wrapper (`core:domain`)

Một kiểu `Result` tổng quát có định kiểu lỗi rõ ràng, dùng được ở mọi tầng — data, domain, presentation, validation — bất cứ nơi nào một hàm có thể thành công hoặc thất bại với lỗi đã được định nghĩa.

```kotlin
interface Error

private typealias RootError = Error

sealed interface Result<out D, out E : RootError> {
    data class Success<out D>(val data: D) : Result<D, Nothing>
    data class Error<out E : RootError>(val error: E) : Result<Nothing, E>
}

typealias EmptyResult<E> = Result<Unit, E>
```

---

## Các Extension Helper (`core:domain`)

Đặt cùng nơi với định nghĩa `Result`:

```kotlin
inline fun <T, E : Error, R> Result<T, E>.map(
    map: (T) -> R
): Result<R, E> {
    return when (this) {
        is Result.Error -> Result.Error(error)
        is Result.Success -> Result.Success(map(this.data))
    }
}

inline fun <T, E : Error> Result<T, E>.onSuccess(
    action: (T) -> Unit
): Result<T, E> {
    return when (this) {
        is Result.Error -> this
        is Result.Success -> {
            action(this.data)
            this
        }
    }
}

inline fun <T, E : Error> Result<T, E>.onFailure(
    action: (E) -> Unit
): Result<T, E> {
    return when (this) {
        is Result.Error -> {
            action(error)
            this
        }
        is Result.Success -> this
    }
}

fun <T, E : Error> Result<T, E>.asEmptyResult(): EmptyResult<E> {
    return map { }
}
```

Tất cả helper đều trả về `Result` để có thể gọi nối tiếp (chain):
```kotlin
repository.saveNote(note)
    .onSuccess { /* cập nhật UI */ }
    .onFailure { /* hiển thị lỗi */ }
    .asEmptyResult()
```

---

## Các Kiểu Lỗi Dùng Chung (`core:domain`)

### DataError

```kotlin
sealed interface DataError : Error {
    enum class Network : DataError {
        BAD_REQUEST,
        REQUEST_TIMEOUT,
        UNAUTHORIZED,
        FORBIDDEN,
        NOT_FOUND,
        CONFLICT,
        TOO_MANY_REQUESTS,
        NO_INTERNET,
        PAYLOAD_TOO_LARGE,
        SERVER_ERROR,
        SERVICE_UNAVAILABLE,
        SERIALIZATION,
        UNKNOWN
    }

    enum class Local : DataError {
        DISK_FULL,
        NOT_FOUND,
        UNKNOWN
    }
}
```

### Lỗi Riêng Theo Tính Năng (Feature-Specific Errors)

Mỗi feature tự định nghĩa kiểu lỗi riêng bằng cách implement `Error`:

```kotlin
enum class PasswordValidationError : Error {
    TOO_SHORT,
    NO_UPPERCASE,
    NO_DIGIT
}

// Dùng kèm Result — luôn trả về một lỗi duy nhất, không trả về danh sách lỗi:
fun validatePassword(pw: String): EmptyResult<PasswordValidationError>
```

Không hỗ trợ trả về nhiều lỗi validation cùng lúc — mỗi `Result` luôn đại diện cho một lỗi duy nhất.

---

## Nguyên Tắc Xử Lý Exception

Không ném exception cho các lỗi đã dự liệu trước — luôn trả về `Result.Error`. Bắt exception đúng tầng chịu trách nhiệm:

- **DataSource không xử lý lỗi** (không bọc `Result`, không `try/catch` lỗi mạng/DB). DataSource chỉ thực hiện gọi API / truy vấn DB và trả về dữ liệu thô (như `Response<T>`, DTO, Entity).
- **Repository (hoặc các class cùng cấp)** chịu trách nhiệm gọi `safeCall` / bắt exception từ DataSource và chuyển đổi sang `Result.Error`.

| Nguồn phát sinh exception | Nơi bắt & xử lý | Ví dụ |
|---|---|---|
| HTTP / mạng (Retrofit / OkHttp) | Repository (hoặc class cùng cấp) | `UnknownHostException` → `DataError.Network.NO_INTERNET` |
| Database / ổ đĩa (Room / SQLite) | Repository (hoặc class cùng cấp) | `SQLiteFullException` → `DataError.Local.DISK_FULL` |
| Nghiệp vụ (Business logic) | Domain layer | Dữ liệu không hợp lệ → `Result.Error(PasswordValidationError.TOO_SHORT)` |
| Presentation | Presentation layer | Bắt và map sang `Result.Error` ngay tại tầng này |

> **Coroutine Cancellation:** Tuyệt đối không nuốt `CancellationException` bên trong khối `catch (e: Exception)`. Luôn rethrow để structured concurrency (như `viewModelScope`) hủy coroutine đúng cách.

---

## Helper `safeCall` Cho Retrofit (`core:data`)

Bọc các lời gọi `suspend` của Retrofit trả về `retrofit2.Response<T>` để map exception mạng và HTTP status code sang `Result<T, DataError.Network>`:

```kotlin
suspend inline fun <reified T> safeCall(
    execute: suspend () -> Response<T>
): Result<T, DataError.Network> {
    val response = try {
        execute()
    } catch (e: CancellationException) {
        throw e
    } catch (e: SocketTimeoutException) {
        return Result.Error(DataError.Network.REQUEST_TIMEOUT)
    } catch (e: UnknownHostException) {
        return Result.Error(DataError.Network.NO_INTERNET)
    } catch (e: ConnectException) {
        return Result.Error(DataError.Network.NO_INTERNET)
    } catch (e: SerializationException) { // Hoặc JsonParseException (Gson) / JsonDataException (Moshi)
        return Result.Error(DataError.Network.SERIALIZATION)
    } catch (e: IOException) {
        return Result.Error(DataError.Network.NO_INTERNET)
    } catch (e: Exception) {
        return Result.Error(DataError.Network.UNKNOWN)
    }

    return responseToResult(response)
}

inline fun <reified T> responseToResult(
    response: Response<T>
): Result<T, DataError.Network> {
    return when (response.code()) {
        in 200..299 -> {
            val body = response.body()
            when {
                body != null -> Result.Success(body)
                T::class == Unit::class -> Result.Success(Unit as T)
                else -> Result.Error(DataError.Network.SERIALIZATION)
            }
        }
        400 -> Result.Error(DataError.Network.BAD_REQUEST)
        401 -> Result.Error(DataError.Network.UNAUTHORIZED)
        403 -> Result.Error(DataError.Network.FORBIDDEN)
        404 -> Result.Error(DataError.Network.NOT_FOUND)
        408 -> Result.Error(DataError.Network.REQUEST_TIMEOUT)
        409 -> Result.Error(DataError.Network.CONFLICT)
        413 -> Result.Error(DataError.Network.PAYLOAD_TOO_LARGE)
        429 -> Result.Error(DataError.Network.TOO_MANY_REQUESTS)
        503 -> Result.Error(DataError.Network.SERVICE_UNAVAILABLE)
        in 500..599 -> Result.Error(DataError.Network.SERVER_ERROR)
        else -> Result.Error(DataError.Network.UNKNOWN)
    }
}
```

### Cách dùng: DataSource trả về dữ liệu thô, Repository xử lý lỗi

```kotlin
// Retrofit service
interface NoteApi {
    @GET("notes")
    suspend fun getNotes(): Response<List<NoteDto>>

    @POST("notes")
    suspend fun createNote(@Body request: CreateNoteRequest): Response<NoteDto>

    @DELETE("notes/{id}")
    suspend fun deleteNote(@Path("id") id: String): Response<Unit>
}

// DataSource — KHÔNG bọc Result hay xử lý lỗi
class RemoteNoteDataSource(
    private val noteApi: NoteApi
) {
    suspend fun getNotes(): Response<List<NoteDto>> = noteApi.getNotes()
    suspend fun deleteNote(id: String): Response<Unit> = noteApi.deleteNote(id)
}

// Repository (hoặc class cùng cấp) — nơi thực hiện error handling
class NoteRepositoryImpl(
    private val remoteDataSource: RemoteNoteDataSource
) : NoteRepository {

    override suspend fun getNotes(): Result<List<Note>, DataError.Network> {
        return safeCall { remoteDataSource.getNotes() }
            .map { dtos -> dtos.map { it.toDomain() } }
    }

    override suspend fun deleteNote(id: String): EmptyResult<DataError.Network> {
        return safeCall { remoteDataSource.deleteNote(id) }
    }
}
```

---

## Ánh Xạ Lỗi Sang `UiText` Cho Jetpack Compose (`core:presentation`)

### Wrapper `UiText`

Giúp tách việc truy cập string resource khỏi `ViewModel`, đồng thời hỗ trợ cả Jetpack Compose lẫn các API cần `Context` (như `Snackbar`, `Toast`):

```kotlin
sealed interface UiText {
    data class DynamicString(val value: String) : UiText
    class StringResource(
        @StringRes val id: Int,
        val args: Array<Any> = emptyArray()
    ) : UiText

    @Composable
    fun asString(): String {
        return when (this) {
            is DynamicString -> value
            is StringResource -> stringResource(id, *args)
        }
    }

    fun asString(context: Context): String {
        return when (this) {
            is DynamicString -> value
            is StringResource -> context.getString(id, *args)
        }
    }
}
```

### Extension `.toUiText()`

Mọi kiểu lỗi hiển thị cho người dùng cần có hàm extension `.toUiText()` **đầy đủ mọi nhánh (exhaustive)** — tránh dùng `else` để compiler báo lỗi nếu có kiểu lỗi mới chưa được map:

- **Module `presentation` của feature** — dành cho lỗi riêng của feature (ví dụ: `PasswordValidationError.toUiText()`)
- **`core:presentation`** — dành cho lỗi dùng chung giữa các feature (ví dụ: `DataError.toUiText()`)

Nếu một lỗi chỉ dùng nội bộ và không bao giờ hiển thị cho người dùng (ví dụ: tín hiệu retry), không cần viết `.toUiText()`.

```kotlin
// core:presentation
fun DataError.toUiText(): UiText {
    return when (this) {
        DataError.Network.BAD_REQUEST -> UiText.StringResource(R.string.error_bad_request)
        DataError.Network.REQUEST_TIMEOUT -> UiText.StringResource(R.string.error_request_timeout)
        DataError.Network.UNAUTHORIZED -> UiText.StringResource(R.string.error_unauthorized)
        DataError.Network.FORBIDDEN -> UiText.StringResource(R.string.error_forbidden)
        DataError.Network.NOT_FOUND -> UiText.StringResource(R.string.error_not_found)
        DataError.Network.CONFLICT -> UiText.StringResource(R.string.error_conflict)
        DataError.Network.TOO_MANY_REQUESTS -> UiText.StringResource(R.string.error_too_many_requests)
        DataError.Network.NO_INTERNET -> UiText.StringResource(R.string.error_no_internet)
        DataError.Network.PAYLOAD_TOO_LARGE -> UiText.StringResource(R.string.error_payload_too_large)
        DataError.Network.SERVER_ERROR -> UiText.StringResource(R.string.error_server)
        DataError.Network.SERVICE_UNAVAILABLE -> UiText.StringResource(R.string.error_service_unavailable)
        DataError.Network.SERIALIZATION -> UiText.StringResource(R.string.error_serialization)
        DataError.Network.UNKNOWN -> UiText.StringResource(R.string.error_unknown)
        DataError.Local.DISK_FULL -> UiText.StringResource(R.string.error_disk_full)
        DataError.Local.NOT_FOUND -> UiText.StringResource(R.string.error_not_found)
        DataError.Local.UNKNOWN -> UiText.StringResource(R.string.error_unknown)
    }
}
```

### Xử Lý Trong `ViewModel` & Jetpack Compose

```kotlin
// ViewModel
viewModelScope.launch {
    repository.getNotes()
        .onSuccess { notes ->
            _state.update { it.copy(notes = notes, error = null) }
        }
        .onFailure { error ->
            _state.update { it.copy(error = error.toUiText()) }
            // Hoặc gửi one-off event qua Channel để hiện Snackbar:
            // _events.send(NoteEvent.Error(error.toUiText()))
        }
}

// Composable
state.error?.let { error ->
    Text(text = error.asString())
}
```

---

## Khi Nào Dùng Kiểu Lỗi Nào

| Tình huống | Kiểu lỗi | Ví dụ kiểu trả về |
|---|---|---|
| Repository gọi API (Retrofit) | `DataError.Network` | `Result<List<Note>, DataError.Network>` |
| Repository truy vấn DB local (Room) | `DataError.Local` | `Result<Note, DataError.Local>` |
| Repository kết hợp nhiều nguồn dữ liệu | `DataError` (kiểu cha) | `Result<List<Note>, DataError>` |
| DataSource (Remote / Local) | Không bọc `Result` | `Response<List<NoteDto>>` / `NoteEntity` |
| Validation ở Domain | Enum implement `Error` | `EmptyResult<PasswordValidationError>` |
| Logic xác thực (Auth) | Enum implement `Error` | `Result<User, AuthError>` |

`Result` không chỉ giới hạn ở tầng data — hãy sử dụng ở bất cứ nơi nào một hàm có kết quả thành công và thất bại được định kiểu rõ ràng.
