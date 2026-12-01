# Phân tích lỗi: đếm số bước trong báo cáo doanh thu

## 1. Các dòng lệnh của total_revenue và số lần chạy

| Dòng lệnh | Số lần chạy với n đơn |
|---|---|
| `total = 0` | 1 lần |
| `total += order["amount"]` | n lần |
| `return total, steps` | 1 lần |

Tổng số bước: f(n) = **n + 2**

Dòng mà biến steps hiện đang đếm:

Lệnh `steps += 1` nằm ngoài vòng lặp nên chỉ chạy 1 lần sau khi vòng lặp kết thúc. Nó không đếm được số lần thực hiện lệnh cộng doanh thu của từng đơn hàng.

## 2. Vị trí đúng của steps += 1

Cần đặt lệnh `steps += 1` bên trong vòng lặp `for`, ngay sau lệnh `total += order["amount"]`.

Như vậy, mỗi đơn hàng được xử lý sẽ tăng số bước thêm 1 lần.

## 3. Số bước của count_big_orders: f(n, k) =

Với n là tổng số đơn hàng và k là số đơn hàng lớn:

- `count = 0`: 1 lần.
- Dòng `if`: n lần vì phải kiểm tra tất cả đơn hàng.
- Dòng `count += 1`: k lần vì chỉ chạy khi đơn hàng đạt ngưỡng.
- `return`: 1 lần.

Tổng số bước:

**f(n, k) = 1 + n + k + 1 = n + k + 2**

## 4. Số bước nhỏ nhất và lớn nhất với 1.000 đơn

| Trường hợp | Khi nào | Số bước |
|---|---|---|
| Nhỏ nhất | Không có đơn nào đạt từ 500.000đ trở lên (k = 0) | 1.002 bước |
| Lớn nhất | Cả 1.000 đơn đều đạt từ 500.000đ trở lên (k = 1.000) | 2.002 bước |

## 5. Dòng điều kiện sai

Điều kiện cũ:

`if order["amount"] > threshold:`

Điều kiện này sai vì đơn hàng có giá trị đúng 500.000đ cũng phải được tính là đơn lớn.

Cần sửa thành:

`if order["amount"] >= threshold:`

## 6. Rút gọn Big-O

- O(n + 2) = **O(n)**.
- O(2n + 2) = **O(n)**.

Hai hàm có số bước khác nhau nhưng cùng Big-O vì Big-O chỉ quan tâm đến tốc độ tăng trưởng của số bước khi n lớn, bỏ qua hệ số và các hằng số.

## 7. Số bước khi tăng từ 1.000 lên 10.000 đơn

Hàm `total_revenue` có công thức:

**f(n) = n + 2**

- Với 1.000 đơn: 1.000 + 2 = 1.002 bước.
- Với 10.000 đơn: 10.000 + 2 = 10.002 bước.

Số bước tăng khoảng **10 lần** khi số đơn hàng tăng từ 1.000 lên 10.000.