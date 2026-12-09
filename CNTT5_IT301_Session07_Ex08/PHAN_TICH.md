# PHAN TÍCH LỖI CHƯƠNG TRÌNH PHÁT NHẠC ZING MP3

## 1. Các lỗi hiện tại trong mã nguồn

### a) `next_song()`: Không kiểm tra biên trước khi dời `current`
- Lệnh `self.current = self.current.next` sẽ thất bại khi `self.current` là `None` (chưa phát bài nào) hoặc khi `self.current.next` là `None` (đang ở bài cuối).
- Khi `current` trở thành `None`, câu lệnh `return "Đang phát: " + self.current.value` sẽ ném `AttributeError: 'NoneType' object has no attribute 'value'`.

### b) `prev_song()`: Sai liên kết đang di chuyển
- Lệnh hiện tại là `self.current = self.current.next`, nhưng để lùi về bài trước phải di chuyển theo con trỏ `prev`, không phải `next`.
- Điều này khiến trình phát nhảy sang bài **sau** thay vì bài **trước**, gây ra lỗi cấu trúc danh sách.

### c) `play_first()`: Không xử lý danh sách rỗng
- Mã hiện tại luôn gán `self.current = self.head` mà không kiểm tra `self.head` có `None` không.
- Khi danh sách trống, sẽ gây `AttributeError` khi truy cập `self.current.value`.

### d) Không xử lý trường hợp `current` là `None`
- Cả `next_song()` và `prev_song()` đều không kiểm tra xem có đang phát bài nào không trước khi thao tác.

## 2. Trả lời câu hỏi phân tích

### Q1: Sau `play_first()` và `next_song()`, `current` đang ở node nào?
- Sau `play_first()`: `current` trỏ tới node **bài đầu** (head).
- Sau `next_song()`: `current` trỏ tới node **bài kế tiếp**.

### Q2: Lệnh `prev_song()` của mã hiện tại diyor `current` theo liên kết nào, tới node nào?
- Lệnh `self.current = self.current.next` khiến `current` di chuyển theo liên kết **next** (bài sau), tới node sau cùng trong danh sách.

### Q3: Ở lần bấm "Bài trước" thứ hai của mã hiện tại, `current` đang ở `ZM003`. Sau lệnh gán, `current` có giá trị gì? Vì sao dòng `return` báo `AttributeError`?
- Khi ở `ZM003` (bài cuối), `current.next` là `None`. Lệnh `self.current = self.current.next` gán `current = None`.
- Lúc này `self.current.value` sẽ truy cập thuộc tính `value` của `None`, gây `AttributeError: 'NoneType' object has no attribute 'value'`.

### Q4: Sau lỗi đó, trình phát còn biết bài đang phát là bài nào không? Vì sao phải kiểm tra biên trước khi diyor `current`, không phải sau?
- Trình phát **không còn biết** bài đang phát nào nữa vì `current` đã là `None`.
- Phải kiểm tra **trước** khi diyor `current` vì nếu không, `current` sẽ mất đi con trỏ đến bài đang phát và có thể trở thành `None`, khiến chương trình crash. Việc kiểm tra sau đã quá muộn vì dữ liệu đã bị mất.

### Q5: Viết điều kiện nhận biết "đang ở bài cuối" và "đang ở bài đầu" chỉ bằng `current`, không dùng `head`, `tail`.
- "Đang ở bài cuối": `current.next is None` (và `current` không phải `None`, nghĩa là đang phát bài cuối cùng).
- "Đang ở bài đầu": `current.prev is None` (và `current` không phải `None`, nghĩa là đang phát bài đầu tiên).

### Q6: Với trình phát mới mở, `current` là gì? `next_song()` của mã hiện tại báo lỗi gì, ở dòng nào?
- Với trình phát mới mở, `current` là `None` (khởi tạo trong `__init__`).
- `next_song()` báo lỗi ở dòng `return "Đang phát: " + self.current.value` vì `self.current` là `None`, không thể truy cập `value`.

### Q7: `play_first()` của mã hiện tại làm gì khi danh sách chưa có bài nào? Cần sửa thế nào?
- Mã hiện tại sẽ crash vì gán `self.current = self.head` (ở đây `head` là `None`) rồi truy cập `self.current.value`.
- Cần sửa: kiểm tra nếu `self.head is None` thì trả về "Danh sách phát đang trống.", ngược lại mới gán `self.current = self.head`.

### Q8: Mỗi lần bấm nút tốn bao nhiêu bước, dù danh sách có 3 bài hay 3.000 bài? Nếu danh sách phát là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu bước, vì sao?
- Với danh sách liên kết đôi: mỗi bấm nút tốn **O(1)** bước (chỉ cần di chuyển `current = current.next` hoặc `current = current.prev`).
- Nếu danh sách liên kết **đơn**: nút "Bài trước" tốn **O(n)** bước vì phải duyệt từ head đi qua tất cả các node để tìm bài trước, và không thể quay về bài trước nếu chỉ biết bài đang phát mà không có con trỏ ngược lại.

## 3. Các thay đổi cần thực hiện

1. `play_first()`: Thêm kiểm tra danh sách rỗng, trả về "Danh sách phát đang trống." nếu rỗng.
2. `next_song()`: Thêm kiểm tra `current is None` (trả về "Chưa phát bài nào.") và kiểm tra `current.next is None` (trả về "Đã ở bài cuối, không thể chuyển tiếp.").
3. `prev_song()`: Sửa `self.current.next` thành `self.current.prev`, thêm kiểm tra `current is None` và kiểm tra `current.prev is None` (trả về "Đã ở bài đầu, không thể lùi.").

## 4. Bảng trạng thái lỗi và sửa chữa

| Vị trí | Lỗi mô tả | Nguyên nhân | Sửa chữa |
|--------|-----------|-----------|----------|
| `next_song()` | Crash khi bấm "Bài tiếp theo" ở bài cuối | Không kiểm tra `current.next is None` trước khi diyor | Thêm kiểm tra và giữ `current` nguyên nếu đang ở bài cuối |
| `next_song()` | Crash khi chưa phát bài nào | `current` là `None`, không thể truy cập `.value` | Thêm kiểm tra `current is None` |
| `prev_song()` | Wrong direction - nhảy sang bài sau thay vì bài trước | Sử dụng `self.current.next` thay vì `self.current.prev` | Sửa thành `self.current.prev` |
| `prev_song()` | Crash khi bấm "Bài trước" ở bài đầu | Không kiểm tra `current.prev is None` trước khi diyor | Thêm kiểm tra và giữ `current` nguyên nếu đang ở bài đầu |
| `prev_song()` | Crash khi chưa phát bài nào | `current` là `None` | Thêm kiểm tra `current is None` |
| `play_first()` | Crash khi danh sách rỗng | Gán `current = self.head = None` rồi truy cập `.value` | Thêm kiểm tra `head is None` |
| `play_first()` | Không có thông báo cho danh sách rỗng | Thiếu trường hợp xử lý | Thêm trả về "Danh sách phát đang trống." |

## 5. Kết quả kiểm tra

- Chạy `python trinh_phat.py`: Kết quả khớp đúng mẫu expected (11 dòng chữ)
- Chạy `pytest -q`: 5/5 test pass