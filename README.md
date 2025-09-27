# Cookie Session Authentication API

Đây là một ứng dụng Node.js sử dụng Express và MongoDB để xác thực người dùng bằng cookie session.

## Yêu cầu hệ thống

- Node.js
- MongoDB
- Postman (để test API)

## Cài đặt và chạy ứng dụng

1. Cài đặt các dependencies:
```bash
npm install
```

2. Khởi động MongoDB server (đảm bảo MongoDB đang chạy trên localhost:27017)

3. Chạy ứng dụng:
```bash
node app.js
```

Server sẽ chạy tại: `http://localhost:3000`

## Cấu trúc API

### 1. Đăng ký người dùng
- **URL**: `POST /auth/register`
- **Mô tả**: Tạo tài khoản người dùng mới
- **Body**: JSON
```json
{
  "username": "tênđăngNhập",
  "password": "mậtKhẩu"
}
```
[Demo](./public/results/register.png)

### Check user [Demo](./public/results/check_user.png)
### 2. Đăng nhập
- **URL**: `POST /auth/login`
- **Mô tả**: Đăng nhập và tạo session
- **Body**: JSON
```json
{
  "username": "tênĐăngNhập",
  "password": "mậtKhẩu"
}
```
[Demo](./public/results/login.png)
### check session [Demo](./public/results/check_session.png)
### 3. Đăng xuất
- **URL**: `GET /auth/logout`
- **Mô tả**: Đăng xuất và xóa session
[Demo](./public/results/logout.png)
### check xóa session [Demo](./public/results/cookie_deleted.png)
### 4. Xem thông tin cá nhân
- **URL**: `GET /auth/profile`
- **Mô tả**: Lấy thông tin người dùng đã đăng nhập (route được bảo vệ)
[Demo](./public/results/profile.png)


## Các trường hợp lỗi để test

### 1. Đăng ký với username đã tồn tại
- Thử đăng ký lại với cùng username
- Kết quả: Status 400, thông báo lỗi

### 2. Đăng nhập với thông tin sai
- Username không tồn tại hoặc password sai
- Kết quả: Status 400, "Invalid username or password"

### 3. Truy cập route được bảo vệ khi chưa đăng nhập
- Không có cookie session
- Kết quả: Status 401, "Unauthorized"

## Lưu ý quan trọng

1. **Cookie tự động**: Postman sẽ tự động lưu và gửi cookie trong các request tiếp theo
2. **Session timeout**: Session sẽ hết hạn sau 1 giờ (cấu hình trong `app.js`)
3. **Database**: Đảm bảo MongoDB đang chạy trước khi test
4. **Collection**: Có thể tạo Postman Collection để lưu tất cả các request test

## Troubleshooting

- Nếu gặp lỗi kết nối MongoDB: Kiểm tra MongoDB service đang chạy
- Nếu cookie không được lưu: Kiểm tra cài đặt Postman về cookie
- Nếu session không hoạt động: Restart server và thử lại

---

**Tác giả**: [Tuan Anh]  
**Ngày tạo**: September 2025
