#  Registration Form Web App – AWS EC2 (LEMP Stack)
A simple dynamic registration form web application deployed on an AWS EC2 instance using the **LEMP stack (Linux, Nginx, MariaDB, PHP)**.  

This project demonstrates full deployment from server setup to database integration and live hosting.

---
##  Tech Stack 
- Cloud: AWS EC2  
- OS: Amazon Linux  
- Web Server: Nginx   
- Frontend: HTML 
- Backend: PHP 
- Database: MariaDB (mariadb105)  
- Package Manager: YUM  
---
##  Architecture Diagram
![](./images/Architecture.png)
**Description:**  
This diagram illustrates the request flow from the user to the EC2 instance, where Nginx handles requests, PHP-FPM processes backend logic, and MariaDB stores the data.

---
##  Deployment Steps
### 1. Launch EC2 Instance
- Created Amazon Linux EC2 instance  
- Configured security group (HTTP allowed)  
- Connected using SSH 
![](./images/Connect.png)

---
### 2. Setup LEMP Stack using Script
Instead of installing manually, I created a shell script **`lemp.sh`** to automate the setup.
![](./images/Lemp.sh.png)
**Run:**
````bash
bash lemp.sh
````
### 3. Install PHP-MySQL Connector
````bash
sudo yum install php8.5-mysqlnd.x86_64 -y
````
### 4. Setup Project Files
- `signup.html` → Frontend form
- `style.css` → Styling
- `submit.php` → Backend logic
### 5. Configure Database
```sql

CREATE DATABASE Fct;

USE Fct;

CREATE TABLE users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(20),
    email VARCHAR(100),
    website VARCHAR(255),
    gender VARCHAR(6),
    comment VARCHAR(100)
);
```
### 6. Run the Application
Open in browser
```
http://<your-ec2-public-ip>/signup.html
```
## Registration Form
![](./images/sign.png)
----
## Form Submission Result
![](./images/Submit.png)
----
## Stored Data in Database
![](./images/data.png)
----
### 7.Application Flow
- User opens signup page
- Enters details and submits form
- Data is sent to PHP backend
- PHP processes request via PHP-FPM
- Data is stored in MariaDB
- Response is displayed on browser
----
### Challenges Faced
- Configuring Nginx with PHP-FPM
- Fixing socket path issues (/run/php-fpm/www.sock)
- Debugging Nginx errors
- Handling SQL formatting issues
----
### Short Summary

This project demonstrates my hands-on experience in deploying a full-stack web application on AWS EC2, automating server setup using shell scripting, and integrating backend with a database using the LEMP stack.

----
