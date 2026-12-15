# DAY 19: Attach IAM Policy to IAM User

## Challenge

The Nautilus DevOps team has been creating a couple of services on AWS cloud. They have been breaking down the migration into smaller tasks, allowing for better control, risk mitigation, and optimization of resources throughout the migration process. Recently they came up with requirements mentioned below.

An IAM user named iamuser_siva and a policy named iampolicy_siva already exist. Attach the IAM policy iampolicy_siva to the IAM user iamuser_siva.

## Overview
Studi kasus ini berfokus pada cara menghubungkan (attach) IAM Policy yang sudah ada ke IAM User yang sudah ada

## Langkah Pengerjaan
### Langkah 1
Masuk ke AWS Management Console menggunakan kredensial yang telah disediakan, lalu buka dashboard IAM. Di panel sebelah kiri, klik `Policies` dan pilih policy `iampolicy_siva`.

<img width="1916" height="795" alt="Screenshot 2026-10-14 213345" src="https://github.com/user-attachments/assets/9a8bee0e-37e0-45c7-8d57-45c51ed80657" />

### Langkah 3
Klik tombol `Actions` di bagian atas, kemudian klik `Attach`

<img width="1917" height="790" alt="Screenshot 2026-10-14 213426" src="https://github.com/user-attachments/assets/f09708a7-2784-4464-b0b0-8f5303183e7f" />

### Langkah 4
Pada tab `IAM Entities` pilih iamuser_siva pada entity name. Klik tombol `Attach policy`

<img width="1917" height="788" alt="Screenshot 2026-10-14 213441" src="https://github.com/user-attachments/assets/dda2eeb9-6549-40da-8ea3-1ae4c5295fd8" />

## Review
Pastikan `iampolicy_siva` muncul pada daftar  Permissions policies di halaman detail pengguna `iamuser_siva`.

<img width="1917" height="802" alt="Screenshot 2026-10-14 213612" src="https://github.com/user-attachments/assets/3234d151-599b-4597-a884-926f7116052d" />

