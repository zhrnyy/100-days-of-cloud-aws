# Day 25: Setting Up an EC2 Instance and CloudWatch Alarm

## Challenge
The Nautilus DevOps team has been tasked with setting up an EC2 instance for their application. To ensure the application performs optimally, they also need to create a CloudWatch alarm to monitor the instance's CPU utilization. The alarm should trigger if the CPU utilization exceeds 90% for one consecutive 5-minute period. To send notifications, use the SNS topic named datacenter-sns-topic which is already created.
1. Launch EC2 Instance: Create an EC2 instance named `datacenter-ec2` using any appropriate **Ubuntu AMI**.
2. Create **CloudWatch Alarm**: Create a CloudWatch alarm named `datacenter-alarm` with the following specifications:
  - Statistic: Average
  - Metric: CPU Utilization
  - Threshold: >= 90% for 1 consecutive 5-minute period.
  - Alarm Actions: Send a notification to datacenter-sns-topic.

## Intro
Pemantauan performa server secara otomatis merupakan bagian penting dalam menjaga ketersediaan aplikasi di lingkungan cloud. Pada tugas ini, kita akan membuat instance EC2 Ubuntu (`datacenter-ec2`) dan mengonfigurasi alarm pemantauan CPU (`datacenter-alarm`) yang terintegrasi dengan layanan notifikasi SNS (`datacenter-sns-topic`).

### Apa itu Amazon Cloudwatch?
Amazon CloudWatch adalah layanan pemantauan (monitoring) dan obeservasi bawaan AWS yang mengumpulkan, menyimpan, dan menganalisis data operasional dari resource AWS maupun aplikasi dalam bentuk metric, log, dan events.

## Langkah Pengerjaan
### Langkah 1
Buat EC2 dengan konfigurasi:
```
Name: datacenter-ec2
AMI: Ubuntu
Instance Type: t2.micro (atau yang lain)
```
Launch instance dan tunggu hingga `State: Running`
<img width="1226" height="677" alt="Screenshot 2026-12-10 153910" src="https://github.com/user-attachments/assets/76577662-624a-4a2c-95e2-158d70dce54d" />

### Langkah 2
Buka CloudWatch kemudian pada panel sebelah kiri pilih `Alarms` dan `Create Alarm`. \
Pada **step 1 - Specify metric and conditions** klik `Select metric`. Pilih `EC2` kemudian `Per-instance metric`. Cari instance ID `datacenter-ec2`dan centang metrik `CPUUtilization`
<img width="1758" height="846" alt="Screenshot 2026-12-08 222022" src="https://github.com/user-attachments/assets/8277f45d-34aa-44f4-81d9-436bfd2c19c9" />

Konfigurasi metric conditions:
```
Statistic: Average
Period: 5 minutes
Threshold type: Static
Whenever CPUUtilization is...: Greater/equal (>=)
than: 90
Datapoints to alarm: 1 out of 1
```
<img width="1463" height="677" alt="Screenshot 2026-12-08 222325" src="https://github.com/user-attachments/assets/30f007a4-8fc1-45d2-a4c2-1384f912b9a3" />
<img width="1462" height="660" alt="Screenshot 2026-12-08 222423" src="https://github.com/user-attachments/assets/d4166317-2eeb-4e90-8a1d-5599ad3d60e0" />

### Langkah 3
Pada **Step 2 - Configure actions** konfigurasi
```
Alarm state trigger: In alarm
Send a notification to...: nautilus-sns-topic
```
<img width="1872" height="737" alt="Screenshot 2026-12-08 222531" src="https://github.com/user-attachments/assets/fd9ca3ea-2748-436e-a1c1-a1065c59c6cf" />

### Langkah 4
Pada **Step 3 - Add alarm details**, masukkan nama alarm `nautilus-alarm` dan deskripsi alarm. Review alarm kemudian `Create alarm`. 

<img width="1862" height="600" alt="Screenshot 2026-12-08 222723" src="https://github.com/user-attachments/assets/48e7b6bb-6a08-42f7-8d64-b7a643a4a46a" /> 

Tunggu sampai proses pembuatan alarm selesai dan `State: OK`
<img width="1595" height="422" alt="Screenshot 2026-12-08 223026" src="https://github.com/user-attachments/assets/97f0db13-a7b4-471f-94d8-abcc9c6ba317" />


