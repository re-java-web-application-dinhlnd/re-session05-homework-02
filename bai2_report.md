# Báo cáo Phân tích Bài 2

## 1. Cấu trúc Đối tượng `Dish`
Để lưu trữ thông tin thực đơn, ta định nghĩa một plain object (`Dish`) bao gồm 4 thuộc tính cơ bản:
- `id` (int): Mã định danh duy nhất của mỗi món ăn (Ví dụ: 1, 2, 3...).
- `name` (String): Tên hiển thị của món ăn.
- `price` (double): Giá tiền của món ăn (được format VNĐ trên View).
- `isAvailable` (boolean): `true` (Còn hàng) hoặc `false` (Hết hàng - cần cảnh báo đỏ).

## 2. Sơ đồ xử lý I/O (Luồng dữ liệu)

`Người dùng` -> gửi yêu cầu tới URL /bai2/dishes

-> `DishController` nhận yêu cầu -> gọi `DishService` lấy dữ liệu
-> Sau đó đưa vào Model với key "dishes"
-> Sau đó viewResolver sẽ ánh xạ đến view cụ thể và trả về dish-list.html
-> Thymeleaf sẽ quét qua Model và render dữ liệu vào bảng HTML và hiển thị 