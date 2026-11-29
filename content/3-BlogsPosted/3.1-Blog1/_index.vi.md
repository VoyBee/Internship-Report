---
title: "Blog 1"
date: 2026-11-29
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

# File của người dùng có nhất thiết phải đi qua API Gateway và Lambda không?

**Bài đăng gốc (AWS Study Group):** https://www.facebook.com/groups/660548818043427/?multi_permalinks=2353265595438399

Khi làm chức năng đăng ảnh cho đồ án, mình chọn cách quen thuộc nhất: trình duyệt đổi ảnh sang base64, gửi qua API Gateway, Lambda nhận rồi lưu vào S3. Cách này chạy tốt với ảnh nhỏ cho đến khi mình tự hỏi: nếu người dùng chụp ảnh bằng điện thoại, mỗi tấm vài MB, thì hệ thống còn chịu được không, và mình đang trả tiền cho Lambda để làm việc gì? Câu hỏi này dẫn mình đến S3 Presigned URL và cách xử lý ảnh bất đồng bộ.

Điểm đầu tiên là giới hạn dung lượng. API Gateway (REST API) nhận payload tối đa 10 MB và giới hạn này không tăng được. Lambda gọi đồng bộ chỉ nhận request tối đa 6 MB. Base64 lại làm dữ liệu tăng khoảng 33% (3 byte thành 4 byte), nên một ảnh khoảng 4,5 MB đã chạm ngưỡng của Lambda. Nói cách khác, kiến trúc ban đầu có một trần dung lượng thấp hơn nhiều so với kích thước ảnh chụp thông thường.

Điểm thứ hai là vai trò của Lambda. Trong cách cũ, Lambda chỉ làm trung gian: nhận file, giải mã, rồi đẩy sang S3. Với Presigned POST, Lambda chỉ ký một "giấy phép upload" có thời hạn ngắn, còn trình duyệt gửi file thẳng vào S3. Policy của Presigned POST cho phép đặt điều kiện mà S3 tự kiểm tra: dung lượng tối đa (`content-length-range`), loại nội dung bắt đầu bằng `image/`, và key cố định do server sinh. Presigned PUT đơn giản hơn nhưng không tự áp giới hạn dung lượng theo cách này. Đánh đổi là frontend phải gọi hai bước (xin URL rồi mới upload) và bucket cần cấu hình CORS, nhưng đổi lại file không còn đi qua API Gateway hay Lambda.

Điểm thứ ba là xử lý sau khi upload. Việc resize, kiểm tra file có thật là ảnh, xóa metadata EXIF (thường chứa vị trí GPS) nên chạy bất đồng bộ: S3 Event gọi một Lambda Resizer, ghi kết quả sang một bucket khác và cập nhật trạng thái trong DynamoDB. Chi tiết "bucket khác" quan trọng: nếu Lambda ghi ngược vào chính bucket kích hoạt nó, mỗi file mới lại sinh thêm một lần gọi và tạo thành vòng lặp. Tài liệu AWS khuyến nghị dùng hai bucket, hoặc giới hạn trigger theo prefix dành cho file đầu vào. Từ tháng 10/2024, Lambda có thể tự phát hiện và dừng vòng lặp giữa Lambda và S3, nhưng đó là lớp bảo vệ cuối cùng chứ không thay cho thiết kế đúng. Ảnh sau xử lý được phát qua CloudFront với Origin Access Control (OAC), nên cả hai bucket vẫn giữ private.

Hình minh họa bên dưới mô tả luồng mới: người dùng xin Presigned URL qua API Gateway, upload thẳng vào bucket raw, S3 Event kích hoạt Lambda Resizer, kết quả nằm ở bucket media và được đọc qua CloudFront. Lỗi xử lý được đưa vào SQS DLQ, còn bucket raw có Lifecycle Rule tự xóa file tạm sau 1 ngày.

![Sơ đồ luồng upload ảnh bằng Presigned URL và xử lý bất đồng bộ](/Internship-Report/images/3-BlogsPosted/blog1/presigned-flow.png)

Mình sẽ kiểm chứng bằng một lab nhỏ, không dựa vào kết luận từ lý thuyết:

1. Dựng hai luồng song song: luồng cũ (base64 qua API Gateway + Lambda) và luồng mới (Presigned POST lên S3).
2. Cùng upload một bộ ảnh có kích thước tăng dần: 1 MB, 4 MB, 5 MB, 8 MB, 12 MB.
3. Ghi lại lượt nào thành công, lượt nào bị từ chối và bị từ chối ở đâu (API Gateway, Lambda hay S3 policy).
4. So sánh thời gian chạy và bộ nhớ Lambda của hai luồng trong CloudWatch, sau đó thử ghi thumbnail vào chính bucket nguồn trong môi trường thử nghiệm (đặt Reserved Concurrency thấp) để quan sát cơ chế phát hiện vòng lặp.

Kết quả của bước 3 cho biết trần dung lượng thực tế của mỗi kiến trúc, còn bước 4 cho biết phần chi phí Lambda tiết kiệm được.

Về vận hành, mình sẽ đặt thời gian hết hạn ngắn cho Presigned URL (vài phút). URL ký bằng role của Lambda dùng thông tin xác thực tạm thời, nên sẽ hết hạn khi phiên đó hết hạn dù ta đặt thời gian dài hơn. Mình cũng giới hạn Reserved Concurrency cho Lambda Resizer, gắn DLQ, bật AWS Budgets, và cấu hình Lifecycle Rule kèm `AbortIncompleteMultipartUpload` cho bucket raw. Khi kết thúc lab, cần xóa bucket, hàm Lambda, distribution CloudFront và bảng DynamoDB tạm thời.

**Nhận định của mình:** Presigned URL không làm hệ thống nhanh hơn ở mọi trường hợp, nhưng nó đưa phần dữ liệu nặng ra khỏi API Gateway và Lambda, nơi có giới hạn cứng và tính tiền theo thời gian chạy. Mức lợi thực tế phụ thuộc vào kích thước ảnh và lưu lượng của từng ứng dụng, nên cần đo như trên rồi mới kết luận.

**Nguồn tham khảo:**

1. [Download and upload objects with presigned URLs](https://docs.aws.amazon.com/AmazonS3/latest/userguide/using-presigned-url.html)
2. [POST Policy (content-length-range)](https://docs.aws.amazon.com/AmazonS3/latest/API/sigv4-HTTPPOSTConstructPolicy.html)
3. [Lambda quotas (payload 6 MB)](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)
4. [API Gateway REST API quotas (payload 10 MB)](https://docs.aws.amazon.com/apigateway/latest/developerguide/api-gateway-execution-service-limits-table.html)
5. [Tutorial: Using an Amazon S3 trigger to create thumbnail images](https://docs.aws.amazon.com/lambda/latest/dg/with-s3-tutorial.html)
6. [Lambda recursive loop detection](https://docs.aws.amazon.com/lambda/latest/dg/invocation-recursion.html)
7. [Restrict access to an Amazon S3 origin (OAC)](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-s3.html)

#AWS #AWSStudyGroup #FCAJ #FirstCloudAIJourney #AmazonS3 #Serverless #PresignedURL
