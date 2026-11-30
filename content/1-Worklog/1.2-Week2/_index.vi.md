---
title: "Worklog Tuần 2"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1.2. </b> "
---

### Mục tiêu tuần 2:

* Kết nối, làm quen với các thành viên trong First Cloud AI Journey.
* Tìm hiểu thêm về các dịch vụ của AWS

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - Lần đầu lên văn phòng, làm quen với các thành viên FCAJ <br> - Đọc và lưu ý các nội quy, quy định tại đơn vị thực tập | 21/09/2026 | 21/09/2026 | <https://hcm-rules.awsfcaj.com/> |
| 3 | - Tìm hiểu cơ bản về IAM Role <br>&emsp; + Trust policy và permission policy <br>&emsp; + Thông tin xác thực tạm thời <br>&emsp; + Phân biệt IAM Role và IAM User | 22/09/2026 | 22/09/2026 | <https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles.html> |
| 4 | - Tìm hiểu về dịch vụ EC2 <br>&emsp; + Instance type <br>&emsp; + AMI <br>&emsp; + Key pair và Security Group | 23/09/2026 | 23/09/2026 | <https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/EC2_GetStarted.html> |
| 5 | - Tìm hiểu về dịch vụ VPC <br>&emsp; + Subnet <br>&emsp; + Route table <br>&emsp; + Gateway và endpoint | 24/09/2026 | 24/09/2026 | <https://docs.aws.amazon.com/vpc/latest/userguide/how-it-works.html> |
| 6 | - Tìm hiểu về AWS CLI <br>&emsp; + Cài đặt <br>&emsp; + Cấu hình thông tin xác thực và region | 25/09/2026 | 25/09/2026 | <https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-welcome.html> |

### Kết quả đạt được tuần 2:

* Lần đầu lên văn phòng.
* Hiểu khái niệm IAM Role:
  * Là một danh tính IAM có quyền hạn cụ thể nhưng không gắn với một người cố định, người dùng hoặc dịch vụ được phép sẽ "assume" role để nhận thông tin xác thực tạm thời
  * Phân biệt được IAM Role với IAM User (IAM User dùng thông tin xác thực lâu dài)
* Nắm được khái niệm cơ bản về Amazon EC2 (máy chủ ảo trên AWS) và các thành phần thường gặp.
* Nắm được khái niệm cơ bản về Amazon VPC (mạng ảo riêng trên AWS) và các thành phần thường gặp.
* Hiểu AWS CLI là công cụ dòng lệnh để quản lý các dịch vụ AWS và biết các bước cơ bản.

* Hiểu mối liên hệ giữa các dịch vụ đã học: EC2 chạy trong VPC, và IAM Role có thể gắn cho EC2 để truy cập dịch vụ AWS khác mà không cần lưu access key trên máy chủ.
