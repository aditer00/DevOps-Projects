# Deploy WordPress on Linux using LEMP Stack

![Deploy WordPress using LEMP Stack](https://imgur.com/xj85Ugm.png)

## Project Overview

### Introduction
This project guides you through deploying WordPress using the LEMP stack on Linux. It helps sharpen your Linux fundamentals like terminal usage, package management, and server configuration. Perfect for beginners learning hands-on, and a solid starting point before diving into DevOps or cloud platforms.

### What You Will Learn
- Linux terminal basics and essential commands
- Install and configure LEMP stack (Linux, NGINX, MySQL, PHP)
- Creating a database for WordPress
- Downloading and setting up WordPress files on the server
- Configuring file permissions and directories for WordPress
- Completing the WordPress installation through the browser
- Understanding manual deployment workflow as a foundation for automation or cloud hosting

### Infrastructure Components
In this project, we will build a basic infrastructure to support a WordPress installation using the following components:

1. **Operating System: Ubuntu 24.04 LTS**
    - A stable, secure, and widely used Linux distribution for web server deployments.
    - The LTS (Long-Term Support) version ensures long-term security updates and stability.

2. **Web Server: NGINX**
    - A lightweight, high-performance web server designed for scalability and speed.
    - Efficient at handling static content and managing high numbers of concurrent connections.
    - Works seamlessly with PHP via PHP-FPM, and is fully compatible with WordPress.

3. **Database Server: MariaDB**
    - A relational database management system (RDBMS) used by WordPress to store site content, user data, settings, and more.
    - MariaDB is a drop-in replacement for MySQL, offering better performance in some cases while maintaining full compatibility.

4. **PHP 8.x**
    - A server-side scripting language that powers WordPress.
    - We will install PHP along with required extensions/modules such as:
      * `php-mysql`
      * `php-xml`
      * `php-curl`
      * `php-gd`
      * `php-mbstring`
      * And others needed for full WordPress functionality

5. **WordPress (Latest Version)**
    - The world’s most popular open-source Content Management System (CMS).
    - It will be downloaded from the official [WordPress.org](https://wordpress.org/) site and deployed on the LEMP stack.

6. **Optional: UFW Firewall**
    - A simple firewall tool to help secure your server by only allowing essential traffic (e.g., HTTP, HTTPS, SSH).
    - UFW (Uncomplicated Firewall) is user-friendly and ideal for basic server security setup.

7. **Optional: SSL/TLS Certificate**
    - Used to encrypt communication between the server and end-users for secure access.
    - Can be easily set up using Certbot after completing the WordPress deployment.

## Pre-Requisites
- A VPS or server running Ubuntu 24.04 LTS.
- Root access or a user with sudo privileges.
- Basic understanding of Linux terminal/CLI.
- Optional: Domain (e.g., yourdomain.com) with A record to your server.

## Web Server Setup

### 1. Install NGINX Web Server
```bash
# Install the NGINX package
sudo apt update && \
sudo apt install nginx

# Verify that NGINX is running
sudo systemctl status nginx

# You should see the status `active (running)`. If it’s not running, start the service
sudo systemctl start nginx

# Enable NGINX to start automatically on boot
sudo systemctl enable nginx
```

### 2. Setting Up a Virtual Host
```bash
# Edit a virtual host configuration file
sudo nano /etc/nginx/sites-available/default

# Remove all and Paste the following configuration
server {
    listen 80;
    server_name example.com www.example.com;

    root /var/www/html;
    index index.php index.html index.htm;

    location / {
        try_files $uri $uri/ /index.php$is_args$args;
    }

    location ~ /\.ht {
        deny all;
    }
}

# Create dummy html file
sudo nano /var/www/html/index.html

# Paste the dummy content
<!DOCTYPE html>
<html>
   <head>
      <title>Hello from NGINX</title>
   </head>
   <body>
      <h1>Test Virtual Host</h1>
      <p>Using NGINX as Web Server</p>
   </body>
</html>
```

### 3. Check Your Web Content
```bash
# Access your server via IP address in a browser
http://<your_ip>/
```

![NGINX Virtual Host](https://imgur.com/EtIssJ0.png)

## Application Runtime Setup

### 1. Install PHP-FPM and Extensions
```bash
# Install PHP-FPM and extentions needed by WordPress
sudo apt install php-fpm php-cli php-common php-mysql php-curl php-xml php-mbstring php-zip php-gd php-intl php-imagick

# Check the PHP version
php -v
```

### 2. Integrating PHP-FPM with NGINX
```bash
# Edit configuration file
sudo nano /etc/nginx/sites-available/default

# Adjust the file to look like below
server {
    listen 80;
    server_name example.com www.example.com;

    root /var/www/html;
    index index.php index.html index.htm;

    location / {
        try_files $uri $uri/ /index.php$is_args$args;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }
}

# Reload NGINX to apply changes
sudo systemctl reload nginx
```

### 3. Check using `phpinfo`
```bash
# Create an info.php file
echo "<?php phpinfo(); ?>" | sudo tee /var/www/html/info.php

# Open in a browser
http://<your_ip>/info.php
```
![PHP Info](https://imgur.com/MN6hbgK.png)

## Database Setup

### 1. Install MariaDB Server
```bash
# Install MariaDB server package
sudo apt install mariadb-server

# Verify that MariaDB is running
sudo systemctl status mariadb

# You should see the status `active (running)`. If it’s not running, start the service
sudo systemctl start mariadb

# Enable MariaDB to start automatically on boot
sudo systemctl enable mariadb
```

### 2. Post Install MariaDB
```bash
# Secure the MariaDB installation
sudo mysql_secure_installation

# Answer with your choice
Enter current password for root (enter for none):           # Just hit ENTER, because password is empty
Switch to unix_socket authentication [Y/n]                  # You can safely answer 'n'
Change the root password? [Y/n]                             # 'Y' is recommended
Remove anonymous users? [Y/n]                               # 'Y'
Disallow root login remotely? [Y/n]                         # 'Y'
Remove test database and access to it? [Y/n]                # 'Y'
Reload privilege tables now? [Y/n]                          # 'Y'

# Login using root
mysql -u root -p

# Check the MariaDB version
select @@version;

# Exit using quit
quit;
```

## Application Setup

### 1. Download WordPress Latest Version
```bash
# Use cURL
curl -LO https://wordpress.org/latest.tar.gz
# or wget
wget https://wordpress.org/latest.tar.gz
```

### 2. Set Up WordPress in the Web Root Directory
```bash
# Extract the downloaded file
tar -xzvf latest.tar.gz

# Delete all files in the root web directory
sudo rm -rf /var/www/html/*

# Move WordPress files to the web root directory 
sudo mv wordpress/* /var/www/html/

# Change owner for WordPress
sudo chown www-data:www-data -R /var/www/html/
```

### 3. Prepare a WordPress Database
```bash
# Login to MariaDB
mysql -u root -p

# Create the WordPress Database
CREATE DATABASE wordpress;

# Create a User for WordPress Database
CREATE USER 'wp_user'@'localhost' IDENTIFIED BY 'wp_password';

# Grant Permissions to the User
GRANT ALL PRIVILEGES ON wordpress.* TO 'wp_user'@'localhost';

# Flush Privileges
FLUSH PRIVILEGES;

# Exit MariaDB
quit;
```

### 4. WordPress Setup
```bash
# Access your server IP address
http://<your_ip>/
```

![Configuration Setup - Step 1](https://imgur.com/ErY3XTo.png "Choose language")

![Configuration Setup - Step 2](https://imgur.com/TgWcvSy.png "Make sure the database has been created")

![Configuration Setup - Step 3](https://imgur.com/mark3Lb.png "Enter your database details")

![Configuration Setup - Step 4](https://imgur.com/cwjQpBL.png "Run the installation")

![Configuration Setup - Step 5](https://imgur.com/Z9uDa8s.png "Fill the website details")

## Optional: UFW Firewall
### 1. Install UFW Package
```bash
# Install UFW if not installed
sudo apt install ufw

# Check UFW status
sudo ufw status

# If it is inactive, activate it first
sudo ufw enable
```

### 2. Adding Rules for Services
```bash
# By default, UFW blocks all incoming connections
# Make sure to allow SSH connections for remote access
sudo ufw allow ssh

# If your SSH port is different from the default (22), change it to your port number
sudo ufw allow 2222/tcp

# Allow http and https access
sudo ufw allow http
sudo ufw allow https
```

### 3. List All Active Rules
```bash
# With numbered form
sudo ufw status numbered

# or normal status
sudo ufw status
```

### 4. Remove Configuration Mistake
```bash
# Deleting rules by port number
sudo ufw delete allow 2222/tcp

# Deleting rules by application name
sudo ufw delete allow http
sudo ufw delete allow https

# Deleting rules by rule number
sudo ufw status numbered
sudo ufw delete 2

# Reset UFW to default
sudo ufw reset
```

## Optional: SSL/TLS with Let's Encrypt

Make sure your domain is pointed to your server's IP address in the DNS settings

![Cloudflare DNS](https://imgur.com/ACcamMf.png)

### 1. Installing Certbot
```bash
# Install certbot package
sudo apt install certbot python3-certbot-nginx

# Obtaining the SSL Certificate
sudo certbot --nginx -d example.com

# Simulating automatic renewal
sudo certbot renew --dry-run
```

### 2. Configuring NGINX for SSL/TLS
```bash
# Open NGINX configuration file
sudo nano /etc/nginx/sites-available/default

# Adjust configuration file
server {
    listen 80;
    server_name example.com www.example.com;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name example.com www.example.com;

    ssl_certificate /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    root /var/www/html;
    index index.php index.html index.htm;

    location / {
        try_files $uri $uri/ /index.php$is_args$args;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php-fpm.sock;
    }

    location ~ /\.ht {
        deny all;
    }
}

```

### 3. Testing the Configuration
```bash
# Check for syntax errors
sudo nginx -t

# Reload to apply changes
sudo systemctl reload nginx
```

### 4. Verifying SSL/TLS
```bash
# Check using cURL
curl -Iv https://example.com

# Visit your site using the HTTPS protocol
# Look for the padlock icon indicating that your connection is secure
https://example.com
```

![Padlock Icon](https://imgur.com/TpMDTk3.png)

## 🛠️ Author & Community

This project is maintained by **[Aditya Ramadhan](https://github.com/aditer00)**. Your feedback and contributions are welcome!

📧 **Connect with me:**
- **GitHub**: [@aditer00](https://github.com/aditer00)
- **Blog**: [Kodatera](https://www.kodatera.com)
- **Community**: [Telegram](https://t.me/+MuqOK1LEJKg5MGU1)
- **LinkedIn**: [Aditya Ramadhan](https://www.linkedin.com/in/aditer00)

## ⭐ Support the Project

If you found this project helpful, please consider:
- **Starring** ⭐ the repository
- **Sharing** it with your network
- **Contributing** to its improvement

> [!Important]
> This documentation is continuously being improved. For the latest information, make sure to visit the repository regularly.
