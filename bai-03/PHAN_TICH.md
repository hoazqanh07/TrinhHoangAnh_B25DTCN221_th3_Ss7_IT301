# Phân tích và thiết kế: dọn đơn Pharmacity

## 1. Input / Output

| Chức năng | Input | Output hợp lệ | Thông báo bẫy |
|---|---|---|---|
| **1. Xem đơn** | Chọn `"1"` | `<i>. <mã> \| <trạng thái> \| <tiền>`, cuối cùng `Tổng: <n> đơn` | Rỗng: `Chưa có đơn nào.` |
| **2. Nhận đơn** | Chọn `"2"`, `code`, `amount_text` | Thêm `[<MÃ>, "MOI", <tiền>]`, in `Đã nhận đơn <MÃ>.` | - Sai mã (`PC` + 4 số): `Lỗi: Mã đơn phải có dạng PC và 4 chữ số`<br>- Tiền không nguyên dương: `Lỗi: Số tiền phải là số nguyên dương` |
| **3. Hủy đơn** | Chọn `"3"`, `code` | Đổi `"MOI"` $\to$ `"HUY"`, in `Đã hủy <k> đơn.` | - Sai mã: `Lỗi: Mã đơn phải có dạng PC và 4 chữ số`<br>- Không có/đã hủy: `Lỗi: Không có đơn <MÃ> đang chờ` |
| **4.1. Bỏ hủy** | Chọn `"4"` $\to$ `"1"` | Xóa tại chỗ đơn `"HUY"`, in `Đã bỏ <k> đơn hủy. Còn <n> đơn.` | Rỗng/không có `"HUY"`: `Đã bỏ 0 đơn hủy. Còn <n> đơn.` (200.000 đơn < 2s) |
| **4.2. Gộp trùng** | Chọn `"4"` $\to$ `"2"` | Giữ đơn đầu nhóm trùng liền nhau, in `Đã gộp <k> đơn trùng. Còn <n> đơn.` | Trùng cách quãng (`A, B, A`), rỗng, 1 đơn: `Đã gộp 0 đơn trùng. Còn <n> đơn.` |
| **4.3. Đảo ngược** | Chọn `"4"` $\to$ `"3"` | Đảo tại chỗ bằng 2 chỉ số, in `Đã đảo thứ tự danh sách.` | Rỗng hoặc 1 đơn: giữ nguyên, in `Đã đảo thứ tự danh sách.` |
| **5. Thoát / Sai menu** | Chọn `"5"` hoặc sai | `"5"`: `Đã chốt danh sách đơn. Tạm biệt!` và dừng | - Sai menu chính: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.`<br>- Sai menu phụ: `Lựa chọn không hợp lệ.` |

## 2. Luồng chương trình

1. Khởi tạo `orders = make_orders()` (9 đơn mẫu).
2. Lặp vô hạn: in menu chính, đọc `choice`.
3. Rẽ nhánh:
   - `"1"`: gọi `show_orders(orders)`.
   - `"2"`: nhập `code`, `amount_text` $\to$ gọi `add_order` (bắt `ValueError` in `Lỗi: <msg>`).
   - `"3"`: nhập `code` $\to$ gọi `cancel_order` (bắt `ValueError` in `Lỗi: <msg>`).
   - `"4"`: in menu phụ, đọc `sub_choice` $\to$ gọi `drop_cancelled` (`"1"`), `merge_duplicates` (`"2"`), `reverse_in_place` (`"3"`), hoặc báo lỗi menu phụ.
   - `"5"`: in câu chào tạm biệt và `break`.
   - Khác: báo lỗi menu chính.

## 3. Chạy tay compact

Mẫu: `[PC1001(MOI), PC1002(HUY), PC1003(MOI), PC1003(MOI), PC1004(HUY), PC1005(MOI) x3, PC1006(MOI)]`

| Đọc (`read`) | Ghi (`write`) | Danh sách mã sau bước | Số lần gán |
|---|---|---|---|
| Ban đầu | `0` | `[PC1001, PC1002(H), PC1003, PC1003, PC1004(H), PC1005, PC1005, PC1005, PC1006]` | `0` |
| `0` (`PC1001`) | `0 -> 1` | Giữ nguyên (`read == write`) | `0` |
| `1` (`PC1002(H)`) | `1` | Bỏ qua | `0` |
| `2` (`PC1003`) | `1 -> 2` | `[PC1001, PC1003, PC1002(H), PC1003, PC1004(H), PC1005, PC1005, PC1005, PC1006]` | `2` |
| `3` (`PC1003`) | `2 -> 3` | `[PC1001, PC1003, PC1003, PC1002(H), PC1004(H), PC1005, PC1005, PC1005, PC1006]` | `4` |
| `4` (`PC1004(H)`) | `3` | Bỏ qua | `4` |
| `5` (`PC1005`) | `3 -> 4` | `[PC1001, PC1003, PC1003, PC1005, PC1004(H), PC1002(H), PC1005, PC1005, PC1006]` | `6` |
| `6` (`PC1005`) | `4 -> 5` | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1002(H), PC1004(H), PC1005, PC1006]` | `8` |
| `7` (`PC1005`) | `5 -> 6` | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1004(H), PC1002(H), PC1006]` | `10` |
| `8` (`PC1006`) | `6 -> 7` | `[PC1001, PC1003, PC1003, PC1005, PC1005, PC1005, PC1006, PC1002(H), PC1004(H)]` | `12` |

Kết quả trả về: `(7, 12)`.

## 4. remove trong vòng lặp và dồn tại chỗ

| Cách | Số phần tử bị dịch | Big-O |
|---|---|---|
| remove trong vòng lặp | Mỗi lần xóa 1 đơn ở vị trí $i$ phải dịch $(n - 1 - i)$ phần tử sau sang trái. Với $100.000$ đơn hủy / $200.000$ đơn, dịch $\approx 10^{10}$ lần. | $O(n^2)$ |
| Dồn tại chỗ | Mỗi đơn `"MOI"` chỉ đổi chỗ đúng 1 lần về vị trí `write_idx` trong 1 lượt duyệt. | $O(n)$ |

**Vì sao `del orders[k:]` ở cuối chấp nhận được?**
Sau `compact`, toàn bộ $k$ đơn `"MOI"` đã nằm ở đầu (`0..k-1`), còn đơn `"HUY"` nằm dồn hết ở đuôi (`k..n-1`). `del orders[k:]` chỉ cắt bỏ phần đuôi đúng 1 lần duy nhất (không phải dịch chuyển phần tử phía sau), tốn $O(n - k)$ nên tổng thời gian vẫn là $O(n)$.