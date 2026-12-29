# Phân tích lỗi: gộp lịch nhiều bến

## 1. Chạy tay mã hiện tại với ba bến

| k | Hai list đem trộn | result sau vòng |
|---|---|---|
| Không có | Không có | `["05:30", "09:15", "22:00"]` |
| 1 | Miền Đông và Miền Tây | `["05:30", "06:00", "09:15", "13:00", "22:00"]` |

Bến An Sương không được trộn vì `range(1, len(schedules) - 1)` chỉ chạy đến trước vị trí cuối cùng.

## 2. Các giá trị k theo số bến

| Số bến | Giá trị k |
|---|---|
| 1 | Không có |
| 2 | Không có |
| 3 | 1 |
| 4 | 1, 2 |

## 3. Lỗi làm đổi lịch gốc

Dòng `result = schedules[0]` khiến result và list của bến cùng tham chiếu đến một list.

Khi chỉ có một bến, vòng lặp không chạy nên result vẫn là list gốc. Vì vậy, `board.append("21:00")` cũng thêm chuyến vào lịch gốc.

Khi có từ ba bến trở lên, vòng lặp chạy và `merge()` tạo list mới nên không còn dùng chung list ban đầu.

Lưu ý: Với hai bến, vòng lặp cũng không chạy nên vẫn xảy ra lỗi dùng chung list.

## 4. Lỗi ngày nghỉ lễ và giá trị khởi đầu đúng

Dòng `result = schedules[0]` gây lỗi `IndexError` khi schedules rỗng vì không có phần tử ở vị trí 0.

Nên khởi tạo:

`result = []`

Sau đó trộn lần lượt từng bến bằng `merge()`.

Cách này xử lý được cả ba trường hợp:
- Không có bến: trả về list rỗng.
- Một bến: trả về list mới.
- Nhiều bến: trộn tất cả các bến.

## 5. Các lần gọi merge sau khi sửa

Lần 1:

`merge(mien_dong, mien_tay)`

Kết quả:

`["05:30", "06:00", "09:15", "13:00", "22:00"]`

Số phép so sánh: 4.

Lần 2:

`merge(result, an_suong)`

Kết quả:

`["05:30", "06:00", "07:00", "09:15", "10:30", "13:00", "22:00", "23:00"]`

Số phép so sánh: 7.

Tổng số phép so sánh: 11.

## 6. Số phép so sánh của trộn lần lượt

Với k bến, mỗi bến có m chuyến:
- Lần trộn thứ nhất: nhiều nhất 2m - 1 phép so sánh.
- Lần trộn thứ hai: nhiều nhất 3m - 1 phép so sánh.
- Tiếp tục đến lần cuối: nhiều nhất km - 1 phép so sánh.

Tổng số phép so sánh nhiều nhất:
m * (k - 1) * (k + 2) / 2 - (k - 1)
Với k = 3, m = 50:
50 * 5 - 2 = 248 phép so sánh
Với k = 30, m = 50:
50 * 464 - 29 = 23171 phép so sánh
## 7. So với nối rồi Merge sort

Nếu nối tất cả các list rồi gọi Merge sort:

- Nối các list: O(k*m).
- Merge sort: O(k*m*log(k*m)).
- Tổng độ phức tạp: O(k*m*log(k*m)).

Cách này có thể tốt hơn khi số bến lớn vì Merge sort có độ phức tạp thấp hơn cách trộn lần lượt O(m*k²).

Trộn lần lượt phù hợp khi số bến ít và muốn tận dụng các list đã được sắp xếp.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| `[]` | `[]` | `[]` |
| `[["08:00", "20:00"]]` | `["08:00", "20:00"]` | `["08:00", "20:00"]` |
| `[["06:00"], ["08:00"]]` | `["06:00", "08:00"]` | `["06:00", "08:00"]` |
| `[["06:00"], [], ["08:00"]]` | `["06:00", "08:00"]` | `["06:00", "08:00"]` |