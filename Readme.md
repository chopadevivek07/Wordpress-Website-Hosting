# 📘 WordPress on EC2 using LEMP Stack

## 🔹 Overview  
This project explains how to host a **WordPress website** on an **AWS EC2 instance** using the **LEMP Stack (Linux, Nginx, MySQL/MariaDB, PHP)**.  

---

## ⚙️ Prerequisites  
- AWS EC2 Instance (Amazon Linux 2023)  
- Security Group must allow **HTTP (80)**, **HTTPS (443)**, and **SSH (22)**    

---

## 🖼️ Architecture Diagram  

![](/Images/Gemini_Generated_Image_ecm320ecm320ecm3.png)

## ✅ Summary: This diagram shows the flow of requests from the user to the WordPress application via the LEMP stack.

## 🛠 Step 1: Update Server

# Amazon Linux
sudo yum update -y

# Ubuntu
sudo apt update && sudo apt upgrade -y

## ✅ Summary: Ensures all system packages are up to date before installation.

## 🛠 Step 2: Install Nginx 

# Amazon Linux
sudo yum install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx

# Ubuntu
sudo apt install nginx -y
sudo systemctl enable nginx
sudo systemctl start nginx
![](/Images/Screenshot%20(283).png)


## 🛠 Step 3: Install MySQL (MariaDB)

# Amazon Linux
sudo yum install mariadb105-server -y
sudo systemctl start mariadb
sudo systemctl enable mariadb

# Ubuntu
sudo apt install mariadb-server -y
sudo systemctl start mariadb
sudo systemctl enable mariadb

## 🛠 Step 4: Create WordPress Database

sudo mysql -u root -p

CREATE DATABASE wordpress;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'password123';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;

![](/Images/Screenshot%20(286).png)

## 🛠 Step 5: Install PHP

# Amazon Linux
sudo yum install -y php php-mysqlnd php-fpm 

# Ubuntu
sudo apt install -y php-fpm php-mysql 

## ✅ Summary: 
- Installed and started the Nginx web server to serve WordPress.
- Installed MariaDB/MySQL and secured the database installation.
- Created a dedicated database and user for WordPress.
- Installed PHP and required extensions to run WordPress.

## 🛠 Step 6: Download WordPress

- sudo wget https://wordpress.org/latest.zip
- sudo unzip latest.zip
- sudo chmod -R 777 /usr/share/nginx/html

![](/Images/Screenshot%20(276).png)

## 🛠 Step 7: Configure Nginx

- sudo nano /etc/nginx/conf.d/wordpress.conf

server {
    listen 80;
    server_name your-domain.com;

    root /usr/share/nginx/html/wordpress;
    index index.php index.html;

    location / {
        try_files $uri $uri/ /index.php?$args;
    }

    location ~ \.php$ {
        include fastcgi_params;
        fastcgi_pass unix:/var/run/php-fpm/www.sock;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
}


# ✅ Summary: Configured Nginx to serve WordPress with PHP support.

## 🛠 Step 8: Configure WordPress

- Update DB settings:

- define( 'DB_NAME', 'wordpress' );
- define( 'DB_USER', 'wpuser' );
- define( 'DB_PASSWORD', 'password123' );
- define( 'DB_HOST', 'localhost' );

![](/Images/Screenshot%20(289).png)

![](/Images/Screenshot%20(289).png)

## 🛠 Step 9: Access WORDPRESS Website

![](/Images/Screenshot%20(293).png)

![](/Images/Screenshot%20(295).png)

## 🛠 Create Pages In Wordpress Means Create Posts

![](/Images/Screenshot%20(299).png)

## 🛠 Publish Our Post

![](/Images/Screenshot%20(298).png)

## 🛠 For Adding New Theams We Need To Create User

- sudo yum install vsftpd
- sudo useradd viki
- sudo passwd viki123


![](/Images/Screenshot%20(301).png)
![](/Images/Screenshot%20(302).png)

## Fill FTP User Deatils And Download Theame

![](/Images/Screenshot%20(304).png)


# 🎯 Conclusion
- We successfully hosted a WordPress website on an AWS EC2 instance using the LEMP stack.
 
