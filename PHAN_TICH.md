# PHÂN TÍCH – TÂM ANH VISIT LOOKUP CLI

## 1. Mô tả dữ liệu

Mỗi lượt khám là một tuple `(mã_bác_sĩ, giờ_khám, mã_bệnh_nhân)`.
Danh sách luôn được sắp xếp tăng dần theo `(mã bác sĩ, giờ khám)`.
Mã bác sĩ và mã bệnh nhân được chuẩn hóa thành chữ in hoa trước khi xử lý.

## 2. Input / Output của các chức năng

### Chức năng 1 – Xem lịch khám
- Input: lựa chọn `1`.
- Output: toàn bộ lượt khám, mỗi dòng có vị trí bắt đầu từ 0.
- Lịch rỗng: không in dòng dữ liệu nào.

### Chức năng 2 – Tra lượt khám bác sĩ
- Input: lựa chọn `2`, mã bác sĩ.
- Output nếu có lịch: các lượt khám liên tiếp của bác sĩ và tổng số lượt, vị trí đầu/cuối.
- Output nếu không có lịch: thông báo chưa có lượt và vị trí chèn.
- Mã sai: in `Lỗi: Mã bác sĩ phải có dạng BS và 3 chữ số`, quay lại menu.
- Bẫy đầu/cuối: vẫn lấy đủ nhóm, kể cả nhóm ở vị trí 0 hoặc kết thúc tại `len(visits)`.
- Lịch rỗng: vị trí chèn là 0.

### Chức năng 3 – Thêm lượt khám
- Input: mã bác sĩ, giờ khám, mã bệnh nhân.
- Output thành công: vị trí vừa chèn.
- Mã bác sĩ sai, giờ sai, mã bệnh nhân sai hoặc trùng giờ: in đúng thông báo lỗi và không thay đổi danh sách.
- Giờ mới có thể ở đầu, giữa hoặc cuối nhóm; bác sĩ chưa có lịch được chèn tại vị trí phù hợp theo mã bác sĩ.

### Chức năng 4 – Thoát
- Input: lựa chọn `4`.
- Output: `Lịch có n lượt khám. Tạm biệt!` rồi kết thúc chương trình.
- Lựa chọn khác 1–4: thông báo không hợp lệ và tiếp tục menu.

## 3. Luồng chương trình

1. Tạo dữ liệu mẫu bằng `make_visits()`.
2. Hiển thị menu và nhận lựa chọn.
3. Nếu chọn xem lịch, in danh sách kèm chỉ số.
4. Nếu chọn tra cứu, kiểm tra mã bác sĩ, gọi `visits_of()`, in kết quả.
5. Nếu chọn thêm, kiểm tra lần lượt mã bác sĩ, giờ, mã bệnh nhân; gọi `add_visit()`.
6. Bắt `ValueError` tại menu để thông báo lỗi mà không làm chương trình dừng.
7. Nếu chọn thoát, in số lượt hiện có và kết thúc vòng lặp.

## 4. Hai biên tìm kiếm nhị phân

Cả hai hàm dùng đoạn tìm kiếm nửa mở `[low, high)`, khởi tạo `low = 0`, `high = n`, và tính `mid = (low + high) // 2`.

### `first_position(visits, doctor)`
Mục tiêu: tìm vị trí đầu tiên có mã bác sĩ `>= doctor`.
- Nếu `visits[mid][0] >= doctor`, thu hẹp bên phải: `high = mid`.
- Ngược lại, bỏ nửa trái đến mid: `low = mid + 1`.
- Kết thúc khi `low == high`, trả về `low`.

### `after_last(visits, doctor)`
Mục tiêu: tìm vị trí đầu tiên có mã bác sĩ `> doctor`.
- Nếu `visits[mid][0] > doctor`, thu hẹp bên phải: `high = mid`.
- Ngược lại, cập nhật `low = mid + 1`.
- Kết thúc khi `low == high`, trả về `low`.

**Điểm khác nhau duy nhất trong điều kiện so sánh là `>=` và `>`.**
Nhờ đó, hiệu `after_last - first_position` chính là số lượt khám của bác sĩ.

### Chạy tay với BS104

Danh sách mã bác sĩ theo vị trí:
`0: BS101, 1: BS101, 2: BS104, 3: BS104, 4: BS104, 5: BS108, 6: BS112, 7: BS112`.

Với `first_position(BS104)`:
- `[0, 8)`, mid=4, BS104 >= BS104 nên high=4.
- `[0, 4)`, mid=2, BS104 >= BS104 nên high=2.
- `[0, 2)`, mid=1, BS101 < BS104 nên low=2.
- Kết quả: vị trí 2.

Với `after_last(BS104)`:
- `[0, 8)`, mid=4, BS104 không > BS104 nên low=5.
- `[5, 8)`, mid=6, BS112 > BS104 nên high=6.
- `[5, 6)`, mid=5, BS108 > BS104 nên high=5.
- Kết quả: vị trí 5. Vậy BS104 có `5 - 2 = 3` lượt, vị trí 2 đến 4.

### Chạy tay với BS105

Với `first_position(BS105)`:
- `[0, 8)`, mid=4, BS104 < BS105 nên low=5.
- `[5, 8)`, mid=6, BS112 >= BS105 nên high=6.
- `[5, 6)`, mid=5, BS108 >= BS105 nên high=5.
- Kết quả: vị trí 5.

Với `after_last(BS105)`:
- `[0, 8)`, mid=4, BS104 không > BS105 nên low=5.
- `[5, 8)`, mid=6, BS112 > BS105 nên high=6.
- `[5, 6)`, mid=5, BS108 > BS105 nên high=5.
- Kết quả: vị trí 5. Vậy BS105 chưa có lịch, vị trí chèn là 5.

## 5. Vì sao không tìm một lượt rồi đi ngược/đi xuôi?

Cách cũ có thể tìm thấy một lượt bất kỳ, sau đó phải đi ngược và xuôi để gom nhóm. Nếu bác sĩ có `k` lượt, phần mở rộng nhóm tốn `O(k)`; tìm lượt ban đầu bằng duyệt tuyến tính có thể tốn `O(n)`. Cách triển khai sai điểm bắt đầu còn dễ bỏ sót lượt đầu/cuối.

Hai lần tìm kiếm nhị phân xác định trực tiếp hai biên trong `O(log n)`, không cần dò tuần tự toàn lịch. Việc lấy kết quả thành list mới tốn thêm `O(k)` để sao chép các lượt được trả về.

## 6. Thêm lượt khám và độ phức tạp

`add_visit()` thực hiện:
1. Kiểm tra và chuẩn hóa mã bác sĩ, giờ khám, mã bệnh nhân.
2. Dùng `first_position` và `after_last` xác định đoạn của bác sĩ.
3. Tìm vị trí giờ khám bằng tìm kiếm nhị phân trong đoạn đó.
4. Nếu giờ tại vị trí tìm được trùng giờ nhập, báo lỗi và không sửa lịch.
5. Nếu không trùng, dùng `list.insert()` chèn tuple tại vị trí tìm được.

Độ phức tạp:
- `first_position`: `O(log n)`.
- `after_last`: `O(log n)`.
- Tra cứu hai biên: `O(log n)`; tạo list kết quả `O(k)` nếu cần sao chép k lượt.
- Tìm vị trí giờ trong nhóm: `O(log k)`.
- Chèn vào Python list: `O(n)` trong trường hợp xấu nhất do phải dịch chuyển phần tử.
- Tổng thêm lượt: `O(log n + log k + n) = O(n)` trong trường hợp xấu nhất.
- Bộ nhớ phụ của hai hàm tìm biên: `O(1)`; list kết quả `O(k)`.
