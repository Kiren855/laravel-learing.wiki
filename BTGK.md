Welcome to the laravel-learing wiki!

# Câu 1 Trình bầy framework
## 1. Framework tự chọn, liệt kê các vấn đề cài đặt để chạy được framework. 
### 1.1. Giới thiệu về Laravel
Laravel là một framework PHP mã nguồn mở phổ biến được thiết kế để phát triển ứng dụng web hiện đại và dễ bảo trì. Nó cung cấp một cách tiếp cận đơn giản và mạnh mẽ để xử lý các tác vụ phức tạp như xử lý định tuyến, tương tác với cơ sở dữ liệu, và giao diện người dùng.

### 1.2 Lý do chọn framework
 Laravel tuân theo kiến trúc MVC, giúp tách biệt logic ứng dụng, giao diện và dữ liệu. Điều này làm cho mã nguồn trở nên dễ quản lý, bảo trì và mở rộng. và đặc biệt nó là framework được sử dụng nhiều nhất trong ngôn ngữ PHP
### 1.3. Yêu cầu cài đặt
Trước khi bắt đầu phát triển ứng dụng với Laravel, cần phải đảm bảo rằng hệ thống đáp ứng các yêu cầu sau:

- PHP: Laravel yêu cầu PHP phiên bản 7.3 trở lên.
- Composer: Để quản lý các gói phụ thuộc và cài đặt Laravel.
- Web Server: Apache hoặc Nginx là lựa chọn phổ biến.
- Cơ sở dữ liệu: Laravel hỗ trợ nhiều hệ quản trị cơ sở dữ liệu như MySQL, PostgreSQL, SQLite, và SQL Server.
- Một số extension PHP: Cần phải cài đặt và kích hoạt một số extension như OpenSSL, PDO, Mbstring, Tokenizer, XML, và Ctype.

### 1.4. Cài đặt Laravel
Sau khi đã đảm bảo hệ thống đáp ứng các yêu cầu cài đặt, bạn có thể cài đặt Laravel bằng cách sử dụng Composer thông qua dòng lệnh sau:
- ```composer create-project --prefer-dist laravel/laravel tên_project```

### 1.5. Cấu hình
- Environment Configuration: Laravel sử dụng file .env để cấu hình môi trường. Bạn cần phải sao chép file .env.example thành .env sử dụng câu lệnh ```cp .env.example .env``` và cấu hình các thông số như cơ sở dữ liệu, URL, và cấu hình khác cho dự án của bạn.
- Key Generation: Chạy lệnh ```php artisan key:generate``` để tạo ra một key ứng dụng duy nhất cho ứng dụng Laravel của bạn.
### 1.6 Cấu trúc thư mục
#### Thư mục app/http/Controller/HelloController: 
```php
class HelloController extends Controller
{
    public function show()
    {
        return view('welcome');
    }
} 
```
- **class HelloController extends Controller**:
Đây là một lớp controller trong Laravel. Lớp này mở rộng từ Controller class, điều này cho phép chúng ta sử dụng các phương thức và tính năng mà Laravel cung cấp cho các controller.

- **Phương thức show()**:
Phương thức này xử lý yêu cầu để hiển thị trang "Hello, World!". Trong trường hợp này, nó đơn giản chỉ trả về một view, có tên là 'welcome'.

#### Thư mục Routes/web: 
```php
use Illuminate\Support\Facades\Route;
use App\Http\Controllers\HelloController;

Route::get('/hello', [HelloController::class, 'show']);
``` 
- Đoạn mã này định nghĩa một tuyến đường (route) cho yêu cầu HTTP GET đến đường dẫn /hello.
- Khi một yêu cầu đến /hello được nhận, Laravel sẽ gọi phương thức show() của HelloController để xử lý yêu cầu.

#### Thư mục resourses/views/welcome
```html
<h1>Hello, World!</h1>
```
- View: Đây là tệp view được hiển thị khi phương thức show() của HelloController được gọi.
- Trong trường hợp này, view hiển thị một tiêu đề "Hello, World!" trong thẻ h1 của HTML.

### 1.7. Chạy ứng dụng
Chạy ứng dụng Laravel bằng cách sử dụng dòng lệnh ```php artisan serve```. Sau khi chạy xong, sử dụng url ```http://127.0.0.1:8000/hello``` server cung cấp để truy cập ứng dụng.

## 2. Upload Thư Mục Framework
Sau khi cài đặt và cấu hình, bạn cần tải lên thư mục của framework lên hệ thống. Điều này có thể làm thông qua giao diện trình quản lý phiên bản của hệ thống quản lý mã nguồn như GitHub, GitLab, hoặc Bitbucket.

## 3. Screenshot Màn Hình Chạy Project
Project sau khi truy cập vào url mà server cung cấp
![](https://github.com/Kiren855/laravel-learing/blob/main/public/Screenshot%202024-05-24%20141903.png)

# Câu 2: Trình bầy bài toán security
## 2.1 Vấn đề an ninh
### Cross-site Request Forgery:
Mô tả: là kỹ thuật tấn công giả mạo chính chủ thể của nó. CSRF nói đến việc tấn công vào chứng thực request trên web thông qua việc sử dụng Cookies. Đây là nơi mà các hacker có khả năng sử dụng thủ thuật để tạo request mà bạn không hề biết. Vì vậy, một CSRF là hacker lạm dụng sự tin tưởng của một ứng dụng web trên trình duyệt của nạn nhân.

### Authentication Security:
Mô tả: Bảo vệ cơ chế xác thực người dùng là một phần quan trọng của an ninh web, nhằm ngăn chặn các cuộc tấn công như brute force attack, session hijacking, và các phương pháp tấn công khác nhằm đánh cắp thông tin xác thực của người dùng.
### SQL Injection:
Mô tả: SQL Injection là một loại tấn công mà kẻ tấn công chèn các câu lệnh SQL độc hại vào các trường dữ liệu đầu vào, từ đó có thể thực thi các lệnh SQL không được kiểm soát.

## 2.2 Giải pháp an ninh 
### Cross-site Request Forgery
phía client sử dụng @scrf của engine blade
```php
<form method="POST" action="/login">
        @csrf 
        <div>
            <label for="email">Email:</label>
            <input type="email" id="email" name="email" required>
        </div>
        <div>
            <label for="password">Password:</label>
            <input type="password" id="password" name="password" required>
        </div>
        <button type="submit">Login</button>
    </form>
```

### Authentication Security
Dự án sử dụng jwt (Json Web Token) để xác thực người dùng:
```php
 public function login()
    {
        $credentials = request(['email', 'password']);

        if (!$token = auth('api')->attempt($credentials)) {
            return response()->json(['error' => 'Unauthorized'], 401);
        }

        $data = [
            'sub' => auth('api')->user()->id,
            'random' => rand() . time(),
            'exp' => time() + config('jwt.refresh_ttl')
        ];

        $refresh_token = JWTAuth::getJWTProvider()->encode($data);

        return $this->respondWithToken($token, $refresh_token);
    }
```
- Không lộ key ra ngoài mà phải bảo mật trong file .env (file không được lộ ra ngoài)
```.env
JWT_SECRET=dnx4uDQJJUdWAntVEZDKW5HXXVViQTQ8GKth0ZcK2Vhdjhf
```
- sử dụng 2 loại token là access token và refreshToken, access token nên để hạn ít thời gian , và sử dụng refresh lấy lại token mỗi khi access token hết hạn.
- phải đảm bảo mỗi khi logout thì token cũ phải cho vào blacklist , tránh trường hợp hacker sử dụng token cũ tiếp tục sử dụng hệ thống với thông tin của user bị đánh cắp.

### SQL Injection
- Sử dụng các câu lệnh Prepared Statements hoặc Parameterized Queries để tránh việc chèn trực tiếp dữ liệu người dùng vào câu lệnh SQL.
```php 
$stmt = $pdo->prepare("SELECT * FROM users WHERE username = ?");
$stmt->execute([$username]);
```
