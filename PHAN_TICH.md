# Phân tích lỗi: nút "Bài trước" và "Bài tiếp theo"

## 1. `current` ở đâu sau `play_first()` và `next_song()`? `prev_song()` hiện tại dời theo liên kết nào?

- Sau `play_first()`, `current` trỏ tới node `ZM001` (node đầu tiên).
- Sau `next_song()`, `current` trỏ tới node `ZM002`.
- `prev_song()` trong mã cũ lại gán `self.current = self.current.next`, tức vẫn đi theo liên kết `next` (đi về phía sau), nên từ `ZM002` nó chuyển nhầm tới `ZM003` thay vì quay về `ZM001`.

## 2. Dòng lệnh cần sửa trong `prev_song`

Đổi:

```python
self.current = self.current.next
```

thành:

```python
self.current = self.current.prev
```

Cần kiểm tra `self.current` và `self.current.prev` trước khi thực hiện phép gán để không làm mất vị trí hiện tại ở đầu danh sách hoặc khi chưa phát bài nào.

## 3. Lần bấm "Bài trước" thứ hai: `current` thành gì? Vì sao `AttributeError`?

Theo mã cũ:

1. `play_first()` đưa `current` tới `ZM001`.
2. `next_song()` đưa `current` tới `ZM002`.
3. Lần `prev_song()` thứ nhất dùng nhầm `.next`, nên `current` chuyển tới `ZM003`.
4. Lần `prev_song()` thứ hai tiếp tục dùng `.next`. Vì `ZM003` là node cuối nên `ZM003.next` bằng `None`; phép gán làm `current` trở thành `None`.

Ngay sau đó, câu `return "Đang phát: " + self.current.value` cố đọc thuộc tính `value` của `None`, vì vậy phát sinh `AttributeError: 'NoneType' object has no attribute 'value'`.

## 4. Vì sao phải kiểm tra biên trước khi dời `current`?

Khi đã ở node biên, liên kết đi ra ngoài danh sách là `None`. Nếu gán `current` bằng liên kết đó trước, `current` sẽ mất tham chiếu tới node bài hát hiện tại. Kiểm tra trước giúp giữ nguyên `current` khi không thể đi tiếp hoặc lùi, đồng thời trả về đúng thông báo. Sau khi đã dời thành `None`, chương trình không còn con trỏ `current` hợp lệ để biết bài đang phát.

Các node vẫn được nối với nhau và `head`/`tail` vẫn giữ các điểm đầu/cuối, nhưng trạng thái bài đang phát trong `Player` đã bị mất vì `current` là `None`.

## 5. Điều kiện "đang ở bài cuối", "đang ở bài đầu" chỉ dùng `current`

- Đang ở bài cuối: `self.current is not None and self.current.next is None`.
- Đang ở bài đầu: `self.current is not None and self.current.prev is None`.

Phần kiểm tra `self.current is not None` cần có trước khi truy cập `.next` hoặc `.prev`.

## 6. Trình phát mới mở: `current` là gì? `next_song()` báo lỗi gì?

Khi tạo `Player` mới, `current` được khởi tạo bằng `None`. Trong mã cũ, `next_song()` thực hiện `self.current = self.current.next`; Python phải đọc `self.current.next` trong vế phải, nhưng `self.current` là `None`. Vì vậy lỗi là `AttributeError: 'NoneType' object has no attribute 'next'`, xảy ra ngay tại dòng gán trong `next_song()`.

## 7. `play_first()` khi danh sách chưa có bài: hiện tại làm gì, sửa thế nào?

Ở danh sách rỗng, `head` là `None`. Mã cũ gán `current = head`, nên `current` cũng là `None`, sau đó đọc `current.value` và gây `AttributeError: 'NoneType' object has no attribute 'value'`.

Cần kiểm tra `self.head is None` trước khi đọc `value`. Nếu danh sách rỗng, đặt `current = None` và trả về đúng thông báo `Danh sách phát đang trống.`. Nếu không rỗng, gán `current = head` rồi trả về mã bài đang phát.

## 8. Số bước mỗi lần bấm nút; nếu là danh sách liên kết đơn thì nút "Bài trước" tốn bao nhiêu?

Với danh sách liên kết đôi, `next_song()` và `prev_song()` chỉ kiểm tra `current`, kiểm tra một liên kết và có thể cập nhật `current` qua đúng một liên kết. Vì vậy mỗi lần bấm nút có thời gian **O(1)**, không phụ thuộc danh sách có 3 hay 3.000 bài. `play_first()` cũng gán trực tiếp `current = head`, nên là **O(1)**.

Nếu dùng danh sách liên kết đơn, mỗi node chỉ có `next`, không có `prev`. Muốn lùi từ `current`, chương trình phải bắt đầu từ `head` và duyệt tìm node có `next` trỏ tới `current`. Trong trường hợp xấu nhất phải đi qua gần toàn bộ `n` node, nên nút "Bài trước" có thời gian **O(n)**.

## Bảng trạng thái

| Thao tác | `current` trước | `current` sau | Thông báo trả về |
|---|---|---|---|
| `play_first()` | `None` | `ZM001` | `Đang phát: ZM001` |
| `next_song()` | `ZM001` | `ZM002` | `Đang phát: ZM002` |
| `prev_song()` | `ZM002` | `ZM001` | `Đang phát: ZM001` |
| `prev_song()` | `ZM001` | `ZM001` (giữ nguyên) | `Đã ở bài đầu, không thể lùi.` |
| `next_song()` ở `ZM003` | `ZM003` | `ZM003` (giữ nguyên) | `Đã ở bài cuối, không thể chuyển tiếp.` |
