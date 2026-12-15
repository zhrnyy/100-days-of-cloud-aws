# Day 24: Setting Up an Application Load Balancer for an EC2 Instance
## Challenge
The Nautilus DevOps team is currently working on setting up a simple application on the AWS cloud. They aim to establish an Application Load Balancer (ALB) in front of an EC2 instance where an Nginx server is currently running. While the Nginx server currently serves a sample page, the team plans to deploy the actual application later.

1) Set up an Application Load Balancer named `devops-alb`.
2) Create a target group named `devops-tg`.
3) Create a security group named `devops-sg` to open port **80** for the public.
4) Attach this security group to the ALB.
5) The ALB should route traffic on port **80** to port **80** of the `devops-ec2` instance.
6) Make appropriate changes in the default security group attached to the EC2 instance if necessary.

## Overview
Pada challenge ini, kita membuat **Application Load Balancer (ALB)** bernama devops-alb sebagai gerbang lalu lintas di depan instance EC2 `devops-ec2` yang menjalankan server web Nginx. Fokus utamanya adalah menghubungkan akses publik **HTTP (port 80)** ke target group `devops-tg` sekaligus mengatur security group (devops-sg dan default security group milik EC2) agar alur komunikasi jaringan berjalan aman dan tepat sasaran.

### Apa itu Application Load Balancer (ALB)?
Application Load Balancer (ALB) merupakan layanan load balancing pada AWS yang beroperasi di application layer (layer 7) untuk mendistribusikan trafik HTTP/HTTPS dari klien ke satu atau beberapa target, seperti EC2 instance, container, atau IP address.
Fungsi utama ALB:
- Traffic distribution: menerima permintaan dari klien melalui DNS endpoint ALB dan meneruskannya ke target group berdasarkan listener dan routing rules.
- Health check: memantau kondisi target secara berkala untuk memastikan trafik hanya diteruskan ke target yang dianggap sehat.
- Path-based dan Host-based routing: mengarahkan permintaan ke target group berbeda berdasarkan URL path atau hostname.
- Scalability dan availability: membantu mendistribusikan trafik ke beberapa backend sehingga aplikasi lebih mudah dikembangkan dan memiliki ketersediaan yang lebih baik.

## Langkah pengerjaan
### Langkah 1
Buat security group bernama `devops-sg` di VPC yang sama dengan `devops-ec2` (Default-VPC)
Tambahkan inbound rule:
  ```
  Type: HTTP
  Port: 80
  Source: 0.0.0.0/0
  ```
Biarkan outbound rule tetap default

<img width="1890" height="631" alt="Screenshot 2026-12-06 170235" src="https://github.com/user-attachments/assets/8e01c7ea-eaa0-4a0f-8b24-49c0cba46b5e" />

### Langkah 2
Pada halaman EC2, di panel sebelah kiri klik `Target Groups` dan klik tombol `Create target group`. 

<img width="1915" height="846" alt="Screenshot 2026-12-06 165307" src="https://github.com/user-attachments/assets/5a79a1d3-abcb-42d4-8c66-3575e0546d7b" /><br>

> [!NOTE]
> Di AWS, khususnya di Elastic Load Balancing, Target group adalah kelompok tujuan (targets) tempat load balancer meneruskan trafik masuk sesuai aturan listener atau routing rules.

Pada **Step 1-Create target group**, konfigurasikan:

```
Target type: Instances
Target group name: devops-tg
Protocol: HTTP
Port: 80
IP address type: IPv4
VPC: default
```

<img width="1872" height="752" alt="Screenshot 2026-12-06 165721" src="https://github.com/user-attachments/assets/f2ef3f74-97a0-4eb1-95b4-899c34f6439e" />
<img width="1861" height="747" alt="Screenshot 2026-12-06 165738" src="https://github.com/user-attachments/assets/fef00d9e-fe1d-498b-b530-454da5b7738a" />

<br>

Kemudian di **Step 2 - Register targets**, ceklis `devops-ec2` `port: 80` dan klik `Include as pending below`

<img width="1901" height="742" alt="Screenshot 2026-12-06 165804" src="https://github.com/user-attachments/assets/a3514c44-d1d2-404b-a6cf-9725a4daf03c" />
<img width="1505" height="431" alt="Screenshot 2026-12-06 165933" src="https://github.com/user-attachments/assets/3877a217-ee92-4149-9eff-946dc17b6aec" />

### Langkah 3
Pada halaman EC2, buka Load Balancers dari panel sebelah kiri dan klik `Create load balancer`. Pilih `Application Load Balancer` untuk load balancer type.

<img width="1642" height="790" alt="image" src="https://github.com/user-attachments/assets/ccd39acd-56eb-4c2d-89f2-256250bedb84" />

Kemudian konfigurasikan:
```
Basic configuration
------------------------
Load balancer name: devops-alb
Scheme: Internet facing
Load balancer IP address type: IPv4

Network mapping
------------------------
VPC: Default VPC
Availability zones and subnet: Pilih minimal 2 AZ

Security group
------------------------
Hapus default security group
Pilih devops-sg yang telah dibuat sebelumnya

Listeners and routing
-------------------------
Protocol: HTTP
Port: 80
Target group: devops-tg
```
<br>
Minimal harus memilih 2 AZ yang berbeda ketika membuat ALB, kalau tidak AWS akan menolak pembuatan ALB dan akan muncul pesan error
<img width="1763" height="382" alt="Screenshot 2026-12-06 170748" src="https://github.com/user-attachments/assets/1a67d743-217b-4e60-a334-dc7614b682f1" />

### Langkah 4
EC2 instance `devops-ec2` harus mengizinkan trafik dari ALB, kalau tidak health check akan gagal. Masuk ke `devops-ec2` dan lepaskan inbound rule default yang terpasang pada instance. Tambahkan rule baru:
```
Type: HTTP
Port: 80
Source: devops-sg
```
<img width="1916" height="462" alt="Screenshot 2026-12-06 172406" src="https://github.com/user-attachments/assets/174c34cb-d16e-4f2f-934b-a53e95f7b2a2" />

### Langkah 5
Masuk ke Tab `Target groups` -> `devops-tg` dan pastikan target group berstatus `Healthy`. Hal ini menandakan ALB berhasil menjangkau port 80 Nginx di EC2.

<img width="1602" height="745" alt="Screenshot 2026-12-06 172816" src="https://github.com/user-attachments/assets/7e3bd0a9-a143-4f8e-afab-d610a77b60e4" />

<br>
Kemudian cek dengan cara mengakses ALB dari EC2, klik tab Load balancers dan masuk ke `devops-alb`. Copy DNS name dan buka di browser menggunakan `http://`. Kalau berhasil akan muncul tampilan welcome page dari Nginx

<img width="1457" height="382" alt="Screenshot 2026-12-06 173735" src="https://github.com/user-attachments/assets/b6a2c645-482e-4d0b-9b92-29be2324ce44" />



