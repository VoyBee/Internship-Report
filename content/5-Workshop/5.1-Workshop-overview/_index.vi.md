---
title: "Tổng quan"
date: 2026-11-28
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

### 1. Mục tiêu

Workshop hướng dẫn dựng lại phần bảo mật và lưu trữ bằng chứng của RoomLedger: ảnh biên bản nhận phòng được lưu bất biến, hạ tầng được triển khai bằng AWS CDK, GitHub Actions deploy bằng OIDC thay cho access key, và mọi truy cập vào bằng chứng được ghi vết.

### 2. Nội dung thực hành

Hai stack nhẹ của dự án, không cần RDS hay VPC:

| Stack | Tài nguyên chính |
| --- | --- |
| `roomledger-dev-storage` | 4 bucket S3 (incoming, outbox, evidence, derived), khóa KMS cho bucket evidence |
| `roomledger-dev-security` | Role GitHub OIDC, CloudTrail và bucket log, GuardDuty, AWS Budgets kèm SNS topic |

Sau workshop, người thực hành triển khai được hai stack, kiểm tra role OIDC, thử xóa hoặc ghi đè ảnh trong bucket evidence, đọc log CloudTrail của các thao tác đó và chạy bộ test CDK.

### 3. Đối tượng và thời gian

Người đã biết AWS cơ bản (S3, IAM) và dùng được dòng lệnh. Thời gian ước tính từ 1,5 đến 2 giờ, chưa đo thực tế.

### 4. Chi phí

Chi phí thấp vì không dựng RDS, Interface VPC endpoint hay WAF. Vẫn phát sinh khoản nhỏ từ khóa KMS, CloudTrail data events và GuardDuty. Cần dọn dẹp sau khi làm, xem mục 5.6.
