# Phân tích và thiết kế: kiểm tra thẻ định dạng

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `find_tags(text)` *(có sẵn)* | `text: str` (chuỗi mô tả sản phẩm) | `list[tuple[int, str]]`: danh sách `(vị_trí, thẻ)` theo thứ tự xuất hiện (gồm cả thẻ tự đóng như `<br/>`). | Bẫy 1: vẫn tách đủ các thẻ. Bẫy 2: bỏ qua `< 100k` (do `core.isalpha()` là `False`), chỉ giữ `(12, '</u>')`. Bẫy 3: tách hết các thẻ hiện có. Bẫy 4: giữ nguyên chữ hoa/thường và nhận `<br/>`. Bẫy 5: trả về list `40.000` phần tử. |
| `_validate_tags(tags)` *(hàm phụ)* | `tags: list[tuple[int, str]]` | `None` | Giống `check_tags(text)`: trả về `str` lỗi đầu tiên hoặc `None` nếu hợp lệ. |
| `check_tags(text)` | `text: str` | `None` (kể cả chuỗi rỗng `""`, chuỗi không chứa thẻ, hoặc chỉ chứa thẻ tự đóng). | Bẫy 1 (`<b>Giảm <i>50%</b></i>`): `"Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8"`.<br>Bẫy 2 (`Giá < 100k, </u>bảo hành`): `"Thẻ </u> ở vị trí 12 không có thẻ mở"`.<br>Bẫy 3 (`<ul><li>Màu đen<li>Màu trắng</ul>`): `"Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15"`; (`<b>Hàng <i>mới`): `"Thẻ <i> ở vị trí 8 chưa đóng"`.<br>Bẫy 4 (`<B>Hàng chính hãng</b>`, `<br/>`): `None`.<br>Bẫy 5 (20.000 thẻ `<b>` lồng nhau): `None`. |
| `review_message(text)` | `text: str` | `str` dạng `"Hợp lệ (k thẻ)."` với `k` là tổng số thẻ do `find_tags(text)` đếm được (tính cả thẻ tự đóng). | Bẫy 1, 2, 3: `"Từ chối: <thông báo lỗi từ check_tags>"`.<br>Bẫy 4 (`<B>Hàng chính hãng</b>`): `"Hợp lệ (2 thẻ)."`.<br>Bẫy 5 (`20000` cặp `<b>...</b>`): `"Hợp lệ (40000 thẻ)."`. |

## 2. Ngăn xếp lưu gì; chạy tay

- **Ngăn xếp lưu gì:** Với mỗi thẻ mở, ngăn xếp lưu bộ `(ten_the_thuong, vi_tri)`:
  - `ten_the_thuong` (`str`): tên thẻ đã đổi sang chữ thường (ví dụ `<B>` lưu `'b'`) để so sánh không phân biệt hoa thường với thẻ đóng và in thẻ mở bằng chữ thường trong thông báo lỗi (`<{open_name}>`).
  - `vi_tri` (`int`): chỉ số của ký tự `<` trong `text` để in đúng `ở vị trí {open_pos}` khi xảy ra lỗi không khớp hoặc chưa đóng.
- **Chạy tay chuỗi `<b>Giảm <i>50%</b></i>`:**

| Thẻ (vị trí) | Thao tác với ngăn xếp | Ngăn xếp sau thẻ |
|---|---|---|
| *(ban đầu)* | Khởi tạo rỗng | `[]` |
| `<b>` (0) | Thẻ mở -> đẩy `('b', 0)` vào đỉnh | `[('b', 0)]` |
| `<i>` (8) | Thẻ mở -> đẩy `('i', 8)` vào đỉnh | `[('b', 0), ('i', 8)]` |
| `</b>` (14) | Thẻ đóng (`'b'`) -> lấy đỉnh `('i', 8)` ra; `'b' != 'i'` nên **báo lỗi ngay** `"Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8"` và dừng (không xét tới `</i>` ở vị trí 18). | `[('b', 0)]` *(dừng)* |

## 3. Ba kiểu sai và ba thông báo

So sánh với bài toán kiểm tra dấu ngoặc ở Lesson 02 (dùng ngăn xếp duyệt từ trái sang phải):

| Kiểu sai ở Lesson 02 (dấu ngoặc) | Kiểu sai ở bài kiểm tra thẻ | Thông báo lỗi tương ứng |
|---|---|---|
| Ngoặc đóng không khớp với ngoặc mở trên đỉnh ngăn xếp (vd: `([)]`) | Thẻ đóng không khớp với thẻ mở gần nhất còn mở trên đỉnh ngăn xếp | `Thẻ <thẻ_đóng> ở vị trí <pos> không khớp với <<tên_mở_thường>> ở vị trí <open_pos>` |
| Gặp ngoặc đóng khi ngăn xếp đang rỗng (ngoặc đóng thừa, vd: `a)`) | Gặp thẻ đóng nhưng không có thẻ mở nào đang chờ đóng | `Thẻ <thẻ_đóng> ở vị trí <pos> không có thẻ mở` |
| Duyệt hết chuỗi nhưng ngăn xếp vẫn còn ngoặc mở chưa đóng (vd: `((a)`) | Hết mô tả nhưng vẫn còn thẻ mở chưa được đóng | `Thẻ <<tên_mở_thường>> ở vị trí <open_pos> chưa đóng` |

*Khác biệt bổ sung so với dấu ngoặc đơn ký tự:* tên thẻ có nhiều chữ cái và không phân biệt hoa/thường, cần lưu kèm vị trí `<` để báo đúng chỗ sai cho người bán, và có thẻ tự đóng (`<br/>`) không đẩy hay bật khỏi ngăn xếp.

## 4. Thẻ chưa đóng: báo thẻ nào

- Khi hết mô tả mà ngăn xếp còn nhiều thẻ mở chưa đóng, thẻ mở **sau cùng** (nằm ở đỉnh ngăn xếp `stack[-1]`) là thẻ nằm ở lớp lồng trong cùng — tức là thẻ **phải được đóng đầu tiên** theo quy tắc LIFO (vào sau ra trước).
- Ví dụ với `<b>Hàng <i>mới`: người bán mở `<b>` ở vị trí 0 rồi mở `<i>` ở vị trí 8 và quên đóng. Nếu hệ thống báo `<b>` chưa đóng rồi người bán thêm `</b>` vào cuối (`<b>Hàng <i>mới</b>`), mô tả vẫn sai do lồng chéo. Báo `<i>` ở vị trí 8 chưa đóng giúp người bán đóng đúng lớp trong cùng (`</i>`) trước rồi mới đóng lớp ngoài (`</b>`).

## 5. Bộ dữ liệu thử

| Mô tả | Kết quả mong đợi (`check_tags` / `review_message`) | Kết quả chạy thật (`check_tags` / `review_message`) |
|---|---|---|
| `"<b>Tai nghe</b> <i>chống ồn</i><br/>Pin <b>30 giờ</b>"` | `None` / `"Hợp lệ (7 thẻ)."` | `None` / `'Hợp lệ (7 thẻ).'` |
| `"<b>Giảm <i>50%</b></i>"` *(Bẫy 1)* | `"Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8"` / `"Từ chối: Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8"` | `'Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8'` / `'Từ chối: Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8'` |
| `"Giá < 100k, </u>bảo hành 12 tháng"` *(Bẫy 2)* | `"Thẻ </u> ở vị trí 12 không có thẻ mở"` / `"Từ chối: Thẻ </u> ở vị trí 12 không có thẻ mở"` | `'Thẻ </u> ở vị trí 12 không có thẻ mở'` / `'Từ chối: Thẻ </u> ở vị trí 12 không có thẻ mở'` |
| `"<ul><li>Màu đen<li>Màu trắng</ul>"` *(Bẫy 3a)* | `"Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15"` / `"Từ chối: Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15"` | `'Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15'` / `'Từ chối: Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15'` |
| `"<b>Hàng <i>mới"` *(Bẫy 3b)* | `"Thẻ <i> ở vị trí 8 chưa đóng"` / `"Từ chối: Thẻ <i> ở vị trí 8 chưa đóng"` | `'Thẻ <i> ở vị trí 8 chưa đóng'` / `'Từ chối: Thẻ <i> ở vị trí 8 chưa đóng'` |
| `"<B>Hàng chính hãng</b>"` *(Bẫy 4)* | `None` / `"Hợp lệ (2 thẻ)."` | `None` / `'Hợp lệ (2 thẻ).'` |
| `"Không có thẻ nào"` | `None` / `"Hợp lệ (0 thẻ)."` | `None` / `'Hợp lệ (0 thẻ).'` |
| `"<b>" * 20000 + "x" + "</b>" * 20000` *(Bẫy 5)* | `None` / `"Hợp lệ (40000 thẻ)."` | `None` / `'Hợp lệ (40000 thẻ).'` |

## 6. Độ phức tạp

Gọi $n$ là độ dài chuỗi mô tả `text` và $t$ là số thẻ hợp lệ tìm được (`t <= n / 3`).

- **Thời gian:**
  - Hàm `find_tags(text)` duyệt qua chuỗi độ dài $n$. Với dữ liệu mô tả thông thường, thời gian là $O(n)$ (lưu ý: nếu đầu vào cố tình chứa rất nhiều dấu `<` không có `>` theo sau, lệnh `text.find(">", i)` bên trong `find_tags` có thể đẩy pha tách thẻ lên $O(n^2)$).
  - Hàm `_validate_tags(tags)` duyệt một lượt qua $t$ thẻ; mỗi thao tác kiểm tra tiền tố/hậu tố, `.lower()`, `stack.append()` và `stack.pop()` ở cuối `list` tốn $O(1)$ khấu hao (với độ dài tên thẻ ngắn). Tổng pha kiểm tra tốn $O(t)$.
  - Do đó `check_tags` tốn $O(n + t)$ thời gian (thông thường tương đương $O(n)$ vì $t \le n/3$).
- **Bộ nhớ phụ:**
  - Danh sách `tags` do `find_tags` trả về chứa $t$ phần tử: $O(t)$ (tổng kích thước chuỗi thẻ tối đa $O(n)$).
  - Ngăn xếp `stack` lưu tối đa $t$ thẻ mở chưa đóng (ví dụ khi 20.000 thẻ `<b>` lồng nhau): $O(t)$.
  - Tổng bộ nhớ phụ của `check_tags` là $O(t)$ (trong trường hợp xấu nhất không vượt quá $O(n)$).

## 7. Phản ví dụ cho cách chỉ đếm số lượng thẻ mở và đóng

Nếu chỉ đếm số lần xuất hiện của thẻ mở và thẻ đóng theo từng tên thẻ rồi kết luận bằng nhau là hợp lệ thì **sai** vì bỏ qua **thứ tự** và **tính lồng nhau**.

- **Phản ví dụ 1 (lồng chéo):** `"<b>Giảm <i>50%</b></i>"`
  - Đếm số lượng: `b` có 1 mở và 1 đóng; `i` có 1 mở và 1 đóng -> bằng nhau nên cách đếm cho là hợp lệ, nhưng thực tế sai ở `</b>` (vị trí 14) vì đóng trước `<i>`.
- **Phản ví dụ 2 (đóng trước khi mở):** `"</b><b>"`
  - Đếm số lượng: `b` có 1 mở và 1 đóng -> bằng nhau, nhưng thực tế sai ngay tại `</b>` (vị trí 0) vì không có thẻ mở trước đó.

## 8. Mở rộng khi thẻ có thuộc tính (ví dụ `<a href=...>`)

- **Phần phải đổi:**
  1. **Bộ tách thẻ (`find_tags`):** Hiện chỉ chấp nhận `core.isalpha()`, nên sẽ bỏ sót `<a href="https://tiki.vn">` hoặc `<img src="a.jpg"/>` vì có khoảng trắng, dấu `=`, `"`, `:`. Cần sửa để tách được tên thẻ (chuỗi chữ cái ngay sau `<` hoặc `</` cho tới khoảng trắng, `/>` hoặc `>`) và phân tích phần thuộc tính hợp lệ.
  2. **Cách trích tên thẻ trong `_validate_tags`:** Không còn lấy `tag[1:-1]` trực tiếp làm tên thẻ được nữa, mà phải lấy phần từ đầu tiên sau `<` (ví dụ tách theo khoảng trắng đầu tiên: `tag[1:-1].split(None, 1)[0].lower()` cho thẻ mở, hoặc để `find_tags` trả kèm tên thẻ đã tách).
- **Phần giữ nguyên:**
  - Toàn bộ **cơ chế ngăn xếp (LIFO)** không đệ quy: đẩy `(ten_the_thuong, vi_tri)` khi gặp thẻ mở, bỏ qua thẻ tự đóng, bật ra và đối chiếu `close_name == open_name` khi gặp thẻ đóng, cũng như 3 mẫu thông báo lỗi và cách tính `review_message` đều giữ nguyên.
