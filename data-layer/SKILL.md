---
name: data-layer
description: |
  Các mẫu thiết kế Data Layer cho Android - data source, repository, DTO, mapper, Room entity, Retrofit/OkHttp, safeCall, lưu trữ token và offline-first. Sử dụng skill này khi viết hoặc review data source hoặc repository, tạo DTO hoặc Room entity, viết mapper, cấu hình Retrofit/OkHttp, xử lý lỗi mạng, hoặc triển khai refresh token. Kích hoạt với các cụm từ như "create a repository", "create a data source", "tạo repository", "tạo data source", "add a DAO", "Retrofit", "OkHttp", "write a mapper", "DTO", "Room entity", "network call", "token storage", hoặc "offline-first".
---

# Data Layer Trong Android

## Xử Lý Lỗi (Error Handling)

Skill này sử dụng `Result<T, E>`, `DataError`, `safeCall` và các extension helper được định nghĩa trong skill **error-handling**. Tham khảo skill đó để xem đầy đủ định nghĩa `Result`, `DataError` và các hàm `map` / `onSuccess` / `onFailure` / `asEmptyResult`.

> **Nguyên tắc phân tách trách nhiệm:** `DataSource` không bọc `Result` hay xử lý lỗi — chỉ gọi API / truy vấn DB và trả về dữ liệu thô (`Response<T>`, DTO, Entity). **Repository (hoặc các class cùng cấp)** mới là nơi thực hiện xử lý lỗi (`safeCall`, `try/catch` DB) và trả về `Result`.

---

## Data Source vs Repository

- **Data source** — truy cập một nguồn dữ liệu duy nhất (DB local, API remote, file system) và trả về dữ liệu thô.
- **Repository** — điều phối một hoặc nhiều data source (ví dụ: kết hợp remote API + local DB cho offline-first), map DTO/Entity sang Domain Model và xử lý lỗi trả về `Result`.

```kotlin
// Data source — chỉ truy cập 1 nguồn dữ liệu, trả về dữ liệu thô (không bọc Result)
interface NoteLocalDataSource {
    suspend fun getNotes(): List<NoteEntity>
    suspend fun insertAll(notes: List<NoteEntity>)
}

interface NoteRemoteDataSource {
    suspend fun fetchNotes(): Response<List<NoteDto>>
}

// Repository (hoặc class cùng cấp) — xử lý lỗi, map sang domain model, trả về Result
interface NoteRepository {
    suspend fun getNotes(): Result<List<Note>, DataError>
    suspend fun sync(): EmptyResult<DataError>
}
```

### Khi nào cần abstract data source

Không tạo `DataSource` interface và class triển khai chỉ để bọc một lệnh DAO/API rồi chuyển tiếp nguyên trạng. Mỗi lớp và interface bổ sung đều tạo thêm điều hướng và bảo trì; abstraction cần giải quyết một nhu cầu cụ thể.

Với feature nhỏ, một nguồn dữ liệu và luồng đơn giản, repository có thể gọi thẳng DAO hoặc API service. Giữ `Repository` interface ở domain khi presentation phụ thuộc vào nó; không suy ra từ đó rằng mọi DAO/API đều cần thêm một interface data source trung gian.

Tạo data source abstraction khi có lý do thực tế như:

- Repository điều phối nhiều thao tác hoặc nhiều nguồn, và việc gom các thao tác liên quan giúp làm rõ ranh giới.
- Có chiến lược nguồn dữ liệu cần thay đổi hoặc lựa chọn theo cấu hình, như cache/network, backend khác nhau, hay storage theo nền tảng.
- Hành vi truy cập nguồn dữ liệu đủ phức tạp để cần test riêng, trong khi fake DAO/API ở cấp repository làm test khó đọc hoặc khó kiểm soát.
- Nhiều consumer cần dùng chung một nhóm thao tác dữ liệu ổn định, hoặc ranh giới module cần che giấu chi tiết triển khai.

Trước khi thêm abstraction, nêu rõ nhu cầu mà nó đáp ứng. Nếu interface chỉ lặp lại chữ ký của DAO/API và không tạo ranh giới hữu ích, gọi thẳng DAO/API. Khi cần test repository, trước tiên cân nhắc fake DAO/API hoặc test tích hợp phù hợp; đừng thêm abstraction chỉ để mọi dependency đều là interface.

```kotlin
// Feature đơn giản: repository gọi API trực tiếp, không cần RemoteDataSource trung gian.
class NoteRepositoryImpl(
    private val noteApi: NoteApi
) : NoteRepository {
    override suspend fun getNotes(): Result<List<Note>, DataError> =
        safeCall { noteApi.getNotes() }
            .map { dtos -> dtos.map { it.toNote() } }
}

// Khi nguồn có hành vi/chiến lược riêng hoặc cần boundary để test độc lập,
// có thể tách interface và implementation data source.
interface NoteRemoteDataSource {
    suspend fun fetchNotes(): Response<List<NoteDto>>
}
```

---

## Hợp Đồng Tầng Domain (Domain Layer Contracts)

- Thuần Kotlin — không import các thư viện Android/framework.
- Chứa: domain model, **interface** của repository (hoặc service dùng bởi `ViewModel`), các kiểu lỗi (`Error`).
- **Mọi repository được `ViewModel` sử dụng phải có interface nằm ở `domain`** — đảm bảo `presentation` không phụ thuộc vào `data` và có thể thay implementation khi cần. Quy tắc này không bắt buộc tạo interface cho từng DAO/API hoặc data source.

---

## DTO và Domain Model

- Luôn tách biệt rõ ràng: DTO / Entity (tầng `data`) ↔ Domain Model (tầng `domain`).
- Không bao giờ dùng trực tiếp domain model làm Room entity hoặc Retrofit request/response body.
- Mapper là các extension function đơn giản đặt trong tầng `data` ngay cạnh DTO / Entity:

```kotlin
fun NoteDto.toNote(): Note = Note(id = id, title = title, ...)
fun Note.toNoteDto(): NoteDto = NoteDto(id = id, title = title, ...)
fun NoteEntity.toNote(): Note = Note(id = id, title = title, ...)
fun Note.toNoteEntity(): NoteEntity = NoteEntity(id = id, title = title, ...)
```

---

## Triển Khai (Implementations)

Đặt tên class triển khai theo đặc điểm riêng của nó — tránh đặt hậu tố chung chung kiểu `Impl` nếu có thể mô tả rõ hơn.

### Data source (chỉ khi abstraction có ích — nguồn đơn, không xử lý lỗi)

```kotlin
class RoomNoteDataSource(
    private val dao: NoteDao
) : NoteLocalDataSource {
    override suspend fun getNotes(): List<NoteEntity> = dao.getAllNotes()
    override suspend fun insertAll(notes: List<NoteEntity>) = dao.upsertAll(notes)
}

class RetrofitNoteDataSource(
    private val noteApi: NoteApi
) : NoteRemoteDataSource {
    override suspend fun fetchNotes(): Response<List<NoteDto>> = noteApi.getNotes()
}
```

### Repository (điều phối nguồn dữ liệu & xử lý lỗi)

```kotlin
class OfflineFirstNoteRepository(
    private val localDataSource: NoteLocalDataSource,
    private val remoteDataSource: NoteRemoteDataSource
) : NoteRepository {

    override suspend fun getNotes(): Result<List<Note>, DataError> {
        return when (val remoteResult = safeCall { remoteDataSource.fetchNotes() }) {
            is Result.Success -> {
                val notes = remoteResult.data.map { it.toNote() }
                localDataSource.insertAll(notes.map { it.toNoteEntity() })
                Result.Success(notes)
            }
            is Result.Error -> {
                try {
                    val cached = localDataSource.getNotes().map { it.toNote() }
                    if (cached.isNotEmpty()) Result.Success(cached) else remoteResult
                } catch (e: CancellationException) {
                    throw e
                } catch (e: Exception) {
                    Result.Error(DataError.Local.UNKNOWN)
                }
            }
        }
    }
}
```

Khi đã có lý do tạo abstraction, dùng tên mang tính mô tả như `RoomNoteDataSource`, `RetrofitNoteDataSource`, `OfflineFirstNoteRepository` để đọc tên là biết class bọc gì hoặc hoạt động theo chiến lược nào. Với luồng đơn giản, repository có thể dùng `NoteDao` hoặc `NoteApi` trực tiếp.

---

## Cấu Hình Retrofit & OkHttp (`core:data`)

Cấu hình `OkHttpClient` và `Retrofit` tập trung tại một nơi (và inject qua DI như Hilt/Koin):

```kotlin
object NetworkFactory {
    fun createOkHttpClient(
        authInterceptor: Interceptor,
        tokenAuthenticator: Authenticator,
        isDebug: Boolean
    ): OkHttpClient {
        return OkHttpClient.Builder()
            .addInterceptor(authInterceptor)
            .authenticator(tokenAuthenticator)
            .apply {
                if (isDebug) {
                    addInterceptor(
                        HttpLoggingInterceptor().apply {
                            level = HttpLoggingInterceptor.Level.BODY
                        }
                    )
                }
            }
            .build()
    }

    fun createRetrofit(
        baseUrl: String,
        okHttpClient: OkHttpClient,
        converterFactory: Converter.Factory
    ): Retrofit {
        return Retrofit.Builder()
            .baseUrl(baseUrl)
            .client(okHttpClient)
            .addConverterFactory(converterFactory)
            .build()
    }
}
```

---

## Helper `safeCall` Cho Retrofit (`core:data`)

Sử dụng `safeCall` / `responseToResult` trong **Repository (hoặc class cùng cấp)** để bọc lời gọi `Response<T>` từ `RemoteDataSource` hoặc `ApiService`. Xem chi tiết triển khai đầy đủ trong skill **error-handling**.

```kotlin
override suspend fun getNotes(): Result<List<Note>, DataError.Network> {
    return safeCall { remoteDataSource.fetchNotes() }
        .map { dtos -> dtos.map { it.toNote() } }
}
```

---

## Lưu Trữ Token (Token Storage)

Lưu trữ access token / refresh token bằng **DataStore** (đặt trong `core:data` hoặc module riêng `:core:auth` / `:feature:auth:data`).
- Dùng OkHttp `Interceptor` để đính kèm header `Authorization: Bearer <token>`.
- Dùng OkHttp `Authenticator` để tự động gọi API refresh token và lưu token mới khi gặp mã lỗi `401 Unauthorized`.

---

## Room Migrations

Ưu tiên dùng `@Database(autoMigrations = [AutoMigration(from = 1, to = 2)])`. Chỉ viết `Migration` thủ công khi thay đổi schema quá phức tạp không thể auto-migrate.

---

## Offline-First (khi dự án yêu cầu)

Áp dụng mô hình **Room là nguồn dữ liệu duy nhất (Single Source of Truth)**: tải dữ liệu từ network → lưu xuống Room → expose `Flow` từ DB lên `ViewModel`. `ViewModel` không quan sát trực tiếp response từ network.

Mô hình này là tùy chọn — chỉ áp dụng khi dự án cần hỗ trợ ngoại tuyến (offline).

---

## Quy Ước Đặt Tên (Naming Conventions)

| Thành phần | Quy ước | Ví dụ |
|---|---|---|
| Data source interface | `<Entity><Local/Remote>DataSource` | `NoteLocalDataSource`, `NoteRemoteDataSource` |
| Data source triển khai | Mô tả nguồn dữ liệu cụ thể | `RoomNoteDataSource`, `RetrofitNoteDataSource` |
| Retrofit API interface | `<Entity>Api` hoặc `<Feature>ApiService` | `NoteApi` |
| Repository interface | `<Entity>Repository` | `NoteRepository` |
| Repository triển khai | Mô tả chiến lược / đặc điểm riêng | `OfflineFirstNoteRepository` |
| DTO | `<Model>Dto` | `NoteDto` |
| Room entity | `<Model>Entity` | `NoteEntity` |
| Mapper | Extension function trên kiểu nguồn | `fun NoteDto.toNote()` |

---

## Checklist: Thêm Data Source Hoặc Repository Mới

- [ ] Định nghĩa domain model trong `feature:domain`
- [ ] Định nghĩa interface repository trong `feature:domain`
- [ ] Chỉ định nghĩa interface data source nếu có nhu cầu về độ phức tạp, thay thế nguồn, ranh giới module hoặc test độc lập; nếu không, repository dùng DAO/API trực tiếp
- [ ] Định nghĩa kiểu lỗi riêng của feature trong `feature:domain` (implement `Error`) — xem skill **error-handling**
- [ ] Định nghĩa DTO, Retrofit API interface và Room entity trong `feature:data`
- [ ] Viết mapper dạng extension function trong `feature:data`
- [ ] Nếu có data source abstraction, triển khai nó để truy cập nguồn dữ liệu; repository xử lý lỗi bằng `safeCall` / `Result`, điều phối và map sang domain model trong `feature:data`
