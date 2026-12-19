# Phân tích lỗi: bảng tài xế tự mở rộng

## 1. Chạy tay kịch bản (mã hiện tại)

| Lệnh put | _size | _capacity | load_factor() | Gọi _resize? |
| --- | --- | --- | --- | --- |
| 1. TX1001 | 1 | 8 | 0 | Không |
| 2. TX1002 | 2 | 8 | 0 | Không |
| 3. TX1003 | 3 | 8 | 0 | Không |
| 4. TX1004 | 4 | 8 | 0 | Không |
| 5. TX1005 | 5 | 8 | 0 | Không |
| 6. TX1006 | 6 | 8 | 0 | Không |
| 7. TX1007 | 7 | 8 | 0 | Không |
| 8. TX1008 | 24 | 32 | 0 | Có (mở rộng lồng nhau: 8 -> 16 -> 32) |
| 9. TX1009 | 25 | 32 | 0 | Không |
| 10. TX1010 | 26 | 32 | 0 | Không |
| 11. TX1011 | 27 | 32 | 0 | Không |
| 12. TX1012 | 28 | 32 | 0 | Không |
| 13. TX1013 | 29 | 32 | 0 | Không |

## 2. Phép chia trong load_factor và lần mở rộng đầu

- Phép chia lấy phần nguyên `//` bỏ phần thập phân. Với dữ liệu kịch bản, `_size` thường nhỏ hơn `_capacity` nên trả `0` (chỉ trả `1` khi `_size == _capacity`).
- Nếu chỉ xét điều kiện `>= 0.75` (trên hệ số tải thực), bảng 8 ô mở rộng lần đầu ở **tài xế thứ 6** (`6 / 8 = 0.75 >= 0.75`).

## 3. put bên trong _resize

- Mỗi lệnh `self.put(pair[0], pair[1])` trong `_resize()` coi cặp cũ là khóa mới (vì `_buckets` mới đang rỗng), chèn vào bucket mới và thực hiện `self._size += 1`.
- Sau lần mở rộng đầu tiên ở mã hiện tại (`n = 8`, từ 8 -> 16 -> 32), `_size` tăng lên **24**.
- Chuỗi gọi lồng nhau: `put(TX1008)` -> `_resize()` (8 -> 16) -> `put()` x 8 -> `_resize()` (16 -> 32) -> `put()` x 16.

## 4. Chỉ sửa phép chia thì còn lỗi gì

Khi chỉ đổi `//` thành `/` mà giữ nguyên `_resize()` gọi `put()`:
- Sau 6 tài xế: 32 ô, size 18, hệ số tải 0.5625
- Sau 7 tài xế: 32 ô, size 19, hệ số tải 0.59375
- Sau 13 tài xế: 64 ô, size 37, hệ số tải 0.578125

**Lỗi còn lại:** `_size` vẫn bị đếm lặp (phình gấp ~2–3 lần thực tế) và bảng mở rộng sớm/nhiều lần hơn đặc tả.

## 5. > 0.75 hay >= 0.75

- Với `>= 0.75`, bảng 8 ô mở rộng ở **tài xế thứ 6** (`6 / 8 = 0.75`).
- Với **1.000 tài xế** (sau khi đã sửa `load_factor()` và `_resize()`), cả hai đều cho **số ô cuối cùng bằng nhau là 2.048 ô** (8 lần mở rộng), chỉ khác mốc kích hoạt:
  - `> 0.75`: mở rộng tại `7, 13, 25, 49, 97, 193, 385, 769`.
  - `>= 0.75`: mở rộng tại `6, 12, 24, 48, 96, 192, 384, 768`.

## 6. Số lần mở rộng và số cặp băm lại với 100 tài xế

- Số lần mở rộng: **5 lần** (tại tài xế thứ **7, 13, 25, 49, 97**).
- Tổng số cặp được băm lại: `7 + 13 + 25 + 49 + 97 = 191` cặp.

## 7. Gấp đôi hay cộng thêm 8 ô

- **Gấp đôi (`*= 2`)** giữ chi phí băm lại khấu hao $O(1)$ mỗi thao tác `put`; cộng cố định (`+ 8`) làm số lần mở rộng tăng tuyến tính, tổng chi phí băm lại thành $O(n^2)$.
- Với **1.000 tài xế** (ngưỡng `> 0.75`):
  - Gấp đôi: **8 lần** mở rộng (cuối cùng 2.048 ô).
  - Cộng thêm 8 ô: **166 lần** mở rộng (cuối cùng 1.336 ô).

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
| --- | --- | --- |
| 6 tài xế (`TX1001`–`TX1006`) | 8 ô, size 6, load_factor 0.75 | Đạt (8 ô, size 6, 0.75) |
| 7 tài xế (`TX1001`–`TX1007`) | 16 ô, size 7, load_factor 0.4375, tra đúng 7/7 | Đạt (16 ô, size 7, 0.4375) |
| Cập nhật tên 20 lần 1 tài xế | size và capacity không đổi, get trả tên mới nhất | Đạt |
| 100 tài xế (mọi cặp đúng ô) | size 100, capacity 256, mọi cặp đúng bucket, tra đúng 100/100 | Đạt |
| Tra mã không có (`TX9999`) | Trả `None` (hoặc `default`) | Đạt |