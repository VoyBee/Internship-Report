---
title: "Workshop"
date: 2026-11-29
weight: 5
chapter: false
pre: " <b> 5. </b> "
---

# Workshop

### Xây dựng và kiểm chứng phần bảo mật và lưu trữ bằng chứng của RoomLedger trên AWS

Workshop này lấy **RoomLedger**, ứng dụng quản lý phòng trọ do nhóm xây dựng, làm đối tượng thực hành. Nội dung đi qua phần bảo vệ bằng chứng của biên bản nhận phòng: bucket S3 có Object Lock và KMS, role GitHub OIDC triển khai không cần access key, CloudTrail, GuardDuty và AWS Budgets, tất cả được định nghĩa bằng mã với AWS CDK ở region ap-southeast-2. Người thực hành triển khai hai stack, thử phá ảnh đã khóa, đọc dấu vết kiểm toán của những lần thử đó, chạy bộ test và cuối cùng dọn dẹp tài nguyên.

Mã nguồn và các template thuộc về dự án nhóm RoomLedger.

1. [Tổng quan và điều kiện tiên quyết](5.1-workshop-overview/)
2. [Kiến trúc chi tiết và luồng dữ liệu](5.2-architecture/)
3. [Các bước triển khai thực hành](5.3-lab-guide/)
4. [Kiểm thử và đo lường](5.4-testing-validation/)
5. [Dọn dẹp tài nguyên](5.5-cleanup/)
6. [Minh chứng sản phẩm chạy thực tế](5.6-demo/)
