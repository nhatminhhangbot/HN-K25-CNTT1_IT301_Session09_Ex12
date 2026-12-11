# Phân tích và thiết kế: sản phẩm đã xem gần đây

## 1. Input / Output

| Phương thức                   | Đầu vào                                                             | Trả về / tác dụng                                                                                                                                     | Trong các bẫy                                                                                                                                                                                                                                             |
| ----------------------------- | ------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `RecentlyViewed(limit)`       | `limit`: số nguyên dương (`int`, `>= 1`).                           | Không trả về giá trị (`None`). Khởi tạo `self._items = deque(maxlen=limit)` rỗng với sức chứa tối đa `limit`.                                         | Bẫy 3 (`limit = 1`): Khởi tạo deque sức chứa 1.<br>Bẫy 5 (`0`, `-1`, `2.5`, `"3"`, `True`): Báo `ValueError("Giới hạn phải là số nguyên dương")`.                                                                                                         |
| `view(product)`               | `product`: chuỗi (`str`) biểu diễn mã sản phẩm.                     | Không trả về giá trị (`None`). Chuẩn hóa mã (cắt khoảng trắng hai đầu, chuyển in hoa) và đưa lên đầu danh sách.                                       | Bẫy 1 (xem lại mã đã có): Xóa bản cũ và đưa lên đầu, độ dài giữ nguyên, không trùng.<br>Bẫy 2 (`"sp01"`, `" SP01 "`, `""`, `"   "`): Chuẩn hóa thành `"SP01"`; chuỗi rỗng bị bỏ qua.<br>Bẫy 3 (`limit = 1`): Ghi đè, danh sách luôn chỉ giữ 1 mã vừa xem. |
| `items()`                     | Không có tham số.                                                   | `list[str]`: bản sao danh sách mã sản phẩm hiện lưu, sắp xếp mới nhất trước.                                                                          | Trả về `[]` khi mới khởi tạo hoặc ngay sau khi gọi `clear()`.                                                                                                                                                                                             |
| `set_limit(limit)`, `clear()` | `set_limit`: `limit` (`int`, `>= 1`).<br>`clear`: không có tham số. | Không trả về giá trị (`None`).<br>`set_limit`: cập nhật giới hạn tối đa mới.<br>`clear`: làm rỗng toàn bộ lịch sử nhưng giữ nguyên giới hạn hiện tại. | Bẫy 4 (đổi giới hạn): Giảm từ 4 xuống 2 chỉ giữ 2 mã đầu (mới nhất); tăng lên 3 giữ nguyên dữ liệu cũ và mở rộng sức chứa.<br>Bẫy 5 (`limit` sai ở `set_limit`): Báo `ValueError` và giữ nguyên danh sách lẫn giới hạn cũ.                                |

## 2. Đầu nào là mới nhất; maxlen bỏ phía nào

- **Chọn đầu bên trái của `deque` làm "mới nhất":** Khi sử dụng `appendleft(code)`, phần tử mới thêm luôn nằm ở chỉ số `0` (bên trái), còn phần tử lâu chưa xem nhất trôi dần về phía bên phải. Nhờ đó, thứ tự từ trái sang phải trong `deque` trùng khớp tự nhiên với yêu cầu hiển thị "mới nhất trước" của phương thức `items()`, không cần đảo ngược mảng mỗi lần truy xuất.
- **Cơ chế tự loại bỏ của `maxlen`:** Trong Python (`collections.deque`), khi `deque` đã đạt đủ `maxlen` phần tử và ta gọi `appendleft(x)` để chèn vào đầu bên trái, `deque` tự động đẩy phần tử ở **đầu đối diện (bên phải)** ra ngoài. Vì bên phải chính là nơi chứa sản phẩm cũ nhất, hành vi tự loại bỏ này hoàn toàn khớp với nghiệp vụ.
- **Tránh lỗi thêm nhầm phía:** Nếu dùng nhầm `append(x)` (thêm vào bên phải) khi có `maxlen`, `deque` sẽ tự động đẩy phần tử ở bên trái ra ngoài. Điều này vừa làm danh sách bị ngược thứ tự (cũ nhất ở đầu), vừa đẩy nhầm mất sản phẩm mới nhất nếu quy ước đầu trái là mới nhất.

## 3. Các bước của view; chạy tay

**Các bước thực thi của `view(product)`:**

1. Kiểm tra kiểu dữ liệu: nếu `product` không phải `str` thì thoát (`return`).
2. Chuẩn hóa chuỗi: `code = product.strip().upper()`. Nếu `code == ""` thì bỏ qua (`return`).
3. Kiểm tra trùng lặp (khi sản phẩm đã có): kiểm tra `if code in self._items:`. Nếu đúng, gọi `self._items.remove(code)` để gỡ bỏ bản ghi cũ nằm bên trong `deque`.
4. Thêm mới nhất lên đầu: gọi `self._items.appendleft(code)` để đặt mã vào vị trí đầu tiên (bên trái). Nếu danh sách đang đầy (`len == limit`), phần tử cũ nhất ở bên phải tự động bị loại bỏ.

**Chạy tay ví dụ mục 2.3 (với `limit = 3`):**

| Lượt xem         | Danh sách sau lượt         |
| ---------------- | -------------------------- |
| `view("SP01")`   | `['SP01']`                 |
| `view("sp02")`   | `['SP02', 'SP01']`         |
| `view(" SP03 ")` | `['SP03', 'SP02', 'SP01']` |
| `view("SP04")`   | `['SP04', 'SP03', 'SP02']` |
| `view("SP02")`   | `['SP02', 'SP04', 'SP03']` |

## 4. set_limit

- **Cách xử lý `set_limit(limit)`:** Thuộc tính `maxlen` của `collections.deque` là thuộc tính chỉ đọc, không thể gán lại trực tiếp sau khi khởi tạo. Vì vậy, sau khi kiểm tra `type(limit) is not int or limit < 1`, phương thức trích xuất tối đa `limit` phần tử đầu tiên (các sản phẩm mới nhất) qua lát cắt `kept = list(self._items)[:limit]` và khởi tạo lại `self._items = deque(kept, maxlen=limit)`. Nếu giảm giới hạn, các phần tử cũ hơn ở cuối tự động bị cắt bỏ; nếu tăng giới hạn, toàn bộ phần tử hiện có được giữ nguyên.
- **Chi phí kiểm tra "sản phẩm đã có" trên `deque`:** Thao tác `code in self._items` và `self._items.remove(code)` thực hiện tìm kiếm tuyến tính từ đầu đến vị trí khớp, tốn tối đa N phép so sánh (và tối đa N/2 bước dịch con trỏ nội bộ của `deque`). Trong bài toán thực tế và bộ test hiệu năng, giới hạn `N = 20` rất nhỏ nên 200.000 lượt xem thực hiện tối đa khoảng 4 triệu phép so sánh đơn giản trong bộ nhớ, chạy hoàn tất trong khoảng 0,2 giây (nhanh hơn nhiều so với ngưỡng 2 giây).
- **So sánh với `list` dùng `insert(0, ...)` và `pop()`:** Với `list` của Python (mảng động liền kề), thao tác `insert(0, x)` luôn phải dịch chuyển toàn bộ N phần tử sang phải ở mọi lượt xem, kể cả khi sản phẩm chưa từng tồn tại. Trong khi đó, `deque` dùng danh sách liên kết các khối bộ nhớ cố định nên `appendleft(x)` chỉ tốn O(1) — không cần dịch chuyển phần tử nào khi thêm mới, đồng thời tự động quản lý kích thước tối đa qua `maxlen` mà không cần viết thêm lệnh kiểm tra độ dài và cắt thủ công.

## 5. Bộ dữ liệu thử

| Dữ liệu                                                                                                                                     | Kết quả mong đợi                                                            | Kết quả chạy thật                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `h = RecentlyViewed(3)`; xem `"SP01"`, `"sp02"`, `" SP03 "`, `"SP04"` (Kiểm tra thứ tự mới nhất trước & tràn giới hạn)                      | `['SP04', 'SP03', 'SP02']`                                                  | `['SP04', 'SP03', 'SP02']` (`test_moi_nhat_truoc_va_gioi_han` pass)                                    |
| Tiếp tục xem `"SP02"` trên danh sách `['SP04', 'SP03', 'SP02']` (Bẫy 1: xem lại mã đã có)                                                   | `['SP02', 'SP04', 'SP03']`                                                  | `['SP02', 'SP04', 'SP03']` (`test_xem_lai_dua_len_dau_khong_trung` pass)                               |
| `h = RecentlyViewed(3)`; xem `"sp01"`, `" SP01 "`, `"   "`, `""` (Bẫy 2: chuẩn hóa và bỏ qua mã rỗng)                                       | `['SP01']`                                                                  | `['SP01']` (`test_chuan_hoa_ma` pass)                                                                  |
| `h = RecentlyViewed(1)`; xem `"A"`, `"B"` (Bẫy 3: giới hạn bằng 1)                                                                          | `['B']`                                                                     | `['B']` (`test_gioi_han_1` pass)                                                                       |
| `h = RecentlyViewed(4)`; xem `"A"`, `"B"`, `"C"`, `"D"`; `set_limit(2)` rồi `set_limit(3)`, xem `"E"`, `"F"` (Bẫy 4: giảm và tăng giới hạn) | Sau giảm: `['D', 'C']`; sau tăng & xem thêm: `['F', 'E', 'D']`              | Sau giảm: `['D', 'C']`; sau tăng & xem thêm: `['F', 'E', 'D']` (`test_doi_gioi_han` pass)              |
| Khởi tạo `RecentlyViewed(bad)` và gọi `set_limit(bad)` với `0`, `-1`, `2.5`, `"3"` (Bẫy 5: giới hạn không hợp lệ)                           | Báo `ValueError("Giới hạn phải là số nguyên dương")`, giữ nguyên dữ liệu cũ | Báo `ValueError("Giới hạn phải là số nguyên dương")`, giữ nguyên dữ liệu cũ (`test_gioi_han_sai` pass) |
| `h = RecentlyViewed(20)`; lặp 200.000 lượt xem `f"SP{k % 50}"` (Bẫy 5: hiệu năng tải cao)                                                   | Hoàn thành dưới 2 giây, 2 phần tử đầu là `['SP49', 'SP48']`                 | Hoàn thành trong `0.179s` (toàn bộ `pytest` 8 test chạy trong `0.36s`), Top 2: `['SP49', 'SP48']`      |

## 6. Độ phức tạp

- **`view(product)` — O(N):** Chuẩn hóa chuỗi có độ dài cố định mất O(1). Bước tìm kiếm `code in self._items` và xóa `self._items.remove(code)` duyệt tối đa N phần tử mất O(N). Bước chèn đầu `appendleft(code)` mất O(1). Tổng thời gian trong trường hợp xấu nhất là O(N).
- **`items()` — O(N):** Chuyển đổi toàn bộ tối đa N phần tử từ `deque` sang `list` mới mất O(N) thời gian và O(N) bộ nhớ.
- **`set_limit(limit)` — O(N):** Sao chép tối đa `min(len, limit)` phần tử đầu sang `deque` mới mất O(N) thời gian (nếu lấy lát cắt trực tiếp trên `deque` qua `itertools.islice` hoặc `list(self._items)[:limit]` đều tuyến tính theo N hiện tại).
- **`clear()` — O(N):** Giải phóng tham chiếu của N phần tử trong `deque` mất O(N) (rất nhanh ở mức C).
- **Lý do O(N) hoàn toàn chấp nhận được:** Trong nghiệp vụ lịch sử xem gần đây trên ứng dụng di động, N bị chặn bởi thiết kế giao diện và bộ nhớ thiết bị (mặc định N = 20, thường không vượt quá vài chục sản phẩm). Với N là một hằng số rất nhỏ, chi phí O(N) thực tế tương đương hằng số O(1), đảm bảo thao tác ghi nhận lượt xem diễn ra tức thì mà không cần duy trì thêm cấu trúc bảng băm phụ gây tốn bộ nhớ trên điện thoại.
