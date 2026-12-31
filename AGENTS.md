# Ngôn ngữ & Giao tiếp
- Luôn giải thích, lập kế hoạch và viết comment/tài liệu bằng tiếng Việt ngắn gọn.
- Giữ tên class, hàm, biến và commit message bằng tiếng Anh theo chuẩn Kotlin.

# Stack & Kiến trúc
- **Nền tảng:** Android (Kotlin, Jetpack Compose, Material 3).
- **Kiến trúc:** MVVM + Clean Architecture (`data` / `domain` / `ui`).
- **DI & Async:** Hilt, Coroutines & `Flow`.
- **Network / Local:** Retrofit, Room.

# Quy tắc bắt buộc
- Không gọi API hoặc database trực tiếp trong `@Composable` hay `Activity`.
- Dùng `StateFlow` + `UiState` immutable và thu thập bằng `collectAsStateWithLifecycle()`.
- Không nuốt `CancellationException` khi xử lý `try/catch` trong coroutine.
- Không tự ý sửa file trong `build/`, file generated hoặc migration Room cũ.
- Chỉ sửa đúng phạm vi được yêu cầu; không tự refactor code không liên quan.

# Lệnh kiểm tra
- Build nhanh: `./gradlew :app:compileDebugKotlin`
- Chạy unit test (chỉ module vừa sửa): `./gradlew :app:testDebugUnitTest`
- Không chạy benchmark, profiler hoặc toàn bộ test suite trừ khi được yêu cầu rõ.

# Quy trình khi thực hiện tác vụ
1. Đọc các file liên quan trong repo để bám sát pattern sẵn có trước khi viết code mới.
2. Nếu tác vụ ảnh hưởng nhiều module hoặc đụng chạm schema/API/auth, nêu ngắn gọn kế hoạch và hỏi xác nhận trước khi sửa.
3. Sau khi sửa, kiểm tra import và chạy lệnh kiểm tra phù hợp ở trên nếu cần.