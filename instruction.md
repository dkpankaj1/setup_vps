```text
Ubuntu Server
      │
      ▼
Nginx
      │
      ▼
PHP-FPM
      │
      ▼
Laravel API
      │
 ┌────┴─────┐
 ▼          ▼
MySQL     Redis (Optional)
      │
      ▼
Supervisor (Queue Worker)
```

---

# Step 1: Update Ubuntu

```bash
sudo apt update
sudo apt upgrade -y
```

---

# Step 2: Install Nginx

```bash
sudo apt install nginx -y
```

Start it:

```bash
sudo systemctl enable nginx
sudo systemctl start nginx
```

Check status:

```bash
sudo systemctl status nginx
```

Visit your server IP:

```
http://YOUR_SERVER_IP
```

Check IP address :

```bash
ip addr
```

You should see the Nginx welcome page.

---

# Step 3: Install PHP

For Ubuntu 24.04 (adjust the version if needed):

```bash
sudo apt install -y \
php \
php-cli \
php-fpm \
php-mysql \
php-xml \
php-mbstring \
php-curl \
php-bcmath \
php-gd \
php-zip \
php-intl
```

Verify:

```bash
php -v
```

---

# Step 4: Install Composer

```bash
sudo apt install composer -y
```

Verify:

```bash
composer -V
```

---

# Step 5: Install Git

```bash
sudo apt install git -y
```

---

# Step 6: Install MySQL

```bash
sudo apt install mysql-server -y
```

Secure it:

```bash
sudo mysql_secure_installation
```

---

Create a database:

```bash
sudo mysql
```

```sql
CREATE DATABASE laravel_api;

CREATE USER 'laravel'@'localhost'
IDENTIFIED BY 'StrongPassword';

GRANT ALL PRIVILEGES
ON laravel_api.*
TO 'laravel'@'localhost';

FLUSH PRIVILEGES;
EXIT;
```

---

# Step 7: Install Redis (Optional)

```bash
sudo apt install redis-server -y
```

Enable it:

```bash
sudo systemctl enable redis-server
```

---

# Step 8: Install Supervisor

```bash
sudo apt install supervisor -y
```

Used for:

- Laravel queues
- Horizon
- Long-running processes

---

# Step 9: Create Project Directory

```bash
sudo mkdir -p /var/www
cd /var/www
```

---

# Step 10: Clone Your Project

HTTPS:

```bash
git clone https://github.com/username/project.git
```

or SSH:

```bash
git clone git@github.com:username/project.git
```

Example:

```text
/var/www/project
```

---

# Step 11: Install Laravel Dependencies

```bash
sudo mkdir -p /var/www/project
sudo chown -R $USER:$USER /var/www/project
```

```bash
cd /var/www/project

composer install --no-dev --optimize-autoloader
```

---

# Step 12: Configure Environment

```bash
cp .env.example .env
```

Generate key:

```bash
php artisan key:generate
```

Edit:

```bash
nano .env
```

Example:

```dotenv
APP_ENV=production
APP_DEBUG=false
APP_URL=https://api.example.com

DB_CONNECTION=mysql
DB_DATABASE=laravel_api
DB_USERNAME=laravel
DB_PASSWORD=StrongPassword
```

---

# Step 13: Set Permissions

```bash
sudo chown -R www-data:www-data /var/www/project

sudo chmod -R 775 storage

sudo chmod -R 775 bootstrap/cache
```

---

# Step 14: Run Migrations

```bash
php artisan migrate --force
```

Optional:

```bash
php artisan db:seed --force
```

---

# Step 15: Optimize Laravel

```bash
php artisan optimize
```

This caches configuration, routes, events, and compiled services.

---

# Step 16: Configure Nginx

Create a site:

```bash
sudo nano /etc/nginx/sites-available/laravel-api
```

Paste:

```nginx
server {
    listen 80;

    server_name api.example.com;

    root /var/www/project/public;
    index index.php;

    location / {
        try_files $uri $uri/ /index.php?$query_string;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.3-fpm.sock;
    }

    location ~ /\. {
        deny all;
    }
}
```

Enable it:

```bash
sudo ln -s /etc/nginx/sites-available/laravel-api \
/etc/nginx/sites-enabled/
```

Remove the default site if desired:

```bash
sudo rm /etc/nginx/sites-enabled/default
```

Test:

```bash
sudo nginx -t
```

Reload:

```bash
sudo systemctl reload nginx
```

---

# Step 17: Configure Queue Worker (Optional)

Create:

```bash
sudo nano /etc/supervisor/conf.d/laravel-worker.conf
```

```ini
[program:laravel-worker]

process_name=%(program_name)s_%(process_num)02d

command=php /var/www/project/artisan queue:work --sleep=3 --tries=3

directory=/var/www/project

user=www-data

autostart=true

autorestart=true

numprocs=2

redirect_stderr=true

stdout_logfile=/var/www/project/storage/logs/worker.log
```

Reload Supervisor:

```bash
sudo supervisorctl reread

sudo supervisorctl update

sudo supervisorctl start laravel-worker:*
```

---

# Step 18: Configure Scheduler

Open the crontab:

```bash
crontab -e
```

Add:

```cron
* * * * * cd /var/www/project && php artisan schedule:run >> /dev/null 2>&1
```

---

# Step 19: Configure Firewall

```bash
sudo ufw allow OpenSSH

sudo ufw allow 'Nginx Full'

sudo ufw enable
```

---

# Step 20: Enable HTTPS

Install Certbot:

```bash
sudo apt install certbot python3-certbot-nginx -y
```

Generate a certificate:

```bash
sudo certbot --nginx
```

---

# Step 21: Deploy Updates

Whenever you push new code:

```bash
cd /var/www/project

git pull

composer install --no-dev --optimize-autoloader

php artisan migrate --force

php artisan optimize

php artisan queue:restart
```

---

# Useful Service Commands

Check service status:

```bash
sudo systemctl status nginx
sudo systemctl status php8.3-fpm
sudo systemctl status mysql
sudo systemctl status redis-server
sudo systemctl status supervisor
```

Restart services:

```bash
sudo systemctl restart nginx
sudo systemctl restart php8.3-fpm
sudo systemctl restart mysql
sudo systemctl restart redis-server
sudo systemctl restart supervisor
```
