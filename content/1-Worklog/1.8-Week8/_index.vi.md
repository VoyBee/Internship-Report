---
title: "Worklog Tuần 8"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Tìm hiểu Amazon Cognito để xác thực người dùng.
* Tìm hiểu AWS CloudTrail và áp dụng vào đồ án RoomLedger.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - Tìm hiểu Amazon Cognito <br>&emsp; + User pool <br>&emsp; + Identity pool <br>&emsp; + ... | 02/11/2026 | 02/11/2026 | <https://docs.aws.amazon.com/cognito/latest/developerguide/what-is-amazon-cognito.html> |
| 3 | - Tìm hiểu cách triển khai AWS Cognito cho nhiều trang web (Cross Sites) | 03/11/2026 | 03/11/2026 | <https://000141.awsfcaj.com/> |
| 4 | - Tìm hiểu xác thực với Amazon Cognito <br>&emsp; + Đăng ký và đăng nhập <br>&emsp; + Xác thực người dùng <br>&emsp; + ... | 04/11/2026 | 04/11/2026 | <https://000081.awsfcaj.com/> |
| 5 | - Tìm hiểu AWS CloudTrail <br>&emsp; + Event history <br>&emsp; + Tạo trail <br>&emsp; + Lưu log vào S3 <br>&emsp; + ... | 05/11/2026 | 05/11/2026 | <https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-tutorial.html> |
| 6 | - Áp dụng CloudTrail vào RoomLedger <br>&emsp; + Ghi lại các sự kiện truy cập vào bucket lưu bằng chứng | 06/11/2026 | 06/11/2026 | |

### Kết quả đạt được tuần 8:

* Hiểu Amazon Cognito là dịch vụ quản lý đăng ký, đăng nhập và xác thực người dùng cho ứng dụng:
  * User pool quản lý danh sách người dùng và việc đăng nhập
  * Identity pool cấp thông tin xác thực tạm thời để truy cập dịch vụ AWS
* Biết cách triển khai Cognito cho nhiều trang web và luồng xác thực người dùng với Cognito.
* Hiểu AWS CloudTrail ghi lại các hoạt động và lời gọi API trong tài khoản AWS, biết xem Event history và tạo trail để lưu log vào S3.
* Áp dụng CloudTrail vào RoomLedger để ghi lại các sự kiện truy cập vào bucket lưu bằng chứng.
