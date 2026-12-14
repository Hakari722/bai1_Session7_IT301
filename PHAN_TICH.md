# Phân tích và thiết kế: quầy thuốc Long Châu

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem quầy thuốc | Không nhập thêm dữ liệu (nhận `shelf` kiểu `DrugArray`) | Từng dòng `<i>. <mã> \| <tên> \| <số hộp> hộp` (chỉ duyệt `size` phần tử thật) và dòng `Đang lưu <size>/<capacity> ô, đã chép <copies> lần` | Quầy có `5` thuốc trên `8` ô: `items()` chỉ trả `5` thuốc, bỏ qua `3` ô trống (`None`) |
| 2. Nhập thuốc | Mã thuốc (`str`), tên thuốc (`str`), số hộp (`str`) | Mã đã có (bỏ qua tên): `Đã cộng thêm <MÃ>: còn <n> hộp.`; mã mới: `Đã thêm mới <MÃ>: còn <n> hộp.` | `Lỗi: Mã thuốc phải có dạng LC và 3 chữ số`; `Lỗi: Tên thuốc không được để trống` (với mã mới); `Lỗi: Số hộp phải là số nguyên dương` (quầy giữ nguyên) |
| 3. Tra cứu thuốc | Mã thuốc (`str`) | `Vị trí <i>: <tên>, còn <n> hộp (so sánh <k> mã).` (chỉ số hiển thị `i = index + 1`) | Không tìm thấy: `Không có thuốc này (so sánh <k> mã).` |
| 4. Bán thuốc | Mã thuốc (`str`), số hộp bán (`str`) | `Đã bán <MÃ>: còn <n> hộp.` (bán hết thì còn `0`) | `Lỗi: Không có thuốc <MÃ>`; `Lỗi: Số hộp phải là số nguyên dương`; `Lỗi: Không đủ hàng: còn <n> hộp` (quầy giữ nguyên) |
| Menu | Lựa chọn chức năng (`str`, kỳ vọng `"1"`–`"5"`) | Gọi chức năng `1`–`4`; chọn `"5"` in `Đã đóng quầy. Chúc sức khỏe!` và thoát | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` (hỏi lại) |

## 2. Luồng chương trình

1. Khởi tạo `shelf = make_shelf()` chứa `3` thuốc mẫu (`LC101`, `LC102`, `LC103`) với `copies = 0`, `checks = 0`, `capacity = 4`.
2. Vào vòng lặp `while True`: gọi `show_menu()` và đọc `choice = input("Chọn chức năng (1-5): ").strip()`.
3. Nếu `choice == "1"`: gọi `show_shelf(shelf)` lấy `shelf.items()` để in danh sách thuốc hiện có cùng dòng thống kê `size/capacity` và `copies`.
4. Nếu `choice == "2"`: đọc `code`, `name`, `qty_text`, gọi `receive(shelf, code, name, qty_text)`:
   - Kiểm tra `code` đúng dạng `LC` + 3 chữ số; tìm trong `shelf` bằng `shelf.find(...)`.
   - Nếu mã đã có: kiểm tra `qty_text` nguyên dương rồi cộng dồn số hộp.
   - Nếu mã mới: kiểm tra `name` khác rỗng và `qty_text` nguyên dương rồi gọi `shelf.append(...)`.
   - Bắt `ValueError` để in `Lỗi: <thông báo>` mà không dừng chương trình.
5. Nếu `choice == "3"`: đọc `code`, đặt `shelf.checks = 0`, gọi `shelf.find(code)` và in vị trí (kèm tên, số hộp) hoặc thông báo không có kèm số mã đã so sánh `shelf.checks`.
6. Nếu `choice == "4"`: đọc `code`, `qty_text`, gọi `sell(shelf, code, qty_text)` kiểm tra mã tồn tại, số hộp nguyên dương và không vượt quá tồn kho trước khi trừ; bắt `ValueError` để in `Lỗi: <thông báo>`.
7. Nếu `choice == "5"`: in `Đã đóng quầy. Chúc sức khỏe!` và `break` thoát vòng lặp.
8. Các lựa chọn khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và lặp lại.

## 3. Mảng động khi thêm 1 đến 9 thuốc

Ban đầu `DrugArray()` có `size = 0`, `capacity = 1`, `copies = 0`.

| Lần thêm | `size` | `capacity` | `copies` |
|---|---|---|---|
| 1 | `1` | `1` | `0` |
| 2 | `2` | `2` (mở rộng `1 -> 2`, chép `1`) | `1` |
| 3 | `3` | `4` (mở rộng `2 -> 4`, chép `2`) | `3` |
| 4 | `4` | `4` | `3` |
| 5 | `5` | `8` (mở rộng `4 -> 8`, chép `4`) | `7` |
| 6 | `6` | `8` | `7` |
| 7 | `7` | `8` | `7` |
| 8 | `8` | `8` | `7` |
| 9 | `9` | `16` (mở rộng `8 -> 16`, chép `8`) | `15` |

**Tổng số lần chép khi thêm $n$ thuốc:** Khi `capacity` tăng gấp đôi từ `1`, tổng số lần chép là tổng cấp số nhân $1 + 2 + 4 + \dots + 2^{\lfloor \log_2(n - 1) \rfloor} < 2n$ (chặt hơn là $< n$ khi $n > 1$, ví dụ $n = 9$ chép $15$? Chú ý $1 + 2 + 4 + 8 = 15 < 2 \times 9 = 18$). Tổng số thao tác ghi mới và chép cho $n$ lần thêm luôn nhỏ hơn $2n$, nên tính trung bình mỗi lần thêm vào cuối chỉ tốn chưa tới $2$ thao tác — tức **$O(1)$ khấu hao**.

## 4. Tìm theo mã và Big-O

Số lần so sánh của `find` (với $n$ thuốc trên quầy):
- Mã ở đầu (`index = 0`): **`1`** lần.
- Mã ở cuối (`index = n - 1`): **`n`** lần.
- Mã không có trong quầy: **`n`** lần.

| Thao tác | Big-O | Lý do |
|---|---|---|
| `append` (không đổi vùng) | $O(1)$ | Ghi trực tiếp vào `self._data[self._size]` theo chỉ số |
| `append` (đổi vùng) | $O(n)$ (khấu hao $O(1)$) | Tạo vùng mới kích thước `2 * _capacity` và chép $n$ phần tử hiện có sang |
| `find` | $O(n)$ | Tìm kiếm tuần tự từ đầu đến cuối tối đa $n$ phần tử |
| `items` | $O(n)$ | Duyệt $n$ phần tử thật đầu tiên (`0.._size - 1`) để tạo list kết quả |
