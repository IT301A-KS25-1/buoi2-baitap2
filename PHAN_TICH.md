# PHÂN TÍCH LỖI – BÀI 2: BÁO CÁO DOANH THU SHOPEE

## 1. Phân tích hàm total_revenue

Theo quy ước, mỗi dòng lệnh được thực hiện là một bước.

Với n đơn hàng:

| Dòng lệnh | Số lần thực hiện | Số bước |
|---|---:|---:|
| total = 0 | 1 | 1 |
| total += order["amount"] | n | n |
| return total, steps | 1 | 1 |
| **Tổng cộng** | | **n + 2** |

Biểu thức số bước:

**f(n) = n + 2**

Trong mã hiện tại, lệnh `steps += 1` nằm ngoài vòng lặp nên chỉ đếm được 1 lần thực hiện, không phản ánh số lần cộng doanh thu của từng đơn hàng.

## 2. Vị trí đặt lệnh đếm steps

Lệnh `steps += 1` đặt ngoài vòng lặp chỉ chạy 1 lần, dù có 10 hay 1.000 đơn hàng.

Cần đặt lệnh đếm bên trong vòng lặp, ngay sau lệnh xử lý từng đơn hàng, để mỗi lần cộng doanh thu được tính thêm 1 bước.

## 3. Phân tích hàm count_big_orders

Với n đơn hàng và k đơn hàng lớn:

- `count = 0`: chạy 1 lần.
- Dòng `if`: chạy n lần vì mỗi đơn hàng đều phải kiểm tra điều kiện.
- Dòng `count += 1`: chạy k lần vì chỉ những đơn hàng lớn mới được đếm.
- `return`: chạy 1 lần.

Biểu thức số bước:

**f(n, k) = 1 + n + k + 1 = n + k + 2**

## 4. Số bước nhỏ nhất và lớn nhất với 1.000 đơn

- Nhỏ nhất: 1.002 bước, xảy ra khi không có đơn hàng nào đạt ngưỡng 500.000đ (k = 0).
- Lớn nhất: 2.002 bước, xảy ra khi cả 1.000 đơn hàng đều đạt ngưỡng 500.000đ trở lên (k = 1.000).

## 5. Lỗi điều kiện đếm đơn hàng lớn

Đơn hàng có giá trị đúng 500.000đ vẫn được xem là đơn hàng lớn.

Điều kiện hiện tại:

`order["amount"] > threshold`

bị sai vì chỉ tính những đơn có giá trị lớn hơn 500.000đ.

Cần sửa thành:

`order["amount"] >= threshold`

## 6. Rút gọn Big-O

- O(n + 2) được rút gọn thành O(n).
- O(2n + 2) được rút gọn thành O(n).

Hai hàm có số bước khác nhau nhưng cùng Big-O vì Big-O chỉ quan tâm đến tốc độ tăng trưởng khi n lớn, bỏ qua hệ số và các hằng số.

## 7. Khi số đơn hàng tăng từ 1.000 lên 10.000

Hàm `total_revenue` có biểu thức số bước:

f(n) = n + 2

- Với 1.000 đơn: 1.002 bước.
- Với 10.000 đơn: 10.002 bước.

Số bước tăng khoảng 10 lần khi số đơn hàng tăng từ 1.000 lên 10.000.

**Kết luận:** Hai hàm đều có độ phức tạp thời gian O(n). Cần đặt lệnh đếm bước đúng vị trí và sửa điều kiện so sánh để kết quả báo cáo chính xác.