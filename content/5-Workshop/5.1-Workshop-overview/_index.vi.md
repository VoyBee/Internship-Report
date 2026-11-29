---
title: "Tổng quan và điều kiện tiên quyết"
date: 2026-11-29
weight: 1
chapter: false
pre: " <b> 5.1. </b> "
---

# Tổng quan và điều kiện tiên quyết

RoomLedger là ứng dụng web quản lý phòng trọ cho ba vai trò (quản trị viên, chủ nhà, người thuê). Workshop này dựng lại phần bảo vệ bằng chứng của biên bản nhận phòng: ảnh được lưu bất biến, hạ tầng triển khai bằng AWS CDK, GitHub Actions triển khai bằng OIDC thay cho access key và mọi truy cập vào bằng chứng đều được ghi vết. Người thực hành chỉ dựng hai stack nhẹ, không cần RDS hay VPC.

**Công nghệ**

- Frontend: Angular.
- Backend: .NET 8 chạy trên Lambda (arm64) phía sau API Gateway.
- Cơ sở dữ liệu: RDS PostgreSQL 16 (không dựng trong workshop).
- Lưu trữ và mã hóa: S3 (4 bucket) và AWS KMS.
- Xác thực: Amazon Cognito.
- Hạ tầng dưới dạng mã: AWS CDK viết bằng C#.
- Triển khai: GitHub Actions xác thực bằng OIDC.
- Ghi vết và giám sát: CloudTrail, GuardDuty, CloudWatch, AWS Budgets.

**Quy tắc nghiệp vụ**

Khi hai bên xác nhận biên bản nhận phòng, biên bản bị khóa. Ảnh được chép sang bucket evidence và không thể sửa hoặc xóa cho đến hết thời hạn lưu giữ. Nếu SHA-256 của ảnh không khớp thì ảnh không được niêm phong.

**Tiêu chí hoàn thành (đầu ra mong đợi)**

- Triển khai được `roomledger-dev-storage` và `roomledger-dev-security`.
- Role GitHub OIDC có điều kiện `sub` đúng repo và nhánh, và lệnh `assume-role` trực tiếp bị từ chối.
- Xóa đúng phiên bản ảnh trong bucket evidence bị `AccessDenied`; tải file sai checksum bị `BadDigest`.
- CloudTrail ghi lại các thao tác trên, kể cả lần bị chặn.
- Bộ test CDK đạt.

**Giới hạn đã biết**

Workshop không dựng RDS, Lambda, API Gateway hay luồng AI, nên không kiểm tra được luồng nghiệp vụ đầu cuối. Chế độ Governance của Object Lock vẫn có thể bị danh tính có quyền bypass vượt qua (xem mục 5.4). Thời gian thực hành ước tính từ 1,5 đến 2 giờ và chưa đo thực tế. Chi phí nhỏ, chủ yếu từ khóa KMS, CloudTrail data events và GuardDuty; cần dọn dẹp sau khi làm (mục 5.7).

### Điều kiện tiên quyết

**Tài khoản và quyền truy cập**

- Một tài khoản AWS thử nghiệm ở region **ap-southeast-2**, có đặt AWS Budgets, không chứa dữ liệu thật.
- Danh tính có quyền quản trị cho lần bootstrap và deploy đầu tiên.
- Nếu tổ chức có SCP, kiểm tra region này được phép.
- Quyền truy cập repo của nhóm, hoặc một bản sao (fork) của riêng bạn.

**Công cụ**

- AWS CLI v2, đã đăng nhập (`aws sts get-caller-identity` chạy được).
- Node.js LTS (22 hoặc 24). CDK CLI cảnh báo với phiên bản chưa kiểm thử, ví dụ Node 26.
- .NET SDK 8 (mã CDK viết bằng C#).
- AWS CDK CLI (`npm i -g aws-cdk`).
- Git và PowerShell (các lệnh ở mục 5.3 viết cho PowerShell trên Windows).

**Quy tắc**

Không đưa ID tài khoản AWS, ARN, email thật hay access key vào ảnh chụp màn hình, mã nguồn hoặc nội dung công khai.
