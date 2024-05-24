Welcome to the laravel-learing wiki!

## Câu 1 Trình bầy framework tự chọn cho bài tập cuối kỳ
### 1. Framework tự chọn, liệt kê các vấn đề cài đặt để chạy được framework. 
#### 1.1. Giới thiệu về Laravel
Laravel là một framework PHP mã nguồn mở phổ biến được thiết kế để phát triển ứng dụng web hiện đại và dễ bảo trì. Nó cung cấp một cách tiếp cận đơn giản và mạnh mẽ để xử lý các tác vụ phức tạp như xử lý định tuyến, tương tác với cơ sở dữ liệu, và giao diện người dùng.

#### 1.2. Yêu cầu cài đặt
Trước khi bắt đầu phát triển ứng dụng với Laravel, cần phải đảm bảo rằng hệ thống đáp ứng các yêu cầu sau:

- PHP: Laravel yêu cầu PHP phiên bản 7.3 trở lên.
- Composer: Để quản lý các gói phụ thuộc và cài đặt Laravel.
- Web Server: Apache hoặc Nginx là lựa chọn phổ biến.
- Cơ sở dữ liệu: Laravel hỗ trợ nhiều hệ quản trị cơ sở dữ liệu như MySQL, PostgreSQL, SQLite, và SQL Server.
- Một số extension PHP: Cần phải cài đặt và kích hoạt một số extension như OpenSSL, PDO, Mbstring, Tokenizer, XML, và Ctype.

#### 1.3. Cài đặt Laravel
Sau khi đã đảm bảo hệ thống đáp ứng các yêu cầu cài đặt, bạn có thể cài đặt Laravel bằng cách sử dụng Composer thông qua dòng lệnh sau:
- **composer create-project --prefer-dist laravel/laravel tên_project**

#### 1.4. Cấu hình
- Environment Configuration: Laravel sử dụng file .env để cấu hình môi trường. Bạn cần phải sao chép file .env.example thành .env sử dụng câu lệnh cp **.env.example .env** và cấu hình các thông số như cơ sở dữ liệu, URL, và cấu hình khác cho dự án của bạn.
- Key Generation: Chạy lệnh **php artisan key:generate** để tạo ra một key ứng dụng duy nhất cho ứng dụng Laravel của bạn.

#### 1.5. Chạy ứng dụng
Chạy ứng dụng Laravel bằng cách sử dụng dòng lệnh **php artisan servehttp://127.0.0.1:8000**. Sau khi chạy xong, sử dụng url à server cung cấp để truy cập ứng dụng.

### 2. Upload Thư Mục Framework
Sau khi cài đặt và cấu hình, bạn cần tải lên thư mục của framework lên hệ thống. Điều này có thể làm thông qua giao diện trình quản lý phiên bản của hệ thống quản lý mã nguồn như GitHub, GitLab, hoặc Bitbucket.

### 3. Screenshot Màn Hình Chạy Project
