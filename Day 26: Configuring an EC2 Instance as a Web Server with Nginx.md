# Day 26: Configuring an EC2 Instance as a Web Server with Nginx

## Challenge
The Nautilus DevOps Team is working on setting up a new web server for a critical application. The team lead has requested you to create an EC2 instance that will serve as a web server using Nginx. This instance will be part of the initial infrastructure setup for the Nautilus project. Ensuring that the server is correctly configured and accessible from the internet is crucial for the upcoming deployment phase.

As a member of the Nautilus DevOps Team, your task is to create an EC2 instance with the following specifications:
- Instance Name: The EC2 instance must be named `devops-ec2`.
- AMI: Use any available **Ubuntu** AMI to create this instance.
- User Data Script: Configure the instance to run a user data script during its launch. This script should:
  - Install the Nginx package.
  - Start the Nginx service.
- Security Group: Ensure that the instance allows HTTP traffic on port 80 from the internet.

## Overview
Pada challenge ini, kita menyiapkan instance EC2 berbasis Ubuntu yang berfungsi sebagai **Web Server** menggunakan **Nginx**. Konfigurasi server dilakukan secara otomatis saat proses **boot** pertama kali dengan memanfaatkan **EC2 User Data**, serta membuka akses traffic HTTP (port 80) melalui security group agar layanan dapat diakses melalui internet.

EC2 User Data adalah fitur pada Amazon EC2 yang dapat memasukkan script atau perintah konfigurasi otomatis yang akan dijalankan oleh server pada saat pertama kali instance dinyalakan (boot awal).

## Langkah pengerjaan
### Langkah 1
Launch EC2 instance
```
Name: devops-ec2
AMI: Ubuntu Server
Instance type: t3.micro (atau yang lain)
```
<img width="1226" height="677" alt="Screenshot 2026-12-10 153910" src="https://github.com/user-attachments/assets/0a0e554f-e9a2-41ce-81bb-05989caa907e" />

### Langkah 2
Konfigurasi inbound security group untuk allow traffic HTTP
```
Type: HTTP
Protocol: TCP
Port range: 80
Source: 0.0.0.0/0 (Anywhere IPv4)
```
<img width="1215" height="728" alt="Screenshot 2026-12-15 101729" src="https://github.com/user-attachments/assets/e4e9aece-1525-4e42-9b6c-0969bb4ad1bb" />

### Langkah 3
Buka bagian **Advanced Details**, pada kolom `User Data` masukkan script
```
#!/bin/bash
apt-get update -y
apt-get install nginx
systemctl start nginx
systemctl enable nginx
```
<img width="965" height="522" alt="Screenshot 2026-12-15 102703" src="https://github.com/user-attachments/assets/1f648e36-850c-49c2-9858-6c7a56e23c00" />

Review dan launch instance. Pastikan instance berada pada status `Running`, kemudian copy `Public IPv4`. Buka `http://Public-IPv4` melalui browser. Pastikan halaman welcome Nginx tampil.
