---
name: compose-overlay
description: |
  Kiến trúc quản lý hiển thị Dialog và BottomSheet trong Jetpack Compose bằng UI State thông qua sealed interface {Screen}Overlay (với trạng thái mặc định None) và Composable điều phối {Screen}OverlayDisplay xử lý bằng when. Sử dụng skill này bất cứ khi nào tạo, sửa hoặc review Dialog, AlertDialog, ModalBottomSheet, BottomSheet, Confirmation Dialog, hoặc bất kỳ lớp phủ (overlay) nào trên màn hình Compose thay vì dùng các cờ Boolean rời rạc trong UiState. Kích hoạt với các cụm từ như "Dialog", "AlertDialog", "BottomSheet", "ModalBottomSheet", "overlay", "popup", "mở dialog", "hiển thị bottom sheet", "xác nhận xóa", "OverlayDisplay", hoặc "state cho dialog".
---

# Kiến Trúc Compose Overlay (`{Screen}Overlay` & `{Screen}OverlayDisplay`)

## Nguyên Tắc Cốt Lõi

- **Không dùng biến `Boolean` rời rạc** (như `isDeleteDialogVisible: Boolean`, `showFilterSheet: Boolean`) kèm các biến dữ liệu tạm (`selectedNote: Note?`) trong `UiState`.
- Gom toàn bộ các Dialog, BottomSheet của một màn hình về **một `sealed interface` duy nhất** theo tên màn hình: `{Screen}Overlay`.
- Trạng thái không hiển thị overlay nào được biểu diễn tường minh bằng `data object None : {Screen}Overlay`.
- Dữ liệu mà Dialog hoặc BottomSheet cần để hiển thị được gói trực tiếp vào chính implementation của `{Screen}Overlay` đó — loại bỏ hoàn toàn nguy cơ mở overlay nhưng thiếu dữ liệu (`null`).
- Việc render overlay được tách riêng vào một Composable điều phối `{Screen}OverlayDisplay` và phân nhánh bằng `when` đầy đủ (exhaustive, không dùng `else`).
- Tại màn hình gốc (`{Screen}Screen`), phần nội dung chính (`{Screen}Content`) và `{Screen}OverlayDisplay` phải được đặt chung trong một `Box` với `Modifier.fillMaxSize()` và `contentAlignment` rõ ràng (ví dụ `Alignment.Center`).

---

## 1. Định Nghĩa `{Screen}Overlay`

Mỗi màn hình có nhu cầu hiển thị Dialog hoặc BottomSheet định nghĩa một `sealed interface` mang tên `{Screen}Overlay`:

- Dùng `data object None` cho trạng thái đóng (mặc định).
- Dùng `data object` cho các Dialog / BottomSheet tĩnh không cần tham số đầu vào.
- Dùng `data class` cho các Dialog / BottomSheet cần dữ liệu ngữ cảnh hoặc state riêng.

```kotlin
sealed interface NoteListOverlay {
    data object None : NoteListOverlay

    data class DeleteConfirmDialog(
        val noteId: String,
        val noteTitle: String
    ) : NoteListOverlay

    data class FilterBottomSheet(
        val selectedSort: SortOrder,
        val onlyFavorites: Boolean
    ) : NoteListOverlay

    data object BackupOptionsSheet : NoteListOverlay
}
```

### So sánh trực quan

```kotlin
// SAI — Dùng cờ Boolean rời rạc + dữ liệu nullable dễ lệch trạng thái
data class NoteListUiState(
    val notes: List<Note> = emptyList(),
    val showDeleteDialog: Boolean = false,
    val noteToDeleteId: String? = null,
    val noteToDeleteTitle: String? = null,
    val showFilterSheet: Boolean = false
)

// ĐÚNG — Gom về một trường overlay duy nhất
data class NoteListUiState(
    val notes: List<Note> = emptyList(),
    val overlay: NoteListOverlay = NoteListOverlay.None
)
```

---

## 2. Quản Lý Trạng Thái Overlay Trong `ViewModel`

`{Screen}UiState` chỉ giữ một trường `val overlay: {Screen}Overlay = {Screen}Overlay.None`. Mọi thao tác mở, cập nhật hoặc đóng overlay đều thực hiện qua việc cập nhật trường `overlay` này:

```kotlin
@HiltViewModel
class NoteListViewModel @Inject constructor(
    private val noteRepository: NoteRepository
) : ViewModel() {

    private val _uiState = MutableStateFlow(NoteListUiState())
    val uiState: StateFlow<NoteListUiState> = _uiState.asStateFlow()

    fun onRequestDeleteNote(noteId: String, noteTitle: String) {
        _uiState.update {
            it.copy(
                overlay = NoteListOverlay.DeleteConfirmDialog(
                    noteId = noteId,
                    noteTitle = noteTitle
                )
            )
        }
    }

    fun onOpenFilterSheet(currentSort: SortOrder, onlyFavorites: Boolean) {
        _uiState.update {
            it.copy(
                overlay = NoteListOverlay.FilterBottomSheet(
                    selectedSort = currentSort,
                    onlyFavorites = onlyFavorites
                )
            )
        }
    }

    fun onUpdateFilterInSheet(sort: SortOrder, onlyFavorites: Boolean) {
        _uiState.update { state ->
            val currentOverlay = state.overlay as? NoteListOverlay.FilterBottomSheet
                ?: return@update state
            state.copy(
                overlay = currentOverlay.copy(
                    selectedSort = sort,
                    onlyFavorites = onlyFavorites
                )
            )
        }
    }

    fun onDismissOverlay() {
        _uiState.update { it.copy(overlay = NoteListOverlay.None) }
    }

    fun onConfirmDelete(noteId: String) {
        onDismissOverlay()
        viewModelScope.launch {
            noteRepository.deleteNote(noteId)
        }
    }
}
```

---

## 3. Composable Điều Phối `{Screen}OverlayDisplay`

Toàn bộ logic gọi hiển thị các Dialog và BottomSheet của màn hình được gom vào một Composable có tên `{Screen}OverlayDisplay` và xử lý bằng `when (overlay)`:

- Nhánh `{Screen}Overlay.None -> Unit` không render thành phần UI nào.
- Từng nhánh `is ...` hoặc `data object` tận dụng smart-cast của Kotlin để truyền trực tiếp dữ liệu từ `overlay` xuống Dialog / BottomSheet tương ứng.
- **Không dùng nhánh `else`** trong `when` để trình biên dịch báo lỗi ngay khi thêm loại overlay mới mà quên xử lý hiển thị.

```kotlin
@Composable
fun NoteListOverlayDisplay(
    overlay: NoteListOverlay,
    onDismiss: () -> Unit,
    onConfirmDelete: (noteId: String) -> Unit,
    onChangeFilterInSheet: (SortOrder, Boolean) -> Unit,
    onApplyFilter: (SortOrder, Boolean) -> Unit,
    onSelectLocalBackup: () -> Unit
) {
    when (overlay) {
        NoteListOverlay.None -> Unit

        is NoteListOverlay.DeleteConfirmDialog -> {
            AlertDialog(
                onDismissRequest = onDismiss,
                title = { Text(text = "Xóa ghi chú") },
                text = { Text(text = "Bạn có chắc muốn xóa \"${overlay.noteTitle}\"?") },
                confirmButton = {
                    TextButton(onClick = { onConfirmDelete(overlay.noteId) }) {
                        Text(text = "Xóa")
                    }
                },
                dismissButton = {
                    TextButton(onClick = onDismiss) {
                        Text(text = "Hủy")
                    }
                }
            )
        }

        is NoteListOverlay.FilterBottomSheet -> {
            ModalBottomSheet(onDismissRequest = onDismiss) {
                FilterSheetContent(
                    selectedSort = overlay.selectedSort,
                    onlyFavorites = overlay.onlyFavorites,
                    onFilterChange = onChangeFilterInSheet,
                    onApplyClick = {
                        onApplyFilter(overlay.selectedSort, overlay.onlyFavorites)
                    }
                )
            }
        }

        NoteListOverlay.BackupOptionsSheet -> {
            ModalBottomSheet(onDismissRequest = onDismiss) {
                BackupOptionsContent(
                    onLocalBackupClick = onSelectLocalBackup,
                    onCancelClick = onDismiss
                )
            }
        }
    }
}
```

---

## 4. Kết Nối Vào Màn Hình (`{Screen}Screen`)

Tại màn hình chính, bọc cả phần nội dung chính (`{Screen}Content`) và `{Screen}OverlayDisplay` bên trong một `Box` có `Modifier.fillMaxSize()` và thiết lập `contentAlignment` (đảm bảo thứ tự xếp lớp và căn chỉnh cho cả native Dialog/BottomSheet lẫn custom overlay vẽ trực tiếp trên cây UI):

```kotlin
@Composable
fun NoteListScreen(
    viewModel: NoteListViewModel = hiltViewModel()
) {
    val uiState by viewModel.uiState.collectAsStateWithLifecycle()

    Box(
        modifier = Modifier.fillMaxSize(),
        contentAlignment = Alignment.Center
    ) {
        NoteListContent(
            notes = uiState.notes,
            onDeleteNoteClick = viewModel::onRequestDeleteNote,
            onFilterClick = {
                viewModel.onOpenFilterSheet(
                    currentSort = SortOrder.UPDATED_DESC,
                    onlyFavorites = false
                )
            }
        )

        NoteListOverlayDisplay(
            overlay = uiState.overlay,
            onDismiss = viewModel::onDismissOverlay,
            onConfirmDelete = viewModel::onConfirmDelete,
            onChangeFilterInSheet = viewModel::onUpdateFilterInSheet,
            onApplyFilter = { sort, onlyFavorites ->
                // Áp dụng bộ lọc và đóng sheet
                viewModel.onDismissOverlay()
            },
            onSelectLocalBackup = {
                viewModel.onDismissOverlay()
            }
        )
    }
}
```

---

## Tóm Tắt Quy Ước Đặt Tên

| Thành phần | Quy ước | Ví dụ (màn hình `Profile`) |
|---|---|---|
| Sealed interface đại diện nhóm overlay | `{Screen}Overlay` | `ProfileOverlay` |
| Trạng thái mặc định (không mở overlay) | `{Screen}Overlay.None` | `ProfileOverlay.None` |
| Thuộc tính trong `{Screen}UiState` | `val overlay: {Screen}Overlay = {Screen}Overlay.None` | `val overlay: ProfileOverlay = ProfileOverlay.None` |
| Composable điều phối hiển thị qua `when` | `{Screen}OverlayDisplay` | `ProfileOverlayDisplay` |
