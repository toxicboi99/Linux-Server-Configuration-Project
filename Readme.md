# **Project 3: Linux Server Configuration (LAMP Stack Core)**

## **💻 Project Overview**

This project focuses on transforming a standard Linux Virtual Machine (VM) into a multi-purpose server capable of hosting web content, managing structured data, and facilitating secure file transfers. This is a foundational exercise in system administration, covering the essential components of a modern web server environment.

### **Core Components Configured:**

| Component | Service | Port | Function |
| :---- | :---- | :---- | :---- |
| **Web Server** | Apache2 | 80/tcp | Serves HTML content over HTTP. |
| **Database** | MySQL Server | 3306/tcp | Stores and manages structured application data. |
| **File Transfer** | VSFTPD | 21/tcp | Enables secure file upload/download for local users. |
| **Security** | UFW (Firewall) | N/A | Controls network access and secures the system. |

## **🚀 Goals & Objectives**

The primary goal was to achieve a fully integrated and secured server environment by mastering key Linux command-line utilities and service management principles.

### **Key Objectives Achieved:**

1. **Service Integration:** Successfully installed and configured Apache2, MySQL, and VSFTPD to run simultaneously.  
2. **Network Access Control:** Implemented the **UFW** firewall to allow access only on necessary ports (22, 80, 21, 3306), demonstrating security best practices.  
3. **Database Hardening:** Secured the MySQL installation and created dedicated non-root users and databases.  
4. **Secure File Transfer:** Configured **VSFTPD** to enforce secure local user logins and prevent anonymous access.

## **🛠️ Technologies & Tools**

* **Operating System:** Ubuntu Server 22.04 LTS (running inside VirtualBox/VMware).  
* **Web Server:** Apache2  
* **Database:** MySQL Server  
* **FTP:** VSFTPD (Very Secure FTP Daemon)  
* **Firewall:** UFW (Uncomplicated Firewall)  
* **Utilities:** systemctl, apt, nano, ip a, curl.

## **⚙️ Installation & Configuration Steps**

The following steps detail the command-line execution required to deploy the server stack. All commands are executed with superuser privileges (sudo).

### **Step 1: System and Firewall Setup**

1. **Update System & Install UFW:**  
   sudo apt update && sudo apt upgrade \-y  
   sudo apt install ufw \-y

2. **Enable Firewall and Core Rules:**  
   \# Enable firewall  
   sudo ufw enable  
   \# Allow essential services  
   sudo ufw allow ssh  
   sudo ufw allow http  
   sudo ufw allow 3306/tcp  \# MySQL  
   sudo ufw allow ftp      \# VSFTPD  
   \# Verify status  
   sudo ufw status

### **Step 2: Apache Web Server Setup**

1. **Install Apache2:**  
   sudo apt install apache2 \-y  
   sudo systemctl enable apache2

2. **Verify:** Access the server's IP address (http://\[Server IP\]) in a browser, or run curl http://127.0.0.1 locally.

### **Step 3: MySQL Database Setup**

1. **Install & Secure MySQL:**  
   sudo apt install mysql-server \-y  
   \# Run the security script for password setting and hardening  
   sudo mysql\_secure\_installation

2. **Create Database and User:**  
   \# Log in to MySQL  
   sudo mysql \-u root \-p

   \# Execute SQL commands inside the prompt:  
   CREATE DATABASE project\_db;  
   CREATE USER 'project\_user'@'localhost' IDENTIFIED BY 'secure\_password';  
   GRANT ALL PRIVILEGES ON project\_db.\* TO 'project\_user'@'localhost';  
   FLUSH PRIVILEGES;  
   EXIT;

### **Step 4: VSFTPD (FTP) Configuration**

1. **Install & Configure:**  
   sudo apt install vsftpd \-y

   \# Open config file to edit (ensure anonymous\_enable=NO, local\_enable=YES, chroot\_local\_user=YES)  
   sudo nano /etc/vsftpd.conf

   \# Restart the service to apply changes  
   sudo systemctl restart vsftpd

2. **Create FTP User and Set Permissions (Secure Chroot):**  
   \# Create a local system user  
   sudo adduser ftp\_user

   \# Remove write permission from the home directory (Crucial for secure chroot)  
   sudo chmod a-w /home/ftp\_user

   \# Create a writable directory inside the home folder  
   mkdir /home/ftp\_user/ftp\_files

   \# Set the user as the owner of the writable directory  
   sudo chown \-R ftp\_user:ftp\_user /home/ftp\_user/ftp\_files

## **💡 Learning Outcomes**

* Proficiency in Linux service management (systemctl).  
* Understanding of network ports and firewall filtering with **UFW**.  
* Practical experience in securing a database (MySQL).  
* Knowledge of configuring secure file transfer mechanisms (VSFTPD).

## **📈 Future Scope**

* Implement **SSL/TLS (HTTPS)** using Let's Encrypt for Apache.  
* Configure **DNS (BIND9)** to map an IP address to a human-readable domain name.  
* Integrate a dynamic backend language (e.g., PHP, Python) to form a complete **LAMP** stack.