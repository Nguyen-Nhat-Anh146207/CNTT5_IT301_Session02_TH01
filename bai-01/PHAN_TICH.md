# Phân tích và thiết kế: đơn giao trong ngày GHTK

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1 (Xem danh sách & tổng thu hộ) | Không cần nhập thêm | Từng đơn kèm STT (`1. GH1001 \| ...`) và dòng `Tổng: <n> đơn, thu hộ <tiền>` | Danh sách rỗng: `Danh sách đơn đang trống.` |
| 2 (Thêm đơn mới) | `code: str`, `name: str`, `district: str`, `cod_text: str` | `Đã thêm đơn <MÃ>. Hiện có <n> đơn.` (mã lưu in hoa, bỏ khoảng trắng hai đầu) | Dữ liệu sai (mã trống, mã trùng kể cả chữ thường `gh1001`, người nhận trống, quận trống, tiền âm `-5000` / số thực `12.5` / chữ `abc`): `Lỗi: <thông báo>`, danh sách giữ nguyên |
| 3 (Tra cứu đơn theo mã) | `code: str` | `Tìm thấy: <chi tiết đơn> (đã so sánh <k> mã).` | - Gõ không chuẩn (`  gh1003 `): vẫn tìm thấy `GH1003`<br>- Không có (`GH9999`): `Không tìm thấy đơn <MÃ> (đã so sánh <n> mã).` |
| 4 (Đếm đơn theo quận) | `district: str` | `Quận <tên> có <k> đơn.` (không phân biệt hoa thường) | Tên quận trống: `Lỗi: Quận không được để trống` |
| Menu | `choice: str` (`"1"`–`"5"`) | Chạy chức năng tương ứng; `"5"` in `Đã lưu ca làm việc. Tạm biệt!` và thoát | Nhập `abc`, `7`, `2.5` hoặc Enter rỗng: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |

## 2. Luồng chương trình

```text
KHỞI TẠO orders = make_orders()
LẶP VÔ HẠN:
    In menu chính (1..5)
    Đọc choice = input("Chọn chức năng (1-5): ").strip()
    NẾU choice == "1":
        Gọi show_orders(orders) (duyệt in từng đơn và total_cod)
    NGƯỢC LẠI NẾU choice == "2":
        Nhập code, name, district, cod_text
        Gọi add_order(...) trong khối try/except ValueError:
            Nếu hợp lệ -> in "Đã thêm đơn <MÃ>. Hiện có <n> đơn."
            Nếu lỗi ValueError -> in "Lỗi: <thông báo>"
    NGƯỢC LẠI NẾU choice == "3":
        Nhập code -> chuẩn hóa strip().upper()
        Gọi find_order(orders, clean_code) -> nhận (order, comparisons)
        In kết quả tìm thấy hoặc không tìm thấy kèm comparisons
    NGƯỢC LẠI NẾU choice == "4":
        Nhập district -> nếu rỗng in "Lỗi: Quận không được để trống"
        Ngược lại gọi count_by_district(orders, district) và in số đơn
    NGƯỢC LẠI NẾU choice == "5":
        In "Đã lưu ca làm việc. Tạm biệt!" và thoát vòng lặp
    NGƯỢC LẠI:
        In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Số lần so sánh của tra cứu

| Trường hợp | 5 đơn mẫu | n đơn |
|---|---|---|
| Mã ở đầu | `1` (`GH1001`) | `1` (trường hợp tốt nhất khi `n >= 1`) |
| Mã ở cuối | `5` (`GH1005`) | `n` (trường hợp xấu nhất) |
| Mã không có | `5` (`GH9999`) | `n` (trường hợp xấu nhất) |

- **Tốt nhất:** `1` bước (mã nằm ngay ở đơn đầu tiên).
- **Xấu nhất:** `n` bước (mã nằm ở đơn cuối cùng hoặc không có trong danh sách).

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| 1. Xem danh sách & tổng thu hộ (`total_cod`) | $O(n)$ | Duyệt qua toàn bộ `n` đơn đúng một lần để in và cộng dồn tiền thu hộ. |
| 2. Thêm đơn mới (`add_order`) | $O(n)$ | Phải gọi `find_order` duyệt qua tối đa `n` đơn để kiểm tra trùng mã; thao tác `append` vào cuối list là $O(1)$. |
| 3. Tra cứu đơn theo mã (`find_order`) | $O(n)$ | Tìm kiếm tuần tự từ đầu danh sách, trường hợp xấu nhất xét hết `n` đơn. |
| 4. Đếm đơn theo quận (`count_by_district`) | $O(n)$ | Duyệt toàn bộ `n` đơn để so sánh tên quận và đếm. |
