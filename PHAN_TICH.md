# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 |   2 | 2 |
| 7 |   2 | 3 |
| 0 |   0 | 0 |

Công thức làm tròn lên:
(n_orders + size - 1) // size
## 2. start của trang 1 và công thức đúng
Với page = 1, size = 3, start bằng 3
start = (page - 1) * size
## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra
Trong code gốc, page = 0 làm: start = 0
Khi cắt list, vị trí 0 là hợp lệ nên chương trình lấy các đơn đầu tiên của newest_first.
Điều kiện cần kiểm tra trước khi lấy đơn là trang phải nằm trong khoảng từ 1 đến tổng số trang.
## 4. Bộ nhớ phụ của orders[::-1]
Bộ nhớ phụ của thao tác này là O(n)
Nếu có 50.000 đơn, thì orders[::-1] tạo một list mới chứa 50.000 phần tử
## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 |   3 |  DH8004 |

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa |   O(n + size) |   O(n + size) |
| Sau khi sửa | O(size) | 	O(size) |
