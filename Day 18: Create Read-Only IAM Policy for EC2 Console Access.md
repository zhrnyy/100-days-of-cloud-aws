# Day 18: Create Read-Only IAM Policy for EC2 Console Access
## Challenge
When establishing infrastructure on the AWS cloud, Identity and Access Management (IAM) is among the first and most critical services to configure. IAM facilitates the creation and management of user accounts, groups, roles, policies, and other access controls. The Nautilus DevOps team is currently in the process of configuring these resources and has outlined the following requirements.

Create an IAM policy named iampolicy_javed in us-east-1 region, it must allow read-only access to the EC2 console, i.e this policy must allow users to view all instances, AMIs, and snapshots in the Amazon EC2 console.

## Overview
### AWS Identity Access Management (IAM) Policy
IAM policy adalah sekumpulan aturan dalam bentuk JSON yang mengatur siapa yang memiliki hak akses untuk melakukan tindakan tertentu pada sumber daya AWS *(who can do what on which AWS resources)*.

### Langkah 1 
Masuk ke AWS Management Console menggunakan kredensial yang telah disediakan, lalu buka dasbor IAM. Selanjutnya klik `Policies` pada panel di sebelah kiri.
<img width="1407" height="792" alt="Screenshot 2026-10-13 182327" src="https://github.com/user-attachments/assets/fb7dff49-2885-489e-ae90-570528769f72" />

### Langkah 2
Pilih `Create policy`
<img width="1533" height="306" alt="Screenshot 2026-10-13 182343" src="https://github.com/user-attachments/assets/a35be724-d25a-4e52-b6d3-825e7882716b" />

### Langkah 3
Pada halaman `Specify permissions`, klik dropdown `Choose a service` untuk memilih resource yang akan diatur. Berdasarkan challenge kita perlu membuat IAM policy yang mengizinkan akses read-only ke layanan EC2.
<img width="1917" height="787" alt="Screenshot 2026-10-13 221507" src="https://github.com/user-attachments/assets/c879aa56-34e3-4b74-a8c7-c1ff0df95380" />

### Langkah 4
Tahap berikutnya adalah menentukan tindakan yang diizinkan terhadap resource. Berdasarkan challenge di atas, kita harus mengatur policy agar user memiliki izin untuk melihat semua instance, AMI, dan snapshot EC2. Gunakan fitur search untuk menemukan action dengan lebih cepat. Sesuaikan action dengan ketentuan challenge, pastikan sesuai dengan challenge kemudian klik Next.

<img width="1897" height="788" alt="Screenshot 2026-10-13 223721" src="https://github.com/user-attachments/assets/8ac34f74-cc7d-47d8-963e-169b1e419187" />

### Langkah 5
Pada halaman Review and create, masukkan `Policy name` sesuai dengan instruksi challenge. Klik `Create policy`

<img width="1896" height="752" alt="Screenshot 2026-10-13 224337" src="https://github.com/user-attachments/assets/e04e108d-c2d6-446c-8723-2f96d146b56f" />

### Review
Setelah konfigurasi selesai, kode JSON dari policy tersebut akan terlihat seperti ini
<img width="1530" height="782" alt="Screenshot 2026-10-13 183030" src="https://github.com/user-attachments/assets/3e6f9023-8b58-471c-8adf-f36f79abf61c" />

