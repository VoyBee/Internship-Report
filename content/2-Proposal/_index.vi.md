---
title: "Bản đề xuất"
date: 2026-11-28
weight: 1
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

![Kiến trúc RoomLedger trên AWS](/Internship-Report/images/2-Proposal/architecture-vi.png)

CloudFront là cửa vào duy nhất của web: bucket S3 riêng tư chỉ cho CloudFront đọc qua OAC, đường dẫn `/api/*` chuyển sang API Gateway (không cache, giữ nguyên Authorization). API Gateway dùng Cognito authorizer cho cả hai User Pool, chỉ endpoint kiểm tra sức khỏe và xem lời mời cần không token, và được gắn AWS WAF Regional. Lambda `api` chạy trong VPC (hai private subnet, không NAT, không Internet Gateway), đăng nhập RDS PostgreSQL 16 bằng IAM token.

Ảnh được tải trực tiếp lên bucket incoming bằng presigned URL có chứa SHA-256, S3 kiểm checksum khi nhận. Sự kiện nghiệp vụ đi qua bucket outbox và EventBridge: `photo-ingest` đẩy ảnh vào hàng đợi SQS cho `photo-derive` (chuyển HEIC sang JPEG, tạo thumbnail, xóa GPS). Khi biên bản bị khóa, Lambda `evidence-seal` kiểm SHA-256, chép ảnh sang bucket evidence (Object Lock, versioning, KMS) rồi kiểm lại. Ảnh đồng hồ đi qua Step Functions: `meter-prepare`, `read-document` (gọi Bedrock Converse với Claude Haiku 5.5 qua inference profile `au.*`), `meter-persist`. Lambda `notify` gửi email qua SES. CloudTrail ghi data events của bucket evidence, GuardDuty phát hiện bất thường, CloudWatch thu thập log và báo động, AWS Budgets kiểm soát chi phí. Toàn bộ chạy ở ap-southeast-2. Chi tiết xem mục 5.2.

### 5. Kế hoạch và timeline thực hiện

Các mốc dưới đây lấy từ tên migration và ghi chú cập nhật trong mã nguồn.

| Giai đoạn | Đầu ra | Mốc |
| --- | --- | --- |
| Lược đồ dữ liệu | Migration khởi tạo | 06/11 |
| Biên bản nhận phòng | Mở biên bản, tải ảnh, xóa ảnh trước khi khóa, xác nhận và khóa | 08/11 – 11/11 |
| Chỉ số điện nước đầu kỳ | Hai bên nhập chỉ số khi nhận phòng | 10/11 |
| Giám sát | ObservabilityStack: dashboard và báo động | 17/11 |
| Kết thúc hợp đồng, thanh toán nhà trọ | Hợp đồng ACTIVE, MOVING_OUT, SETTLED; thông tin thanh toán của nhà trọ | 26/11 |
| AI đọc đồng hồ và thông báo | AiStack, Lambda notify; ngày 29/11 đổi model sang Claude Haiku 5.5, siết prompt và luôn đưa kết quả bằng 0 sang bước duyệt | 27/11 – 29/11, chưa chạy thật do chờ quyền model Bedrock và xác minh SES |
| Minh chứng thanh toán và hiện trạng đầu kỳ | Minh chứng thanh toán hóa đơn, ảnh và chỉ số đầu kỳ của hợp đồng (migration `Md10_InvoicePaymentProof`, `Md11_TenancyOpeningPhotos`) | 28/11 – 29/11 |
| Triển khai AWS | 8 stack `roomledger-dev-*` đã deploy: network, data, auth, observability (20/11), security, storage (22/11), workflow (23/11), api (26/11); các stack được cập nhật lại ngày 27/11 | 20/11 – 27/11 |
| Kiểm thử và hoàn thiện | Kịch bản K1–K8, demo, báo cáo | 30/11 – 14/12 (kế hoạch) |

### 6. Bảng dự toán ngân sách và chi phí (Cost Estimation)

Dự toán dựa trên cấu hình khai báo trong mã hạ tầng (AWS CDK) của nhóm. Region ap-southeast-2, đơn vị USD, chưa thuế. Stage `dev` dùng RDS một AZ và endpoint một AZ; stage `prod` dùng Multi-AZ nên chi phí cao hơn.

| Hạng mục | Cấu hình theo mã nguồn | Cách tính phí |
| --- | --- | --- |
| RDS PostgreSQL 16 | db.t4g.micro, 20 GB; một AZ ở dev, Multi-AZ ở prod; sao lưu giữ 1 ngày (dev), 7 ngày (prod) | Theo giờ chạy và dung lượng lưu |
| Interface VPC endpoint (Cognito) | 1 endpoint; 1 AZ ở dev, 2 AZ ở prod. Không dùng NAT Gateway; S3 dùng Gateway endpoint | Theo giờ mỗi AZ và GB dữ liệu xử lý |
| AWS WAF Regional | 1 Web ACL, 5 rule, gắn API Gateway | Theo Web ACL, số rule và số request |
| API Gateway (REST) và Lambda | Lambda .NET 8, bộ nhớ 256 – 1536 MB; hạn mức đồng thời của tài khoản là 10 | Theo số request và thời gian chạy |
| Step Functions Standard và Bedrock (Claude Haiku 5.5) | Mỗi ảnh tải lên đi qua 3 – 4 chuyển trạng thái; mỗi ảnh đồng hồ gọi Bedrock một lần (ảnh thu về cạnh dài 1568 px) | Theo số chuyển trạng thái và số token |
| S3 và CloudFront | Bucket incoming, outbox, evidence (Object Lock, KMS), derived; bucket web và CloudFront (PriceClass_100) ở EdgeStack | Theo dung lượng, request và dữ liệu truyền ra |
| KMS và Secrets Manager | 1 khóa KMS cho bucket evidence; 1 secret mật khẩu master của RDS | Theo khóa và theo secret mỗi tháng |
| CloudWatch | 14 báo động ở ObservabilityStack và WorkflowStack (thêm 2 của AiStack), 1 dashboard; log giữ 30 ngày (dev), 90 ngày (prod) | 10 báo động đầu miễn phí, phần vượt tính phí; dashboard nằm trong 3 dashboard miễn phí |
| CloudTrail và GuardDuty | CloudTrail ghi data events của bucket evidence; GuardDuty bật thêm S3 data events | Theo số sự kiện ghi và lượng dữ liệu phân tích |
| SQS, EventBridge, SNS, Parameter Store (Standard), SES | Hàng đợi ảnh và DLQ, rule từ sự kiện S3, topic báo động, 3 tham số cấu hình AI, email thông báo | Theo mô tả của nhóm: gần như 0 ở quy mô vài chục người dùng |
| AWS Budgets | Hạn mức mặc định 100 USD mỗi tháng | Hai ngân sách đầu tiên của tài khoản miễn phí |
| **Tổng chi phí ước tính mỗi tháng (AWS Pricing Calculator)** | Nhập các thông số trên vào AWS Pricing Calculator | **[CẦN ĐIỀN]** |

AWS Budgets cảnh báo khi chi thực tế đạt 20%, 50%, 80% hạn mức và khi dự báo vượt 100%. Chi phí cố định theo giờ lớn nhất là RDS, Interface VPC endpoint và WAF, nên stage dev nên được hủy bằng `cdk destroy` khi không dùng. Step Functions và Bedrock tăng theo số ảnh tải lên; nhóm ghi nhận hai khoản này là ước lượng, chưa đo thực tế. AiStack và EdgeStack chưa được deploy ở stage dev, nên chi phí của Bedrock, SES và CloudFront chưa phát sinh. Chưa tính: truyền dữ liệu ra Internet với lượng lớn, tên miền riêng và gói hỗ trợ trả phí.

### 7. Rủi ro và phương án giảm thiểu

| Rủi ro | Ảnh hưởng | Phương án giảm thiểu |
| --- | --- | --- |
| Tài khoản chưa được dùng model Bedrock, hoặc SCP chặn ap-southeast-4 mà inference profile `au.*` định tuyến tới | Luồng AI không chạy | Gửi form use-case Anthropic, nhờ mentor mở region hoặc đổi profile; khi AI lỗi, chỉ số chuyển sang NEEDS_REVIEW để chủ nhà nhập tay |
| SES còn ở chế độ sandbox | Chỉ gửi được tới địa chỉ đã xác minh | Xác minh người gửi và người nhận thử, xin rời sandbox khi cần |
| Chính sách tổ chức chặn các region khác | Không đặt được WAF cho CloudFront | Cố định ap-southeast-2, WAF chỉ gắn API Gateway |
| Giới hạn đồng thời của Lambda trong tài khoản là 10 | Không đặt được reserved concurrency | Dùng hạn mức mặc định cho đến khi được nâng |
| EF Core hoặc Npgsql tự nâng lên 9.x | Lỗi chạy khó phát hiện vì vẫn cài được trên net8.0 | Script `verify-toolchain.sh` kiểm tra, cố định 8.x |
| Quyền triển khai quá rộng (cfn-exec-role mặc định của CDK) | Phạm vi ảnh hưởng lớn khi lộ token | Chỉ nhánh develop và main lấy được token OIDC, CODEOWNERS cho thư mục hạ tầng, bật branch protection ở repo |
| Tài nguyên Retain (bucket evidence, khóa KMS) | Tiếp tục tính phí sau khi xóa stack | Kiểm kê và dọn thủ công, xem mục 5.5 |
| Lỗi phân quyền giữa các chủ nhà hoặc người thuê | Lộ dữ liệu | Kiểm tra theo từng bản ghi ở API, kịch bản kiểm thử K5 và K6 |
