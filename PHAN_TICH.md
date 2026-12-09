
# Phân tích và thiết kế: Tiết kiệm tích lũy Techcombank

## 1. Input / Output

| Chức năng | Input | Output | Trường hợp lỗi |
|---|---|---|---|
| 1. Nhập tiền gửi và lãi suất | Tiền gửi: số nguyên từ 1 triệu đến 10 tỷ; lãi suất: 0–20%/năm, tối đa 2 chữ số thập phân | Lưu thông tin và in xác nhận | Lỗi tiền gửi hoặc lãi suất không hợp lệ |
| 2. Số dư sau n tháng | Số tháng từ 1 đến 600 | Số dư sau n tháng | Lỗi: Số tháng phải là số nguyên từ 1 đến 600 |
| 3. Số tháng đạt mục tiêu | Số tiền mục tiêu | Số tháng ít nhất để đạt mục tiêu | Số dư không tăng hoặc cần hơn 600 tháng |
| 4. Bảng số dư cuối mỗi năm | Số năm từ 1 đến 50 | Danh sách số dư cuối mỗi năm | Lỗi: Số năm phải là số nguyên từ 1 đến 50 |
| 5. Thoát | Lựa chọn 5 | Thông báo cảm ơn và kết thúc | Không có |

### Các trường hợp đặc biệt

- Chưa nhập tiền gửi và lãi suất:
  - In: Chưa nhập tiền gửi và lãi suất (chức năng 1).
- Lãi suất bằng 0:
  - Số dư giữ nguyên.
  - Không thể đạt mục tiêu lớn hơn tiền gửi.
- Lãi tháng bằng 0:
  - Báo: Số dư không tăng, không bao giờ đạt mục tiêu.
- Đã đạt mục tiêu:
  - Trả về 0 tháng.
- Cần hơn 600 tháng:
  - Báo: Cần hơn 600 tháng để đạt mục tiêu.
- Nhập sai dữ liệu:
  - In lỗi theo thông báo của hàm nghiệp vụ.
  - Quay lại menu chính.

## 2. Luồng chương trình

1. Khởi tạo principal và rate_bp bằng None.
2. Hiển thị menu chính.
3. Nhận lựa chọn của người dùng.
4. Xử lý theo chức năng:
   - Chức năng 1:
     - Nhập tiền gửi và lãi suất.
     - Kiểm tra dữ liệu.
     - Lưu thông tin nếu hợp lệ.
   - Chức năng 2:
     - Kiểm tra đã nhập thông tin.
     - Nhập số tháng.
     - Gọi balance_after().
     - In số dư.
   - Chức năng 3:
     - Kiểm tra đã nhập thông tin.
     - Nhập số tiền mục tiêu.
     - Gọi months_to_reach().
     - In số tháng cần thiết.
   - Chức năng 4:
     - Kiểm tra đã nhập thông tin.
     - Nhập số năm.
     - Gọi yearly_table().
     - In số dư cuối mỗi năm.
   - Chức năng 5:
     - In lời cảm ơn.
     - Kết thúc chương trình.
5. Nếu dữ liệu không hợp lệ:
   - Bắt ValueError.
   - In thông báo lỗi.
   - Tiếp tục vòng lặp menu.

## 3. Ba hàm đệ quy

| Hàm | Trường hợp cơ sở | Bước đệ quy | Vì sao dừng |
|---|---|---|---|
| balance_after | months == 0, trả về principal | Tính lãi tháng, cộng vào gốc và gọi lại với months - 1 | Số tháng giảm 1 sau mỗi lần gọi, không thể giảm mãi |
| months_to_reach | principal >= target, trả về số tháng hiện tại | Tính lãi, cộng vào gốc và gọi lại với months + 1 | Số dư tăng hoặc phát hiện lãi bằng 0; giới hạn 600 tháng |
| yearly_table | years == 0, trả về [] | Tính số dư sau 12 tháng rồi gọi lại với years - 1 | Số năm giảm 1 sau mỗi lần gọi |

### Phân tích balance_after

- Trường hợp cơ sở: Không còn tháng nào cần tính.
- Bước đệ quy:
  - Tính lãi tháng hiện tại.
  - Cộng lãi vào số dư.
  - Gọi lại hàm với số tháng giảm 1.
- Đảm bảo dừng vì số tháng luôn giảm và đạt 0.

### Phân tích months_to_reach

- Trường hợp cơ sở 1:
  - Nếu principal >= target thì trả về số tháng hiện tại.
- Trường hợp cơ sở 2:
  - Nếu lãi tháng bằng 0 thì báo lỗi, không tiếp tục đệ quy.
- Trường hợp cơ sở 3:
  - Nếu đã tính đủ 600 tháng mà chưa đạt mục tiêu thì báo lỗi.
- Bước đệ quy:
  - Tính lãi tháng.
  - Cộng lãi vào gốc.
  - Tăng biến months thêm 1.
  - Gọi lại hàm.

Đảm bảo dừng vì:
- Số dư đạt mục tiêu; hoặc
- Lãi tháng bằng 0; hoặc
- Đã chạm giới hạn 600 tháng.

### Phân tích yearly_table

- Trường hợp cơ sở: years == 0, trả về danh sách rỗng.
- Bước đệ quy:
  - Gọi balance_after() để tính số dư sau 12 tháng.
  - Đưa kết quả vào danh sách.
  - Gọi lại yearly_table() với years - 1.
- Đảm bảo dừng vì số năm giảm dần về 0.

## 4. Độ sâu đệ quy và giới hạn 600 tháng

Hàm months_to_reach() chỉ được phép xử lý tối đa 600 tháng.

- Lần gọi đầu tiên có months = 0.
- Mỗi lần đệ quy, months tăng thêm 1.
- Khi months đạt 600 mà chưa đạt mục tiêu, hàm báo lỗi.
- Vì vậy, tối đa có 601 tầng gọi, tương ứng các giá trị months từ 0 đến 600.

Python thường có giới hạn đệ quy mặc định khoảng 1.000 tầng.

Do đó:
- 601 tầng nhỏ hơn giới hạn mặc định.
- Tránh được RecursionError trong trường hợp cần quá nhiều tháng.
- Nếu lãi tháng bằng 0, hàm dừng ngay thay vì gọi đệ quy vô hạn.

Ngoài ra:
- balance_after() tối đa 600 tháng.
- yearly_table() tối đa 50 lần gọi đệ quy.
- Mỗi năm gọi balance_after() để tính 12 tháng.
