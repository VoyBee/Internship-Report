---
title: "Kiến trúc và luồng dữ liệu"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 5.2. </b> "
---

# Kiến trúc và luồng dữ liệu

### Sơ đồ kiến trúc RoomLedger

**[CẦN CHÈN SƠ ĐỒ KIẾN TRÚC]** `![Kiến trúc RoomLedger trên AWS](/Internship-Report/images/5-Workshop/5.2-Architecture/architecture-vi.png)`

Hệ thống chạy hoàn toàn ở ap-southeast-2. Workshop chỉ dựng hai stack Storage và Security; các stack còn lại (Network, Data, Auth, Api, Workflow, Observability, Ai, Edge) được nêu ra để thấy phần bằng chứng nằm ở đâu trong tổng thể.

### Luồng bằng chứng

**[CẦN CHÈN SƠ ĐỒ]** `![Luồng bằng chứng RoomLedger](/Internship-Report/images/5-Workshop/5.2-Architecture/evidence-flow-vi.png)`

1. Trình duyệt tính SHA-256 của ảnh (base64, đúng 32 byte) và gửi cho API khi xin tải lên.
2. API kiểm tra giá trị này rồi cấp presigned URL PUT, trong đó `x-amz-checksum-sha256` nằm trong chữ ký. S3 từ chối ngay file có checksum không khớp.
3. Ảnh nằm ở bucket incoming (xóa sau 7 ngày). `photo-ingest` đưa ảnh vào hàng đợi SQS cho `photo-derive`, Lambda này tạo bản xem trước (HEIC sang JPEG, thumbnail, xóa GPS) cho bucket derived.
4. Khi cả hai bên xác nhận, biên bản bị khóa và `evidence-seal` kiểm SHA-256 của ảnh gốc, chép sang bucket evidence (Object Lock, versioning, KMS), rồi kiểm lại SHA-256 của bản trong evidence.
5. Nếu có ảnh sai hash, ảnh không được niêm phong và hệ thống ghi sự kiện kiểm toán `EvidenceHashMismatch`.
6. CloudTrail ghi lại mọi thao tác đọc, ghi, xóa trên bucket evidence; GuardDuty theo dõi truy cập bất thường.

### Luồng đọc đồng hồ bằng AI

- Ảnh đồng hồ kích hoạt một Step Functions state machine qua EventBridge.
- Các bước: `meter-prepare`, `read-document` (gọi Bedrock Converse với Claude Haiku 5.5 qua inference profile `au.*`, thử lại 2 lần), `meter-persist` (ghi RDS, thử lại 3 lần, báo chủ nhà).
- Kết quả AI bằng 0 luôn chuyển sang bước duyệt; khi AI lỗi, chỉ số chuyển sang `NEEDS_REVIEW` để chủ nhà nhập tay.
- Lambda `notify` gửi email qua SES.
- AiStack chưa được triển khai trong môi trường dev của nhóm, nên luồng này chưa chạy thật.

### Tài nguyên của StorageStack

| Bucket | Mục đích | Cấu hình chính |
| --- | --- | --- |
| incoming | Ảnh vừa tải lên | Xóa sau 7 ngày, bật EventBridge, CORS cho phép PUT |
| outbox | Sự kiện giữa các Lambda | Xóa sau 7 ngày, bật EventBridge |
| evidence | Bằng chứng đã khóa | Versioning, Object Lock Governance (dev 1 ngày, các stage khác 365 ngày), SSE-KMS, RETAIN |
| derived | Bản xem trước | Cấu hình mặc định |

Mọi bucket chặn truy cập công khai, bắt buộc TLS và tắt ACL. Khóa KMS xoay hằng năm, luôn RETAIN và chỉ cho principal trong tài khoản dùng qua S3.

### Tài nguyên của SecurityStack

| Thành phần | Cấu hình chính |
| --- | --- |
| Role `roomledger-{stage}-github-deploy` | Chỉ nhận token OIDC đúng repo và nhánh, phiên tối đa 1 giờ, chỉ được assume 3 role bootstrap của CDK |
| CloudTrail | Một region, S3 data events (đọc và ghi) của bucket evidence, bật xác thực file log |
| Bucket log CloudTrail | Riêng, chặn công khai, bắt buộc TLS, xóa sau 90 ngày |
| GuardDuty | Detector kèm S3 Protection |
| AWS Budgets | Ngân sách tháng, cảnh báo 20%, 50%, 80% (chi thực tế) và 100% (dự báo) qua SNS |

Tên tài nguyên theo mẫu `roomledger-{stage}-{tên}`; bucket có hậu tố là ID tài khoản, ví dụ `roomledger-dev-evidence-<ACCOUNT_ID>`.

### Luồng triển khai

Mỗi PR đụng hạ tầng chạy build, test CDK và `cdk synth` trong GitHub Actions. Khi push vào `develop` hoặc `main`, bước deploy dùng role OIDC `roomledger-{stage}-github-deploy` và chạy `cdk deploy --all`; không có khóa AWS nào lưu trong GitHub. Bước deploy chỉ chạy khi repo đã có biến `AWS_DEPLOY_ROLE_ARN_DEV` (nhánh develop) hoặc `AWS_DEPLOY_ROLE_ARN_DEMO` (nhánh main). Role OIDC chỉ được assume ba role bootstrap của CDK, còn quyền thực tế khi CloudFormation chạy nằm ở `cfn-exec-role` (xem giới hạn ở mục 5.4).

### Phương án phát triển

- Thêm câu `Deny` cho quyền `s3:BypassGovernanceRetention` vào bucket policy của evidence, hoặc dùng chế độ Compliance ở môi trường thật.
- Gắn WAF cho Cognito User Pool để che luồng đăng nhập.
- Tự động hóa bộ kịch bản K1–K8 và chạy trong CI.
- Thêm người nhận cho SNS topic cảnh báo.
