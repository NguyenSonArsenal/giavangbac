# Deploy

Hướng dẫn dựng mới trên Ubuntu 24.04, chạy bằng `root`. Nginx có thể dùng chung với website khác.

| Thông tin | Giá trị |
| --- | --- |
| Source | `/var/www/html/giavangbac` |
| Repository | `git@github.com:NguyenSonArsenal/giavvangbac.git` |
| Laravel / PHP | Laravel 8 / PHP 8.2 |
| Database | MySQL 8, `db_giavangbac` |
| Queue | Redis và Supervisor |
| Domain | `giavangbac.io.vn`, `www.giavangbac.io.vn` |
| Múi giờ Laravel | `Asia/Ho_Chi_Minh` |

## 1. Cài PHP và dịch vụ

Ubuntu 24.04 mặc định không có PHP 8.2 trong kho chuẩn; server hiện tại dùng PPA bên thứ ba `ondrej/php`.

```bash
apt update && apt install -y software-properties-common && add-apt-repository -y ppa:ondrej/php && apt update
apt install -y nginx mysql-server redis-server supervisor git unzip composer \
  php8.2-cli php8.2-fpm php8.2-mysql php8.2-xml php8.2-mbstring \
  php8.2-curl php8.2-zip php8.2-bcmath php8.2-intl && php8.2 -v
systemctl status nginx php8.2-fpm mysql redis-server supervisor --no-pager
```
## 2. Source, .env và Composer

Đảm bảo server có quyền đọc repository bằng SSH; clone vào đường dẫn chưa tồn tại:

```bash
git clone git@github.com:NguyenSonArsenal/giavvangbac.git /var/www/html/giavangbac
cd /var/www/html/giavangbac
```
```bash
php8.2 /usr/bin/composer install --no-dev --prefer-dist --optimize-autoloader --no-interaction
chown -R www-data:www-data storage bootstrap/cache
chmod -R ug+rwX storage bootstrap/cache
chown root:www-data .env
chmod 640 .env
sudo -u www-data php8.2 artisan --version
php8.2 artisan optimize
```
## 3. MySQL và dữ liệu

```bash
mysql
```

```sql
CREATE DATABASE IF NOT EXISTS db_giavangbac CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'user_giavangbac'@'127.0.0.1' IDENTIFIED WITH mysql_native_password BY '[mat-khau]';
GRANT ALL PRIVILEGES ON db_giavangbac.* TO 'user_giavangbac'@'127.0.0.1';
EXIT;
```

Nếu user đã tồn tại, kiểm tra trước khi thay đổi. Để đổi riêng user đã có, trong MySQL dùng `ALTER USER 'user_giavangbac'@'127.0.0.1' IDENTIFIED WITH mysql_native_password BY '[mat-khau]';`. Mật khẩu phải khớp `.env`.

```bash
mysql -h 127.0.0.1 -u user_giavangbac -p db_giavangbac -e 'SELECT DATABASE();'
```

- Nếu mọi thứ thành công thì sẽ connect được qua navicat:    
Tab generate: 
```
Connect name: live site
Host: 127.0.0.1
port: 3306
username: user_web_ban_hang (Ex: test)
password: yourpassword_web_han_hang (Ex: 123456)
```

Tab ssh:
```
host: 45.77.172.101
port: 22
username: root
authen: password
password: password ssh (Ex: %E2akjD5[D,.sX)bsjfsdjfhsd)
```

## 4. Nginx

Tạo `/etc/nginx/conf.d/giavangbac.conf` bằng `nano` với nội dung sau. Chỉ dùng cấu hình HTTP này khi dựng mới; không ghi đè cấu hình HTTPS đã được Certbot tạo.

```nginx
server {
    listen 80;
    server_name giavangbac.io.vn www.giavangbac.io.vn;
    root /var/www/html/giavangbac/public;
    index index.php index.html;
    charset utf-8;

    location / { try_files $uri $uri/ /index.php?$query_string; }
    location ~ \.php$ {
        include fastcgi.conf;
        fastcgi_pass unix:/run/php/php8.2-fpm.sock;
    }
    location ~ /\.(?!well-known).* { deny all; }
}
```

```bash
nginx -t && systemctl reload nginx
curl -I -H 'Host: giavangbac.io.vn' http://127.0.0.1/
```

HTTP 200 xác nhận trang chủ phản hồi, chưa chứng minh toàn bộ chức năng hoạt động. Kiểm tra firewall cho phép TCP 80/443, giữ nguyên cấu hình của site khác.

## 5. HTTPS
Xem cách cấu hình ở các dự án khác

## 6. Cron và Supervisor

Lịch thực tế nằm trong `app/Console/Kernel.php`; cron gọi scheduler mỗi phút. Khi chuyển server, dừng cron và worker dự án trên server cũ, chờ tác vụ kết thúc và chốt đồng bộ dữ liệu trước khi bật ở server mới.

Tạo `nano /etc/cron.d/giavangbac`:

```cron
* * * * * www-data cd /var/www/html/giavangbac && /usr/bin/php8.2 artisan schedule:run >> /dev/null 2>&1
```

```bash
chmod 644 /etc/cron.d/giavangbac
sudo -u www-data php8.2 artisan schedule:list
```

Tạo `nano /etc/supervisor/conf.d/giavangbac-worker.conf`:

```ini
[program:giavangbac-worker]
process_name=%(program_name)s_%(process_num)02d
command=/usr/bin/php8.2 /var/www/html/giavangbac/artisan queue:work redis --sleep=3 --tries=3
directory=/var/www/html/giavangbac
user=www-data
autostart=true
autorestart=true
numprocs=1
redirect_stderr=true
stdout_logfile=/var/www/html/giavangbac/storage/logs/worker.log
```

```bash
supervisorctl reread
supervisorctl update
supervisorctl status
systemctl status cron --no-pager
grep 'giavangbac.*schedule:run' /var/log/syslog | tail -5
tail -n 50 /var/www/html/giavangbac/storage/logs/worker.log
```

`RUNNING` và log cron xác nhận worker/scheduler được khởi chạy, không đảm bảo từng job thành công: kiểm tra thêm log Laravel, dữ liệu giá cập nhật và một job thực tế. Worker server cũ có `autostart=true` có thể chạy lại khi reboot; cần vô hiệu hóa cấu hình cũ khi hoàn tất chuyển đổi.

## 7. Câu lệnh hay dùng
- `sudo -u www-data php8.2 artisan config:clear`
- `sudo -u www-data php8.2 artisan config:cache`
