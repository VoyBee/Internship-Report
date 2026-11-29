---
title: "Blog 3"
date: 2026-11-29
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Làm thế nào để tối ưu chi phí lưu trữ Amazon S3 bằng S3 Lifecycle?

**Bài đăng gốc (AWS Study Group):** https://www.facebook.com/groups/660548818043427/?multi_permalinks=2352327772198848

Khi sử dụng Amazon S3 để lưu trữ dữ liệu trên AWS, một vấn đề mà mình nhận thấy người mới thường bỏ qua là không phải dữ liệu nào cũng cần được truy cập thường xuyên. Ví dụ, các file log, bản backup hoặc báo cáo cũ vẫn có thể nằm trong S3 Standard dù chúng rất ít khi được sử dụng. Điều này khiến chi phí lưu trữ tăng lên theo thời gian mà chưa chắc mang lại hiệu quả sử dụng tương ứng.

Vậy làm thế nào để giảm chi phí lưu trữ mà vẫn giữ được dữ liệu khi cần? Một giải pháp mình tìm hiểu được là kết hợp Amazon S3 Storage Classes với S3 Lifecycle Rules để tự động phân tầng dữ liệu.

### 1. Chọn Storage Class phù hợp với tần suất truy cập

Thay vì lưu tất cả dữ liệu trong S3 Standard, bạn có thể lựa chọn Storage Class dựa trên mức độ thường xuyên cần sử dụng dữ liệu:

- **S3 Standard:** Phù hợp với dữ liệu được truy cập thường xuyên, chẳng hạn file đang được ứng dụng sử dụng hoặc dữ liệu mới được tải lên.
- **S3 Standard-IA (Infrequent Access):** Dành cho dữ liệu ít được truy cập nhưng vẫn cần khả năng lấy dữ liệu nhanh khi cần. Lớp này có phí truy xuất và thời gian lưu trữ tối thiểu 30 ngày.
- **S3 Glacier Flexible Retrieval:** Phù hợp với dữ liệu lưu trữ dài hạn, ít khi cần sử dụng. Khi muốn truy cập, cần thực hiện Restore để khôi phục dữ liệu tạm thời.
- **S3 Glacier Deep Archive:** Phù hợp với dữ liệu cần lưu trữ rất lâu và hiếm khi truy cập, chẳng hạn dữ liệu backup hoặc hồ sơ lưu trữ dài hạn.

Điểm quan trọng là không nên chọn Storage Class chỉ dựa trên giá lưu trữ mỗi GB. Bạn cũng cần xem xét tần suất truy xuất và thời gian có thể chấp nhận để lấy lại dữ liệu.

### 2. Tự động hóa quá trình chuyển đổi bằng S3 Lifecycle Rules

Một tính năng mình thấy khá hữu ích là S3 Lifecycle, cho phép thiết lập các quy tắc để Amazon S3 tự động chuyển đổi hoặc xóa object theo thời gian.

Có hai hành động chính:

- **Transition Actions:** Tự động chuyển object sang Storage Class khác khi đạt đến thời gian được thiết lập.
- **Expiration Actions:** Tự động xóa object khi hết thời hạn lưu trữ theo quy tắc.

Ví dụ, với một hệ thống thường xuyên tạo file log, bạn có thể thiết lập chiến lược như sau:

- **Ngày 0–30:** Lưu dữ liệu trong S3 Standard để phục vụ việc truy cập thường xuyên.
- **Sau 30 ngày:** Chuyển sang S3 Standard-IA khi dữ liệu ít được sử dụng hơn.
- **Sau 120 ngày kể từ ngày tạo object:** Chuyển sang S3 Glacier Flexible Retrieval để lưu trữ dài hạn.
- **Sau 365 ngày kể từ ngày tạo object:** Xóa dữ liệu nếu đã hết thời hạn lưu trữ theo chính sách của hệ thống.

*Lưu ý: Các mốc ngày trong ví dụ được tính từ ngày tạo object, không phải từ thời điểm hoàn thành lần chuyển đổi trước đó.*

![Quy trình S3 Lifecycle: S3 Standard, S3 Standard-IA, S3 Glacier Flexible Retrieval, Expiration](/Internship-Report/images/s3_lifecycle_infographic.png)

### 3. Những chi phí cần lưu ý khi sử dụng Lifecycle

Một sai lầm mình nhận thấy khi tìm hiểu về tối ưu chi phí S3 là cho rằng cứ chuyển dữ liệu sang Storage Class có giá lưu trữ thấp hơn thì chắc chắn sẽ tiết kiệm được tiền.

Thực tế, có một số khoản phí cần cân nhắc:

- **Transition Request Cost:** Mỗi object được chuyển sang Storage Class khác thông qua Lifecycle đều có thể phát sinh phí request. Nếu có hàng triệu file nhỏ, tổng chi phí này có thể đáng kể.
- **Retrieval Cost:** S3 Standard-IA có phí truy xuất dữ liệu. Với Glacier Flexible Retrieval, việc khôi phục dữ liệu cũng phát sinh chi phí và thời gian chờ.
- **Minimum Storage Duration:** Standard-IA có thời gian lưu trữ tối thiểu 30 ngày, Glacier Flexible Retrieval là 90 ngày. Nếu xóa hoặc chuyển object trước thời hạn này, có thể phát sinh phí cho phần thời gian còn lại.
- **Small Object Overhead:** Theo mặc định hiện tại, S3 Lifecycle không chuyển các object nhỏ hơn 128 KB sang Storage Class khác. Ngoài ra, mỗi object được lưu trong Glacier Flexible Retrieval có thêm 40 KB metadata được tính phí lưu trữ.

Vì vậy, với hệ thống có nhiều file log nhỏ, đôi khi việc gộp các file thành những object lớn hơn trước khi lưu trữ sẽ hợp lý hơn.

### 4. Kiểm chứng bằng một bài lab nhỏ

Để hiểu rõ hơn cách hoạt động của S3 Lifecycle, mình dự định thực hiện một thử nghiệm với các bước sau:

1. Tạo một S3 bucket riêng cho bài lab và upload một số file log mẫu vào prefix `logs/`.
2. Truy cập mục Management → Lifecycle rules và tạo một quy tắc chỉ áp dụng cho prefix `logs/`.
3. Thiết lập các Transition Actions để chuyển dữ liệu sang S3 Standard-IA và S3 Glacier Flexible Retrieval theo các mốc thời gian đã xác định.
4. Thiết lập Expiration Action để xóa dữ liệu sau 365 ngày nếu phù hợp với chính sách lưu trữ.
5. Kiểm tra cấu hình Lifecycle Rule, Storage Class của các object và theo dõi quá trình chuyển đổi khi object đủ điều kiện.
6. Sử dụng AWS Pricing Calculator để ước tính và so sánh chi phí giữa phương án lưu toàn bộ dữ liệu trong S3 Standard với phương án phân tầng dữ liệu.

Đối với bucket bật Versioning, cần kiểm tra thêm quy tắc quản lý các phiên bản cũ (Noncurrent Versions), vì việc xóa phiên bản hiện tại không đồng nghĩa với việc tất cả dữ liệu cũ đã bị xóa vĩnh viễn.

### Tóm lại

Tối ưu chi phí Amazon S3 không đơn giản là chuyển toàn bộ dữ liệu sang Storage Class rẻ nhất, mà là lưu đúng loại dữ liệu vào đúng Storage Class theo nhu cầu sử dụng thực tế. Việc kết hợp S3 Lifecycle Rules giúp tự động hóa quá trình phân tầng và quản lý thời hạn lưu trữ, từ đó hạn chế chi phí phát sinh do giữ dữ liệu không cần thiết trong lớp lưu trữ có đơn giá cao.

Theo mình, đây là một giải pháp đáng cân nhắc đối với các dự án vừa và nhỏ thường xuyên phát sinh log, báo cáo hoặc dữ liệu backup. Chỉ cần xác định rõ tần suất truy cập và chính sách lưu trữ, chúng ta đã có thể xây dựng một chiến lược quản lý dữ liệu hiệu quả hơn mà không cần thay đổi quá nhiều trong ứng dụng.

**Nguồn tham khảo:**

1. AWS Documentation, [Understanding and managing Amazon S3 storage classes](https://docs.aws.amazon.com/AmazonS3/latest/userguide/storage-class-intro.html)
2. AWS Documentation, [Transitioning objects using Amazon S3 Lifecycle](https://docs.aws.amazon.com/AmazonS3/latest/userguide/lifecycle-transition-general-considerations.html)
3. AWS Documentation, [Lifecycle configuration elements](https://docs.aws.amazon.com/AmazonS3/latest/userguide/intro-lifecycle-rules.html)
4. AWS Documentation, [Troubleshooting Amazon S3 Lifecycle issues](https://docs.aws.amazon.com/AmazonS3/latest/userguide/troubleshoot-lifecycle.html)
5. AWS, [Amazon S3 Pricing](https://aws.amazon.com/s3/pricing/)
6. AWS, [AWS Pricing Calculator](https://calculator.aws/)

#AWS #AmazonS3 #CostOptimization #S3Lifecycle #CloudComputing #FCAJ #AWSStudyGroup
