# Local Passport Website

Dự án này minh họa **ứng dụng web xác thực bằng Passport Local Strategy trong Node.js**.  
Người dùng có thể **Đăng ký (Register), Đăng nhập (Login), Đăng xuất (Logout)** và truy cập trang **Profile**.  
Giao diện được xây dựng bằng EJS template.

---

## 1. Cách chạy project

| Bước | Code |
|------|------|
| Cài thư viện cần thiết | cmd->```npm install``` -> ```npm install express body-parser mongoose passport passport-local express-session ejs``` |
| Chạy server | cmd->```node app.js``` |

Mặc định server chạy tại: **http://localhost:3000**

---

## 2. Các trang chính

### a. Đăng ký (Register)
- **URL**: `http://localhost:3000/register`  
- Form: nhập `username`, `password`  
- **Kết quả**: Đăng ký thành công đăng nhập → hiển thị thông báo `"User registered successfully"` và được lưu vào MongoDB.  
![Register](public/results/register.png)

![Register_DB](public/results/register_db.png)

---

### b. Đăng nhập (Login)
- **URL**: `http://localhost:3000/login`  
- Form: nhập `username`, `password`  
- **Kết quả**: Nếu hợp lệ → chuyển hướng sang trang Profile. Nếu sai → lỗi.  
![Login](public/results/login.png)

---

### c. Trang cá nhân (Profile)
- **URL**: `http://localhost:3000/profile`  
- Yêu cầu đã đăng nhập.  
- **Kết quả**: Hiển thị `"Welcome, <username>"`.  
![Profile](public/results/profile.png)

---

### d. Đăng xuất (Logout)
- **URL**: `http://localhost:3000/logout`  
- **Kết quả**: Session bị hủy, quay về trang Login.  
![Logout](public/results/logout.png)

---

## 3. Cấu trúc thư mục
```plaintext
local_passport_website/
 ├── app.js
 ├── package.json
 ├── config/
 │    └── passport.js
 ├── models/
 │    └── User.js
 ├── routes/
 │    └── auth.js
 ├── views/
 │    ├── login.ejs
 │    ├── profile.ejs
 │    └── register.ejs
 ├── public/
 │    └── results/
 │         ├── register.png
 │         ├── login.png
 │         ├── profile.png
 │         └── logout.png
 └── README.md
```

## Credit


This project was created by [Kevinkien25](https://github.com/Kevinkien25)