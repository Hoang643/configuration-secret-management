# Báo cáo Tuần 1 – Configuration and Secret Management Following the 12-Factor with Parameter Store

## 1. Thông tin chung

| Hạng mục | Nội dung |
|---|---|
| Môn học | Cloud Computing đợt 2 – HK1 2026–2027 |
| Đề tài | Configuration and Secret Management Following the 12-Factor with Parameter Store (DevOps & IaC) |
| GVHD | Huỳnh Xuân Phụng |
| Sinh viên | Đàm Đức Hoàng – 24110215 |
| Region | us-east-1 (N. Virginia) |
| GitHub | https://github.com/Hoang643/configuration-secret-management |

## 2. Mục tiêu tuần 1

- Tìm hiểu các dịch vụ AWS của đề tài: Parameter Store, KMS, Lambda, ECS, CloudTrail.
- Tìm hiểu nguyên tắc cấu hình của 12-Factor App.
- Thiết kế kiến trúc, cây tham số `/app/{env}/...` và cấu trúc repo.
- Kiểm tra nền tảng AWS Learner Lab (Region, LabRole, VPC, S3, CloudTrail) và quy tắc đặt Tags.

## 3. Nghiên cứu dịch vụ AWS

| Dịch vụ | Vai trò trong đề tài |
|---|---|
| Systems Manager Parameter Store | Lưu cấu hình tập trung, chia theo môi trường. Có 2 loại chính: `String` và `SecureString` |
| AWS KMS | Mã hóa các tham số `SecureString` |
| AWS Lambda | Ứng dụng serverless đọc cấu hình, có cache |
| Amazon ECS | Ứng dụng container đọc cấu hình, có cache |
| AWS CloudTrail | Ghi lại các API thay đổi tham số để audit |
| IAM (LabRole) | Cấp quyền đọc tham số và giải mã KMS cho Lambda/ECS |
| VPC, S3 | Mạng cho ECS; S3 lưu template IaC và tài liệu nếu cần |

## 4. Nguyên tắc 12-Factor

Đề tài áp dụng **Factor III – Config**: cấu hình thay đổi theo môi trường (địa chỉ DB, API URL, secret...) phải tách khỏi source code. Ứng dụng đọc cấu hình lúc chạy từ Parameter Store, nên đổi cấu hình không cần build hay deploy lại.

## 5. Sơ đồ kiến trúc dự án

### 5.1. Kiến trúc và luồng hoạt động

Mỗi thành phần ghi kèm thư mục tương ứng trong repo.

```mermaid
flowchart LR
    Admin[Quản trị viên] -->|Tạo / sửa tham số| PS[(Parameter Store<br/>/app/env/...<br/><i>infrastructure/parameter-store</i>)]
    KMS[AWS KMS<br/><i>infrastructure/kms</i>] -. mã hóa SecureString .-> PS
    L[Lambda<br/><i>application/lambda</i>] -->|GetParameter + cache| PS
    E[ECS<br/><i>application/ecs, infrastructure/ecs</i>] -->|GetParameter + cache| PS
    IAM[LabRole<br/><i>infrastructure/iam</i>] -. cấp quyền .-> L
    IAM -. cấp quyền .-> E
    PS -->|API events| CT[CloudTrail<br/><i>infrastructure/cloudtrail</i>]
    Admin -->|API events| CT
```

1. Quản trị viên tạo hoặc cập nhật tham số trên Parameter Store.
2. Tham số nhạy cảm lưu dạng SecureString, mã hóa bằng KMS.
3. Lambda và ECS (dùng LabRole) đọc tham số khi chạy, lưu cache để giảm số lần gọi.
4. Cache hết hạn thì ứng dụng lấy giá trị mới, không cần deploy lại.
5. CloudTrail ghi lại các thao tác tạo, sửa, xóa tham số.

Sơ đồ dạng ảnh: docs/architecture/architecture-diagram.png](architecture/architecture-diagram.png)

![Architecture diagram](architecture/architecture-diagram.png)

### 5.2. Cây Parameter Store

| Thư mục | Nội dung |
|---|---|
| `/app/dev/database/` | host, port, username, password |
| `/app/dev/api/` | base_url, timeout |
| `/app/dev/security/` | jwt_secret |
| `/app/staging/`, `/app/prod/` | cấu trúc tương tự dev |

| Tham số | Loại |
|---|---|
| `/app/{env}/database/host` | String |
| `/app/{env}/database/port` | String |
| `/app/{env}/database/username` | SecureString |
| `/app/{env}/database/password` | SecureString |
| `/app/{env}/api/base_url` | String |
| `/app/{env}/api/timeout` | String |
| `/app/{env}/security/jwt_secret` | SecureString |

Giá trị dùng trong demo là dữ liệu giả, không dùng secret thật.

### 5.3. Cấu trúc repository

| Thư mục / tệp | Nội dung |
|---|---|
| `docs/` | Báo cáo từng tuần, sơ đồ kiến trúc (`docs/architecture/`) |
| `worklog/` | Worklog từng tuần |
| `evidence/` | Ảnh minh chứng theo tuần (`week-1` … `week-4`) |
| `infrastructure/` | IaC: vpc, s3, kms, parameter-store, iam, cloudtrail, cloudwatch, ecs |
| `application/` | `lambda/`, `ecs/`: ứng dụng mẫu đọc cấu hình có cache |
| `scripts/` | Script tạo tham số, kiểm thử, dọn dẹp |
| `tests/` | Kịch bản và kết quả kiểm thử |
| `cost/` | Theo dõi chi phí |
| `README.md`, `.gitignore` | Giới thiệu dự án; chặn file chứa secret |

Tuần 1 hoàn thiện `docs/`, `worklog/`, `evidence/week-1/`; các thư mục còn lại là khung để điền ở các tuần sau.

## 6. Chuẩn bị nền tảng

Kiểm tra thực tế trên AWS Learner Lab ngày 12/12/2026, Region us-east-1. Tuần 1 chưa tạo tài nguyên AWS nào.

| Hạng mục | Kết quả kiểm tra |
|---|---|
| Learner Lab | Đã khởi động và vào được AWS Console, Region us-east-1 |
| LabRole | Tồn tại, gắn 7 policy: 4 do AWS quản lý (`AmazonEC2ContainerRegistryReadOnly`, `AmazonEKSClusterPolicy`, `AmazonEKSWorkerNodePolicy`, `AmazonSSMManagedInstanceCore`) và 3 do khóa học tạo (`VocLabPolicy1`, `VocLabPolicy2`, `VocLabPolicy3`). Instance profile `LabInstanceProfile`, session tối đa 1 giờ, có tag hệ thống `cloudlab` |
| Quyền SSM / KMS | Chưa xác nhận: trong danh sách không có policy nào tên rõ cho Parameter Store hay KMS. Sẽ kiểm tra khi triển khai ở tuần 2 |
| IAM Access Analyzer | Tính năng tạo policy báo `Access denied` (`access-analyzer:ListPolicyGenerations`): giới hạn của Learner Lab, nằm ngoài phạm vi đề tài |
| VPC | 1 VPC mặc định (Default VPC = Yes), IPv4 `172.31.0.0/16`, DNS hostnames và DNS resolution đều bật, 6 subnet. Dùng cho ECS ở tuần 2, chưa cần tạo VPC riêng |
| S3 | Chưa có bucket, chưa cần tạo ở tuần 1 (mã nguồn lưu trên GitHub) |
| CloudTrail | Event history hoạt động, ghi các sự kiện quản lý như `ConsoleLogin`; chưa có trail riêng. Event history đủ để audit thay đổi tham số, trail riêng xem xét ở tuần 3 |
| Giới hạn Learner Lab | Chỉ dùng us-east-1 / us-west-2; EC2 nano–large, tối đa 9 instance / 32 vCPU; EBS tối đa 100 GB; không tạo IAM User/Role mới |

Quy tắc Tags cho mọi tài nguyên tạo từ tuần 2:

| Key | Value |
|---|---|
| Project | ConfigManagement |
| Owner | DamDucHoang |

## 7. Tiến độ tuần 1

| Công việc | Trạng thái |
|---|---|
| Nghiên cứu Parameter Store, KMS, Lambda, ECS, CloudTrail | Đang thực hiện |
| Nghiên cứu 12-Factor (Factor III) | Đang thực hiện |
| Thiết kế kiến trúc + sơ đồ | Hoàn thành |
| Thiết kế cây Parameter Store | Hoàn thành |
| Kiểm tra Learner Lab, LabRole, VPC | Hoàn thành |
| Kiểm tra S3, CloudTrail | Hoàn thành |
| Quy tắc Tags | Hoàn thành |
| Tạo GitHub repository | Hoàn thành |

## 8. Worklog

| Thành viên | Công việc | Số giờ |
|---|---|---|
| Đàm Đức Hoàng (24110215) | Đọc bài học nền tảng AWS Academy (IAM, VPC, S3, bảo mật) | 6 giờ |
| Đàm Đức Hoàng (24110215) | Thực hành Learner Lab: kiểm tra LabRole, VPC, S3, CloudTrail, chụp minh chứng | 3 giờ |
| Đàm Đức Hoàng (24110215) | Thiết kế kiến trúc, viết báo cáo, dựng repository GitHub | 2 giờ |

Chi tiết: [worklog/week-1-worklog.md](../worklog/week-1-worklog.md)

## 9. Minh chứng

GitHub: https://github.com/Hoang643/configuration-secret-management

| Minh chứng | Đường dẫn |
|---|---|
| Sơ đồ kiến trúc | `docs/architecture/architecture-diagram.png` |
| Bảng điều khiển AWS Academy | `evidence/week-1/learner-lab/learner-lab-dashboard.png` |
| LabRole (tổng quan, danh sách policy) | `evidence/week-1/learner-lab/labrole-summary.png` |
| LabRole (tag) | `evidence/week-1/learner-lab/labrole-tags.png` |
| VPC mặc định | `evidence/week-1/infrastructure/vpc-default.png` |
| Subnet | `evidence/week-1/infrastructure/vpc-subnets.png` |
| S3 | `evidence/week-1/infrastructure/s3-buckets.png` |
| CloudTrail Event history | `evidence/week-1/infrastructure/cloudtrail-event-history.png` |
| CloudTrail Trails | `evidence/week-1/infrastructure/cloudtrail-trails.png` |
| Thiết kế Parameter Store | `docs/architecture/parameter-store-design.md` |
| Worklog | `worklog/week-1-worklog.md` |

## 10. Sử dụng AI

- **Công cụ:** ChatGPT (GPT-6) và Claude (Claude Sonnet 5.5).
- **AI hỗ trợ:** đề xuất kế hoạch và cấu trúc báo cáo, cây Parameter Store, cấu trúc repo, soạn nháp nội dung báo cáo, sơ đồ kiến trúc (Mermaid/Graphviz) và bộ khung thư mục.
- **Sinh viên tự thực hiện:** đưa yêu cầu, chọn cấu trúc báo cáo, thao tác kiểm tra trên AWS Learner Lab (LabRole, VPC, S3, CloudTrail), chụp ảnh minh chứng, đối chiếu và điền kết quả thực tế vào báo cáo.
- Sinh viên chịu trách nhiệm giải thích toàn bộ nội dung khi vấn đáp.

## 11. Tài liệu tham khảo

- The Twelve-Factor App – Config: https://12factor.net/config
- AWS Systems Manager Parameter Store: https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-parameter-store.html
- AWS KMS: https://docs.aws.amazon.com/kms/latest/developerguide/overview.html
- AWS Lambda: https://docs.aws.amazon.com/lambda/latest/dg/welcome.html
- Amazon ECS: https://docs.aws.amazon.com/AmazonECS/latest/developerguide/Welcome.html
- AWS CloudTrail: https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html
