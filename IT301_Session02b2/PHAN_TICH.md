# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Công thức làm tròn lên: (n_orders + size - 1) // size (nếu n_orders <= 0 trả về 0).

## 2. start của trang 1 và công thức đúng
- Với trang 1, code cũ tính start = 1 * 3 = 3 nên bỏ qua 3 đơn mới nhất.
- Đơn mới nhất trong newest_first nằm ở vị trí 0.
- Công thức đúng: start = (page - 1) * size.

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra
- Với page = 0, start = 0 nên cắt nhầm 3 đơn đầu.
- Cần kiểm tra trước: nếu size <= 0, page < 1 hoặc page > total_pages(len(orders), size) thì trả về [].

## 4. Bộ nhớ phụ của orders[::-1]
- Với 50.000 đơn, orders[::-1] tạo thêm 50.000 phần tử.
- Bộ nhớ phụ của get_page hiện tại là O(n).

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2
- Vị trí đơn mới nhất của trang page trong orders: start = len(orders) - 1 - (page - 1) * size.
- Chạy tay trang 2 (7 đơn, size = 3 => start = 3, lấy lùi 3 đơn):

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | "DH8004" |
| 2 | 2 | "DH8003" |
| 3 | 1 | "DH8002" |

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | O(n) | O(n) |
| Sau khi sửa | O(size) | O(size) |
