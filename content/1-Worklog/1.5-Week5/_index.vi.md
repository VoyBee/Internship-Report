---
title: "Worklog Tuần 5"
date: 2026-11-30
weight: 1
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu tuần 5:

* Tìm hiểu Amazon S3: các lớp lưu trữ (storage classes) và S3 Lifecycle.
* Tổng hợp kiến thức để lên dàn ý cho Blog 3.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| --- | --------- | ------------ | --------------- | -------------- |
| 2 | - Tìm hiểu S3 | 12/10/2026 | 12/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/Welcome.html> |
| 3 | - Tìm hiểu và quản lý các lớp lưu trữ Amazon S3 | 13/10/2026 | 13/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html> |
| 4 | - Tìm hiểu Amazon S3 Lifecycle | 14/10/2026 | 14/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html> |
| 5 | - Tìm hiểu Lifecycle configuration elements | 15/10/2026 | 15/10/2026 | <https://docs.aws.amazon.com/AmazonS3/latest/userguide/intro-lifecycle-rules.html> |
| 6 | - Tổng hợp nội dung đã tìm hiểu trong tuần để lên dàn ý cho Blog 3 | 16/10/2026 | 16/10/2026 | |

### Kết quả đạt được tuần 5:

* Hiểu Amazon S3 là dịch vụ lưu trữ đối tượng (object storage), dữ liệu được lưu dưới dạng object trong bucket.
* Hiểu các lớp lưu trữ của Amazon S3 (như S3 Standard, S3 Intelligent-Tiering, S3 Standard-IA, S3 One Zone-IA và các lớp S3 Glacier) và biết chọn lớp phù hợp theo tần suất truy cập và chi phí.
* Hiểu S3 Lifecycle và các lưu ý khi chuyển (transition) đối tượng giữa các lớp lưu trữ:
  * Đối tượng chỉ chuyển theo hướng từ lớp lưu trữ nóng sang lớp lạnh hơn
  * Một số lớp lưu trữ có thời gian lưu tối thiểu và chi phí đi kèm
* Hiểu các thành phần của một Lifecycle configuration: quy tắc (rule), phạm vi áp dụng (filter), trạng thái, hành động chuyển lớp (transition) và hành động hết hạn (expiration).
* Hoàn thành dàn ý cho Blog 3 từ nội dung đã học.
