
# PHÂN TÍCH BÀI 2 - TECHCOMBANK

## 1. Input / Output

- Chức năng 1: Nhập tiền gửi và lãi suất. Nếu hợp lệ thì lưu dữ liệu, nếu sai thì báo lỗi.
- Chức năng 2: Nhập số tháng từ 1 đến 600. Kết quả là số dư sau số tháng đã nhập.
- Chức năng 3: Nhập số tiền mục tiêu. Kết quả là số tháng cần để đạt mục tiêu.
- Chức năng 4: Nhập số năm từ 1 đến 50. Kết quả là bảng số dư cuối mỗi năm.
- Chức năng 5: Thoát chương trình.

## 2. Công thức

Lãi một tháng = số dư * lãi suất // 120000.

Số dư mới = số dư cũ + tiền lãi.

## 3. Các hàm đệ quy

### balance_after

- Trường hợp cơ sở: months <= 0, trả về số dư hiện tại.
- Bước đệ quy: Tính lãi một tháng rồi gọi lại hàm với số tháng giảm 1.
- Hàm chắc chắn dừng vì số tháng giảm dần về 0.

### months_to_reach

- Trường hợp cơ sở: Số dư đã đạt mục tiêu thì trả về số tháng.
- Bước đệ quy: Tính lãi và cập nhật số dư rồi gọi lại hàm.
- Nếu số dư không tăng thì báo lỗi, tránh đệ quy vô hạn.
- Nếu vượt 600 tháng thì báo lỗi.

### yearly_table

- Trường hợp cơ sở: years <= 0, trả về danh sách rỗng.
- Bước đệ quy: Tính số dư sau 12 tháng rồi gọi lại hàm với số năm giảm 1.
- Hàm chắc chắn dừng vì số năm giảm dần về 0.

## 4. Giới hạn đệ quy

Hàm months_to_reach tối đa có 601 tầng gọi, tính từ tháng 0 đến tháng 600.

Giới hạn 600 tháng giúp tránh RecursionError vì thấp hơn giới hạn đệ quy mặc định khoảng 1000 tầng của Python.

## 5. Luồng chương trình

1. Hiển thị menu.
2. Nhận lựa chọn của người dùng.
3. Nếu chọn chức năng 1 thì nhập tiền gửi và lãi suất.
4. Nếu chọn chức năng 2, 3 hoặc 4 thì kiểm tra dữ liệu đã nhập.
5. Thực hiện tính toán và hiển thị kết quả.
6. Nếu nhập sai thì thông báo lỗi và quay lại menu.
7. Nếu chọn 5 thì kết thúc chương trình.
