# Nina Source 2022 Full

Mã nguồn website thương mại điện tử / CMS được xây dựng bằng PHP thuần (Pure PHP). Hỗ trợ quản lý sản phẩm, đơn hàng, tin tức, tài khoản người dùng và nhiều tính năng khác.

## Tính năng

- **Quản lý sản phẩm** — danh mục, biến thể màu sắc, watermark ảnh, thu nhỏ ảnh tự động
- **Giỏ hàng & Đơn hàng** — giỏ hàng, mã giảm giá (coupon), quản lý đơn hàng
- **Tin tức & Bài viết** — đăng bài, phân trang AJAX
- **Tài khoản người dùng** — đăng ký, đăng nhập, quản lý thành viên
- **Trang quản trị (Admin)** — quản lý toàn bộ nội dung, tích hợp CKEditor & CKFinder
- **SEO** — URL thân thiện (AltoRouter), meta tags, sitemap.xml
- **Tìm kiếm** — tìm kiếm sản phẩm, tin tức
- **Liên hệ** — form liên hệ, gửi email (PHPMailer)
- **Video** — quản lý và hiển thị video (mp4, mkv)
- **Thư viện ảnh** — album ảnh, Fotorama, PhotoBox
- **Thống kê** — thống kê truy cập
- **Bộ nhớ đệm (Cache)** — caching truy vấn database
- **Bảo mật** — chống SQL Injection, kiểm tra SSL
- **Responsive** — tự nhận diện thiết bị di động (MobileDetect)
- **Xuất file** — PHPExcel, PHPWord

## Yêu cầu hệ thống

- PHP >= 7.0
- MySQL / MariaDB
- Apache hoặc Nginx (hỗ trợ mod_rewrite)

## Cài đặt

1. Clone repository:

   ```bash
   git clone https://github.com/itlethanhson/nina_source_2022_full-.git
   ```

2. Tạo database MySQL và import file SQL (nếu có).

3. Cấu hình kết nối database trong `libraries/config.php`:

   ```php
   'database' => array(
       'url'      => '/nina_source_2022_full/',
       'type'     => 'mysql',
       'host'     => 'localhost',
       'username' => 'root',
       'password' => '',
       'dbname'   => 'nina_source_2022_full',
       'port'     => 3306,
       'prefix'   => 'table_',
       'charset'  => 'utf8mb4'
   ),
   ```

4. Cấu hình virtual host trỏ đến thư mục gốc của dự án.

5. Truy cập website qua trình duyệt.

## Cấu trúc thư mục

```
├── admin/          # Trang quản trị
├── api/            # API xử lý AJAX (giỏ hàng, phân trang, bình luận, ...)
├── assets/         # CSS, JS, fonts, thư viện frontend
├── caches/         # Thư mục cache
├── libraries/      # Thư viện PHP core
│   ├── class/      # Các class chính (Router, Cart, SEO, Cache, ...)
│   ├── config.php  # Cấu hình chung
│   └── router.php  # Định tuyến URL
├── sources/        # Các trang frontend (sản phẩm, tin tức, liên hệ, ...)
├── templates/      # Giao diện & layout
├── upload/         # Thư mục upload file
├── index.php       # Entry point
└── robots.txt      # Cấu hình robots cho SEO
```

## Thư viện sử dụng

### Backend
- [AltoRouter](https://github.com/dannyvankooten/AltoRouter) — định tuyến URL
- [PHPMailer](https://github.com/PHPMailer/PHPMailer) — gửi email
- [PHPExcel](https://github.com/PHPOffice/PHPExcel) — xuất file Excel
- [PHPWord](https://github.com/PHPOffice/PHPWord) — xuất file Word
- [MobileDetect](https://github.com/serbanghita/Mobile-Detect) — nhận diện thiết bị

### Frontend
- [Bootstrap](https://getbootstrap.com/) — framework CSS
- [Font Awesome 6](https://fontawesome.com/) — icon
- [Slick Carousel](https://kenwheeler.github.io/slick/) — slider
- [Owl Carousel 2](https://owlcarousel2.github.io/OwlCarousel2/) — slider
- [Fancybox 3](https://fancyapps.com/fancybox/) — lightbox
- [Fotorama](https://fotorama.io/) — gallery ảnh sản phẩm
- [CKEditor](https://ckeditor.com/) — trình soạn thảo nội dung (admin)

## Tác giả

- **Diệp Phúc Tài** — phuctai.nina@gmail.com

## Giấy phép

Dự án này được phát triển cho mục đích học tập và tham khảo.
