---
title: "Các bước triển khai thực hành"
date: 2026-11-28
weight: 3
chapter: false
pre: " <b> 5.3. </b> "
---

Các lệnh dưới đây viết cho **PowerShell** trên Windows. Thay các giá trị trong dấu `<...>` bằng giá trị của bạn.

{{% notice warning %}}
Không đưa ID tài khoản AWS, ARN hay email thật vào ảnh chụp màn hình hoặc nội dung đăng công khai.
{{% /notice %}}

## Bước 1. Lấy mã nguồn và thiết lập biến

```powershell
git clone https://github.com/TuanRus/<repo>.git roomledger
cd roomledger
git checkout develop

$env:AWS_REGION = "ap-southeast-2"
$ACCOUNT = (aws sts get-caller-identity --query Account --output text)
$env:CDK_DEFAULT_ACCOUNT = $ACCOUNT
$env:CDK_DEFAULT_REGION = "ap-southeast-2"
```

Tùy chọn: kiểm tra bộ công cụ bằng `bash scripts/verify-toolchain.sh` (cần Git Bash). Kết quả đúng kết thúc bằng dòng `T0 RESULT: GREEN`.

## Bước 2. Bootstrap CDK (một lần cho mỗi tài khoản và region)

```powershell
cdk bootstrap aws://${ACCOUNT}/ap-southeast-2
```

Lệnh này tạo các role bootstrap của CDK, trong đó có `deploy-role`, `file-publishing-role` và `lookup-role` mà role GitHub OIDC sẽ được phép assume.

## Bước 3. Tạo OIDC provider của GitHub (một lần cho cả tài khoản)

Mỗi tài khoản chỉ có **một** provider cho URL của GitHub. Kiểm tra trước, chỉ tạo nếu chưa có:

```powershell
aws iam list-open-id-connect-providers
aws iam create-open-id-connect-provider --url https://token.actions.githubusercontent.com --client-id-list sts.amazonaws.com
```

SecurityStack **tham chiếu** provider có sẵn chứ không tự tạo, nên provider phải tồn tại trước khi deploy.

## Bước 4. Chuẩn bị thư mục giả cho gói Lambda

Chương trình CDK kiểm tra gói Lambda tồn tại ngay khi synth. Vì workshop chỉ dựng hai stack không có Lambda, ta trỏ tới một thư mục trống:

```powershell
$EMPTY = "$HOME\rl-empty-assets"
New-Item -ItemType Directory -Force $EMPTY | Out-Null
cd src\infra\RoomLedger.Cdk
```

## Bước 5. Deploy StorageStack

```powershell
cdk deploy roomledger-dev-storage -c stage=dev -c functionsAsset=$EMPTY -c apiAsset=$EMPTY
```

CDK hiện bảng thay đổi IAM và chính sách. **Đọc kỹ** (chính sách khóa KMS, bucket policy), rồi gõ `y`. Kết quả cuối có các output `EvidenceBucket`, `EvidenceKeyArn`, `IncomingBucket`, `OutboxBucket`, `DerivedBucket`.

**[CẦN CHÈN ẢNH]** Màn hình deploy thành công, che ID tài khoản.

## Bước 6. Deploy SecurityStack

```powershell
cdk deploy roomledger-dev-security -c stage=dev -c functionsAsset=$EMPTY -c apiAsset=$EMPTY -c githubRepo=<owner>/<repo> -c monthlyBudgetUsd=20 -c budgetAlertEmail=<email-của-bạn>
```

- `githubRepo`: repo của bạn, role OIDC chỉ tin token của đúng repo này.
- `monthlyBudgetUsd`: hạn mức ngân sách tháng cho tài khoản thử (mặc định 100 USD).
- `budgetAlertEmail`: nhận cảnh báo ngân sách. Không ghi email vào code.
- Nếu tài khoản **đã bật GuardDuty**, thêm `-c createGuardDutyDetector=false` (mỗi region chỉ có một detector).

## Bước 7. Kiểm tra role OIDC

```powershell
aws iam get-role --role-name roomledger-dev-github-deploy --query Role.AssumeRolePolicyDocument
aws iam list-role-policies --role-name roomledger-dev-github-deploy
aws iam list-attached-role-policies --role-name roomledger-dev-github-deploy
```

Điều cần thấy: điều kiện `aud` là `sts.amazonaws.com`, điều kiện `sub` đúng dạng `repo:<owner>/<repo>:ref:refs/heads/develop` (không có ký tự đại diện), có đúng **một policy nội tuyến** và **không có policy gắn kèm**.

Thử assume trực tiếp (kẻ tấn công có tài khoản AWS nhưng không có token GitHub):

```powershell
aws sts assume-role --role-arn "arn:aws:iam::${ACCOUNT}:role/roomledger-dev-github-deploy" --role-session-name lab
```

Kết quả mong đợi: **AccessDenied**, vì role chỉ chấp nhận `AssumeRoleWithWebIdentity` từ GitHub.

## Bước 8. Thử phá bằng chứng trong bucket evidence

```powershell
$EVID = "roomledger-dev-evidence-${ACCOUNT}"
"evidence lab" | Set-Content -Encoding ascii k3.txt

# Tải lên kèm checksum SHA-256, lấy VersionId
$VER = (aws s3api put-object --bucket $EVID --key lab/k3.txt --body k3.txt --checksum-algorithm SHA256 --query VersionId --output text)

# Xem khóa lưu giữ của phiên bản này
aws s3api get-object-retention --bucket $EVID --key lab/k3.txt --version-id $VER
```

Kết quả: chế độ `GOVERNANCE` và một `RetainUntilDate`.

| Thử nghiệm | Lệnh | Kết quả mong đợi |
|---|---|---|
| A. Xóa đúng phiên bản | `aws s3api delete-object --bucket $EVID --key lab/k3.txt --version-id $VER` | **AccessDenied** do Object Lock |
| B. Xóa không kèm phiên bản | `aws s3api delete-object --bucket $EVID --key lab/k3.txt` | Thành công nhưng chỉ tạo **delete marker**, phiên bản gốc vẫn còn |
| C. Tải lên sai checksum | xem lệnh dưới | **BadDigest** |

Kiểm tra thử nghiệm B:

```powershell
aws s3api list-object-versions --bucket $EVID --prefix lab/k3.txt
```

Phiên bản gốc vẫn nằm trong danh sách `Versions` và delete marker nằm trong `DeleteMarkers`. Nội dung bằng chứng không mất.

Thử nghiệm C (checksum cố ý sai, giá trị này là 32 byte số 0 mã hóa base64):

```powershell
aws s3api put-object --bucket $EVID --key lab/bad.txt --body k3.txt --checksum-sha256 "AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA="
```

**Thử nghiệm mở rộng (D): chế độ Governance có bị vượt qua không?** Chạy bằng tài khoản quản trị:

```powershell
aws s3api delete-object --bucket $EVID --key lab/k3.txt --version-id $VER --bypass-governance-retention
```

Dự kiến thành công nếu danh tính của bạn có quyền `s3:BypassGovernanceRetention` (AdministratorAccess có quyền này). Hãy ghi lại kết quả thực tế. Đây là lý do mục [5.4](../5.4-security/) nêu hạn chế của chế độ Governance.

Kết quả chạy thực tế ngày 29/11/2026 trên môi trường dev:

| Thử nghiệm | Kết quả thực tế |
|---|---|
| Khóa lưu giữ của phiên bản vừa tải lên | `GOVERNANCE`, `RetainUntilDate` là 30/11/2026 04:14 UTC, tức đúng một ngày sau khi tải lên (dev đặt lưu giữ 1 ngày) |
| A. Xóa đúng phiên bản | `AccessDenied`: *Access Denied because object protected by object lock* |
| B. Xóa không kèm phiên bản | Thành công, trả về `DeleteMarker: true`. `list-object-versions` vẫn thấy phiên bản gốc (`IsLatest: false`) và delete marker (`IsLatest: true`) |
| C. Tải lên sai checksum | `BadDigest`: *The SHA256 you specified did not match the calculated checksum* |
| D. Xóa bằng `--bypass-governance-retention` (phiên quản trị) | **Thành công**: phiên bản bị khóa đã bị xóa vĩnh viễn (trả về đúng `VersionId` của phiên bản đó). Xác nhận hạn chế của chế độ Governance |

**[CẦN CHÈN ẢNH]** Màn hình kết quả A, B, C, D (che ID tài khoản và Owner ID).

## Bước 9. Kiểm tra CloudTrail ghi lại các thao tác

CloudTrail giao log sau khoảng vài phút. Lệnh `aws cloudtrail lookup-events` **không** trả về data events của S3, nên ta đọc trực tiếp từ bucket log:

```powershell
$LOGS = "roomledger-dev-trail-logs-${ACCOUNT}"
$K = "AWSLogs/${ACCOUNT}/CloudTrail/ap-southeast-2/<năm>/<tháng>/<ngày>/"
aws s3 ls "s3://$LOGS/$K" | Select-Object -Last 6
mkdir trail -Force | Out-Null
aws s3 cp "s3://$LOGS/${K}<tên-file-.json.gz>" trail\a.gz   # lặp lại cho từng file cần đọc
```

Đọc các file đã tải và chỉ in các trường an toàn (giờ, sự kiện, mã lỗi, khóa object):

```powershell
$rows = foreach ($f in Get-ChildItem trail\*.gz) {
    $in  = [System.IO.File]::OpenRead($f.FullName)
    $gz  = New-Object System.IO.Compression.GzipStream($in, [System.IO.Compression.CompressionMode]::Decompress)
    $sr  = New-Object System.IO.StreamReader($gz)
    $json = $sr.ReadToEnd() | ConvertFrom-Json
    $sr.Close(); $gz.Close(); $in.Close()
    foreach ($r in $json.Records) {
        if ($r.eventSource -eq "s3.amazonaws.com") {
            [pscustomobject]@{
                Time  = $r.eventTime
                Event = $r.eventName
                Error = if ($r.errorCode) { $r.errorCode } else { "-" }
                Key   = $r.requestParameters.key
            }
        }
    }
}
$rows | Sort-Object Time | Format-Table -AutoSize
```

Trong nội dung, tìm các sự kiện `PutObject` và `DeleteObject` của bucket evidence. Những lần thử xóa bị chặn có trường `errorCode` là `AccessDenied`.

Kết quả đọc log thực tế ngày 29/11/2026 (giờ UTC, chỉ lấy các trường an toàn):

| Giờ | Sự kiện | Mã lỗi | Khóa |
|---|---|---|---|
| 04:14:11 | `PutObject` | không | `lab/k3.txt` |
| 04:14:16 | `GetObjectLockRetention` | không | `lab/k3.txt` |
| 04:14:21 | `DeleteObject` (đúng phiên bản) | **`AccessDenied`** | `lab/k3.txt` |
| 04:14:26 | `DeleteObject` (không kèm phiên bản) | không | `lab/k3.txt` |
| 04:14:31 | `ListObjectVersions` | không | |
| 04:14:40 | `PutObject` (sai checksum) | **`BadDigest`** | `lab/bad.txt` |
| 04:25:33 | `DeleteObject` (bài D, bypass Governance) | không | `lab/k3.txt` |

Mỗi thao tác của bốn bài thử đều có dấu vết, trong đó có lần xóa bị chặn và lần xóa bằng bypass. Lần bypass không có mã lỗi, khớp với kết quả thành công ở bài D.

Kiểm tra log không bị sửa:

```powershell
$TRAIL = (aws cloudtrail get-trail --name roomledger-dev-trail --region ap-southeast-2 --query Trail.TrailARN --output text)
aws cloudtrail validate-logs --trail-arn $TRAIL --start-time <giờ-UTC-trước-khi-làm-bước-8> --region ap-southeast-2
```

Kết quả `validate-logs` ngày 29/11/2026, kiểm tra từ 03:50 UTC: cho khoảng 03:50–04:59 UTC có **2/2 file digest hợp lệ và 15/15 file log hợp lệ**, bao phủ toàn bộ thời gian chạy bốn bài thử. Phần log sau 05:00 UTC chưa có digest ở thời điểm chạy lệnh.

## Bước 10. Kiểm tra GuardDuty và Budgets

```powershell
aws guardduty list-detectors
aws budgets describe-budgets --account-id $ACCOUNT --query "Budgets[].BudgetName"
```

Cần thấy một detector (S3 Protection bật) và ngân sách `roomledger-dev-monthly`.

## Bước 11. Chạy bộ test CDK

```powershell
cd ..\..\..
dotnet test src\infra\RoomLedger.Cdk.Tests --filter "FullyQualifiedName~SecurityStackTests"
dotnet test src\infra\RoomLedger.Cdk.Tests
```

Lần chạy đầu chậm vì jsii khởi động. Các test này **không cần AWS**: chúng kiểm tra mẫu CloudFormation do CDK sinh ra. Xem thêm ở [mục 5.5](../5.5-validation/).
