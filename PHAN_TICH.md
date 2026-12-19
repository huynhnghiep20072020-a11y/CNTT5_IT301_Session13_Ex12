# Phân tích và thiết kế: lượt dùng mã khuyến mãi

## 1. Input / Output

| Hàm / phương thức | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `add_code(code, max_uses)` | `code` (`str`), `max_uses` (`int >= 1`) | `"Đã thêm mã <MÃ> (<n> lượt)"` và lưu `<MÃ> -> max_uses` | Bẫy 3 & 4 (mã trùng kể cả gõ thường/thừa khoảng trắng): `"Mã đã tồn tại: <MÃ>"`, không ghi đè số lượt cũ. `max_uses < 1` (như `0`, `-5`): `"Số lượt không hợp lệ: <max_uses>"`, không thêm mã |
| `use(customer, code)` | `customer` (`str`), `code` (`str`) | `"Áp dụng <MÃ> cho <KH> (còn <r> lượt)"`; trừ 1 lượt và ghi nhận `(KH, MÃ)` | Mã không tồn tại: `"Mã không tồn tại: <MÃ>"`. Bẫy 1 & 3 (khách đã dùng mã này, kể cả khác hoa/thường/khoảng trắng): `"<KH> đã dùng mã <MÃ>"`, không trừ lượt. Bẫy 2 (hết lượt): `"Mã <MÃ> đã hết lượt"`, lượt giữ ở `0` không âm. Bẫy 5: 100.000 yêu cầu xong dưới 2 giây |
| `remaining(code)` | `code` (`str`) | `int >= 0`: số lượt còn lại của mã (sau `normalize`) | Mã không tồn tại: trả về `-1` |

## 2. Chạy tay use của kịch bản

Ban đầu sau `add_code("XANH50", 2)`: `_remaining = {"XANH50": 2}`, `_used = set()`.

| Lệnh | Lượt còn lại `XANH50` | Các cặp `(khách, mã)` đã dùng | Thông báo |
|---|---|---|---|
| `use("KH001", "XANH50")` | `1` | `{("KH001", "XANH50")}` | `Áp dụng XANH50 cho KH001 (còn 1 lượt)` |
| `use("kh001", " xanh50")` | `1` | `{("KH001", "XANH50")}` | `KH001 đã dùng mã XANH50` |
| `use("KH002", "XANH50")` | `0` | `{("KH001", "XANH50"), ("KH002", "XANH50")}` | `Áp dụng XANH50 cho KH002 (còn 0 lượt)` |
| `use("KH003", "XANH50")` | `0` | `{("KH001", "XANH50"), ("KH002", "XANH50")}` | `Mã XANH50 đã hết lượt` |
| `use("KH003", "TET2026")` | `0` | `{("KH001", "XANH50"), ("KH002", "XANH50")}` | `Mã không tồn tại: TET2026` |

*(Ghi chú: kịch bản chính trong `luot_dung_ma.py` có 5 lệnh `use` như trên; kèm thêm kịch bản riêng 5 lệnh `use` bên dưới để kiểm tra xen kẽ 3 khách với mã 2 lượt.)*

**Kịch bản riêng (3 khách `KH1`, `KH2`, `KH3` dùng mã `"TET50"` 2 lượt, xen kẽ `KH1` dùng lại):**

| Lệnh | Dự đoán trước khi chạy | Kết quả chạy thật |
|---|---|---|
| `add_code("TET50", 2)` | `Đã thêm mã TET50 (2 lượt)` | `Đã thêm mã TET50 (2 lượt)` |
| `use("KH1", "TET50")` | `Áp dụng TET50 cho KH1 (còn 1 lượt)` | `Áp dụng TET50 cho KH1 (còn 1 lượt)` |
| `use("KH1", "tet50 ")` | `KH1 đã dùng mã TET50` | `KH1 đã dùng mã TET50` |
| `use("KH2", "TET50")` | `Áp dụng TET50 cho KH2 (còn 0 lượt)` | `Áp dụng TET50 cho KH2 (còn 0 lượt)` |
| `use("KH1", "TET50")` | `KH1 đã dùng mã TET50` | `KH1 đã dùng mã TET50` |
| `use("KH3", "TET50")` | `Mã TET50 đã hết lượt` | `Mã TET50 đã hết lượt` |

## 3. Thiết kế dữ liệu, khóa tuple

- **Cấu trúc lưu trữ để đạt `O(1)` trung bình:**
  1. `self._remaining = {}` (`dict[str, int]`): ánh xạ `mã_chuẩn_hóa -> số_lượt_còn_lại` -> kiểm tra mã tồn tại, đọc và trừ lượt đều là **`O(1)` trung bình**.
  2. `self._used = set()` (`set[tuple[str, str]]`): lưu các cặp `(mã_khách, mã_khuyến_mãi)` đã áp dụng thành công -> kiểm tra "khách đã dùng mã này chưa" (`pair in self._used`) và ghi nhận (`self._used.add(pair)`) đều là **`O(1)` trung bình**.
- **Vì sao cặp `(khách, mã)` phải là `tuple` (không phải `list`):**
  - Phần tử đưa vào `set` (hoặc khóa của `dict`) trong Python bắt buộc phải **băm được (hashable)** và bất biến (immutable).
  - `tuple` chứa hai chuỗi `(str, str)` là bất biến và có giá trị băm cố định nên bỏ vào `set` được; còn `list` là khả biến (unhashable), đưa vào `set` sẽ báo `TypeError: unhashable type: 'list'`.

## 4. Thứ tự kiểm tra

Trong `use(customer, code)`, thứ tự kiểm tra bắt buộc là: **(1) mã tồn tại -> (2) khách đã dùng mã này chưa -> (3) mã còn lượt không**.

- **Ví dụ cho thông báo khác nhau nếu đổi thứ tự (2) và (3):**
  - Cho mã `"A"` có `1` lượt; `KH1` dùng `"A"` thành công (số lượt còn lại về `0`). Sau đó `KH1` bấm dùng `"A"` lần thứ hai.
  - Theo thứ tự đúng `(2) trước (3)`: báo **`KH1 đã dùng mã A`** (chính xác lý do với chính khách đó).
  - Nếu đảo ngược `(3) trước (2)`: thấy lượt bằng `0` trước nên báo nhầm **`Mã A đã hết lượt`**.

## 5. Chi phí nếu dùng list

Nếu lưu danh sách khách đã dùng của mỗi mã bằng `list` rồi kiểm tra `customer in used_list` trong kịch bản Bẫy 5 (`100.000` yêu cầu của `80.000` khách cho mã `"TET"` `60.000` lượt):
- `60.000` yêu cầu đầu (60.000 khách mới khác nhau): list dài dần từ `0` đến `59.999`, mỗi lần không có phải duyệt hết list -> `0 + 1 + ... + 59.999 = 60.000 × 59.999 / 2 ≈ 1,8 tỷ` phép so sánh.
- `20.000` yêu cầu kế (`KH060000..KH079999`, chưa dùng): mỗi yêu cầu duyệt hết `60.000` phần tử -> `20.000 × 60.000 = 1,2 tỷ` phép so sánh.
- `20.000` yêu cầu cuối (`KH000000..KH019999`, đã dùng và nằm ở đầu list): trung bình `10.000` phép/yêu cầu -> `200 triệu` phép so sánh.
- **Tổng cộng khoảng `~3,2 tỷ` phép so sánh** (`O(n · m)`), mất hàng chục giây đến hàng phút và chắc chắn quá hạn `2 giây`, trong khi dùng `set` chỉ tốn ~`100.000` thao tác băm `O(1)` (~`0,18 giây`).

## 6. Bộ dữ liệu thử

| Đầu vào | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `add_code("XANH50", 2)`, `add_code(" xanh50", 9)`, `add_code("SANBAY", 0)` (Bẫy 3 & 4) | `"Đã thêm mã XANH50 (2 lượt)"`, `"Mã đã tồn tại: XANH50"`, `"Số lượt không hợp lệ: 0"`; `remaining("XANH50") == 2` | Khớp hoàn toàn |
| `use("KH001", "XANH50")`, `use("kh001 ", "xanh50")` (Bẫy 1 & 3) | `"Áp dụng XANH50 cho KH001 (còn 1 lượt)"`, `"KH001 đã dùng mã XANH50"`, lượt còn `1` | Khớp hoàn toàn |
| Mã `"A"` 1 lượt: `use("KH1", "A")`, `use("KH2", "A")` (Bẫy 2) | `"Áp dụng A cho KH1 (còn 0 lượt)"`, `"Mã A đã hết lượt"`, `remaining("A") == 0` | Khớp hoàn toàn |
| Mã `"A"` 1 lượt: `use("KH1", "A")`, `use("KH1", "A")` (Thứ tự kiểm tra) | Lần 2 trả `"KH1 đã dùng mã A"` (không phải hết lượt) | Khớp hoàn toàn |
| `use("KH1", "C")` (chưa thêm `"C"`) và `KH1` dùng cả `"A"` lẫn `"B"` (Bẫy 1) | `"Mã không tồn tại: C"`; áp dụng thành công cả `"A"` và `"B"` | Khớp hoàn toàn |
| Mã `"TET"` `60.000` lượt, `100.000` yêu cầu của `80.000` khách (Bẫy 5) | Đúng `60.000` lần áp dụng, `remaining("TET") == 0`, yêu cầu cuối `"KH019999 đã dùng mã TET"`, dưới 2 giây | Đạt trong ~`0,18 giây` |

## 7. Độ phức tạp

Gọi `M` là số mã khuyến mãi đã thêm và `U` là tổng số lượt áp dụng thành công (tối đa `U` cặp `(khách, mã)` trong `_used`):

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| `normalize(text)` | `O(L)` (với `L` là độ dài chuỗi, `O(1)` vì mã ngắn) | `O(L)` (`O(1)` với mã ngắn) |
| `add_code(code, max_uses)` | `O(1)` trung bình (tra cứu & chèn vào `dict`) | `O(1)` cho mỗi mã mới (tổng `O(M)` cho `_remaining`) |
| `use(customer, code)` | `O(1)` trung bình (tra cứu `dict`, kiểm tra & chèn vào `set`) | `O(1)` cho mỗi lượt thành công (tổng `O(U)` cho `_used`) |
| `remaining(code)` | `O(1)` trung bình (tra cứu `dict.get`) | `O(1)` |

Tổng bộ nhớ của `PromoBook`: **`O(M + U)`**.
