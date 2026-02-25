### 1. Triển khai
1. Yêu cầu hệ thống
* PHP >= 8.1
* Composer
* MySQL
### 2. Các bước thiết lập
1. **Clone project và di chuyển vào thư mục:**
   ```bash
   cd Cdio
2. **Cài đặt các gói**
   composer install
3. **Cấu hình môi trường**
   Tạo file env từ file mẫu
4. **Khởi tạo database và key**
   php artisan key:generate
   php artisan migrate
5. **Chạy server**
   php artisan serve
