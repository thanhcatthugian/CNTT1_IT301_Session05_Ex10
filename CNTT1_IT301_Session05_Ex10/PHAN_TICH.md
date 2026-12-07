# Phân tích và thiết kế: hàng chờ đơn ở bếp trung tâm

## 1. Input / Output

| Thao tác | Đầu vào | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `KitchenQueue(capacity)` | `capacity`: số nguyên dương (sức chứa tối đa của hàng chờ). | Khởi tạo đối tượng `KitchenQueue` với mảng tĩnh `_data` gồm `capacity` phần tử `None`, `_size = 0`. | `capacity` không phải kiểu `int` hoặc `capacity < 1` (ví dụ `0`, `-3`, `2.5`, `"3"`): ném ngoại lệ `ValueError("Sức chứa phải là số nguyên dương")`. |
| `enqueue(code)` | `code`: mã đơn hàng cần thêm vào cuối hàng. | Ghi `code` vào ô `_size - 1`, tăng `_size` lên 1 và trả về `True`. | Khi hàng đã đầy (`_size == _capacity`): không ghi đè, giữ nguyên hàng và trả về `False`. |
| `dequeue()` | Không có. | Lấy giá trị ở `_data[0]`, dịch toàn bộ các phần tử phía sau lên trước 1 ô, gán `None` vào ô cuối cũ, giảm `_size` đi 1 và trả về mã đơn đầu hàng. | Khi hàng rỗng (`_size == 0`): không thực hiện dịch chuyển và trả về `None`. |
| `peek()`, `size()`, `is_full()`, `to_list()` | Không có. | - `peek()`: trả về `_data[0]` (không xóa).<br>- `size()`: trả về `_size` (số nguyên).<br>- `is_full()`: trả về `True` nếu `_size == _capacity`, ngược lại `False`.<br>- `to_list()`: trả về list cắt từ đầu tới `_size` (`_data[:_size]`). | - `peek()` khi rỗng: trả về `None`.<br>- `size()` khi rỗng: trả về `0`.<br>- `is_full()` khi chưa đầy: trả về `False`.<br>- `to_list()` khi rỗng: code hiện tại trả về `None` (theo chuẩn chung thường là `[]`). |

## 2. Thông tin cần lưu thêm; vùng lưu trữ qua từng bước của bẫy 2
**Thông tin cần lưu thêm ngoài `_data`:**
* `_capacity`: lưu sức chứa tối đa cố định để kiểm tra điều kiện đầy hàng (`_size == _capacity`).
* `_size`: lưu số lượng đơn hiện đang có trong hàng để xác định vị trí ghi tiếp theo (`_size - 1` sau khi tăng), giới hạn vòng lặp dịch chuyển (`_size - 1`) và trạng thái rỗng (`_size == 0`).

**Diễn biến vùng lưu trữ `_data` qua từng bước chạy thử với `capacity = 3` (bao gồm các bẫy đầy hàng và rỗng hàng):**
| Bước | _data | Đầu hàng | Số đơn |
|---|---|---|---|
| Khởi tạo `q = KitchenQueue(3)` | `[None, None, None]` | `None` | `0` |
| `enqueue("GF1")`, `"GF2"`, `"GF3"` | `['GF1', 'GF2', 'GF3']` | `'GF1'` | `3` |
| Bẫy đầy: `enqueue("GF4")` $\rightarrow$ `False` | `['GF1', 'GF2', 'GF3']` | `'GF1'` | `3` |
| `dequeue()` $\rightarrow$ `'GF1'` (dịch trái) | `['GF2', 'GF3', None]` | `'GF2'` | `2` |
| `enqueue("GF5")` $\rightarrow$ `True` | `['GF2', 'GF3', 'GF5']` | `'GF2'` | `3` |
| `dequeue()` 3 lần $\rightarrow$ `'GF2'`, `'GF3'`, `'GF5'` | `[None, None, None]` | `None` | `0` |
| Bẫy rỗng: `dequeue()` lần 4 $\rightarrow$ `None` | `[None, None, None]` | `None` | `0` |

## 3. Công thức ô ghi và ô đầu hàng
Với cách cài đặt dịch chuyển phần tử mỗi khi lấy đơn ra, các đơn đang chờ luôn nằm dồn về phía bên trái của mảng `_data` (từ chỉ số `0` đến `_size - 1`):
* **Ô đầu hàng (đọc ở `peek()` và lấy ở `dequeue()`):** Luôn cố định ở chỉ số `0` (`self._data[0]`).
* **Ô ghi mới (trong `enqueue()`):** Sau khi tăng `self._size += 1`, vị trí ghi đơn mới nằm ngay cuối dãy hiện tại ở chỉ số `self._size - 1` (`self._data[self._size - 1] = code`).
* **Ô cần xóa tham chiếu thừa (trong `dequeue()`):** Sau khi dịch các phần tử từ `1` đến `_size - 1` sang trái 1 bước, ô cuối cùng trước đó ở chỉ số `self._size - 1` được gán lại thành `None` để tránh giữ tham chiếu thừa.
## 4. So với list và pop(0)
* **Điểm giống nhau:** Về mặt thuật toán, thao tác `dequeue()` trong code đang dùng vòng lặp `for i in range(self._size - 1)` để dịch từng phần tử sang trái 1 vị trí, có bản chất và chi phí thời gian $O(n)$ tương tự như thao tác `list.pop(0)` của Python.
* **Điểm khác nhau:**
  * **Cấp phát bộ nhớ:** `KitchenQueue` cấp phát trước một vùng nhớ cố định `[None] * capacity` ngay từ lúc khởi tạo và không bao giờ thay đổi kích thước mảng (không `append`, `pop`, `insert`, `del`), giúp kiểm soát chặt chẽ giới hạn đơn của bếp và tránh cấp phát lại bộ nhớ động như `list` thông thường.
  * **Dọn tham chiếu chủ động:** Khi lấy phần tử ra, mảng tĩnh tự gán `None` vào ô dư thừa để bộ thu gom rác (Garbage Collector) giải phóng đối tượng cũ.
  * **Tốc độ thực thi:** `list.pop(0)` được viết bằng ngôn ngữ C bên trong nhân Python nên chạy nhanh hơn vòng lặp `for` viết thuần bằng Python khi kích thước mảng lớn, dù cả hai đều cùng độ phức tạp $O(n)$.
## 5. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| | | |
| `q = KitchenQueue(3)`<br>Thêm `("GF1", "GF2", "GF3", "GF4")` | `[True, True, True, False]` | `[True, True, True, False]` |
| `q.dequeue()`, `q.peek()`, `q.to_list()` | Nấu: `'GF1'`, đầu: `'GF2'`, hàng: `['GF2', 'GF3']` | Nấu: `'GF1'`, đầu: `'GF2'`, hàng: `['GF2', 'GF3']` |
| `q.enqueue("GF5")`, `q.to_list()`, `q.is_full()` | Thêm: `True`, hàng: `['GF2', 'GF3', 'GF5']`, đầy: `True` | Thêm: `True`, hàng: `['GF2', 'GF3', 'GF5']`, đầy: `True` |
| `[q.dequeue() for _ in range(4)]`, `q.size()` | `['GF2', 'GF3', 'GF5', None]`, còn: `0` | `['GF2', 'GF3', 'GF5', None]`, còn: `0` |
| `big = KitchenQueue(50)` chạy 200.000 đơn (giữ tối đa 40 đơn chờ) | Đã nấu: `199960`, đang chờ: `40`, đầu hàng: `'GF199960'` | Đã nấu: `199960`, đang chờ: `40`, đầu hàng: `'GF199960'` |
| `KitchenQueue(0)`, `KitchenQueue(-3)`, `KitchenQueue(2.5)`, `KitchenQueue("3")` | Ném ngoại lệ `ValueError` | Ném ngoại lệ `ValueError("Sức chứa phải là số nguyên dương")` |
## 6. Độ phức tạp

| Thao tác | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `KitchenQueue(capacity)` | $O(C)$ (tạo mảng gồm $C$ phần tử `None`) | $O(C)$ cho mảng `_data` |
| `enqueue(code)` | $O(1)$ | $O(1)$ |
| `dequeue()` | $O(N)$ (dịch chuyển tối đa $N - 1$ phần tử sang trái) | $O(1)$ |
| `peek()` | $O(1)$ | $O(1)$ |
| `size()` | $O(1)$ | $O(1)$ |
| `is_full()` | $O(1)$ | $O(1)$ |
| `to_list()` | $O(N)$ (sao chép lát cắt gồm $N$ phần tử) | $O(N)$ (tạo list mới chứa $N$ phần tử trả về) |
