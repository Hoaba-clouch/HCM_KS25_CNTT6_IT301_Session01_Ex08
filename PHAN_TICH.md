# Phân tích lỗi: xem lịch sử đơn hàng theo trang

## 1. Công thức số trang

Với 7 đơn và 3 đơn mỗi trang, `7 // 3 = 2` (phép chia lấy nguyên làm tròn xuống nên làm mất trang cuối chứa đơn thứ 7).

| Số đơn | n_orders // size | Số trang đúng |
|---|---|---|
| 6 | 2 | 2 |
| 7 | 2 | 3 |
| 0 | 0 | 0 |

Công thức làm tròn lên (chỉ dùng phép tính số nguyên, với `n_orders >= 0` và `size > 0`):

```python
(n_orders + size - 1) // size
```

(Nếu `n_orders <= 0` hoặc `size <= 0` thì trả về `0`.)

Kiểm tra công thức với `size = 3`:
- `6` đơn: `(6 + 3 - 1) // 3 = 8 // 3 = 2`
- `7` đơn: `(7 + 3 - 1) // 3 = 9 // 3 = 3`
- `0` đơn: `(0 + 3 - 1) // 3 = 2 // 3 = 0`

## 2. start của trang 1 và công thức đúng

- Với trang 1 (`page = 1`, `size = 3`), mã hiện tại tính `start = page * size = 1 * 3 = 3`.
- Trong `newest_first`, đơn mới nhất (`DH8007`) nằm ở vị trí `0`, nên `start = 3` đã bỏ qua 3 đơn đầu (`DH8007`, `DH8006`, `DH8005`) và lấy nhầm từ `DH8004`.
- Công thức đúng phải dùng `page - 1` để tính số đơn đã đi qua: `(page - 1) * size` (nếu duyệt từ cuối danh sách gốc `orders` để không sao chép mảng, vị trí bắt đầu là `newest_idx = len(orders) - 1 - (page - 1) * size`).

## 3. Vì sao trang 0 hiện đơn; điều kiện cần kiểm tra

- Khi truyền `page = 0`, mã hiện tại tính `start = 0 * 3 = 0`, nên lát cắt `newest_first[0:3]` trả về 3 đơn mới nhất `['DH8007', 'DH8006', 'DH8005']`.
- Trước khi lấy đơn, cần kiểm tra điều kiện trang hợp lệ: nếu `size <= 0`, `page < 1`, hoặc `page > total_pages(len(orders), size)` (bao gồm cả trường hợp danh sách rỗng hoặc trang vượt quá tổng số trang) thì trả về ngay list rỗng `[]`.

## 4. Bộ nhớ phụ của orders[::-1]

- Với khách có `50.000` đơn, lát cắt `orders[::-1]` tạo thêm một list mới chứa đủ **50.000** phần tử (chưa tính list lát cắt trả về).
- Bộ nhớ phụ của `get_page` hiện tại là `O(n)` (với `n` là tổng số đơn hàng).

## 5. Vị trí đơn mới nhất của trang page; chạy tay trang 2

- Danh sách `orders` (độ dài `n`) xếp từ cũ đến mới nên đơn mới nhất của cả danh sách nằm ở vị trí `n - 1`.
- Trước trang `page` có `(page - 1) * size` đơn mới hơn, nên đơn mới nhất của trang `page` nằm ở vị trí:

```python
newest_idx = n - 1 - (page - 1) * size
```

- Lùi dần chỉ số `i = newest_idx - offset` với `offset` từ `0` đến `size - 1` (dừng sớm nếu `i < 0`) và thêm `orders[i]` vào list kết quả.

Chạy tay với trang `page = 2` (`n = 7` đơn, `size = 3` đơn mỗi trang): `newest_idx = 7 - 1 - (2 - 1) * 3 = 3`.

| Lượt | i | Đơn thêm vào kết quả |
|---|---|---|
| 1 | 3 | `'DH8004'` |
| 2 | 2 | `'DH8003'` |
| 3 | 1 | `'DH8002'` |

Kết quả thu được: `['DH8004', 'DH8003', 'DH8002']`.

## 6. Bảng độ phức tạp

| | Thời gian | Bộ nhớ phụ |
|---|---|---|
| Trước khi sửa | `O(n + size)` (tức `O(n)`) | `O(n)` |
| Sau khi sửa | `O(size)` (hoặc `O(min(size, n))`) | `O(size)` |
