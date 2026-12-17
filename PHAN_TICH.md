# Phân tích lỗi: băng chuyền đóng gói cài bằng list đổi đầu cuối

## 1. _items sau bốn lần enqueue; peek đọc chỉ số nào

Sau bốn lần `enqueue` (`TK201`, `TK202`, `TK203`, `TK204`) bằng `insert(0, order)` trong mã cũ:
`_items = ['TK204', 'TK203', 'TK202', 'TK201']`.

- Đơn đứng đầu hàng (vào đầu tiên, sẽ đóng gói tiếp theo là `TK201`) nằm ở **cuối list** (chỉ số `3` hay `-1`).
- Hàm `peek()` lại đang đọc chỉ số `0` (`self._items[0]`), tức là đơn vừa vào (`TK204`) chứ không phải đơn đứng đầu hàng (`TK201`).

## 2. take_batch khi còn ít đơn

Ở lần gọi `take_batch(3)` thứ hai, băng chuyền chỉ còn 1 đơn (`TK204`). Tuy nhiên vòng lặp `for _ in range(k):` vẫn chạy đủ 3 lần và gọi `self._items.pop()` mà không kiểm tra danh sách đã rỗng hay chưa. Sau lần lấy đầu tiên, `_items` rỗng nên lần thứ hai báo `IndexError: pop from empty list`.

Cách sửa: chỉ lấy khi chưa đủ `k` đơn và băng chuyền vẫn còn đơn (`while len(batch) < k and self._items:`).

## 3. Chi phí enqueue; số đo

Khi băng chuyền đang có `i` đơn, lệnh `self._items.insert(0, order)` phải dịch toàn bộ `i` tham chiếu đang có sang phải 1 ô -> mỗi lần `enqueue` tốn O(n).

Tổng số tham chiếu dịch khi thêm 200.000 đơn là:
`0 + 1 + 2 + ... + 199.999 = 200.000 * 199.999 / 2 ≈ 20.000.000.000` (khoảng 20 tỷ lần dịch, O(n^2)).

| Số đơn | Thời gian thêm (giây) |
|---|---|
| 20.000 | 0,112 |
| 40.000 | 0,411 |
| 80.000 | 1,890 |

Phiên bản Python và máy đo: Python 3.13.13, Windows 11.

Nhận xét: khi số đơn tăng gấp đôi, thời gian thêm tăng khoảng 4 lần, đúng với độ phức tạp O(n^2).

## 4. Cách lưu mới; phương thức phải viết lại

Cách lưu mới: dùng `collections.deque` (`self._items = deque()`), thêm đơn ở cuối bằng `append()` và lấy đơn ở đầu bằng `popleft()`. Khi đó `enqueue`, `dequeue`, `peek` đều là O(1).

Các phương thức phải viết lại:
- `__init__`: đổi `[]` thành `deque()`.
- `enqueue`: đổi `insert(0, order)` thành `append(order)`.
- `dequeue`: đổi `pop()` thành `popleft()`.
- `take_batch`: đổi sang `while len(batch) < k and self._items:` và dùng `popleft()`.
(Hai phương thức `peek` đọc `self._items[0]` và `size` trả `len(self._items)` giữ nguyên cách gọi, lúc này `self._items[0]` đã là đúng đơn đứng đầu hàng.)

## 5. Big-O của take_batch

Mỗi lượt lấy `popleft()` và `batch.append(...)` tốn O(1). Vòng lặp chạy tối đa `min(k, n)` lần (với n là số đơn hiện có trên băng chuyền), nên Big-O thời gian của `take_batch(k)` là O(min(k, n)) (hay O(k)).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| Băng chuyền rỗng: `peek()`, `dequeue()`, `take_batch(3)` | `None`, `None`, `[]`, `size() == 0` | Đạt |
| Lô lớn hơn số đơn: có `A, B`, gọi `take_batch(5)` | `['A', 'B']`, `size() == 0` | Đạt |
| Lô bằng 0: có `A, B`, gọi `take_batch(0)` | `[]`, `size() == 2` | Đạt |
| Thêm xen kẽ lấy: thêm `A, B`, `dequeue()`, thêm `C`, `peek()`, `take_batch(2)` | `dequeue()` ra `'A'`, `peek()` ra `'B'`, `take_batch(2)` ra `['B', 'C']` | Đạt |

## 7. Nếu dùng list thêm ở cuối và pop(0)

Nếu giữ `list` nhưng thêm ở cuối bằng `append()` và lấy ở đầu bằng `pop(0)`, chi phí chỉ đổi chỗ giữa hai thao tác: `enqueue` nhanh thành O(1) nhưng `dequeue` (và mỗi lần lấy trong `take_batch`) lại thành O(n) do `pop(0)` phải dịch toàn bộ các phần tử phía sau sang trái.

Tính cả chu trình thêm và lấy n đơn thì tổng chi phí vẫn là O(n^2). Vì vậy **cả hai cách dùng list đều không đạt**; hàng đợi cần dùng `deque` (hoặc danh sách liên kết có `head`, `tail`) để cả hai đầu đều đạt O(1).
