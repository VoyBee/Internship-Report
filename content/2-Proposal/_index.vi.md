---
title: "Bản đề xuất"
date: 2026-11-28
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# Bản đề xuất

### 1. Tổng quan bài toán và giải pháp

Biên bản nhận phòng và chỉ số điện nước là hai thứ thường gây tranh chấp giữa chủ nhà trọ và người thuê, vì cả hai đều dựa trên ảnh và con số mà một bên có thể chỉnh sửa về sau. RoomLedger là ứng dụng web quản lý phòng trọ cho ba vai trò (quản trị viên, chủ nhà, người thuê), xây trên các dịch vụ serverless của AWS: CloudFront, API Gateway, Lambda (.NET 8), RDS PostgreSQL, Cognito, S3, Step Functions, Bedrock và SES. Điểm cốt lõi là biên bản nhận phòng có ảnh được khóa bằng S3 Object Lock sau khi hai bên xác nhận, kèm kiểm tra SHA-256 từ lúc tải lên đến lúc niêm phong. Đây là dự án nhóm, có mã nguồn backend (.NET 8), frontend (Angular) và hạ tầng (AWS CDK, C#).

### 2. Mục tiêu và phạm vi

**Mục tiêu:** lưu ảnh biên bản nhận phòng thành bằng chứng không thể sửa hoặc xóa sau khi hai bên xác nhận, ghi chỉ số điện nước kèm ảnh đồng hồ, phát hành hóa đơn minh bạch, và cung cấp nhật ký kiểm toán cùng giám sát cho người vận hành.

**Trong phạm vi (theo các API hiện có):** quản lý nhà trọ và phòng; hợp đồng theo phiên bản, người thuê được mời bằng liên kết và cùng xác nhận điều khoản; biên bản nhận phòng (mở biên bản, tải ảnh, xóa ảnh trước khi khóa, nhập chỉ số điện nước đầu kỳ, xác nhận và khóa); chỉ số điện nước hằng tháng với AI đọc ảnh đồng hồ và chủ nhà xác nhận; hóa đơn (tạo hàng loạt, gửi, khiếu nại, đánh dấu đã thanh toán) và thông tin thanh toán của nhà trọ; kết thúc hợp đồng và chuyển phòng; email thông báo qua SES; CloudTrail, GuardDuty, CloudWatch và AWS Budgets.

**Ngoài phạm vi:** luồng trả phòng cũ (biên bản trả phòng, duyệt khoản trừ cọc, quyết toán, xuất PDF) đã được gỡ khỏi mã nguồn. Xuất PDF biên bản nhận phòng được xếp ở mức mở rộng nếu còn thời gian.

### 3. Vấn đề cần giải quyết

Ảnh nhận phòng dễ bị phản bác là chụp sau, chụp nơi khác hoặc đã chỉnh sửa. Chỉ số điện nước do một bên ghi, bên kia không có căn cứ đối chiếu. Giải pháp lưu ảnh ở dạng chỉ ghi một lần, kiểm tra toàn vẹn bằng SHA-256, ghi vết mọi truy cập và phân quyền theo từng bản ghi.

### 4. Kiến trúc giải pháp sơ bộ

[![Kiến trúc RoomLedger trên AWS](/Internship-Report/images/2-Proposal/architecture-vi.png)](/Internship-Report/images/2-Proposal/architecture-vi.png)

CloudFront là cửa vào duy nhất của web: bucket S3 riêng tư chỉ cho CloudFront đọc qua OAC, đường dẫn `/api/*` chuyển sang API Gateway (không cache, giữ nguyên Authorization). API Gateway dùng Cognito authorizer cho cả hai User Pool, chỉ endpoint kiểm tra sức khỏe và xem lời mời cần không token, và được gắn AWS WAF Regional. Lambda `api` chạy trong VPC (hai private subnet, không NAT, không Internet Gateway), đăng nhập RDS PostgreSQL 16 bằng IAM token.

Ảnh được tải trực tiếp lên bucket incoming bằng presigned URL có chứa SHA-256, S3 kiểm checksum khi nhận. Sự kiện nghiệp vụ đi qua bucket outbox và EventBridge: `photo-ingest` đẩy ảnh vào hàng đợi SQS cho `photo-derive` (chuyển HEIC sang JPEG, tạo thumbnail, xóa GPS). Khi biên bản bị khóa, Lambda `evidence-seal` kiểm SHA-256, chép ảnh sang bucket evidence (Object Lock, versioning, KMS) rồi kiểm lại. Ảnh đồng hồ đi qua Step Functions: `meter-prepare`, `read-document` (gọi Bedrock Converse với Claude Haiku 5.5 qua inference profile `au.*`), `meter-persist`. Lambda `notify` gửi email qua SES. CloudTrail ghi data events của bucket evidence, GuardDuty phát hiện bất thường, CloudWatch thu thập log và báo động, AWS Budgets kiểm soát chi phí. Toàn bộ chạy ở ap-southeast-2. Chi tiết xem mục 5.2.

### 5. Kế hoạch và timeline thực hiện

Các mốc dưới đây lấy từ tên migration và ghi chú cập nhật trong mã nguồn.

| Giai đoạn | Đầu ra | Mốc |
| --- | --- | --- |
| Lược đồ dữ liệu | Migration khởi tạo | 06/11 |
| Biên bản nhận phòng | Mở biên bản, tải ảnh, xóa ảnh trước khi khóa, nhập chỉ số điện nước đầu kỳ, xác nhận và khóa | 08/11 – 11/11 |
| Giám sát | ObservabilityStack: dashboard và báo động | 17/11 |
| Triển khai AWS | 8 stack `roomledger-dev-*` đã deploy: network, data, auth, observability (20/11), security, storage (22/11), workflow (23/11), api (26/11); các stack được cập nhật lại ngày 27/11 | 20/11 – 27/11 |
| Hợp đồng, thanh toán và hiện trạng đầu kỳ | Hợp đồng ACTIVE, MOVING_OUT, SETTLED; thông tin thanh toán của nhà trọ; minh chứng thanh toán hóa đơn, ảnh và chỉ số đầu kỳ của hợp đồng (migration `Md10_InvoicePaymentProof`, `Md11_TenancyOpeningPhotos`) | 26/11 – 29/11 |
| AI đọc đồng hồ và thông báo | AiStack, Lambda notify; ngày 29/11 đổi model sang Claude Haiku 5.5, siết prompt và luôn đưa kết quả bằng 0 sang bước duyệt | 27/11 – 29/11, chưa chạy thật do chờ quyền model Bedrock và xác minh SES |
| Kiểm thử và hoàn thiện | Kịch bản K1–K8, demo, báo cáo | 30/11 – 14/12 (kế hoạch) |

### 6. Bảng dự toán ngân sách và chi phí (Cost Estimation)

Dự toán tính ở Region ap-southeast-2, đơn vị USD, chưa thuế, cho stage `dev` ở quy mô vài chục người dùng. Cấu hình lấy từ mã hạ tầng của nhóm: RDS PostgreSQL db.t4g.micro 20 GB một AZ, một Interface VPC endpoint (Cognito) một AZ, không dùng NAT Gateway, AWS WAF Regional với 1 Web ACL và 5 rule, 14 báo động và 1 dashboard CloudWatch, 1 khóa KMS, 1 secret, các Lambda .NET 8, API Gateway, Step Functions Standard, Bedrock (Claude Haiku 5.5), S3, CloudFront, CloudTrail và GuardDuty. **[CẦN ĐIỀN]** Giả định lượng dùng (số request, số ảnh, số lần gọi AI mỗi tháng).

| Hạng mục | Chi phí mỗi tháng (USD) |
| --- | --- |
| Workload estimate trên AWS Pricing Calculator | **[CẦN ĐIỀN]** |
| Hạn mức AWS Budgets đặt trong hạ tầng (mặc định) | 100 |

AWS Budgets cảnh báo khi chi thực tế đạt 20%, 50%, 80% hạn mức và khi dự báo vượt 100%. Chi phí cố định theo giờ lớn nhất là RDS, Interface VPC endpoint và WAF. Số báo động CloudWatch vượt 10 báo động miễn phí nên có phí. Step Functions Standard tính theo số chuyển trạng thái của mọi ảnh tải lên, Bedrock tính theo mỗi ảnh đồng hồ; nhóm ghi nhận hai khoản này là ước lượng, chưa đo thực tế. Stage prod dùng RDS Multi-AZ và endpoint hai AZ nên đắt hơn. Chưa tính: truyền dữ liệu ra Internet với lượng lớn, tên miền riêng và gói hỗ trợ trả phí.

### 7. Rủi ro và phương án giảm thiểu

| Rủi ro | Ảnh hưởng | Phương án giảm thiểu |
| --- | --- | --- |
| Tài khoản chưa được dùng model Bedrock, hoặc SCP chặn ap-southeast-4 mà inference profile `au.*` định tuyến tới | Luồng AI không chạy | Gửi form use-case Anthropic, nhờ mentor mở region hoặc đổi profile; khi AI lỗi, chỉ số chuyển sang NEEDS_REVIEW để chủ nhà nhập tay |
| SES còn ở chế độ sandbox | Chỉ gửi được tới địa chỉ đã xác minh | Xác minh người gửi và người nhận thử, xin rời sandbox khi cần |
| Giới hạn của tài khoản và tổ chức: chính sách chặn các region khác, giới hạn đồng thời của Lambda là 10 | Không đặt được WAF cho CloudFront và reserved concurrency | Cố định ap-southeast-2, WAF chỉ gắn API Gateway; dùng hạn mức đồng thời mặc định cho đến khi được nâng |
| EF Core hoặc Npgsql tự nâng lên 9.x | Lỗi chạy khó phát hiện vì vẫn cài được trên net8.0 | Script `verify-toolchain.sh` kiểm tra, cố định 8.x |
| Quyền triển khai quá rộng (cfn-exec-role mặc định của CDK) | Phạm vi ảnh hưởng lớn khi lộ token | Chỉ nhánh develop và main lấy được token OIDC, CODEOWNERS cho thư mục hạ tầng, bật branch protection ở repo |
| Tài nguyên Retain (bucket evidence, khóa KMS) | Tiếp tục tính phí sau khi xóa stack | Kiểm kê và dọn thủ công, xem mục 5.5 |
| Lỗi phân quyền giữa các chủ nhà hoặc người thuê | Lộ dữ liệu | Kiểm tra theo từng bản ghi ở API, kịch bản kiểm thử K5 và K6 |
