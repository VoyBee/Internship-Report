---
title: "Blog 2"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Lambda trong VPC gọi S3: vì sao hóa đơn NAT Gateway lại tăng, dù ứng dụng không hề "ra internet"?

**Bài đăng gốc (AWS Study Group):** (https://www.facebook.com/groups/660548818043427/?multi_permalinks=2353437465421212)

Khi làm đồ án có RDS, mình gắn Lambda vào VPC để kết nối được database trong private subnet. Sau đó hàm Lambda gọi S3 thì bị timeout, và cách sửa nhanh nhất mình tìm được là thêm NAT Gateway. Mọi thứ chạy được cho đến khi mình xem mục chi phí và tự hỏi: ứng dụng của mình chỉ nói chuyện với S3 và DynamoDB, đều là dịch vụ của AWS, vậy tại sao lưu lượng đó phải đi qua NAT và bị tính tiền? Câu hỏi này dẫn mình đến VPC Endpoint, cụ thể là Gateway Endpoint.

Điểm đầu tiên là hiểu vì sao Lambda mất kết nối. Mặc định Lambda chạy trong một VPC do AWS quản lý và có internet. Khi gắn hàm vào VPC của mình, mọi request đi ra đều đi qua VPC đó. Lambda không bao giờ được cấp public IP, nên kể cả khi đặt hàm trong public subnet thì nó cũng không ra được internet. Gọi S3 hay DynamoDB qua endpoint công khai cũng tính là "ra ngoài", nên hàm sẽ treo cho đến khi timeout. Cách AWS hướng dẫn là đặt hàm trong private subnet và chuyển lưu lượng ra ngoài sang một NAT Gateway nằm ở public subnet.

Điểm thứ hai là chi phí của cách sửa đó. NAT Gateway tính hai loại phí: phí theo giờ (kể cả khi không có lưu lượng) và phí xử lý cho mỗi GB dữ liệu đi qua. Phí theo giờ thì cố định và dễ đoán. Phí theo GB mới là phần dễ tăng âm thầm: mỗi lần Lambda đọc hay ghi file S3, mỗi truy vấn DynamoDB đều cộng vào. Giá cụ thể khác nhau tùy region và có thể thay đổi, nên cần xem trang giá Amazon VPC của region đang dùng thay vì nhớ một con số.

Điểm thứ ba là Gateway Endpoint. Đây là một loại VPC Endpoint chỉ có cho S3 và DynamoDB, giúp kết nối tới hai dịch vụ này mà không cần internet gateway hay NAT, và không tính thêm phí. Gateway Endpoint không phải một máy chủ hay card mạng mà là một dòng trong route table: lưu lượng tới dải IP của S3 hoặc DynamoDB (gọi là prefix list) sẽ đi qua endpoint, phần còn lại (`0.0.0.0/0`) vẫn đi qua NAT. Đánh đổi là nó chỉ áp dụng cho hai dịch vụ này và trong cùng region. Các dịch vụ khác như Secrets Manager hay SQS cần Interface Endpoint (có phí theo giờ và theo GB) hoặc vẫn phải đi qua NAT. Một lưu ý nữa: nếu ứng dụng chỉ cần S3 và DynamoDB mà không gọi API nào bên ngoài, có thể bỏ hẳn NAT Gateway.

Hình minh họa bên dưới mô tả ý này: Lambda và RDS nằm trong private subnet. Route table gửi lưu lượng tới S3 và DynamoDB qua Gateway Endpoint (đường xanh, miễn phí), chỉ lưu lượng ra internet thật sự mới đi qua NAT Gateway (đường cam). Đường đỏ nét đứt là cách đi cũ, khi S3 và DynamoDB cũng phải vòng qua NAT.

![Sơ đồ so sánh NAT Gateway và Gateway Endpoint cho Lambda trong VPC](/Internship-Report/images/nat_vs_endpoint.png)

Mình sẽ kiểm chứng bằng một lab nhỏ, không dựa vào kết luận từ lý thuyết:

1. Tạo VPC có một public subnet (NAT Gateway) và một private subnet (Lambda), chưa có endpoint nào.
2. Cho Lambda gọi S3 (tải một file khoảng 100 MB) và DynamoDB (vài trăm lượt đọc) nhiều lần, rồi ghi lại số liệu `BytesOutToDestination` của NAT Gateway trong CloudWatch.
3. Thêm Gateway Endpoint cho S3 và DynamoDB, gắn vào route table của private subnet, chạy lại đúng tập lệnh ở bước 2.
4. Gỡ route `0.0.0.0/0` tới NAT và chạy lại một lần nữa để xem lệnh nào vẫn chạy (S3, DynamoDB) và lệnh nào bị timeout (gọi API bên ngoài, gọi Secrets Manager).

Kết quả của bước 2 và 3 cho biết lượng dữ liệu NAT không còn phải xử lý, còn bước 4 cho biết ứng dụng thực sự cần NAT cho những gì.

Về vận hành, mình sẽ gắn endpoint policy để chỉ cho phép truy cập đúng bucket và bảng mà ứng dụng dùng, và có thể thêm bucket policy với điều kiện `aws:SourceVpce` để bucket chỉ nhận request từ endpoint này. Mình cũng bật VPC Flow Logs trong thời gian ngắn để xem đích đến nào tạo nhiều lưu lượng qua NAT nhất, và đặt AWS Budgets để báo động khi chi phí tăng bất thường. Khi kết thúc lab, cần xóa NAT Gateway (vì nó tính phí theo giờ kể cả khi không dùng), giải phóng Elastic IP, rồi mới xóa endpoint, Lambda và VPC.

**Nhận định của mình:** Gateway Endpoint không thay được NAT Gateway trong mọi trường hợp, nhưng với lưu lượng tới S3 và DynamoDB thì không có lý do gì để trả phí xử lý qua NAT. Mức tiết kiệm thực tế phụ thuộc vào lượng dữ liệu ứng dụng trao đổi với hai dịch vụ này, nên cần đo như trên rồi mới kết luận.

**Nguồn tham khảo:**

1. [Giving Lambda functions access to resources in an Amazon VPC](https://docs.aws.amazon.com/lambda/latest/dg/vpc.html)
2. [Enable internet access for VPC-connected Lambda functions](https://docs.aws.amazon.com/lambda/latest/dg/configuration-vpc-internet.html)
3. [Gateway endpoints](https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html)
4. [Gateway endpoints for Amazon DynamoDB](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-endpoints-ddb.html)
5. [AWS Startup Security Baseline - Use VPC endpoints to access supported services](https://docs.aws.amazon.com/prescriptive-guidance/latest/aws-startup-security-baseline/wkld-12.html)
6. [Amazon VPC pricing (NAT Gateway)](https://aws.amazon.com/vpc/pricing/)

#AWS #AWSStudyGroup #FCAJ #FirstCloudAIJourney #AmazonVPC #CostOptimization #Lambda
