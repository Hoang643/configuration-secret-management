# Configuration and Secret Management Following the 12-Factor with Parameter Store

Đồ án môn Cloud Computing đợt 2 – HK1 2026–2027 (GVHD: Huỳnh Xuân Phụng). Sinh viên thực hiện cá nhân: Đàm Đức Hoàng – 24110215.

Phase 1: hệ thống quản lý cấu hình và secret tập trung trên AWS Learner Lab, tách cấu hình khỏi source code theo nguyên tắc 12-Factor (Factor III – Config). Dữ liệu cấu hình và secret dùng trong demo là dữ liệu giả lập.

## Phạm vi chức năng

- Cây tham số theo môi trường `/app/{env}/...` (dev, staging, prod) trên SSM Parameter Store.
- Mã hóa tham số nhạy cảm (`SecureString`) bằng AWS KMS.
- Ứng dụng Lambda và ECS đọc cấu hình lúc chạy, có cache để giảm số lần gọi Parameter Store.
- Đổi cấu hình không cần deploy lại ứng dụng.
- Audit thay đổi cấu hình bằng CloudTrail; giám sát cơ bản bằng CloudWatch.

## Công nghệ và kiến trúc dự kiến

AWS Systems Manager Parameter Store, AWS KMS, AWS Lambda, Amazon ECS, AWS CloudTrail, Amazon CloudWatch, IAM (LabRole), VPC, Amazon S3 và một công cụ IaC (xác định ở tuần 3). Ngôn ngữ ứng dụng mẫu dự kiến: Python (boto3).

Luồng xử lý: Quản trị viên tạo hoặc sửa tham số → Parameter Store (SecureString mã hóa bằng KMS) → Lambda / ECS đọc bằng LabRole, lưu cache → CloudTrail ghi lại các API thay đổi tham số.

```mermaid
flowchart LR
    Admin[Quản trị viên] -->|Tạo / sửa tham số| PS[(Parameter Store<br/>/app/env/...)]
    KMS[AWS KMS] -. mã hóa SecureString .-> PS
    L[Lambda] -->|GetParameter + cache| PS
    E[ECS] -->|GetParameter + cache| PS
    IAM[LabRole] -. cấp quyền .-> L
    IAM -. cấp quyền .-> E
    PS -->|API events| CT[CloudTrail]
    Admin -->|API events| CT
```

Sơ đồ ảnh: [docs/architecture/architecture-diagram.png](docs/architecture/architecture-diagram.png)

## Cây Parameter Store

| Thư mục | Nội dung |
|---|---|
| `/app/dev/database/` | host, port, username, password |
| `/app/dev/api/` | base_url, timeout |
| `/app/dev/security/` | jwt_secret |
| `/app/staging/`, `/app/prod/` | cấu trúc tương tự dev |

`String` cho cấu hình thường, `SecureString` (KMS) cho `username`, `password`, `jwt_secret`. Chi tiết: [docs/architecture/parameter-store-design.md](docs/architecture/parameter-store-design.md).

## Cấu trúc dự án

| Thư mục | Nội dung |
|---|---|
| `docs/` | Thiết kế, báo cáo từng tuần, sơ đồ kiến trúc |
| `worklog/` | Worklog từng tuần |
| `evidence/` | Minh chứng thực hiện theo tuần (ảnh có Account ID, Region, thời gian) |
| `infrastructure/` | IaC theo dịch vụ: vpc, s3, kms, parameter-store, iam, cloudtrail, cloudwatch, ecs |
| `application/lambda/` | Lambda mẫu đọc cấu hình có cache (tuần 2) |
| `application/ecs/` | Ứng dụng container mẫu đọc cấu hình có cache (tuần 2) |
| `scripts/` | Script tạo tham số, kiểm thử, dọn dẹp tài nguyên |
| `tests/` | Kịch bản và kết quả kiểm thử |
| `cost/` | Theo dõi chi phí |

Hiện tại (tuần 1) đã có `docs/`, `worklog/`, `evidence/week-1/`; các thư mục còn lại là khung, sẽ được điền ở các tuần sau.

## Thiết lập môi trường

Tuần 1 chưa có mã chạy cục bộ. Làm việc trực tiếp trên AWS Learner Lab:

```
git clone https://github.com/<tai-khoan>/configuration-secret-management.git
cd configuration-secret-management
```

1. Vào AWS Academy → Learner Lab → **Start Lab**, đợi trạng thái xanh rồi mở AWS Console.
2. Chọn Region `us-east-1`.
3. Không commit `.env`, access key hay session token của Learner Lab. `.gitignore` đã chặn các tệp thông tin xác thực phổ biến.

Hướng dẫn chạy ứng dụng mẫu, tạo tham số và deploy sẽ bổ sung ở tuần 2 và tuần 3.

## Kiểm thử

Dự kiến (tuần 4), chưa thực hiện:

- Đọc tham số `String` và `SecureString` từ Lambda và ECS.
- Đổi giá trị tham số, kiểm tra ứng dụng nhận giá trị mới sau khi cache hết hạn mà không deploy lại.
- Kiểm tra sự kiện thay đổi tham số xuất hiện trong CloudTrail.
- Kiểm tra truy cập bị từ chối khi thiếu quyền.

Kết quả sẽ ghi trong `tests/` và `evidence/`.

## Triển khai AWS Learner Lab

- Chỉ sử dụng `us-east-1` hoặc `us-west-2`; dự án dùng `us-east-1`.
- Dùng `LabRole` / `LabInstanceProfile` có sẵn, không tạo IAM user/role.
- EC2 từ nano đến large, tối đa 9 instance và 32 vCPU; EBS tối đa 100 GB (gp2/gp3).
- Gắn tags `Project=ConfigManagement`, `Owner=DamDucHoang` cho mọi tài nguyên; dừng hoặc xóa tài nguyên sau mỗi buổi làm việc; báo cáo chi phí cuối đợt.
- Hiện trạng kiểm tra ngày 12/12/2026: LabRole có 7 policy, chưa xác nhận quyền SSM/KMS (kiểm tra ở tuần 2); VPC mặc định `172.31.0.0/16` với 6 subnet; chưa có bucket S3; CloudTrail chưa có trail riêng (có Event history). Xem [docs/week-1-report.md](docs/week-1-report.md).
- **Chưa triển khai tài nguyên AWS nào ở tuần 1.**

## Làm việc

Dự án thực hiện cá nhân. Mỗi nhóm thay đổi được commit riêng với thông điệp rõ ràng; thay đổi lớn đi qua nhánh riêng rồi merge vào `main`.

## Tiến độ

| Tuần | Nội dung | Trạng thái |
|---|---|---|
| 1 | Nghiên cứu dịch vụ, thiết kế kiến trúc, cây Parameter Store, kiểm tra nền tảng Learner Lab | Hoàn thành – [báo cáo](docs/week-1-report.md) |
| 2 | Triển khai Parameter Store, KMS, Lambda, ECS | Chưa bắt đầu |
| 3 | Tích hợp, bảo mật, CloudWatch, CloudTrail, IaC | Chưa bắt đầu |
| 4 | Kiểm thử tổng thể, tối ưu chi phí, dọn tài nguyên, báo cáo, demo | Chưa bắt đầu |

Worklog ghi thực tế theo từng tuần tại [worklog/](worklog/).

## Hướng mở rộng

Phase 2: phê duyệt thay đổi cấu hình. Phase 3: tự động rollback cấu hình khi lỗi. Nghiên cứu: sự cố do cấu hình và biện pháp phòng ngừa.

## Ghi chú về AI

AI (ChatGPT, Claude) hỗ trợ soạn khung README và báo cáo tuần 1, cây Parameter Store, cấu trúc repository và sơ đồ kiến trúc. Các thao tác kiểm tra trên AWS Learner Lab và ảnh minh chứng do sinh viên thực hiện. Sinh viên đã đọc lại và chịu trách nhiệm giải thích toàn bộ nội dung trước khi nộp.
