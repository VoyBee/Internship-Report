---
title: "Worklog Tuần 4"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu tuần 4:

* Tìm hiểu AWS Lambda và các cấu hình liên quan: phát hiện vòng lặp đệ quy, kết nối VPC, truy cập Internet.
* Tìm hiểu giám sát với Amazon CloudWatch và Grafana.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - Tìm hiểu Lambda <br>&emsp; + Tạo hàm Lambda đầu tiên | 05/10/2026 | 05/10/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/getting-started.html> |
| 3 | - Tìm hiểu CloudWatch với Grafana <br>&emsp; + Metrics, log và alarm <br>&emsp; + Grafana | 06/10/2026 | 06/10/2026 | <https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/GettingStarted.html> |
| 4 | - Tìm hiểu về Recursive loop detection của Lambda <br>&emsp; + Cơ chế phát hiện vòng lặp đệ quy <br>&emsp; + SQS và SNS | 07/10/2026 | 07/10/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/invocation-recursion.html> |
| 5 | - Tìm hiểu cách cho phép hàm Lambda truy cập tài nguyên trong Amazon VPC <br>&emsp; + Subnet và Security Group <br>&emsp; + Truy cập tài nguyên riêng như cơ sở dữ liệu | 08/10/2026 | 08/10/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc.html> |
| 6 | - Tìm hiểu cách cho phép truy cập Internet đối với các hàm Lambda được kết nối với VPC <br>&emsp; + NAT Gateway <br>&emsp; + VPC endpoint | 09/10/2026 | 09/10/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc-internet.html> |

### Kết quả đạt được tuần 4:

* Hiểu AWS Lambda là dịch vụ chạy mã mà không cần quản lý máy chủ, và biết các bước cơ bản để tạo và chạy hàm Lambda đầu tiên.
* Hiểu Amazon CloudWatch dùng để thu thập và theo dõi số liệu (metrics), log và báo động (alarms) của tài nguyên AWS, và biết có thể dùng Grafana để hiển thị dữ liệu từ CloudWatch.
* Hiểu cơ chế Recursive loop detection của Lambda:
  * Lambda có thể phát hiện và dừng vòng lặp đệ quy giữa hàm Lambda và một số dịch vụ như SQS, SNS
  * Giúp tránh việc hàm bị gọi lặp không kiểm soát gây tốn chi phí
* Hiểu cách cho phép hàm Lambda truy cập tài nguyên trong Amazon VPC: gắn hàm vào subnet và Security Group của VPC để truy cập các tài nguyên riêng như cơ sở dữ liệu.
* Hiểu hàm Lambda đã kết nối VPC không tự có truy cập Internet, và cần cấu hình thêm để gọi ra Internet hoặc các dịch vụ AWS.
