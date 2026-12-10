# Phân tích lỗi: hàng chờ đóng gói cài bằng chuỗi nút

## 1. Chuỗi nút sau ba lần enqueue (mã hiện tại)

Truy vết từng lần `enqueue` trên mã khởi đầu:

1. `q.enqueue("TK101")`: `self.tail is None` là `True` → `head` và `tail` cùng trỏ tới nút `TK101` (`_size = 1`).
2. `q.enqueue("TK102")`: `self.tail is None` là `False` → vào nhánh `else`, gán `self.tail.next = Node("TK102")` (`TK101.next -> TK102`), **nhưng quên cập nhật `self.tail = node`** nên `tail` vẫn trỏ ở `TK101` (`_size = 2`).
3. `q.enqueue("TK103")`: `self.tail` vẫn đang trỏ tới `TK101` → vào nhánh `else`, gán `self.tail.next = Node("TK103")`, làm **`TK101.next` bị ghi đè** từ `TK102` sang `TK103` (`_size = 3`).

Sơ đồ chuỗi nút sau ba lần `enqueue`:

```text
head ──┐
       ▼
tail ──▶ [TK101 | next] ──▶ [TK103 | None]

Nút bị tách rời (mất liên kết): [TK102 | None]
```

- **`head` trỏ tới:** nút `TK101`.
- **`tail` trỏ tới:** nút `TK101` (không di chuyển sang nút mới thêm).
- **Nút `TK102` nằm ở đâu:** nằm trơ trọi bên ngoài chuỗi liên kết (không có `head`, `tail` hay trường `next` nào trỏ tới nó).
- **Vì sao `TK102` bị mất:** do nhánh `else` của `enqueue` chỉ nối `self.tail.next = node` mà không cập nhật `self.tail = node`. Vì `tail` luôn bị kẹt tại `TK101`, lần gọi `enqueue("TK103")` đã gắn `TK103` vào ngay sau `TK101`, ghi đè liên kết cũ và cắt đứt `TK102` khỏi chuỗi. Trong khi đó `self._size` vẫn tăng lên `3`, nên khi `dequeue()` lần 1 trả `"TK101"`, lần 2 trả `"TK103"` (làm `head` thành `None`), và lần 3 ném `IndexError("hàng đợi rỗng")` dù `size()` vẫn báo còn `1`.

## 2. Sửa enqueue; vì sao peek lộ lỗi; sửa peek

**Sửa `enqueue`:** cập nhật `self.tail = node` trong nhánh `else` sau khi nối `self.tail.next = node`:

```python
def enqueue(self, order):
    node = Node(order)
    if self.tail is None:
        self.head = node
        self.tail = node
    else:
        self.tail.next = node
        self.tail = node
    self._size += 1
```

**Vì sao sau khi sửa `enqueue`, `peek()` lại trả sai đơn (lộ lỗi)?**

- Trong mã khởi đầu, `peek()` trả về `self.tail.value` thay vì `self.head.value`.
- Trước khi sửa `enqueue`, `self.tail` bị kẹt vĩnh viễn ở nút đầu tiên (`TK101`), nên `self.tail.value` vô tình trùng với `self.head.value` (`"TK101"`), che giấu lỗi của `peek()`.
- Sau khi sửa `enqueue`, chuỗi nút đúng là `head -> TK101 -> TK102 -> TK103 <- tail`. Lúc này `self.tail` trỏ đúng vào nút cuối hàng (`TK103`), nên `peek()` lập tức lộ lỗi: trả về `"TK103"` (đơn vừa vào sau cùng) thay vì `"TK101"` (đơn đứng đầu hàng chờ đóng gói tiếp theo).

**Sửa `peek`:** trả về giá trị tại `self.head`:

```python
def peek(self):
    if self.head is None:
        raise IndexError("hàng đợi rỗng")
    return self.head.value
```

## 3. Hàng rỗng rồi thêm 2 đơn

Chạy tay đoạn kịch bản khi **đã sửa `enqueue` và `peek`, nhưng chưa sửa `dequeue`** (tiếp nối sau khi đã thêm `TK101`, `TK102`, `TK103`):

| Bước | head | tail | Chuỗi nút |
|---|---|---|---|
| Ban đầu (sau 3 `enqueue`) | `TK101` | `TK103` | `TK101 -> TK102 -> TK103 -> None` (`_size = 3`) |
| `dequeue()` lần 1 (`"TK101"`) | `TK102` | `TK103` | `TK102 -> TK103 -> None` (`_size = 2`) |
| `dequeue()` lần 2 (`"TK102"`) | `TK103` | `TK103` | `TK103 -> None` (`_size = 1`) |
| `dequeue()` lần 3 (`"TK103"`) | `None` | `TK103` (trỏ nút cũ) | Từ `head`: rỗng (`None`); `_size = 0` |
| `enqueue("TK104")` | `None` | `TK104` | `(TK103 cũ) -> TK104 -> None`; từ `head`: `None` (`_size = 1`) |
| `enqueue("TK105")` | `None` | `TK105` | `(TK103 cũ) -> TK104 -> TK105 -> None`; từ `head`: `None` (`_size = 2`) |

- **Sau lần `dequeue` lấy `TK103`:** `head` trỏ tới `None`, còn `tail` vẫn trỏ tới nút `TK103` cũ (do `dequeue` chưa đặt `self.tail = None` khi hàng trở nên rỗng).
- **Lần `enqueue("TK104")` gắn nút vào đâu:** vì `self.tail is None` là `False` (`tail` đang trỏ tới `TK103`), `enqueue` đi vào nhánh `else` và gắn nút `TK104` vào `TK103.next` (phía sau nút `TK103` đã bị lấy ra), đồng thời cập nhật `tail` sang `TK104`, còn `head` vẫn giữ nguyên là `None`. Hệ quả là `TK104` và `TK105` bị tách rời khỏi `head`; khi gọi `dequeue()` tiếp theo sẽ gặp `self.head is None` và báo `IndexError("hàng đợi rỗng")` dù đơn mới đã được thêm.

## 4. Sửa dequeue; tail is None

**Sửa `dequeue`:** sau khi dịch `self.head = self.head.next`, nếu `self.head is None` (vừa lấy nút cuối cùng) thì đặt `self.tail = None`:

```python
def dequeue(self):
    if self.head is None:
        raise IndexError("hàng đợi rỗng")
    value = self.head.value
    self.head = self.head.next
    if self.head is None:
        self.tail = None
    self._size -= 1
    return value
```

**Vì sao `enqueue` dựa vào `tail is None` để nhận biết hàng rỗng?**

- Bất biến cấu trúc của hàng đợi dùng hai con trỏ `head` và `tail` là: hàng đợi rỗng khi và chỉ khi `head is None` và `tail is None`; hàng đợi không rỗng khi và chỉ khi cả `head` và `tail` đều khác `None`.
- Ở nhánh `else` của `enqueue`, mã thực hiện trực tiếp `self.tail.next = node`. Việc kiểm tra `if self.tail is None:` vừa nhận biết trạng thái hàng rỗng, vừa đảm bảo `self.tail` chắc chắn khác `None` trước khi truy cập `.next` (tránh lỗi `AttributeError`), đồng thời gắn chặt với yêu cầu mọi thao tác làm rỗng hàng (`dequeue`) phải đưa `tail` về `None`.

**Vì sao test có sẵn kiểm tra `q.tail is None` ngay sau khi lấy hết, dù kết quả `dequeue` lúc đó vẫn đúng?**

- Ngay khi `q.dequeue()` lấy phần tử cuối cùng (`"A"`), giá trị trả về `"A"` vẫn đúng và `head` đã trở thành `None`, nên chỉ kiểm tra giá trị trả về của `dequeue()` sẽ chưa thấy lỗi.
- `assert q.tail is None` kiểm tra trực tiếp **bất biến trạng thái bên trong** của hàng đợi khi rỗng vì hai lý do:
  1. Nếu `tail` vẫn còn trỏ tới nút cũ vừa lấy, lần `enqueue` tiếp theo (dựa vào `self.tail is None`) sẽ gắn nhầm nút mới vào sau nút cũ và để `head` là `None`.
  2. Ngay cả nếu `enqueue` kiểm tra `self.head is None` (che giấu lỗi ở lần thêm sau), việc để `q.tail` giữ tham chiếu tới nút đã loại khỏi hàng vẫn vi phạm bất biến cấu trúc và giữ đối tượng nút cũ trong bộ nhớ khiến bộ thu gom rác không giải phóng được.

## 5. Big-O; nếu không có tail

- `enqueue(order)`: **$O(1)$** — tạo nút mới, gắn trực tiếp sau `self.tail`, cập nhật `self.tail` và `self._size`.
- `dequeue()`: **$O(1)$** — lấy giá trị ở `self.head`, dời `self.head` sang `self.head.next` (đặt `self.tail = None` nếu rỗng) và giảm `self._size`.
- `peek()`: **$O(1)$** — kiểm tra `self.head is None` và trả về `self.head.value`.
- `size()`: **$O(1)$** — trả về trực tiếp thuộc tính `self._size`.

**Nếu không có `tail`:** thao tác `enqueue(order)` sẽ tốn **$O(n)$** (với $n$ là số đơn hiện có trong hàng), vì để nối nút mới vào cuối chuỗi bắt buộc phải duyệt tuần tự từ `self.head` theo các con trỏ `next` cho tới nút cuối cùng (`curr.next is None`).

## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
| **Hàng 1 đơn:** `enqueue("TK101")` → `peek()`, `size()`, `dequeue()`, `size()` | `peek() == "TK101"`, `size() == 1`; `dequeue() == "TK101"`, `size() == 0`, `head is None`, `tail is None` | `peek() == "TK101"`, `size() == 1`; `dequeue() == "TK101"`, `size() == 0`, `head is None`, `tail is None` (Đạt) |
| **Lấy hết rồi thêm lại:** `enqueue("TK101")`, `enqueue("TK102")` → `dequeue()` 2 lần → `enqueue("TK103")`, `enqueue("TK104")` → `peek()`, `dequeue()` 2 lần | Lần đầu lấy `("TK101", "TK102")`, hàng rỗng (`head is None`, `tail is None`, `size() == 0`); sau khi thêm lại: `peek() == "TK103"`, lấy `("TK103", "TK104")`, `size() == 0` | Lấy `('TK101', 'TK102')`, trạng thái rỗng `(True, True, 0)`; `peek() == 'TK103'`, lấy `('TK103', 'TK104')`, `size() == 0` (Đạt) |
| **`peek` khi rỗng:** tạo `PackingQueue()` mới → `peek()` | Ném `IndexError("hàng đợi rỗng")`, `size() == 0` | Ném `IndexError: hàng đợi rỗng`, `size() == 0` (Đạt) |
| **Thêm xen kẽ lấy:** `enqueue("A")`, `enqueue("B")` → `dequeue()` → `enqueue("C")` → `peek()` → `dequeue()` → `enqueue("D")` → `dequeue()` 2 lần | Các lần lấy và xem lần lượt là `"A"`, `peek() == "B"`, `"B"`, `"C"`, `"D"`; cuối cùng `size() == 0`, `head is None`, `tail is None` | Trả về `A`, `peek() == B`, `B`, `C`, `D`; `size() == 0`, `head is None`, `tail is None` (Đạt) |
