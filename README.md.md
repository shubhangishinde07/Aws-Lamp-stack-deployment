# 🚀 Deploying LAMP Stack on Ubuntu AMI (EC2)

This guide explains how to **launch an EC2 instance** and set up a **LAMP stack** (Linux, Apache, MySQL, PHP) on an **Ubuntu AMI**.

---

## 📌 Part 1: Launch an EC2 Instance

### Step 1: Login to AWS Console
1. Go to [AWS Management Console](https://aws.amazon.com/console/).
2. Navigate to **EC2** service.

### Step 2: Launch an Instance
1. Click **Launch Instance**.
2. Enter a **Name** (e.g., `MyUbuntuServer`).
3. Choose an **Amazon Machine Image (AMI)** → Select **Ubuntu Server (Free Tier eligible)**.
4. Choose an **Instance Type** → `t2.micro` (Free Tier).
5. Create/Select a **Key Pair** → download `.pem` file.
6. Configure **Security Group** → allow:
   - SSH (22)
   - HTTP (80)
   - HTTPS (443) (optional)
7. Leave storage as default (8 GiB).
8. Click **Launch Instance** ✅

### Step 3: Connect to Instance
Download your `.pem` key and connect:
```bash
chmod 400 my-key.pem
ssh -i "my-key.pem" ubuntu@<Public-IP>
```

---

## 📌 Part 2: Setup LAMP Stack

### Step 1: Update System
```bash
sudo apt update -y && sudo apt upgrade -y
```

### Step 2: Install Apache, MySQL, and PHP
```bash
sudo apt install apache2 mysql-server php -y
```

### Step 3: Install PHP-FPM (Optional)
```bash
sudo apt install php8.3-fpm -y
```

### Step 4: Create Web Page
Go to web root:
```bash
cd /var/www/html
```
Remove default index file:
```bash
sudo rm -rf index.html
```
Create `index.html`:
```bash
sudo vim index.html
```
Add:
```html
<h1>Welcome to my LAMP stack using Ubuntu AMI !!</h1>
```

### Step 5: Create PHP File
```bash
sudo vim index.php
```
Add:
```php
<?php
phpinfo();
?>
```

### Step 6: Restart Services
```bash
sudo systemctl restart apache2 mysql php8.3-fpm
```

### Step 7: Verify Setup
- Visit `http://<Public-IP>/index.html` → Shows welcome page.  
- Visit `http://<Public-IP>/index.php` → Shows PHP info.

Check services:
```bash
systemctl status apache2
systemctl status mysql
php -v
```

---

## ✅ Conclusion
You have successfully launched an **EC2 instance** and deployed a **LAMP stack on Ubuntu AMI**.  
This environment can host applications like:
- WordPress
- Laravel
- Custom PHP Projects
