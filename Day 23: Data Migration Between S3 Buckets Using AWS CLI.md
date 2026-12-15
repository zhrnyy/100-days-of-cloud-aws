# Day 23: Data Migration Between S3 Buckets Using AWS CLI

## Challenge
As part of a data migration project, the team lead has tasked the team with migrating data from an existing S3 bucket to a new S3 bucket. The existing bucket contains a substantial amount of data that must be accurately transferred to the new bucket. The team is responsible for creating the new S3 bucket and ensuring that all data from the existing bucket is copied or synced to the new bucket completely and accurately. It is imperative to perform thorough verification steps to confirm that all data has been successfully transferred to the new bucket without any loss or corruption.

As a member of the Nautilus DevOps Team, your task is to perform the following:

1) Create a New Private S3 Bucket: Name the bucket `nautilus-sync-115382513`.

2) Data Migration: Migrate the entire data from the existing `nautilus-s3-115382513` bucket to the new `nautilus-sync-115382513` bucket.

> [!NOTE]
> Ensure Data Consistency: Ensure that both buckets have the same data. <br>
> Use AWS CLI: Use the AWS CLI to perform the creation and data migration tasks.

## Overview
Sebagai bagian dari proyek migrasi data di tim DevOps Nautilus, tugas ini berfokus pada pemindahan seluruh objek dari bucket Amazon S3 yang sudah ada ke bucket baru menggunakan **AWS CLI**. Selain membuat bucket tujuan yang bersifat privat, proses ini juga menekankan sinkronisasi data yang akurat serta verifikasi agar tidak ada data yang hilang atau terlewat.

## Langkah pengerjaan
### Langkah 1
Buat S3 bucket baru menggunakan command berikut <br>
`aws s3 mb s3://nautilus-sync-115382513`

<img width="635" height="70" alt="Screenshot 2026-12-05 221215" src="https://github.com/user-attachments/assets/ed221646-3d8e-403e-a266-127408ebf35e" />

### Langkah 2
Salin seluruh isi data dari bucket `nautilus-s3-115382513` ke `nautilus-sync-115382513` bucket menggunakan command <br>
`aws s3 sync s3://nautilus-s3-115382513 s3://nautilus-sync-115382513`

<img width="918" height="47" alt="asasasasa" src="https://github.com/user-attachments/assets/34df5e7a-e458-42da-b6d6-fba10bf930ff" />

### Langkah 3
Bandingkan jumlah object bucket lama dengan bucket baru untuk memastikan tidak ada object yang tertinggal <br>
`aws s3 ls s3://nautilus-s3-115382513 --recursive --summarize` <br>
`aws s3 ls s3://nautilus-sync-115382513 --recursive --summarize` <br>

<img width="848" height="52" alt="Screenshot 2026-12-05 221558" src="https://github.com/user-attachments/assets/903a2399-c0e4-4c23-871e-551005fd5272" />
<img width="322" height="80" alt="Screenshot 2026-12-05 221630" src="https://github.com/user-attachments/assets/2aa85c3a-6bff-419f-afa7-8ea690974b9b" />

`aws s3 sync s3://nautilus-s3-115382513 s3://nautilus-sync-115382513 --dryrun`

<img width="1033" height="47" alt="Screenshot 2026-12-05 221935" src="https://github.com/user-attachments/assets/fb4d11d3-bd74-477c-8218-53f1b8828bde" />

Jika semua file sudah sinkron, perintah `dryrun` akan mencetak baris kosong





