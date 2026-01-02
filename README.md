# Black-Aries-Project (PHP Thuần - MVC)

## 1. Giới thiệu
Đây là dự án **PHP thuần** theo mô hình **MVC**, phục vụ cho **mục đích học tập**.  
Website cho phép **cửa hàng nội thất** trình bày và bán các sản phẩm hiện có.

Dự án chạy bằng **XAMPP (Apache + MySQL)** và có sẵn file SQL để khởi tạo cơ sở dữ liệu.

> ✅ Dự án có cơ chế **tự động tạo tài khoản Admin** khi khởi tạo/chạy lần đầu (nếu chưa tồn tại trong DB).

**Tài khoản Admin mặc định:**
- Username: `Admin123`
- Password: `adminblack`

---

## 2 Công nghệ sử dụng
- PHP (thuần)
- Apache (XAMPP)
- MySQL (XAMPP)
- HTML/CSS/JS
- PDO (kết nối DB)

---

## 3 Cấu trúc thư mục dự án


Black-Aries-Project/
├── MVC/
│ ├── Controllers/
│ ├── core/
│ │ ├── App.php
│ │ ├── Controller.php
│ │ ├── Database.php
│ │ └── DModel.php
│ ├── Models/
│ ├── Views/
│ │ ├── components/
│ │ └── pages/
│ └── Bridge.php
│
├── public/
│ ├── ajax/
│ ├── css/
│ ├── icon/
│ ├── images/
│ ├── js/
│ └── mail/
│
├── .htaccess
├── .gitignore
├── Black_Aries.sql
└── index.php


**Ghi chú:**
- `index.php` là entry point.
- `MVC/core` chứa các lớp nền tảng (App/Controller/Database/...).
- `public/` chứa tài nguyên tĩnh (css/js/images/ajax/...).
- `.htaccess` phục vụ rewrite route (nếu Apache bật mod_rewrite).

---

## 4 Yêu cầu môi trường
Trước khi chạy dự án, bạn cần:
- Cài **XAMPP**
- Start **Apache** và **MySQL**

---

## 5 Cách cài đặt & chạy dự án

### Bước 1: Clone project từ GitHub
```bash
git clone https://github.com/codebybinh/Black-Aries-Project.git

Bước 2: Đưa thư mục dự án vào htdocs

Copy/di chuyển thư mục Black-Aries-Project vào:

C:\xampp\htdocs\


Ví dụ:

C:\xampp\htdocs\Black-Aries-Project

Bước 3: Khởi động XAMPP

Mở XAMPP Control Panel:

Start Apache

Start MySQL

Bước 4: Import Database (MySQL)

Mở phpMyAdmin:

http://localhost/phpmyadmin


Tạo database (nếu file SQL chưa tự tạo DB):

Ví dụ đặt tên: black_aries (hoặc tên theo file SQL)

Chọn tab Import

Chọn file SQL trong project:

Black-Aries-Project/Black_Aries.sql


Nhấn Go để import

✅ Sau khi import, hệ thống sẽ có bảng dữ liệu cần thiết.

Bước 5: Cấu hình kết nối DB

Mở file cấu hình kết nối (thường nằm tại):

MVC/core/Database.php


Kiểm tra các thông số dạng:

host: localhost

user: root

password: "" (mặc định XAMPP)

database: (tên DB bạn đã import)

⚠️ Nếu bạn import vào DB tên khác, hãy sửa lại đúng tên DB trong Database.php.

Bước 6: Chạy project

Mở trình duyệt:

http://localhost/Black-Aries-Project/
