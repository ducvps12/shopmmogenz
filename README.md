Đã hoàn thành
1. Cấu trúc database
Categories (danh mục)
Products (sản phẩm)
Product Packages (gói sản phẩm)
Orders (đơn hàng)
Order Items (chi tiết đơn hàng)
Admin Users (người dùng admin)
2. Frontend
Homepage với hero section và sản phẩm nổi bật
Trang sản phẩm với filter và search
Trang chi tiết sản phẩm
Giỏ hàng
Checkout với form thông tin khách hàng
Trang thanh toán với QR code VietQR
Blog, Giới thiệu, Liên hệ, Ưu điểm
3. Admin Panel
Dashboard với thống kê
Quản lý đơn hàng
Chi tiết đơn hàng
Quản lý sản phẩm
Quản lý danh mục
Đăng nhập/đăng xuất
4. Tính năng
Giỏ hàng bằng session (không cần đăng nhập)
Thanh toán trực tiếp trên website
QR code VietQR
Quản lý đơn hàng thủ công
Thông tin khách hàng đầy đủ (email, phone, Zalo, Facebook, Telegram)
Hướng dẫn sử dụng
Cài đặt
Tạo database và import file config/database.sql
Cấu hình kết nối database trong config/database.php
Cấu hình thông tin thanh toán trong config/database.php
Tạo thư mục assets/images/products/ để upload hình ảnh
Sử dụng
Truy cập http://localhost/index.php để xem website
Truy cập http://localhost/admin/login.php để đăng nhập admin
Username: admin
Password: admin123
Quản lý đơn hàng
Đăng nhập vào admin panel
Vào mục "Đơn hàng" để xem danh sách đơn hàng
Click "Xem" để xem chi tiết đơn hàng
Cập nhật trạng thái đơn hàng và thanh toán
Liên hệ với khách hàng qua email, phone, Zalo, Facebook, Telegram
Lưu ý
Website không yêu cầu đăng ký/login
Thanh toán thủ công qua QR code VietQR
Đơn hàng được lưu vào database
Admin panel để quản lý đơn hàng và liên hệ khách hàng
Có thể tích hợp Google Sheets (tùy chọn) để export đơn hàng
Cấu trúc file

id.mtdvps.com/
├── admin/                 # Admin panel
│   ├── includes/         # Header, sidebar
│   ├── assets/           # CSS cho admin
│   ├── index.php         # Dashboard
│   ├── login.php         # Đăng nhập
│   ├── orders.php        # Quản lý đơn hàng
│   ├── order-detail.php  # Chi tiết đơn hàng
│   ├── products.php      # Quản lý sản phẩm
│   └── categories.php    # Quản lý danh mục
├── assets/               # CSS, JS, images
│   ├── css/
│   ├── js/
│   └── images/products/
├── config/               # Config database
│   ├── database.php
│   └── database.sql
├── includes/             # Header, footer, functions
│   ├── header.php
│   ├── footer.php
│   └── functions.php
├── index.php             # Trang chủ
├── products.php          # Danh sách sản phẩm
├── product-detail.php    # Chi tiết sản phẩm
├── cart.php              # Giỏ hàng
├── checkout.php          # Checkout
├── order-success.php     # Thanh toán thành công
├── blog.php              # Blog
├── gioi-thieu.php        # Giới thiệu
├── lien-he.php           # Liên hệ
└── uu-diem.php           # Ưu điểm


Import database từ config/database.sql
Cấu hình kết nối database trong config/database.php
Upload hình ảnh sản phẩm vào assets/images/products/
